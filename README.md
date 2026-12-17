<div align="center">
  <img src="assets/banner.svg" alt="Awesome Database Security Center Banner - DSPM, DAM, Vulnerability Scanning & Cloud Database Security" width="100%" />

  <p>
    <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
    <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
    <a href="https://github.com/ishandutta2007/Awesome-Database-Security-Center/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
    <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  </p>
</div>

# 🛡️ Awesome Database Security Center

> **Curated List of Top Database Security SaaS Platforms & Open-Source GitHub Projects**  
> *Focused on Unified Database Security Posture Management (DSPM), Database Activity Monitoring (DAM), Vulnerability Scanning, Runtime Threat Detection, Least-Privilege Access Control & Secret Protection.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security Centers**. These centralized security control planes monitor database attack surfaces, detect misconfigurations and exposed PII/secrets, enforce least-privilege access policies, scan database container images and IaC templates for CVEs, inspect real-time query anomalies, and maintain continuous compliance (SOC 2, ISO 27001, HIPAA, GDPR) across relational, NoSQL, and cloud-native databases.

**Category Leaders:** IBM Security Guardium, Imperva Data Security Fabric, Lacework (FortiCNAPP), MongoDB Atlas Security Center, Wiz, Cyral, Vanta, Snyk, Drata, and Nightfall AI.

