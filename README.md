# Network Intrusion Detection System (NIDS)

## CodeAlpha Cyber Security Internship - Task 4

**Developer:** Lingala Sushanth Reddy

## Project Overview

A signature-based Network Intrusion Detection System
implemented using Suricata on Kali Linux.

The project demonstrates real-time network monitoring,
custom detection rules, protocol analysis and security
alert generation in a controlled laboratory environment.

## Technologies Used

- Suricata 8.0.8
- Kali Linux
- Emerging Threats Open Ruleset
- Python HTTP Server
- ICMP, TCP and HTTP
- Oracle VirtualBox

## Features

- Real-time network traffic monitoring
- Signature-based detection
- Custom detection rules
- ICMP echo request detection
- HTTP test pattern detection
- TCP connection detection
- Security alert logging

## Architecture

Network Traffic
    |
    v
Suricata Detection Engine
    |
    v
Signature Matching
    |
    v
Security Alert Generation
    |
    v
Log Analysis

## Custom Detection Rules

| SID | Detection |
|---|---|
| 1000001 | ICMP Echo Request |
| 1000002 | HTTP Test Pattern |
| 1000003 | TCP Connection |

## Installation

sudo apt update
sudo apt install suricata suricata-update -y
sudo suricata-update

## Configuration Validation

sudo suricata -T -c /etc/suricata/suricata.yaml -S rules/local.rules

## Run the Local Demonstration

sudo suricata -c /etc/suricata/suricata.yaml -i lo -S rules/local.rules

## Testing Results

| Detection | Alerts | Result |
|---|---:|---|
| ICMP | 8 | Passed |
| HTTP | 1 | Passed |
| TCP | 1 | Passed |
| Total | 10 | Passed |

An additional informational DHCP alert was observed
using the ET Open ruleset during interface monitoring.

## Project Structure

- rules/local.rules - Custom detection signatures
- logs/detection-alerts.log - Recorded test alerts
- screenshots/ - Demonstration evidence
- README.md - Project documentation

## Applications

- Security Operations Centers (SOC)
- Network security monitoring
- Security event analysis
- Intrusion detection education
- Defensive cybersecurity research

## Limitations

The custom rules demonstrate detection of predefined
traffic patterns. They do not establish that an actual
intrusion occurred or provide comprehensive attack coverage.

## Ethical Disclaimer

All custom detection tests were performed using localhost
inside an authorized Kali Linux virtual machine.

## Conclusion

This project demonstrates the practical implementation
of signature-based network monitoring, custom rule
development and security alert analysis using Suricata.

## Demonstration Screenshots

### 1. Suricata Installation
![Installation](screenshots/01-suricata-installation.png)

### 2. Custom Detection Rules
![Custom Rules](screenshots/02-custom-rules.png)

### 3. Configuration Validation
![Validation](screenshots/03-configuration-validation.png)

### 4. Live Network Monitoring
![Monitoring](screenshots/04-live-monitoring.png)

### 5. Security Detection Results
![Detection Results](screenshots/05-detection-results.png)
