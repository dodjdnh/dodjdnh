<div align="center">

### Alic (`dodjdnh`)
<sup><i>Cloud-Native · Distributed Systems · Observability · AI Infra</i></sup>

<p>
<samp>
/ <a href="https://heyalic.me">heyalic.me</a>
/ <a href="https://daily.heyalic.me">blog</a>
/ <a href="https://x.com/YaoAng25663">x</a>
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

[![Apache PRs](https://img.shields.io/badge/Apache_Foundation-20_PRs_(17_Merged)-D22128?style=flat-square&logo=apache&logoColor=white)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+org%3Aapache)
[![All Public PRs](https://img.shields.io/badge/All_Public_PRs-View_on_GitHub-181717?style=flat-square&logo=github)](https://github.com/pulls?q=is%3Apr+author%3Adodjdnh+is%3Apublic)

<details>
<summary><b>1. RPC Runtime, Load Balancing &amp; OpenTelemetry — <code>apache/dubbo-go</code> (7 Merged, 1 Open)</b></summary>
<br>

*Designing accurate, low-overhead RPC telemetry, load balancing fixes, and aligning OpenTelemetry trace/metric semantics in [`apache/dubbo-go`](https://github.com/apache/dubbo-go).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#3784](https://github.com/apache/dubbo-go/pull/3784) | **feat(metrics)**: Add request-scoped RPC network and codec failure metrics | `Merged` |
| [#3867](https://github.com/apache/dubbo-go/pull/3867) | **feat(observability)**: Unify RPC error attribution across metrics, trace, and triple | `Open` |
| [#3791](https://github.com/apache/dubbo-go/pull/3791) | **feat(metrics)**: Add opt-in RPC latency histograms with configurable buckets ([samples#1158](https://github.com/apache/dubbo-go-samples/pull/1158)) | `Merged` |
| [#3838](https://github.com/apache/dubbo-go/pull/3838) | **feat(otel)**: Add consumer logical span and cluster routing/retry diagnostics | `Merged` |
| [#3805](https://github.com/apache/dubbo-go/pull/3805) | **fix(metrics)**: Record RPC metrics synchronously to prevent event loss under concurrency | `Merged` |
| [#3765](https://github.com/apache/dubbo-go/pull/3765) | **fix(metrics)**: Refresh sliding-window metrics on Prometheus scrape collection | `Merged` |
| [#3890](https://github.com/apache/dubbo-go/pull/3890) | **fix(loadbalance)**: Persist IWRR scheduling state across selections | `Merged` |
| [#3724](https://github.com/apache/dubbo-go/pull/3724) | **fix(otel)**: Align RPC Trace `rpc.service` attribute with Metric interface semantics | `Merged` |

</details>

<details>
<summary><b>2. Cloud-Native Observability, Console &amp; K8s Governance — <code>apache/dubbo-admin</code> (7 Merged, 2 Open)</b></summary>
<br>

*Building end-to-end observability across Prometheus, Grafana, Jaeger, Loki/Elasticsearch, Kubernetes, and generic invocation tooling in [`apache/dubbo-admin`](https://github.com/apache/dubbo-admin).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#1587](https://github.com/apache/dubbo-admin/pull/1587) | **feat(log)**: Integrate Loki and Elasticsearch log observability into Dubbo Admin | `Merged` |
| [#1652](https://github.com/apache/dubbo-admin/pull/1652) | **test(generic)**: Add isolated Go v3.3.0 provider E2E harness and usage guide | `Open` |
| [#1655](https://github.com/apache/dubbo-admin/pull/1655) | **fix(console)**: Propagate `timeoutMs` to Dubbo and Triple generic invoke client | `Open` |
| [#1591](https://github.com/apache/dubbo-admin/pull/1591) | **feat(metrics)**: Unify `dubbo-go` and Java metrics in shared Grafana dashboards | `Merged` |
| [#1607](https://github.com/apache/dubbo-admin/pull/1607) | **feat(observability)**: Correlate Jaeger distributed traces with Dubbo RPC metrics | `Merged` |
| [#1584](https://github.com/apache/dubbo-admin/pull/1584) | **fix(k8s)**: Identify service instance traces accurately via Kubernetes Pod IP | `Merged` |
| [#1573](https://github.com/apache/dubbo-admin/pull/1573) | **fix(k8s)**: Complete Kubernetes provisioning for observability dashboards & manifests ([#1571](https://github.com/apache/dubbo-admin/pull/1571), [#1569](https://github.com/apache/dubbo-admin/pull/1569)) | `Merged` |

</details>

<details>
<summary><b>3. Distributed Workflow Scheduling — <code>apache/dolphinscheduler</code> (2 Merged)</b></summary>
<br>

*Contributing integration tests and cloud task documentation for [`apache/dolphinscheduler`](https://github.com/apache/dolphinscheduler).*

| PR | Technical Contribution | Status |
| :--- | :--- | :---: |
| [#18848](https://github.com/apache/dolphinscheduler/pull/18848) | **test(master)**: Add integration test for first matching Switch branch | `Merged` |
| [#18846](https://github.com/apache/dolphinscheduler/pull/18846) | **docs(emr)**: Document AWS authentication for Amazon EMR tasks | `Merged` |

</details>

<details>
<summary><b>📦 Other Notable Contributions & Tooling</b></summary>
<br>

- **[chuspeeism/dashi-taskboard#178](https://github.com/chuspeeism/dashi-taskboard/pull/178)** — Add project README document view, REST API, and CLI support (`Merged`)
- **[chuspeeism/dashi-taskboard#74](https://github.com/chuspeeism/dashi-taskboard/pull/74)** — Support task and comment attachment uploads in `taskctl` CLI (`Merged`)
- **[Waishnav/devspace#43](https://github.com/Waishnav/devspace/pull/43)** — Fix checkout workspace opening for Windows drive roots (`Merged`)

</details>