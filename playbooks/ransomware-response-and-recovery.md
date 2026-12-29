# Ransomware Response and Recovery

## Summary (TL;DR)

Coordinates incident response, business continuity, and disaster recovery when ransomware hits an organization. Use it when there are signs of ransomware, such as files that can no longer be opened or a ransom note on a workstation, and during follow-up work to prevent a repeat.

- **Contain and preserve evidence:** Isolate affected machines from the network without powering them off, disconnect backups, and capture evidence before cleaning anything.
- **Decide on the ransom together:** Leadership makes the decision with legal counsel, the cyber insurance carrier, and law enforcement. The recommended course is not to pay.
- **Keep the business running:** Move affected staff to clean equipment and prioritize payroll and other work with legal or human deadlines.
- **Eradicate before restoring:** The incident response team confirms the attacker is gone before any restore begins.
- **Harden for next time:** Segment the network, strengthen access controls, and maintain tested offline or immutable backups.

## Context and Recovery Objectives

This playbook is for responding to ransomware on a workstation, such as a Finance workstation where a clerk can no longer open a file and a ransom note appears on the screen. Its examples use an organization where Finance shares a network with other departments because planned network segmentation was approved but never built, and the only backup is a monthly copy stored on site.

Ransomware locks files and demands money for the key, but the files aren't really what's at stake. People are. If payroll runs on Friday, everyone in the building is counting on Finance to get it out the door. Vendors are waiting on payments. The quarter must close, and the auditors want a paper trail that may have just been encrypted. Down the hall, the Finance manager is about to ask why we don't just pay. And the clerk is sitting at her desk wondering if she's about to get fired for clicking something.

Three plans carry the organization through it. *Incident response* stops the bleeding. *Business continuity* keeps the doors open while bandaged. *Disaster recovery* rebuilds what broke. Incident response leads. Recovery doesn't start until the **incident response team** (**IRT**) signs off that the attacker is gone, and business continuity keeps payroll running in between (Nelson et al., 2025, p. 34). Measure all three with two yardsticks. The **recovery time objective** (**RTO**) is how long a system can stay down before the damage becomes unacceptable, and the **recovery point objective** (**RPO**) is how much data the business can afford to lose, measured back to the last good copy (Swanson et al., 2010, p. 17). In plain terms, RTO is how long Finance can sit without the system, and RPO is how much of their work they'll have to type back in. With one monthly backup stored on site, the RPO is "up to a month, if the backup survived."

## 1. Incident Response

### Identify Affected Assets and Assess Impact

Ransomware doesn't care about the org chart. It cares about what the clerk's account can reach. Whatever she could open, it can lock, so sort the assets by what we know, not what we hope, and re-sort them as the evidence comes in (**Table 1**).

**Table 1**

*Potential Assets Affected, Sorted by Confidence*

| **Status** | **Assets** | **Why they're on the list** |
|----|----|----|
| Confirmed | The clerk's workstation, the encrypted financial file, and the clerk's account and credentials | The ransom note is on that screen, and anything that account can touch is suspect |
| Probable (group of assets) | The Finance shared drive, every drive mapped on that workstation, the user's synced cloud folders, and the Finance application's data files | Ransomware encrypts whatever the logged-in account can write to, and sync tools will push the encrypted versions to the cloud right on schedule (Cybersecurity and Infrastructure Security Agency \[CISA\] et al., 2023, p. 5) |
| At risk (systems of assets) | Endpoints and file shares in departments that were supposed to be segmented but aren't, the domain controllers, the file servers, email, and the local backup repository with its backup server and service account | A flat network gives the attacker a hallway with every door unlocked (CISA et al., 2023, p. 16) |
| Business processes | Payroll, accounts payable and receivable, the month-end close, bank portal access, audit requests, and any customer or employee personal data in Finance files | These are the reasons the files matter, and they decide restore priority |
| Not perceived as impacted | Systems with no indicators after the first sweep | Tracked on purpose so they can be deprioritized for restoration, and the team can focus (CISA et al., 2023, p. 22) |

The at-risk row is especially concerning, and it's a leadership problem before it's a technical one. Segmentation means splitting the network into separate sections with locked doors between them, so trouble in Finance stays in Finance. It contains an intrusion and limits how far an attacker can move, and it fails when it isn't enforced (CISA et al., 2023, p. 16). Security that only exists in a project plan is a suggestion. Right now, the people in those departments are working next to an infected machine, and none of them know it.

