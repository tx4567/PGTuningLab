[← PGTuningLab and the offline demos](../README.md)

# From a proposed setting to a measured result

[Download Community 3.1 for Windows x64](https://github.com/tx4567/PGTuningLab/releases/download/v3.1/PGTuningLab-Community-3.1-win-x64.zip) · [Release notes and SHA-256 checksum](https://github.com/tx4567/PGTuningLab/releases/tag/v3.1)

**Community 3.1** includes the configuration and modeling tools. Load Testing and Server Performance use recorded examples. The full test runner, diagnostics, scalability and live monitoring screens below show the unrestricted edition.

Start with the [benchmark](#load-testing), [execution plans](#query-resource-analysis), [server timeline](#server-performance) or [scalability results](#scalability-testing). The tour below follows a connected session. Select any image to inspect it at full size.

These desktop preview images come from a disposable Linux lab running PostgreSQL 18.7. The screenshots show synthetic workloads. Host identifiers and the local backup path are masked. The initial connection form shows its default TLS selection. The disposable loopback tests used SSL disabled.

## Connection

[![Connection form with an empty password field.](screens/connect.png)](screens/connect.png)

Select the server **and the test database** at connection time. The runner uses that database for setup, measurements, diagnostics and teardown. [Review the required rights and cleanup procedure](DATABASE-ACCESS.md).

[![Connection inventory with the Databases report, available memory and links to activity, settings, locks and storage reports.](screens/connection.png)](screens/connection.png)

Check the endpoint and role before testing. Sort and filter the inventory to explore databases, sessions, tables, indexes, partitions and locks. Some host and storage details require additional permissions.

## Heatmap

[![Heatmap showing the impact of four draft settings across twelve workloads.](screens/desktop-heatmap.png)](screens/desktop-heatmap.png)

Read the OLAP row across. Raising the sort allowance from 4 to 16 MiB while reducing the hash multiplier from 2 to 1.5 still raises the hash allowance from 8 to 24 MiB. With 48 processes, two sorts and three hashes per process, the modeled demand rises from 1.5 to 4.875 GiB if the operations overlap. Measure actual demand separately.

## Relationships

[![Relationships showing planner and storage inputs and the selected setting.](screens/relationships.png)](screens/relationships.png)

Inspect the settings behind a result. For example, lowering the estimated cost of a random page can affect which access path the planner chooses. Look for the actual scan type in the plan. Open the inline relationship panel to keep your place on the originating screen.

## Workload map

[![Workload map with fixed Current and movable Proposed markers.](screens/workload-map.png)](screens/workload-map.png)

**C** stays fixed. Move **P** or adjust an unlocked slider. Moving right increases the modeled sort and hash allowance. Moving up increases parallel capacity. Neither axis measures speed.

## Scenario comparison

[![Read-only comparison of configuration capacity and workload demand.](screens/scenario-comparison.png)](screens/scenario-comparison.png)

Compare the assumptions behind the twelve scenarios. Use one workload at a time for benchmarking. An order update and a warehouse report have different definitions of a completed operation.

## Autovacuum

[![Write-intensive workload with maintenance trigger estimates and its own workload map.](screens/autovacuum.png)](screens/autovacuum.png)

Hold table activity constant and compare the trigger thresholds. Earlier eligibility can reduce the backlog of dead tuples. It does not guarantee when a worker will start. Check maintenance activity alongside foreground latency.

## Server Configuration

[![Settings catalog, activation filters, proposed values and a shared_buffers explanation.](screens/configuration.png)](screens/configuration.png)

Filter by activation requirement before planning a change. A session comparison covers supported session settings. A restart-only change needs separate activation and verification before it can affect a test.

## Snapshot

[![Configuration snapshot with captured, current and proposed values.](screens/snapshot.png)](screens/snapshot.png)

Review the original values, current session and draft together. Export a settings subset for reference. For recovery across sessions, make a separate manual backup.

## Load Testing

[![Data warehouse test setup with a 50,000-row fixture and three configurations.](screens/load-testing.png)](screens/load-testing.png)

Choose the workload, row count, operation size, clients and rounds. The same settings repeat each round. Configuration order rotates to reduce order effects. Identical settings share one measurement.

| Workload | What the test exercises |
|---|---|
| High transaction | Logged inserts and commit frequency |
| OLTP | Transfers competing for account locks |
| OLAP | Group counts, hashing and spills |
| Data warehouse | Wide sorts, ranking and row width |
| Bulk ingestion / ETL | Batch inserts into an indexed target |
| Read intensive | Indexed lookups over a selected range |
| Write intensive | Repeated indexed updates |
| High concurrency | Competing workers claiming queued jobs |
| Time series | Recent readings over a lookback window |
| HTAP | Joined reports alongside order updates |
| Search intensive | Full-text filtering and ranking |
| Mixed / general purpose | Point updates alongside tenant reads |

[![Active run with progress, elapsed time, server metrics and Stop.](screens/running.png)](screens/running.png)

Watch the current phase or switch to server metrics. Stop requests cancellation and cleanup. If cleanup fails, use **Retry teardown** before disconnecting.

## Performance results

[![Three rounds of warehouse measurements showing execution order, throughput, latency, resource use and regression risks.](screens/results.png)](screens/results.png)

Proposed completed more operations per second in each round. The all-round mean rose from 18.36 to 20.38 ops/s. The p95 fell from 60.001 to 53.624 ms. Here p95 is the 29th timing out of 30 ordered from fastest to slowest. Repeat a small test before drawing conclusions about rare delays.

## Query Resource Analysis

[![Query comparison showing fewer temporary writes and a change from external merge to quicksort.](screens/query-analysis.png)](screens/query-analysis.png)

The first row comes from timed operations. The remaining rows come from one separate diagnostic execution per query type, size and distinct configuration. Diagnostics build fresh data after all timed sizes and the recorded timeline finish. They take additional time, space and WAL. Uncheck the option to skip them.

In this run Proposed used an in-memory sort and wrote zero temporary blocks. The 8 MiB suggestion still wrote 944. Check the operation selector for HTAP and mixed workloads so that fast updates do not obscure a slow report.

[![Original warehouse SQL and an expanded PostgreSQL JSON plan.](screens/plan.png)](screens/plan.png)

Inspect the SQL and original plan to verify the explanation. The displayed sort and hash peaks describe individual operations. Shared reads may have been satisfied by the OS cache.

## Server Performance

[![Live PostgreSQL and host metric panels.](screens/live.png)](screens/live.png)

Watch cluster transactions, cache hits, active connections, blocking, deadlocks and WAL. Optional host counters add CPU, RAM and disk throughput where available. A gap means no reading was available.

[![Server graphs while the warehouse test is running.](screens/monitor-live.png)](screens/monitor-live.png)

[![Completed benchmark recording with phase timestamps while the separate diagnostic pass starts.](screens/server-performance.png)](screens/server-performance.png)

The recording is complete while the banner shows diagnostics starting. Select a timestamp to jump to the first sample after a phase began. Short phases can share an interval. The 12.41 average cluster TPS includes background and setup activity, while the 20.38 ops/s above describes Proposed during timed work. Export the CSV before disconnecting. The session keeps the ten most recent recordings.

## Scalability Testing

[![Scalability setup with 10,000, 25,000 and 50,000 rows.](screens/scalability-setup.png)](screens/scalability-setup.png)

[![Three throughput curves with a separate composite at each row count.](screens/scalability.png)](screens/scalability.png)

At 25,000 rows, Suggested completed 44.23 ops/s and Current completed 33.59. At 50,000 rows, Current led at 19.59 versus 18.13 for Suggested. Each point divides completed operations by total measured seconds at that size. Combining sizes into one average would hide the reversal.

[![50,000-row diagnostic selected in the scalability results.](screens/scale-analysis.png)](screens/scale-analysis.png)

In this separate run Proposed still avoided the spill, but its timed p95 rose to 71.342 ms against 54.930 ms for Current. Check round variability, competing activity and representative concurrency before deciding whether the change is worth the additional memory.

## Change review and recovery

[![Confirmation showing a change limited to the current session.](screens/review.png)](screens/review.png)

Review scope before confirming. Applying a session change affects that connection. Saving a supported setting to the server has broader effects and requires separate privileges.

[![Picker for a previously saved settings backup.](screens/recovery.png)](screens/recovery.png)

Use **Back up all settings** before making changes you may want to reverse. Backups are manual. Review what the login could capture and protect the backup and its recovery keys. A settings backup does not contain your database contents.

**Fides Exchange Holdings Ltd.** · Support and evaluation requests · [support@fides-exchange.com](mailto:support@fides-exchange.com)

[Return to the overview](../README.md) · [Database access and recovery requirements](DATABASE-ACCESS.md)
