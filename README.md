# wazuh-siem-homelab
Home lab deployment of Wazuh 5.0 SIEM on Ubuntu Linux with Windows endpoint enrollment, real-time File Integrity Monitoring and alert triage.

A hands-on Security Operations (SOC) home lab demonstrating the deployment, hardening, and operational configuration of **Wazuh 5.0** across Linux and Windows environments. The objective of this lab was to build a functional SIEM/XDR pipeline capable of centralizing endpoint telemetry and detecting unauthorized file changes in real time.

Lab Architecture
/SIEM Server: Wazuh 5.0 (Manager, Indexer, and Dashboard) hosted on an Ubuntu Linux VM (VMware Workstation)
/Monitored Endpoint: Windows 11 Host (`Yugo` / Agent ID `003`) running Wazuh Agent v5.0.0
/Remote Administration: OpenSSH from Windows CLI (`cmd`) to Ubuntu Server
/Security Frameworks Mapped: MITRE ATT&CK & PCI DSS

Implementation & Verification
1. SIEM Server Deployment & Credential Hardening
Deployed an All-in-One **Wazuh 5.0** stack (Indexer, Manager, Dashboard) on Ubuntu Linux.
Configured and verified the `ssh` daemon on Ubuntu to enable secure remote administration from Windows.
Rotated the default Wazuh Indexer `admin` credentials via the CLI passwords management utility (`/usr/share/wazuh-indexer/tools/wazuh-passwords-tool.sh`) and cleared sensitive shell history.

2. Endpoint Onboarding & Telemetry Ingestion
Generated a Wazuh 5.0 enrollment token and registered the Windows 11 host (`Yugo`) as an active endpoint.
Verified service health locally (`WazuhSvc`) and confirmed active heartbeat, system inventory, and compliance mapping in the Wazuh Dashboard.
<img width="1270" height="819" alt="sc1" src="https://github.com/user-attachments/assets/709487e5-5b11-4308-baa2-cb1c6d2cc42e" />
<img width="382" height="327" alt="sc2" src="https://github.com/user-attachments/assets/d3eb5b5e-5c39-40a0-a875-519ae711f652" />

3. Real-Time File Integrity Monitoring (FIM) Configuration
Edited `C:\Program Files (x86)\ossec-agent\ossec.conf` to monitor a target Windows directory in real time using the `<syscheck>` module:

 <directories check_all="yes" realtime="yes">C:\Users\ugoch\OneDrive\Desktop\Wazuh_Test</directories>

 Restarted `WazuhSvc` and simulated file creation, modification, and deletion events to verify immediate alert generation in the Wazuh Dashboard.
 <img width="1285" height="820" alt="sc3" src="https://github.com/user-attachments/assets/3e870c65-1dfb-487b-81a9-bbf42e923e96" />
<img width="1070" height="302" alt="sc5" src="https://github.com/user-attachments/assets/6866cba1-6d50-4e24-bf20-74567cbb1e5f" />
<img width="1287" height="814" alt="sc4" src="https://github.com/user-attachments/assets/d38a3d49-e255-4edb-8aea-256da246f8d7" />

Key Troubleshooting & Lessons Learned
Real-Time vs. Scheduled FIM Scans: Discovered that Wazuh defaults to periodic 12-hour scans unless `realtime="yes"` is explicitly configured inside `<directories>` and the agent service is restarted.
Wazuh 5.0 CLI Tooling: Adapted credential rotation workflows to Wazuh 5.0's native `/usr/share/wazuh-indexer/tools/` directory and updated password complexity policies.
