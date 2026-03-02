# Network Traffic Analysis Lab – Wireshark & Tcpdump

## 📌 Project Overview

This project demonstrates practical skills in **Network Traffic Analysis** using industry-standard tools such as **Wireshark** and **tcpdump**.  

The lab was completed through the Hack The Box Academy module:

**Intro to Network Traffic Analysis**

The objective was to capture, filter, analyze, and interpret network packets to identify security-relevant information.

---

## 🎯 Objectives

- Understand OSI Layers (1–7) in traffic analysis
- Capture packets using tcpdump
- Apply packet filtering techniques
- Analyze captured traffic using Wireshark
- Identify sensitive data within network communications
- Understand traffic visibility from both defensive and offensive perspectives
- Decrypt RDP traffic in controlled lab environment

---

## 🛠 Tools & Technologies Used

- Wireshark
- tcpdump
- Linux Terminal
- Hack The Box Lab Environment

---

## 🧠 Skills Demonstrated

- Packet Capture & Analysis
- Network Protocol Analysis (TCP/IP, HTTP, DNS)
- Capture & Display Filtering
- RDP Traffic Decryption
- Network Threat Visibility
- OSI Layer Understanding
- Cybersecurity Traffic Investigation Workflow

---

## 🔍 Lab Breakdown

### 1️⃣ Network Traffic Analysis Fundamentals
- Captured live network traffic using tcpdump
- Saved packet capture (.pcap) files
- Applied basic capture filters

### 2️⃣ Packet Filtering
- Used BPF (Berkeley Packet Filter) syntax
- Filtered traffic by:
  - IP address
  - Port numbers
  - Protocol type

### 3️⃣ Wireshark Deep Analysis
- Applied display filters
- Inspected TCP handshake process
- Identified plaintext credentials in insecure protocols
- Followed TCP streams
- Analyzed DNS queries

### 4️⃣ Traffic Decryption
- Decrypted RDP traffic in controlled lab
- Inspected session behavior
- Observed encrypted vs decrypted payloads

---

## 🧩 Traffic Analysis Workflow Used

1. Capture traffic
2. Apply capture filters
3. Load PCAP in Wireshark
4. Apply display filters
5. Follow streams
6. Identify anomalies
7. Extract security-relevant findings

---

## 📂 Project Structure

```
network-traffic-analysis-lab/
│
├── README.md
├── report/
│   └── Network_Traffic_Analysis_Report.pdf
│
├── screenshots/
│   ├── tcpdump_capture.png
│   ├── wireshark_filters.png
│   ├── rdp_decryption.png
│
└── tools-used.md
```

---

## 🏆 Certification / Completion

Hack The Box Academy  
Module: Intro to Network Traffic Analysis  

Completion Link:
https://academy.hackthebox.com/achievement/2165945/81

---

## 🚀 Why This Project Matters

Network traffic analysis is critical in:

- Threat detection
- Incident response
- Malware investigation
- Network monitoring
- Data exfiltration detection

This lab strengthened practical packet inspection and cybersecurity investigation skills relevant for SOC Analyst and Network Security roles.

---

## 👤 Author

Dominic Mundia Kariuki  
BSc Mathematics & Computer Science  
Cloud & Network Security |cyber security Enthusiast