The backups are in that row too, and that's the scariest part of the table. They're stored locally, which means they live on the same network, behind the same logins the attacker may already have. Ransomware crews go looking for backups first and delete or encrypt them, because a company with nothing to restore from is a company that pays (CISA et al., 2023, p. 5). Keeping your only lifeboat tied to the side of the ship works great right up until the ship sinks.

#### Assess the Impact on Confidentiality, Integrity, and Availability

The **CIA triad** is security shorthand for the three ways information gets hurt: someone sees it who has no business seeing it (*confidentiality*), someone changes it (*integrity*), or nobody can get to it (*availability*). They don't get equal billing here.

- **Integrity first.** Ransomware is an integrity attack at its core. Someone else changed this data, and every number that account touched is suspect until its owner checks it.
- **Availability second.** Finance can't close the books on files it can't open. It jumps to first if the hunt finds the attacker using Windows' own tools, vssadmin.exe or wbadmin.exe, to wipe the saved snapshots and backups (CISA et al., 2023, p. 22), because then the recovery path itself is under attack.
- **Confidentiality third, with a trigger.** Modern ransomware crews often steal data before they lock it and then threaten to publish it, which is called double extortion (CISA et al., 2023, p. 3). Finance files hold bank, payroll, and vendor data, which is exactly what's worth stealing. If the logs show large amounts of data leaving the network, or a file-copying tool like ***Rclone*** turns up on any machine (CISA et al., 2023, p. 23), confidentiality moves to first place, legal counsel joins, and the breach notification clock starts (CISA et al., 2023, p. 24). At that point it isn't just the company's problem. It's every employee and vendor whose bank details were in those files.

### Contain the Incident and Investigate

Containment means stopping the spread, and it runs on a clock. Every minute the clerk's machine stays on the network, the ransomware keeps working through every shared folder her account can reach, and her coworkers keep opening files without knowing the next one could be the one that gets locked. Underreacting to ransomware is a much more expensive mistake than overreacting.

**The first 15 minutes** are about keeping a bad day from turning into a bad quarter. Isolate the clerk's workstation from the network, not from the wall outlet. That means pulling the network cable, turning off the Wi-Fi, or using **endpoint detection and response** (**EDR**), the security software on each computer that watches for bad behavior and can cut a machine off the network from a central console. Do not power it off. Shutting down wipes the evidence held in memory, like running processes, network connections, and sometimes encryption keys, so a device only gets powered down if it can't be disconnected (CISA et al., 2023, p. 21). Pulling the plug on the network stops the spread. Pulling the plug on the power destroys evidence.

Next, the backups get cut loose before anything else. The local backup drive gets unplugged or its network port gets shut off, and the account the backup software logs in with gets disabled. Surviving backups make this a bad week. Lost backups make it a bad quarter. Then everyone stops using company email to talk about it, because the attacker may be reading email to see whether anyone has noticed. A tipped-off attacker speeds up the timetable and deployment, so isolation gets coordinated by phone (CISA et al., 2023, p. 21). The ransom note gets photographed, and the note file stays put, because decryption may not be possible without it (CISA et al., 2023, p. 24).

***The trigger for escalating is simple.*** A second machine with the same note or the same scrambled file names means we stop chasing desks one at a time and take the network offline at the switch level (CISA et al., 2023, p. 21). Switches are the boxes every computer plugs into, so cutting their connections takes whole sections of the building offline at once. It's disruptive, but it's still cheaper than watching the infection walk into payroll.

**The first hour** is about how big this really is. On the file servers, a built-in Windows view called *Sessions* and *Open Files* shows which account is encrypting shared folders right now (CISA et al., 2023, p. 26). The EDR console can search every computer in the company for the same ransom note, the same new file extension, and the same program fingerprint, so "which departments are affected" gets answered with data instead of guesses. Before anybody cleans anything, capture memory and disk images from a sample of affected machines and save the logs that roll over fast, like the firewall's (CISA et al., 2023, p. 25). That's the crime scene. Wiping it to get people working faster is how you never find out who did it.

Then build the walls that were supposed to be there. Emergency rules at the core switch or firewall block the two kinds of traffic ransomware spreads through most easily, Windows file sharing, called **Server Message Block** (**SMB**), and remote control of another computer, called **Remote Desktop Protocol** (**RDP**), and they cut the unsegmented departments off from Finance and the servers. **NIST**, the **National Institute of Standards and Technology**, suggests labeling each containment measure by how long it's supposed to last: an emergency workaround removed within hours, a temporary fix removed within two weeks, or a permanent solution (Nelson et al., 2025, p. 32). Every rule added gets that label and an owner, because an emergency rule nobody removes becomes next year's outage. The clerk's account gets disabled, and if remote access is in question, so does the **virtual private network** (**VPN**), the secure tunnel people use to work from outside the building, since breaches often involve mass password theft (CISA et al., 2023, p. 25).

