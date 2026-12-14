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

<p align="center">
  <img src="https://github.com/dodjdnh/dodjdnh/raw/main/assets/art.gif" alt="art" width="140px" />
</p>

</div>

---

Open-source contributor focusing on **cloud-native middleware, distributed systems observability, and Go infrastructure** (**OSPP 2026** @ Apache Dubbo). Passionate about building reliable metrics, tracing, and control-plane tooling, while expanding into AI infrastructure.

📫 **Email is the best way to reach me**: [yaojiaangyao@gmail.com](mailto:yaojiaangyao@gmail.com)

---

### 🔭 Open Source Contributions

[![Apache PRs](https://img.shields.io/badge/Apache_Foundation-30_PRs_(22_Merged)-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+org%3Aapache)
[![All Public PRs](https://img.shields.io/badge/All_Public_PRs-View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+is%3Apublic)

<details>
<summary><b>1. RPC Runtime, Load Balancing &amp; OpenTelemetry — <code>apache/dubbo-go</code> (10 Merged, 2 Open)</b></summary>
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
| [#3953](https://github.com/apache/dubbo-go/pull/3953) | **fix(directory)**: Clean up RPC status entries by invoker lifetime | `Open` |
| [#3922](https://github.com/apache/dubbo-go/pull/3922) | **fix(cluster)**: Stop marking invoked invokers unhealthy and spawning per-call blacklist goroutines | `Open` |

</details>

<details>
<summary><b>2. Cloud-Native Observability, Console &amp; K8s Governance — <code>apache/dubbo-admin</code> (9 Merged)</b></summary>
<br>

*Building end-to-end observability across Prometheus, Grafana, Jaeger, Loki/Elasticsearch, Kubernetes, and generic invocation tooling in [`apache/dubbo-admin`](https://github.com/apache/dubbo-admin).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1655](https://github.com/apache/dubbo-admin/pull/1655) | **fix(console)**: Propagate `timeoutMs` to Dubbo and Triple generic invoke client | `Merged` |
| [#1652](https://github.com/apache/dubbo-admin/pull/1652) | **test(generic)**: Add isolated Go v3.3.0 provider E2E harness and usage guide | `Merged` |
| [#1587](https://github.com/apache/dubbo-admin/pull/1587) | **feat(log)**: Integrate Loki and Elasticsearch log observability into Dubbo Admin | `Merged` |
| [#1591](https://github.com/apache/dubbo-admin/pull/1591) | **feat(metrics)**: Unify `dubbo-go` and Java metrics in shared Grafana dashboards | `Merged` |
| [#1607](https://github.com/apache/dubbo-admin/pull/1607) | **feat(observability)**: Correlate Jaeger distributed traces with Dubbo RPC metrics | `Merged` |
| [#1584](https://github.com/apache/dubbo-admin/pull/1584) | **fix(k8s)**: Identify service instance traces accurately via Kubernetes Pod IP | `Merged` |
| [#1573](https://github.com/apache/dubbo-admin/pull/1573) | **fix(k8s)**: Complete Kubernetes provisioning for observability dashboards & manifests ([#1571](https://github.com/apache/dubbo-admin/pull/1571), [#1569](https://github.com/apache/dubbo-admin/pull/1569)) | `Merged` |

</details>

<details>
<summary><b>3. Distributed Workflow Scheduling — <code>apache/dolphinscheduler</code> (2 Merged, 4 Open)</b></summary>
<br>

*Contributing typed API response refactoring, master integration tests, and cloud task documentation for [`apache/dolphinscheduler`](https://github.com/apache/dolphinscheduler).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#18848](https://github.com/apache/dolphinscheduler/pull/18848) | **test(master)**: Add integration test for first matching Switch branch | `Merged` |
| [#18846](https://github.com/apache/dolphinscheduler/pull/18846) | **docs(emr)**: Document AWS authentication for Amazon EMR tasks | `Merged` |
| [#18896](https://github.com/apache/dolphinscheduler/pull/18896) | **refactor(api)**: Refactor project detail and paging read endpoints to typed service responses | `Open` |
| [#18883](https://github.com/apache/dolphinscheduler/pull/18883) | **refactor(api)**: Refactor project parameter and preference read endpoints to typed service responses | `Open` |
| [#18882](https://github.com/apache/dolphinscheduler/pull/18882) | **refactor(api)**: Refactor user and logger read endpoints to typed service responses | `Open` |
| [#18880](https://github.com/apache/dolphinscheduler/pull/18880) | **refactor(api)**: Refactor paginated workflow instance and schedule read endpoints to typed service responses | `Open` |

</details>

<details>
<summary><b>4. Distributed Observability Database — <code>apache/skywalking-banyandb</code> (2 Open)</b></summary>
<br>

*Fixing liaison startup safety and multi-group query resource lifecycle in [`apache/skywalking-banyandb`](https://github.com/apache/skywalking-banyandb).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1529](https://github.com/apache/skywalking-banyandb/pull/1529) | **fix(liaison)**: Prevent gRPC Serve panic on reloader startup failure | `Open` |
| [#1522](https://github.com/apache/skywalking-banyandb/pull/1522) | **fix(liaison)**: Release acquired groups on partial multi-group query failure | `Open` |

</details>

<details>
<summary><b>📦 Other Notable Contributions & Tooling</b></summary>
<br>

- **[chuspeeism/dashi-taskboard#178](https://github.com/chuspeeism/dashi-taskboard/pull/178)** — Add project README document view, REST API, and CLI support (`Merged`)
- **[chuspeeism/dashi-taskboard#74](https://github.com/chuspeeism/dashi-taskboard/pull/74)** — Support task and comment attachment uploads in `taskctl` CLI (`Merged`)
- **[Waishnav/devspace#43](https://github.com/Waishnav/devspace/pull/43)** — Fix checkout workspace opening for Windows drive roots (`Merged`)

</details>
