# Digital Forensics First Response

**Purpose:** Secure the scene and collect, preserve, and document digital evidence so it can support timeline reconstruction and be explained in court.

**When to use:** Immediately upon responding to a device suspected of being involved in an incident, starting within the first five minutes and continuing through collection and preparation for court.

## First 5 Minutes

- Do NOT touch keyboard
- Do NOT shut down
- Do NOT allow remote access
- Do NOT allow updates

## Secure the Scene

- Photograph everything
- Document device state
- Identify connections
- Identify witnesses

## Preserve Evidence

- Pull network cable
- Disable WiFi
- Use Faraday bags
- Prevent remote wiping

## Collect Volatile Data

**Order of volatility:**

1. CPU registers
2. RAM
3. Network connections
4. Processes
5. Disk
6. Backups

## Collect Nonvolatile Data

- Create forensic image
- Use write blocker
- Hash original + image
- Verify match

## Artifacts to Pull

**Windows:**

- MFT
- USN Journal
- Event logs
- Registry
- Prefetch
- Amcache

**Network:**

- Firewall logs
- DNS logs
- DHCP logs

**Browser:**

- History
- Cookies
- Downloads

**Memory:**

- Processes
- DLLs
- Handles
- Network connections

## Timeline Reconstruction

**Use timestamps from:**

- MFT
- Logs
- Browser
- Prefetch
- Registry

## Document Everything

If it’s not documented → it didn’t happen.

## Prepare for Court

- Explain tools
- Explain methods
- Explain chain of custody
- Explain hashing

## Common Failures

- Not hashing
- Not isolating
- Missing volatile data
- Letting logs rotate
- Breaking chain of custody
- Shutting down encrypted machines

## Related Playbooks

- [Ransomware Response and Recovery](ransomware-response-and-recovery.md)
- [Threat Hunting Workflow](threat-hunting-workflow.md)
