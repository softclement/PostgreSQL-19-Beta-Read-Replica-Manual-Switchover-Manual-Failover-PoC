# PostgreSQL 19 Beta -Read Replica, Manual Switchover, Manual Failover - PoC

> **PostgreSQL 19 Beta 1** released **June 4, 2026** · Docker image `postgres:19beta1` · Not for production

---

## What This PoC Covers

| # | Test | Status |
|---|------|--------|
| 1 | 1 Primary + 3 Streaming Read Replicas | ✅ |
| 2 | Write-failure tests on all replicas (INSERT / UPDATE / DELETE / DDL / TRUNCATE / session bypass) | ✅ |
| 3 | PG19 new view `pg_stat_recovery` | ✅ |
| 4 | PG19 `pg_stat_wal_receiver` updated columns | ✅ |
| 5 | PG19 dynamic WAL level + `effective_wal_level()` | ✅ |
| 6 | Manual Switchover — planned, zero data loss | ✅ |
| 7 | Manual Failover — crash simulation, zero data loss | ✅ |

---

## Switchover vs Failover

| | Switchover | Failover |
|---|---|---|
| **When** | Planned (maintenance) | Unplanned (crash) |
| **Old primary** | Gracefully stopped first | Already dead |
| **Data loss** | Zero | Zero (replicas were caught up) |
| **Old primary after** | Rejoins as replica | Rebuilt via `pg_basebackup` |

---

## Prerequisites

- Docker + Docker Compose installed
- No service running on ports **5532–5535**

```bash
# Verify Docker is running
docker --version
docker compose version

# Check ports are free
sudo ss -tlnp | grep -E '5532|5533|5534|5535'
# Should return nothing

# If local PostgreSQL is occupying 5432, that's fine — we use 5532+
```

---

## Project Setup

```bash
# Create project
mkdir pg19-replica-poc
cd pg19-replica-poc
mkdir -p primary init
```

### File 1 — `init/00-configure-hba.sh`

Runs first on primary boot. Adds replication access rules to `pg_hba.conf`.

```bash
cat > init/00-configure-hba.sh << 'EOF'
#!/bin/bash
set -e
echo "host replication replicator 0.0.0.0/0 md5" >> "$PGDATA/pg_hba.conf"
echo "host all all 0.0.0.0/0 md5" >> "$PGDATA/pg_hba.conf"
echo "pg_hba.conf updated"
EOF
chmod +x init/00-configure-hba.sh
```

### File 2 — `init/01-create-test-data.sql`

Creates the replication user, test database, and seed data.

```bash
cat > init/01-create-test-data.sql << 'EOF'
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'replicator_pass';

CREATE DATABASE poc_db;
\c poc_db

CREATE TABLE orders (
    id         SERIAL PRIMARY KEY,
    customer   TEXT NOT NULL,
    amount     NUMERIC(10,2),
    created_at TIMESTAMPTZ DEFAULT now()
);

INSERT INTO orders (customer, amount) VALUES
  ('Clement', 120.50), ('Colin',   340.00),
  ('Shruti',   89.99), ('Sindhu',  210.75),
  ('Clement', 450.00), ('Colin',    75.25),
  ('Shruti',  320.00), ('Sindhu',  999.00);

CREATE SEQUENCE order_batch_seq START 1000 INCREMENT 10;
SELECT nextval('order_batch_seq');
SELECT nextval('order_batch_seq');
EOF
```

### File 3 — `primary/postgresql.conf`

```bash
cat > primary/postgresql.conf << 'EOF'
wal_level            = replica
max_wal_senders      = 10
max_replication_slots = 10
wal_keep_size        = 256MB
hot_standby          = on
listen_addresses     = '*'
max_connections      = 200
log_replication_commands = on
shared_buffers       = 256MB
EOF
```

### File 4 — `docker-compose.yml`

