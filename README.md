<p align="center">
  <img src="./assets/peony-breeze.webp" width="100%" alt="Peony breeze animated banner">
</p>

<div align="center">

### Alic · `dodjdnh`

Cloud-Native · Distributed Systems · AI for Water Resources · AI Infra

[heyalic.me](https://heyalic.me) &nbsp;·&nbsp; [Blog](https://daily.heyalic.me) &nbsp;·&nbsp; [Email](mailto:yaojiaangyao@gmail.com)

</div>

Open-source contributor focusing on **cloud-native middleware, distributed systems observability, and Go infrastructure** (**OSPP 2026** @ Apache Dubbo), and actively preparing for **LFX**, **GSoC**, and **OSPP**. Beyond cloud-native open source, I work on **AI for Water Resources** with multiple papers under review at top-tier journals, while exploring opportunities in **Embodied AI** and **inference optimization**.

📫 **Email is the best way to reach me**: [yaojiaangyao@gmail.com](mailto:yaojiaangyao@gmail.com)

## Open Source Contributions

[**62 Apache PRs**](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+org%3Aapache) · 47 merged · 15 open · [All public PRs](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+is%3Apublic)

<details>
<summary><b>View by project</b> &nbsp;<sub>Dubbo Go · Dubbo Admin · DolphinScheduler · BanyanDB · Seata Go · Other</sub></summary>

<br>

<details>
<summary><img src="./assets/sunrise.png" width="34" align="middle" alt=""> <b>Dubbo Go</b> &nbsp;<sub>13&nbsp;merged&nbsp;·&nbsp;2&nbsp;open</sub></summary>

**RPC Runtime, Load Balancing & OpenTelemetry**

Designing accurate, low-overhead RPC telemetry, cluster/directory reliability fixes, load balancing improvements, and aligning OpenTelemetry trace/metric semantics in [`apache/dubbo-go`](https://github.com/apache/dubbo-go).

#### Merged

- [#3980](https://github.com/apache/dubbo-go/pull/3980)  **fix(cluster)**: Honor context cancellation and first-success semantics in forking
- [#3953](https://github.com/apache/dubbo-go/pull/3953)  **fix(directory)**: Tie RPC status cleanup to invoker and call lifetimes
- [#3949](https://github.com/apache/dubbo-go/pull/3949)  **fix(cluster)**: Honor context cancellation in broadcast
- [#3928](https://github.com/apache/dubbo-go/pull/3928)  **fix(protocol)**: Update RPC status max elapsed atomically
- [#3922](https://github.com/apache/dubbo-go/pull/3922)  **fix(cluster)**: Stop marking invoked invokers unhealthy and spawning per-call blacklist goroutines
- [#3890](https://github.com/apache/dubbo-go/pull/3890)  **fix(loadbalance)**: Persist IWRR scheduling state across selections
- [#3867](https://github.com/apache/dubbo-go/pull/3867)  **feat(observability)**: Unify RPC error attribution across metrics, trace, and triple
- [#3838](https://github.com/apache/dubbo-go/pull/3838)  **feat(otel)**: Add consumer logical span and cluster routing/retry diagnostics
- [#3805](https://github.com/apache/dubbo-go/pull/3805)  **fix(metrics)**: Record RPC metrics synchronously to prevent event loss under concurrency
- [#3791](https://github.com/apache/dubbo-go/pull/3791)  **feat(metrics)**: Add opt-in RPC latency histograms with configurable buckets ([samples#1158](https://github.com/apache/dubbo-go-samples/pull/1158))
- [#3784](https://github.com/apache/dubbo-go/pull/3784)  **feat(metrics)**: Add request-scoped RPC network and codec failure metrics
- [#3765](https://github.com/apache/dubbo-go/pull/3765)  **fix(metrics)**: Refresh sliding-window metrics on Prometheus scrape collection
- [#3724](https://github.com/apache/dubbo-go/pull/3724)  **fix(otel)**: Align RPC Trace `rpc.service` attribute with Metric interface semantics

#### Open

- [#4084](https://github.com/apache/dubbo-go/pull/4084)  **feat(cluster)**: Skip blacklisted invokers during cluster selection
- [#4029](https://github.com/apache/dubbo-go/pull/4029)  **fix(cluster)**: Stop failover retries on canceled contexts and non-retryable errors

</details>

<details>
<summary><img src="./assets/peaks.png" width="34" align="middle" alt=""> <b>Dubbo Admin</b> &nbsp;<sub>10&nbsp;merged&nbsp;·&nbsp;5&nbsp;open</sub></summary>

**Cloud-Native Observability, Console & K8s Governance**

Building end-to-end observability across Prometheus, Grafana, Jaeger, Loki/Elasticsearch, Kubernetes, multi-replica storage HA, operation audit, OAuth2 session HA, and generic invocation tooling in [`apache/dubbo-admin`](https://github.com/apache/dubbo-admin).

#### Merged

- [#1698](https://github.com/apache/dubbo-admin/pull/1698)  **feat(store)**: Harden GormStore for multi-replica HA, queries, and pool config
- [#1655](https://github.com/apache/dubbo-admin/pull/1655)  **fix(console)**: Propagate `timeoutMs` to Dubbo and Triple generic invoke client
- [#1652](https://github.com/apache/dubbo-admin/pull/1652)  **test(generic)**: Add isolated Go v3.3.0 provider E2E harness and usage guide
- [#1607](https://github.com/apache/dubbo-admin/pull/1607)  **feat(observability)**: Correlate Jaeger distributed traces with Dubbo RPC metrics
- [#1591](https://github.com/apache/dubbo-admin/pull/1591)  **feat(metrics)**: Unify `dubbo-go` and Java metrics in shared Grafana dashboards
- [#1587](https://github.com/apache/dubbo-admin/pull/1587)  **feat(log)**: Integrate Loki and Elasticsearch log observability into Dubbo Admin
- [#1584](https://github.com/apache/dubbo-admin/pull/1584)  **fix(k8s)**: Identify service instance traces accurately via Kubernetes Pod IP
- [#1573](https://github.com/apache/dubbo-admin/pull/1573)  **fix(k8s)**: Complete Kubernetes provisioning for observability dashboards & manifests ([#1571](https://github.com/apache/dubbo-admin/pull/1571), [#1569](https://github.com/apache/dubbo-admin/pull/1569))

#### Open

- [#1715](https://github.com/apache/dubbo-admin/pull/1715)  **feat(ui)**: Always show GitHub and Google OAuth entries on login page
- [#1714](https://github.com/apache/dubbo-admin/pull/1714)  **feat(ui)**: Add operation audit log query and detail drawer
- [#1711](https://github.com/apache/dubbo-admin/pull/1711)  **feat(audit)**: Add unified operation audit foundation and instrument write endpoints
- [#1707](https://github.com/apache/dubbo-admin/pull/1707)  **feat(auth)**: Make OAuth2 transactions and server-side sessions multi-replica safe
- [#1697](https://github.com/apache/dubbo-admin/pull/1697)  **feat(diagnostics)**: Gate pprof behind config and implement real health probes

</details>

<details>
<summary><img src="./assets/lake.png" width="34" align="middle" alt=""> <b>DolphinScheduler</b> &nbsp;<sub>10&nbsp;merged&nbsp;·&nbsp;3&nbsp;open</sub></summary>

**Distributed Workflow Scheduling**

Contributing typed API response refactoring, status code migration, master integration tests, and cloud task documentation for [`apache/dolphinscheduler`](https://github.com/apache/dolphinscheduler).

#### Merged

- [#19011](https://github.com/apache/dolphinscheduler/pull/19011)  **refactor(api)**: Migrate Result and Status codes from Integer to String
- [#18904](https://github.com/apache/dolphinscheduler/pull/18904)  **refactor(api)**: Specify generic Result types for read controller endpoints
- [#18903](https://github.com/apache/dolphinscheduler/pull/18903)  **refactor(api)**: Refactor workflow/task definition version and task instance paging endpoints to typed service responses
- [#18900](https://github.com/apache/dolphinscheduler/pull/18900)  **refactor(api)**: Refactor environment, worker group, and K8s namespace read endpoints to typed service responses
- [#18896](https://github.com/apache/dolphinscheduler/pull/18896)  **refactor(api)**: Refactor project detail and paging read endpoints to typed service responses
- [#18883](https://github.com/apache/dolphinscheduler/pull/18883)  **refactor(api)**: Refactor project parameter and preference read endpoints to typed service responses
- [#18882](https://github.com/apache/dolphinscheduler/pull/18882)  **refactor(api)**: Refactor user and logger read endpoints to typed service responses
- [#18880](https://github.com/apache/dolphinscheduler/pull/18880)  **refactor(api)**: Refactor paginated workflow instance and schedule read endpoints to typed service responses
- [#18848](https://github.com/apache/dolphinscheduler/pull/18848)  **test(master)**: Add integration test for first matching Switch branch
- [#18846](https://github.com/apache/dolphinscheduler/pull/18846)  **docs(emr)**: Document AWS authentication for Amazon EMR tasks

#### Open

- [#19049](https://github.com/apache/dolphinscheduler/pull/19049)  **refactor(api)**: Refactor project list read endpoints to typed service responses
- [#18984](https://github.com/apache/dolphinscheduler/pull/18984)  **refactor(api)**: Introduce ApiStatus interface and split TenantStatus from Status
- [#18932](https://github.com/apache/dolphinscheduler/pull/18932)  **refactor(api)**: Replace Map read responses with typed DTO/VO for sub-workflow and lineage endpoints

</details>

<details>
<summary><img src="./assets/aurora.png" width="34" align="middle" alt=""> <b>BanyanDB</b> &nbsp;<sub>13&nbsp;merged&nbsp;·&nbsp;1&nbsp;open</sub></summary>

**SkyWalking BanyanDB · Distributed Observability Database**

Improving BydbQL planner/validator correctness, Measure QL scalar function design & pipeline, MCP query safety, liaison startup safety, and multi-group query resource lifecycle in [`apache/skywalking-banyandb`](https://github.com/apache/skywalking-banyandb).

#### Merged

- [#1668](https://github.com/apache/skywalking-banyandb/pull/1668)  **fix(bydbctl)**: Ignore semicolons inside quoted BydbQL candidate literals
- [#1651](https://github.com/apache/skywalking-banyandb/pull/1651)  **feat(ql)**: Add Measure QL date/time scalar functions
- [#1646](https://github.com/apache/skywalking-banyandb/pull/1646)  **feat(ql)**: Add Measure QL string scalar functions
- [#1642](https://github.com/apache/skywalking-banyandb/pull/1642)  **feat(ql)**: Add Measure QL math scalar functions
- [#1615](https://github.com/apache/skywalking-banyandb/pull/1615)  **fix(bydbctl)**: Check TIME and LIMIT clauses from parsed AST
- [#1593](https://github.com/apache/skywalking-banyandb/pull/1593)  **feat(ql)**: Add Measure QL scalar function registry and generic call pipeline
- [#1570](https://github.com/apache/skywalking-banyandb/pull/1570)  **docs(design)**: Add Measure QL Catalog C1 scalar functions design
- [#1552](https://github.com/apache/skywalking-banyandb/pull/1552)  **fix(bydbctl)**: Allow Measure field filters and scalar ORDER BY in planner
- [#1551](https://github.com/apache/skywalking-banyandb/pull/1551)  **fix(mcp)**: Ignore statement and comment markers inside quoted BydbQL literals
- [#1541](https://github.com/apache/skywalking-banyandb/pull/1541)  **fix(bydbctl)**: Align SemanticValidator with Measure QL Core SQL
- [#1540](https://github.com/apache/skywalking-banyandb/pull/1540)  **fix(bydbctl)**: Decide BydbQL read-only status from parsed AST
- [#1529](https://github.com/apache/skywalking-banyandb/pull/1529)  **fix(liaison)**: Prevent gRPC Serve panic on reloader startup failure
- [#1522](https://github.com/apache/skywalking-banyandb/pull/1522)  **fix(liaison)**: Release acquired groups on partial multi-group query failure

#### Open

- [#1676](https://github.com/apache/skywalking-banyandb/pull/1676)  **docs(ql)**: Align docs, bydbctl, MCP, and integration tests with Measure QL scalar functions

</details>

<details>
<summary><img src="./assets/moon.png" width="34" align="middle" alt=""> <b>Seata Go</b> &nbsp;<sub>4&nbsp;open</sub></summary>

**Distributed Transactions**

Hardening TCC, XA, and Saga transaction reliability, concurrency safety, benchmarking, and error handling in [`apache/incubator-seata-go`](https://github.com/apache/incubator-seata-go).

#### Open

- [#1275](https://github.com/apache/incubator-seata-go/pull/1275)  **test(saga)**: Add reproducible in-memory Saga throughput benchmark
- [#1273](https://github.com/apache/incubator-seata-go/pull/1273)  **fix(tcc)**: Guard parameter reflection panics and set default resource group id
- [#1271](https://github.com/apache/incubator-seata-go/pull/1271)  **fix(xa)**: Classify PostgreSQL missing prepared transactions and guard driver assertions
- [#1270](https://github.com/apache/incubator-seata-go/pull/1270)  **fix(saga)**: Synchronize state machine repository access and return registration errors

</details>

<details>
<summary><img src="./assets/cabin.png" width="34" align="middle" alt=""> <b>Other contributions</b> &nbsp;<sub>4&nbsp;merged</sub></summary>

**Other Notable Contributions & Tooling**

- **[DanMo661/xuexitong-cli#10](https://github.com/DanMo661/xuexitong-cli/pull/10)** — Filter peer-review entries and paginate worklist (`Merged`)
- **[chuspeeism/dashi-taskboard#178](https://github.com/chuspeeism/dashi-taskboard/pull/178)** — Add project README document view, REST API, and CLI support (`Merged`)
- **[chuspeeism/dashi-taskboard#74](https://github.com/chuspeeism/dashi-taskboard/pull/74)** — Support task and comment attachment uploads in `taskctl` CLI (`Merged`)
- **[Waishnav/devspace#43](https://github.com/Waishnav/devspace/pull/43)** — Fix checkout workspace opening for Windows drive roots (`Merged`)

</details>

</details>
