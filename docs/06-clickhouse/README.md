# 06. ClickHouse Serving Layer

This guide covers the installation and configuration of ClickHouse as a high-performance analytical database for BI workloads.

## Overview

ClickHouse is a column-oriented database management system (DBMS) for online analytical processing (OLAP). It allows generating analytical reports in real-time using SQL queries.

## Architecture

- **ZooKeeper**: Coordinates cluster operations
- **ClickHouse Cluster**: Distributed across multiple nodes
- **Shards**: Horizontal partitions of data
- **Replicas**: Copies of shards for high availability

## Prerequisites

- Ubuntu 20.04
- ZooKeeper ensemble (3 nodes recommended)
- Network connectivity between nodes

## Node Configuration

| Role | Nodes | Hostname Pattern |
|------|-------|------------------|
| ZooKeeper | 3 | zk1, zk2, zk3 |
| ClickHouse | 4 | ch1, ch2, ch3, ch4 |

## Installation Steps

### 1. Setup ZooKeeper Ensemble

```bash
# On all ZooKeeper nodes
sudo apt update
sudo apt install -y openjdk-8-jdk

# Create zookeeper user
sudo adduser zookeeper --disabled-password --gecos ""
sudo usermod -aG sudo zookeeper

# Create directories
sudo mkdir -p /usr/local/zookeeper /var/lib/zookeeper /var/log/zookeeper
sudo chown -R zookeeper:zookeeper /usr/local/zookeeper /var/lib/zookeeper /var/log/zookeeper

# Download ZooKeeper
sudo -u zookeeper wget https://archive.apache.org/dist/zookeeper/zookeeper-3.6.4/apache-zookeeper-3.6.4-bin.tar.gz
sudo -u zookeeper tar -xzf apache-zookeeper-3.6.4-bin.tar.gz -C /usr/local/zookeeper --strip-components 1

# Configure zoo.cfg
sudo -u zookeeper tee /usr/local/zookeeper/conf/zoo.cfg > /dev/null <<EOF
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/var/lib/zookeeper
clientPort=2181
autopurge.snapRetainCount=5
autopurge.purgeInterval=24
server.1=zk1.example.com:2888:3888
server.2=zk2.example.com:2888:3888
server.3=zk3.example.com:2888:3888
EOF

# Set myid (unique per node)
echo "1" | sudo tee /var/lib/zookeeper/myid  # Change 1,2,3 per node

# Create systemd service
sudo tee /etc/systemd/system/zookeeper.service > /dev/null <<EOF
[Unit]
Description=Apache ZooKeeper
After=network.target

[Service]
User=zookeeper
Group=zookeeper
Type=simple
ExecStart=/usr/local/zookeeper/bin/zkServer.sh start-foreground /usr/local/zookeeper/conf/zoo.cfg
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable zookeeper
sudo systemctl start zookeeper
```

### 2. Setup ClickHouse

```bash
# On all ClickHouse nodes
sudo apt update

# Add ClickHouse repository
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' | sudo gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main" | sudo tee /etc/apt/sources.list.d/clickhouse.list

sudo apt update
sudo apt install -y clickhouse-server clickhouse-client

# Create clickhouse user
sudo adduser clickhouse --disabled-password --gecos ""
sudo usermod -aG sudo clickhouse
```

### 3. Configure ClickHouse