**The first day** is about the attacker, not just the ransomware. Ransomware is often dropped to cover up an earlier break-in, which means whoever did this may have been inside for weeks. So, the hunt looks for new or newly powerful accounts in **Active Directory** (**AD**), the system that controls every login in the company, along with odd VPN logins, changes that switch off backups, remote control tools nobody installed, password theft, and spikes of data leaving the building (CISA et al., 2023, pp. 22-23).

Also find the way in, because each door has a different fix, and guessing wrong means locking the wrong one. If it was a phishing email, the email logs and the clerk's mailbox show whether a bad attachment or link arrived beforehand. If it was a personal USB drive, the computer keeps a history of every device plugged into it. If it was a remote login, Windows records every successful remote desktop connection (CISA et al., 2023, p. 26), and VPN logs show logins from places nobody works. Attackers commonly walk in through exposed remote services and stolen VPN passwords (CISA et al., 2023, p. 7). Whatever the answer is, the clerk is not the villain. If she gets treated like one, she'll stop telling the truth, and right now we need her to tell us everything she clicked, opened, and plugged in.

And if that fails too, meaning containment leaks or the attacker is reading along, the switch connections come out, and the response runs on personal phones until we know what's clean.

#### Decide Whether to Pay and Report the Incident

Somewhere around noon, the Finance manager is going to want to pay. It's a fair question from someone watching payday get closer. The COO and CIO will push back hard, and none of them gets to make that call alone. The ransom decision belongs to executives, with legal counsel, the cyber insurance carrier, and law enforcement in the room. The responder's job is facts and a recommendation. The facts are that paying guarantees neither decryption, nor that the attacker is gone, nor that stolen data won't leak, and payments can carry sanctions risk under the **Treasury's Office of Foreign Assets Control** (**OFAC**) (CISA et al., 2023, p. 21). Paying a ransom is buying your car back from the guy who stole it and trusting him not to keep a spare key. The recommended course is don't pay. Payment only belongs on the table if the backups are confirmed destroyed, no decryptor exists, and the business can't survive the rebuild, and even then, it is leadership's documented decision, made with counsel and the **Federal Bureau of Investigation** (**FBI**).

Before anybody pays for a key, look for a free one. The *No More Ransom* project keeps a library of free decryption tools for some ransomware families (No More Ransom, n.d.), and federal law enforcement may know of others (CISA et al., 2023, p. 25). A random "decryptor" from a forum is a second infection with good marketing, so nothing touches real data until it's tested on a copy. The incident also gets reported to CISA, the local FBI field office, or the FBI's **Internet Crime Complaint Center** (**IC3**) (CISA et al., 2023, p. 24).

### Eradicate the Threat and Restore Systems

By the end of the first week, everybody wants their files back, and that pressure is where second infections come from. Remediation is getting the attacker out and putting things back, and it runs in strict order, because the right steps in the wrong order put the malware right back.

