[← PGTuningLab and the offline demos](../README.md)

# From a setting to a testable question

These desktop preview screens use PostgreSQL 18.7 on a disposable local server. The server settings are live readings. Workload assumptions are examples. Select any screenshot for the full-size view.

## 1. Which workloads feel the change?

[![Heatmap with proposed memory, worker and planner changes. The OLAP row is selected.](screens/desktop-heatmap.png)](screens/desktop-heatmap.png)

Read the **OLAP** row across. The proposed sort allowance rises from 4 to 16 MiB. Even though the hash multiplier drops from 2 to 1.5, each hash can now use 24 MiB instead of 8 MiB. With 48 processes, two sorts and three hashes per process, the modeled private memory rises from **1.5 to 4.875 GiB**.

That estimate assumes those operations overlap. A useful test would compare temporary writes and peak memory while the same report runs under the same concurrency.

## 2. What moved on the map?

[![Workload map with a fixed current point and a proposed point higher and farther right.](screens/workload-map.png)](screens/workload-map.png)

**C** marks the current configuration. **P** marks the proposal. Moving right increases the modeled sort and hash allowance. Moving up increases parallel capacity. Neither axis measures speed. Drag the proposal or edit an unlocked setting to explore the trade-off.

For this example, compare workers planned with workers launched and check whether the report finishes sooner.

## 3. When would vacuum become eligible?

[![Autovacuum screen showing current and proposed trigger thresholds for a write-intensive workload.](screens/autovacuum.png)](screens/autovacuum.png)

The write-intensive example holds table activity constant while changing the maintenance settings. For a 250,000-row table with 80,000 dead tuples, compare the current threshold of **50,050** with the proposed **2,550**. Both thresholds have been crossed, but the proposed settings would make the table eligible much earlier. Eligibility alone cannot tell you when a worker will start or finish.

A useful follow-up is to track dead tuples, vacuum duration and foreground write latency together.

[Try the two offline experiments](../README.md#try-two-experiments)
