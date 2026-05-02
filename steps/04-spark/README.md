# 03. Apache Spark on YARN + Jupyter Lab

This guide covers the installation and configuration of Apache Spark running on YARN with Jupyter Lab for interactive development.

## Overview

Apache Spark is a unified analytics engine for large-scale data processing. In this setup, Spark reads from Apache Ozone (S3-compatible storage) using Hive Metastore for metadata. Jupyter Lab provides an interactive development environment with PySpark and Scala kernels.

## Prerequisites

- Hadoop YARN cluster from previous step
- Python 3.8+
- Additional node for Jupyter (can be on NameNode)

## Installation Steps

### 1. Install Dependencies (All nodes)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Python and dependencies
sudo apt install -y python3 python3-pip python3-venv nodejs npm
```

### 2. Download and Install Spark

```bash
# Create directory
sudo mkdir -p /usr/local/spark
sudo chown -R hadoop:hadoop /usr/local/spark

# Download Spark (as hadoop user)
cd ~
wget https://dlcdn.apache.org/spark/spark-3.5.6/spark-3.5.6-bin-hadoop3.tgz
sudo tar -xzf spark-3.5.6-bin-hadoop3.tgz -C /usr/local/spark --strip-components 1
rm spark-3.5.6-bin-hadoop3.tgz

# Verify
/usr/local/spark/bin/spark-shell --version
```

### 3. Configure Spark Environment

```bash
# spark-env.sh
cp /usr/local/spark/conf/spark-env.sh.template /usr/local/spark/conf/spark-env.sh
cat >> /usr/local/spark/conf/spark-env.sh <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
export YARN_CONF_DIR=/usr/local/hadoop/etc/hadoop
EOF

# spark-defaults.conf
cp /usr/local/spark/conf/spark-defaults.conf.template /usr/local/spark/conf/spark-defaults.conf
cat >> /usr/local/spark/conf/spark-defaults.conf <<EOF
spark.master                     yarn
spark.yarn.queue                 default
spark.eventLog.enabled           true
spark.eventLog.dir               s3a://spark-history/applicationHistory
spark.history.fs.logDirectory    s3a://spark-history/applicationHistory
spark.driver.memory              1g
spark.serializer                org.apache.spark.serializer.KryoSerializer
spark.sql.catalogImplementation  hive
spark.hadoop.fs.s3a.endpoint     http://ozone.example.com:9000
spark.hadoop.fs.s3a.access.key   <ozone_access_key>
spark.hadoop.fs.s3a.secret.key   <ozone_secret_key>
spark.hadoop.fs.s3a.path.style.access true
EOF
```

### 4. Configure Workers (Master node only)

```bash
cat > /usr/local/spark/conf/workers <<EOF
dn1.example.com
dn2.example.com
dn3.example.com
EOF
```

### 5. Create Ozone buckets for Spark

```bash
# Create buckets for Spark history and temporary data
ozone sh volume create /spark
ozone sh bucket create /spark/history
ozone sh bucket create /spark/tmp
```

### 6. Start Spark History Server

```bash
# Start history server
/usr/local/spark/sbin/start-history-server.sh

# Create systemd service
sudo tee /etc/systemd/system/spark-history.service > /dev/null <<EOF
[Unit]
Description=Spark History Server
After=network.target hadoop.service

[Service]
Type=forking
User=hadoop
Group=hadoop
ExecStart=/usr/local/spark/sbin/start-history-server.sh
ExecStop=/usr/local/spark/sbin/stop-history-server.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable spark-history
```

### 7. Setup Jupyter Lab (Master node)

```bash
# Install Jupyter and dependencies
python3 -m pip install --upgrade pip
pip3 install jupyterhub notebook jupyterlab pyspark toree

# Install Toree kernel
jupyter toree install --spark_home=/usr/local/spark --user

# Check kernels
jupyter kernelspec list
```

### 8. Configure Jupyter

```bash
# Generate config
jupyter server --generate-config

# Configure server
cat >> ~/.jupyter/jupyter_server_config.py <<EOF
c.ServerApp.ip = '0.0.0.0'
c.ServerApp.port = 8888
c.ServerApp.allow_remote_access = True
c.ServerApp.trust_xheaders = True
c.ServerApp.token = ''
c.ServerApp.password = 'argon2:$argon2id$v=19$m=10240,t=10,p=8$...'  # Use jupyter lab password to generate
EOF

# Create environment file
cat > ~/.jupyter/jupyter.env <<EOF
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
HADOOP_HOME=/usr/local/hadoop
SPARK_HOME=/usr/local/spark
PYSPARK_PYTHON=/usr/bin/python3
HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
YARN_CONF_DIR=/usr/local/hadoop/etc/hadoop
PATH=/usr/local/spark/bin:/usr/local/hadoop/bin:$PATH
EOF
```

### 9. Create Jupyter systemd service

```bash
sudo tee /etc/systemd/system/jupyterlab.service > /dev/null <<EOF
[Unit]
Description=Jupyter Lab
After=network.target hadoop.service spark-history.service

[Service]
Type=simple
User=hadoop
Group=hadoop
WorkingDirectory=/home/hadoop
EnvironmentFile=/home/hadoop/.jupyter/jupyter.env
ExecStart=/home/hadoop/.local/bin/jupyter lab
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable jupyterlab
sudo systemctl start jupyterlab
```

### 10. Setup Nginx for Jupyter (Optional)

```bash
# Install nginx
sudo apt install -y nginx

# Configure reverse proxy
sudo tee /etc/nginx/sites-available/jupyter > /dev/null <<EOF
server {
    listen 80;
    server_name jupyter.example.com;

    location / {
        proxy_pass http://127.0.0.1:8888;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host \$host;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/jupyter /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 11. Test Spark

```bash
# Test PySpark
pyspark --master yarn --deploy-mode client

# In Python:
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("test").getOrCreate()
df = spark.createDataFrame([(1, "a"), (2, "b")], ["id", "value"])
df.show()

# Test Scala Spark
spark-shell --master yarn
val df = spark.createDataFrame(Seq((1, "a"), (2, "b"))).toDF("id", "value")
df.show()
```

## Port Forwarding

- Spark History Server: 18080
- Jupyter Lab: 8888

## Usage Examples

### PySpark in Jupyter

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("DataAnalysis") \
    .master("yarn") \
    .enableHiveSupport() \
    .getOrCreate()

# Read data from Ozone
df = spark.read.csv("s3a://data/input.csv", header=True, inferSchema=True)

# Process data
result = df.groupBy("category").count()

# Show results
result.show()

# Save to Ozone (managed by Hive)
result.write.mode("overwrite").parquet("s3a://data/output.parquet")

# Or save as Hive table
result.write.mode("overwrite").format("parquet").option("path", "s3a://data/tables/result").saveAsTable("result_table")
```

### Scala Spark

```scala
import org.apache.spark.sql.SparkSession

val spark = SparkSession.builder()
    .appName("DataAnalysis")
    .master("yarn")
    .enableHiveSupport()
    .getOrCreate()

val df = spark.read
    .option("header", "true")
    .option("inferSchema", "true")
    .csv("s3a://data/input.csv")

val result = df.groupBy("category").count()

result.show()

result.write
    .mode("overwrite")
    .parquet("s3a://data/output.parquet")
```

## Troubleshooting

- Ensure SPARK_HOME and HADOOP_HOME are set correctly
- Check YARN resource availability
- Verify HDFS permissions for /user/hadoop
- Check Spark and Jupyter logs

## Next Steps

Proceed to [05-hive](steps/05-hive/) for Hive metastore setup.