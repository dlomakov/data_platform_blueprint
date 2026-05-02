# 04. Hive Metastore for Spark + Ozone

This guide covers the installation and configuration of Hive Metastore as a centralized metadata catalog for Spark and Ozone.

## Overview

Hive Metastore is a metadata service that stores information about tables, schemas, partitions, and their locations. In this setup:
- **Metastore**: Stores metadata in MySQL database
- **Data Storage**: Files live in Ozone (S3-compatible)
- **Query Engine**: Spark uses Hive Metastore to understand table schemas
- **No Hive SQL Engine**: We don't need HiveServer2, just the metadata service

## Why Hive Metastore?

- **Centralized Metadata**: Single source of truth for table schemas
- **Spark Integration**: Spark can read/write managed tables with Hive support
- **Data Governance**: Track data lineage and ownership
- **SQL-like Interface**: Define tables with SQL DDL statements
- **Partition Pruning**: Optimize queries by skipping unnecessary data

## Prerequisites

- Ozone cluster (running)
- MySQL server (separate node recommended)
- Java 8

## Node Configuration

| Component | Node | Hostname |
|-----------|------|----------|
| MySQL | db.example.com | Dedicated DB server |
| Hive Metastore | metastore.example.com | Metastore server |

## Installation Steps

### 1. Setup MySQL Server

```bash
# Install MySQL
sudo apt update
sudo apt install -y mysql-server

# Secure installation
sudo mysql_secure_installation

# Configure MySQL
sudo tee -a /etc/mysql/mysql.conf.d/mysqld.cnf > /dev/null <<EOF
[mysqld]
bind-address = 0.0.0.0
default-authentication-plugin = mysql_native_password
sudo systemctl restart mysql

# Create Hive database and user
sudo mysql -u root -p <<EOF
CREATE DATABASE hive_metastore;
CREATE USER 'hive'@'%' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON hive_metastore.* TO 'hive'@'%';
FLUSH PRIVILEGES;
EOF

# Test connection
mysql -h db.example.com -u hive -p hive_metastore
```

### 2. Setup Hive User and Directories

```bash
# Create hive user
sudo adduser hive --disabled-password --gecos ""

# Create directories
sudo mkdir -p /usr/local/hive
sudo chown -R hive:hive /usr/local/hive

# Create Ozone warehouse bucket (if not exists)
# This will be done via Ozone CLI or S3 API
# ozone sh bucket create /hive-warehouse
```

### 3. Download and Install Hive

```bash
# As hive user
cd ~
wget https://archive.apache.org/dist/hive/hive-3.1.3/apache-hive-3.1.3-bin.tar.gz
tar -xzf apache-hive-3.1.3-bin.tar.gz -C /usr/local/hive --strip-components 1
rm apache-hive-3.1.3-bin.tar.gz
```

### 4. Configure Environment

```bash
# As hive user
cat >> ~/.bashrc <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export SPARK_HOME=/usr/local/spark
export HIVE_HOME=/usr/local/hive
export HIVE_CONF_DIR=/usr/local/hive/conf
export PATH="\$PATH:/usr/local/hadoop/bin:/usr/local/spark/bin:/usr/local/hive/bin"
EOF
source ~/.bashrc

# Global environment
sudo tee /etc/profile.d/hive.sh > /dev/null <<EOF
export HIVE_HOME=/usr/local/hive
export HIVE_CONF_DIR=/usr/local/hive/conf
export PATH="\$PATH:/usr/local/hive/bin"
EOF
```

### 5. Configure Hive

