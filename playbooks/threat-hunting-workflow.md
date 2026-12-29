# Threat Hunting Workflow

**Purpose:** Run a hypothesis-driven hunt mapped to MITRE techniques, from gathering threat intelligence and selecting evidence sources through reporting findings and improving detections.

**When to use:** When starting a scheduled hunt or responding to a threat intel alert.

## 1. Initiate Hunt

- Trigger: scheduled or threat intel alert
- Document initiating event
- Assign hunt lead

## 2. Build Hypothesis

- Must be specific
- Must reference MITRE technique(s)
- Must be testable

Template:
“Adversary is using `<technique>` to achieve `<tactic>` on `<system/scope>`.”

## 3. Gather Threat Intelligence

- Collect IoCs, IoAs, TTPs
- Pull OSINT + commercial feeds
- Map intel to MITRE techniques
- Add intel to hunt plan

## 4. Identify Evidence Sources

- Windows/Linux logs
- Firewall/proxy/DNS logs
- EDR telemetry
- Packet captures
- Memory images
- NetFlow

## 5. Select Tools

- EDR platform
- Log analysis (ELK, Splunk, Skadi)
- PCAP tools (Wireshark, Moloch)
- Memory tools (Volatility)
- File analysis tools

## 6. Define Scope

- Systems
- Subnets
- Segments
- Start small → expand

## 7. Define Timeframe

- 48–72 hours for recent alerts
- 14–30 days for deeper hunts

## 8. Execute Hunt

- Query logs
- Analyze PCAP
- Review memory
- Search for IoCs
- Identify anomalies
- Document everything

## 9. Identify New Indicators

- Add to hypothesis
- Start new hunt if needed
- Escalate to IR if:
  - Data loss
  - Credential compromise
  - Multiple infected systems

## 10. Report Findings

- Executive summary
- Hypothesis
- Evidence reviewed
- IoCs/IoAs/TTPs found
- Gaps in logs/visibility
- Recommendations (strategic + tactical)

## 11. Improve Process

- Update hunt procedures
- Update detection rules
- Update logging/visibility
- Automate successful hunts (Threat Hunting Maturity Model HM4 – Leading)

## Related Playbooks

- [Digital Forensics First Response](digital-forensics-first-response.md)
- [Ransomware Response and Recovery](ransomware-response-and-recovery.md)
