<p align="center">
  <a href="./assets/art.gif">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/alic-dark.webp">
      <source media="(prefers-color-scheme: light)" srcset="./assets/alic-light.webp">
      <img src="./assets/alic-light.webp" width="100%" alt="Alic’s orange-headed figure in a suit by a mountain lake">
    </picture>
  </a>
</p>

<div align="center">

### Alic (`dodjdnh`)
<sup><i>Cloud-Native · Distributed Systems · Observability · AI Infra</i></sup>

<p>
<samp>
/ <a href="https://heyalic.me">heyalic.me</a>
/ <a href="https://daily.heyalic.me">blog</a>
/ <a href="mailto:yaojiaangyao@gmail.com">email</a> /
</samp>
</p>

</div>

---

Open-source contributor focusing on **cloud-native middleware, distributed systems observability, and Go infrastructure** (**OSPP 2026** @ Apache Dubbo). Passionate about building reliable metrics, tracing, and control-plane tooling, while expanding into AI infrastructure.

📫 **Email is the best way to reach me**: [yaojiaangyao@gmail.com](mailto:yaojiaangyao@gmail.com)

---

### 🔭 Open Source Contributions

[![Apache PRs](https://img.shields.io/badge/Apache_Foundation-44_PRs_(30_Merged)-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+org%3Aapache)
[![All Public PRs](https://img.shields.io/badge/All_Public_PRs-View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+is%3Apublic)

<details>
<summary><b>1. RPC Runtime, Load Balancing &amp; OpenTelemetry — <code>apache/dubbo-go</code> (10 Merged, 3 Open)</b></summary>
<br>

*Designing accurate, low-overhead RPC telemetry, cluster/directory reliability fixes, load balancing improvements, and aligning OpenTelemetry trace/metric semantics in [`apache/dubbo-go`](https://github.com/apache/dubbo-go).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#3867](https://github.com/apache/dubbo-go/pull/3867) | **feat(observability)**: Unify RPC error attribution across metrics, trace, and triple | `Merged` |
| [#3784](https://github.com/apache/dubbo-go/pull/3784) | **feat(metrics)**: Add request-scoped RPC network and codec failure metrics | `Merged` |
| [#3791](https://github.com/apache/dubbo-go/pull/3791) | **feat(metrics)**: Add opt-in RPC latency histograms with configurable buckets ([samples#1158](https://github.com/apache/dubbo-go-samples/pull/1158)) | `Merged` |
| [#3838](https://github.com/apache/dubbo-go/pull/3838) | **feat(otel)**: Add consumer logical span and cluster routing/retry diagnostics | `Merged` |
| [#3949](https://github.com/apache/dubbo-go/pull/3949) | **fix(cluster)**: Honor context cancellation in broadcast | `Merged` |
| [#3928](https://github.com/apache/dubbo-go/pull/3928) | **fix(protocol)**: Update RPC status max elapsed atomically | `Merged` |
| [#3890](https://github.com/apache/dubbo-go/pull/3890) | **fix(loadbalance)**: Persist IWRR scheduling state across selections | `Merged` |
| [#3805](https://github.com/apache/dubbo-go/pull/3805) | **fix(metrics)**: Record RPC metrics synchronously to prevent event loss under concurrency | `Merged` |
| [#3765](https://github.com/apache/dubbo-go/pull/3765) | **fix(metrics)**: Refresh sliding-window metrics on Prometheus scrape collection | `Merged` |
| [#3724](https://github.com/apache/dubbo-go/pull/3724) | **fix(otel)**: Align RPC Trace `rpc.service` attribute with Metric interface semantics | `Merged` |
| [#3980](https://github.com/apache/dubbo-go/pull/3980) | **fix(cluster)**: Honor context cancellation and first-success semantics in forking | `Open` |
| [#3953](https://github.com/apache/dubbo-go/pull/3953) | **fix(directory)**: Tie RPC status cleanup to invoker and call lifetimes | `Open` |
| [#3922](https://github.com/apache/dubbo-go/pull/3922) | **fix(cluster)**: Stop marking invoked invokers unhealthy and spawning per-call blacklist goroutines | `Open` |

</details>

<details>
<summary><b>2. Cloud-Native Observability, Console &amp; K8s Governance — <code>apache/dubbo-admin</code> (9 Merged, 2 Open)</b></summary>
<br>

*Building end-to-end observability across Prometheus, Grafana, Jaeger, Loki/Elasticsearch, Kubernetes, multi-replica storage HA, and generic invocation tooling in [`apache/dubbo-admin`](https://github.com/apache/dubbo-admin).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1655](https://github.com/apache/dubbo-admin/pull/1655) | **fix(console)**: Propagate `timeoutMs` to Dubbo and Triple generic invoke client | `Merged` |
| [#1652](https://github.com/apache/dubbo-admin/pull/1652) | **test(generic)**: Add isolated Go v3.3.0 provider E2E harness and usage guide | `Merged` |
| [#1587](https://github.com/apache/dubbo-admin/pull/1587) | **feat(log)**: Integrate Loki and Elasticsearch log observability into Dubbo Admin | `Merged` |
| [#1591](https://github.com/apache/dubbo-admin/pull/1591) | **feat(metrics)**: Unify `dubbo-go` and Java metrics in shared Grafana dashboards | `Merged` |
| [#1607](https://github.com/apache/dubbo-admin/pull/1607) | **feat(observability)**: Correlate Jaeger distributed traces with Dubbo RPC metrics | `Merged` |
| [#1584](https://github.com/apache/dubbo-admin/pull/1584) | **fix(k8s)**: Identify service instance traces accurately via Kubernetes Pod IP | `Merged` |
| [#1573](https://github.com/apache/dubbo-admin/pull/1573) | **fix(k8s)**: Complete Kubernetes provisioning for observability dashboards & manifests ([#1571](https://github.com/apache/dubbo-admin/pull/1571), [#1569](https://github.com/apache/dubbo-admin/pull/1569)) | `Merged` |
| [#1698](https://github.com/apache/dubbo-admin/pull/1698) | **feat(store)**: Harden GormStore for multi-replica HA, queries, and pool config | `Open` |
| [#1697](https://github.com/apache/dubbo-admin/pull/1697) | **feat(diagnostics)**: Gate pprof behind config and implement real health probes | `Open` |

</details>

<details>
<summary><b>3. Distributed Workflow Scheduling — <code>apache/dolphinscheduler</code> (6 Merged, 4 Open)</b></summary>
<br>

*Contributing typed API response refactoring, master integration tests, and cloud task documentation for [`apache/dolphinscheduler`](https://github.com/apache/dolphinscheduler).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#18900](https://github.com/apache/dolphinscheduler/pull/18900) | **refactor(api)**: Refactor environment, worker group, and K8s namespace read endpoints to typed service responses | `Merged` |
| [#18883](https://github.com/apache/dolphinscheduler/pull/18883) | **refactor(api)**: Refactor project parameter and preference read endpoints to typed service responses | `Merged` |
| [#18882](https://github.com/apache/dolphinscheduler/pull/18882) | **refactor(api)**: Refactor user and logger read endpoints to typed service responses | `Merged` |
| [#18880](https://github.com/apache/dolphinscheduler/pull/18880) | **refactor(api)**: Refactor paginated workflow instance and schedule read endpoints to typed service responses | `Merged` |
| [#18848](https://github.com/apache/dolphinscheduler/pull/18848) | **test(master)**: Add integration test for first matching Switch branch | `Merged` |
| [#18846](https://github.com/apache/dolphinscheduler/pull/18846) | **docs(emr)**: Document AWS authentication for Amazon EMR tasks | `Merged` |
| [#18932](https://github.com/apache/dolphinscheduler/pull/18932) | **refactor(api)**: Replace Map read responses with typed DTO/VO for sub-workflow and lineage endpoints | `Open` |
| [#18904](https://github.com/apache/dolphinscheduler/pull/18904) | **refactor(api)**: Specify generic Result types for read controller endpoints | `Open` |
| [#18903](https://github.com/apache/dolphinscheduler/pull/18903) | **refactor(api)**: Refactor workflow/task definition version and task instance paging endpoints to typed service responses | `Open` |
| [#18896](https://github.com/apache/dolphinscheduler/pull/18896) | **refactor(api)**: Refactor project detail and paging read endpoints to typed service responses | `Open` |

</details>

<details>
<summary><b>4. Distributed Observability Database — <code>apache/skywalking-banyandb</code> (4 Merged, 2 Open)</b></summary>
<br>

*Improving BydbQL planner/validator correctness, MCP query safety, liaison startup safety, and multi-group query resource lifecycle in [`apache/skywalking-banyandb`](https://github.com/apache/skywalking-banyandb).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1541](https://github.com/apache/skywalking-banyandb/pull/1541) | **fix(bydbctl)**: Align SemanticValidator with Measure QL Core SQL | `Merged` |
| [#1540](https://github.com/apache/skywalking-banyandb/pull/1540) | **fix(bydbctl)**: Decide BydbQL read-only status from parsed AST | `Merged` |
| [#1529](https://github.com/apache/skywalking-banyandb/pull/1529) | **fix(liaison)**: Prevent gRPC Serve panic on reloader startup failure | `Merged` |
| [#1522](https://github.com/apache/skywalking-banyandb/pull/1522) | **fix(liaison)**: Release acquired groups on partial multi-group query failure | `Merged` |
| [#1552](https://github.com/apache/skywalking-banyandb/pull/1552) | **fix(bydbctl)**: Allow Measure field filters and scalar ORDER BY in planner | `Open` |
| [#1551](https://github.com/apache/skywalking-banyandb/pull/1551) | **fix(mcp)**: Ignore statement and comment markers inside quoted BydbQL literals | `Open` |

</details>

<details>
<summary><b>5. Distributed Transactions — <code>apache/incubator-seata-go</code> (3 Open)</b></summary>
<br>

*Hardening TCC, XA, and Saga transaction reliability, concurrency safety, and error handling in [`apache/incubator-seata-go`](https://github.com/apache/incubator-seata-go).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1273](https://github.com/apache/incubator-seata-go/pull/1273) | **fix(tcc)**: Guard parameter reflection panics and set default resource group id | `Open` |
| [#1271](https://github.com/apache/incubator-seata-go/pull/1271) | **fix(xa)**: Classify PostgreSQL missing prepared transactions and guard driver assertions | `Open` |
| [#1270](https://github.com/apache/incubator-seata-go/pull/1270) | **fix(saga)**: Synchronize state machine repository access and return registration errors | `Open` |

</details>

<details>
<summary><b>📦 Other Notable Contributions & Tooling</b></summary>
<br>

- **[chuspeeism/dashi-taskboard#178](https://github.com/chuspeeism/dashi-taskboard/pull/178)** — Add project README document view, REST API, and CLI support (`Merged`)
- **[chuspeeism/dashi-taskboard#74](https://github.com/chuspeeism/dashi-taskboard/pull/74)** — Support task and comment attachment uploads in `taskctl` CLI (`Merged`)
- **[Waishnav/devspace#43](https://github.com/Waishnav/devspace/pull/43)** — Fix checkout workspace opening for Windows drive roots (`Merged`)

</details>