1. **Eradication comes before anything gets restored.** Eradication means proving the attacker and every tool they left behind are gone. CISA warns that the dropper, the small program that let the attacker in and planted the ransomware, must be found before rebuilding from backups, or the compromise just keeps going (CISA et al., 2023, p. 22). The way in is closed, every machine with matching fingerprints is accounted for, anything the attacker set up to get back in is removed, and the IRT signs off before a single restore starts. Restoring into a network the attacker still controls is like mopping the floor while the broken pipe is still spurting.
2. **The restore source gets picked on evidence, not hope.** In order of preference, that's a verified decryptor, then the backup, then a rebuild from scratch plus whatever Finance can re-enter. Whatever the source, it gets checked for signs of the attacker and for corruption before anyone uses it (Nelson et al., 2025, p. 34). The ugly question is whether the backup is older than the break-in. If the hunt shows the attacker first got in five weeks ago, the latest monthly backup has the dropper sitting in it, and the restore point moves back another month.
3. **Restores go into a clean section of the network, in order of dependency.** That clean section is a recovery **VLAN**, a **virtual local area network** that works like a walled-off lane on the same switches, and only systems that have been checked get added to it, starting with the most critical services (CISA et al., 2023, p. 27). Identity goes first, since nobody logs in to anything without it. Then the network core and firewall, with the new segmentation rules in place from day one. Then the Finance application and payroll, because that's where people's paychecks live. File shares come after that, and everything else comes last. That order comes from a critical systems list, including the ones that bring in money and what they depend on, built before anyone needed it (CISA et al., 2023, p. 22).
4. **Workstations get rebuilt, not cleaned.** The infected computers get wiped and reloaded from a ***golden image***, a clean, approved copy of the operating system and software, and if the malware can't be cleanly removed, that's the answer (CISA et al., 2023, p. 5; Johansen, 2020, p. 26). Cleaning means you're never quite sure what's left behind, while reimaging means you know exactly what's on the box. The computer is disposable. The clerk's work and her ability to do it are not. Passwords get reset on every affected system and account, including the service and administrator accounts, but only once the environment is clean (CISA et al., 2023, p. 26). Reset while the attacker is still inside and you just hand them the new password.
5. **Somebody tells leadership the truth about the gap.** A monthly backup means we won't get back to 100 percent. Some Finance work is simply gone, and leadership hears that on day one, not day ten. Finance rebuilds what it can from bank statements, invoices, and paper, and the people who own the files, not IT, confirm the restored data is right, which matches NIST's guidance to work with system owners (Nelson et al., 2025, p. 34). IT can confirm a spreadsheet opens. Only the clerk knows whether last Tuesday's numbers are in it.
6. **The incident gets closed on paper, not on a feeling.** The root cause gets fixed before restored systems go live (Nelson et al., 2025, p. 34), the incident is declared over against written criteria (CISA et al., 2023, p. 26), and an after-action report covers what happened, what we did, and what we learned (Nelson et al., 2025, p. 34). That report is also where the segmentation project finally gets an owner and a date.

If that fails too, and the older restore point turns out to be dirty as well, we go back another month. If there's no clean point at all, the rebuild starts with identity, and Finance re-enters what it can from paper.

### Prevent Recurrence

A month from now, the clerk is back at her desk, and everybody is sick of hearing about ransomware. That's exactly when fixes stall, just as the planned segmentation project did. So, every fix here maps to a door the attacker could have used, and the first one is the wall that was supposed to exist all along.

**Segmentation that exists on the network, not just on the drawing.** Each department gets its own virtual network, and the firewall between them only allows the traffic the business needs, which is what the **Center for Internet Security's** (**CIS**) *Critical Security Controls* call for (Center for Internet Security \[CIS\], 2024, Safeguards 12.2 and 13.4). Then somebody tries to cross between departments every quarter to prove the walls hold, because segmentation nobody tests is a rumor. The leadership half matters as much as the technical half. This project gets a named executive owner and stays on the leadership agenda until it's done, so it doesn't die in a planning document.

**Table 2** lists the rest of the doors and the fix for each one. Two of them need a plain explanation. **Multifactor authentication** (**MFA**) means a password plus a second proof, like a code on your phone, so a stolen password alone opens nothing. **Local Administrator Password Solution** (**LAPS**) gives every computer its own administrator password, so one cracked password doesn't unlock every machine in the building. And automatic quarantine lets the security software cut off an infected computer in seconds, which beats an analyst jogging to Finance.

**Table 2**

*Doors the Attacker Could Have Used and the Controls That Close Them*

| **Door** | **Fix** | **Source** |
|----|----|----|
| Flat network | Each department on its own virtual network, firewall rules that allow only the traffic the business needs, and quarterly tests that try to cross between departments | (CIS, 2024, Safeguards 12.2 and 13.4; CISA et al., 2023, p. 16) |
| Remote access | No RDP exposed to the internet. MFA on all remote network access and all administrator access, and phishing-resistant MFA for email and VPN | (CISA et al., 2023, pp. 7, 9; CIS, 2024, Safeguards 6.4 and 6.5) |
| Removable media | Autorun and autoplay off, anti-malware scanning on any media that's allowed, and company-issued encrypted drives only | (CIS, 2024, Safeguards 10.3 and 10.4) |
| Phishing | Flag external email and filter known malicious indicators at the gateway | (CISA et al., 2023, p. 10) |
| Everyday accounts | Dedicated admin accounts that never read email, and a unique local administrator password on every workstation through LAPS | (CIS, 2024, Safeguard 5.4; CISA et al., 2023, p. 10) |
| Slow containment | Automatic quarantine of malware or compromised endpoints, and behavior-based EDR that isolates a host in seconds | (Nelson et al., 2025, p. 32; CIS, 2024, Safeguard 10.7) |
| People who don't report | Training on social engineering and reporting, exercises every quarter and after every incident (the yearly minimum is the floor), and continuous phishing tests and games | (CIS, 2024, Safeguards 14.2, 14.6, and 17.7; Johansen, 2020, p. 23) |

