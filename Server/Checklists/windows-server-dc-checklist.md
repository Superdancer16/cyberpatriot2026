# Domain Controller — four-hour tracker

Follow the [DC guide's integrated route](../windows-server-dc.md#the-four-hour-route). Work the matching shared cards **inside each time block**, using the [shared tracker](windows-server-checklist.md). Do not complete the entire shared guide first.

**Image/build:** __________ **DC/domain:** __________ **Writable or RODC:** __________

**Start time / score:** __________ **Finish deadline:** __________ **Approved admin path verified:** __________

**README requirements / protected identities:** __________

**How to mark:** tick a task only after its verification passes. Write **OK/no change**, **fixed**, **N/A + reason**, or **blocked + exact error** next to it. **Δ** is the observed scoring change, not a promised point value. Record passwords nowhere on this sheet. Keep original values and narrow recovery notes in the approved admin's notes folder.

## 0:00–0:10 — Read the image and establish the DC baseline

Do shared [S001–S005](../windows-server.md#s001) and these **read-only** checks first. If DNS/time is already broken, fix the specific cause before dependent account/policy work.

- [ ] **DC001** — [Identify OS/role, writable status, session variables, and notes folder](../windows-server-dc.md#dc001). DomainRole 4/5; ProductType 2; correct domain; RODC branch respected. **Status / Δ:** ____
- [ ] **DC002** — [Verify adapter DNS and real AD SRV/host lookups](../windows-server-dc.md#dc002). Approved internal resolvers; working IPv6 preserved. **Status / Δ:** ____
- [ ] **DC003** — [Record FSMO owners and the forest-root PDC](../windows-server-dc.md#dc003). No role transfer/seizure needed. **Status / Δ:** ____
- [ ] **DC004** — [Check SYSVOL/NETLOGON shares and client access](../windows-server-dc.md#dc004). No fabricated replacement shares. **Status / Δ:** ____
- [ ] **DC005** — [Check the intended time source and hierarchy](../windows-server-dc.md#dc005). Forest-root PDC distinguished from all other DCs. **Status / Δ:** ____

## 0:10–0:50 — Users, privileged groups, and approved updates

Start shared [S031–S032 updates](../windows-server.md#s031) while working. Preserve evidence and keep an approved admin console open.

- [ ] **S011** — [Inventory domain users across OUs](../windows-server-dc.md#s011). Human/service/protected identities identified. **Status / Δ:** ____
- [ ] **S012** — [Handle one confirmed unauthorized user at a time](../windows-server-dc.md#s012). Disabled/deleted as actually required; fresh-access test completed. **Status / Δ:** ____
- [ ] **S013** — [Review Domain/Enterprise/Schema Admins by SID](../windows-server-dc.md#s013). Direct and nested paths checked; approved admin works. **Status / Δ:** ____
- [ ] **S014** — [Review other privileged groups](../windows-server-dc.md#s014). Operators, DnsAdmins, GPO creators, and Builtin Administrators checked. **Status / Δ:** ____
- [ ] **S015** — [Review user flags, nesting, and service dependencies](../windows-server-dc.md#s015). No bulk service/gMSA/krbtgt/computer credential changes. **Status / Δ:** ____
- [ ] **S020** — [Reset only allowed passwords](../windows-server-dc.md#s020). Unique compliant credentials; actual fresh login verified. **Status / Δ:** ____

## 0:50–1:30 — The policy that actually applies

Do **S026 first**, then the other checks; include shared [S021 UAC](../windows-server.md#s021).

- [ ] **S026** — [Find winning GPO, review scope/delegation, back up, and fix confirmed settings](../windows-server-dc.md#s026). Original link/settings saved; no broad GPO deletion. **Status / Δ:** ____
- [ ] **S017** — [Set and verify the default domain password policy](../windows-server-dc.md#s017). README values used; example not mistaken for a scoring key. **Status / Δ:** ____
- [ ] **S018** — [Check fine-grained and resultant user password policy](../windows-server-dc.md#s018). Null PSO interpreted as default domain policy; precedence understood. **Status / Δ:** ____
- [ ] **S019** — [Verify all three effective domain lockout values](../windows-server-dc.md#s019). Approved users still sign in; current admin not deliberately locked out. **Status / Δ:** ____
- [ ] **S023** — [Set useful audit subcategories and override policy](../windows-server-dc.md#s023). `auditpol` verified; relevant event/activity checked. **Status / Δ:** ____
- [ ] **S024** — [Remove unauthorized rights without denying required AD access](../windows-server-dc.md#s024). Fresh admin/client/service tests pass. **Status / Δ:** ____
- [ ] **S025** — [Verify security options in the source GPO](../windows-server-dc.md#s025). Exact effective values and required authentication checked. **Status / Δ:** ____

## 1:30–1:55 — Defender, applications, and prohibited files

Use shared [S027–S030](../windows-server.md#s027) and [S059–S065](../windows-server.md#s059). Record results on the shared tracker; do not disable required AD software or delete question evidence.

## 1:55–2:40 — AD health and only the installed/required roles

Use shared [S037–S041 services/roles](../windows-server.md#s037), [S042–S051 IIS/FTP/DNS/DHCP](../windows-server.md#s042), [S054–S056 shares/permissions](../windows-server.md#s054), and [S088–S090 dependencies/certificates/TLS](../windows-server.md#s088) **only when applicable**. S081–S087 are conditional checks, not a requirement to change every protocol.

- [ ] **S052** — [Check AD/SYSVOL/DNS/replication health](../windows-server-dc.md#s052). Single-DC no-partner case handled; actual failures recorded. **Status / Δ:** ____
- [ ] **S053** — [Recheck the same time configuration after policy/updates](../windows-server-dc.md#s053). Intended source and recent successful sync. **Status / Δ:** ____
- [ ] **S081** — [Check version-specific LDAP signing and real client binds](../windows-server-dc.md#s081). 2025 enforcement policy considered; diagnostics restored. **Status / Δ:** ____
- [ ] **S082** — [Check channel-binding policy and required TLS/SASL clients](../windows-server-dc.md#s082). When supported versus Always understood; application test passes. **Status / Δ:** ____
- [ ] **S083** — [Check LM/NTLM level and audit before wider restrictions](../windows-server-dc.md#s083). No accidental NTLMv2 ban; required authentication passes. **Status / Δ:** ____
- [ ] **S084** — [Check secure RPC updates and specific Netlogon exceptions](../windows-server-dc.md#s084). Current behavior verified; obsolete registry toggle not used as patch substitute. **Status / Δ:** ____
- [ ] **S085** — [Check DNS forwarders/recursion while preserving AD resolution](../windows-server-dc.md#s085). Internal and required external answers correct. **Status / Δ:** ____
- [ ] **S086** — [Review DNS aging and only confirmed false records](../windows-server-dc.md#s086). No forced scavenging or live AD record deletion. **Status / Δ:** ____
- [ ] **S087** — [Verify DHCP audit logs if DHCP is installed](../windows-server-dc.md#s087). Correct authorized server/options; lease and logging tested from a client. **Status / Δ:** ____

## 2:40–3:05 — Firewall and required remote access

Use shared [S033–S036](../windows-server.md#s033), [S057–S058](../windows-server.md#s057), [S075–S076](../windows-server.md#s075), and [S091](../windows-server.md#s091). Keep role-aware AD access working over the intended network profiles and IPv4/IPv6 paths.

## 3:05–3:30 — Targeted persistence, logs, and session settings

Use shared [S066–S074](../windows-server.md#s066) and [S077–S080](../windows-server.md#s077). Preserve logs; record the exact object changed and the observed result.

## 3:30–4:00 — Verification and recovery buffer

Follow [DC finish checks](../windows-server-dc.md#finish) and shared [S092](../windows-server.md#s092). Stop introducing large changes.

| Final test | Result / evidence |
|---|---|
| Fresh approved admin login | __________ |
| Fresh ordinary client domain authentication and required resource | __________ |
| DC host and AD SRV DNS lookup | __________ |
| Client access to domain SYSVOL and NETLOGON | __________ |
| Default + resultant password/lockout policy | __________ |
| Effective audit/rights/security options after GPO refresh | __________ |
| AD replication/health and time source | __________ |
| Required IIS/FTP/SMB/DHCP/remote transactions | __________ |
| Scoring report refreshed; final score/time | __________ |
| Unresolved task IDs + exact errors + last relevant change | __________ |

## Change log

Add rows as needed. Record the actual result even when the score did not change.

| Time / task | Exact object or setting | Original value | New value | Verification / score delta | Narrow undo / remaining issue |
|---|---|---|---|---|---|
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
| ____ | ____ | ____ | ____ | ____ | ____ |
