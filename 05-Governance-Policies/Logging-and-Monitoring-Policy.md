# Logging and Monitoring Policy

## 1. Purpose
The purpose of this policy is to establish requirements for collecting, protecting, reviewing, and monitoring security logs across NexaTel Communications Ltd.'s information systems and technology infrastructure.

The policy supports threat detection, security investigations, incident response, and regulatory accountability.

## 2. Scope
This policy applies to:
- Servers and operating systems.
- Network devices, routers, and firewalls.
- Business applications and databases.
- Cloud infrastructure and services.
- Identity and access management systems.
- Security tools, including SIEM and endpoint security solutions.

## 3. Logging Requirements

### 3.1 Events to Be Logged
Systems should record relevant security events, including:
- Successful and failed login attempts.
- Privileged account activities.
- Changes to user permissions.
- Firewall and network security events.
- Access to sensitive information.
- Security alerts and detected malware.
- Important system configuration changes.

### 3.2 Log Protection
- Logs must be protected against unauthorized access, alteration, and deletion.
- Access to log management systems must be restricted.
- Sensitive information must not be unnecessarily included in logs.
- Log storage must be protected through appropriate security controls.

### 3.3 Time Synchronization
- Systems should use approved time synchronization services.
- Consistent timestamps must be maintained to support investigations.
- Time synchronization failures should be investigated.

## 4. Monitoring Requirements

### 4.1 Security Monitoring
- Security logs should be reviewed regularly.
- Automated monitoring tools should be used to identify suspicious activities.
- Critical security alerts must be investigated promptly.
- Unusual login activities and privileged account behaviour should be monitored.

### 4.2 SIEM Monitoring
- Relevant logs should be forwarded to an approved SIEM platform.
- SIEM alerts should be reviewed by authorized security personnel.
- Detection rules should be reviewed and updated as threats evolve.
- SIEM availability and log collection failures should be monitored.

### 4.3 Alert Management
- Security alerts must be assessed according to severity.
- High-risk alerts must be escalated to the IT Security Manager.
- Investigations and response actions must be documented.

## 5. Log Retention
- Log retention periods must be defined according to business, legal, and regulatory requirements.
- Logs must remain accessible for authorized investigations.
- Expired logs must be securely disposed of.
- Retention requirements should be documented and reviewed periodically.

## 6. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| IT Security Manager | Oversees security monitoring and log management. |
| SOC Team | Reviews alerts and investigates suspicious activities. |
| IT Operations Team | Maintains logging infrastructure and system availability. |
| System Owners | Ensure relevant systems generate appropriate logs. |
| Employees | Report suspicious activities and security concerns. |

## 7. Reporting and Incident Escalation
- Significant security events must be documented.
- Suspected security incidents must be handled according to the Incident Response Policy.
- Monitoring reports should be provided to relevant management.
- Log evidence must be preserved when required for investigations.

## 8. Policy Violations
Failure to comply with this policy may result in disciplinary action in accordance with company procedures.

## 9. Review and Maintenance
This policy should be reviewed annually or following significant changes to the organization's security monitoring environment.

## 10. Approval

**Policy Owner:** IT Security Manager

**Approval Authority:** Senior Management

**Status:** Draft – Pending Approval

**Version:** 1.0

**Effective Date:** To be determined after approval.
