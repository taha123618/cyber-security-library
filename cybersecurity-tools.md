# Cybersecurity Tools Catalog

This index organizes the repository's cybersecurity tools by professional
workflow. Each linked tool page summarizes its purpose, capabilities, common
use cases, setup information, official documentation, and safety
considerations. Existing detailed guides remain the source of truth for tools
that were already documented.

> [!IMPORTANT]
> Use active scanning, testing, credential auditing, and evidence-collection
> tools only on assets you own or have explicit written authorization to
> assess. Define scope, test windows, rate limits, data handling, and stop
> conditions first. Use isolated labs for tools that can capture credentials,
> access memory, alter systems, or run exploit code.

## Table of contents

1. [Reconnaissance and OSINT](#reconnaissance-and-osint)
2. [Web application security](#web-application-security)
3. [Network security and analysis](#network-security-and-analysis)
4. [Vulnerability assessment](#vulnerability-assessment)
5. [Exploitation and validation](#exploitation-and-validation)
6. [Active Directory and Windows security](#active-directory-and-windows-security)
7. [Cloud security](#cloud-security)
8. [Container and Kubernetes security](#container-and-kubernetes-security)
9. [Digital forensics and incident response](#digital-forensics-and-incident-response)
10. [Threat intelligence and malware analysis](#threat-intelligence-and-malware-analysis)
11. [Password security and auditing](#password-security-and-auditing)
12. [Wireless security](#wireless-security)
13. [DevSecOps and security automation](#devsecops-and-security-automation)
14. [SOC and detection platforms](#soc-and-detection-platforms)

---

## Reconnaissance and OSINT

- [OWASP Amass](reconnaissance-osint/amass.md) - External attack-surface and
  DNS asset mapping
- [Subfinder](reconnaissance-osint/subfinder.md) - Passive subdomain discovery
- [theHarvester](reconnaissance-osint/theharvester.md) - Public information
  collection and enrichment
- [Recon-ng](reconnaissance-osint/recon-ng.md) - Modular OSINT workspaces
- [SpiderFoot](reconnaissance-osint/spiderfoot.md) - Automated OSINT
  collection and correlation
- [Shodan](reconnaissance-osint/shodan.md) - Hosted search for internet-facing
  service metadata

## Web application security

- [Burp Suite](web-application-security/burp-suite.md) - Web application
  proxy and testing platform
- [OWASP ZAP](web-application-security/owasp-zap.md) - Open-source web
  application proxy and scanner
- [WhatWeb](web-application-security/whatweb.md) - Web technology
  identification
- [Nikto](web-application-security/nikto.md) - Web-server configuration
  checks
- [Nuclei](web-application-security/nuclei.md) - Template-driven exposure
  detection
- [SQLmap](web-application-security/sqlmap.md) - Authorized SQL injection
  validation
- [ffuf](brute-forcing/ffuf.md) - Flexible web content and request discovery
- [Gobuster](brute-forcing/gobuster.md) - Directory, DNS, and virtual-host
  discovery
- [Feroxbuster](brute-forcing/feroxbuster.md) - Recursive web content
  discovery
- [Content-discovery comparison](brute-forcing/comparison.md) - Choose
  between ffuf, Gobuster, and Feroxbuster

## Network security and analysis

- [Nmap](network-security-analysis/nmap.md) - Network discovery and service auditing
- [Netcat](network-security-analysis/netcat.md) - TCP/UDP diagnostics and data transfer
- [Wireshark](network-security-analysis/wireshark.md) - Graphical packet capture and analysis
- [TShark](network-security-analysis/tshark.md) - Command-line packet analysis
- [tcpdump](network-security-analysis/tcpdump.md) - Focused packet capture
- [Masscan](network-security-analysis/masscan.md) - High-speed authorized
  port discovery
- [Bettercap](network-security-analysis/bettercap.md) - Modular network
  assessment and monitoring
- [Suricata](soc-analysis/tools/suricata.md) - Network intrusion detection
  and prevention
- [Zeek](soc-analysis/tools/zeek.md) - Network protocol metadata and
  security monitoring

## Vulnerability assessment

- [Nessus](vulnerability-assessment/nessus.md) - Commercial vulnerability
  scanning
- [OpenVAS and Greenbone](vulnerability-assessment/openvas-greenbone.md) -
  Open vulnerability management platform
- [Qualys VMDR](vulnerability-assessment/qualys-vmdr.md) - Hosted enterprise
  vulnerability management
- [Trivy](vulnerability-assessment/trivy.md) - Image, filesystem, and
  configuration scanning
- [Grype](vulnerability-assessment/grype.md) - Vulnerability analysis for
  images and package inventories

## Exploitation and validation

- [Metasploit Framework](exploitation-security-testing/metasploit-framework.md) -
  Controlled vulnerability validation and security research
- [Impacket](exploitation-security-testing/impacket.md) - Windows protocol
  libraries and authorized assessment utilities
- [Responder](exploitation-security-testing/responder.md) - Lab-based
  name-resolution protection validation

## Active Directory and Windows security

- [BloodHound Community Edition](active-directory-windows-security/bloodhound.md) -
  Identity relationship and access-path analysis
- [SharpHound](active-directory-windows-security/sharphound.md) - Scoped
  BloodHound data collection
- [Microsoft Sysinternals](active-directory-windows-security/sysinternals.md) -
  Windows troubleshooting and endpoint triage
- [Mimikatz](active-directory-windows-security/mimikatz.md) - Lab-only
  credential-protection validation
- [Certipy](active-directory-windows-security/certipy.md) - Active Directory
  Certificate Services assessment

## Cloud security

- [Prowler](cloud-security/prowler.md) - Multi-provider cloud posture
  assessment
- [ScoutSuite](cloud-security/scoutsuite.md) - Multi-cloud configuration
  auditing
- [CloudSploit](cloud-security/cloudsploit.md) - Cloud posture checks
- [Checkov](cloud-security/checkov.md) - Infrastructure-as-code and policy
  analysis

## Container and Kubernetes security

- [kube-bench](container-kubernetes-security/kube-bench.md) - Kubernetes CIS
  benchmark checks
- [kube-hunter](container-kubernetes-security/kube-hunter.md) - Authorized
  Kubernetes exposure assessment
- [Falco](container-kubernetes-security/falco.md) - Host and container
  runtime threat detection
- [Kubescape](container-kubernetes-security/kubescape.md) - Kubernetes
  posture and workload checks
- [Docker Scout](container-kubernetes-security/docker-scout.md) - Container
  image component and vulnerability analysis

## Digital forensics and incident response

- [Volatility 3](digital-forensics-incident-response/volatility3.md) - Memory
  image analysis
- [Autopsy](digital-forensics-incident-response/autopsy.md) - Forensic case
  management and disk-image examination
- [Velociraptor](digital-forensics-incident-response/velociraptor.md) -
  Authorized endpoint collection and incident response
- [The Sleuth Kit](digital-forensics-incident-response/sleuth-kit.md) -
  Filesystem and disk-image analysis
- [YARA](digital-forensics-incident-response/yara.md) - Rule-based file and
  memory pattern matching
- [KAPE](digital-forensics-incident-response/kape.md) - Windows forensic
  artifact collection and processing

## Threat intelligence and malware analysis

- [MITRE ATT&CK](threat-intelligence_malware-analysis/mitre-attck.md) -
  Adversary behavior knowledge base
- [MISP](soc-analysis/tools/misp.md) - Threat-intelligence collection,
  correlation, and sharing
- [VirusTotal](threat-intelligence_malware-analysis/virustotal.md) - Hosted
  indicator reputation and enrichment
- [Ghidra](threat-intelligence_malware-analysis/ghidra.md) - Software
  reverse engineering
- [REMnux](threat-intelligence_malware-analysis/remnux.md) - Isolated
  malware-analysis environment
- [CAPE Sandbox](threat-intelligence_malware-analysis/cape-sandbox.md) -
  Controlled dynamic malware analysis

## Password security and auditing

- [Hydra](password-security-auditing/hydra.md) - Authorized online
  authentication auditing
- [Hashcat](password-security-auditing/hashcat.md) - Offline password-hash
  auditing
- [John the Ripper](password-security-auditing/john-the-ripper.md) - Offline
  password security auditing
- [CeWL](password-security-auditing/cewl.md) - Approved-content wordlist
  generation for policy testing

## Wireless security

- [Aircrack-ng](wireless-security/aircrack-ng.md) - Wireless security
  assessment suite
- [Kismet](wireless-security/kismet.md) - Wireless detection and monitoring
- [Wifite](wireless-security/wifite.md) - Lab-only wireless assessment
  automation

## DevSecOps and security automation

- [Semgrep](devSecOps/semgrep.md) - Rule-based static analysis
- [Bandit](devSecOps/bandit.md) - Python security linting
- [Gitleaks](devSecOps/gitleaks.md) - Secret detection in source and Git
  history
- [SonarQube](devSecOps/sonarqube.md) - Continuous code-quality and security
  analysis
- [CodeQL](devSecOps/codeql.md) - Semantic code analysis
- [OWASP Dependency-Check](devSecOps/owasp-dependency-check.md) - Known
  dependency vulnerability identification
- [OWASP Dependency-Track](devSecOps/owasp-dependency-track.md) - SBOM-based
  component risk monitoring
- [Syft](devSecOps/syft.md) - SBOM generation for images and filesystems

## SOC and detection platforms

- [Wazuh](soc-analysis/tools/wazuh.md) - Endpoint security and SIEM
- [Elastic Security](soc-analysis/tools/elastic-security.md) - SIEM,
  analytics, and detection
- [Splunk](soc-analysis/tools/splunk.md) - Log search and analytics
- [Microsoft Sentinel](soc-analysis/tools/microsoft-sentinel.md) - Cloud SIEM
  and SOAR
- [Sigma](soc-analysis/tools/sigma.md) - Vendor-neutral detection rules
- [osquery](soc-analysis/tools/osquery.md) - SQL-based endpoint visibility
- [TheHive](soc-analysis/tools/thehive.md) - Security case management

For general Linux command-line workflows, see [Linux.md](Linux.md). For
incident-response process and evidence handling, see the
[SOC analysis guides](soc-analysis/README.md).