**Training that happens all year, not once.** The minimum for incident response exercises is once a year (CIS, 2024, Safeguard 17.7; Johansen, 2020, p. 23). Once a year gets you a staff that remembers the training about as well as the fire drill. Here, exercises run every quarter and after every real incident, and in between, random phishing tests, surprise challenges, and games run all year, until reporting something weird is just how this place works. People learn to spot social engineering, the scams that trick people instead of computers, and to report it fast (CIS, 2024, Safeguards 14.2 and 14.6). Two exercises come straight out of this incident, and the third, the timed restore race, lives with the backup strategy, because that's where it proves whether the backups work.

- **The USB drop game.** Company-branded drives get "lost" in parking lots and break rooms, each holding a harmless file that phones home to IT when it's opened. People who turn one in get public credit and a small reward. Anyone who plugs one in gets a five-minute conversation, not a write-up. The reporting policy says outright that people who report a mistake aren't punished for it, because the clerk is watching how the organization treats the next person who clicks, and so is everyone else.
- **Curveball tabletops.** A tabletop is a meeting where the response team, Finance leadership, and an executive talk through a scenario, starting with this one and rotating through others like a stolen laptop, a vendor wire fraud, or a dead server room (Swanson et al., 2010, p. 29). The facilitator keeps throwing curveballs to fit each one. In the ransomware run, the backup server is encrypted, the payroll manager wants to pay by noon, a second department's files start renaming themselves, and the Finance manager is on a plane. They run every quarter and after every real incident, and each one is scored on how fast the three big calls get made: pay or not, what to restore from, and whether to shut down the switches. Once a year, the exercise goes live, and people perform the recovery against the clock. Every run ends with a lessons-learned review, which NIST treats as a high-priority input for improving the whole program (Nelson et al., 2025, p. 19).

If a control still breaks, it gets found during an exercise on a Tuesday afternoon, with a finding and a due date, instead of during the next attack.

## 2. Business Continuity

While all of that is going on, the rest of the organization still has bills, customers, and a payday. The goal isn't normal. It's close enough that payroll runs, bills get paid, and customers don't learn about the incident from a missed invoice.

Finance goes first, because everyone else depends on it. The clerk and her coworkers move to clean equipment in a clean space while their old machines stay quarantined for forensics. They get pre-imaged loaner laptops on a separate recovery network with internet access only, so they can reach the bank and payroll websites without touching the old network. That takes a standing pool of ready loaners, roughly one for every 25 users, and a password reset for each person before they log in. A clean laptop with the attacker's password on it is a clean way to let them back in.

Then Finance's work gets triaged by what has a legal or human deadline:

- **Payroll runs on its normal date.** People get paid regardless of whose fault this is. If payroll is due Friday, somebody with rent due Friday doesn't care what an encrypted file extension looks like. Payroll runs from the payroll provider's website using the last confirmed register, or, if it runs in house, by repeating the previous pay period and fixing the differences later.
- **Cash keeps moving, carefully.** Deposits get tracked from the bank's website, and vendors get paid, but only the ones we already know, with the banking details we already have. Any request to change a vendor's bank account gets frozen and confirmed by phone with a known contact. Ransomware is sometimes dropped to cover up **business email compromise** (**BEC**), where the attacker poses as a vendor or an executive to redirect payments (CISA et al., 2023, p. 12), and an incident week is exactly when a fake "updated wire instructions" email gets paid.
- **The quarter close slips on purpose, with notice.** The Controller tells the auditors, lenders, and anyone else waiting on financials that the close is delayed, before they ask. A late close with an explanation is a conversation. A late close nobody mentioned is a finding.
- **Manual records have one owner.** Paper and temporary spreadsheet work goes into one log, and one named person reconciles it into the restored system later, because anything that happened on paper doesn't exist in the system until somebody keys it in. Two people "keeping track" means two versions of the truth.

The unsegmented departments get restricted, not abandoned. Until the sweep clears them, they work from cloud apps on clean devices or on paper, their managers decide what waits, and IT gives them estimates in hours, not "soon." Departments with no signs of infection keep working with guardrails: no shared drives into Finance, USB drives blocked, and anything strange reported right away.

