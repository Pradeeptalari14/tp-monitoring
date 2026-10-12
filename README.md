# 📈 Advanced Monitoring Script Generator
> **Deploy secure telemetry layers. Generate production-ready bash installation recipes for Prometheus, node_exporter daemon metrics, and Grafana dashboard charts.**

[![Studio](https://img.shields.io/badge/Developer_Studio-Live-brightgreen)](https://pradeeptalari.me/tools/monitoring/)
[![Category](https://img.shields.io/badge/Category-observability-blue)]()
[![Ecosystem](https://img.shields.io/badge/Portfolio%20Ecosystem-341%20Studios-6366f1.svg)](https://pradeeptalari.me/projects/)
[![Architecture DAG](https://img.shields.io/badge/Architecture-DAG%20%26%20Course-10b981.svg)](https://pradeeptalari.me/tools/repo-learning/)

---

## 🎛️ Studio Options — What the UI Generates

The studio has multiple configurable options. Each combination produces different output files.
This repository contains **one working example per option variant** so you can learn by diffing.

### Output Tabs (files the studio generates)
| Tab | Description |
|-----|-------------|
| `install.sh / docker-compose / k8s-yaml` | Generated in studio Output tab |
| `prometheus.yml` | Generated in studio Output tab |
| `node-exporter.service` | Generated in studio Output tab |
| `Flow Diagram` | Generated in studio Output tab |
| `Grafana Dashboard JSON` | Generated in studio Output tab |

### Configurable Options
| Option | Available Values |
|--------|-----------------|
| **Install Type** | `System (bare-metal)` / `Docker Compose` / `Kubernetes` |
| **Prometheus** | `enabled` / `disabled` |
| **Node Exporter** | `enabled` / `disabled` |
| **Grafana** | `enabled` / `disabled` |
| **Systemd** | `enabled` / `disabled` |
| **Additional Scrape Hosts** | `enabled` / `disabled` |

---

## 🏗️ Architecture Flow Diagram

![SRE Architecture Flow](docs/sre_architecture_flow.png)

```mermaid
graph TD
  NE[📦 Node Exporter :9100] -->|scrapes| PROM[📈 Prometheus :9090]
  APP[🚀 App /metrics :8080] -->|scrapes| PROM
  PROM -->|visualize| GRAFANA[📊 Grafana :3000]
  PROM -->|alert rules| AM[🚨 Alertmanager :9093]
  AM -->|webhook| SLACK[💬 Slack]
  AM -->|email| EMAIL[📧 Email]
  AM -->|api| PD[📟 PagerDuty]
```

---

## 📁 Repository Structure

```
tp-monitoring/
├── README.md          ← This file — complete learning guide
├── examples/system/install.sh
├── examples/docker/docker-compose.yml
├── examples/kubernetes/prometheus-k8s.yaml
├── prometheus/prometheus.yml
├── prometheus/alert-rules/critical.yml
├── node-exporter.service
├── alertmanager/alertmanager.yml
├── scripts/           ← Deployment + validation helpers
└── docs/USAGE.md      ← Extended usage guide
```

---

## ⚡ Quick Start

### Step 1 — Generate files from the Studio
1. Open **[Advanced Monitoring Script Generator Studio](https://pradeeptalari.me/tools/monitoring/)**
2. Select your option values in the UI
3. Watch the output update live in the editor
4. Click **Download** or **Copy** for each tab

### Step 2 — Use the example files in this repo
```bash
git clone https://github.com/Pradeeptalari14/tp-monitoring.git
cd tp-monitoring
# Browse examples/ to find the variant matching your needs
# Copy the relevant files into your project
```

---

## 🔄 Complete Start-to-End Workflow

```mermaid
graph TD
  NE[📦 Node Exporter :9100] -->|scrapes| PROM[📈 Prometheus :9090]
  APP[🚀 App /metrics :8080] -->|scrapes| PROM
  PROM -->|visualize| GRAFANA[📊 Grafana :3000]
  PROM -->|alert rules| AM[🚨 Alertmanager :9093]
  AM -->|webhook| SLACK[💬 Slack]
  AM -->|email| EMAIL[📧 Email]
  AM -->|api| PD[📟 PagerDuty]
```

---

## 📖 How Each Option Changes the Output

### Install Type
- **`System (bare-metal)`** — see `examples/` folder for generated output
- **`Docker Compose`** — see `examples/` folder for generated output
- **`Kubernetes`** — see `examples/` folder for generated output

### Prometheus
- **`enabled`** — see `examples/` folder for generated output
- **`disabled`** — see `examples/` folder for generated output

### Node Exporter
- **`enabled`** — see `examples/` folder for generated output
- **`disabled`** — see `examples/` folder for generated output

### Grafana
- **`enabled`** — see `examples/` folder for generated output
- **`disabled`** — see `examples/` folder for generated output

### Systemd
- **`enabled`** — see `examples/` folder for generated output
- **`disabled`** — see `examples/` folder for generated output

### Additional Scrape Hosts
- **`enabled`** — see `examples/` folder for generated output
- **`disabled`** — see `examples/` folder for generated output

---

## 💡 SRE Compliance & Best Practices

| SRE Compliance Pillar | ❌ Anti-Pattern | ✅ Production Best Practice |
|---|---|---|
| **Alerting Quality** | Threshold rules on CPU/Memory usage metrics | Configure alerts targeting Service Level Indicators (latency, error rates) |
| **Data Retention** | Storing metric data indefinitely | Enforce storage size limits (`--storage.tsdb.retention.size`) |
| **Scrape Reliability** | Direct hardcoded endpoint IPs | Use Service Discovery configurations (Consul/DNS/Kubernetes API endpoints) |

## 🔐 Security Standards

- ❌ Never commit credentials, API keys, or database passwords directly to Git repositories.
- ✅ Reference dynamic parameters using cloud Secret Managers (Vault, AWS SSM Parameter Store, Key Vault).
- ✅ Enforce branch protection rules: require peer pull request reviews and green status checks.

---

## 📖 Resources

| Resource | Link |
|----------|------|
| Interactive Studio | [Open →](https://pradeeptalari.me/tools/monitoring/) |
| All 91 Studios | [Dashboard →](https://pradeeptalari.me/tools/) |
| SRE Provisioning Guide | [Handbook →](https://github.com/Pradeeptalari14/portfolio/blob/main/GITHUB_PROVISIONING_GUIDE.md) |

---
*Synchronized with [Advanced Monitoring Script Generator Studio](https://pradeeptalari.me/tools/monitoring/) & [Repository Learning DAG](https://pradeeptalari.me/tools/repo-learning/) — [Talari Pradeep Portfolio](https://pradeeptalari.me)*
