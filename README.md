# PGTuningLab

[Download Community 3.2 for Windows x64](https://github.com/tx4567/PGTuningLab/releases/download/v3.2/PGTuningLab-Community-3.2-win-x64.zip) · [Release notes and SHA-256 checksum](https://github.com/tx4567/PGTuningLab/releases/tag/v3.2)

**Fides Exchange Holdings Ltd.** · Support and evaluation requests · [support@fides-exchange.com](mailto:support@fides-exchange.com)

**Change a PostgreSQL setting. Run the same workload. See what got faster and what it cost the server.**

PGTuningLab puts the settings, the benchmark and the execution plans side by side. Compare **Current** (the connected session), **Proposed** (your changes) and **Suggested** (a candidate based on workload assumptions and a memory budget). See how the result changes as the data grows.

[Explore the desktop screens](docs/SCREENS.md) · [Download the offline demos](https://github.com/tx4567/PGTuningLab/archive/refs/heads/main.zip) · [Database setup and permissions](docs/DATABASE-ACCESS.md)

## Get started with Community 3.2

Extract the Windows ZIP to a writable folder and open `PGTuningLab.exe`. Keep the console open while using the app in your browser. The .NET runtime is included. Start with a non-production PostgreSQL instance. Review the scope of any settings change and make a manual backup before applying it.

**New in 3.2** · Explore what memory and worker limits mean for each of 12 workloads. See when vacuum and analyze become eligible, how PostgreSQL 17 and 18+ differ, and which measurements can confirm a benefit. Try the sample history chart to compare events per second, commit rate, p95 and WAL per event.

**Included in Community** · Server discovery, configuration, heatmap, relationships, workload maps, scenario comparisons, autovacuum modeling, snapshots, settings import and export, backup and recovery.

**Preview only** · Load Testing and Server Performance use recorded and illustrative examples in Community. Comparing your own saved runs requires the full edition. The measured comparisons, scalability runs, diagnostics and live recordings shown below come from the unrestricted edition. Choose **Contact** to request an evaluation.

The Windows build is unsigned. Verification for 3.2 used Linux and PostgreSQL 18.7. Native Windows verification is pending. The two HTML demos also work without a database connection.

## Did increasing work_mem help?

In a warehouse test with 50,000 rows, raising `work_mem` from 4 to 16 MiB let the sampled sort finish in memory. The proposed configuration handled **11% more operations per second** across three timed rounds. The 8 MiB suggestion was slower than Current.

| What we measured | Current · 4 MiB | Proposed · 16 MiB | Suggested · 8 MiB |
|---|---:|---:|---:|
| Mean throughput across rounds ↑ | 18.36 ops/s | **20.38 ops/s** | 17.35 ops/s |
| p95 response time ↓ | 60.001 ms | **53.624 ms** | 75.378 ms |
| Temporary blocks written by the sampled statement | 945 | **0** | 944 |
| Sort method | External merge | Quicksort | External merge |

[![Query Resource Analysis compares measured latency, changed settings, sort methods, temporary writes and memory across three configurations.](docs/screens/query-analysis.png)](docs/SCREENS.md#query-resource-analysis)

**What did the server trade for that speed?** The proposed sort used 9,349 kB of memory. The other two used 7,544 kB of temporary disk space each. Several sorts can run at once, so a setting that fits comfortably for one client deserves another test at peak concurrency.

**Would you deploy it?** In a [separate scalability run at the same 50,000 rows](docs/screens/scale-analysis.png), Proposed again avoided temporary writes, yet its p95 was **29.9% higher** than Current. The plans explain where the sort ran. They cannot establish why latency varied between runs. Repeat the test with representative data and client counts before committing a change.

These are observations from a disposable PostgreSQL 18.7 lab using synthetic data, one client, ten operations per round and three rounds per configuration. Each p95 describes 30 measured operations. The separate diagnostic pass runs after the timed rounds. [See the round order and original measurements](docs/screens/results.png).

## What happened to the rest of the server?

Follow the test live or replay a recording by phase, round and configuration. The benchmark measures the work your clients completed. The server timeline includes **all databases**, setup, teardown, other sessions and monitoring itself.

[![Recorded server timeline with transactions, CPU, memory, cache hits, active connections, blocking, deadlocks and WAL. Disk throughput is unavailable on this host.](docs/screens/server-performance.png)](docs/SCREENS.md#server-performance)

The warehouse recording captured **222.31 MiB of cluster WAL** across the run. The sampled read-only sort generated **zero WAL bytes**. Rebuilding the logged fixtures also creates WAL. Keeping those measurements separate helps you avoid charging the entire test setup to a single query.

Host CPU, RAM and physical disk throughput depend on access to host counters. Missing readings appear as unavailable. You can still compare PostgreSQL plans, buffers, temporary writes and WAL using database access alone.

## Explore the desktop screens

| Question | Open the screen |
|---|---|
| Which workloads feel a proposed change? | [Heatmap](docs/screens/desktop-heatmap.png) · [Relationships](docs/screens/relationships.png) |
| How do settings interact across scenarios? | [Workload map](docs/screens/workload-map.png) · [Scenario comparison](docs/screens/scenario-comparison.png) |
| When would maintenance become eligible? | [Autovacuum](docs/screens/autovacuum.png) |
| What is active, and what requires a restart? | [Server Configuration](docs/screens/configuration.png) · [Snapshot](docs/screens/snapshot.png) |
| Does the result hold at larger sizes? | [Load Testing](docs/screens/load-testing.png) · [Scalability Testing](docs/screens/scalability.png) |
| How do I check the server and review changes? | [Connection](docs/screens/connection.png) · [Change review](docs/screens/review.png) · [Recovery](docs/screens/recovery.png) |

[Full screen tour and all twelve workloads →](docs/SCREENS.md)

## Try two experiments

[Download the demo ZIP](https://github.com/tx4567/PGTuningLab/archive/refs/heads/main.zip), extract it and open either HTML file in a browser. Both demos run locally with synthetic data. You can disconnect from the internet. No PostgreSQL installation, account or database credentials are needed.

### 1. When does a memory increase become a problem?

Open [Heatmap.html](Heatmap.html), select **HTAP** (mixed transactions and analytics) and move proposed `work_mem` to **160 MiB**. The model goes from **50 to 122 GiB** against a **112 GiB** budget. Reduce the process count and watch the same setting behave differently. Each row represents a separate workload.

### 2. Why didn't a higher worker limit help?

Open [Relationships.html](Relationships.html) and choose **Parallel worker limits**. Raise `max_parallel_workers_per_gather` from **4 to 8**. Six of the eight parallel slots are busy, so the ceiling stays at **2**. Reduce **Parallel workers busy** to **2** and the ceiling rises to **6**. A real query may launch fewer workers.

[![Worker limits demo showing the per-Gather cap of eight, two parallel slots free and seven background slots free.](docs/screens/worker-limits.png)](docs/screens/worker-limits.png)

## Database access for evaluation testing

Use a dedicated **PGTuningLab** database on each isolated test instance. Select it when connecting. Setup, measurement and teardown use that same database and role. To switch databases, finish cleanup, disconnect and reconnect.

The test login needs database `CONNECT` and `CREATE` with normal catalog access. It owns the synthetic objects and can remove them without superuser privileges. Server changes and recovery have separate requirements. The offline demos need no database login.

[Set up the database, check permissions and handle interrupted teardown](docs/DATABASE-ACCESS.md)

## Contact

For technical support, [email Fides Exchange Holdings Ltd.](mailto:support@fides-exchange.com?subject=PGTuningLab%20support) with your PostgreSQL version and a brief description of the issue. To [request an evaluation](mailto:support@fides-exchange.com?subject=PGTuningLab%20evaluation), tell us which workload you would like to test with Load Testing or Server Performance.

Use GitHub issues for public feedback. Keep credentials, connection strings and private server data out of both email and issues.

## What should we model next?

[Describe a tuning problem](https://github.com/tx4567/PGTuningLab/issues/new) with your PostgreSQL major version, workload, the settings involved and the metric you expected to change. Use made-up values and omit server names, credentials, logs and customer data.