Communication holds all of it together. When people don't hear anything, they fill the silence themselves, and the version that spreads is always worse than the truth. NIST calls for regularly updating senior leadership during major incidents (Nelson et al., 2025, p. 35), and the staff deserve the same courtesy. On day one, that's every two hours for leadership and twice a day for staff, by phone tree or a messaging space outside the compromised network, where the attacker can't read along. Customers and vendors get an approved holding statement instead of whatever someone improvises on the phone. The templates and a printed copy of the response plan live offline, because a plan stored on the encrypted file server is about as useful as a fire extinguisher locked inside the burning room (CISA et al., 2023, p. 6).

If that fails too, and the loaners or the bank websites aren't there, Finance falls back to paper and the one-owner log, and payroll repeats the last confirmed register. People still get paid.

## 3. Disaster Recovery

### Failover

The rebuild takes longer than the business can wait, and failover is how the company covers that gap. Failover means switching to a standby copy of a system when the main one goes down, the same way a hospital switches to its generator when the power drops. Set up a warm standby in the cloud for the systems the business can't run without: identity, the Finance application and its database, payroll, and email. A warm site is NIST's middle option. A fully mirrored site is the most expensive choice but gives virtually 100 percent availability, while a cold site is cheap and slow to bring up (Swanson et al., 2010, p. 22). Warm is partly built and kept current, so it comes up in hours instead of weeks.

The benefit is time. With the critical systems running on the standby within the four-hour RTO, payroll and payments keep moving while the IRT takes the time eradication needs, because rushed eradication is how you get reinfected. Toner (2018) makes the point that backed-up data with no recovery environment is almost the same as not backing it up at all. Failover is the recovery environment.

Here's the honest part leadership needs to hear before signing anything. Replication, the constant copying that keeps the standby current, is a photocopier. Feed it a ransom note and you get two ransom notes. Corruption on the main system can flow right through to the standby, which is why high-availability systems can't replace a solid backup strategy (Swanson et al., 2010, p. 48). So, the design needs three guardrails:

- **Point-in-time recovery.** The replication keeps a journal of recovery points going back at least 90 days, matching backup retention, so we can fail over to a moment before the infection instead of to a mirror of the damage. The IRT picks that moment from the forensic timeline, the earliest sign of the attacker rather than the moment the ransom note showed up, and nobody fails over until that point passes the clean-point gate below.
- **A separate identity.** The standby doesn't trust the company's logins or share its administrator accounts. NIST says an alternate site belongs in an area unlikely to be hit by the same hazard as the primary site (Swanson et al., 2010, p. 22). For ransomware, the hazard isn't geography. It's credentials. A standby three states away that accepts the same stolen domain administrator password, the master key to the whole company network, is next door as far as the attacker is concerned.
- **A clean-point gate.** Nobody fails over until the IRT names a recovery point it has verified is clean.

**People.** Failover has a named owner and a backup owner. The IRT lead confirms the clean point, and the IT director, or whoever leadership names, makes the call. The people running it practice without the plan in front of them, because the plan may not be available in the first hours of a disruption (Swanson et al., 2010, p. 28). That includes the IT person who gets paged at 2 a.m. on a holiday weekend, because that's when these things like to happen. Finance users get a one-page card on how to reach the standby and what will look different when they get there.

**Process.** The runbook, the step-by-step script for the switch, spells out what triggers a failover, the clean-point check, the same restore order as remediation, how users get redirected, and how we switch back to the rebuilt main system without losing the work done on the standby. Change management keeps the standby matched to production, so it doesn't drift into a museum exhibit of last year's network. Failover gets tested and timed twice a year, and for high-impact systems, NIST calls for a full-scale exercise that actually fails over to the alternate site (Swanson et al., 2010, p. 30).

**Technology.** Replication software with a journal of recovery points, standby computing and storage in a cloud region, a network connection that can be cut from production instantly, and separate administrator accounts protected with MFA. It's real money, and it's still a lot cheaper than Finance doing payroll on calculators for two weeks.

If the investigation shows the attacker ever held domain administrator rights, we confirm no production passwords were used against the standby before anyone relies on it. If that fails too, and the standby got encrypted along with everything else, the journal has an earlier point. If every point is dirty, we restore from the immutable copy in the backup plan.

### Update the Backup Strategy

Every part of this playbook leans on the backups. The starting point here is a single monthly copy stored on the same network as the attacker. CIS calls for automated backups weekly or more often, depending on how sensitive the data is (CIS, 2024, Safeguard 11.2). Monthly doesn't meet that floor, and Finance data changes every business day.

