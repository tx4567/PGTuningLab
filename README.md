# PGTuningLab

**Which PostgreSQL setting is actually limiting your workload?**

Imagine increasing the worker limit for a parallel query from four to eight. The server still has only two free slots in its parallel worker pool. The setting changed, but the query can still get at most two workers.

PGTuningLab is a PostgreSQL tuning workbench in development. It aims to show how configuration choices interact and help DBAs test changes against a repeatable baseline.

## What we are building

- Compare current and proposed settings across 12 workload models, from short transactions to analytical queries and mixed loads.
- Follow the relationships between settings and see which limits constrain a workload.
- Separate a model's prediction from measurements of throughput, latency and resource use.

## Try the offline demos

Download this repository as a ZIP, extract it and open either file in a browser. No installation or database access is needed. Both files use synthetic inputs and include their JavaScript source.

- [Heatmap.html](Heatmap.html) compares twelve example workloads. Set proposed work memory to 160 MiB. The HTAP example crosses its 112 GiB memory budget.
- [Relationships.html](Relationships.html) explains individual settings. Select Parallel worker limits and raise the per-Gather cap from four to eight. Watch the effective ceiling stay at two. Reduce busy parallel workers from six to two and the ceiling rises to six.

The numbers are model outputs, not observed performance or recommended production settings.

## Project status

Offline prototypes cover memory demand and parallel worker availability using synthetic examples. The planned desktop workflow opens a local browser interface on the DBA workstation. Live discovery and automated benchmark execution are planned. No production release or performance claims yet.

## Feedback

Which two settings have you seen work against each other? Share a synthetic example, the PostgreSQL major version, the result you expected and the measurement you used. Please leave out credentials, business data, server identifiers and production logs.
