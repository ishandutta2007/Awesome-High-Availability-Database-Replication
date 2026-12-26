# 🚀 Awesome High-Availability Database Replication

![Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Synchronous & Asynchronous Streaming Replication, Raft/Paxos Consensus Quorum, Multi-Master Active-Active Clusters, Automated Failover & Cross-Datacenter Replication (XDCR)*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / managed cloud database services** and **open-source projects** for **High-Availability Database Replication**. These systems ensure zero-downtime resilience and near-zero Recovery Point Objectives (RPO)—using WAL/binlog streaming replication, Raft and Paxos distributed consensus, synchronous multi-master group replication, automated leader election, and bi-directional Cross-Datacenter Replication (XDCR) to survive node, availability-zone, and regional outages automatically.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Database-as-a-Service (DBaaS) and High-Availability Database Replication** market is valued at over **$35B+ in 2026** (projected to exceed $60B+ by 2030), driven by cloud-native multi-region architectures, AI/vector workloads, and strict zero-downtime SLA requirements. The sector is **moderately concentrated at the top**—with hyperscalers (AWS, Oracle, Microsoft, Google) and MongoDB capturing a large share of managed cloud spend—while remaining **vibrant and fragmented** across specialized distributed SQL, NoSQL, and open-source Kubernetes/PostgreSQL/MySQL HA ecosystems.

## ☁️ SaaS/Hosted Platforms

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

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub stars descending)*

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Apache-2.0 CNCF graduated distributed NewSQL database combining Raft-replicated TiKV storage regions with TiCDC for low-latency cross-cluster incremental replication.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  BSL-1.1 / open-source distributed SQL database replicating 64 MB data ranges via Raft consensus to guarantee serializable consistency and automatic self-healing recovery.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated Apache-2.0 MySQL clustering and replication orchestrator featuring VTOrc automated failover, semi-sync durability enforcement, and VReplication cross-shard/cross-cluster sync.

