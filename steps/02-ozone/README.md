# 02. Apache Ozone Setup

This guide covers the installation and configuration of Apache Ozone as the object storage layer for the data platform.

## 1. What is Apache Ozone in this platform

Apache Ozone is the scalable S3-compatible storage layer for data platform workloads. It separates metadata and namespace management from bulk data storage, and supports both native OFS access for Hadoop/Spark and S3 access for applications.

## 2. Target topology

### 2.1 Minimal lab topology

- SCM: `scm.example.com`
- OM: `om.example.com`
- DataNode: `dn1.example.com`, `dn2.example.com`, `dn3.example.com`

### 2.2 Prod-like non-HA topology

| Node | Role |
|------|------|
| `ozone-scm-01` | SCM |
| `ozone-om-01` | OM |
| `ozone-recon-01` | Recon |
| `ozone-s3g-01` | S3 Gateway |
| `ozone-s3g-02` | S3 Gateway |
| `ozone-dn-01` | DataNode |
| `ozone-dn-02` | DataNode |
| `ozone-dn-03` | DataNode |

### 2.3 Future HA topology

This document describes a production-like non-HA deployment. Full HA for OM/SCM/S3G is a future extension.

## 3. Component roles

- **OM**: namespace manager and metadata service for volumes, buckets, keys
- **SCM**: container manager and storage allocation manager
- **DataNode**: stores container data and Ratis logs
- **Recon**: operational metadata collector, diagnostics service, and UI
- **S3 Gateway**: S3-compatible endpoint for applications

> PostgreSQL is optional and used only by Recon for aggregate operational metadata. OM/SCM/DN metadata remains local RocksDB/Ratis metadata and is not stored in PostgreSQL.

## 4. Architecture and access paths

### Client access paths

- Spark / Hadoop:
  - Spark → `ofs://...` → OM/SCM metadata → DataNodes data path
- S3 clients:
  - AWS CLI / applications → load balancer → S3 Gateway → OM metadata → DataNodes data path

### Operations

- Admin → Recon UI → OM/SCM/DN metadata snapshots and reports
- Prometheus → Ozone metrics endpoints

> OM/SCM are not on the bulk data path. S3 Gateway fetches metadata from OM, while the data stream goes directly to DataNodes.

## 5. Hardware and disk layout

### Storage class guidance

- OM/SCM/Recon metadata: SSD/NVMe
- DN Ratis logs: SSD/NVMe
- DN container data: HDD/JBOD acceptable
- Logs: dedicated filesystem recommended

### Directories

#### OM node
- `/data/ozone/om/db`
- `/data/ozone/om/ratis`
- `/var/log/ozone`
- `/var/run/ozone`

#### SCM node
- `/data/ozone/scm/db`
- `/data/ozone/scm/ratis`
- `/var/log/ozone`
- `/var/run/ozone`

#### DataNode nodes
- `/data/ozone/dn/data1`
- `/data/ozone/dn/data2`
- `/data/ozone/dn/data3`
- `/data/ozone/dn/ratis`
- `/var/log/ozone`
- `/var/run/ozone`

#### Recon node
- `/data/ozone/recon/db`
- `/data/ozone/recon/om-snapshot-db`
- `/data/ozone/recon/scm-snapshot-db`
- `/var/log/ozone`
- `/var/run/ozone`

## 6. OS prerequisites

- Ubuntu 20.04+
- Java 11
- sudo privileges
- DNS or `/etc/hosts` names for all nodes
- Swap disabled
- Ulimits configured

## 7. Users, directories, limits

```bash
sudo adduser ozone --disabled-password --gecos ""
sudo mkdir -p /opt/ozone /etc/ozone/conf /var/log/ozone /var/run/ozone
sudo mkdir -p /data/ozone/om/db /data/ozone/om/ratis
sudo mkdir -p /data/ozone/scm/db /data/ozone/scm/ratis
sudo mkdir -p /data/ozone/dn/data1 /data/ozone/dn/data2 /data/ozone/dn/data3 /data/ozone/dn/ratis
sudo mkdir -p /data/ozone/recon/db /data/ozone/recon/om-snapshot-db /data/ozone/recon/scm-snapshot-db
sudo chown -R ozone:ozone /opt/ozone /etc/ozone /var/log/ozone /var/run/ozone /data/ozone
sudo chmod 0755 /opt/ozone /etc/ozone /var/log/ozone /var/run/ozone

sudo tee /etc/security/limits.d/99-ozone.conf > /dev/null <<EOF
* soft nofile 100000
* hard nofile 100000
* soft nproc 65535
* hard nproc 65535
EOF
```