> **Lessons from live testing baked in:**
> - `PGDATA=/var/lib/postgresql/data` — avoids permission errors with custom paths
> - `host=pg19-primary` — Docker DNS resolves by container name, not service name
> - `PGPASSWORD` inline — prevents interactive password prompt in `pg_basebackup`
> - `-c max_connections=200` at replica startup — replicas must match or exceed primary
> - Ports `5532–5535` — avoids conflict with any local PostgreSQL on `5432`

```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"

x-replica-common: &replica-common
  image: postgres:19beta1
  environment:
    POSTGRES_PASSWORD: postgres_pass
    PGDATA: /var/lib/postgresql/data
    PGPASSWORD: replicator_pass
  depends_on:
    primary:
      condition: service_healthy
  restart: unless-stopped
  networks:
    - pg-network

services:

  primary:
    image: postgres:19beta1
    container_name: pg19-primary
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres_pass
      POSTGRES_DB: postgres
      PGDATA: /var/lib/postgresql/data
    volumes:
      - primary-data:/var/lib/postgresql/data
      - ./primary/postgresql.conf:/etc/postgresql/postgresql.conf
      - ./init:/docker-entrypoint-initdb.d
    command: postgres -c config_file=/etc/postgresql/postgresql.conf
    ports:
      - "5532:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - pg-network

  replica1:
    <<: *replica-common
    container_name: pg19-replica1
    volumes:
      - replica1-data:/var/lib/postgresql/data
    ports:
      - "5533:5432"
    entrypoint: ["/bin/bash", "-c", "if [ ! -f /var/lib/postgresql/data/PG_VERSION ]; then PGPASSWORD=replicator_pass pg_basebackup -h pg19-primary -U replicator -D /var/lib/postgresql/data -Xs -R --checkpoint=fast && echo \"primary_conninfo = 'host=pg19-primary user=replicator password=replicator_pass'\" >> /var/lib/postgresql/data/postgresql.auto.conf; fi && exec docker-entrypoint.sh postgres -c max_connections=200 -c hot_standby=on"]

  replica2:
    <<: *replica-common
    container_name: pg19-replica2
    volumes:
      - replica2-data:/var/lib/postgresql/data
    ports:
      - "5534:5432"
    entrypoint: ["/bin/bash", "-c", "if [ ! -f /var/lib/postgresql/data/PG_VERSION ]; then PGPASSWORD=replicator_pass pg_basebackup -h pg19-primary -U replicator -D /var/lib/postgresql/data -Xs -R --checkpoint=fast && echo \"primary_conninfo = 'host=pg19-primary user=replicator password=replicator_pass'\" >> /var/lib/postgresql/data/postgresql.auto.conf; fi && exec docker-entrypoint.sh postgres -c max_connections=200 -c hot_standby=on"]

  replica3:
    <<: *replica-common
    container_name: pg19-replica3
    volumes:
      - replica3-data:/var/lib/postgresql/data
    ports:
      - "5535:5432"
    entrypoint: ["/bin/bash", "-c", "if [ ! -f /var/lib/postgresql/data/PG_VERSION ]; then PGPASSWORD=replicator_pass pg_basebackup -h pg19-primary -U replicator -D /var/lib/postgresql/data -Xs -R --checkpoint=fast && echo \"primary_conninfo = 'host=pg19-primary user=replicator password=replicator_pass'\" >> /var/lib/postgresql/data/postgresql.auto.conf; fi && exec docker-entrypoint.sh postgres -c max_connections=200 -c hot_standby=on"]

volumes:
  primary-data:
  replica1-data:
  replica2-data:
  replica3-data:

networks:
  pg-network:
    driver: bridge
EOF
```

---

## Start the Cluster

```bash
# Pull image
docker pull postgres:19beta1

# Start primary first, wait for it to initialize
docker compose up -d primary
docker logs -f pg19-primary
# Wait for: "database system is ready to accept connections"
# Press Ctrl+C then continue

# Start all 3 replicas
docker compose up -d
sleep 15

# Confirm all 4 containers are Up
docker ps -a
```

Expected:
```
pg19-replica3   Up    0.0.0.0:5535->5432/tcp
pg19-replica2   Up    0.0.0.0:5534->5432/tcp
pg19-replica1   Up    0.0.0.0:5533->5432/tcp
pg19-primary    Up    0.0.0.0:5532->5432/tcp  (healthy)
```

