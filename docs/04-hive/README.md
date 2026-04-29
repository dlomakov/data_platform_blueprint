# 04. Apache Hive + MySQL Metastore

This guide covers the installation and configuration of Apache Hive with MySQL as the metastore backend.

## Overview

Apache Hive provides a SQL-like interface to data stored in HDFS. MySQL serves as the metastore database to store metadata about tables, partitions, and schemas.

## Architecture

- **Hive Metastore**: Stores metadata in MySQL
- **HiveServer2**: Provides JDBC/ODBC interface
- **Hive CLI**: Command-line interface

## Prerequisites

- Hadoop cluster
- MySQL server (separate node recommended)
- Java 8

## Node Configuration

| Component | Node | Hostname |
|-----------|------|----------|
| MySQL | db.example.com | Dedicated DB server |
| Hive | nn.example.com | NameNode |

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
EOF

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
sudo usermod -aG hadoop hive

# Create directories
sudo mkdir -p /usr/local/hive
sudo chown -R hive:hadoop /usr/local/hive

# HDFS directories
sudo -u hadoop hdfs dfs -mkdir -p /user/hive/warehouse
sudo -u hadoop hdfs dfs -mkdir -p /tmp/hive
sudo -u hadoop hdfs dfs -chown -R hive:hadoop /user/hive
sudo -u hadoop hdfs dfs -chown -R hive:hadoop /tmp/hive
sudo -u hadoop hdfs dfs -chmod 777 /tmp/hive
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
export HADOOP_HOME=/usr/local/hadoop
export HIVE_HOME=/usr/local/hive
export HIVE_CONF_DIR=/usr/local/hive/conf
EOF

# Download MySQL connector
cd /usr/local/hive/lib
wget https://repo1.maven.org/maven2/mysql/mysql-connector-java/8.0.33/mysql-connector-java-8.0.33.jar

# hive-site.xml
cat > /usr/local/hive/conf/hive-site.xml <<EOF
<configuration>
  <!-- HiveServer2 Configuration -->
  <property>
    <name>hive.server2.transport.mode</name>
    <value>binary</value>
  </property>
  <property>
    <name>hive.server2.thrift.port</name>
    <value>10000</value>
  </property>
  <property>
    <name>hive.server2.thrift.http.port</name>
    <value>10001</value>
  </property>

  <!-- Metastore Configuration -->
  <property>
    <name>hive.metastore.db.type</name>
    <value>mysql</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://db.example.com:3306/hive_metastore?createDatabaseIfNotExist=true&amp;useSSL=false&amp;serverTimezone=UTC</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.cj.jdbc.Driver</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>strong_password</value>
  </property>

  <!-- Warehouse Configuration -->
  <property>
    <name>hive.metastore.warehouse.dir</name>
    <value>/user/hive/warehouse</value>
  </property>
  <property>
    <name>hive.exec.scratchdir</name>
    <value>/tmp/hive</value>
  </property>
  <property>
    <name>hive.exec.local.scratchdir</name>
    <value>/tmp/hive</value>
  </property>

  <!-- Execution Engine -->
  <property>
    <name>hive.execution.engine</name>
    <value>spark</value>
  </property>

  <!-- Spark Integration -->
  <property>
    <name>spark.home</name>
    <value>/usr/local/spark</value>
  </property>
  <property>
    <name>spark.master</name>
    <value>yarn</value>
  </property>

  <!-- Security -->
  <property>
    <name>hive.security.authorization.enabled</name>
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

### 7. Create Systemd Services

```bash
# Metastore service
sudo tee /etc/systemd/system/hive-metastore.service > /dev/null <<EOF
[Unit]
Description=Hive Metastore
After=network.target mysql.service

[Service]
Type=simple
User=hive
Group=hadoop
Environment=HIVE_CONF_DIR=/usr/local/hive/conf
ExecStart=/usr/local/hive/bin/hive --service metastore
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

# HiveServer2 service
sudo tee /etc/systemd/system/hive-server2.service > /dev/null <<EOF
[Unit]
Description=HiveServer2
After=network.target hive-metastore.service

[Service]
Type=simple
User=hive
Group=hadoop
Environment=HIVE_CONF_DIR=/usr/local/hive/conf
ExecStart=/usr/local/hive/bin/hive --service hiveserver2
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable hive-metastore hive-server2
sudo systemctl start hive-metastore hive-server2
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

### 9. Test Hive

```bash
# Test metastore
hive -e "SHOW DATABASES;"

# Create test table
hive -e "
CREATE TABLE test_table (id INT, name STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE;

INSERT INTO test_table VALUES (1, 'test');
SELECT * FROM test_table;
"

# Test from Spark
pyspark --master yarn
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("test").enableHiveSupport().getOrCreate()
spark.sql("SHOW DATABASES").show()
spark.sql("SELECT * FROM test_table").show()
```

## Port Forwarding

- HiveServer2: 10000 (JDBC), 10002 (Web UI)

## Troubleshooting

- Check MySQL connectivity
- Verify HDFS permissions
- Ensure Java 8 is used
- Check metastore initialization logs

## Next Steps

Proceed to [05-airflow](docs/05-airflow/) for workflow orchestration setup.