## 8. Install Apache Ozone

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-11-jdk wget
sudo -u ozone bash -c 'cd /opt/ozone && wget https://dlcdn.apache.org/ozone/2.1.0/ozone-2.1.0.tar.gz && tar -xzf ozone-2.1.0.tar.gz && ln -snf ozone-2.1.0 current'
/opt/ozone/current/bin/ozone version
```

## 9. Configure ozone-env.sh

Create `/opt/ozone/current/etc/hadoop/ozone-env.sh`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export OZONE_HOME=/opt/ozone/current
export OZONE_CONF_DIR=/etc/ozone/conf
export OZONE_LOG_DIR=/var/log/ozone
export OZONE_PID_DIR=/var/run/ozone

export OZONE_HEAPSIZE_MAX=4G
export OZONE_HEAPSIZE_MIN=4G

export OZONE_OM_OPTS="-Xms4g -Xmx4g"
export OZONE_SCM_OPTS="-Xms4g -Xmx4g"
export OZONE_DATANODE_OPTS="-Xms2g -Xmx2g"
export OZONE_RECON_OPTS="-Xms4g -Xmx4g"
export OZONE_S3G_OPTS="-Xms2g -Xmx2g"
```

## 10. Configure ozone-site.xml

Create `/opt/ozone/current/etc/hadoop/ozone-site.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <!-- SCM -->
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

  <!-- OM -->
  <property>
    <name>ozone.om.address</name>
    <value>om.example.com:9862</value>
  </property>

  <!-- Metadata -->
  <property>
    <name>ozone.metadata.dirs</name>
    <value>/data/ozone/meta</value>
  </property>

  <!-- DataNode data -->
  <property>
    <name>hdds.datanode.dir</name>
    <value>/data/ozone/dn/data1,/data/ozone/dn/data2,/data/ozone/dn/data3</value>
  </property>

  <!-- Recon -->
  <property>
    <name>ozone.recon.address</name>
    <value>recon.example.com:9891</value>
  </property>
  <property>
    <name>ozone.recon.http-address</name>
    <value>recon.example.com:9888</value>
  </property>

  <!-- S3 Gateway -->
  <property>
    <name>ozone.s3g.http-address</name>
    <value>0.0.0.0:9878</value>
  </property>
  <property>
    <name>ozone.s3g.https-address</name>
    <value>0.0.0.0:9879</value>
  </property>
  <property>
    <name>ozone.s3g.volume.name</name>
    <value>s3v</value>
  </property>
</configuration>
```

## 11. Configure core-site.xml

Create `/opt/ozone/current/etc/hadoop/core-site.xml`:

```xml
<configuration>
  <property>
    <name>fs.ofs.impl</name>
    <value>org.apache.hadoop.fs.ozone.RootedOzoneFileSystem</value>
  </property>
  <property>
    <name>fs.defaultFS</name>
    <value>ofs://om.example.com/</value>
  </property>
</configuration>
```

## 12. Initialize SCM and OM

```bash
sudo -u ozone /opt/ozone/current/bin/ozone scm --init
sudo -u ozone /opt/ozone/current/bin/ozone --daemon start scm
sudo -u ozone /opt/ozone/current/bin/ozone om --init
sudo -u ozone /opt/ozone/current/bin/ozone --daemon start om
```

## 13. Start services via systemd

Create unit files under `/etc/systemd/system`.

### ozone-scm.service

```ini
[Unit]
Description=Apache Ozone Storage Container Manager
After=network-online.target
Wants=network-online.target

[Service]
User=ozone
Group=ozone
Type=forking
Environment=OZONE_HOME=/opt/ozone/current
Environment=OZONE_CONF_DIR=/etc/ozone/conf
ExecStart=/opt/ozone/current/bin/ozone --daemon start scm
ExecStop=/opt/ozone/current/bin/ozone --daemon stop scm
Restart=on-failure
LimitNOFILE=100000
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```

### ozone-om.service

```ini
[Unit]
Description=Apache Ozone Object Manager
After=network-online.target
Wants=network-online.target

[Service]
User=ozone
Group=ozone
Type=forking
Environment=OZONE_HOME=/opt/ozone/current
Environment=OZONE_CONF_DIR=/etc/ozone/conf
ExecStart=/opt/ozone/current/bin/ozone --daemon start om
ExecStop=/opt/ozone/current/bin/ozone --daemon stop om
Restart=on-failure
LimitNOFILE=100000
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```

### ozone-datanode.service

```ini
[Unit]
Description=Apache Ozone DataNode
After=network-online.target
Wants=network-online.target

[Service]
User=ozone
Group=ozone
Type=forking
Environment=OZONE_HOME=/opt/ozone/current
Environment=OZONE_CONF_DIR=/etc/ozone/conf
ExecStart=/opt/ozone/current/bin/ozone --daemon start datanode
ExecStop=/opt/ozone/current/bin/ozone --daemon stop datanode
Restart=on-failure
LimitNOFILE=100000
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```