Confirm replicas are streaming:
```bash
docker logs pg19-replica1 | grep -E "standby|streaming|FATAL"
# Expected:
# LOG:  entering standby mode
# LOG:  database system is ready to accept read-only connections
# LOG:  started streaming WAL from primary at ...
```

---

## Test 1 — Verify Replication

```bash
# 1a. Check 3 replicas are connected and lag = 0
docker exec -it pg19-primary psql -U postgres -c "
SELECT application_name, client_addr, state, sync_state,
       sent_lsn - replay_lsn AS lag_bytes
FROM pg_stat_replication;"
```

```bash
# 1b. Confirm all replicas are in read-only mode
for replica in pg19-replica1 pg19-replica2 pg19-replica3; do
  echo -n "$replica → pg_is_in_recovery: "
  docker exec $replica psql -U postgres -tAc "SELECT pg_is_in_recovery();"
done
# All must return t
```

```bash
# 1c. Check seed data on primary
docker exec -it pg19-primary psql -U postgres -d poc_db -c "
SELECT customer, count(*) AS orders, sum(amount) AS total
FROM orders GROUP BY customer ORDER BY customer;"
```

```bash
# 1d. Write 4 new rows on primary
docker exec -it pg19-primary psql -U postgres -d poc_db -c "
INSERT INTO orders (customer, amount) VALUES
  ('Clement', 600.00), ('Colin', 150.50),
  ('Shruti',  275.00), ('Sindhu', 430.75);
SELECT id, customer, amount FROM orders ORDER BY id;"
```

```bash
# 1e. Read from all replicas — must match primary exactly
for replica in pg19-replica1 pg19-replica2 pg19-replica3; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -d poc_db \
    -c "SELECT id, customer, amount FROM orders ORDER BY id;"
done
```

---

## Test 2 — Write-Failure Tests on Read Replicas

```bash
for replica in pg19-replica1 pg19-replica2 pg19-replica3; do
  echo ""
  echo "════════ $replica ════════"
  echo -n "INSERT:         "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "INSERT INTO orders(customer,amount) VALUES('Clement',1)" 2>&1 | grep -o "ERROR.*"
  echo -n "UPDATE:         "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "UPDATE orders SET amount=0 WHERE customer='Colin'" 2>&1 | grep -o "ERROR.*"
  echo -n "DELETE:         "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "DELETE FROM orders WHERE customer='Shruti'" 2>&1 | grep -o "ERROR.*"
  echo -n "CREATE TABLE:   "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "CREATE TABLE t(id int)" 2>&1 | grep -o "ERROR.*"
  echo -n "TRUNCATE:       "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "TRUNCATE orders" 2>&1 | grep -o "ERROR.*"
  echo -n "SESSION BYPASS: "
  docker exec $replica psql -U postgres -d poc_db -tAc \
    "SET SESSION CHARACTERISTICS AS TRANSACTION READ WRITE;
     INSERT INTO orders(customer,amount) VALUES('Sindhu',1)" \
    2>&1 | grep -o "ERROR.*"
done
```

Expected (all 3 replicas, all 6 tests):
```
INSERT:         ERROR:  cannot execute INSERT in a read-only transaction
UPDATE:         ERROR:  cannot execute UPDATE in a read-only transaction
DELETE:         ERROR:  cannot execute DELETE in a read-only transaction
CREATE TABLE:   ERROR:  cannot execute CREATE TABLE in a read-only transaction
TRUNCATE:       ERROR:  cannot execute TRUNCATE TABLE in a read-only transaction
SESSION BYPASS: ERROR:  cannot execute INSERT in a read-only transaction
```

> Session bypass proves read-only is enforced at **server level** — not just the session.

---

## Test 3 — PG19 New Features

### `pg_stat_recovery` — new view in PG19

Available on standby servers. Gives real-time recovery state without parsing logs.

```bash
# Actual columns in PG19 Beta 1:
docker exec -it pg19-replica1 psql -U postgres -c "\d pg_stat_recovery"
```

