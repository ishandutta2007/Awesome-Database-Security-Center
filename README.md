# Awesome-Database-Security-Center

## Top Database Security Center Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Unified Database Security Posture Management (DSPM), Vulnerability Scanning, Threat Detection, Access Control & Secret Protection*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security Centers**. These centralized security control planes monitor database attack surfaces, detect misconfigurations and exposed PII/secrets, enforce least-privilege access policies, scan database images and IaC templates for CVEs, inspect real-time query anomalies, and maintain continuous compliance across relational, NoSQL, and cloud-native databases.



**Examples** include MongoDB Security Center, Wiz, Cyral, Imperva, Vanta, Drata, Guardium, Nightfall AI, Snyk, and Lacework (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cloud database posture assessment, secret/PII scanning, runtime threat detection, and unified security dashboards — ideal for security engineers, DBAs, DevSecOps teams, and cloud architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Prowler](https://github.com)**  

  Flagship open-source cloud security posture management (CSPM/DSPM) platform executing hundreds of automated checks across AWS RDS, Aurora, DynamoDB, Azure SQL, and GCP Cloud SQL with a unified dashboard.



- **[Trivy (Aqua Security)](https://github.com)**  

  All-in-one open-source security scanner for detecting CVEs, misconfigurations, and exposed database credentials across container images, Kubernetes clusters, and Infrastructure-as-Code files.



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM security center providing log analysis, file integrity monitoring, vulnerability detection, and active threat alerting for PostgreSQL, MySQL, MongoDB, and Oracle.



- **[Teleport (Community Edition)](https://github.com)**  

  Open-source identity-native security plane replacing static database passwords with short-lived certificates, RBAC, and complete SQL/NoSQL session recording.



- **[OpenBao](https://github.com)**  

  Linux Foundation-backed open-source secrets and encryption management platform offering dynamic database credential generation, automated rotation, and Transit Encryption-as-a-Service.



- **[Falco](https://github.com)**  

  CNCF cloud-native runtime security engine powered by eBPF that detects anomalous shell executions, unauthorized file reads, and suspicious network activity inside database containers.



- **[Steampipe](https://github.com)**  

  Zero-ETL security posture engine allowing security teams to query cloud database configurations, public snapshots, encryption status, and CIS benchmarks using standard SQL.



- **[Cartography (Lyft / CNCF)](https://github.com)**  

  Open-source security asset graph powered by Neo4j that maps attack paths connecting public endpoints, IAM roles, compute instances, and cloud databases.



- **[Cloud Custodian](https://github.com)**  

  CNCF declarative rules engine for real-time cloud governance and security remediation, automatically isolating unencrypted or publicly accessible cloud databases.



- **[Checkov (Bridgecrew)](https://github.com)**  

  Static code analysis tool for Infrastructure-as-Code that prevents insecure database configurations (such as public RDS instances or disabled encryption) in Terraform, CloudFormation, and Kubernetes before deployment.



- **[Gitleaks](https://github.com)**  

  Fast, lightweight open-source secret scanner for detecting hardcoded database connection strings, passwords, and API keys across Git repositories and CI/CD pipelines.



- **[TruffleHog](https://github.com)**  

  Open-source credential discovery and verification engine capable of finding and actively validating leaked database URIs and secrets across codebases, buckets, and logs.



- **[Acra (Cossack Labs)](https://github.com)**  

  Open-source database security suite acting as a cryptographic proxy with SQL firewalling, intrusion detection, query poisoning protection, and field-level encryption.



- **[pgAudit](https://github.com)**  

  Production-grade PostgreSQL extension delivering granular session and object-level SQL audit trails required for enterprise security monitoring and compliance.



- **[Presidio (Microsoft)](https://github.com)**  

  Open-source PII detection and anonymization engine for discovering, classifying, and redacting sensitive personal data inside structured database tables and text fields.



- **[DefectDojo](https://github.com)**  

  Open-source application and infrastructure vulnerability management center for aggregating, deduplicating, and tracking database security findings across scanners.



- **[Boundary (HashiCorp)](https://github.com)**  

  Open-source zero-trust access controller providing brokered, audited, just-in-time sessions to private databases without exposing network endpoints or credentials.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF declarative policy engine used to enforce fine-grained authorization and security guardrails across database proxies, Kubernetes admission controllers, and microservices.



- **[ScoutSuite (NCC Group)](https://github.com)**  

  Multi-cloud security auditing tool that inspects cloud provider APIs to surface database configuration risks, overly permissive security groups, and missing backups.



- **[InSpec (Chef)](https://github.com)**  

  Open-source compliance and security testing framework providing automated CIS hardening benchmarks for PostgreSQL, MySQL, MariaDB, MongoDB, and Oracle servers.



### Additional Strong Open-Source Options



- **[Infisical](https://github.com)** — Open-source secrets management platform offering dynamic database lease generation, secret scanning, and automated credential rotation.

- **[Kubescape](https://github.com)** — CNCF Kubernetes security platform scanning stateful database workloads, RBAC permissions, and network policies against NSA/CISA and CIS frameworks.

- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://github.com)** — Open-source PostgreSQL extension providing declarative dynamic and static data masking to protect sensitive PII columns.

- **[Piicatcher](https://github.com)** — Open-source scanner for discovering and cataloging PII/PHI columns across PostgreSQL, MySQL, Snowflake, BigQuery, and Redshift.
