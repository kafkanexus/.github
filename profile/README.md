<p align="center">
  <a href="https://github.com/kafkanexus/kafka-nexus">
    <img src="https://github.com/kafkanexus/.github/raw/main/profile/images/banner.png" alt="Kafka Nexus: a fast, secure web UI for Apache Kafka" width="900">
  </a>
</p>

<p align="center">
  <b>A fast, secure web UI for Apache Kafka: management and observability in one dashboard.<br>
  Browse clusters, tail and produce messages, tune topics, watch consumer lag and manage ACLs,
  in your browser, in VS Code or over an API.</b>
</p>

<p align="center">
  <a href="https://github.com/kafkanexus/kafka-nexus/blob/main/docs/getting-started.md">Getting started</a> ·
  <a href="https://github.com/kafkanexus/kafka-nexus/blob/main/docs/README.md">Documentation</a> ·
  <a href="https://github.com/kafkanexus/kafka-nexus/blob/main/docs/vscode.md">VS Code extension</a> ·
  <a href="https://github.com/kafkanexus/kafka-nexus/blob/main/docs/security.md">Security model</a>
</p>

---

### Why Kafka Nexus

|                              |                                                                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 🔭 **A cluster at a glance** | Brokers and controller, topics with leader / replicas / ISR / offsets, consumer groups with per-partition lag and a trend.       |
| 📡 **Live message tail**     | Backpressure and bounded memory, headers, and Avro / Protobuf / JSON Schema decoding. Never touches a real group's offsets.      |
| 🛡️ **Safe topic operations** | Merge-updates instead of silent resets, dry-run, confirmation before anything that can delete data, partition reassignment.      |
| 🔐 **A real security model** | Viewer / operator / admin roles with per-user tokens, a read-only switch, an audit log, and secrets that never leave the daemon. |
| 🔌 **Secured Kafka**         | SASL PLAIN / SCRAM / OAUTHBEARER / AWS MSK IAM, TLS and multiple clusters.                                                       |
| 🧩 **Runs anywhere**         | One Node process or Docker container, an offline-installable tarball, or a tab in VS Code. Light and dark themes.                |

### See it

<table>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/kafkanexus/.github/raw/main/profile/images/messages-dark.png"><img alt="Live message tail with decoded values" src="https://github.com/kafkanexus/.github/raw/main/profile/images/messages-light.png"></picture><br><sub><b>Live tail</b> with decoded values, headers and bounded memory.</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/kafkanexus/.github/raw/main/profile/images/consumer-groups-dark.png"><img alt="Consumer groups with lag" src="https://github.com/kafkanexus/.github/raw/main/profile/images/consumer-groups-light.png"></picture><br><sub><b>Consumer lag</b> per group and partition, with a one-hour trend.</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/kafkanexus/.github/raw/main/profile/images/configuration-dark.png"><img alt="Topic configuration editor" src="https://github.com/kafkanexus/.github/raw/main/profile/images/configuration-light.png"></picture><br><sub><b>Topic configuration</b> with merge-updates, dry-run and confirmation.</sub></td>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/kafkanexus/.github/raw/main/profile/images/acls-dark.png"><img alt="ACL management" src="https://github.com/kafkanexus/.github/raw/main/profile/images/acls-light.png"></picture><br><sub><b>ACLs</b>: browse, create and delete access rules.</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/kafkanexus/.github/raw/main/profile/images/audit-dark.png"><img alt="Audit log of changes" src="https://github.com/kafkanexus/.github/raw/main/profile/images/audit-light.png"></picture><br><sub><b>Audit log</b>: who did what, to which resource, and the outcome.</sub></td>
    <td width="50%"><img alt="Kafka Nexus inside VS Code" src="https://github.com/kafkanexus/.github/raw/main/profile/images/vscode-overview-dark.png"><br><sub><b>VS Code</b>: the same dashboard in an editor tab, token held by the extension host.</sub></td>
  </tr>
</table>

### How it fits together

```mermaid
flowchart LR
  B["Browser dashboard"] --> D
  V["VS Code extension"] --> D
  P["Prometheus / scripts"] --> D
  D["Kafka Nexus daemon<br/>REST · Socket.IO · /metrics"] --> K[(Kafka)]
  D --> S[(Schema Registry)]
```

A single daemon is the only thing that talks to Kafka; the dashboard, the VS Code extension and your scripts speak its
API.

### Try it locally

```bash
git clone https://github.com/kafkanexus/kafka-nexus && cd kafka-nexus
echo "NEXUS_API_TOKEN=$(openssl rand -hex 24)" > .env
docker compose up -d --build        # includes a demo Kafka; open http://localhost:4000 and enter the token
```

### Get involved

[Contributing](https://github.com/kafkanexus/.github/blob/main/CONTRIBUTING.md) ·
[Support](https://github.com/kafkanexus/.github/blob/main/SUPPORT.md) ·
[Security policy](https://github.com/kafkanexus/.github/blob/main/SECURITY.md) ·
[Code of conduct](https://github.com/kafkanexus/.github/blob/main/CODE_OF_CONDUCT.md)

<sub>Apache Kafka® is a registered trademark of the Apache Software Foundation. Kafka Nexus is an independent project
and is not affiliated with or endorsed by the Apache Software Foundation.</sub>