| Column | Description |
|--------|-------------|
| `promote_triggered` | Whether promotion has been triggered |
| `last_replayed_read_lsn` | Start LSN of last replayed WAL record |
| `last_replayed_end_lsn` | End LSN of last replayed WAL record |
| `last_replayed_tli` | Timeline of last replayed record |
| `replay_end_lsn` | End LSN of WAL currently being replayed |
| `pause_state` | `not paused` / `paused` / `pause requested` |
| `recovery_last_xact_time` | Timestamp of last replayed transaction |

```bash
for replica in pg19-replica1 pg19-replica2 pg19-replica3; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -x -c "
  SELECT promote_triggered,
         last_replayed_read_lsn,
         last_replayed_end_lsn,
         replay_end_lsn,
         pause_state,
         recovery_last_xact_time
  FROM pg_stat_recovery;"
done
```

### `pg_stat_wal_receiver` — PG19 column changes

PG19 Beta 1 renamed `received_lsn` → `written_lsn` and added `flushed_lsn`.

```bash
for replica in pg19-replica1 pg19-replica2 pg19-replica3; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -x -c "
  SELECT status,
         receive_start_lsn,
         written_lsn,
         flushed_lsn,
         latest_end_lsn,
         last_msg_send_time,
         sender_host,
         sender_port
  FROM pg_stat_wal_receiver;"
done
```

### Dynamic WAL level + `effective_wal_level()`

```bash
# Current WAL level
docker exec -it pg19-primary psql -U postgres -c "SHOW wal_level;"

# Create publication without restarting (PG19 on-demand promotion)
docker exec -it pg19-primary psql -U postgres -d poc_db -c "
CREATE PUBLICATION orders_pub FOR TABLE orders;
SELECT effective_wal_level();
SELECT pubname, puballtables FROM pg_publication;"

# PG19: publish ALL SEQUENCES (new clause)
docker exec -it pg19-primary psql -U postgres -d poc_db -c "
CREATE PUBLICATION full_pub FOR ALL TABLES, ALL SEQUENCES;
SELECT pubname, puballtables, pubsequences FROM pg_publication;"
```

---

## Test 4 — Manual Switchover (Planned, Zero Data Loss)

Promote **replica1** to primary. Old primary rejoins as a replica.

```bash
# Step 1 — Confirm zero lag before starting
docker exec -it pg19-primary psql -U postgres -c "
SELECT application_name, state,
       sent_lsn - replay_lsn AS lag_bytes
FROM pg_stat_replication;"
# All lag_bytes must be 0
```

```bash
# Step 2 — Block new writes to primary
docker exec -it pg19-primary psql -U postgres -c "
UPDATE pg_database SET datallowconn = false WHERE datname = 'poc_db';
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'poc_db'
  AND pid <> pg_backend_pid()
  AND usename <> 'replicator';"
```

```bash
# Step 3 — Confirm replica1 fully caught up
docker exec -it pg19-replica1 psql -U postgres -x -c "
SELECT last_replayed_end_lsn,
       replay_end_lsn,
       last_replayed_end_lsn = replay_end_lsn AS fully_caught_up,
       pause_state
FROM pg_stat_recovery;"
# fully_caught_up must be t
```

```bash
# Step 4 — Gracefully stop primary
docker exec -it pg19-primary psql -U postgres -c "CHECKPOINT;"
docker stop pg19-primary
```

```bash
# Step 5 — Promote replica1
docker exec -it pg19-replica1 su postgres -c \
  "pg_ctl promote -D /var/lib/postgresql/data"
sleep 5

docker exec -it pg19-replica1 psql -U postgres -c "
SELECT pg_is_in_recovery() AS still_replica,
       pg_current_wal_lsn() AS new_primary_lsn;"
# still_replica must be f
```

