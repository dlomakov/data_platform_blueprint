# 05. Apache Airflow

This guide covers the installation and configuration of Apache Airflow for workflow orchestration.

## Overview

Apache Airflow is a platform for programmatically authoring, scheduling, and monitoring workflows. It allows you to define workflows as code, making them versionable and testable.

## Architecture

- **Web Server**: Flask-based UI for monitoring and triggering DAGs
- **Scheduler**: Monitors DAGs and triggers tasks
- **Worker**: Executes tasks (using Celery)
- **Database**: Stores metadata (PostgreSQL)
- **Message Broker**: Coordinates between components (RabbitMQ)
- **Storage**: For logs and DAGs (MinIO)

## Prerequisites

- Python 3.8+
- PostgreSQL database
- RabbitMQ message broker
- MinIO object storage

## Node Configuration

| Component | Node | Hostname |
|-----------|------|----------|
| Database | db.example.com | PostgreSQL server |
| Broker | broker.example.com | RabbitMQ server |
| Master | master.example.com | Airflow web/scheduler |
| Worker1 | worker1.example.com | Airflow worker |
| Worker2 | worker2.example.com | Airflow worker |
| Storage | storage.example.com | MinIO server |

## Installation Steps

### 1. Setup PostgreSQL Database

```bash
# Install PostgreSQL
sudo apt update
sudo apt install -y postgresql postgresql-contrib

# Configure PostgreSQL
sudo -u postgres psql <<EOF
CREATE DATABASE airflow;
CREATE USER airflow WITH PASSWORD 'strong_password';
GRANT ALL PRIVILEGES ON DATABASE airflow TO airflow;
ALTER DATABASE airflow OWNER TO airflow;
EOF

# Allow remote connections
sudo tee -a /etc/postgresql/14/main/pg_hba.conf > /dev/null <<EOF
host    airflow         airflow         master.example.com/32       scram-sha-256
host    airflow         airflow         worker1.example.com/32      scram-sha-256
host    airflow         airflow         worker2.example.com/32      scram-sha-256
EOF

sudo systemctl restart postgresql
```

### 2. Setup RabbitMQ Broker

```bash
# Install RabbitMQ
sudo apt update
sudo apt install -y rabbitmq-server

# Enable management plugin
sudo rabbitmq-plugins enable rabbitmq_management

# Create users
sudo rabbitmqctl add_user admin strong_admin_password
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"

sudo rabbitmqctl add_user airflow strong_airflow_password
sudo rabbitmqctl set_permissions -p / airflow ".*" ".*" ".*"

sudo systemctl enable rabbitmq-server
```

### 3. Setup MinIO Storage

```bash
# Install MinIO
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
sudo mv minio /usr/local/bin/

# Create directories
sudo mkdir -p /mnt/minio/data
sudo useradd -r minio -s /sbin/nologin
sudo chown -R minio:minio /mnt/minio

# Create systemd service
sudo tee /etc/systemd/system/minio.service > /dev/null <<EOF
[Unit]
Description=MinIO
After=network.target

[Service]
User=minio
Group=minio
Type=simple
ExecStart=/usr/local/bin/minio server --address ":9000" --console-address ":9001" /mnt/minio/data
Restart=always
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable minio
sudo systemctl start minio

# Set credentials
sudo tee /etc/default/minio > /dev/null <<EOF
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=strong_minio_password
MINIO_VOLUMES="/mnt/minio/data"
EOF
```

### 4. Setup Airflow (All nodes)

```bash
# Install dependencies
sudo apt update
sudo apt install -y python3 python3-pip python3-venv

# Create airflow user
sudo adduser airflow --disabled-password --gecos ""
sudo usermod -aG sudo airflow

# Setup directories
sudo mkdir -p /usr/local/airflow/{dags,plugins,logs}
sudo chown -R airflow:airflow /usr/local/airflow

# Configure environment
sudo -u airflow tee /usr/local/airflow/.env > /dev/null <<EOF
AIRFLOW_HOME=/usr/local/airflow
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CORE__LOAD_EXAMPLES=False
AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql+psycopg2://airflow:strong_password@db.example.com:5432/airflow
AIRFLOW__CELERY__BROKER_URL=amqp://airflow:strong_airflow_password@broker.example.com:5672/
AIRFLOW__CELERY__RESULT_BACKEND=db+postgresql+psycopg2://airflow:strong_password@db.example.com:5432/airflow
AIRFLOW__WEBSERVER__SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))")
AIRFLOW__WEBSERVER__DEFAULT_UI_TIMEZONE=Europe/Moscow
EOF
```

### 5. Install Airflow (All nodes)

```bash
# As airflow user
sudo -u airflow bash <<EOF
cd /usr/local/airflow
python3 -m venv .airflowenv
source .airflowenv/bin/activate
pip install --upgrade pip
pip install "apache-airflow[celery,postgres,rabbitmq,crypto]==2.10.5" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.10.5/constraints-3.10.txt"
EOF
```

### 6. Initialize Database (Master node only)

```bash
# As airflow user on master
source /usr/local/airflow/.airflowenv/bin/activate
export AIRFLOW_HOME=/usr/local/airflow
set -a
source /usr/local/airflow/.env
set +a

airflow db init

# Create admin user
airflow users create \
  --username admin \
  --firstname Admin \
  --lastname User \
  --role Admin \
  --email admin@example.com \
  --password strong_admin_password
```

### 7. Configure Services

```bash
# Webserver service (Master)
sudo tee /etc/systemd/system/airflow-webserver.service > /dev/null <<EOF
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

# Scheduler service (Master)
sudo tee /etc/systemd/system/airflow-scheduler.service > /dev/null <<EOF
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

# Worker service (Worker nodes)
sudo tee /etc/systemd/system/airflow-worker.service > /dev/null <<EOF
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

# Flower service (Master, optional)
sudo tee /etc/systemd/system/airflow-flower.service > /dev/null <<EOF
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

### 8. Start Services

```bash
# On master
sudo systemctl daemon-reload
sudo systemctl enable airflow-webserver airflow-scheduler airflow-flower
sudo systemctl start airflow-webserver airflow-scheduler airflow-flower

# On workers
sudo systemctl daemon-reload
sudo systemctl enable airflow-worker
sudo systemctl start airflow-worker
```

### 9. Create Sample DAG

```bash
# As airflow user on master
cat > /usr/local/airflow/dags/example_dag.py <<EOF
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

task1 = BashOperator(
    task_id='print_date',
    bash_command='date',
    dag=dag,
)

task2 = BashOperator(
    task_id='sleep',
    bash_command='sleep 5',
    dag=dag,
)

task1 >> task2
EOF
```

## Port Forwarding

- Airflow Web UI: 8080
- RabbitMQ Management: 15672
- MinIO API: 9000, Console: 9001
- Flower (Celery monitoring): 5555

## Usage

1. Access Airflow UI at http://master.example.com:8080
2. Login with admin/strong_admin_password
3. Enable the example DAG
4. Monitor task execution

## Integration with Spark/Hive

```python
# Example DAG with Spark
from airflow import DAG
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

dag = DAG(
    'spark_processing',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@daily',
    catchup=False,
)

spark_submit = BashOperator(
    task_id='run_spark_job',
    bash_command='spark-submit --master yarn --deploy-mode cluster /path/to/job.py',
    dag=dag,
)
```

## Troubleshooting

- Check database connectivity
- Verify RabbitMQ credentials
- Ensure all nodes have correct time synchronization
- Check Airflow logs in /usr/local/airflow/logs/

## Next Steps

Proceed to [06-clickhouse](docs/06-clickhouse/) for analytical database setup.