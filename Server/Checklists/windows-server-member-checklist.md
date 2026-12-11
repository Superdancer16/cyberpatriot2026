# Domain Member Server — complete four-hour tracker

Use with the [complete member-server guide](../windows-server-member.md#member-four-hour-route). This is the single tracker for **all 77 member tasks**, including preparation, updates, accounts, policy, protection, installed roles, firewall and final verification. Mark an optional card N/A when its feature is absent/unneeded; do not perform every optional change to fill boxes.

**Image / release / build:** ____________________ **Computer / domain:** ____________________

**Role:** ProductType **3** · DomainRole **3** · PartOfDomain **True**

**Start time / score:** ____________________ **3:30 verification start:** ____________________ **4:00 deadline:** ____________________

**Approved local recovery administrator / console test:** ____________________ **Protected backup path:** ____________________

**README users/admins, protected credentials and required roles:** ____________________

**Legend:** 🟦 CHECK → 🟨 FIX only a mismatch → 🟩 VERIFY the actual setting and required task → ↩️ UNDO / RECOVERY for a failed change. Tick a task only after verification; write **OK/no change**, **fixed**, **N/A + reason**, or **blocked + exact error**. Record passwords nowhere on this sheet. Δ is the observed score change, not a promised point value.

The first ten minutes include initial README/role identification already completed. Follow this guide's timed sequence; every task link below stays in the member guide.

## 0:00–0:10 — Preparation and recovery

Complete these three cards before the member diagnostic setup; S004 initializes `$CPBackup`. Preserve existing question evidence before removals.

- [ ] **S003** — [Keep a working administrator and console](../windows-server-member.md#s003). **Status / evidence / time / Δ:** ____________________
- [ ] **S004** — [Save protected, non-overwriting backups](../windows-server-member.md#s004). **Status / evidence / time / Δ:** ____________________
- [ ] **S005** — [Record required roles and working client tests](../windows-server-member.md#s005). **Status / evidence / time / Δ:** ____________________

## 0:10–0:50 — Updates, domain health and local access

- [ ] **S031** — [Start trusted Windows security updates early](../windows-server-member.md#s031). **Status / evidence / time / Δ:** ____________________
- [ ] **MB001** — [Verify domain membership and test the secure channel](../windows-server-member.md#mb001). **Status / evidence / time / Δ:** ____________________
- [ ] **MB002** — [Use the correct internal AD DNS servers](../windows-server-member.md#mb002). **Status / evidence / time / Δ:** ____________________
- [ ] **MB005** — [Keep member-server time on the domain hierarchy](../windows-server-member.md#mb005). **Status / evidence / time / Δ:** ____________________
- [ ] **MB003** — [Find the winning GPO before correcting a managed setting](../windows-server-member.md#mb003). **Status / evidence / time / Δ:** ____________________
- [ ] **S032** — [Keep automatic updates configured](../windows-server-member.md#s032). **Status / evidence / time / Δ:** ____________________
- [ ] **S006** — [Inventory local users without confusing them with AD users](../windows-server-member.md#s006). **Status / evidence / time / Δ:** ____________________
- [ ] **S007** — [Disable one confirmed unauthorized local user](../windows-server-member.md#s007). **Status / evidence / time / Δ:** ____________________
- [ ] **MB004** — [Check domain groups that grant local administrator access](../windows-server-member.md#mb004). **Status / evidence / time / Δ:** ____________________
- [ ] **S008** — [Correct local Administrators membership](../windows-server-member.md#s008). **Status / evidence / time / Δ:** ____________________
- [ ] **S009** — [Review Remote Desktop Users and Backup Operators](../windows-server-member.md#s009). **Status / evidence / time / Δ:** ____________________
- [ ] **S010** — [Identify renamed Guest and Administrator by SID](../windows-server-member.md#s010). **Status / evidence / time / Δ:** ____________________

## 0:50–1:30 — Effective policy, passwords and auditing

Actual requirements take priority. Worked example: **14 / 24 / 90 days / 1 day / complexity on / reversible off**, lockout **10 attempts / 15 minutes / 15 minutes**. Keep stronger compatible settings.

- [ ] **S016** — [Local password policy: exact GUI path and values](../windows-server-member.md#s016). **Status / evidence / time / Δ:** ____________________
- [ ] **S020** — [Change only the required account passwords, using a masked prompt](../windows-server-member.md#s020). **Status / evidence / time / Δ:** ____________________
- [ ] **S019** — [Local lockout policy: keep threshold, duration, and reset consistent](../windows-server-member.md#s019). **Status / evidence / time / Δ:** ____________________
- [ ] **S022** — [Enable useful advanced auditing and prove an event appears](../windows-server-member.md#s022). **Status / evidence / time / Δ:** ____________________
- [ ] **S024** — [Correct User Rights Assignment without breaking logons or services](../windows-server-member.md#s024). **Status / evidence / time / Δ:** ____________________
- [ ] **S025** — [Set useful security options and verify their owner](../windows-server-member.md#s025). **Status / evidence / time / Δ:** ____________________
- [ ] **S021** — [Enable UAC and secure elevation](../windows-server-member.md#s021). **Status / evidence / time / Δ:** ____________________

## 1:30–1:55 — Protection and prohibited software/files

- [ ] **S027** — [Confirm the intended antivirus is active](../windows-server-member.md#s027). **Status / evidence / time / Δ:** ____________________
- [ ] **S028** — [Enable Defender real-time, cloud and unwanted-app protection](../windows-server-member.md#s028). **Status / evidence / time / Δ:** ____________________
- [ ] **S029** — [Remove an unauthorized Defender exclusion](../windows-server-member.md#s029). **Status / evidence / time / Δ:** ____________________
- [ ] **S030** — [Update definitions and finish a quick scan](../windows-server-member.md#s030). **Status / evidence / time / Δ:** ____________________
- [ ] **S059** — [Uninstall a prohibited application](../windows-server-member.md#s059). **Status / evidence / time / Δ:** ____________________
- [ ] **S060** — [Remove games/launchers without deleting system components](../windows-server-member.md#s060). **Status / evidence / time / Δ:** ____________________
- [ ] **S061** — [Find and remove prohibited audio](../windows-server-member.md#s061). **Status / evidence / time / Δ:** ____________________
- [ ] **S062** — [Find and remove prohibited video or media archives](../windows-server-member.md#s062). **Status / evidence / time / Δ:** ____________________
- [ ] **S063** — [Identify prohibited portable tools and archives](../windows-server-member.md#s063). **Status / evidence / time / Δ:** ____________________
- [ ] **S064** — [Remove unauthorized torrent or remote-control software](../windows-server-member.md#s064). **Status / evidence / time / Δ:** ____________________
- [ ] **S065** — [Fix browser policies, extensions and protection](../windows-server-member.md#s065). **Status / evidence / time / Δ:** ____________________

## 1:55–2:40 — Required services, shares and installed roles

Use the [installed-role selector](../windows-server-member.md#member-role-modules). Mark absent/unneeded roles N/A. Preserve domain/service identities and record a real ordinary-client transaction for each required role.

- [ ] **S037** — [Identify a service before changing it](../windows-server-member.md#s037). **Status / evidence / time / Δ:** ____________________
- [ ] **S038** — [Stop and disable one confirmed unauthorized service](../windows-server-member.md#s038). **Status / evidence / time / Δ:** ____________________
- [ ] **S039** — [Decide whether printing is needed; protect driver installation](../windows-server-member.md#s039). **Status / evidence / time / Δ:** ____________________
- [ ] **S040** — [Match installed roles/features to the README](../windows-server-member.md#s040). **Status / evidence / time / Δ:** ____________________
- [ ] **S041** — [Remove only a prohibited feature after a preview](../windows-server-member.md#s041). **Status / evidence / time / Δ:** ____________________
- [ ] **S042** — [Keep the right website, binding and authentication](../windows-server-member.md#s042). **Status / evidence / time / Δ:** ____________________
- [ ] **S043** — [Disable unwanted directory listings and WebDAV](../windows-server-member.md#s043). **Status / evidence / time / Δ:** ____________________
- [ ] **S044** — [Set a suitable app-pool identity and folder permissions](../windows-server-member.md#s044). **Status / evidence / time / Δ:** ____________________
- [ ] **S045** — [Enable useful IIS logs and inspect web content](../windows-server-member.md#s045). **Status / evidence / time / Δ:** ____________________
- [ ] **S046** — [Secure required FTP and test its data connection](../windows-server-member.md#s046). **Status / evidence / time / Δ:** ____________________
- [ ] **S047** — [Correct DNS records/forwarders without breaking AD DNS](../windows-server-member.md#s047). **Status / evidence / time / Δ:** ____________________
- [ ] **S048** — [Restrict conventional DNS zone transfers](../windows-server-member.md#s048). **Status / evidence / time / Δ:** ____________________
- [ ] **S049** — [Set the correct dynamic-update mode for this zone type](../windows-server-member.md#s049). **Status / evidence / time / Δ:** ____________________
- [ ] **S050** — [Correct DHCP scope options and preserve reservations](../windows-server-member.md#s050). **Status / evidence / time / Δ:** ____________________
- [ ] **S051** — [Check DHCP authorization only in an AD environment](../windows-server-member.md#s051). **Status / evidence / time / Δ:** ____________________
- [ ] **S054** — [Keep required shares and reject unintended guest access](../windows-server-member.md#s054). **Status / evidence / time / Δ:** ____________________
- [ ] **S055** — [Give each share only its required users and access](../windows-server-member.md#s055). **Status / evidence / time / Δ:** ____________________
- [ ] **S056** — [Correct NTFS permissions on the actual share folder](../windows-server-member.md#s056). **Status / evidence / time / Δ:** ____________________
- [ ] **S057** — [Require SMB signing in the required direction](../windows-server-member.md#s057). **Status / evidence / time / Δ:** ____________________
- [ ] **S058** — [Disable SMB1 while retaining SMB2/3](../windows-server-member.md#s058). **Status / evidence / time / Δ:** ____________________
- [ ] **S088** — [Recheck application dependencies before removing a role](../windows-server-member.md#s088). **Status / evidence / time / Δ:** ____________________
- [ ] **S089** — [Correct the service certificate and its private-key access](../windows-server-member.md#s089). **Status / evidence / time / Δ:** ____________________
- [ ] **S090** — [Disable a legacy TLS protocol only after client compatibility is known](../windows-server-member.md#s090). **Status / evidence / time / Δ:** ____________________

## 2:40–3:05 — Firewall and approved remote access

- [ ] **S033** — [Enable all firewall profiles without losing required traffic](../windows-server-member.md#s033). **Status / evidence / time / Δ:** ____________________
- [ ] **S034** — [Remove one unauthorized firewall exposure](../windows-server-member.md#s034). **Status / evidence / time / Δ:** ____________________
- [ ] **S035** — [Set RDP access and require NLA when RDP is needed](../windows-server-member.md#s035). **Status / evidence / time / Δ:** ____________________
- [ ] **S036** — [Secure WinRM without breaking required management](../windows-server-member.md#s036). **Status / evidence / time / Δ:** ____________________
- [ ] **S091** — [Apply the same firewall intent to IPv6](../windows-server-member.md#s091). **Status / evidence / time / Δ:** ____________________

## 3:05–3:30 — Targeted persistence, logging and session settings

- [ ] **S066** — [Remove one unauthorized startup entry](../windows-server-member.md#s066). **Status / evidence / time / Δ:** ____________________
- [ ] **S067** — [Disable a confirmed planted scheduled task](../windows-server-member.md#s067). **Status / evidence / time / Δ:** ____________________
- [ ] **S068** — [Fix an unsafe service binary or replaceable path](../windows-server-member.md#s068). **Status / evidence / time / Δ:** ____________________
- [ ] **S069** — [Inspect WMI persistence; delete only an exact confirmed binding](../windows-server-member.md#s069). **Status / evidence / time / Δ:** ____________________
- [ ] **S070** — [Remove an unauthorized accessibility debugger redirect](../windows-server-member.md#s070). **Status / evidence / time / Δ:** ____________________
- [ ] **S071** — [Remove an unauthorized hosts-file redirect](../windows-server-member.md#s071). **Status / evidence / time / Δ:** ____________________
- [ ] **S072** — [Map an unexpected listener to its real owner](../windows-server-member.md#s072). **Status / evidence / time / Δ:** ____________________
- [ ] **S073** — [Enable PowerShell logging and confirm new events](../windows-server-member.md#s073). **Status / evidence / time / Δ:** ____________________
- [ ] **S074** — [Give event logs useful capacity without stopping new events](../windows-server-member.md#s074). **Status / evidence / time / Δ:** ____________________
- [ ] **S075** — [Disable LLMNR after confirming proper DNS works](../windows-server-member.md#s075). **Status / evidence / time / Δ:** ____________________
- [ ] **S076** — [Disable NetBIOS only on a compatible interface](../windows-server-member.md#s076). **Status / evidence / time / Δ:** ____________________
- [ ] **S077** — [Turn off AutoPlay and automatic AutoRun commands](../windows-server-member.md#s077). **Status / evidence / time / Δ:** ____________________
- [ ] **S078** — [Lock an idle interactive session](../windows-server-member.md#s078). **Status / evidence / time / Δ:** ____________________
- [ ] **S079** — [Enable browser protection appropriate to the version](../windows-server-member.md#s079). **Status / evidence / time / Δ:** ____________________
- [ ] **S080** — [Restrict only the removable-storage access actually prohibited](../windows-server-member.md#s080). **Status / evidence / time / Δ:** ____________________

## 3:30–4:00 — Final verification and recovery

Stop new optional hardening. Allow time for any required reboot, post-restart tests, actual idle timeout, and a targeted recovery.

- [ ] **S092** — [Final thirty minutes: fresh sessions, actual work and recovery](../windows-server-member.md#s092). **Status / evidence / time / Δ:** ____________________

## Final member evidence

Complete the [member health pass](../windows-server-member.md#member-final) and use the [recovery table](../windows-server-member.md#member-recovery) for a failed transaction.

| Required outcome | Actual result / evidence |
| --- | --- |
| Fresh approved local recovery login and administrator elevation | ____________________ |
| Fresh approved domain authentication and intended ordinary-user access | ____________________ |
| Secure channel True; internal DNS and DC locator lookup succeed | ____________________ |
| Domain time configuration/source synchronized | ____________________ |
| Password/lockout values, memberships and winning policies persist | ____________________ |
| Required IIS/FTP/SMB/DNS/DHCP/application transactions | ____________________ |
| New approved RDP/WinRM session, if required | ____________________ |
| Protection, firewall, audit/logging and update results | ____________________ |
| Required restart and actual post-restart idle test | ____________________ |
| Final score / time; blocked tasks and exact errors | ____________________ |

## Change log

Add rows for each meaningful change; keep originals and recovery steps specific.

| Time / task | Exact object or setting | Original value | New value | Verification / score change | Narrow undo / remaining issue |
| --- | --- | --- | --- | --- | --- |
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
