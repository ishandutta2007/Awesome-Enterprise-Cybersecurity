# Awesome-Enterprise-Cybersecurity

# Awesome-Enterprise-Cybersecurity

# Top Enterprise Cybersecurity Ecosystem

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

- **[Oracle Enterprise Security (Oracle Cloud Guard & Identity)](https://oracle.com)**  
  Comprehensive cloud and enterprise security suite combining Cloud Security Posture Management (CSPM), Database Security (Data Safe), Identity Governance, and automated threat remediation.

- **[CrowdStrike Falcon](https://crowdstrike.com)**  
  Cloud-native XDR, Endpoint Detection and Response (EDR), Cloud Security, and Identity Protection platform powered by a single lightweight agent and real-time threat intelligence.

- **[Palo Alto Networks (Strata, Prisma & Cortex)](https://paloaltonetworks.com)**  
  Enterprise cybersecurity portfolio spanning Next-Generation Firewalls (NGFW), Prisma Cloud CNAPP, Prisma Access SASE, and Cortex XSIAM/XSOAR autonomous security operations.

- **[Zscaler Zero Trust Exchange](https://zscaler.com)**  
  Cloud-native Security Service Edge (SSE) and Zero Trust Network Access (ZTNA) platform connecting users, devices, and workloads securely without legacy perimeter VPNs.

- **[Okta Workforce & Customer Identity Cloud](https://okta.com)**  
  Enterprise Identity and Access Management (IAM) platform delivering Single Sign-On (SSO), adaptive phishing-resistant MFA, Lifecycle Management, and Privileged Access.

- **[SentinelOne Singularity](https://sentinelone.com)**  
  Autonomous AI-driven cybersecurity platform uniting endpoint, cloud, and identity protection with real-time behavioral threat prevention and automated ransomware rollback.

- **[Fortinet Security Fabric (FortiGate & FortiSIEM)](https://fortinet.com)**  
  Integrated network and enterprise security architecture combining ASIC-accelerated NGFWs, SD-WAN, ZTNA, EDR, and centralized SOC analytics.

- **[Cisco Security (Duo, Umbrella, SecureX & Splunk)](https://cisco.com)**  
  End-to-end enterprise security portfolio uniting zero-trust MFA (Duo), cloud-delivered DNS/SSE security (Umbrella), next-gen firewalls, and Splunk SIEM/observability.

- **[Check Point Infinity](https://checkpaint.com)**  
  Consolidated enterprise cybersecurity architecture protecting networks (Quantum), cloud workloads (CloudGuard), and remote users/endpoints (Harmony) against zero-day threats.

- **[Splunk Enterprise Security & SOAR](https://splunk.com)**  
  Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform for high-scale log correlation, threat hunting, and compliance reporting.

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
