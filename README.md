# SOC-Monitoring-Lab
Personal SOC Lab using Sysmon, Wazuh, and Grafana
# 🛡️ SOC Lab Environment

## 📌 Overview

This project demonstrates the design and implementation of a personal Security Operations Center (SOC) lab using open-source tools to simulate attacks, monitor endpoints, and detect suspicious activity.

---

## 🧱 Architecture

Kali Linux (Attacker)
↓
Windows VM (Sysmon Logs)
↓
Wazuh Agent
↓
Wazuh SIEM
↓
Alerts & Dashboard
↓
Prometheus (Metrics) → Grafana (Visualization)

---

## ⚙️ Tech Stack

* Virtualization: VMware Workstation
* Operating Systems: Windows, Kali Linux, Ubuntu Server
* Endpoint Monitoring: Sysmon
* SIEM: Wazuh
* Log Analysis: Elasticsearch, Kibana
* Monitoring: Prometheus, Grafana
* Network Analysis: Wireshark, Zeek
* Attack Simulation: Metasploit, Atomic Red Team

---

## 🔄 Implementation Workflow

1. Set up virtual lab environment using VMware with Windows, Kali Linux, and Ubuntu Server machines.
2. Configured network connectivity between machines using NAT for internal communication.
3. Installed and configured Sysmon on Windows for endpoint monitoring and event logging.
4. Generated system activity logs including process creation, network connections, and file events.
5. Deployed Wazuh SIEM on Ubuntu for centralized log collection and analysis.
6. Integrated Windows system with Wazuh using Wazuh Agent for real-time log forwarding.
7. Configured log ingestion pipelines to monitor Sysmon and Windows event logs.
8. Set up Prometheus for system metrics collection from endpoints using exporters.
9. Integrated Grafana with Prometheus to visualize system performance metrics.
10. Performed network monitoring using Wireshark and Zeek for traffic analysis.
11. Simulated attack scenarios using Kali Linux, Metasploit, and Atomic Red Team.
12. Analyzed logs and alerts in Wazuh dashboard to identify suspicious activities.
13. Developed basic detection logic for identifying abnormal behavior patterns.
14. Correlated system metrics and security logs for improved incident analysis.

---

## 📸 Screenshots

* Sysmon Logs
* Wazuh Dashboard
* Grafana Monitoring Panels

---

## 🎯 Key Outcomes

* Built a functional SOC lab environment using open-source tools
* Gained hands-on experience in log analysis and SIEM integration
* Understood attack simulation and detection workflows
* Developed foundational incident investigation skills
