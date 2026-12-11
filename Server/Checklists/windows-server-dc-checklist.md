# Domain Controller — complete four-hour tracker

Use this **one tracker** with the [self-contained DC guide](../windows-server-dc.md#route). All **88 tasks** below are in that guide; no second baseline tracker is needed. Initial README/role identification counts toward the first ten minutes.

**Image / Server build:** __________ **DC / domain:** __________ **Writable or RODC:** __________

**Start time / score:** __________ **Finish deadline:** __________ **Approved admin console:** __________

**Required roles / client transactions:** __________ **Protected identities (no passwords):** __________

**Original `$CPBackup` folder:** __________ **DC notes folder:** __________

**How to mark:** tick only after the task's verification passes. Record **checked/no change**, **fixed**, **N/A + reason**, or **blocked/not tested + exact reason**. **Δ** is the actual scoring change, not a promised point value. Keep passwords out of this sheet. The 88 tasks are a complete reference: absent roles and unneeded advanced migrations do not become required work merely because they have a checkbox.

## 1 · Finish preparation and establish the DC baseline (0:00–0:10)

[Open this category](../windows-server-dc.md#preparation). The README and role identification are already done. Keep that allowed-user/service list visible. Run the preparation blocks before the DC setup; they initialize the backup paths used later. Treat the DC preflight as a quick read-only baseline and repair a blocking DNS/time issue before dependent changes.

- [ ] **S003** — [Keep a working administrator and console](../windows-server-dc.md#s003). **Status / Δ:** ____
- [ ] **S004** — [Save protected, non-overwriting backups](../windows-server-dc.md#s004). **Status / Δ:** ____
- [ ] **S005** — [Record required roles and working client tests](../windows-server-dc.md#s005). **Status / Δ:** ____
- [ ] **DC001** — [Confirm the DC, OS version, and writable status](../windows-server-dc.md#dc001). DomainRole 4/5; ProductType 2; correct domain; RODC branch respected. **Status / Δ:** ____
- [ ] **DC002** — [Point the DC's DNS client at the correct internal DNS](../windows-server-dc.md#dc002). Approved internal resolvers; working IPv6 preserved. **Status / Δ:** ____
- [ ] **DC003** — [Identify the FSMO owners without moving roles](../windows-server-dc.md#dc003). No role transfer/seizure needed. **Status / Δ:** ____
- [ ] **DC004** — [Check SYSVOL and NETLOGON before policy changes](../windows-server-dc.md#dc004). No fabricated replacement shares. **Status / Δ:** ____
- [ ] **DC005** — [Use the correct forest-root time hierarchy](../windows-server-dc.md#dc005). Forest-root PDC distinguished from all other DCs. **Status / Δ:** ____

## 2 · Domain accounts and approved updates (0:10–0:50)

[Open this category](../windows-server-dc.md#accounts). Start the approved update download first, then work on the exact directory users and group memberships. Preserve protected/service credentials and keep the original approved admin console until a fresh approved login succeeds.

- [ ] **S031** — [Start trusted Windows security updates early](../windows-server-dc.md#s031). **Status / Δ:** ____
- [ ] **S011** — [Inventory real domain users, including other OUs](../windows-server-dc.md#s011). Human/service/protected identities identified. **Status / Δ:** ____
- [ ] **S012** — [Disable one confirmed unauthorized domain user](../windows-server-dc.md#s012). Disabled/deleted as actually required; fresh-access test completed. **Status / Δ:** ____
- [ ] **S013** — [Review Domain, Enterprise, and Schema Admins by SID](../windows-server-dc.md#s013). Direct and nested paths checked; approved admin works. **Status / Δ:** ____
- [ ] **S014** — [Review other privileged AD groups](../windows-server-dc.md#s014). Operators, DnsAdmins, GPO creators, and Builtin Administrators checked. **Status / Δ:** ____
- [ ] **S015** — [Correct ordinary-user flags without breaking service identities](../windows-server-dc.md#s015). No bulk service/gMSA/krbtgt/computer credential changes. **Status / Δ:** ____
- [ ] **S020** — [Reset only the passwords the scenario allows](../windows-server-dc.md#s020). Unique compliant credentials; actual fresh login verified. **Status / Δ:** ____

## 3 · Domain policy, rights, auditing and update settings (0:50–1:30)

[Open this category](../windows-server-dc.md#policy). Find and back up the winning GPO before any policy edit. The password/lockout tables are worked examples, not a scoring key; use the README and retain stronger compatible settings. Changing local DC policy is not a substitute for changing domain account policy.

- [ ] **S026** — [Find the winning GPO, back it up, and fix only confirmed changes](../windows-server-dc.md#s026). Original link/settings saved; no broad GPO deletion. **Status / Δ:** ____
- [ ] **S017** — [Set the default domain password policy](../windows-server-dc.md#s017). README values used; example not mistaken for a scoring key. **Status / Δ:** ____
- [ ] **S018** — [Check fine-grained policies and the actual policy for a user](../windows-server-dc.md#s018). Null PSO interpreted as default domain policy; precedence understood. **Status / Δ:** ____
- [ ] **S019** — [Set the domain account-lockout values](../windows-server-dc.md#s019). Approved users still sign in; current admin not deliberately locked out. **Status / Δ:** ____
- [ ] **S021** — [Enable UAC and secure elevation](../windows-server-dc.md#s021). **Status / Δ:** ____
- [ ] **S023** — [Configure useful DC audit subcategories](../windows-server-dc.md#s023). `auditpol` verified; relevant event/activity checked. **Status / Δ:** ____
- [ ] **S024** — [Remove inappropriate user rights without blocking AD](../windows-server-dc.md#s024). Fresh admin/client/service tests pass. **Status / Δ:** ____
- [ ] **S025** — [Set DC security options in the actual source GPO](../windows-server-dc.md#s025). Exact effective values and required authentication checked. **Status / Δ:** ____
- [ ] **S032** — [Keep automatic updates configured](../windows-server-dc.md#s032). **Status / Δ:** ____

## 4 · Antivirus, applications and prohibited content (1:30–1:55)

[Open this category](../windows-server-dc.md#protection). Use the antivirus provider the README requires. Remove only confirmed prohibited applications/files after needed evidence is preserved. Required web content, service tools, scoring software, and VM integration stay available.

- [ ] **S027** — [Confirm the intended antivirus is active](../windows-server-dc.md#s027). **Status / Δ:** ____
- [ ] **S028** — [Enable Defender real-time, cloud and unwanted-app protection](../windows-server-dc.md#s028). **Status / Δ:** ____
- [ ] **S029** — [Remove an unauthorized Defender exclusion](../windows-server-dc.md#s029). **Status / Δ:** ____
- [ ] **S030** — [Update definitions and finish a quick scan](../windows-server-dc.md#s030). **Status / Δ:** ____
- [ ] **S059** — [Uninstall a prohibited application](../windows-server-dc.md#s059). **Status / Δ:** ____
- [ ] **S060** — [Remove games/launchers without deleting system components](../windows-server-dc.md#s060). **Status / Δ:** ____
- [ ] **S061** — [Find and remove prohibited audio](../windows-server-dc.md#s061). **Status / Δ:** ____
- [ ] **S062** — [Find and remove prohibited video or media archives](../windows-server-dc.md#s062). **Status / Δ:** ____
- [ ] **S063** — [Identify prohibited portable tools and archives](../windows-server-dc.md#s063). **Status / Δ:** ____
- [ ] **S064** — [Remove unauthorized torrent or remote-control software](../windows-server-dc.md#s064). **Status / Δ:** ____
- [ ] **S065** — [Fix browser policies, extensions and protection](../windows-server-dc.md#s065). **Status / Δ:** ____

## 5 · AD health and installed required roles (1:55–2:40)

[Open this category](../windows-server-dc.md#roles). First recheck AD health and dependencies. Then use only the role modules this image actually needs. Do not install an optional server role just to make a check run. Certificate/TLS and LDAP/NTLM/Netlogon changes are conditional work for an explicit requirement or confirmed finding; preserve their client-compatibility checks.

- [ ] **S052** — [Recheck AD DS, DNS, SYSVOL, and replication health](../windows-server-dc.md#s052). Single-DC no-partner case handled; actual failures recorded. **Status / Δ:** ____
- [ ] **S053** — [Confirm time still works after updates and policy refresh](../windows-server-dc.md#s053). Intended source and recent successful sync. **Status / Δ:** ____
- [ ] **S037** — [Identify a service before changing it](../windows-server-dc.md#s037). **Status / Δ:** ____
- [ ] **S038** — [Stop and disable one confirmed unauthorized service](../windows-server-dc.md#s038). **Status / Δ:** ____
- [ ] **S039** — [Decide whether printing is needed; protect driver installation](../windows-server-dc.md#s039). **Status / Δ:** ____
- [ ] **S040** — [Match installed roles/features to the README](../windows-server-dc.md#s040). **Status / Δ:** ____
- [ ] **S088** — [Recheck application dependencies before removing a role](../windows-server-dc.md#s088). **Status / Δ:** ____
- [ ] **S041** — [Remove only a prohibited feature after a preview](../windows-server-dc.md#s041). **Status / Δ:** ____
- [ ] **S042** — [Keep the right website, binding and authentication](../windows-server-dc.md#s042). **Status / Δ:** ____
- [ ] **S043** — [Disable unwanted directory listings and WebDAV](../windows-server-dc.md#s043). **Status / Δ:** ____
- [ ] **S044** — [Set a suitable app-pool identity and folder permissions](../windows-server-dc.md#s044). **Status / Δ:** ____
- [ ] **S045** — [Enable useful IIS logs and inspect web content](../windows-server-dc.md#s045). **Status / Δ:** ____
- [ ] **S046** — [Secure required FTP and test its data connection](../windows-server-dc.md#s046). **Status / Δ:** ____
- [ ] **S047** — [Correct DNS records/forwarders without breaking AD DNS](../windows-server-dc.md#s047). **Status / Δ:** ____
- [ ] **S048** — [Restrict conventional DNS zone transfers](../windows-server-dc.md#s048). **Status / Δ:** ____
- [ ] **S049** — [Set the correct dynamic-update mode for this zone type](../windows-server-dc.md#s049). **Status / Δ:** ____
- [ ] **S085** — [Keep AD DNS working while checking forwarders and recursion](../windows-server-dc.md#s085). Internal and required external answers correct. **Status / Δ:** ____
- [ ] **S086** — [Inspect DNS aging without deleting live AD records](../windows-server-dc.md#s086). No forced scavenging or live AD record deletion. **Status / Δ:** ____
- [ ] **S050** — [Correct DHCP scope options and preserve reservations](../windows-server-dc.md#s050). **Status / Δ:** ____
- [ ] **S051** — [Check DHCP authorization only in an AD environment](../windows-server-dc.md#s051). **Status / Δ:** ____
- [ ] **S087** — [Enable DHCP audit logging when this DC also runs DHCP](../windows-server-dc.md#s087). Correct authorized server/options; lease and logging tested from a client. **Status / Δ:** ____
- [ ] **S054** — [Keep required shares and reject unintended guest access](../windows-server-dc.md#s054). **Status / Δ:** ____
- [ ] **S055** — [Give each share only its required users and access](../windows-server-dc.md#s055). **Status / Δ:** ____
- [ ] **S056** — [Correct NTFS permissions on the actual share folder](../windows-server-dc.md#s056). **Status / Δ:** ____
- [ ] **S089** — [Correct the service certificate and its private-key access](../windows-server-dc.md#s089). **Status / Δ:** ____
- [ ] **S090** — [Disable a legacy TLS protocol only after client compatibility is known](../windows-server-dc.md#s090). **Status / Δ:** ____
- [ ] **S081** — [Require LDAP signing only with the correct version and client checks](../windows-server-dc.md#s081). 2025 enforcement policy considered; diagnostics restored. **Status / Δ:** ____
- [ ] **S082** — [Inspect LDAP channel binding separately from signing](../windows-server-dc.md#s082). When supported versus Always understood; application test passes. **Status / Δ:** ____
- [ ] **S083** — [Distinguish NTLMv2 settings from a domain-wide NTLM ban](../windows-server-dc.md#s083). No accidental NTLMv2 ban; required authentication passes. **Status / Δ:** ____
- [ ] **S084** — [Verify Netlogon secure RPC and remove only confirmed bad exceptions](../windows-server-dc.md#s084). Current behavior verified; obsolete registry toggle not used as patch substitute. **Status / Δ:** ____

## 6 · Firewall, remote access and compatible SMB (2:40–3:05)

[Open this category](../windows-server-dc.md#firewall). Work from the retained VM console. Preserve AD role rules and required IPv4/IPv6 paths; test a new actual connection from the permitted management/client machine after each relevant change.

- [ ] **S033** — [Enable all firewall profiles without losing required traffic](../windows-server-dc.md#s033). **Status / Δ:** ____
- [ ] **S034** — [Remove one unauthorized firewall exposure](../windows-server-dc.md#s034). **Status / Δ:** ____
- [ ] **S035** — [Set RDP access and require NLA when RDP is needed](../windows-server-dc.md#s035). **Status / Δ:** ____
- [ ] **S036** — [Secure WinRM without breaking required management](../windows-server-dc.md#s036). **Status / Δ:** ____
- [ ] **S057** — [Require SMB signing in the required direction](../windows-server-dc.md#s057). **Status / Δ:** ____
- [ ] **S058** — [Disable SMB1 while retaining SMB2/3](../windows-server-dc.md#s058). **Status / Δ:** ____
- [ ] **S075** — [Disable LLMNR after confirming proper DNS works](../windows-server-dc.md#s075). **Status / Δ:** ____
- [ ] **S076** — [Disable NetBIOS only on a compatible interface](../windows-server-dc.md#s076). **Status / Δ:** ____
- [ ] **S091** — [Apply the same firewall intent to IPv6](../windows-server-dc.md#s091). **Status / Δ:** ____

## 7 · Targeted persistence, logs and session controls (3:05–3:30)

[Open this category](../windows-server-dc.md#extras). Follow a concrete finding and preserve its evidence. An unusual name is a reason to inspect, not proof of a malicious object. Record required restarts now so final verification has enough time.

- [ ] **S066** — [Remove one unauthorized startup entry](../windows-server-dc.md#s066). **Status / Δ:** ____
- [ ] **S067** — [Disable a confirmed planted scheduled task](../windows-server-dc.md#s067). **Status / Δ:** ____
- [ ] **S068** — [Fix an unsafe service binary or replaceable path](../windows-server-dc.md#s068). **Status / Δ:** ____
- [ ] **S069** — [Inspect WMI persistence; delete only an exact confirmed binding](../windows-server-dc.md#s069). **Status / Δ:** ____
- [ ] **S070** — [Remove an unauthorized accessibility debugger redirect](../windows-server-dc.md#s070). **Status / Δ:** ____
- [ ] **S071** — [Remove an unauthorized hosts-file redirect](../windows-server-dc.md#s071). **Status / Δ:** ____
- [ ] **S072** — [Map an unexpected listener to its real owner](../windows-server-dc.md#s072). **Status / Δ:** ____
- [ ] **S073** — [Enable PowerShell logging and confirm new events](../windows-server-dc.md#s073). **Status / Δ:** ____
- [ ] **S074** — [Give event logs useful capacity without stopping new events](../windows-server-dc.md#s074). **Status / Δ:** ____
- [ ] **S077** — [Turn off AutoPlay and automatic AutoRun commands](../windows-server-dc.md#s077). **Status / Δ:** ____
- [ ] **S078** — [Lock an idle interactive session](../windows-server-dc.md#s078). **Status / Δ:** ____
- [ ] **S079** — [Enable browser protection appropriate to the version](../windows-server-dc.md#s079). **Status / Δ:** ____
- [ ] **S080** — [Restrict only the removable-storage access actually prohibited](../windows-server-dc.md#s080). **Status / Δ:** ____

## 8 · Fresh sessions, score review and recovery (3:30–4:00)

[Open this category](../windows-server-dc.md#finish). Stop optional hardening. Verify the required domain and application transactions, complete a necessary reboot with time left, and use the change log for narrow corrections.

- [ ] **S092** — [Final thirty minutes: fresh sessions, actual work and recovery](../windows-server-dc.md#s092). **Status / Δ:** ____

## Final evidence

| Test / record | Result / evidence |
|---|---|
| Fresh approved domain-admin sign-in and elevation | __________ |
| Ordinary client domain authentication and actual required resource | __________ |
| DC hostname and AD SRV lookup through intended DNS | __________ |
| Client opens domain SYSVOL and NETLOGON | __________ |
| Default + resultant password/lockout policy | __________ |
| Winning GPO / audit / user rights / security options | __________ |
| AD health / replication / intended time source | __________ |
| Required IIS / FTP / SMB / DHCP / remote transactions | __________ |
| Active approved antivirus / firewall / finished updates | __________ |
| Necessary reboot completed and affected tests repeated | __________ |
| Final score / report time / official finish procedure | __________ |
| Unresolved IDs / exact errors / untested client paths | __________ |

## Change log

Record original values and a narrow recovery step before changing anything. Add rows as needed.

| Time / task | Exact object or setting | Original value | New value | Verification / score delta | Narrow undo / remaining issue |
|---|---|---|---|---|---|
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
