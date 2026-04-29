# 02. YARN Cluster Setup

This guide covers the installation and configuration of Apache Hadoop YARN cluster for resource management and job scheduling.

## Overview

YARN (Yet Another Resource Negotiator) is Hadoop's resource management layer that allows multiple data processing engines to share cluster resources.

## Cluster Topology

- **NameNode**: Manages HDFS namespace and metadata
- **DataNode**: Stores actual data blocks
- **ResourceManager**: Manages cluster resources
- **NodeManager**: Manages resources on individual nodes

## Prerequisites

- 4 Ubuntu 20.04 instances
- Java 8 (for Hadoop 3.1.3 compatibility)
- SSH key-based authentication

## Node Configuration

| Role | Hostname | IP | Specs |
|------|----------|----|-------|
| NameNode | nn.example.com | 10.0.1.1 | 2 vCPU, 8GB RAM, 50GB HDD |
| DataNode1 | dn1.example.com | 10.0.1.2 | 2 vCPU, 4GB RAM, 20GB HDD |
| DataNode2 | dn2.example.com | 10.0.1.3 | 2 vCPU, 4GB RAM, 20GB HDD |
| DataNode3 | dn3.example.com | 10.0.1.4 | 2 vCPU, 4GB RAM, 20GB HDD |

## Installation Steps

### 1. Initial Setup (All Nodes)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Java 8
sudo apt install -y openjdk-8-jdk
java -version

# Set timezone
sudo timedatectl set-timezone Europe/Moscow

# Disable SWAP
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Configure /etc/hosts
sudo tee -a /etc/hosts > /dev/null <<EOF
10.0.1.1 nn.example.com nn
10.0.1.2 dn1.example.com dn1
10.0.1.3 dn2.example.com dn2
10.0.1.4 dn3.example.com dn3
EOF

# Test connectivity
for host in nn dn1 dn2 dn3; do ping -c 1 $host; done
```

### 2. Create Hadoop User

```bash
# Create hadoop user
sudo adduser hadoop --disabled-password --gecos ""
sudo usermod -aG sudo hadoop

# Setup SSH keys (from local machine)
ssh-keygen -t rsa -f ~/.ssh/hadoop
for host in nn dn1 dn2 dn3; do
  ssh-copy-id -i ~/.ssh/hadoop.pub hadoop@$host
done
```

### 3. Download and Install Hadoop

```bash
# As hadoop user
cd ~
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.1.3/hadoop-3.1.3.tar.gz
sudo tar -xzf hadoop-3.1.3.tar.gz -C /usr/local
sudo ln -s /usr/local/hadoop-3.1.3 /usr/local/hadoop
sudo chown -R hadoop:hadoop /usr/local/hadoop*
```

### 4. Configure Environment

```bash
# As hadoop user
cat >> ~/.bashrc <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
export HADOOP_MAPRED_HOME=/usr/local/hadoop
export YARN_HOME=/usr/local/hadoop
export PATH="\$PATH:/usr/local/hadoop/bin:/usr/local/hadoop/sbin"
EOF
source ~/.bashrc

# Global environment
sudo tee /etc/profile.d/hadoop.sh > /dev/null <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=/usr/local/hadoop
export PATH="\$PATH:/usr/local/hadoop/bin:/usr/local/hadoop/sbin"
EOF
```

### 5. Configure Hadoop (All Nodes)

```bash
# hadoop-env.sh
sudo tee /usr/local/hadoop/etc/hadoop/hadoop-env.sh > /dev/null <<EOF
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
EOF

# core-site.xml
sudo tee /usr/local/hadoop/etc/hadoop/core-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://nn.example.com:8020</value>
  </property>
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/data/hdfs/tmp</value>
  </property>
  <property>
    <name>hadoop.http.staticuser.user</name>
    <value>hadoop</value>
  </property>
  <property>
    <name>io.file.buffer.size</name>
    <value>65536</value>
  </property>
</configuration>
EOF

# hdfs-site.xml
sudo tee /usr/local/hadoop/etc/hadoop/hdfs-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/data/hdfs/nn</value>
  </property>
  <property>
    <name>dfs.namenode.checkpoint.dir</name>
    <value>/data/hdfs/snn</value>
  </property>
  <property>
    <name>dfs.client.use.datanode.hostname</name>
    <value>true</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/data/hdfs/dn</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>3</value>
  </property>
  <property>
    <name>dfs.blocksize</name>
    <value>134217728</value>
  </property>
  <property>
    <name>dfs.namenode.accesstime.precision</name>
    <value>0</value>
  </property>
</configuration>
EOF

