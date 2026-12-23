# Awesome-Enterprise-Cybersecurity

# Awesome-Enterprise-Cybersecurity

## Top Enterprise Cybersecurity Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on XDR & SIEM Platforms, Next-Gen Firewalls & Zero-Trust Network Access (ZTNA), Identity & Access Management (IAM), Endpoint Detection & Response (EDR), Vulnerability Scanning & SOAR*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Cybersecurity**. These platforms and engines defend enterprise networks, endpoints, cloud workloads, and user identities—combining Extended Detection and Response (XDR), Security Information and Event Management (SIEM), Zero-Trust Network Access (ZTNA), Identity Providers (IdP/PAM), Next-Generation Firewalls (NGFW/IDS/IPS), continuous vulnerability scanning, and automated SOAR incident response.



**Examples** include Oracle Enterprise Security (Cloud Guard & Identity), CrowdStrike Falcon, Palo Alto Networks (Strata/Prisma/Cortex), Zscaler Zero Trust Exchange, Okta, SentinelOne Singularity, Fortinet Security Fabric, Cisco Security, Check Point Infinity, and Splunk Enterprise Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack XDR/SIEM and DFIR platforms (Wazuh, Velociraptor, Graylog, OpenSearch Security Analytics), Zero-Trust & IAM stacks (Keycloak, Authentik, Teleport, OpenZiti, NetBird), perimeter firewalls and IDS/IPS engines (OPNsense, Suricata, Zeek, CrowdSec), and vulnerability/SOAR toolkits — ideal for CISOs, SecOps engineers, threat hunters, and security architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product / Platform | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- |
| **[Oracle Enterprise Security (Oracle Cloud Guard & Identity)](https://oracle.com)**<br>Comprehensive cloud and enterprise security suite combining CSPM, Database Security (Data Safe), Identity Governance, and automated threat remediation. | Cloud Guard config/activity is **$0**; Instance Security Enterprise starts at **$0.0069/node/hr** (~$5/mo); OCI IAM Premium starts at **$3.00/user/mo** ($0.016/MAU/mo external). | **Always Free** OCI tier (up to 2 Ampere A1 OCPUs/12 GB RAM, 200 GB storage, core OCI IAM); **$300 credits for 30-day** free trial; Ad hoc Queries free for first **950,000 requests/mo**. | **$67.36B** (FY2026) |
| **[Cisco Security (Duo, Umbrella, SecureX & Splunk)](https://cisco.com)**<br>End-to-end enterprise security portfolio uniting zero-trust MFA (Duo), cloud-delivered DNS/SSE security (Umbrella), next-gen firewalls, and Splunk SIEM/observability. | Duo Essentials starts at **$3/user/mo** (Advantage $6, Premier $9); Umbrella DNS Security Essentials starts at **~$2.25/user/mo**. | **Duo Free** is free forever for **up to 10 users** (standard MFA); **30-day** free trial for Duo Advantage/Premier; **14-day** free trial for Umbrella. | **$63.33B** (FY2026) |
| **[Palo Alto Networks (Strata, Prisma & Cortex)](https://paloaltonetworks.com)**<br>Enterprise cybersecurity portfolio spanning Next-Generation Firewalls (NGFW), Prisma Cloud CNAPP, Prisma Access SASE, and Cortex XSIAM/XSOAR. | Virtual NGFW (VM-Series) starts at **~$1.35–$1.50/hr** on cloud marketplaces; Prisma Access & Cortex XDR are quote-based per user/endpoint. | **30-day** guided PoC/evaluation for Cortex XDR, Prisma Access, and Strata eval units via sales/partners (no permanent free tier). | **$11.48B** (FY2026) |
| **[Fortinet Security Fabric (FortiGate & FortiSIEM)](https://fortinet.com)**<br>Integrated network and enterprise security architecture combining ASIC-accelerated NGFWs, SD-WAN, ZTNA, EDR, and centralized SOC analytics. | FortiGate Cloud per-device annual SaaS subscription; FortiSIEM All-In-One base packages start around **$19,000+** (quote-based via resellers). | **FortiGate Cloud Free** includes basic visibility & **7-day rolling log retention** per registered device; **30-day** trial of extended features & **30-day** FortiSIEM evaluation license. | **$7.88B** (FY2026 est.) |
| **[CrowdStrike Falcon](https://crowdstrike.com)**<br>Cloud-native XDR, Endpoint Detection and Response (EDR), Cloud Security, and Identity Protection platform powered by a single lightweight agent. | Falcon Go starts at **$7.99/device/mo** ($59.99/device/yr, max 100 devices); Falcon Pro **$14.99/device/mo**; Falcon Enterprise (EDR) **$19.99/device/mo**. | **15-day** free trial (no credit card required), including Falcon Prevent (NGAV), Device Control, and Falcon for Mobile. | **$4.81B** (FY2026) |
| **[Splunk Enterprise Security & SOAR](https://splunk.com)**<br>Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform for high-scale log correlation and threat hunting. | Splunk Cloud Platform base ingest starts at **~$1,800–$2,500 per GB/day annually** (1–10 GB/day tier), plus ES add-on. | **14-day** Splunk Cloud trial (**5 GB/day** ingest cap); **60-day** Splunk Enterprise self-hosted trial (**500 MB/day** default cap); **30-day** ES Essentials / **90-day** ES Premier trial via sales. | **$4.22B** (FY2024 pre-Cisco acquisition; $28B deal) |
| **[Zscaler Zero Trust Exchange](https://zscaler.com)**<br>Cloud-native Security Service Edge (SSE) and Zero Trust Network Access (ZTNA) platform connecting users, devices, and workloads securely. | ZIA starts at **~$72–$95/user/yr** (~$8–$12/mo); ZPA Business starts at **~$140/user/yr** (typical $5,000 ACV / 50-user minimum). | **30-day to 90-day** guided PoC/feature trials (ZIA/ZPA scoped to test user group; CSPM trial capped at **500 resources / 3 cloud accounts**). | **$3.35B** (FY2026) |
| **[Okta Workforce & Customer Identity Cloud](https://okta.com)**<br>Enterprise Identity and Access Management (IAM) platform delivering Single Sign-On (SSO), adaptive phishing-resistant MFA, and Lifecycle Management. | Workforce Starter starts at **$6/user/mo** (billed annually, **$1,500/yr** minimum contract); Core Essentials **$14/user/mo**; Essentials **$17/user/mo**. | **30-day** free trial of Workforce Identity (Starter features); separate free developer/integrator tier for **up to 10 users**. | **$2.90B** (FY2026) |
| **[Check Point Infinity](https://checkpoint.com)**<br>Consolidated enterprise cybersecurity architecture protecting networks (Quantum), cloud workloads (CloudGuard), and remote users/endpoints (Harmony). | Infinity Total Protection lists at **$65–$85/user/yr** (**$40–$55/user/yr** with enterprise volume discounts). | **30-day** free trial for Infinity Portal, Harmony Connect, Harmony Endpoint, and Quantum virtual blades; **14-day** free trial (unlimited users) for Harmony Email. | **$2.76B** (FY2026 est.) |
| **[SentinelOne Singularity](https://sentinelone.com)**<br>Autonomous AI-driven cybersecurity platform uniting endpoint, cloud, and identity protection with real-time behavioral threat prevention. | Singularity Core starts at **~$69.99/endpoint/yr** (~$5.83/mo); Control **~$79.99/endpoint/yr**; Complete (EDR, 14-day retention) **$179.99/endpoint/yr**. | **14-day to 30-day** partner/sales-led PoC evaluation (no permanent free tier). | **$1.00B** (FY2026) |



## Open-Source GitHub Projects



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Flagship open-source XDR and SIEM platform unifying endpoint threat detection, log data analysis, file integrity monitoring (FIM), vulnerability scanning, cloud security posture, and active response.



- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  

  Advanced open-source Digital Forensics and Incident Response (DFIR) and EDR platform using VQL (Velociraptor Query Language) to hunt threats and quarantine compromised hosts at scale.



- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  

  Industry-standard CNCF open-source Identity and Access Management server providing enterprise SSO (OIDC/OAuth2/SAML), WebAuthn/FIDO2 MFA, LDAP/AD federation, and fine-grained RBAC.



- **[Authentik (`goauthentik/authentik`)](https://github.com)**  

  Modern, flexible open-source Identity Provider (IdP) and forward-auth reverse proxy featuring programmable Python authorization policies, SSO, SCIM provisioning, and passkey support.



- **[Teleport (`gravitational/teleport`)](https://github.com)**  

  Open-source Zero-Trust Identity-Native Infrastructure Access and PAM platform replacing static SSH keys, VPNs, and database credentials with short-lived certificates and full session recording.



- **[OpenZiti (`openziti/ziti`)](https://github.com)**  

  Open-source Zero Trust Network Access (ZTNA) overlay platform enabling applications and networks to embed zero-trust, mutual-TLS encrypted connectivity with zero open inbound firewall ports.



- **[NetBird (`netbirdio/netbird`)](https://github.com)**  

  Modern open-source zero-trust peer-to-peer VPN and network security platform combining WireGuard, SSO/MFA identity integration, and granular network access control policies.



- **[OPNsense (`opnsense/core`)](https://github.com)**  

  Enterprise-grade open-source FreeBSD-based Next-Generation Firewall (NGFW) and routing platform featuring stateful packet filtering, WireGuard/IPsec VPN, traffic shaping, and Suricata IDS/IPS.



- **[Suricata (`OISF/suricata`)](https://github.com)**  

  High-performance, multi-threaded open-source Network Intrusion Detection and Prevention System (IDS/IPS) and Network Security Monitoring engine with EVE JSON telemetry.



- **[Zeek (`zeek/zeek`)](https://github.com)**  

  Premier open-source network security monitor passively inspecting live network traffic to emit rich, structured protocol logs (DNS, HTTP, TLS/JA4, SMB, SSH) for threat hunting.



- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  

  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine analyzing logs to block malicious IPs across Linux firewalls, NGINX, Caddy, Traefik, and Cloudflare.



- **[Falco (`falcosecurity/falco`)](https://github.com)**  

  CNCF graduated cloud-native runtime security engine using eBPF to detect anomalous syscalls, container escapes, and privilege escalation in real time.



- **[Trivy (`aquasecurity/trivy`)](https://github.com)**  

  Comprehensive open-source security scanner detecting CVEs, IaC misconfigurations, leaked secrets, and SBOM compliance issues across containers, Kubernetes clusters, filesystems, and Git repos.



- **[OpenVAS / Greenbone Community Edition (`greenbone/openvas-scanner`)](https://github.com)**  

  Battle-tested open-source enterprise vulnerability assessment scanner maintaining an extensive daily-updated feed of Network Vulnerability Tests (NVTs).



- **[Nuclei (`projectdiscovery/nuclei`)](https://github.com)**  

  Fast, customizable open-source vulnerability scanner driven by YAML templates maintained by a global security community to detect zero-days, misconfigurations, and exposed panels.



- **[Vault / OpenBao (`openbao/openbao`)](https://github.com)**  

  Open-source secrets management, encryption-as-a-service, and dynamic credential broker protecting API keys, TLS certificates, and database passwords across enterprise infrastructure.



- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  

  Flagship open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, firewalls, EDRs, and ticketing systems into automated response playbooks.



- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  

  Scalable open-source Security Incident Response Platform (SIRP) tightly integrated with Cortex and MISP for collaborative SOC alert triage, observable enrichment, and case management.



- **[MISP (`MISP/MISP`)](https://github.com)**  

  Industry-standard open-source Threat Intelligence Platform for gathering, storing, correlating, and sharing Indicators of Compromise (IoCs) across SOC teams and defensive tools.



- **[OpenSearch Security Analytics (`opensearch-project/security-analytics`)](https://github.com)**  

  Apache 2.0-licensed open-source SIEM and log analytics engine supporting out-of-the-box Sigma detection rules, threat-intelligence matching, and high-volume security log storage.



### Additional Strong Open-Source Options
