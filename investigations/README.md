# 🦂 The Burrow — Investigations

![Focus](https://img.shields.io/badge/Focus-Cybersecurity_Investigations-red)
![Scope](https://img.shields.io/badge/Scope-Purple_Team-purple)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 🕵️‍♂️ Overview

This section contains hands-on cybersecurity investigations conducted within **The Burrow** — a controlled home lab environment designed for **offensive, defensive, and forensic analysis**.

Each investigation reflects real-world techniques across multiple domains, including:

- 🔍 Digital Forensics (DFIR)
- 🌐 Network Analysis
- 🛠️ Vulnerability Research
- ⛓️ Blockchain / OSINT
- 🧪 Lab Notes & Exploratory Testing

---

## 📁 Investigation Categories

### 🔍 DFIR (Digital Forensics & Incident Response)
- [Windows 7 Offline Data Recovery](./dfir/windows7_offline_data_recovery.md)
- [SSK Portable SSD — Consolidated Failure Report](./dfir/report_2026-09-23_SSK-SSD-consolidated.md) — Cross-platform failure evidence, incomplete sanitization, and credential exposure assessment

---

### 🌐 Network Analysis
- [Splunk Forwarder Network Incident](./network-analysis/splunk-forwarder-network-incident/splunk_forwarder_network_segmentation_case_study.md)

- [AnonSurf DNS Failure (Parrot OS Live)](./network-analysis/anonsurf_dns_failure_burrow.md)
- [EagleEye11 Airborne Recon](./network-analysis/report_2026-07-26_fly-scan.md) — Remote service enumeration over Tailscale from in-flight Wi-Fi

---

### 🛠️ Vulnerability Research
- [OpenVAS vs Nessus Scanner Comparison](./vulnerability-research/scanner_comparison_openvas_vs_nessus.md)

---

### ⛓️ Blockchain / OSINT
- [Pi Node Testnet Investigation](./blockchain/pi-node-testnet2/pi_node_security_analysis.md)

---

### 🤖 AI Research
- [HexStrike + Ollama MCP](./ai-research/hexstrike-ai-reliability.md)
- [Mercury-Agent + Ollama Integration Test](./ai-research/mercury-agent-ollama-integration-burrow_a.md)
- [Strix AI Pentest Agent on Krypton1t3](./ai-research/strix_krypton1t3_report_2026-05-08.md)

---

### 👊 Incident Response
- [CVE 2020-1938 Ghostcat](./incident-response/CVE-2020-1938-ghostcat/README.md)
- [CVE 2026-7482 Bleeding Llama](./incident-response/CVE-2026-7482-bleeding-llama/README.md)
- [CVE 2026-31431 Copy.Fail](./incident-response/CVE-2026-31431-copy.fail/README.md)
- [CVE 2026-31635 DirtyDecrypt](./incident-response/CVE-2026-31635-DirtyDecrypt/README.md)
- [CVE 2026-43284 CVE 2026-43500 Dirty Frag](./incident-response/CVE-2026-43284_CVE-2026-43500_dirty.frag/README.md)
- [CVE 2026-46333-ssh-keysign-pwn](./incident-response/CVE-2026-46333-ssh-keysign-pwn/README.md)
- [CVE 2026-46300 CIFSwitch](./incident-response/CVE-2026-46300_CIFSwitch/investigation_2026-06-01_CIFSwitch.md)
  
---

### 🧪 Lab Notes
- [Burrow inventory and Clover Termux migration — November 3](./lab-notes/2026-11-03-burrow-clover-termux-journal.md)
- [FatBoy Linux setup — November 5](./lab-notes/2026-11-05-fatboy-linux-setup.md)
- [Operation VoidSkorp — November 13](./lab-notes/2026-11-13-operation-voidskorp.md)
- [Jynx13 DragonOS R2.2 migration — November 19](./lab-notes/2026-11-19-jynx13-dragonos-r2.2-migration.md)
- [Operation Looking Glass BLE journal — November 21](./lab-notes/2026-11-21-operation-looking-glass-ble-journal.md)
- [Jynx13 APRS setup — November 22](./lab-notes/2026-11-22-jynx13-aprs-setup.md)
- [FR3Q Day 01 — November 25](./lab-notes/2026-11-25-fr3q-day-01-lab-journal.md)
- [TWIGGY 2.0 — November 26](./lab-notes/2026-11-26-twiggy-2-lab-journal.md)
- [FR3Q First Contact addendum — November 27](./lab-notes/2026-11-27-fr3q-first-contact-addendum.md)
- [Dell Discovery — November 29–30](./lab-notes/2026-11-29-dell-discovery-report.md)
- [OpenSet-LLM K1t3 journal — November 29](./lab-notes/2026-11-29-openset-llm-k1t3-journal.md)

The reports are ordered by start date. Network/device/account identifiers and private links have been redacted; personal names, nicknames, and personal narrative are retained.

- [Kazm Convo — Memory & Temps](./lab-notes/report_2026-06-09_kazm-convo-memory-temps.md)
- [Kazm + JBird Full Conversation](./lab-notes/report_2026-06-10_Kazm-JBird-full-convo.md)
- [Evan Practice Analysis](./lab-notes/report_2026-06-13_evan-prac-analysis.md)

---

## 🧠 Methodology

Investigations in this lab follow a structured approach:

1. Recon / Discovery  
2. Enumeration / Analysis  
3. Exploitation or Data Collection  
4. Logging & Detection (Splunk, Wazuh)  
5. Documentation & Reporting  

---

## 🦂 Burrow Philosophy

> “Don’t just run tools — understand what they reveal, what they miss, and how to detect them.”

---

## 🚧 In Progress

This section is actively evolving as new investigations are completed and existing ones are expanded with deeper analysis and detection engineering.

---
