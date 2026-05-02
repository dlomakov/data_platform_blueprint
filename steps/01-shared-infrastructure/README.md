# 01. Shared Infrastructure

This step installs the shared infrastructure layer used by the platform: metadata database, message broker, and cache.

## Overview

Shared infrastructure is a common foundation for multiple platform components. It is separated from application nodes and managed as a reusable layer.

- **Database**: PostgreSQL for Airflow metadata and optional Ozone Recon metadata
- **Broker**: RabbitMQ for Airflow Celery communication
- **Cache**: Redis for Airflow result caching and distributed task state

## Shared Node Topology

| Role | Component  | Node | Hostname |
|-----------|------|----------|----------|
| Database | PostgreSQL server | metadb.example.com | postgres-meta-01 |
| Broker | RabbitMQ server | broker.example.com | rabbitmq-01 |
| Cache | Redis server | redis.example.com  | redis-01 |

## Why this layer exists

This layer is intentionally separated from application nodes so that:

- platform services can share a single common metadata and broker layer
- database/broker/cache maintenance is isolated from compute/storage nodes
- scaling and recovery are easier to manage independently

## Prerequisites

- Ubuntu 20.04+ or equivalent Linux
- sudo/root privileges
- network connectivity between all platform nodes
- correct DNS or /etc/hosts entries for `metadb.example.com`, `broker.example.com`, `redis.example.com`

## 1. Setup PostgreSQL Database

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib

sudo -u postgres psql <<EOF
CREATE DATABASE airflow;
CREATE USER airflow WITH PASSWORD 'strong_password';
GRANT ALL PRIVILEGES ON DATABASE airflow TO airflow;
ALTER DATABASE airflow OWNER TO airflow;
EOF

sudo -u postgres psql <<EOF
CREATE DATABASE ozone_recon;
CREATE USER ozone_recon WITH PASSWORD 'CHANGE_ME';
GRANT ALL PRIVILEGES ON DATABASE ozone_recon TO ozone_recon;
ALTER DATABASE ozone_recon OWNER TO ozone_recon;
EOF

sudo tee -a /etc/postgresql/14/main/pg_hba.conf > /dev/null <<EOF
host    airflow     airflow     master.example.com/32       scram-sha-256
host    airflow     airflow     worker1.example.com/32      scram-sha-256
host    airflow     airflow     worker2.example.com/32      scram-sha-256
host    ozone_recon ozone_recon metadb.example.com/32      scram-sha-256
EOF

sudo systemctl restart postgresql
```

## 2. Setup RabbitMQ Broker

```bash
sudo apt update
sudo apt install -y rabbitmq-server

sudo rabbitmq-plugins enable rabbitmq_management

sudo rabbitmqctl add_user admin strong_admin_password
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"

sudo rabbitmqctl add_user airflow strong_airflow_password
sudo rabbitmqctl set_permissions -p / airflow ".*" ".*" ".*"

sudo systemctl enable rabbitmq-server
sudo systemctl start rabbitmq-server
```

## 3. Setup Redis Cache

```bash
sudo apt update
sudo apt install -y redis-server

sudo sed -i 's/^supervised no/supervised systemd/' /etc/redis/redis.conf
sudo sed -i 's/^bind 127\.0\.0\.1 ::1/bind 0.0.0.0/' /etc/redis/redis.conf
sudo sed -i 's/^# requirepass .*/requirepass strong_redis_password/' /etc/redis/redis.conf

sudo systemctl enable redis-server
sudo systemctl restart redis-server
```

## 4. Validation

```bash
pg_isready
sudo rabbitmqctl status
redis-cli -a strong_redis_password ping
```

## Notes

- PostgreSQL here is shared infrastructure. In the Ozone stack, PostgreSQL is optional and used only by Recon for aggregate operational metadata.
- OM/SCM/DN metadata remains local RocksDB/Ratis metadata and is not stored in PostgreSQL.
- Ensure strong passwords and firewall rules are applied for production usage.