```bash
# Step 6 — Repoint replica2 + replica3 to new primary
for replica in pg19-replica2 pg19-replica3; do
  docker run --rm \
    -v pg19-replica-poc_${replica#pg19-}-data:/data \
    postgres:19beta1 \
    bash -c "
      sed -i '/primary_conninfo/d' /data/postgresql.auto.conf
      echo \"primary_conninfo = 'host=pg19-replica1 user=replicator password=replicator_pass'\" \
        >> /data/postgresql.auto.conf"
  docker restart $replica
  sleep 5
done

docker exec -it pg19-replica1 psql -U postgres -c "
SELECT application_name, client_addr, state, sync_state
FROM pg_stat_replication;"
# Must show 2 rows
```

```bash
# Step 7 — Re-enable writes on new primary
docker exec -it pg19-replica1 psql -U postgres -c "
UPDATE pg_database SET datallowconn = true WHERE datname = 'poc_db';"
```

```bash
# Step 8 — Rebuild old primary as a replica of replica1
docker compose stop primary
docker compose rm -f primary

docker run --rm \
  -v pg19-replica-poc_primary-data:/data \
  postgres:19beta1 \
  bash -c "
    rm -rf /data/* /data/.[!.]* 2>/dev/null || true
    chown postgres:postgres /data && chmod 700 /data && echo 'Clean.'"

docker run --rm \
  --network pg19-replica-poc_pg-network \
  -v pg19-replica-poc_primary-data:/data \
  --user postgres \
  -e PGPASSWORD=replicator_pass \
  postgres:19beta1 \
  bash -c "
    pg_basebackup -h pg19-replica1 -U replicator -D /data -Xs -R --checkpoint=fast &&
    echo \"primary_conninfo = 'host=pg19-replica1 user=replicator password=replicator_pass'\" \
      >> /data/postgresql.auto.conf &&
    ls /data/standby.signal && echo 'Basebackup done.'"

docker compose up -d primary
sleep 15

docker exec -it pg19-primary psql -U postgres -c "SELECT pg_is_in_recovery();"
# Must return t

docker exec -it pg19-replica1 psql -U postgres -c "
SELECT application_name, client_addr, state, sync_state
FROM pg_stat_replication ORDER BY client_addr;"
# Must show 3 rows
```

```bash
# Step 9 — Validate: write to new primary, confirm all replicas see it
docker exec -it pg19-replica1 psql -U postgres -d poc_db -c "
INSERT INTO orders (customer, amount) VALUES
  ('Clement', 777.00), ('Colin',  888.00),
  ('Shruti',  555.50), ('Sindhu', 333.25);
SELECT id, customer, amount FROM orders ORDER BY id DESC LIMIT 6;"

for replica in pg19-replica2 pg19-replica3 pg19-primary; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -d poc_db \
    -c "SELECT id, customer, amount FROM orders ORDER BY id DESC LIMIT 6;"
done
```

**Switchover complete — new topology:**
```
pg19-replica1  →  NEW PRIMARY  (port 5533)
pg19-replica2  →  Replica      (port 5534)
pg19-replica3  →  Replica      (port 5535)
pg19-primary   →  Replica      (port 5532)
```

---

## Test 5 — Manual Failover (Crash Simulation, Zero Data Loss)

> **Note:** After switchover, `pg19-replica1` is the current primary. The steps below use it as the primary to crash. Adjust container names if your topology differs.
>
> To reset to the original topology first, repeat the rebuild steps from Test 4 in reverse — reclone all replicas from `pg19-primary` after promoting it back.

### Step 1 — Pre-crash baseline

```bash
# Record current LSN and row count
docker exec -it pg19-replica1 psql -U postgres -c "
SELECT pg_current_wal_lsn() AS primary_lsn, now() AS snapshot_time;"

docker exec -it pg19-replica1 psql -U postgres -d poc_db -c "
SELECT count(*) AS total_orders FROM orders;"

# Record each replica's applied LSN
for replica in pg19-replica2 pg19-replica3 pg19-primary; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -x -c "
  SELECT last_replayed_end_lsn, replay_end_lsn
  FROM pg_stat_recovery;"
done
```

### Step 2 — Hard kill the primary (simulates power cut)

