# Snort IDS Configuration, Tuning, and Alert Triage

## 1. Purpose of Snort in Network Defense

Snort is an open-source Intrusion Detection and Prevention System (IDS/IPS) used to:

- Detect malicious traffic
- Block or reset connections (IPS mode)
- Log suspicious activity
- Apply signature-based and application-aware rules
- Provide visibility into network behavior

Snort supports **real-world IDS/IPS deployment**, rule tuning, and packet inspection.

## 2. Snort Rule Sets

Snort uses rule packages (signatures) to detect threats:

- **Snort VRT Rules** (paid or registered free version)
- **Snort GPLv2 Community Rules**
- **Emerging Threats Open Rules**
- **Emerging Threats Pro Rules** (paid)
- **OpenAppID** (application detection)

**Best practice:** Use paid VRT or ET Pro for the most current signatures.

## 3. Initial Snort Setup (pfSense)

### Global Settings

Enable rule downloads:

- Snort VRT (requires Oinkcode)
- Emerging Threats Open or Pro
- OpenAppID detectors + rules

Set update interval (recommended: every 12 hours).

### Rule Updates

Use the **Updates** tab to:

- Check rule package status
- Download new rule sets
- Force updates if needed

Snort compares MD5 hashes to determine if new rules exist.

## 4. Adding Snort to an Interface

Navigate to:

**Services → Snort → Snort Interfaces → Add Interface**

Configure:

- Interface selection
- Descriptive name
- Blocking behavior
- Performance settings

Save the interface, then edit it again to configure rules.

## 5. Selecting Rule Categories

### If using Snort VRT rules:

You can choose one of three IPS policies:

1. **Connectivity** (least strict)
2. **Balanced**
3. **Security** (most strict; highest false positives)

### If NOT using VRT:

Manually select rule categories.

**Important:** Start with detection mode → tune → then enable blocking.

## 6. Starting Snort

Go to **Snort Interfaces** → click the start icon.

Snort will:

- Load rules
- Begin packet inspection
- Log alerts
- Block offenders (if enabled)

## 7. Rule Management

Under the **Rules** tab:

- Enable/disable individual rules
- Review rule descriptions
- Tune false positives
- Disable noisy or irrelevant signatures

**Rule tuning is essential** — default rules generate noise.

## 8. Blocked Hosts

The **Blocked** tab shows IPs currently blocked.

You can:

- Clear blocks automatically
- Manually remove blocks
- Adjust block duration

Blocking is controlled per interface.

## 9. Pass Lists

Pass Lists define IPs Snort should **never block**.

Use cases:

- Trusted internal hosts
- External partners
- Monitoring systems

**Warning:** Do NOT remove auto-generated IPs — you can lock yourself out of the firewall.

## 10. Suppression Lists

Suppression Lists allow Snort to:

- Ignore alerts from specific rules
- Ignore alerts from specific IPs
- Reduce noise without disabling rules entirely

Use suppression when:

- A rule fires on legitimate traffic
- You want to keep the rule active for other hosts

## 11. Alerts & Analysis

The **Alerts** tab shows:

- Timestamp
- Source/destination IP
- Rule SID
- Rule description
- Actions (suppress, disable, unblock)

You can:

- Download alerts
- Clear logs
- Add suppression entries directly from alerts

## 12. Application Detection (OpenAppID)

OpenAppID allows Snort to detect:

- Applications
- Services
- Protocols
- Web traffic categories

Enable:

- OpenAppID detectors
- OpenAppID rules
- AppID Stats Logging

This provides visibility into application-layer traffic.

## 13. Best Practices for Snort Deployment

- Start in **IDS mode** (alert only)
- Tune false positives
- Enable blocking only after tuning
- Use paid rule sets for current threats
- Keep rule updates frequent
- Use suppression lists instead of disabling rules
- Monitor alerts regularly
- Protect critical interfaces with tailored rule sets

## 14. IDS Alert Analysis Workflow

_Fast. Tactical. Zero assumptions._

### 🎯 Purpose

A rapid-response workflow for analyzing IDS alerts during incident response.

### ⚡ Workflow Steps

#### 1. Identify Alert Type

- Signature
- Anomaly
- Protocol violation
- Log/event
- FIM change

#### 2. Validate Alert Context

- Source IP
- Destination IP
- Port/protocol
- Timestamp
- User account involved
- System involved

#### 3. Determine Severity

- Known malware?
- Privilege escalation?
- Persistence attempt?
- Reconnaissance?
- Data staging?

#### 4. Correlate With Logs

- Authentication logs
- Privilege logs
- System logs
- Application logs
- Network logs

#### 5. Check for Persistence

- FIM changes
- Registry modifications
- Scheduled tasks
- New services
- Unexpected binaries

#### 6. Contain if Necessary

- Block IP
- Disable account
- Isolate host
- Kill process
- Remove persistence

#### 7. Document Findings

- Alert type
- Root cause
- Impact
- Actions taken
- Recommended follow-up