Now say the encryption hits on day 29 of the backup cycle, in the last week of the quarter. The local backup was reachable with a domain administrator account the attacker already stole, so it's encrypted too. Then the company didn't lose a day. It lost two months, and maybe for good. The options are a decryptor that may not exist, a ransom that may not work, or two months of payroll history, receivables, vendor balances, and audit trail rebuilt by hand from bank statements and email. The company can't prove who owes it money or what it owes. It can't answer its auditors, its regulators, or its customers, and it may not even be able to say for sure what it lost. That's the chain the updated backup strategy is built to break.

The updated backup strategy follows the **3-2-1-1-0** approach: three copies of the data, on two kinds of storage, one copy off site, one copy that's offline or immutable, and zero errors when we test a restore. Immutable means locked. Once it's written, nobody can change or delete it until its date comes up, not an administrator, and not an attacker holding an administrator's password. Here is what that takes:

- **A schedule that comes from the RPO.** Table 3 sets the targets, and the backup jobs get built to meet them, not the other way around. Hourly snapshots, quick saved versions of the Finance shared folders during business hours, handle the "one file got corrupted" problem without touching the bigger backups. User folders move to cloud storage with version history, and *Microsoft's Restore your OneDrive* feature can roll a whole library back to any point in the last 30 days (Microsoft, n.d.). Sync is not backup. Sync will faithfully copy encrypted files too. Version history is what saves you.
- **Two copies nothing on our network can touch.** One is in the cloud with object lock in compliance mode, like *Amazon S3 Object Lock*. Object lock is the setting that makes storage immutable, and compliance mode means nobody can unlock it early, so the copy can't be changed or deleted before its retention date, even by an administrator. The other is a rotated offline copy that stays unplugged between backups (CIS, 2024, Safeguard 11.4). Immutable storage has its limits. It doesn't meet some regulatory requirements and can get expensive if it's set up wrong (CISA et al., 2023, p. 6).
- **Retention that outlasts the attacker, and protection to match.** Restore points are kept at least 90 days, so an attacker who sat quietly for five weeks can't contaminate every copy. The backup server comes off the company domain and gets its own administrator accounts with MFA, because recovery data gets the same protection as the data it protects (CIS, 2024, Safeguard 11.3). One stolen account can't be allowed to delete the safety net.
- **Backups of what rebuilds the network, not just the data.** Most backup jobs grab servers and file shares. Switches and firewalls keep their settings, including the organization's segmentation rules, inside the box. Unless someone builds a job for them, the backup protects everything except the rules that keep departments apart. A replacement switch is a purchase order, but the configuration is the one part nobody can buy. A tool like *Oxidized* logs into every network device each night, copies its current settings, and saves them to a Git repository, a version history that records every change, so git log shows who changed which rule and when (CIS, 2024, Safeguard 4.2). That also makes it a lot harder for the segmentation to quietly disappear. Golden images (CISA et al., 2023, p. 5), the network diagram, and the response plan go with it, with offline and printed copies (CISA et al., 2023, pp. 6, 16).
- **Restores land in quarantine.** Restored data goes to an isolated location and gets scanned for this incident's fingerprints before it touches production (Nelson et al., 2025, p. 34). A backup that silently carries the dropper is worse than none, because you trust it.

**People.** Backup administration becomes its own job with its own login, so the account that can delete backups is never the one that reads email. Destructive changes, like shortening how long backups are kept, deleting a backup set, or turning off object lock, need a second person to approve them. Department heads sign off on their RPO in writing and check test restores of their own data. I've been the person in charge of testing backups and restores, and the most important lesson from that job is that a restore procedure only one person can run is a single point of failure that takes vacations.

**Process.** A real backup policy spells out frequency, scope, storage location, media rotation, and how data gets off site (Swanson et al., 2010, p. 21). The organization's initial policy says "monthly, on site." That's the whole policy. The new one sets an RPO for each kind of data, puts golden images and device configurations in scope, keeps any new system from going live outside the backup plan, and pages whoever is on call when a backup job fails. Then there's the timed restore race every quarter, because CIS calls for testing recovery on a sample of systems quarterly or more often (CIS, 2024, Safeguard 11.5). Two-person teams race to restore a randomly chosen Finance folder from the immutable copy into the recovery network, scan it, and get the owner's sign-off, with the stopwatch running the whole time. Winners get bragging rights and lunch. If the restore takes 30 hours against a 24-hour RTO, the stopwatch just told us the RTO is decorative, and that becomes a finding with an owner and a due date.

**Technology.** Backup software with immutability and encryption, cloud storage with object lock, rotated offline media, file servers that take snapshots, and alerts when something starts deleting backups in bulk. This costs more than a monthly local job. It costs a lot less than two months of financial records nobody can get back.

