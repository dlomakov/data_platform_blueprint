# 01. Apache Ozone Setup

This guide covers the installation and configuration of Apache Ozone as the object storage layer for the data platform.

## Overview

Apache Ozone is a scalable, redundant, and distributed object store optimized for big data workloads. It provides S3-compatible API and integrates well with Hadoop ecosystem.

## Cluster Topology

- **SCM (Storage Container Manager)**: Manages container lifecycle
- **OM (Ozone Manager)**: Handles namespace and metadata
- **DataNodes**: Store actual data in containers

## Prerequisites

- 5 Ubuntu 20.04 VPS instances
- Java 11
- SSH key-based authentication

## Node Configuration

| Role | Hostname | IP | Specs |
|------|----------|----|-------|
| SCM | scm.example.com | 10.0.0.1 | 2 vCPU, 8GB RAM, 50GB HDD |
| OM | om.example.com | 10.0.0.2 | 2 vCPU, 8GB RAM, 50GB HDD |
| DN1 | dn1.example.com | 10.0.0.3 | 2 vCPU, 4GB RAM, 20GB HDD |
| DN2 | dn2.example.com | 10.0.0.4 | 2 vCPU, 4GB RAM, 20GB HDD |
| DN3 | dn3.example.com | 10.0.0.5 | 2 vCPU, 4GB RAM, 20GB HDD |

## Installation Steps

### 1. Initial Setup (All Nodes)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Java 11
sudo apt install -y openjdk-11-jdk
java --version

# Set timezone
sudo timedatectl set-timezone Europe/Moscow

# Disable SWAP
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Configure ulimits
sudo tee /etc/security/limits.d/99-ozone.conf > /dev/null <<EOF
* soft nofile 100000
* hard nofile 100000
* soft nproc 65535
* hard nproc 65535
EOF

# Configure /etc/hosts
sudo tee -a /etc/hosts > /dev/null <<EOF
10.0.0.1 scm.example.com scm
10.0.0.2 om.example.com om
10.0.0.3 dn1.example.com dn1
10.0.0.4 dn2.example.com dn2
10.0.0.5 dn3.example.com dn3
EOF

# Test connectivity
for host in scm om dn1 dn2 dn3; do ping -c 1 $host; done
```

### 2. Create Users and Directories (All Nodes)

```bash
# Create ozone user
sudo adduser ozone --disabled-password --gecos ""

# Create directories
sudo mkdir -p /opt/ozone /data/ozone/meta /data/ozone/data1
sudo chown -R ozone:ozone /opt/ozone /data/ozone
sudo chmod 0755 /opt/ozone
```

### 3. Download and Install Ozone

```bash
# As ozone user
cd /opt/ozone
wget https://dlcdn.apache.org/ozone/2.1.0/ozone-2.1.0.tar.gz
tar -xzf ozone-2.1.0.tar.gz
ln -snf ozone-2.1.0 current

# Verify
/opt/ozone/current/bin/ozone version
```

### 4. Configure Environment

```bash
# As ozone user
cat >> ~/.bashrc <<EOF
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH="\$PATH:/usr/lib/jvm/java-11-openjdk-amd64/bin:/opt/ozone/current/bin:/opt/ozone/current/sbin"
EOF
source ~/.bashrc

# Global environment
sudo tee /etc/profile.d/ozone.sh > /dev/null <<EOF
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH="\$PATH:/usr/lib/jvm/java-11-openjdk-amd64/bin:/opt/ozone/current/sbin"
EOF
source /etc/profile.d/ozone.sh
```

### 5. Configure Ozone (SCM Node)

```bash
# Create config directory
mkdir -p /opt/ozone/current/etc/hadoop

# Create ozone-site.xml
cat > /opt/ozone/current/etc/hadoop/ozone-site.xml <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <property>
    <name>ozone.metadata.dirs</name>
    <value>/data/ozone/meta</value>
  </property>
  <property>
    <name>hdds.datanode.dir</name>
    <value>/data/ozone/data1</value>
  </property>
  <property>
    <name>ozone.scm.names</name>
    <value>scm.example.com</value>
  </property>
  <property>
    <name>ozone.scm.client.address</name>
    <value>scm.example.com:9860</value>
  </property>
  <property>
    <name>ozone.scm.block.client.address</name>
    <value>scm.example.com:9863</value>
  </property>
  <property>
    <name>ozone.om.address</name>
    <value>om.example.com:9862</value>
  </property>
  <property>
    <name>ozone.recon.address</name>
    <value>scm.example.com:9891</value>
  </property>
</configuration>
EOF
```

### 6. Distribute Configuration

```bash
# From SCM node
for host in om dn1 dn2 dn3; do
  scp /opt/ozone/current/etc/hadoop/ozone-site.xml ozone@$host:/opt/ozone/current/etc/hadoop/
done
```

### 7. Initialize and Start Services

```bash
# Initialize SCM (SCM node only)
ozone scm --init

# Start SCM
ozone --daemon start scm

# Initialize OM (OM node only)
ozone om --init

# Start OM
ozone --daemon start om

# Start DataNodes (All DN nodes)
ozone --daemon start datanode
```

### 8. Verification

```bash
# Check processes
jps

# Test Ozone CLI
ozone sh volume create /test
ozone sh bucket create /test/bucket1
echo "Hello Ozone" | ozone sh key put /test/bucket1/hello.txt -

# Verify
ozone sh key get /test/bucket1/hello.txt
```

## Troubleshooting

- Ensure all nodes can resolve hostnames
- Check Java version compatibility
- Verify firewall settings allow Ozone ports
- Check logs in /opt/ozone/current/logs/

## Next Steps

Proceed to [02-yarn](docs/02-yarn/) for YARN cluster setup.