- **[rqlite (`rqlite/rqlite`)](https://github.com/rqlite/rqlite)** [![GitHub stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers)  
  MIT-licensed lightweight, Raft-replicated distributed SQLite engine delivering fault-tolerant synchronous replication for edge clusters and control-plane state.

- **[libSQL (`tursodatabase/libsql`)](https://github.com/tursodatabase/libsql)** [![GitHub stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  MIT-licensed open-contribution fork of SQLite featuring embedded replicas, WAL-based replication over HTTP/gRPC, and multi-region edge synchronization.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  Apache-2.0 CNCF graduated distributed transactional key-value database powered by Multi-Raft groups for strong consistency and automatic region failover.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  AGPL-3.0 high-performance C++ wide-column NoSQL database supporting multi-datacenter replication, Raft-based topology management, and tunable quorum consistency.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Apache-2.0 distributed Change Data Capture (CDC) platform streaming database transaction logs (Postgres WAL, MySQL binlog, MongoDB oplog) across heterogeneous clusters and regions.

- **[Citus (`citusdata/citus`)](https://github.com/citusdata/citus)** [![GitHub stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a distributed database with sharded tables, reference table replication, and high-availability worker failover.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Apache-2.0 distributed PostgreSQL-compatible database utilizing Raft consensus per tablet for automatic synchronous failover and xCluster asynchronous multi-region active-active replication.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Apache-2.0 masterless, ring-based distributed wide-column database supporting multi-datacenter replication, hinted handoff, read repair, and tunable quorum consistency (`LOCAL_QUORUM` / `EACH_QUORUM`).

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF sandbox Apache-2.0 Kubernetes operator managing native PostgreSQL streaming replication, synchronous quorum standbys, automated self-healing failover, and continuous WAL archiving.

- **[Patroni (`patroni/patroni`)](https://github.com/patroni/patroni)** [![GitHub stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  MIT-licensed industry-standard template for PostgreSQL High Availability using Python and distributed consensus stores (etcd, Consul, ZooKeeper, Kubernetes) to automate streaming replication and leader failover.

- **[Apache CouchDB (`apache/couchdb`)](https://github.com/apache/couchdb)** [![GitHub stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Apache-2.0 distributed JSON document database built from the ground up for bi-directional multi-master replication, offline-first edge sync, and deterministic conflict resolution.

- **[Orchestrator (`openark/orchestrator`)](https://github.com/openark/orchestrator)** [![GitHub stars](https://img.shields.io/github/stars/openark/orchestrator?style=social&color=white)](https://github.com/openark/orchestrator/stargazers)  
  Apache-2.0 MySQL high-availability and replication topology management tool discovering replication trees, refactoring broken topologies, and executing safe automated master failovers.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com/zalando/postgres-operator)** [![GitHub stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers)  
  MIT-licensed Kubernetes operator automating production PostgreSQL HA clusters powered by Patroni, streaming replication, and automated backup/restore.

- **[Crunchy Postgres Operator (`CrunchyData/postgres-operator`)](https://github.com/CrunchyData/postgres-operator)** [![GitHub stars](https://img.shields.io/github/stars/CrunchyData/postgres-operator?style=social&color=white)](https://github.com/CrunchyData/postgres-operator/stargazers)  
  Apache-2.0 enterprise-grade Kubernetes operator for PostgreSQL providing Patroni-backed HA, automated failover, pgBackRest disaster recovery, and multi-cluster replication.

- **[Dqlite (`canonical/dqlite`)](https://github.com/canonical/dqlite)** [![GitHub stars](https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white)](https://github.com/canonical/dqlite/stargazers)  
  LGPL-3.0 fast, embedded, persistent SQLite database with Raft consensus for fault-tolerant synchronous replication across cluster nodes.

- **[repmgr (`EnterpriseDB/repmgr`)](https://github.com/EnterpriseDB/repmgr)** [![GitHub stars](https://img.shields.io/github/stars/EnterpriseDB/repmgr?style=social&color=white)](https://github.com/EnterpriseDB/repmgr/stargazers)  
  GPL-3.0 open-source tool suite for managing replication and failover in a cluster of PostgreSQL servers with `repmgrd` daemon monitoring, switchover commands, and standby cloning.

- **[pg_auto_failover (`hapostgres/pg_auto_failover`)](https://github.com/hapostgres/pg_auto_failover)** [![GitHub stars](https://img.shields.io/github/stars/hapostgres/pg_auto_failover?style=social&color=white)](https://github.com/hapostgres/pg_auto_failover/stargazers)  
  PostgreSQL-licensed extension and service created by Citus Data automating PostgreSQL streaming replication, synchronous/asynchronous state machines, and monitor-coordinated failover.

- **[pglogical (`2ndQuadrant/pglogical`)](https://github.com/2ndQuadrant/pglogical)** [![GitHub stars](https://img.shields.io/github/stars/2ndQuadrant/pglogical?style=social&color=white)](https://github.com/2ndQuadrant/pglogical/stargazers)  
  PostgreSQL-licensed logical streaming replication extension enabling selective table-level replication, cross-version zero-downtime PostgreSQL upgrades, and multi-master topologies.

- **[DRBD (`LINBIT/drbd`)](https://github.com/LINBIT/drbd)** [![GitHub stars](https://img.shields.io/github/stars/LINBIT/drbd?style=social&color=white)](https://github.com/LINBIT/drbd/stargazers)  
  GPL-2.0 Linux kernel module implementing real-time synchronous block-level replication ("network RAID-1") across server nodes to achieve zero-RPO high availability for any database engine.

- **[Galera Cluster (`codership/galera`)](https://github.com/codership/galera)** [![GitHub stars](https://img.shields.io/github/stars/codership/galera?style=social&color=white)](https://github.com/codership/galera/stargazers)  
  GPL-2.0 true synchronous multi-master replication plugin for MariaDB and MySQL using certification-based replication so any node can read and write with zero slave lag.

- **[Pgpool-II (`pgpool/pgpool2`)](https://github.com/pgpool/pgpool2)** [![GitHub stars](https://img.shields.io/github/stars/pgpool/pgpool2?style=social&color=white)](https://github.com/pgpool/pgpool2/stargazers)  
  BSD-style middleware sitting between PostgreSQL servers and clients providing connection pooling, read-query load balancing across streaming replicas, watchdog quorum, and automated failover.

- **[Percona XtraDB Cluster (`percona/percona-xtradb-cluster`)](https://github.com/percona/percona-xtradb-cluster)** [![GitHub stars](https://img.shields.io/github/stars/percona/percona-xtradb-cluster?style=social&color=white)](https://github.com/percona/percona-xtradb-cluster/stargazers)  
  GPL-2.0 open-source high-availability solution for MySQL integrating Percona Server with Galera synchronous multi-master replication and automated node provisioning.

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to add new SaaS platforms or open-source high-availability database replication projects, or to update pricing/star/feature details.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-High-Availability-Database-Replication&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-High-Availability-Database-Replication&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome High-Availability Database Replication**! If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