**Table 3**

*Recovery Targets and Testing Schedule*

| **Item** | **Target** | **How it is tested** | **How often** |
|----|----|----|----|
| Identity, email, Finance application, payroll | RTO 4 hours; RPO 15 minutes for replicated databases | Timed failover to the warm standby | Twice a year |
| File shares | RTO 24 hours; RPO 1 hour (business-hours snapshots), 24 hours (nightly backup) | Timed restore race from the immutable copy | Quarterly |
| Single workstation | Back to work on a loaner in 1 hour; RPO minutes for synced folders | Random user restore and loaner handoff | Quarterly |
| Host isolation | Infected host isolated within 15 minutes of the alert | EDR containment drill | Quarterly |
| Segmentation | Every cross-department connection attempt not on the approved list fails | Connection tests from each VLAN | Quarterly |
| Decision speed | Ransom, restore source, and shutdown decisions made within 4 hours | Curveball tabletop, scored on time to decision | Quarterly; after every real incident |
| Full recovery | Finance operating on restored systems within the RTOs | Functional exercise, scored on time to recover | Yearly |
| Awareness | Plug-in rate falls every quarter; drives reach IT within one day | USB drop game | Quarterly |
| Training and challenges | Staff spot and report phishing and suspicious drives without being reminded | Random phishing tests, surprise challenges, and refreshers built from real incidents | Continuous; after every real incident |
| Plan currency | Contact lists, diagram, and runbooks current, with contact lists reviewed more often than the rest of the plan (Swanson et al., 2010, p. 31) | Document review | Contact lists quarterly; full plan yearly |

If that fails too, and the cloud copy and the offline copy are both gone, the golden images, the saved configurations, and the printed plan still rebuild the environment, and Finance rebuilds the data from bank statements and paper. It's slow and miserable, but it's possible, which is more than the current plan can say.

## 4. Post-Recovery Improvement Plan

The **first 30 days** after recovery go to the urgent fixes: real segmentation, MFA on remote and administrator access, removable media controls, and an off-domain backup server with an immutable copy. **Days 31 to 60** stand up the warm standby and run the first restore race. **Days 61 to 90** bring the first curveball tabletop, the first USB drop, and a full plan review with the findings folded back in. Then it repeats, because a plan nobody updates starts aging the day it's approved.

Whole doesn't mean back to the way it was, because the way it was got us here. It means the clerk reports the next strange screen in the first five minutes, because she knows she won't be the villain. It means payroll runs no matter what, and leadership finishes the security projects it approves. Every recovery step in this playbook comes paired with a backup change, a written policy, and a training piece, because a backup nobody tests, a policy nobody follows, and training nobody remembers all fail the same way. And every section answers the question nobody likes to ask: what happens if that fails too? The last answer is always the same. Finance rebuilds from bank statements and paper, and everyone knows it going in. The next ransom note is coming. The only part we control is whether it turns out to be a nuisance or a negotiation.

## References

Center for Internet Security. (2024). *CIS Critical Security Controls* (Version 8.1). https://www.cisecurity.org/controls

Cybersecurity and Infrastructure Security Agency, Multi-State Information Sharing and Analysis Center, National Security Agency, & Federal Bureau of Investigation. (2023). *\#StopRansomware guide*. https://www.cisa.gov/resources-tools/resources/stopransomware-guide

Johansen, G. (2020). *Digital forensics and incident response: Incident response techniques and procedures to respond to modern cyber threats* (2nd ed.). Packt Publishing.

Microsoft. (n.d.). *Restore your OneDrive*. Microsoft Support. https://support.microsoft.com/en-us/office/restore-your-onedrive-fa231298-759d-41cf-bcd0-25ac53eb8a15

Nelson, A., Rekhi, S., Souppaya, M., & Scarfone, K. (2025). *Incident response recommendations and considerations for cybersecurity risk management: A CSF 2.0 community profile* (NIST Special Publication 800-61r3). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-61r3

No More Ransom. (n.d.). *The No More Ransom project*. https://www.nomoreransom.org/en/index.html

Swanson, M., Bowen, P., Phillips, A. W., Gallup, D., & Lynes, D. (2010). *Contingency planning guide for federal information systems* (NIST Special Publication 800-34 Rev. 1). National Institute of Standards and Technology. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf

Toner, E. (2018, October 18). *Planning to failover*. GovLoop. https://www.govloop.com/community/blog/planning-to-failover/