```bash
docker kill pg19-replica1
echo "Primary is DEAD."
docker ps | grep pg19
```

### Step 3 — Fence dead primary (prevent split-brain)

```bash
docker network disconnect pg19-replica-poc_pg-network pg19-replica1 2>/dev/null || true
echo "Primary FENCED."
```

### Step 4 — Select best replica (highest `last_replayed_end_lsn`)

```bash
for replica in pg19-replica2 pg19-replica3 pg19-primary; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -x -c "
  SELECT last_replayed_end_lsn, replay_end_lsn
  FROM pg_stat_recovery;" 2>/dev/null || echo "NOT RESPONDING"
done
# Pick the one with highest last_replayed_end_lsn
# In this PoC all are usually identical — promote pg19-replica2
```

### Step 5 — Promote best replica

```bash
docker exec -it pg19-replica2 su postgres -c \
  "pg_ctl promote -D /var/lib/postgresql/data"
sleep 5

docker exec -it pg19-replica2 psql -U postgres -c "
SELECT pg_is_in_recovery() AS still_replica,
       pg_current_wal_lsn() AS new_primary_lsn,
       now() AS promoted_at;"
# still_replica must be f
```

### Step 6 — Repoint surviving replicas to new primary

```bash
for replica in pg19-replica3 pg19-primary; do
  echo "=== Repointing $replica ==="
  docker run --rm \
    -v pg19-replica-poc_${replica#pg19-}-data:/data \
    postgres:19beta1 \
    bash -c "
      sed -i '/primary_conninfo/d' /data/postgresql.auto.conf
      echo \"primary_conninfo = 'host=pg19-replica2 user=replicator password=replicator_pass'\" \
        >> /data/postgresql.auto.conf"
  docker restart $replica
  sleep 5
done

docker exec -it pg19-replica2 psql -U postgres -c "
SELECT application_name, client_addr, state, sync_state,
       sent_lsn - replay_lsn AS lag_bytes
FROM pg_stat_replication;"
# Must show 2 rows
```

### Step 7 — Measure data loss

```bash
docker exec -it pg19-replica2 psql -U postgres -d poc_db -c "
SELECT count(*) AS orders_after_failover FROM orders;"
# Compare with pre-crash count — should be identical (zero data loss)
```

### Step 8 — Write to new primary, confirm replication

```bash
docker exec -it pg19-replica2 psql -U postgres -d poc_db -c "
INSERT INTO orders (customer, amount) VALUES
  ('Clement', 911.00), ('Colin',  922.00),
  ('Shruti',  933.00), ('Sindhu', 944.00);
SELECT id, customer, amount FROM orders ORDER BY id DESC LIMIT 6;"

for replica in pg19-replica3 pg19-primary; do
  echo "=== $replica ==="
  docker exec $replica psql -U postgres -d poc_db \
    -c "SELECT id, customer, amount FROM orders ORDER BY id DESC LIMIT 6;"
done
```

### Step 9 — Rebuild dead node as replica

```bash
# Undo fencing
docker network connect pg19-replica-poc_pg-network pg19-replica1

docker compose stop replica1
docker compose rm -f replica1

docker run --rm \
  -v pg19-replica-poc_replica1-data:/data \
  postgres:19beta1 \
  bash -c "
    rm -rf /data/* /data/.[!.]* 2>/dev/null || true
    chown postgres:postgres /data && chmod 700 /data && echo 'Clean.'"

docker run --rm \
  --network pg19-replica-poc_pg-network \
  -v pg19-replica-poc_replica1-data:/data \
  --user postgres \
  -e PGPASSWORD=replicator_pass \
  postgres:19beta1 \
  bash -c "
    pg_basebackup -h pg19-replica2 -U replicator -D /data -Xs -R --checkpoint=fast &&
    echo \"primary_conninfo = 'host=pg19-replica2 user=replicator password=replicator_pass'\" \
      >> /data/postgresql.auto.conf &&
    ls /data/standby.signal && echo 'Basebackup done.'"

docker compose up -d replica1
sleep 15

docker exec -it pg19-replica1 psql -U postgres -c "SELECT pg_is_in_recovery();"
# Must return t

docker exec -it pg19-replica2 psql -U postgres -c "
SELECT application_name, client_addr, state, sync_state
FROM pg_stat_replication ORDER BY client_addr;"
# Must show 3 rows
```

