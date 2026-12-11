# Domain Member Server — four-hour tracker

Use this beside the [member-server guide and timed route](../windows-server-member.md#member-four-hour-route). Shared and member tasks fit in **one four-hour run**. Follow the linked shared cards when the route calls for them; do not finish the entire shared guide before starting member work.

**Image / Server release:** ____________________ **Computer / domain:** ____________________

**Start time / starting score:** ____________________ **Finish deadline:** ____________________

**Approved local recovery admin verified:** ____________________ **Required roles:** ____________________

Use **V = verified**, **N/A = does not apply, with reason**, **B = blocked, with exact cause**. Record **original value → change → result** and any score change. A configured checkbox is not a completed client test. Keep passwords out of this sheet.

## 0:00–0:10 — Prepare and preserve access

- [ ] **S001–S005** — [README, OS/role, elevated shell, backups, required services and starting status](../windows-server.md#s001). **State / notes:** ____________________
- [ ] Confirm **ProductType 3, DomainRole 3, PartOfDomain True**; use another role guide if these do not match.
- [ ] Record approved local vs domain users separately; preserve required service/task identities.
- [ ] Keep console access and an existing approved local recovery administrator; test elevation before removing access.
- [ ] Record one working transaction for each required role and preserve information needed for the existing questions.

## 0:10–0:50 — Start updates, check domain health, fix access

- [ ] **S031–S032** — [Start approved security updates and check update policy](../windows-server.md#s031). **State / reboot needed:** ____________________
- [ ] **MB001** — [Member identity and secure-channel TEST](../windows-server-member.md#mb001). **True / exact error:** ____________________
- [ ] **MB002** — [Internal AD DNS, correct adapter, and DC locator SRV lookup](../windows-server-member.md#mb002). **Old → intended DNS / result:** ____________________
- [ ] **MB005** — [Domain time hierarchy](../windows-server-member.md#mb005). **Type / actual source / last sync:** ____________________
- [ ] **MB003** — [Applied policy and exact winning GPO](../windows-server-member.md#mb003). **GPO GUID / setting / authorized scope:** ____________________
- [ ] **S006** — [Classify local users/dependencies; enable or create only explicitly required local humans](../windows-server-member.md#s006). **State / findings:** ____________________
- [ ] **S007** — [Disable one confirmed unauthorized local user](../windows-server-member.md#s007). **Identity / previous status / result / score Δ:** ____________________
- [ ] **S008 + MB004** — [Local Administrators](../windows-server-member.md#s008) and [domain groups granting access](../windows-server-member.md#mb004). **Exact membership / GPO source / result / score Δ:** ____________________
- [ ] **S009** — [Remote Desktop Users and Backup Operators](../windows-server-member.md#s009). **Exact change / required RDP or backup result:** ____________________
- [ ] **S010** — [Guest RID -501 and Administrator RID -500](../windows-server-member.md#s010). **Actual names / status / recovery login result:** ____________________
- [ ] **S020** — [Required LOCAL password changes through masked input](../windows-server-member.md#s020). **Account / fresh login result; no password:** ____________________

**Stop condition:** a broken trust test is not permission to repair or rejoin the domain. Check DNS, time, DC reachability, and authorized computer-account scope first. Domain-user changes belong to the authorized AD workflow.

## 0:50–1:30 — Effective local policy and login tests

Use the README values first. If silent, the guide's worked example is **length 14, history 24, max age 90 days, min age 1 day, complexity enabled, reversible encryption disabled; lockout 10 attempts / 15-minute duration / 15-minute reset**. Keep stronger compatible existing policy. These are examples, not promised scorer thresholds.

- [ ] **S016** — [LOCAL password policy](../windows-server-member.md#s016). **Old → intended values / owning policy / persists after refresh:** ____________________
- [ ] **S019** — [LOCAL lockout policy](../windows-server-member.md#s019). **Threshold / duration / reset / persists:** ____________________
- [ ] **S022** — [Advanced audit subcategories and override setting](../windows-server-member.md#s022). **Effective result / recent legitimate Security event:** ____________________
- [ ] **S024** — [User Rights Assignment](../windows-server-member.md#s024). **Exact right / old principals → approved principals / functional result:** ____________________
- [ ] **S025** — [Security options and winning GPO](../windows-server-member.md#s025). **Exact setting / old → new / functional result / pending restart or idle test:** ____________________
- [ ] **S021** — [UAC and secure elevation](../windows-server.md#s021). **State / elevation result:** ____________________
- [ ] Refresh computer policy after an authorized change; confirm no removed access reappears through Restricted Groups or preferences.
- [ ] Test a fresh approved ordinary-user login and intended administrator elevation. Keep the recovery session open; do not force an account lockout to test policy.

## 1:30–1:55 — Protection and prohibited items

- [ ] **S027–S030** — [Protection provider, real-time settings, exclusions, signatures, scan](../windows-server.md#s027). **State / detections / required-app test:** ____________________
- [ ] **S059–S064** — [Confirmed prohibited software/media](../windows-server.md#s059). **Exact item / action / result / score Δ:** ____________________

## 1:55–2:40 — Only installed, required roles

Use the [member role-selection table](../windows-server-member.md#member-role-modules). Mark unneeded roles N/A. Preserve domain groups, service credentials, authentication paths, and application dependencies.

| Required role | Linked cards | State / original value → change | Real ordinary-client transaction and result |
| --- | --- | --- | --- |
| SMB file sharing | [S054–S058](../windows-server.md#s054) | ____________________ | ____________________ |
| IIS web application | [S042–S045](../windows-server.md#s042), [S088](../windows-server.md#s088) | ____________________ | ____________________ |
| FTP | [S046](../windows-server.md#s046) | ____________________ | ____________________ |
| DNS server | [S047–S049](../windows-server.md#s047) | ____________________ | ____________________ |
| DHCP server | [S050–S051](../windows-server.md#s050) | ____________________ | ____________________ |
| Required backup/printing/other service | [S037–S041](../windows-server.md#s037), [S068](../windows-server.md#s068) | ____________________ | ____________________ |

## 2:40–3:05 — Firewall and required remote management

- [ ] **S033–S036** — [Firewall profiles/rules, required RDP, required WinRM](../windows-server.md#s033). **Exact rule or setting / old → new / client result:** ____________________
- [ ] **S091** — [IPv6 firewall parity](../windows-server.md#s091). **State / required client result:** ____________________
- [ ] Recheck **S009** membership and **S024** Allow/Deny rights if required remote login fails. Preserve console recovery and domain DNS/authentication access.

## 3:05–3:30 — Targeted persistence and required extras

- [ ] **S065–S072** — [Browser/startup/task/service checks and listeners](../windows-server.md#s065). **Exact suspicious item / approved action / result:** ____________________
- [ ] **S073–S074** — [Required logging and retention](../windows-server.md#s073). **State / event evidence:** ____________________
- [ ] **S075–S080** — [README-specific network/desktop restrictions](../windows-server.md#s075). **Applies / exact setting / result:** ____________________

Move past optional checks that consume about five minutes without a clear finding. Do not interrupt a required service to complete an unrelated optional checkbox.

## 3:30–4:00 — Stop optional work and prove the final state

- [ ] **S092** — [Shared final login, update/reboot, service, and score verification](../windows-server.md#s092).
- [ ] [Member final health pass](../windows-server-member.md#member-final): correct member identity, trust `True`, approved DNS, successful SRV lookup, synchronized domain time.
- [ ] Final Group Policy report exists; intended local policy and memberships persist after refresh/reboot.
- [ ] Fresh approved domain login, required local recovery login, and appropriate administrator elevation succeed.
- [ ] Every required role passes its real client transaction under the intended ordinary identity.
- [ ] Protection/firewall/update state checked; existing evidence and logs preserved; no new optional work started.
- [ ] Any failed change has a targeted rollback and retest recorded. Use the [member recovery table](../windows-server-member.md#member-recovery).

**Final time / score:** ____________________ **Score change:** ____________________

**Required client tests passed:** ____________________

**Blocked checks / exact error / next owner or action:** ____________________

**Changes reversed and retest results:** ____________________
