# Standalone / workgroup server — four-hour tracker

Use with the [standalone guide](../windows-server-standalone.md) and [shared guide](../windows-server.md). This is **one four-hour route through both guides**. Start with shared preparation; follow the timed rows below. Do not finish all shared cards before beginning the standalone cards.

**Image / server name:** __________ **Server release / build:** __________

**Role evidence:** `ProductType = 3` · `DomainRole = 2` · `PartOfDomain = False`

**Start time / score:** __________ **3:30 verification start:** __________ **4:00 deadline:** __________

**Approved recovery admin / console confirmed:** __________ **Protected backup folder:** __________

**README policy values / protected-password exceptions:** ____________________________________

**Required users / admins:** ______________________________________________________________

**Required roles / approved client tests:** _________________________________________________

Mark **Done** only after both the setting and the relevant required access were verified. Write **N/A + reason** for an absent optional role; write **Blocked + exact error** for work you could not verify. A missing tool or an unchanged score is not a passed check. Record actual point changes; expected points are not assumed.

## 0:00–0:10 — Requirements, backup and role

- [ ] Shared [S001–S005](../windows-server.md#s001): README/evidence preserved, approved admin recovery, protected configuration backups, role/service/client inventory and starting score.
- [ ] **ST001** — [Confirm standalone/workgroup state](../windows-server-standalone.md#st001). **State / evidence:** ____ **Time / Δ:** ____

## 0:10–0:50 — Accounts while updates start

- [ ] Start shared [S031 updates](../windows-server.md#s031) and [S032 update policy](../windows-server.md#s032); record pending restart. **Status:** ____
- [ ] **S006** — [Classify every local account](../windows-server-standalone.md#s006); record service/task dependencies and any explicitly required missing account. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S007** — [Disable confirmed unauthorized accounts](../windows-server-standalone.md#s007); deletion only when required and evidence preserved. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S008** — [Correct local Administrators membership](../windows-server-standalone.md#s008); a fresh approved administrator still elevates. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S009** — [Review RDP Users and Backup Operators](../windows-server-standalone.md#s009); retain required remote/backup identities. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S010** — [Review built-in Guest and Administrator by SID](../windows-server-standalone.md#s010); preserve recovery access. **State / evidence:** ____ **Time / Δ:** ____

## 0:50–1:30 — Local policy, passwords and auditing

The guide's worked example applies only if the README is silent and a change is needed. Keep a stronger compatible setting. Record the actual values, including protected service-account exceptions.

| Password / lockout item | Actual required value | Verified value |
|---|---|---|
| Length / history | ____ / ____ | ____ / ____ |
| Maximum age / minimum age | ____ / ____ days | ____ / ____ days |
| Complexity / reversible encryption | ____ / ____ | ____ / ____ |
| Lockout threshold | ____ attempts | ____ attempts |
| Duration / reset interval | ____ / ____ minutes | ____ / ____ minutes |

- [ ] **S016** — [Set and read back all six local password-policy settings](../windows-server-standalone.md#s016); keep original export. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S020** — [Change only approved passwords/account flags](../windows-server-standalone.md#s020); a fresh authorized login and affected service/task tests pass. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S019** — [Set threshold, duration and reset interval](../windows-server-standalone.md#s019); no deliberate admin lockout. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S022** — [Configure advanced auditing and override](../windows-server-standalone.md#s022); effective subcategories and new approved login event verified. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S024** — [Remove unauthorized rights without breaking required logons](../windows-server-standalone.md#s024); retain exact before lists. **State / evidence:** ____ **Time / Δ:** ____
- [ ] **S025** — [Configure relevant Security Options](../windows-server-standalone.md#s025); test the required local/network authentication. **State / evidence:** ____ **Time / Δ:** ____
- [ ] Shared [S021 UAC](../windows-server.md#s021). **Status / elevation test:** ____

## 1:30–1:55 — Protection and prohibited software

- [ ] Shared [S027–S030 Defender](../windows-server.md#s027). **Provider / scan / findings:** ____
- [ ] Shared [S059–S065 software, media and browser checks](../windows-server.md#s059), only for installed items and the README's requirements. **Findings / removals / Δ:** ____

## 1:55–2:40 — Required service modules

Use the [standalone role selector](../windows-server-standalone.md#choose-only-the-installed-required-role-modules). Preserve required service accounts, dependencies and client access. A workgroup server does not use AD DHCP authorization or AD-integrated secure-only DNS updates.

| Installed and required role | Relevant shared cards | Result / real client transaction / Δ |
|---|---|---|
| IIS / FTP | [S042–S046](../windows-server.md#s042), [S088](../windows-server.md#s088) | ____ |
| SMB file sharing | [S054–S058](../windows-server.md#s054) | ____ |
| DNS | [S047–S049](../windows-server.md#s047) | ____ |
| DHCP | [S050–S051](../windows-server.md#s050) | ____ |
| Printing | [S039](../windows-server.md#s039) | ____ |
| Other required services/features | [S037](../windows-server.md#s037), [S040](../windows-server.md#s040) | ____ |

## 2:40–3:05 — Firewall and remote access

- [ ] Shared [S033–S036](../windows-server.md#s033), [S072 listeners](../windows-server.md#s072), [S091 IPv6 parity](../windows-server.md#s091). **Required ports / blocked unauthorized access:** ____
- [ ] Fresh approved RDP/management session works if required; recovery console still usable. **Test:** ____

## 3:05–3:30 — Targeted findings and remaining quick settings

- [ ] Investigate concrete findings with shared [S066–S071](../windows-server.md#s066). **Item / evidence / fix / undo:** ____
- [ ] Relevant shared [S073 logging](../windows-server.md#s073), [S074 log retention](../windows-server.md#s074), [S077 AutoPlay](../windows-server.md#s077), [S078 screen lock](../windows-server.md#s078). **Verified / N/A:** ____
- [ ] Review updates and restart requirement now. **Restart needed / planned time:** ____

## 3:30–4:00 — Finish and recover

- [ ] Shared [S092](../windows-server.md#s092) plus [standalone finish checks](../windows-server-standalone.md#finish).
- [ ] Fresh local admin login and elevation pass after any restart.
- [ ] Approved ordinary users have the right access; unauthorized admin/backup/RDP memberships are gone.
- [ ] Required client transactions pass after the final firewall/policy changes.
- [ ] Scoring report refreshed; logs and required evidence preserved; no new risky change started in the final minutes.

**Final time / score:** __________ **Net score change:** __________

**Blocked items / exact errors:** __________________________________________________________

**Required tests still failing / most recent related change / exact undo:** ______________________

**Last score drop / action taken / recovered result:** ________________________________________
