# WireHunter

## Advanced Packet Sniffing & Network Traffic Analysis Toolkit

WireHunter is a Python-based network packet sniffing and traffic analysis tool developed for cybersecurity learning and network monitoring in controlled environments.

The project captures live network packets, stores them into PCAP files, analyzes IP activity, and extracts useful protocol-related information for educational and research purposes.

---

# Features

- Real-time packet sniffing
- PCAP file generation
- TCP/IP packet inspection
- Source and destination IP analysis
- Packet statistics monitoring
- Protocol field extraction
- Linux terminal-based execution
- Lightweight and customizable architecture

---

# Technologies Used

- Python 3
- Bash Scripting
- Scapy
- ngrep
- Linux Networking Tools

---

# Project Structure

```text
WireHunter/
│
├── scripts/
│   ├── packet_sniffer.py
│   ├── ip_analyzer.py
│   ├── credential_extractor.sh
│   └── sniffer.sh
│
├── captures/
│   └── .gitkeep
│
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

---

# Requirements

## System Requirements

- Linux-based operating system (Ubuntu/Kali/Debian recommended)
- Python 3.8 or above
- Root or sudo privileges
- Internet connection for packet capture

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/mohith12040/WireHunter.git
```

```bash
cd wirehunter
```

---

## 2. Create a Virtual Environment (Optional but Recommended)

```bash
python3 -m venv venv
```

Activate the virtual environment:

### Linux/macOS

```bash
source venv/bin/activate
```

---

## 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Install System Dependencies

### Ubuntu/Debian/Kali Linux

```bash
sudo apt update
```

```bash
sudo apt install ngrep
```

---

## 5. Give Execute Permissions

```bash
chmod +x scripts/sniffer.sh
```

```bash
chmod +x scripts/display.sh
```

---

# Running the Project

## Step 1: Start Packet Sniffing

Run the sniffer script:

```bash
sudo ./scripts/sniffer.sh
```

The script will ask for:

- Network Interface
- Packet Count
- Protocol Filter

Example:

```text
Interface: eth0
Packet Count: 100
Filter: tcp
```

---

## Step 2: Generate PCAP File

Captured packets will automatically be saved inside the `captures/` directory.

Example:

```text
captures/capture_2026-05-12.pcap
```

---

## Step 3: Analyze Captured Traffic

Run the IP analyzer:

```bash
sudo python3 scripts/ip_analyzer.py captures/capture_2026-05-12.pcap
```

This displays:

- Source IP frequency
- Destination IP frequency
- Packet statistics

---

## Step 4: Extract Protocol Information

Run:

```bash
sudo ./scripts/credential_extractor.sh captures/capture_2026-05-12.pcap
```

This extracts useful protocol-related fields for analysis purposes.

---

# Example Usage

## Capture TCP Packets

```bash
sudo ./scripts/sniffer.sh
```

Input:

```text
Interface: wlan0
Packet Count: 50
Filter: tcp
```

---

# Example Output

```text
Starting packet capture...

Captured Packet:
Source IP: 192.168.1.10
Destination IP: 142.250.183.14
Protocol: TCP
```

---

# Supported Protocols

- TCP
- UDP
- HTTP
- DNS
- ICMP

---

# Educational Purpose

WireHunter was developed for:

- Cybersecurity learning
- Packet analysis practice
- Network monitoring
- Security research
- Authorized lab testing

---

# Disclaimer

This project is intended strictly for educational and authorized security testing purposes only.

Unauthorized packet sniffing or monitoring on networks without proper permission may violate laws and regulations.

The developer is not responsible for any misuse of this project.

---

# Future Improvements

- GUI-based dashboard
- Live traffic visualization
- Threat detection alerts
- Machine learning-based packet classification
- Protocol decoder modules
- JSON/CSV report exporting
- Real-time monitoring interface