# mapred-site.xml
sudo tee /usr/local/hadoop/etc/hadoop/mapred-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
  <property>
    <name>mapreduce.jobhistory.address</name>
    <value>nn.example.com:10020</value>
  </property>
  <property>
    <name>mapreduce.jobhistory.webapp.address</name>
    <value>nn.example.com:19888</value>
  </property>
  <property>
    <name>mapreduce.map.memory.mb</name>
    <value>1024</value>
  </property>
  <property>
    <name>mapreduce.reduce.memory.mb</name>
    <value>1536</value>
  </property>
  <property>
    <name>mapreduce.map.java.opts</name>
    <value>-Xmx768m</value>
  </property>
  <property>
    <name>mapreduce.reduce.java.opts</name>
    <value>-Xmx1280m</value>
  </property>
  <property>
    <name>mapreduce.task.io.sort.mb</name>
    <value>256</value>
  </property>
  <property>
    <name>mapreduce.task.io.sort.factor</name>
    <value>64</value>
  </property>
  <property>
    <name>mapreduce.reduce.shuffle.parallelcopies</name>
    <value>20</value>
  </property>
  <property>
    <name>mapreduce.job.ubertask.enable</name>
    <value>true</value>
  </property>
  <property>
    <name>mapreduce.job.ubertask.maxmaps</name>
    <value>4</value>
  </property>
  <property>
    <name>mapreduce.map.output.compress</name>
    <value>true</value>
  </property>
  <property>
    <name>mapreduce.map.output.compress.codec</name>
    <value>org.apache.hadoop.io.compress.SnappyCodec</value>
  </property>
</configuration>
EOF

# yarn-site.xml
sudo tee /usr/local/hadoop/etc/hadoop/yarn-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-services.mapreduce_shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
  <property>
    <name>yarn.resourcemanager.hostname</name>
    <value>nn.example.com</value>
  </property>
  <property>
    <name>yarn.resourcemanager.address</name>
    <value>nn.example.com:8032</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.address</name>
    <value>nn.example.com:8030</value>
  </property>
  <property>
    <name>yarn.resourcemanager.resource-tracker.address</name>
    <value>nn.example.com:8031</value>
  </property>
  <property>
    <name>yarn.resourcemanager.admin.address</name>
    <value>nn.example.com:8033</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.class</name>
    <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value>
  </property>
  <property>
    <name>yarn.nodemanager.resource.memory-mb</name>
    <value>3072</value>
  </property>
  <property>
    <name>yarn.scheduler.maximum-allocation-mb</name>
    <value>3072</value>
  </property>
  <property>
    <name>yarn.scheduler.minimum-allocation-mb</name>
    <value>512</value>
  </property>
  <property>
    <name>yarn.nodemanager.resource.cpu-vcores</name>
    <value>2</value>
  </property>
  <property>
    <name>yarn.scheduler.maximum-allocation-vcores</name>
    <value>2</value>
  </property>
  <property>
    <name>yarn.nodemanager.pmem-check-enabled</name>
    <value>false</value>
  </property>
  <property>
    <name>yarn.nodemanager.vmem-check-enabled</name>
    <value>false</value>
  </property>
  <property>
    <name>yarn.log-aggregation-enable</name>
    <value>true</value>
  </property>
  <property>
    <name>yarn.nodemanager.remote-app-log-dir</name>
    <value>/tmp/logs</value>
  </property>
  <property>
    <name>yarn.nodemanager.local-dirs</name>
    <value>/data/yarn/local</value>
  </property>
  <property>
    <name>yarn.nodemanager.log-dirs</name>
    <value>/data/yarn/logs</value>
  </property>
</configuration>
EOF
```

### 6. Configure Workers (NameNode only)

```bash
# workers file
sudo tee /usr/local/hadoop/etc/hadoop/workers > /dev/null <<EOF
dn1.example.com
dn2.example.com
dn3.example.com
EOF
```

### 7. Create Directories

```bash
# On NameNode
sudo mkdir -p /data/hdfs /data/yarn
sudo chown -R hadoop:hadoop /data

# On all DataNodes
sudo mkdir -p /data/hdfs /data/yarn
sudo chown -R hadoop:hadoop /data
```

### 8. Format and Start Cluster

```bash
# Format NameNode (NameNode only)
hdfs namenode -format

# Start HDFS
start-dfs.sh

# Start YARN
start-yarn.sh
```

### 9. Create systemd Service (NameNode)

```bash
sudo tee /etc/systemd/system/hadoop.service > /dev/null <<EOF
[Unit]
Description=Hadoop HDFS and YARN
After=network.target

[Service]
Type=forking
User=hadoop
Group=hadoop
ExecStart=/usr/local/hadoop/sbin/start-all.sh
ExecStop=/usr/local/hadoop/sbin/stop-all.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable hadoop
```

### 10. Verification

```bash
# Check processes
jps

# Test HDFS
hdfs dfs -mkdir /test
echo "Hello HDFS" | hdfs dfs -put - /test/hello.txt
hdfs dfs -cat /test/hello.txt

# Check YARN UI at http://nn.example.com:8088
```

## Port Forwarding

Configure port forwarding for external access:
- NameNode UI: 9870
- YARN UI: 8088

## Troubleshooting

- Ensure SSH key authentication works
- Check Java version (must be 8 for Hadoop 3.1.3)
- Verify /etc/hosts configuration
- Check logs in $HADOOP_HOME/logs/

## Next Steps

Proceed to [03-spark](docs/03-spark/) for Spark installation.