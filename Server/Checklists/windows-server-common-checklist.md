# Windows Server — shared four-hour tracker

Use with the [shared guide](../windows-server.md) **and exactly one** role guide/tracker: [Standalone](windows-server-standalone-checklist.md), [Member](windows-server-member-checklist.md), or [DC](windows-server-dc-checklist.md). Follow the role guide's integrated route; these are **63 reference cards**, including conditional roles, not 63 mandatory tasks before starting the role guide.

**Image:** __________ **Version/build:** __________ **Core/Desktop:** __________
**Server type / DomainRole:** __________ **Start time/score:** __________
**Approved admin / recovery path:** __________ **Backup folder:** __________
**Required roles / client tests:** ________________________________________

Mark a card only after its verification passes. For an absent unneeded role, write **N/A + reason**; for a required but failing or untestable item, write **unresolved + reason**. Record actual score movement; an unchanged score is not a service test. Never put passwords in this tracker.

## One combined four-hour session

| Elapsed | Work | Status / remaining issue |
|---|---|---|
| 0:00–0:10 | S001–S005 preparation and role selection | ____ |
| 0:10–0:50 | Role accounts/privileges; start S031–S032 updates | ____ |
| 0:50–1:30 | Role passwords/lockout/audit/rights; S021 UAC | ____ |
| 1:30–1:55 | S027–S030 protection; S059–S065 prohibited items/browser | ____ |
| 1:55–2:40 | Only required IIS/FTP/DNS/DHCP/SMB modules; DC health in DC guide | ____ |
| 2:40–3:05 | S033–S036 firewall/remote access; relevant S091 | ____ |
| 3:05–3:30 | Targeted services/persistence/logging and explicit remaining findings | ____ |
| **3:30–4:00** | **S092: stop optional work; necessary restart, fresh logins, real client tests and recovery** | ____ |

## Shared cards — exact instructions at every link

Each line has space for **V = verification evidence / N/A reason / blocker**, plus **Δ = observed score change**. Keep a separate short log of the exact old value and change for recovery.

### Preparation

