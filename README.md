<p align="center">
  <img src="assets/banner.svg" alt="Awesome Azure Cloud Monitoring Integration Banner" width="100%" />
</p>

<h1 align="center">☁️ Awesome Azure Cloud Monitoring Integration</h1>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> **Top Azure Cloud Monitoring Integration (Open-Source & SaaS)** 🌟 *Star this repository if you find it useful!* 🌟

A curated, SEO-friendly directory of the best **open-source Azure cloud monitoring integration** tools, **Azure Monitor** metrics & resource exporters, **OpenTelemetry** Azure collectors & SDKs, full-stack **observability** & log/trace analytics suites (**Grafana**, **Prometheus**, **SigNoz**, **Jaeger**, **OpenSearch**), **Azure FinOps** & cloud cost monitoring tools (**OpenCost**, **Infracost**, **Cloud Custodian**, **Komiser**), **Azure security posture (CSPM)** & SQL cloud querying tools (**Prowler**, **Steampipe**, **ScoutSuite**), and commercial **SaaS Azure monitoring platforms** (with transparent pricing, free tier limits, and company valuations).

---

## 📑 Contents

- [🛠️ Open-Source Software](#%EF%B8%8F-open-source-software)
  - [📡 Azure Monitor Exporters & OpenTelemetry Azure Collectors](#-azure-monitor-exporters--opentelemetry-azure-collectors)
  - [📊 Full-Stack Open-Source Observability & Azure Telemetry Suites](#-full-stack-open-source-observability--azure-telemetry-suites)
  - [🪵 Azure Log Shippers, Event Hubs & Activity Log Pipelines](#-azure-log-shippers-event-hubs--activity-log-pipelines)
  - [💰 Azure Cloud Cost Monitoring, FinOps & Resource Governance](#-azure-cloud-cost-monitoring-finops--resource-governance)
  - [🛡️ Azure Security Posture, Compliance & SQL Cloud Querying](#%EF%B8%8F-azure-security-posture-compliance--sql-cloud-querying)
  - [🧪 Azure Local Emulation & Synthetic Monitoring Tools](#-azure-local-emulation--synthetic-monitoring-tools)
- [☁️ SaaS / Hosted Platforms](#%EF%B8%8F-saas--hosted-platforms)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🤝 Contributing](#-contributing)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

### 📡 Azure Monitor Exporters & OpenTelemetry Azure Collectors

* [Telegraf (InfluxData Azure Plugins)](https://www.influxdata.com/time-series-platform/telegraf/) [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers) - Plugin-driven open-source collection agent featuring native `azure_monitor`, `azure_storage_queue`, and `eventhub` input/output plugins.
* [OpenTelemetry Collector (Azure Monitor Exporter & Receiver)](https://opentelemetry.io) [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers) - CNCF vendor-neutral open-source telemetry pipeline with official `azuremonitorexporter` and `azureeventhubreceiver` components for traces, metrics, and logs.
* [Grafana Alloy](https://grafana.com/oss/alloy-opentelemetry-collector/) [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) - Open-source OpenTelemetry Collector distribution with native Azure Monitor scraping, Prometheus pipelines, Loki log shipping, and Pyroscope profiling.
* [Azure Monitor OpenTelemetry Distros (.NET)](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable) [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/ApplicationInsights-dotnet?style=social&color=white)](https://github.com/microsoft/ApplicationInsights-dotnet/stargazers) - Microsoft-maintained open-source OpenTelemetry SDK wrappers for .NET, Java, Node.js, and Python simplifying Azure Application Insights instrumentation.
* [Promitor](https://promitor.io) [![GitHub_Stars](https://img.shields.io/github/stars/tomkerkhove/promitor?style=social&color=white)](https://github.com/tomkerkhove/promitor/stargazers) - Open-source Azure Monitor scraping service that makes metrics from Azure services (AKS, App Service, Cosmos DB, SQL, Storage) available to Prometheus and OpenTelemetry.
* [Azure Metrics Exporter (Webdevops)](https://github.com/webdevops/azure-metrics-exporter) [![GitHub_Stars](https://img.shields.io/github/stars/webdevops/azure-metrics-exporter?style=social&color=white)](https://github.com/webdevops/azure-metrics-exporter/stargazers) - High-performance open-source Prometheus exporter for scraping Azure Monitor metrics, Resource Graph queries, and quota limits across subscriptions.

### 📊 Full-Stack Open-Source Observability & Azure Telemetry Suites

* [Netdata](https://www.netdata.cloud) [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) - Real-time, per-second infrastructure and container monitoring platform with zero-configuration collectors for Azure VMs, AKS nodes, and Linux/Windows workloads.
* [Grafana](https://grafana.com) [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Industry-standard open-source observability dashboarding platform featuring the built-in Azure Monitor data source plugin for querying Azure Metrics, Logs (KQL), Resource Graph, and Traces.
* [Prometheus](https://prometheus.io) [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) - CNCF graduated time-series monitoring system powering AKS cluster metrics, Azure Managed Prometheus, and PromQL alerting.
* [SigNoz](https://signoz.io) [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source OpenTelemetry APM, logs, metrics, and distributed tracing platform built on ClickHouse for monitoring AKS, Azure Functions, and App Service microservices.
* [Jaeger](https://www.jaegertracing.io) [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) - CNCF graduated distributed tracing platform for end-to-end root-cause analysis and latency optimization across Azure microservices and AKS workloads.
* [OpenSearch](https://opensearch.org) [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers) - Community-driven open-source search, log analytics, and observability suite with Logstash/Data Prepper plugins for ingesting Azure Event Hubs and Blob Storage logs.
* [Zabbix](https://www.zabbix.com) [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) - Enterprise-class open-source monitoring solution with native Azure HTTP/API templates for tracking Azure VMs, SQL Databases, Storage, and App Services.
* [Uptrace](https://uptrace.dev) [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers) - Open-source OpenTelemetry APM tool providing distributed tracing, metrics, and logs across .NET, Java, and cloud-native Azure applications.

### 🪵 Azure Log Shippers, Event Hubs & Activity Log Pipelines

* [Vector (Datadog)](https://vector.dev) [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) - High-performance, memory-safe open-source observability pipeline written in Rust featuring native `azure_blob` sinks and Event Hub/Kafka log routing.
* [Fluent Bit](https://fluentbit.io) [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) - CNCF graduated ultra-fast log and metrics forwarder with built-in `azure`, `azure_blob`, `azure_kusto` (Azure Data Explorer), and `azure_logs_ingestion` output plugins.
* [Logstash Azure Event Hubs Input Plugin](https://github.com/logstash-plugins/logstash-input-azure_event_hubs) [![GitHub_Stars](https://img.shields.io/github/stars/logstash-plugins/logstash-input-azure_event_hubs?style=social&color=white)](https://github.com/logstash-plugins/logstash-input-azure_event_hubs/stargazers) - Open-source ingestion plugin streaming Azure Activity Logs, Diagnostic Settings, and NSG Flow Logs from Event Hubs into analytical backends.

### 💰 Azure Cloud Cost Monitoring, FinOps & Resource Governance

* [Infracost](https://www.infracost.io) [![GitHub_Stars](https://img.shields.io/github/stars/infracost/infracost?style=social&color=white)](https://github.com/infracost/infracost/stargazers) - Open-source FinOps tool showing cloud cost estimates for Terraform Azure infrastructure changes directly inside pull requests.
* [OpenCost](https://www.opencost.io) [![GitHub_Stars](https://img.shields.io/github/stars/opencost/opencost?style=social&color=white)](https://github.com/opencost/opencost/stargazers) - CNCF open-source vendor-neutral cost monitoring tool for Azure Kubernetes Service (AKS) allocating real-time compute, storage, and network spend via Azure Rate Card APIs.
* [Cloud Custodian](https://cloudcustodian.io) [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) - CNCF open-source rules engine for Azure fleet governance, real-time Azure Policy/Event Grid monitoring, automated off-hours VM shutdowns, and tag enforcement.
* [Komiser](https://www.komiser.io) [![GitHub_Stars](https://img.shields.io/github/stars/mlabouardy/komiser?style=social&color=white)](https://github.com/mlabouardy/komiser/stargazers) - Open-source cloud-agnostic resource manager and FinOps dashboard providing visibility into Azure resource inventory, usage, and cost optimization opportunities.

### 🛡️ Azure Security Posture, Compliance & SQL Cloud Querying

* [Prowler](https://prowler.com) [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) - Leading open-source Cloud Security Posture Management (CSPM) platform performing hundreds of Azure security assessments, CIS/SOC2/ISO2001 checks, and continuous monitoring.
* [Steampipe](https://steampipe.io) [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) - Open-source SQL engine enabling engineers to query live Azure APIs (VMs, Entra ID, Storage, AKS, Key Vault, Defender) using standard SQL.
* [ScoutSuite (NCC Group)](https://github.com/nccgroup/ScoutSuite) [![GitHub_Stars](https://img.shields.io/github/stars/nccgroup/ScoutSuite?style=social&color=white)](https://github.com/nccgroup/ScoutSuite/stargazers) - Open-source multi-cloud security auditing tool assessing Azure subscription configurations and generating interactive posture reports.

### 🧪 Azure Local Emulation & Synthetic Monitoring Tools

* [Uptime Kuma](https://uptime.kuma.pet) [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) - Self-hosted synthetic monitoring tool for tracking Azure Front Door, Application Gateway, App Service, and API Management endpoint availability.
* [Azurite](https://github.com/Azure/Azurite) [![GitHub_Stars](https://img.shields.io/github/stars/Azure/Azurite?style=social&color=white)](https://github.com/Azure/Azurite/stargazers) - Official open-source Microsoft Azure Storage emulator providing a free local environment for testing Azure Blob, Queue, and Table telemetry pipelines offline.

---

## ☁️ SaaS / Hosted Platforms

### 📈 Sector Overview & Market Dynamics

The global cloud monitoring and observability market is estimated at **$4.3B–$4.8B in 2026** for core cloud monitoring (and **$11.7B–$13.4B** for broader observability platforms), growing at ~19–22% CAGR. The sector exhibits a **dual structure—concentrated at the top** among hyperscalers (Microsoft Azure, AWS, GCP) and major full-stack platforms (Datadog, Dynatrace, Cisco/Splunk), yet **moderately fragmented** across the broader ecosystem due to OpenTelemetry adoption and specialized point solutions.

| Platform | Description | Starting Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Market Cap) |
| :--- | :--- | :--- | :--- | :--- |
| [Azure Monitor & Application Insights](https://azure.microsoft.com/en-us/products/monitor) | Native Microsoft Azure full-stack observability service collecting metrics, KQL logs, distributed traces, Container Insights, VM Insights, and smart anomaly alerts. | **$2.30/GB** ingested (Pay-As-You-Go Analytics Logs) | **5 GB/month** free log ingestion per workspace + **90 days** free retention for App Insights telemetry | **~$3T+** Market Cap (Microsoft) |
| [Datadog Azure Integration](https://www.datadoghq.com) | Turnkey cloud observability integration ingesting metrics, logs, App Service/Functions traces, and Cloud Cost Management across 50+ Azure services with Watchdog AI. | **$15/host/month** (Infrastructure Pro, billed annually); APM Pro starts at **$31/host/month** | **Free Forever:** Up to **5 hosts** (1-day metric retention); plus **14-day free trial** for full platform | **~$57B–$67B** Market Cap (NASDAQ: DDOG) |
| [Splunk Observability Cloud & Splunk Add-on for Microsoft Cloud Services](https://www.splunk.com) | Enterprise monitoring and security analytics suite ingesting Azure Monitor metrics, Event Hubs, Entra ID logs, and Activity Logs at scale. | **$15/host/month** (Infrastructure Monitoring, billed annually); App & Infra starts at **$60/host/month** | **Free Edition:** Up to **15 hosts** with core infrastructure metrics and traces | **~$28B** Acquisition Valuation (acquired by Cisco) |
| [Dynatrace Azure Monitoring](https://www.dynatrace.com) | AI-powered Azure observability platform combining OneAgent instrumentation, Azure Monitor API integration, Smartscape topology, and Davis AI diagnostics. | **$7/host/month** (Foundation & Discovery, $0.01/host-hr); Infrastructure starts at **$29/host/month** | **15-day free trial** (no permanent free tier; time-bound full-platform evaluation) | **~$12.5B–$14.2B** Market Cap (NYSE: DT) |
| [New Relic Azure Integration](https://newrelic.com) | Cloud observability integration syncing Azure Monitor metrics, Event Hub logs, AKS telemetry, and New Relic AI root-cause diagnostics in real time. | **$0.40/GB** ingested beyond free tier (Original Data); Core users ~$49/user/month | **Free Forever:** **100 GB/month** data ingest, **1 Full Platform user**, unlimited Basic users, 8-day retention | **~$6.5B** Valuation (~$1B ARR, private) |
| [Grafana Cloud Azure Observability](https://grafana.com/solutions/azure/) | Managed observability solution featuring turnkey Azure dashboards, Managed Prometheus for AKS, KQL log querying, and Grafana Assistant AI. | **$19/month** + usage (Pro tier; 13-month metrics & 30-day log/trace retention) | **Free Forever:** **10,000** active metric series, **50 GB/month** logs, **50 GB/month** traces/profiles, 14-day retention | **~$6B** Valuation (~$400M+ ARR, private) |
| [Sumo Logic Azure Observability](https://www.sumologic.com) | Cloud-native log management and observability solution delivering pre-built apps and dashboards for AKS, Azure App Service, Azure SQL, and Entra ID. | **~$3.14/TB scanned** (Cloud Flex baseline) or Essentials credit tiers (self-serve up to $25k) | **30-day free trial** (no credit card; typically capped at ~1 GB/day ingest and 7–30 day retention) | **~$1.7B** Acquisition Valuation (~$242M ARR, private) |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new Azure monitoring integrations, OpenTelemetry exporters, or FinOps tools.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Azure Cloud Monitoring Integration**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own Azure observability stack
- 📢 **Share** it with your DevOps, SRE, and Cloud Engineering teams
- ☕ **Buy me a coffee** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 📄 License

This project is licensed under the terms of the [LICENSE](LICENSE) file.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Azure-Cloud-Monitoring-Integration&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Azure-Cloud-Monitoring-Integration_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Azure-Cloud-Monitoring-Integration_growth.svg">
  </picture>
</a>
