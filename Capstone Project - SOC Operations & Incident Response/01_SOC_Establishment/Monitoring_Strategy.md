# SOC Monitoring Strategy

## 1. Objective
The monitoring strategy defines how security events are collected, analysed, and monitored to identify suspicious activities and potential cybersecurity incidents within the simulated enterprise environment.

## 2. Monitoring Areas

### 2.1 Authentication Monitoring
Monitor user authentication activity to identify:
- Repeated failed login attempts.
- Successful logins following multiple failures.
- Suspicious login activity involving privileged accounts.
- Unusual authentication patterns.

### 2.2 Network Monitoring
Analyse network telemetry to identify:
- Connections to suspicious external IP addresses.
- Unusual destination ports.
- Unexpected outbound connections.
- Potential command-and-control communication.
- Possible data exfiltration activity.

### 2.3 Endpoint and System Monitoring
Monitor system activity for:
- Suspicious process execution.
- Unauthorised system changes.
- Unexpected privilege escalation.
- Abnormal endpoint behaviour.
- Potential malware-related activity.

### 2.4 Security Alert Monitoring
Review security alerts to identify:
- High-risk security events.
- Multiple related alerts.
- Potential indicators of compromise.
- Events requiring immediate investigation.

## 3. Monitoring Data Sources
The investigation utilises the following simulated telemetry:

| Data Source | Purpose |
|---|---|
| Authentication Logs | Detect failed and successful login attempts |
| Network Logs | Identify suspicious network connections |
| System Logs | Investigate system and endpoint activity |
| Security Alerts | Identify reported security events |

## 4. Detection Approach
The SOC analyst uses the following detection techniques:

- Threshold-based detection of repeated failed logins.
- Correlation of failed and successful authentication events.
- Identification of suspicious IP addresses.
- Analysis of unusual outbound network connections.
- Correlation of events based on timestamps, usernames, IP addresses, and event descriptions.
- Investigation of alerts against supporting log evidence.

## 5. Investigation and Escalation
Detected suspicious activity is categorised based on its severity and potential impact.

Low: Unusual activity with no significant threat identified.

Medium: Suspicious activity requiring additional investigation.

High: Strong indicators of potential compromise.

Critical: Severe compromise or significant threat to critical assets.

## 6. Monitoring Tools
The investigation uses Kali Linux and command-line utilities including grep, awk, sort, cut, uniq, and date to analyse the simulated security telemetry.

## 7. Conclusion
The monitoring strategy establishes a structured approach for identifying suspicious authentication, network, endpoint, and security alert activity. The collected evidence is correlated to support threat investigation, incident assessment, and response recommendations.
