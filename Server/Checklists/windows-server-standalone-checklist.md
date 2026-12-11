# Windows Server standalone / workgroup — complete four-hour checklist

Use the [self-contained standalone guide](../windows-server-standalone.md#four-hour-route). After initial identification, **this one tracker covers all 73 cards**. Mark a task complete only after its verification passes; record **N/A + reason** for an absent unneeded role and **Blocked + exact error** for unfinished work. Optional cards are targeted lookups, not another pass.

**Image / server name:** __________ **Windows Server release / build:** __________

**Role:** `ProductType = 3` · `DomainRole = 2` · `PartOfDomain = False`

**Start time / score:** __________ **3:30 verification begins:** __________ **4:00 deadline:** __________

**Approved local recovery admin / console:** __________ **Protected backup folder:** __________

**Required users / admins / protected-password exceptions:** __________________________________

**Required services / client transactions:** __________________________________________________

**README password/lockout values:** length ____ · history ____ · maximum/minimum age ____ / ____ · complexity ____ · reversible encryption ____ · threshold ____ · duration/reset ____ / ____

**Legend:** 🟦 checked original state · 🟨 fixed only the applicable finding · 🟩 verified actual behavior · ↩️ recorded recovery. **Result / Δ** means actual outcome and observed score change, not assumed points.

## 1 · Preparation and standalone identity — finish by 0:10

The first ten minutes include the README/OS identification already completed in the starting guide. Confirm that result, preserve local administrator access, then create the backup folder before any later card uses `$CPBackup`.

- [ ] **ST001** — [Confirm standalone / workgroup state](../windows-server-standalone.md#st001) **Result / Δ:** ____
- [ ] **S003** — [Keep a working administrator and console](../windows-server-standalone.md#s003) **Result / Δ:** ____
- [ ] **S004** — [Save protected, non-overwriting backups](../windows-server-standalone.md#s004) **Result / Δ:** ____
- [ ] **S005** — [Record required roles and working client tests](../windows-server-standalone.md#s005) **Result / Δ:** ____

## 2 · Start updates and fix local accounts — 0:10–0:50

Start trusted updates, then work on accounts while downloads run. Keep the current administrator console open and use the exact README-approved local names.

- [ ] **S031** — [Start trusted Windows security updates early](../windows-server-standalone.md#s031) **Result / Δ:** ____
- [ ] **S032** — [Keep automatic updates configured](../windows-server-standalone.md#s032) **Result / Δ:** ____
- [ ] **S006** — [Inventory and classify local users](../windows-server-standalone.md#s006) **Result / Δ:** ____
- [ ] **S007** — [Disable a confirmed unauthorized local user](../windows-server-standalone.md#s007) **Result / Δ:** ____
- [ ] **S008** — [Correct local Administrators membership](../windows-server-standalone.md#s008) **Result / Δ:** ____
- [ ] **S009** — [Review Remote Desktop Users and Backup Operators](../windows-server-standalone.md#s009) **Result / Δ:** ____
- [ ] **S010** — [Identify Guest and built-in Administrator by SID](../windows-server-standalone.md#s010) **Result / Δ:** ____

## 3 · Local passwords, policy and auditing — 0:50–1:30

Set the required local policy, change only approved passwords, and prove a fresh login works. The worked values apply only when the README is silent and the existing setting is weaker but compatible.

- [ ] **S016** — [Configure all six local password-policy settings](../windows-server-standalone.md#s016) **Result / Δ:** ____
- [ ] **S020** — [Change only approved local passwords and account flags](../windows-server-standalone.md#s020) **Result / Δ:** ____
- [ ] **S019** — [Configure local account lockout without locking out the team](../windows-server-standalone.md#s019) **Result / Δ:** ____
- [ ] **S021** — [Enable UAC and secure elevation](../windows-server-standalone.md#s021) **Result / Δ:** ____
- [ ] **S022** — [Configure and verify advanced local auditing](../windows-server-standalone.md#s022) **Result / Δ:** ____
- [ ] **S024** — [Remove unauthorized User Rights Assignments](../windows-server-standalone.md#s024) **Result / Δ:** ____
- [ ] **S025** — [Set concrete local Security Options and test authentication](../windows-server-standalone.md#s025) **Result / Δ:** ____

## 4 · Protection and prohibited software — 1:30–1:55

Keep scans running while reviewing the prohibited software/content that is actually present. Preserve required evidence and application data.

- [ ] **S027** — [Confirm the intended antivirus is active](../windows-server-standalone.md#s027) **Result / Δ:** ____
- [ ] **S028** — [Enable Defender real-time, cloud and unwanted-app protection](../windows-server-standalone.md#s028) **Result / Δ:** ____
- [ ] **S029** — [Remove an unauthorized Defender exclusion](../windows-server-standalone.md#s029) **Result / Δ:** ____
- [ ] **S030** — [Update definitions and finish a quick scan](../windows-server-standalone.md#s030) **Result / Δ:** ____
- [ ] **S059** — [Uninstall a prohibited application](../windows-server-standalone.md#s059) **Result / Δ:** ____
- [ ] **S060** — [Remove games/launchers without deleting system components](../windows-server-standalone.md#s060) **Result / Δ:** ____
- [ ] **S061** — [Find and remove prohibited audio](../windows-server-standalone.md#s061) **Result / Δ:** ____
- [ ] **S062** — [Find and remove prohibited video or media archives](../windows-server-standalone.md#s062) **Result / Δ:** ____
- [ ] **S063** — [Identify prohibited portable tools and archives](../windows-server-standalone.md#s063) **Result / Δ:** ____
- [ ] **S064** — [Remove unauthorized torrent or remote-control software](../windows-server-standalone.md#s064) **Result / Δ:** ____
- [ ] **S065** — [Fix browser policies, extensions and protection](../windows-server-standalone.md#s065) **Result / Δ:** ____

## 5 · Services, features and printing — within 1:55–2:40

Sections 5–8 share the same 45-minute required-service window. Use only the installed required roles and specific unauthorized findings; an absent required role remains unresolved.

- [ ] **S037** — [Identify a service before changing it](../windows-server-standalone.md#s037) **Result / Δ:** ____
- [ ] **S040** — [Match installed roles/features to the README](../windows-server-standalone.md#s040) **Result / Δ:** ____
- [ ] **S088** — [Recheck application dependencies before removing a role](../windows-server-standalone.md#s088) **Result / Δ:** ____
- [ ] **S038** — [Stop and disable one confirmed unauthorized service](../windows-server-standalone.md#s038) **Result / Δ:** ____
- [ ] **S041** — [Remove only a prohibited feature after a preview](../windows-server-standalone.md#s041) **Result / Δ:** ____
- [ ] **S039** — [Decide whether printing is needed; protect driver installation](../windows-server-standalone.md#s039) **Result / Δ:** ____

## 6 · Required IIS websites and FTP — within 1:55–2:40

Skip this section only if IIS/FTP is absent and unneeded. Test the actual website or FTP client transaction after each relevant change.

- [ ] **S042** — [Keep the right website, binding and authentication](../windows-server-standalone.md#s042) **Result / Δ:** ____
- [ ] **S043** — [Disable unwanted directory listings and WebDAV](../windows-server-standalone.md#s043) **Result / Δ:** ____
- [ ] **S044** — [Set a suitable app-pool identity and folder permissions](../windows-server-standalone.md#s044) **Result / Δ:** ____
- [ ] **S045** — [Enable useful IIS logs and inspect web content](../windows-server-standalone.md#s045) **Result / Δ:** ____
- [ ] **S046** — [Secure required FTP and test its data connection](../windows-server-standalone.md#s046) **Result / Δ:** ____

## 7 · Required workgroup DNS and DHCP — within 1:55–2:40

Use the actual installed DNS/DHCP roles. A standalone DNS zone is not AD-integrated, and AD DHCP authorization is N/A on a workgroup server.

- [ ] **S047** — [Correct required DNS records and forwarders](../windows-server-standalone.md#s047) **Result / Δ:** ____
- [ ] **S048** — [Restrict conventional DNS zone transfers](../windows-server-standalone.md#s048) **Result / Δ:** ____
- [ ] **S049** — [Set dynamic updates for a workgroup DNS zone](../windows-server-standalone.md#s049) **Result / Δ:** ____
- [ ] **S050** — [Correct DHCP scope options and preserve reservations](../windows-server-standalone.md#s050) **Result / Δ:** ____
- [ ] **S051** — [Mark AD DHCP authorization N/A on this workgroup server](../windows-server-standalone.md#s051) **Result / Δ:** ____

## 8 · Required SMB shares and permissions — within 1:55–2:40

Use local server account names and both share/NTFS permissions. Preserve required authenticated file access and SMB2/3.

- [ ] **S054** — [Keep required shares and reject unintended guest access](../windows-server-standalone.md#s054) **Result / Δ:** ____
- [ ] **S055** — [Give each share only its required users and access](../windows-server-standalone.md#s055) **Result / Δ:** ____
- [ ] **S056** — [Correct NTFS permissions on the actual share folder](../windows-server-standalone.md#s056) **Result / Δ:** ____
- [ ] **S057** — [Require SMB signing in the required direction](../windows-server-standalone.md#s057) **Result / Δ:** ____
- [ ] **S058** — [Disable SMB1 while retaining SMB2/3](../windows-server-standalone.md#s058) **Result / Δ:** ____

## 9 · Firewall, RDP and WinRM — 2:40–3:05

Work from the retained VM console. Test a new approved client connection after changing a rule or authentication setting.

- [ ] **S033** — [Enable all firewall profiles without losing required traffic](../windows-server-standalone.md#s033) **Result / Δ:** ____
- [ ] **S034** — [Remove one unauthorized firewall exposure](../windows-server-standalone.md#s034) **Result / Δ:** ____
- [ ] **S035** — [Set RDP access and require NLA when RDP is needed](../windows-server-standalone.md#s035) **Result / Δ:** ____
- [ ] **S036** — [Secure WinRM without breaking required management](../windows-server-standalone.md#s036) **Result / Δ:** ____
- [ ] **S072** — [Map an unexpected listener to its real owner](../windows-server-standalone.md#s072) **Result / Δ:** ____
- [ ] **S091** — [Apply the same firewall intent to IPv6](../windows-server-standalone.md#s091) **Result / Δ:** ____

## 10 · Targeted persistence and redirects — within 3:05–3:30

Follow concrete findings. Do not spend more than about five minutes on an unclear optional item; record its exact blocker and continue.

- [ ] **S066** — [Remove one unauthorized startup entry](../windows-server-standalone.md#s066) **Result / Δ:** ____
- [ ] **S067** — [Disable a confirmed planted scheduled task](../windows-server-standalone.md#s067) **Result / Δ:** ____
- [ ] **S068** — [Fix an unsafe service binary or replaceable path](../windows-server-standalone.md#s068) **Result / Δ:** ____
- [ ] **S069** — [Inspect WMI persistence; delete only an exact confirmed binding](../windows-server-standalone.md#s069) **Result / Δ:** ____
- [ ] **S070** — [Remove an unauthorized accessibility debugger redirect](../windows-server-standalone.md#s070) **Result / Δ:** ____
- [ ] **S071** — [Remove an unauthorized hosts-file redirect](../windows-server-standalone.md#s071) **Result / Δ:** ____

## 11 · Logging and interactive protections — within 3:05–3:30

Verify new events and the actual affected session. Record any needed restart now so the final window includes recovery time.

- [ ] **S073** — [Enable PowerShell logging and confirm new events](../windows-server-standalone.md#s073) **Result / Δ:** ____
- [ ] **S074** — [Give event logs useful capacity without stopping new events](../windows-server-standalone.md#s074) **Result / Δ:** ____
- [ ] **S077** — [Turn off AutoPlay and automatic AutoRun commands](../windows-server-standalone.md#s077) **Result / Δ:** ____
- [ ] **S078** — [Lock an idle interactive session](../windows-server-standalone.md#s078) **Result / Δ:** ____
- [ ] **S079** — [Enable browser protection appropriate to the version](../windows-server-standalone.md#s079) **Result / Δ:** ____

## 12 · Optional compatibility checks — only for a finding or requirement

Use these within the existing service/targeted-check time, not as another pass. Preserve functioning name resolution, approved storage, certificates and required client protocols. Do not start an untested TLS change near the end.

- [ ] **S075** — [Disable LLMNR after confirming proper DNS works](../windows-server-standalone.md#s075) **Result / Δ:** ____
- [ ] **S076** — [Disable NetBIOS only on a compatible interface](../windows-server-standalone.md#s076) **Result / Δ:** ____
- [ ] **S080** — [Restrict only the removable-storage access actually prohibited](../windows-server-standalone.md#s080) **Result / Δ:** ____
- [ ] **S089** — [Correct the service certificate and its private-key access](../windows-server-standalone.md#s089) **Result / Δ:** ____
- [ ] **S090** — [Disable a legacy TLS protocol only after client compatibility is known](../windows-server-standalone.md#s090) **Result / Δ:** ____

## 13 · Final verification and recovery — 3:30–4:00

Stop optional hardening at 3:30. This is the final check for the entire standalone image.

- [ ] **S092** — [Final thirty minutes: fresh sessions, actual work and recovery](../windows-server-standalone.md#s092) **Result / Δ:** ____

**Final time / score:** __________ **Net change:** __________

**Fresh approved local admin login and elevation:** ___________________________________________

**Required client transactions passed after final changes/restart:** ______________________________

**Blocked checks / exact error / next step:** __________________________________________________

**Last regression / related change / exact recovery / retest result:** ______________________________