### ozone-recon.service

```ini
[Unit]
Description=Apache Ozone Recon
After=network-online.target
Wants=network-online.target

[Service]
User=ozone
Group=ozone
Type=forking
Environment=OZONE_HOME=/opt/ozone/current
Environment=OZONE_CONF_DIR=/etc/ozone/conf
ExecStart=/opt/ozone/current/bin/ozone --daemon start recon
ExecStop=/opt/ozone/current/bin/ozone --daemon stop recon
Restart=on-failure
LimitNOFILE=100000
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```

### ozone-s3g.service

```ini
[Unit]
Description=Apache Ozone S3 Gateway
After=network-online.target
Wants=network-online.target

[Service]
User=ozone
Group=ozone
Type=forking
Environment=OZONE_HOME=/opt/ozone/current
Environment=OZONE_CONF_DIR=/etc/ozone/conf
ExecStart=/opt/ozone/current/bin/ozone --daemon start s3g
ExecStop=/opt/ozone/current/bin/ozone --daemon stop s3g
Restart=on-failure
LimitNOFILE=100000
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```

## 14. Configure Recon

Recon should run on a dedicated node: `recon.example.com`.

Add the following to `ozone-site.xml`:

```xml
<property>
  <name>ozone.recon.address</name>
  <value>recon.example.com:9891</value>
</property>

<property>
  <name>ozone.recon.http-address</name>
  <value>recon.example.com:9888</value>
</property>

<property>
  <name>ozone.recon.db.dir</name>
  <value>/data/ozone/recon/db</value>
</property>

<property>
  <name>ozone.recon.om.db.dir</name>
  <value>/data/ozone/recon/om-snapshot-db</value>
</property>

<property>
  <name>ozone.recon.sql.db.jooq.dialect</name>
  <value>POSTGRES</value>
</property>

<property>
  <name>ozone.recon.sql.db.jdbc.url</name>
  <value>jdbc:postgresql://metadb.example.com:5432/ozone_recon</value>
</property>

<property>
  <name>ozone.recon.sql.db.username</name>
  <value>ozone_recon</value>
</property>

<property>
  <name>ozone.recon.sql.db.password</name>
  <value>CHANGE_ME</value>
</property>
```

Start Recon:

```bash
sudo -u ozone /opt/ozone/current/bin/ozone --daemon start recon
```

## 15. Configure S3 Gateway and load balancer

Create at least two S3 Gateway nodes:

- `s3g1.example.com`
- `s3g2.example.com`

Add S3 Gateway settings to `ozone-site.xml`:

```xml
<property>
  <name>ozone.s3g.http-address</name>
  <value>0.0.0.0:9878</value>
</property>

<property>
  <name>ozone.s3g.https-address</name>
  <value>0.0.0.0:9879</value>
</property>

<property>
  <name>ozone.s3g.volume.name</name>
  <value>s3v</value>
</property>
```

Start the gateway on each node:

```bash
sudo -u ozone /opt/ozone/current/bin/ozone --daemon start s3g
```

## 16. Smoke tests

### Ozone shell

```bash
sudo -u ozone /opt/ozone/current/bin/ozone sh volume create /test
sudo -u ozone /opt/ozone/current/bin/ozone sh bucket create /test/bucket1
echo "Hello Ozone" | sudo -u ozone /opt/ozone/current/bin/ozone sh key put /test/bucket1/hello.txt -
sudo -u ozone /opt/ozone/current/bin/ozone sh key get /test/bucket1/hello.txt
```

### Hadoop FS API

```bash
hadoop fs -mkdir -p ofs://om.example.com/vol1/bucket1/tmp
hadoop fs -put test.txt ofs://om.example.com/vol1/bucket1/tmp/
hadoop fs -ls ofs://om.example.com/vol1/bucket1/tmp/
```

### AWS CLI via S3 Gateway

```bash
aws --endpoint-url http://s3-lb.example.com:9878 s3 mb s3://test-bucket
aws --endpoint-url http://s3-lb.example.com:9878 s3 cp test.txt s3://test-bucket/
aws --endpoint-url http://s3-lb.example.com:9878 s3 ls s3://test-bucket/
```

## 17. Operations

- Start: `sudo systemctl start ozone-scm ozone-om ozone-datanode ozone-recon ozone-s3g`
- Stop: `sudo systemctl stop ozone-s3g ozone-recon ozone-datanode ozone-om ozone-scm`
- Status: `sudo systemctl status ozone-*`
- Logs: check `/var/log/ozone`
- Health: verify OM/SCM REST ports, DataNode registration, and S3 gateway responses

## 18. What is not covered yet

- HA for OM/SCM/S3G
- Kerberos authentication
- Ranger authorization
- TLS/SSL
- Multi-tenancy
