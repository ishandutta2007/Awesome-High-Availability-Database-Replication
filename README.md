# Awesome-High-Availability-Database-Replication

## Top High-Availability Database Replication Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Synchronous & Asynchronous Streaming Replication, Raft/Paxos Consensus Quorum, Multi-Master Active-Active Clusters, Automated Failover & Cross-Datacenter Replication (XDCR)*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / managed cloud database services** and **open-source projects** for **High-Availability Database Replication**. These systems ensure zero-downtime resilience and near-zero Recovery Point Objectives (RPO)—using WAL/binlog streaming replication, Raft and Paxos distributed consensus, synchronous multi-master group replication, automated leader election, and bi-directional Cross-Datacenter Replication (XDCR) to survive node, availability-zone, and regional outages automatically.



**Examples** include MongoDB Replication (Atlas Replica Sets), CockroachDB Cloud, YugabyteDB Aeon, Amazon Aurora / RDS Multi-AZ (PostgreSQL Streaming Replication), MySQL InnoDB Cluster (HeatWave), Couchbase Capella XDCR, DataStax Astra (Apache Cassandra), ScyllaDB Cloud, Galera Cluster (MariaDB/Percona Enterprise), and PlanetScale (Vitess) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for PostgreSQL HA, automated failover & logical replication (`Patroni`, `CloudNativePG`, `repmgr`, `pg_auto_failover`, `Pgpool-II`, `pglogical`), MySQL/MariaDB synchronous multi-master & group replication (`Galera Cluster`, `Percona XtraDB Cluster`, `Orchestrator`, `MHA`, `Vitess`), Raft/Paxos distributed SQL & NoSQL engines (`YugabyteDB`, `CockroachDB`, `TiDB`, `rqlite`, `ScyllaDB`, `Apache Cassandra`, `Apache CouchDB`), and block/CDC replication (`DRBD`, `Debezium`) — ideal for DBAs, SREs, database architects, and infrastructure engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Amazon RDS Multi-AZ & Amazon Aurora](https://amazon.com)** | Managed relational database service automating synchronous standby replication, 6-way quorum storage replication (Aurora), and sub-30-second automated DNS failover. | ~$0.034/hr (~$24.82/mo) for `db.t3.micro` Multi-AZ; ~$0.12/ACU-hr for Aurora Serverless v2 | 12-month Free Tier: 750 hrs/mo Single-AZ `db.t3.micro`/`db.t4g.micro`, 20 GB gp3 storage, 20 GB backup (Multi-AZ/Aurora excluded; $100–$200 new-account AWS credits) | ~$3.0T market cap (~$128.7B AWS annual revenue) |
| **[Oracle MySQL HeatWave (Managed InnoDB Cluster)](https://oracle.com)** | Managed cloud MySQL service built on Group Replication and MySQL Router delivering automated primary failover, Paxos-based consensus, and cross-region disaster recovery. | ~$0.03–$0.05/ECPU-hr (MySQL) + ~$0.014–$0.07/hr (HeatWave cluster) | Always Free: 1 standalone DB + 1-node HeatWave cluster, 50 GB data storage, 50 GB backup; plus 30-day Free Trial with $300 credits | ~$370B market cap (~$67.4B annual revenue) |
| **[MongoDB Atlas (Replica Sets & Global Clusters)](https://mongodb.com)** | Managed cloud document database providing self-healing multi-AZ replica sets with automated primary election, tunable write concerns, and multi-region read/write isolation. | ~$0.011/hr (~$8–$30/mo) for Flex; ~$0.08/hr (~$57/mo) for M10 Dedicated | Free Forever (M0): 512 MB storage, shared vCPU/RAM, 100–500 ops/sec, 10 GB/wk data transfer out (auto-pauses after 30 days idle) | ~$22.7B market cap (~$2.94B TTM revenue) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Cloud-native distributed SQL database using Raft consensus across 3+ availability zones and regions to survive node, AZ, and full regional failures with zero RPO. | $0/mo (Basic) up to $0.18/hr (Standard, 2 vCPUs) / $0.60/hr (Advanced, 4 vCPUs) | Free Forever (Basic): 50M Request Units (RUs)/mo + 10 GiB storage/mo ($15/mo credit); plus $400 introductory trial credit | ~$5.0B valuation (~$150M+ est. annual revenue) |
| **[DataStax Astra DB (Serverless Cassandra)](https://datastax.com)** | Managed serverless wide-column database providing masterless multi-region replication, tunable quorum consistency, and zero-downtime rolling upgrades. | ~$1.00/Resource Unit (Pay-As-You-Go) or ~$83/mo baseline | Free Forever: $25/mo ($300/yr) developer credits covering 40–80 GB storage, up to 5 serverless DBs (hibernates when credits exhausted) | ~$1.6B peak valuation (acquired by IBM; ~$145M+ est. revenue) |
| **[Couchbase Capella (XDCR)](https://couchbase.com)** | Cloud-native distributed NoSQL database featuring memory-to-memory Cross-Datacenter Replication (XDCR) for active-active multi-region synchronization with conflict resolution. | $0.15/hr per node (Basic); $0.35/hr per node (Developer Pro) | Free Forever: 1 operational node, 8–10 GB storage/memory, full SQL++, search, vector search & App Services (no credit card required) | ~$1.35B market cap (~$209.5M annual revenue) |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Managed distributed PostgreSQL-compatible database delivering Raft-replicated tablets, synchronous multi-AZ failover, and asynchronous cross-cluster xCluster active-active replication. | $125/vCPU/mo (~$0.17/vCPU-hr) for Standard tier | Free Forever (Sandbox): 1-node cluster, 10 GB storage (auto-pauses after 10 days idle, deleted after 15 days idle) | ~$1.3B valuation (~$45M–$112M est. annual revenue) |
| **[PlanetScale (Managed Vitess)](https://planetscale.com)** | Serverless MySQL platform powered by Vitess providing semi-synchronous multi-AZ replication, automated primary failover via VTOrc, and non-blocking online schema changes. | $5/mo (single-node PS-5); $15/mo (basic HA); $39+/mo (Scaler Pro / Base) | No permanent free tier (deprecated); lowest entry is $5/mo paid tier | ~$565M valuation (~$15M est. ARR) |
| **[ScyllaDB Cloud](https://scylladb.com)** | Fully managed C++ wide-column NoSQL platform offering multi-DC active-active replication, Raft-based topology changes, and predictable sub-millisecond tail latency. | Pay-as-you-go per instance-hour + NVMe storage (Standard/Pro/Premium) | 30-day Developer Free Trial (`t3.micro`/`t4g.medium` or `e2-medium`, 2 vCPU, 4 GiB RAM); 48-hour Production Evaluation trial | ~$479M est. valuation (~$83M est. ARR) |
| **[EnterpriseDB (EDB Postgres Distributed / BDR)](https://enterprisedb.com)** | Enterprise PostgreSQL platform delivering bi-directional active-active multi-master replication (PGD) with 99.999% uptime SLAs and rolling zero-downtime major upgrades. | ~$0.0856/vCPU-hr (BigAnimal Community 360); BDR via annual enterprise subscription | 60-day self-guided Free Trial for EDB Postgres Distributed (multi-node clustering & HA) | ~$160M–$280M est. ARR (private; valuation undisclosed) |

## Open-Source GitHub Projects



- **[Patroni (`patroni/patroni`)](https://github.com)**  

  MIT-licensed industry-standard template for PostgreSQL High Availability using Python and distributed consensus stores (etcd, Consul, ZooKeeper, Kubernetes) to automate streaming replication and leader failover.



- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  

  CNCF sandbox Apache-2.0 Kubernetes operator managing native PostgreSQL streaming replication, synchronous quorum standbys, automated self-healing failover, and continuous WAL archiving.



- **[Galera Cluster (`codership/galera`) & Percona XtraDB Cluster (`percona/percona-xtradb-cluster`)](https://github.com)**  

  GPL-2.0 true synchronous multi-master replication plugin for MariaDB and MySQL using certification-based replication so any node can read and write with zero slave lag.



- **[Vitess (`vitessio/vitess`)](https://github.com)**  

  CNCF graduated Apache-2.0 MySQL clustering and replication orchestrator featuring VTOrc automated failover, semi-sync durability enforcement, and VReplication cross-shard/cross-cluster sync.



- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com)**  

  Apache-2.0 distributed PostgreSQL-compatible database utilizing Raft consensus per tablet for automatic synchronous failover and xCluster asynchronous multi-region active-active replication.



- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  

  BSL-1.1 / open-source distributed SQL database replicating 64 MB data ranges via Raft consensus to guarantee serializable consistency and automatic self-healing recovery.



- **[TiDB (`pingcap/tidb`) & TiKV (`tikv/tikv`)](https://github.com)**  

  Apache-2.0 CNCF graduated distributed NewSQL database combining Raft-replicated TiKV storage regions with TiCDC for low-latency cross-cluster incremental replication.



- **[repmgr (`EnterpriseDB/repmgr`)](https://github.com)**  

  GPL-3.0 open-source tool suite for managing replication and failover in a cluster of PostgreSQL servers with `repmgrd` daemon monitoring, switchover commands, and standby cloning.



- **[pg_auto_failover (`hapostgres/pg_auto_failover`)](https://github.com)**  

  PostgreSQL-licensed extension and service created by Citus Data automating PostgreSQL streaming replication, synchronous/asynchronous state machines, and monitor-coordinated failover.



- **[Pgpool-II (`pgpool/pgpool2`)](https://github.com)**  

  BSD-style middleware sitting between PostgreSQL servers and clients providing connection pooling, read-query load balancing across streaming replicas, watchdog quorum, and automated failover.



- **[Orchestrator (`openark/orchestrator`)](https://github.com)**  

  Apache-2.0 MySQL high-availability and replication topology management tool discovering replication trees, refactoring broken topologies, and executing safe automated master failovers.



- **[Apache Cassandra (`apache/cassandra`) & ScyllaDB (`scylladb/scylladb`)](https://github.com)**  

  Apache-2.0 / AGPL-3.0 masterless, ring-based distributed wide-column databases supporting multi-datacenter replication, hinted handoff, read repair, and tunable quorum consistency (`LOCAL_QUORUM` / `EACH_QUORUM`).



- **[Apache CouchDB (`apache/couchdb`)](https://github.com)**  

  Apache-2.0 distributed JSON document database built from the ground up for bi-directional multi-master replication, offline-first edge sync, and deterministic conflict resolution.



- **[pglogical (`2ndQuadrant/pglogical`)](https://github.com)**  

  PostgreSQL-licensed logical streaming replication extension enabling selective table-level replication, cross-version zero-downtime PostgreSQL upgrades, and multi-master topologies.



- **[rqlite (`rqlite/rqlite`) & Dqlite (`canonical/dqlite`)](https://github.com)**  

  MIT / LGPL-3.0 lightweight, Raft-replicated distributed SQLite engines delivering fault-tolerant synchronous replication for edge clusters and control-plane state.



- **[DRBD (`LINBIT/drbd`)](https://github.com)**  

  GPL-2.0 Linux kernel module implementing real-time synchronous block-level replication ("network RAID-1") across server nodes to achieve zero-RPO high availability for any database engine.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Apache-2.0 distributed Change Data Capture (CDC) platform streaming database transaction logs (Postgres WAL, MySQL binlog, MongoDB oplog) across heterogeneous clusters and regions.



### Additional Strong Open-Source Options



- **[MySQL Group Replication & MySQL Router (`mysql/mysql-server`)](https://github.com)** for native Paxos-based multi-primary or single-primary replication built directly into open-source MySQL Community Server.

- **[MariaDB MaxScale (`mariadb-corporation/MaxScale`)](https://github.com)** for an intelligent database proxy performing automatic primary switchover, read/write splitting, and transaction replay across MariaDB/Galera replicas.
