# Wazuh Incident Response Lab

## Overview
A hands-on cybersecurity project demonstrating the deployment and usage of Wazuh SIEM/XDR for real-time security monitoring, log analysis, threat detection, and incident response.

## Key Features
- Wazuh Server Deployment
- Agent Configuration
- Security Event Monitoring
- Log Analysis
- Threat Detection
- Incident Investigation
- Incident Response Workflow

## Architecture
[Insert Architecture Diagram]

## Real-Time Incident Demonstration
### SSH Brute Force Attack Detection

**Attack Simulation**
- Simulated an SSH brute force attack using Hydra from Kali Linux.

**Detection**
- Wazuh generated alerts for multiple failed login attempts.
- Captured attacker IP, targeted username, and timestamps.

**Investigation**
- Analyzed authentication logs.
- Reviewed alert severity and event details.

**Response**
- Blocked the malicious IP.
- Verified system integrity.
- Continued monitoring for further activity.

## Dashboard Screenshots
### Security Events
[Insert Screenshot]

### Alert Details
[Insert Screenshot]

### Agent Monitoring
[Insert Screenshot]

## Skills Demonstrated
- SIEM Monitoring
- Incident Response
- Threat Detection
- Log Analysis
- Threat Hunting
- Linux Administration
- Network Security

## Repository Structure

```text
screenshots/
installation/
incident-response/
README.md