**Failover complete — final topology:**
```
pg19-replica2  →  NEW PRIMARY  (port 5534)
pg19-replica3  →  Replica      (port 5535)
pg19-primary   →  Replica      (port 5532)
pg19-replica1  →  Replica      (port 5533, rebuilt)
```

### Failover timing reference

| Step | Expected |
|------|----------|
| Detect crash | 5–30 sec |
| Fence + promote | ~10 sec |
| Repoint replicas | ~30 sec |
| Streaming resumes | ~15 sec |
| Rebuild dead node | ~1–2 min |
| **Total** | **~2–5 min** |

---

## Teardown — Remove Everything

```bash
cd ~/pg19-replica-poc

docker compose down

docker volume rm pg19-replica-poc_primary-data \
                 pg19-replica-poc_replica1-data \
                 pg19-replica-poc_replica2-data \
                 pg19-replica-poc_replica3-data

docker rmi postgres:19beta1

cd ..
rm -rf pg19-replica-poc

# Verify clean
docker ps -a | grep pg19         # should be empty
docker volume ls | grep pg19     # should be empty
docker images | grep 19beta1     # should be empty

# Optional: remove dangling resources
docker system prune -f
```

---

## Quick Reference

### Ports & Credentials

| Container | Host Port | Default Role |
|-----------|-----------|-------------|
| `pg19-primary` | 5532 | Primary |
| `pg19-replica1` | 5533 | Replica |
| `pg19-replica2` | 5534 | Replica |
| `pg19-replica3` | 5535 | Replica |

| User | Password | Purpose |
|------|----------|---------|
| `postgres` | `postgres_pass` | Superuser |
| `replicator` | `replicator_pass` | Streaming replication |

```bash
# Connect examples
psql -h localhost -p 5532 -U postgres            # primary
psql -h localhost -p 5533 -U postgres            # replica1
psql -h localhost -p 5532 -U postgres -d poc_db  # test DB
```

### Rebuild Any Replica (Universal Pattern)

Whenever a node has timeline conflicts or needs to rejoin the cluster, use this pattern — it always works:

```bash
# Replace NODE and SOURCE_PRIMARY with actual container names
NODE=pg19-replica1
SOURCE=pg19-primary

docker compose stop $NODE
docker compose rm -f $NODE

docker run --rm \
  -v pg19-replica-poc_${NODE#pg19-}-data:/data \
  postgres:19beta1 \
  bash -c "rm -rf /data/* /data/.[!.]* 2>/dev/null || true; chown postgres:postgres /data; chmod 700 /data"

docker run --rm \
  --network pg19-replica-poc_pg-network \
  -v pg19-replica-poc_${NODE#pg19-}-data:/data \
  --user postgres -e PGPASSWORD=replicator_pass \
  postgres:19beta1 \
  bash -c "
    pg_basebackup -h $SOURCE -U replicator -D /data -Xs -R --checkpoint=fast &&
    echo \"primary_conninfo = 'host=$SOURCE user=replicator password=replicator_pass'\" \
      >> /data/postgresql.auto.conf && echo 'Done.'"

docker compose up -d $NODE
sleep 15
docker exec -it $NODE psql -U postgres -c "SELECT pg_is_in_recovery();"
```

### PG19 Beta 1 — Key Differences from Docs

| Item | Documented | Actual in Beta 1 |
|------|-----------|-----------------|
| `pg_stat_wal_receiver` LSN column | `received_lsn` | `written_lsn` + `flushed_lsn` |
| `pg_stat_recovery` columns | `last_received_lsn` | `last_replayed_read_lsn` |
| Sequence replication | New in PG19 | `FOR ALL TABLES, ALL SEQUENCES` |
| Dynamic WAL level | No restart needed | `effective_wal_level()` shows active level |