```bash
# listen.xml - Allow connections
sudo tee /etc/clickhouse-server/config.d/listen.xml > /dev/null <<EOF
<clickhouse>
  <listen_host>0.0.0.0</listen_host>
</clickhouse>
EOF

# zookeeper.xml - ZooKeeper connection
sudo tee /etc/clickhouse-server/config.d/zookeeper.xml > /dev/null <<EOF
<clickhouse>
  <zookeeper>
    <node>
      <host>zk1.example.com</host>
      <port>2181</port>
    </node>
    <node>
      <host>zk2.example.com</host>
      <port>2181</port>
    </node>
    <node>
      <host>zk3.example.com</host>
      <port>2181</port>
    </node>
  </zookeeper>
</clickhouse>
EOF

# macros.xml - Node identification (unique per node)
# For ch1
sudo tee /etc/clickhouse-server/config.d/macros.xml > /dev/null <<EOF
<clickhouse>
  <macros>
    <cluster>production</cluster>
    <shard>01</shard>
    <replica>ch1.example.com</replica>
  </macros>
</clickhouse>
EOF

# For ch2
sudo tee /etc/clickhouse-server/config.d/macros.xml > /dev/null <<EOF
<clickhouse>
  <macros>
    <cluster>production</cluster>
    <shard>01</shard>
    <replica>ch2.example.com</replica>
  </macros>
</clickhouse>
EOF

# For ch3
sudo tee /etc/clickhouse-server/config.d/macros.xml > /dev/null <<EOF
<clickhouse>
  <macros>
    <cluster>production</cluster>
    <shard>02</shard>
    <replica>ch3.example.com</replica>
  </macros>
</clickhouse>
EOF

# For ch4
sudo tee /etc/clickhouse-server/config.d/macros.xml > /dev/null <<EOF
<clickhouse>
  <macros>
    <cluster>production</cluster>
    <shard>02</shard>
    <replica>ch4.example.com</replica>
  </macros>
</clickhouse>
EOF

# remote_servers.xml - Cluster topology
sudo tee /etc/clickhouse-server/config.d/remote_servers.xml > /dev/null <<EOF
<clickhouse>
  <remote_servers>
    <production>
      <shard>
        <internal_replication>true</internal_replication>
        <replica>
          <host>ch1.example.com</host>
          <port>9000</port>
        </replica>
        <replica>
          <host>ch2.example.com</host>
          <port>9000</port>
        </replica>
      </shard>
      <shard>
        <internal_replication>true</internal_replication>
        <replica>
          <host>ch3.example.com</host>
          <port>9000</port>
        </replica>
        <replica>
          <host>ch4.example.com</host>
          <port>9000</port>
        </replica>
      </shard>
    </production>
  </remote_servers>
</clickhouse>
EOF

# users.xml - User configuration
sudo tee /etc/clickhouse-server/users.d/app.xml > /dev/null <<EOF
<clickhouse>
  <users>
    <app>
      <password>strong_password</password>
      <networks>
        <ip>0.0.0.0/0</ip>
      </networks>
      <profile>default</profile>
      <quota>default</quota>
    </app>
  </users>
</clickhouse>
EOF
```

### 4. Start ClickHouse

```bash
# Start services
sudo systemctl daemon-reload
sudo systemctl enable clickhouse-server
sudo systemctl start clickhouse-server

# Check status
sudo systemctl status clickhouse-server
```

### 5. Test Cluster

```bash
# Connect to ClickHouse
clickhouse-client -h ch1.example.com -u app --password strong_password

# Create test database
CREATE DATABASE test ON CLUSTER production;

# Create distributed table
CREATE TABLE test.events_local (
    date Date,
    user_id UInt32,
    event String
) ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')
PARTITION BY toYYYYMM(date)
ORDER BY (date, user_id);

CREATE TABLE test.events AS test.events_local
ENGINE = Distributed(production, test, events_local, rand());

# Insert test data
INSERT INTO test.events VALUES ('2024-01-01', 1, 'login'), ('2024-01-01', 2, 'signup');

# Query data
SELECT * FROM test.events;
```

## Integration with Superset

```sql
-- Create user for Superset
CREATE USER superset IDENTIFIED BY 'superset_password';

-- Grant permissions
GRANT SELECT ON test.* TO superset;

-- Create database for BI
CREATE DATABASE bi ON CLUSTER production;
```

## Performance Tuning

```xml
<!-- Add to config.d/perf.xml -->
<clickhouse>
  <max_threads>16</max_threads>
  <max_memory_usage>32000000000</max_memory_usage>
  <merge_max_block_size>8192</merge_max_block_size>
  <merge_pool_size>16</merge_pool_size>
</clickhouse>
```

## Monitoring

```bash
# System tables for monitoring
SELECT * FROM system.clusters;
SELECT * FROM system.replicas;
SELECT * FROM system.parts;
SELECT * FROM system.merges;
```

## Backup and Recovery

```bash
# Backup
clickhouse-client -q "BACKUP TABLE test.events TO S3('https://minio.example.com:9000/backups/events.zip', 'access_key', 'secret_key')"

# Restore
clickhouse-client -q "RESTORE TABLE test.events FROM S3('https://minio.example.com:9000/backups/events.zip', 'access_key', 'secret_key')"
```

## Troubleshooting

- Check ZooKeeper connectivity
- Verify cluster configuration consistency
- Monitor system tables for issues
- Check ClickHouse logs in /var/log/clickhouse-server/

## Next Steps

The data platform blueprint is now complete. For BI dashboarding, consider integrating Apache Superset with ClickHouse as the data source.