```bash
# hive-env.sh
cp /usr/local/hive/conf/hive-env.sh.template /usr/local/hive/conf/hive-env.sh
cat >> /usr/local/hive/conf/hive-env.sh <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HIVE_HOME=/usr/local/hive
export HIVE_CONF_DIR=/usr/local/hive/conf
EOF

# Download MySQL connector
cd /usr/local/hive/lib
wget https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.33/mysql-connector-java-8.0.33.jar

# hive-site.xml
cat > /usr/local/hive/conf/hive-site.xml <<EOF
<configuration>
  <!-- Metastore Configuration -->
  <property>
    <name>hive.metastore.db.type</name>
    <value>mysql</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://db.example.com:3306/hive_metastore?createDatabaseIfNotExist=true</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>strong_password</value>
  </property>

  <!-- Warehouse Configuration (Ozone) -->
  <property>
    <name>hive.metastore.warehouse.dir</name>
    <value>s3a://hive-warehouse/</value>
  </property>
  <property>
    <name>hive.metastore.warehouse.external.dir</name>
    <value>s3a://hive-external/</value>
  </property>

  <!-- S3 Configuration for Ozone -->
  <property>
    <name>fs.s3a.endpoint</name>
    <value>http://ozone.example.com:9878</value>
  </property>
  <property>
    <name>fs.s3a.access.key</name>
    <value>your_access_key</value>
  </property>
  <property>
    <name>fs.s3a.secret.key</name>
    <value>your_secret_key</value>
  </property>
  <property>
    <name>fs.s3a.path.style.access</name>
    <value>true</value>
  </property>

  <!-- Metastore Server Configuration -->
  <property>
    <name>hive.metastore.uris</name>
    <value>thrift://metastore.example.com:9083</value>
  </property>
  <property>
    <name>hive.metastore.schema.verification</name>
    <value>false</value>
  </property>
</configuration>
EOF
  <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://db.example.com:3306/hive_metastore?createDatabaseIfNotExist=true</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>strong_password</value>
  </property>

  <!-- Warehouse Configuration (Ozone) -->
  <property>
    <name>hive.metastore.warehouse.dir</name>
    <value>s3a://hive-warehouse/</value>
  </property>
  <property>
    <name>hive.metastore.warehouse.external.dir</name>
    <value>s3a://hive-external/</value>
  </property>

  <!-- S3 Configuration for Ozone -->
  <property>
    <name>fs.s3a.endpoint</name>
    <value>http://ozone.example.com:9878</value>
  </property>
  <property>
    <name>fs.s3a.access.key</name>
    <value>your_access_key</value>
  </property>
  <property>
    <name>fs.s3a.secret.key</name>
    <value>your_secret_key</value>
  </property>
  <property>
    <name>fs.s3a.path.style.access</name>
    <value>true</value>
  </property>

  <!-- Metastore Server Configuration -->
  <property>
    <name>hive.metastore.uris</name>
    <value>thrift://metastore.example.com:9083</value>
  </property>
  <property>
    <name>hive.metastore.schema.verification</name>
    <value>false</value>
  </property>
</configuration>
EOF

# hive-log4j2.properties
cp /usr/local/hive/conf/hive-log4j2.properties.template /usr/local/hive/conf/hive-log4j2.properties
sed -i 's|property.hive.log.dir.*|property.hive.log.dir = /usr/local/hive/logs|' /usr/local/hive/conf/hive-log4j2.properties
```

### 6. Initialize Metastore Schema

```bash
# Initialize database schema
cd /usr/local/hive/bin
schematool -dbType mysql -initSchema
```

### 7. Create Systemd Service

```bash
# Metastore service
sudo tee /etc/systemd/system/hive-metastore.service > /dev/null <<EOF
[Unit]
Description=Hive Metastore
After=network.target mysql.service

[Service]
Type=simple
User=hive
Group=hive
Environment=HIVE_CONF_DIR=/usr/local/hive/conf
ExecStart=/usr/local/hive/bin/hive --service metastore
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable hive-metastore
sudo systemctl start hive-metastore
```

### 8. Update Spark Configuration

```bash
# Add to spark-defaults.conf
cat >> /usr/local/spark/conf/spark-defaults.conf <<EOF
spark.sql.catalogImplementation    hive
spark.hadoop.hive.metastore.uris   thrift://nn.example.com:9083
EOF

# Copy hive-site.xml to Spark
cp /usr/local/hive/conf/hive-site.xml /usr/local/spark/conf/
```

### 8. Test Metastore

```bash
# Test metastore connection from Spark
pyspark --master yarn
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("test").enableHiveSupport().getOrCreate()

# Create database
spark.sql("CREATE DATABASE IF NOT EXISTS test_db")

# Create table
spark.sql("""
CREATE TABLE test_db.test_table (id INT, name STRING)
USING parquet
LOCATION 's3a://hive-warehouse/test_db.db/test_table'
""")

# Insert data
spark.sql("INSERT INTO test_db.test_table VALUES (1, 'test')")

# Query data
spark.sql("SELECT * FROM test_db.test_table").show()

# Verify metastore stores metadata
spark.sql("SHOW TABLES IN test_db").show()
```

## Port Forwarding

- Metastore: 9083 (Thrift)

## Troubleshooting

- Check MySQL connectivity: `mysql -h db.example.com -u hive -p hive_metastore`
- Verify Ozone S3 access: Test with AWS CLI configured for Ozone
- Ensure Java 8 is used: `java -version`
- Check metastore logs: `journalctl -u hive-metastore -f`

## Next Steps

Proceed to [06-airflow](steps/06-airflow/) for workflow orchestration setup.