- [ ] **S001** — [Read README and preserve needed evidence](../windows-server.md#s001) **V:** ____ **Δ:** ____
- [ ] **S002** — [Identify version, installation type and server role](../windows-server.md#s002) **V:** ____ **Δ:** ____
- [ ] **S003** — [Keep a working administrator and console](../windows-server.md#s003) **V:** ____ **Δ:** ____
- [ ] **S004** — [Save protected, non-overwriting backups](../windows-server.md#s004) **V:** ____ **Δ:** ____
- [ ] **S005** — [Record required roles and working client tests](../windows-server.md#s005) **V:** ____ **Δ:** ____

### UAC, protection and updates

- [ ] **S021** — [Enable UAC and secure elevation](../windows-server.md#s021) **V:** ____ **Δ:** ____
- [ ] **S027** — [Confirm the intended antivirus is active](../windows-server.md#s027) **V:** ____ **Δ:** ____
- [ ] **S028** — [Enable Defender real-time, cloud and unwanted-app protection](../windows-server.md#s028) **V:** ____ **Δ:** ____
- [ ] **S029** — [Remove an unauthorized Defender exclusion](../windows-server.md#s029) **V:** ____ **Δ:** ____
- [ ] **S030** — [Update definitions and finish a quick scan](../windows-server.md#s030) **V:** ____ **Δ:** ____
- [ ] **S031** — [Start trusted Windows security updates early](../windows-server.md#s031) **V:** ____ **Δ:** ____
- [ ] **S032** — [Keep automatic updates configured](../windows-server.md#s032) **V:** ____ **Δ:** ____

### Firewall and remote access

- [ ] **S033** — [Enable all firewall profiles without losing required traffic](../windows-server.md#s033) **V:** ____ **Δ:** ____
- [ ] **S034** — [Remove one unauthorized firewall exposure](../windows-server.md#s034) **V:** ____ **Δ:** ____
- [ ] **S035** — [Set RDP access and require NLA when RDP is needed](../windows-server.md#s035) **V:** ____ **Δ:** ____
- [ ] **S036** — [Secure WinRM without breaking required management](../windows-server.md#s036) **V:** ____ **Δ:** ____

### Services and features

- [ ] **S037** — [Identify a service before changing it](../windows-server.md#s037) **V:** ____ **Δ:** ____
- [ ] **S038** — [Stop and disable one confirmed unauthorized service](../windows-server.md#s038) **V:** ____ **Δ:** ____
- [ ] **S039** — [Decide whether printing is needed; protect driver installation](../windows-server.md#s039) **V:** ____ **Δ:** ____
- [ ] **S040** — [Match installed roles/features to the README](../windows-server.md#s040) **V:** ____ **Δ:** ____
- [ ] **S041** — [Remove only a prohibited feature after a preview](../windows-server.md#s041) **V:** ____ **Δ:** ____

### Required IIS / FTP

- [ ] **S042** — [Keep the right website, binding and authentication](../windows-server.md#s042) **V:** ____ **Δ:** ____
- [ ] **S043** — [Disable unwanted directory listings and WebDAV](../windows-server.md#s043) **V:** ____ **Δ:** ____
- [ ] **S044** — [Set a suitable app-pool identity and folder permissions](../windows-server.md#s044) **V:** ____ **Δ:** ____
- [ ] **S045** — [Enable useful IIS logs and inspect web content](../windows-server.md#s045) **V:** ____ **Δ:** ____
- [ ] **S046** — [Secure required FTP and test its data connection](../windows-server.md#s046) **V:** ____ **Δ:** ____

### Required DNS / DHCP

- [ ] **S047** — [Correct DNS records/forwarders without breaking AD DNS](../windows-server.md#s047) **V:** ____ **Δ:** ____
- [ ] **S048** — [Restrict conventional DNS zone transfers](../windows-server.md#s048) **V:** ____ **Δ:** ____
- [ ] **S049** — [Set the correct dynamic-update mode for this zone type](../windows-server.md#s049) **V:** ____ **Δ:** ____
- [ ] **S050** — [Correct DHCP scope options and preserve reservations](../windows-server.md#s050) **V:** ____ **Δ:** ____
- [ ] **S051** — [Check DHCP authorization only in an AD environment](../windows-server.md#s051) **V:** ____ **Δ:** ____

### Required SMB / file sharing

- [ ] **S054** — [Keep required shares and reject unintended guest access](../windows-server.md#s054) **V:** ____ **Δ:** ____
- [ ] **S055** — [Give each share only its required users and access](../windows-server.md#s055) **V:** ____ **Δ:** ____
- [ ] **S056** — [Correct NTFS permissions on the actual share folder](../windows-server.md#s056) **V:** ____ **Δ:** ____
- [ ] **S057** — [Require SMB signing in the required direction](../windows-server.md#s057) **V:** ____ **Δ:** ____
- [ ] **S058** — [Disable SMB1 while retaining SMB2/3](../windows-server.md#s058) **V:** ____ **Δ:** ____

### Prohibited software and media

- [ ] **S059** — [Uninstall a prohibited application](../windows-server.md#s059) **V:** ____ **Δ:** ____
- [ ] **S060** — [Remove games/launchers without deleting system components](../windows-server.md#s060) **V:** ____ **Δ:** ____
- [ ] **S061** — [Find and remove prohibited audio](../windows-server.md#s061) **V:** ____ **Δ:** ____
- [ ] **S062** — [Find and remove prohibited video or media archives](../windows-server.md#s062) **V:** ____ **Δ:** ____
- [ ] **S063** — [Identify prohibited portable tools and archives](../windows-server.md#s063) **V:** ____ **Δ:** ____
- [ ] **S064** — [Remove unauthorized torrent or remote-control software](../windows-server.md#s064) **V:** ____ **Δ:** ____
- [ ] **S065** — [Fix browser policies, extensions and protection](../windows-server.md#s065) **V:** ____ **Δ:** ____

### Targeted persistence and listeners

- [ ] **S066** — [Remove one unauthorized startup entry](../windows-server.md#s066) **V:** ____ **Δ:** ____
- [ ] **S067** — [Disable a confirmed planted scheduled task](../windows-server.md#s067) **V:** ____ **Δ:** ____
- [ ] **S068** — [Fix an unsafe service binary or replaceable path](../windows-server.md#s068) **V:** ____ **Δ:** ____
- [ ] **S069** — [Inspect WMI persistence; delete only an exact confirmed binding](../windows-server.md#s069) **V:** ____ **Δ:** ____
- [ ] **S070** — [Remove an unauthorized accessibility debugger redirect](../windows-server.md#s070) **V:** ____ **Δ:** ____
- [ ] **S071** — [Remove an unauthorized hosts-file redirect](../windows-server.md#s071) **V:** ____ **Δ:** ____
- [ ] **S072** — [Map an unexpected listener to its real owner](../windows-server.md#s072) **V:** ____ **Δ:** ____

### Logging and compatible desktop/network controls

- [ ] **S073** — [Enable PowerShell logging and confirm new events](../windows-server.md#s073) **V:** ____ **Δ:** ____
- [ ] **S074** — [Give event logs useful capacity without stopping new events](../windows-server.md#s074) **V:** ____ **Δ:** ____
- [ ] **S075** — [Disable LLMNR after confirming proper DNS works](../windows-server.md#s075) **V:** ____ **Δ:** ____
- [ ] **S076** — [Disable NetBIOS only on a compatible interface](../windows-server.md#s076) **V:** ____ **Δ:** ____
- [ ] **S077** — [Turn off AutoPlay and automatic AutoRun commands](../windows-server.md#s077) **V:** ____ **Δ:** ____
- [ ] **S078** — [Lock an idle interactive session](../windows-server.md#s078) **V:** ____ **Δ:** ____
- [ ] **S079** — [Enable browser protection appropriate to the version](../windows-server.md#s079) **V:** ____ **Δ:** ____
- [ ] **S080** — [Restrict only the removable-storage access actually prohibited](../windows-server.md#s080) **V:** ____ **Δ:** ____

### Dependencies, certificates, protocols and final check

- [ ] **S088** — [Recheck application dependencies before removing a role](../windows-server.md#s088) **V:** ____ **Δ:** ____
- [ ] **S089** — [Correct the service certificate and its private-key access](../windows-server.md#s089) **V:** ____ **Δ:** ____
- [ ] **S090** — [Disable a legacy TLS protocol only after client compatibility is known](../windows-server.md#s090) **V:** ____ **Δ:** ____
- [ ] **S091** — [Apply the same firewall intent to IPv6](../windows-server.md#s091) **V:** ____ **Δ:** ____
- [ ] **S092** — [Final thirty minutes: fresh sessions, actual work and recovery](../windows-server.md#s092) **V:** ____ **Δ:** ____

## Final transaction record

| Actual test | Tested identity / client | Result after last change or restart |
|---|---|---|
| Fresh approved admin login and elevation | ____ | ____ |
| Approved ordinary-user required access | ____ | ____ |
| Member/DC DNS, time, domain authentication and applicable health | ____ | ____ |
| Every required website / FTP / SMB transaction | ____ | ____ |
| Required DNS answers / DHCP lease options | ____ | ____ |
| Fresh RDP / WinRM session from approved client | ____ | ____ |
| Antivirus / update / firewall / logging state | ____ | ____ |

**Restart needed / completed / still pending:** __________________________
**Exact remaining failures and recovery attempted:** _____________________
**Final score/time:** __________ **Official finish/submission complete if required:** __________
