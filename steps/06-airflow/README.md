# 06. Apache Airflow

This guide covers the installation and configuration of Apache Airflow for workflow orchestration.

## Overview

Apache Airflow allows you to programmatically author, schedule, and monitor workflows as code.

## Architecture

- **Web Server**: Flask-based UI for monitoring and triggering DAGs
- **Scheduler**: Monitors DAGs and triggers tasks
- **Worker**: Executes tasks using Celery
- **Database**: Stores metadata in PostgreSQL (shared infrastructure)
- **Message Broker**: Coordinates tasks in RabbitMQ (shared infrastructure)
- **Cache**: Optional Redis cache for task state and result storage (shared infrastructure)
- **Storage**: MinIO for DAGs and logs if used locally

## Prerequisites

- Python 3.8+
- Shared infrastructure installed: PostgreSQL, RabbitMQ, Redis
- Optional MinIO for DAG storage and logs
- `master.example.com`, `worker1.example.com`, `worker2.example.com` resolvable

## Shared Infrastructure

Airflow depends on the shared infrastructure layer installed in [01-shared-infrastructure](steps/01-shared-infrastructure/).

## Node Configuration

| Component | Node | Hostname |
|-----------|------|----------|
| Master | master.example.com | Airflow webserver + scheduler |
| Worker 1 | worker1.example.com | Airflow worker |
| Worker 2 | worker2.example.com | Airflow worker |
| Storage | storage.example.com | MinIO server (optional) |

## Installation Steps

### 1. Install Airflow Dependencies

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv
```

### 2. Create Airflow User and Directories

```bash
sudo adduser airflow --disabled-password --gecos ""
sudo mkdir -p /usr/local/airflow/{dags,plugins,logs}
sudo chown -R airflow:airflow /usr/local/airflow
```

### 3. Configure Environment

```bash
sudo -u airflow tee /usr/local/airflow/.env > /dev/null <<EOF
AIRFLOW_HOME=/usr/local/airflow
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CORE__LOAD_EXAMPLES=False
AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql+psycopg2://airflow:strong_password@metadb.example.com:5432/airflow
AIRFLOW__CELERY__BROKER_URL=amqp://airflow:strong_airflow_password@broker.example.com:5672/
AIRFLOW__CELERY__RESULT_BACKEND=db+postgresql+psycopg2://airflow:strong_password@metadb.example.com:5432/airflow
AIRFLOW__WEBSERVER__SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))")
AIRFLOW__WEBSERVER__DEFAULT_UI_TIMEZONE=Europe/Moscow
EOF
```

### 4. Install Airflow

```bash
sudo -u airflow bash <<'EOF'
cd /usr/local/airflow
python3 -m venv .airflowenv
source .airflowenv/bin/activate
pip install --upgrade pip
pip install "apache-airflow[celery,postgres,rabbitmq,crypto]==2.10.5" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.10.5/constraints-3.10.txt"
EOF
```

### 5. Initialize the Airflow Database

```bash
sudo -u airflow bash <<'EOF'
source /usr/local/airflow/.airflowenv/bin/activate
export AIRFLOW_HOME=/usr/local/airflow
set -a
source /usr/local/airflow/.env
set +a

airflow db init

airflow users create \
  --username admin \
  --firstname Admin \
  --lastname User \
  --role Admin \
  --email admin@example.com \
  --password strong_admin_password
EOF
```

### 6. Configure systemd Services

```bash
sudo tee /etc/systemd/system/airflow-webserver.service > /dev/null <<'EOF'
[Unit]
Description=Airflow Webserver
After=network.target

[Service]
User=airflow
Group=airflow
Type=simple
EnvironmentFile=/usr/local/airflow/.env
ExecStart=/usr/local/airflow/.airflowenv/bin/airflow webserver -p 8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/airflow-scheduler.service > /dev/null <<'EOF'
[Unit]
Description=Airflow Scheduler
After=network.target

[Service]
User=airflow
Group=airflow
Type=simple
EnvironmentFile=/usr/local/airflow/.env
ExecStart=/usr/local/airflow/.airflowenv/bin/airflow scheduler
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/airflow-worker.service > /dev/null <<'EOF'
[Unit]
Description=Airflow Celery Worker
After=network.target

[Service]
User=airflow
Group=airflow
Type=simple
EnvironmentFile=/usr/local/airflow/.env
ExecStart=/usr/local/airflow/.airflowenv/bin/airflow celery worker
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/airflow-flower.service > /dev/null <<'EOF'
[Unit]
Description=Airflow Celery Flower
After=network.target

[Service]
User=airflow
Group=airflow
Type=simple
EnvironmentFile=/usr/local/airflow/.env
ExecStart=/usr/local/airflow/.airflowenv/bin/airflow celery flower --port=5555
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

### 7. Start Services

```bash
sudo systemctl daemon-reload
sudo systemctl enable airflow-webserver airflow-scheduler airflow-worker airflow-flower
sudo systemctl start airflow-webserver airflow-scheduler airflow-worker airflow-flower
```

### 8. Optional MinIO Storage

Airflow can store DAGs and logs in local storage or external object storage. If you want a self-contained environment, install MinIO separately.

## Example DAG

```bash
sudo -u airflow tee /usr/local/airflow/dags/example_dag.py > /dev/null <<'EOF'
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator

default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2024, 1, 1),
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'example_dag',
    default_args=default_args,
    description='A simple example DAG',
    schedule_interval=timedelta(days=1),
    catchup=False,
)

t1 = BashOperator(task_id='print_date', bash_command='date', dag=dag)

t2 = BashOperator(task_id='sleep', bash_command='sleep 5', dag=dag)

t1 >> t2
EOF
```

## Troubleshooting

- Confirm PostgreSQL connectivity to `metadb.example.com`
- Confirm RabbitMQ connectivity to `broker.example.com`
- Confirm Redis connectivity to `redis.example.com` if used
- Check logs in `/usr/local/airflow/logs/`
- Use `sudo systemctl status airflow-webserver airflow-scheduler airflow-worker`

## Next Steps

Proceed to [07-clickhouse](steps/07-clickhouse/) for analytical database setup.