**Open-Source Emphasis:** Expanded with active open-source projects for self-hosting, cloud database posture assessment, secret/PII scanning, runtime threat detection, and unified security dashboards — ideal for security engineers, DBAs, DevSecOps teams, and cloud architects.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Database Security** market is valued at approximately **$9.6B–$10.0B in 2026** (growing at ~12% CAGR), while the specialized **Data Security Posture Management (DSPM)** segment is projected at **$1.7B–$2.5B in 2026** (25%–35%+ CAGR). Traditional database security is **mature and consolidated** around enterprise incumbents (IBM, Thales/Imperva, Oracle, Microsoft), whereas cloud-native DSPM is **moderately concentrated and rapidly consolidating** through major platform acquisitions (e.g., Alphabet/Wiz, Fortinet/Lacework, Varonis/Cyral).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM Security Guardium](https://ibm.com)** | Enterprise data security center combining sensitive data discovery, vulnerability assessments, real-time activity monitoring, and automated threat response across relational and NoSQL databases. | Starts at ~$3,600/yr per Resource Unit (add-on modules; core enterprise quote-based) | 30-day free trial (AWS Marketplace / Insights SaaS) + 3-day sandbox demo; 90-day trial for Db2 non-prod | $67.54B annual revenue (IBM, FY2025) |
| **[Imperva Data Security Fabric](https://imperva.com)** | Comprehensive data security center delivering continuous Database Activity Monitoring (DAM), automated risk scoring, SQL injection prevention, and centralized compliance reporting across hybrid environments. | Enterprise subscription (quote-based by protected DBs/endpoints) | Guided Proof of Concept (PoC) trial via sales (no self-serve free tier; 30-day trials on select edge products) | €22.14B (~$24B) annual revenue (Thales, FY2025) |
| **[Lacework (FortiCNAPP)](https://lacework.com)** | Data-driven cloud security platform using behavioral anomaly detection to monitor database workloads, identity privileges, and cloud configuration posture across multi-cloud environments. | Starts at ~$5,000/yr baseline (scales per vCPU/workload bundle) | Guided enterprise PoC / free trial via sales or AWS Marketplace (no permanent free tier) | $6.80B annual revenue (Fortinet, FY2025) |
| **[MongoDB Atlas Security Center](https://mongodb.com)** | Centralized security command center inside MongoDB Atlas providing real-time configuration recommendations, encryption-at-rest and queryable encryption controls, network isolation, RBAC, and automated audit alerts. | Flex tier starts at $0.011/hr (capped ~$30/mo); Dedicated M10 starts at $0.08/hr (~$57/mo) | **Free forever (M0):** 512 MB storage, shared RAM/vCPU, max 500 concurrent connections, ~100 CRUD ops/sec | $2.46B annual revenue (MongoDB, FY2026) |
| **[Wiz (Cloud Security & DSPM)](https://wiz.io)** | Agentless Cloud-Native Application Protection Platform (CNAPP) and Data Security Posture Management (DSPM) suite that maps attack paths to cloud databases, uncovers exposed PII, and flags over-privileged database identities. | Starts at ~$24,000–$25,000/yr (baseline ~100 cloud workloads) | Time-bound guided PoC trial in a read-only environment via sales (no self-serve free tier) | $1B+ ARR / $32B acquisition by Alphabet (2026) |
| **[Cyral](https://cyral.com)** | Stateless, identity-aware database security plane offering real-time query monitoring, dynamic data masking, just-in-time access governance, and threat protection without modifying databases or applications. | Base tiers start at ~$50/mo (full enterprise DAM/masking quote-based) | Limited freemium/entry tier ($0/forever for basic discovery) or guided PoC trial via Varonis sales | $716M TTM revenue (Varonis, 2026) |
| **[Vanta](https://vanta.com)** | Automated trust management and security posture platform continuously monitoring database encryption, backup policies, access reviews, and configuration drift for SOC 2, ISO 27001, and HIPAA. | Starts at ~$7,500–$10,000/yr (Essentials tier, single framework) | Short guided PoC trial (a few days) via sales demo (no permanent free tier) | $400M ARR / $4.15B valuation (2026) |
| **[Snyk](https://snyk.io)** | Developer security platform scanning database container images, Kubernetes manifests, Terraform/OpenTofu database modules, and ORM dependencies for known vulnerabilities and misconfigurations. | Team plan starts at $25/developer/mo (up to 10 developers) | **Free forever:** Unlimited users; 100 Snyk Code tests/mo + restricted monthly Open Source, Container & IaC scans | ~$326M ARR / $3.7B valuation |
| **[Drata](https://drata.com)** | Continuous security and compliance control plane integrating with cloud database providers to verify encryption, network isolation, and access controls in real time. | Starts at ~$7,500–$10,000/yr (startups <50 employees, single framework) | Guided product demo & custom-scoped PoC via sales (no self-serve free trial or free tier) | ~$160M ARR / $2B–$2.2B valuation |
| **[Nightfall AI](https://nightfall.ai)** | AI-native Data Loss Prevention (DLP) and security platform scanning databases, data lakes, and SaaS apps to detect, classify, and redact exposed PII, PHI, credentials, and API keys. | Enterprise priced per user/yr (Foundation & Premier editions, quote-based) | **7-day free Proof of Value (POV)** for Enterprise; **Free forever Developer API:** 3 GB scanned data/mo | ~$25M–$35M est. annual revenue |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Trivy (Aqua Security)](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  All-in-one open-source security scanner for detecting CVEs, misconfigurations, and exposed database credentials across container images, Kubernetes clusters, and Infrastructure-as-Code files.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight SAST tool for detecting hardcoded database passwords, connection strings, API keys, and tokens in Git repositories and CI/CD pipelines.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Open-source secret scanner that discovers, classifies, and verifies leaked database credentials and secrets across Git, S3, Docker images, and cloud environments.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-native security plane replacing static database passwords with short-lived certificates, RBAC, and complete SQL/NoSQL session recording.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM security center providing log analysis, file integrity monitoring, vulnerability detection, and active threat alerting for PostgreSQL, MySQL, MongoDB, and Oracle.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Flagship open-source cloud security posture management (CSPM/DSPM) platform executing hundreds of automated checks across AWS RDS, Aurora, DynamoDB, Azure SQL, and GCP Cloud SQL with a unified dashboard.

- **[Kubescape](https://github.com/kubescape/kubescape)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF open-source Kubernetes security platform scanning database operator deployments, StatefulSets, RBAC permissions, and network policies against NSA-CISA and CIS benchmarks.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF cloud-native runtime security engine powered by eBPF that detects anomalous shell executions, unauthorized file reads, and suspicious network activity inside database containers.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source secrets and encryption management platform offering dynamic database credential generation, automated rotation, and Transit Encryption-as-a-Service.

- **[Checkov](https://github.com/bridgecrewio/checkov)** [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers)  
  Static code analysis tool for Infrastructure-as-Code (Terraform, CloudFormation, Kubernetes, Bicep) that catches unencrypted databases, public RDS snapshots, and overly permissive security groups before deployment.

- **[Steampipe](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL security posture engine allowing security teams to query cloud database configurations, public snapshots, encryption status, and CIS benchmarks using standard SQL.

- **[CloudQuery](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework for cloud asset inventory and security posture, syncing cloud database metadata into PostgreSQL, ClickHouse, or Snowflake for SQL-based compliance auditing.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Security-Center&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Security-Center&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Database Security Center**! If you find this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own security stack
- 📢 **Share** it with your security, DevSecOps, and DBA teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This repository is for informational and educational purposes only. Pricing, free tier limits, and company valuations/revenues are based on publicly available data and may change over time. Always verify current details with the respective vendors.
