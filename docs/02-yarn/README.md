# 02. YARN Cluster Setup

This guide covers the installation and configuration of Apache YARN (Yet Another Resource Negotiator) for resource management and cluster coordination.

## Overview

YARN is Hadoop's resource management layer that enables multiple data processing engines (like Spark) to share cluster resources efficiently. In this setup, YARN is used primarily for managing Spark job execution.

## Why YARN?

- **Resource Management**: Allocate CPU and memory to Spark jobs
- **Multi-tenancy**: Share cluster resources between multiple users
- **High Availability**: Built-in HA support for production deployments
- **Job Scheduling**: Fair or capacity schedulers for workload balancing

## Cluster Topology

- **ResourceManager**: Central resource allocation authority
- **NodeManager**: Runs on each worker node, manages local resources
- **ApplicationMaster**: Per-application component coordinating execution

## Prerequisites

- 4 Ubuntu 20.04 instances
- Java 8 (for Hadoop 3.1.3 compatibility)
- SSH key-based authentication

## Node Configuration

| Role | Hostname | IP | Specs |
|------|----------|----|-------|
| ResourceManager | rm.example.com | 10.0.1.1 | 2 vCPU, 8GB RAM, 50GB HDD |
| NodeManager1 | nm1.example.com | 10.0.1.2 | 2 vCPU, 4GB RAM, 20GB HDD |
| NodeManager2 | nm2.example.com | 10.0.1.3 | 2 vCPU, 4GB RAM, 20GB HDD |
| NodeManager3 | nm3.example.com | 10.0.1.4 | 2 vCPU, 4GB RAM, 20GB HDD |

## Installation Steps

### 1. Initial Setup (All Nodes)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Java 8 (required for Hadoop 3.1.3)
sudo apt install -y openjdk-8-jdk
java -version

# Set timezone
sudo timedatectl set-timezone Europe/Moscow

# Disable SWAP
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Configure /etc/hosts
sudo tee -a /etc/hosts > /dev/null <<EOF
10.0.1.1 rm.example.com rm
10.0.1.2 nm1.example.com nm1
10.0.1.3 nm2.example.com nm2
10.0.1.4 nm3.example.com nm3
EOF

# Test connectivity
for host in rm nm1 nm2 nm3; do ping -c 1 $host; done
```

### 2. Create Hadoop User

```bash
# Create hadoop user
sudo adduser hadoop --disabled-password --gecos ""
sudo usermod -aG sudo hadoop

# Setup SSH keys (from local machine)
ssh-keygen -t rsa -f ~/.ssh/hadoop -N ""
for host in rm nm1 nm2 nm3; do
  ssh-copy-id -i ~/.ssh/hadoop.pub hadoop@$host
done
```

### 3. Download and Install Minimal Hadoop for YARN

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

# core-site.xml - minimal configuration
sudo tee /usr/local/hadoop/etc/hadoop/core-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/data/hadoop/tmp</value>
  </property>
  <property>
    <name>io.file.buffer.size</name>
    <value>65536</value>
  </property>
</configuration>
EOF

# mapred-site.xml - minimal configuration
sudo tee /usr/local/hadoop/etc/hadoop/mapred-site.xml > /dev/null <<EOF
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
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
</configuration>
EOF

# yarn-site.xml - YARN configuration
sudo tee /usr/local/hadoop/etc/hadoop/yarn-site.xml > /dev/null <<EOF
<configuration>
  <!-- ResourceManager Configuration -->
  <property>
    <name>yarn.resourcemanager.hostname</name>
    <value>rm.example.com</value>
  </property>
  <property>
    <name>yarn.resourcemanager.address</name>
    <value>rm.example.com:8032</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.address</name>
    <value>rm.example.com:8030</value>
  </property>
  <property>
    <name>yarn.resourcemanager.resource-tracker.address</name>
    <value>rm.example.com:8031</value>
  </property>
  <property>
    <name>yarn.resourcemanager.admin.address</name>
    <value>rm.example.com:8033</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.class</name>
    <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value>
  </property>

  <!-- NodeManager Configuration -->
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

  <!-- Auxiliary Services -->
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-services.mapreduce_shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>

  <!-- Memory and VM Checks (disable for Spark) -->
  <property>
    <name>yarn.nodemanager.pmem-check-enabled</name>
    <value>false</value>
  </property>
  <property>
    <name>yarn.nodemanager.vmem-check-enabled</name>
    <value>false</value>
  </property>

  <!-- Local and Log Directories -->
  <property>
    <name>yarn.nodemanager.local-dirs</name>
    <value>/data/yarn/local</value>
  </property>
  <property>
    <name>yarn.nodemanager.log-dirs</name>
    <value>/data/yarn/logs</value>
  </property>

  <!-- Logging -->
  <property>
    <name>yarn.log-aggregation-enable</name>
    <value>true</value>
  </property>
  <property>
    <name>yarn.nodemanager.remote-app-log-dir</name>
    <value>/tmp/logs</value>
  </property>
</configuration>
EOF
```

