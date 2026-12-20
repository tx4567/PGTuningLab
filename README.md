# PGTuningLab

**See how PostgreSQL settings interact before you change a server.**

A query can ask for eight parallel workers and get only two. A memory setting that looks modest for one sort can exceed the server budget when dozens of queries run together. PGTuningLab lets you change one assumption at a time and see which limit matters.

[Download both offline demos](https://github.com/tx4567/PGTuningLab/archive/refs/heads/main.zip) · [Screen tour](docs/SCREENS.md) · [Share a workload](https://github.com/tx4567/PGTuningLab/issues/new)

[![Offline heatmap comparing 12 PostgreSQL workloads. At 160 MiB of work_mem, HTAP reaches 108.9 percent of the example memory budget.](docs/screens/offline-heatmap.png)](docs/screens/offline-heatmap.png)

## Try two experiments

Extract the ZIP and open either HTML file in a browser. Both demos run locally with synthetic data. You can disconnect from the internet. No PostgreSQL installation, account or database credentials are needed.

### 1. When does a memory increase become a problem?

Open [Heatmap.html](Heatmap.html), select **HTAP** (mixed transactions and analytics) and move proposed `work_mem` to **160 MiB**. The model goes from **50 to 122 GiB** against a **112 GiB** budget. Reduce the process count and watch the same setting behave differently. Each row represents a separate workload.

### 2. Why didn't a higher worker limit help?

Open [Relationships.html](Relationships.html) and choose **Parallel worker limits**. Raise `max_parallel_workers_per_gather` from **4 to 8**. Six of the eight parallel slots are busy, so the ceiling stays at **2**. Reduce **Parallel workers busy** to **2** and the ceiling rises to **6**. A real query may launch fewer workers.

[![Worker limits demo showing the per-Gather cap of eight, two parallel slots free and seven background slots free.](docs/screens/worker-limits.png)](docs/screens/worker-limits.png)

## Inside the desktop preview

The desktop build reads a connected PostgreSQL instance and lets you explore a proposal alongside live settings. In this example, changing four settings affects the twelve workloads differently. Select a cell to trace the result back to its assumptions.

[![Desktop preview with four proposed settings and a comparison of memory and worker demand across twelve workloads.](docs/screens/desktop-heatmap.png)](docs/SCREENS.md)

[Explore the workload and autovacuum maps →](docs/SCREENS.md)

**Availability.** This repository includes the two offline demos and a preview of the desktop application under development. The desktop source and executable are outside this distribution. The screenshots use a disposable lab server. Model estimates show possible pressure points. Validate changes with a repeatable test of your own workload before using them in production.

## How to use the connected desktop preview

Use a dedicated **PGTuningLab** database on each isolated test instance. Select it when connecting. Setup, measurement and teardown use that same database and role. To switch databases, finish cleanup, disconnect and reconnect.

The test login needs database `CONNECT` and `CREATE` with normal catalog access. It owns the synthetic objects and can remove them without superuser privileges. Server changes and recovery have separate requirements. The offline demos need no database login.

[Set up the database, check permissions and handle interrupted teardown](docs/DATABASE-ACCESS.md)

## What should we model next?

[Describe a tuning problem](https://github.com/tx4567/PGTuningLab/issues/new) with your PostgreSQL major version, workload, the settings involved and the metric you expected to change. Use made-up values and omit server names, credentials, logs and customer data.
