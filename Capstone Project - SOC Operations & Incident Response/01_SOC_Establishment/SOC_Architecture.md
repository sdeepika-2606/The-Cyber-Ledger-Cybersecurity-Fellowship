# SOC Architecture – SOC Operations & Incident Response

## 1. Overview
This project establishes a simulated Security Operations Center (SOC) workflow to monitor, detect, investigate, and respond to cybersecurity incidents within a simulated enterprise environment.

## 2. SOC Architecture Components

### Log Sources
- Authentication and login logs
- Network connection logs
- System activity logs
- Security alerts
- Endpoint activity records

### Log Collection
Security telemetry is collected from simulated log files and organised for investigation and analysis.

### Security Monitoring
Logs are reviewed to identify:
- Repeated authentication failures
- Suspicious successful logins
- Unusual external network connections
- Abnormal system activity
- Potential indicators of compromise

### Detection and Investigation
Events are correlated using timestamps, IP addresses, usernames, host information, and event descriptions to determine whether activities indicate a security incident.

### Incident Response
The SOC analyst evaluates incident severity, identifies affected assets, recommends containment, and develops recovery strategies.

## 3. SOC Workflow
1. Collect security telemetry.
2. Monitor authentication, network, and system activity.
3. Identify suspicious events.
4. Correlate related events.
5. Investigate potential threats.
6. Identify Indicators of Compromise (IOCs).
7. Assess incident severity and impact.
8. Recommend containment and recovery.
9. Document findings and lessons learned.

## 4. SOC Investigation Environment
- Operating System: Kali Linux
- Environment: Local simulated cybersecurity investigation lab
- Log Sources: Authentication, network, system, and security alert logs
- Analysis Tools: grep, awk, sort, cut, uniq, date, and other Linux utilities
- Evidence Storage: Dedicated project evidence directory

## 5. Analyst Responsibilities
The SOC analyst is responsible for:
- Monitoring security events
- Analysing logs
- Identifying suspicious activity
- Investigating potential compromise
- Correlating events and reconstructing timelines
- Documenting evidence
- Assessing risk and impact
- Recommending incident response actions
- Proposing security improvements

## 6. Investigation Scope
This investigation focuses on simulated suspicious authentication activity, unusual network connections, potential compromised accounts, and related endpoint events.

Only authorised lab data and simulated evidence are used.

## 7. Architecture Flow
Log Sources → Log Collection → Security Monitoring → Threat Detection → Investigation & Correlation → Incident Response → Recovery & Security Improvement

## 8. Conclusion
The proposed SOC architecture provides a structured workflow for security monitoring, incident investigation, evidence-based threat analysis, and incident response within a simulated enterprise environment.
