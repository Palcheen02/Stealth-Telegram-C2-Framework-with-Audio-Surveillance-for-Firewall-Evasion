# 🕵️‍♂️ Stealth Telegram C2 Framework: API-Based Exfiltration

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Status](https://img.shields.io/badge/Status-Active_Research-success.svg)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey.svg)
![Focus](https://img.shields.io/badge/Focus-Cloud_EDR_Evasion-red.svg)

A modular, Python-based Command and Control (C2) framework that leverages the Telegram Bot API for covert remote administration and data exfiltration. 

**Business Use-Case:** This project was developed as a cloud-native cybersecurity research initiative. It demonstrates a critical architectural blind spot: how modern Advanced Persistent Threats (APTs) bypass traditional perimeter firewalls by abusing trusted cloud infrastructure (HTTPS/Port 443). The ultimate goal is to provide Blue Teams with the behavioral data necessary to tune Cloud Endpoint Detection and Response (EDR) systems against API-based insider threats.

---

## ⚠️ Academic Disclaimer
**This project is for academic, educational, and defensive research purposes only.** It was developed to analyze evasion techniques and improve defensive countermeasures (such as EDR tuning and Deep Packet Inspection). Do not deploy this software on any system, endpoint, or network without explicit, authorized permission. The author is not responsible for any misuse, damage, or illegal activity caused by this software.

---

## 📑 Table of Contents
1. [Core Features](#-core-features)
2. [C2 Architecture](#-c2-architecture)
3. [Prerequisites & Installation](#-prerequisites--installation)
4. [Deployment Configuration](#-deployment-configuration)
5. [Operational Usage](#-operational-usage)
6. [Blue Team Countermeasures](#-blue-team-countermeasures)
7. [Technology Stack](#-technology-stack)

---

## ✨ Core Features
* **Encrypted Exfiltration:** Utilizes Telegram's native infrastructure. All C2 traffic is TLS-encrypted and blends seamlessly with legitimate web traffic to `api.telegram.org`.
* **Asynchronous Execution:** Implements Python multi-threading to ensure background tasks (like audio surveillance) do not block the payload's primary polling loop.
* **Hardware Interfacing:** Direct integration with target soundcards via PortAudio for raw binary audio capture.
* **Native Visual Surveillance:** Capable of capturing high-resolution screen buffers silently.
* **Strict Anti-Forensics:** Follows "Living off the Land" principles. Data is buffered in RAM, written to disk only for the exact millisecond of transmission, and immediately sanitized using automated `os.remove()` routines.

---

## 🏗️ C2 Architecture
Unlike traditional reverse shells that open highly suspicious outbound ports, this framework operates on a continuous **polling** mechanism.

1. **The Controller:** The attacker issues commands via a private Telegram Bot chat interface on any device.
2. **The Agent:** The Python payload sits on the target endpoint and polls the Telegram API over standard HTTPS. When a command is received, it executes the respective module locally.
3. **Data Delivery:** Captured telemetry (audio, images, system info) is POSTed back to the Telegram API and rendered natively in the attacker's chat interface, leaving zero permanent footprint on the target disk.

---

## ⚙️ Prerequisites & Installation

### 1. System Requirements
* Python 3.8 or higher.
* For Linux/Kali environments, PortAudio development headers are required to bridge the microphone hardware.

```bash
# Ubuntu/Debian/Kali Linux Setup
sudo apt update
sudo apt install portaudio19-dev python3-all-dev