### 6. Create Directories

```bash
# On all nodes
sudo mkdir -p /data/hadoop /data/yarn
sudo chown -R hadoop:hadoop /data
```

### 7. Start YARN Services

```bash
# On ResourceManager node
start-yarn.sh

# Verify ResourceManager is running
jps | grep ResourceManager
```

### 8. Create systemd Service (ResourceManager)

```bash
sudo tee /etc/systemd/system/yarn.service > /dev/null <<EOF
[Unit]
Description=YARN Cluster
After=network.target

[Service]
Type=forking
User=hadoop
Group=hadoop
ExecStart=/usr/local/hadoop/sbin/start-yarn.sh
ExecStop=/usr/local/hadoop/sbin/stop-yarn.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable yarn
sudo systemctl start yarn
```

### 9. Verification

```bash
# Check YARN status
echo "YARN Applications:" && yarn application -list

# Check node status
yarn node -list -all

# Check cluster resource usage
yarn top

# Check YARN UI (ResourceManager port 8088)
curl http://rm.example.com:8088/ui2
```

## Port Forwarding

- ResourceManager Web UI: 8088
- ResourceManager RPC: 8032

## Troubleshooting

- Ensure Java 8 is used
- Verify /etc/hosts configuration
- Check ResourceManager logs: `$HADOOP_HOME/logs/`
- Verify YARN startup: `jps | grep -i yarn`
- Check firewall for port 8032 between nodes

## YARN Architecture Concepts

### ResourceManager Roles
- **Scheduler**: Allocates resources based on policy
- **Applications Manager**: Manages application lifecycle
- **Web UI**: Monitoring and metrics

### NodeManager Roles
- Launches containers (JVM processes)
- Reports resource availability
- Manages logs and local disk resources

### Capacity Scheduler
Divides cluster into logical queues with guaranteed capacity:
- Each queue can run multiple applications
- Fair resource allocation within queue
- Preemption support for QoS

## Common YARN Commands

```bash
# Submit an application
yarn jar hadoop-mapreduce-examples.jar wordcount input output

# List applications
yarn application -list

# Kill an application
yarn application -kill <application-id>

# View logs for an application
yarn logs -applicationId <application-id>

# Check node status
yarn node -list -all

# View cluster metrics
yarn cluster metrics
```

## Integration with Spark

Spark automatically detects YARN when configured with:
```bash
spark-submit --master yarn --deploy-mode cluster script.py
```

YARN will:
1. Allocate containers on available nodes
2. Launch Spark executors in containers
3. Monitor resource usage
4. Handle task failures and rescheduling

## Performance Tuning

### Memory Configuration
- `yarn.nodemanager.resource.memory-mb`: Total memory per node
- `yarn.scheduler.maximum-allocation-mb`: Max per container
- Leave 1GB per node for OS

### CPU Configuration
- `yarn.nodemanager.resource.cpu-vcores`: Total vCores
- Typically matches actual CPU cores
- Can be oversubscribed for short tasks

### Queue Configuration
Edit `capacity-scheduler.xml` for production deployments with multiple teams

## Monitoring

Access YARN Web UI at `http://rm.example.com:8088/`

Key metrics:
- Available/Total memory and vCores
- Running/Completed applications
- Node health status
- Queue utilization

## Next Steps

Proceed to [03-spark](../03-spark/) to install Spark on YARN.