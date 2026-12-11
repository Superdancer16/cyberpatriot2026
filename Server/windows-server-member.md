# Windows Server — Domain Member: complete four-hour guide

**Start with the timed route below. Make one change, verify it, refresh the Scoring Report, then continue.** Everything after identifying the server is on this page: recovery, accounts, policy, updates, protection, installed roles, firewall, persistence and final tests. Use the [complete member tracker](Checklists/windows-server-member-checklist.md) to record these 77 checks.

Use this guide when identification shows **ProductType = 3, DomainRole = 3, and PartOfDomain = True**: a domain-joined server that is not a domain controller. It covers Windows Server **2016, 2019, 2022 and 2025**, with installed-role and build conditions in the relevant cards. If your result does not match, return to the [initial identification and role chooser](windows-server.md) before changing accounts. Do not change the OS release or domain role to match an example.

The image README, approved identities, protected credentials, required services and competition rules determine what applies. Keep an existing stronger compatible setting unless a specific requirement says otherwise. Example values are not universal Microsoft defaults or hidden scoring thresholds; a generic guide cannot promise a maximum score. Preserve evidence needed for existing questions before deleting anything; use the [separate forensics guide](forensics.md) for that workflow.

<a id="member-four-hour-route"></a>
## Four-hour route

The first ten minutes include the README and identification time already spent. Follow the rows, not the numerical order of the stable task IDs. Optional role cards are lookup instructions for installed, required work; an absent unneeded role is N/A.

| Elapsed time | Do these checks in order | Finish / move-on rule |
| --- | --- | --- |
| **0:00–0:10** | [S003–S005: administrator access, protected backups, required-role tests](#s003), then the member diagnostic setup immediately below them. | Approved user/service list, starting score, recovery access and initial reports are recorded. |
| **0:10–0:50** | [S031: start trusted updates](#s031); [MB001–MB005: domain trust, DNS, time and policy source](#mb001); [S032: update policy](#s032); [S006–S010 and MB004: local users and groups](#s006). | Updates are progressing, domain dependencies are understood, and unauthorized local access is corrected. |
| **0:50–1:30** | [S016: local password policy](#s016) → [S020: required passwords](#s020) → [S019: lockout](#s019) → [S022/S024/S025: auditing, rights and options](#s022) → [S021: UAC](#s021). | Effective settings persist after policy refresh, and a fresh approved login/elevation works. |
| **1:30–1:55** | [S027–S030: protection](#s027); [S059–S065: actual prohibited software/media and browser findings](#s059). | Protection works and confirmed unwanted items are handled after evidence preservation. |
| **1:55–2:40** | [S037–S041: services/features](#s037), then only the [installed required role modules](#member-role-modules). | Each required role passes an ordinary-client transaction; preserve service credentials and dependencies. |
| **2:40–3:05** | [S033–S036: firewall, RDP and WinRM](#s033), then [S091: IPv6 parity](#s091). | New approved client/management connections work with the intended firewall scope. |
| **3:05–3:30** | [S066–S074: concrete persistence/listener/logging findings](#s066); [S075–S080: applicable network/session/device settings](#s075). | Investigate exact findings; record any necessary restart and unresolved check. |
| **3:30–4:00** | [S092: final sessions, required transactions, updates/restart and score](#s092), then the [member health pass](#member-final). | Stop optional changes. Leave enough time for post-restart idle/login tests and a targeted recovery. |

**If stuck for about five minutes:** record the exact error and move to a known applicable issue unless it prevents approved access, required service operation or scoring. Restore a change promptly if it breaks a required function. Do not start a role migration, broad policy replacement, long optional scan or new protocol rollout in the final thirty minutes.

## Copy/paste rules and symbols — read once

- **Desktop Experience:** Start → type **Windows PowerShell** → right-click → **Run as administrator**. Use built-in **64-bit Windows PowerShell 5.1**, not **Windows PowerShell (x86)**. Commands below use PowerShell even when they invoke `net.exe`, `reg.exe`, or `sc.exe`.
- **Server Core:** use the VM console and Windows PowerShell. `sconfig` supplies version-appropriate update and remote-access menus. Missing desktop snap-ins are normal; use a stated command alternative or an already approved management workstation. Do not install Desktop Experience or a new role just to make an optional check run.
- Paste **one fenced code block at a time**, after reading its conditions. GUI and command procedures are alternatives. Do not paste the entire guide or a recovery block as normal hardening.
- **🟦 CHECK** inspects or records the current state; **🟨 FIX** changes only the identified mismatch; **🟩 VERIFY** proves the setting and required behavior; **↩️ UNDO / RECOVERY** restores the exact previous value when needed.
- Replace quoted placeholders such as `'EXACT_SHARE'`, `'DOMAIN\ApprovedGroup'`, `'SERVER_FQDN'`, and `'APPROVED_IP'` with real values from the README/inventory. Account names use **one backslash**; UNC paths begin with **two**, as in `\\server\share`. Never type angle brackets around a replacement.
- A password prompt using `-AsSecureString` hides your input. Do not put passwords, private keys, answers or image-specific results in this repository, command arguments, screenshots or the tracker.
- Keep the same elevated window open. [S004](#s004) initializes **`$CPBackup`** before cards save exports there. If you reopen PowerShell after a restart, restore it with `$CPBackup = Read-Host 'Full path to your original protected backup folder'`; do not overwrite the original backups. Each member diagnostic block initializes its own other inputs or says which preceding block to run.
- If a command reports **Access denied**, a missing parameter/module or an unexpected object, stop that card and verify elevation, version, installed role and policy owner. A failed check is **blocked**, not passed. Mark **N/A with a reason** only when the feature genuinely does not apply.
- After each small related change: **verify → test the affected login/service → refresh Scoring Report → record original value, change, result and score movement**. A successful command or open port alone does not prove the required task works.

### Where to change a member-server policy

| Actual owner | Correct edit path | Verify afterward |
| --- | --- | --- |
| Domain GPO | Use [MB003](#mb003) to find the winning GPO, its exact GUID and affected scope. Back up that authorized object, then change only the intended setting through GPMC. | Refresh computer policy, inspect Group Policy Results and test the affected login/service. |
| Genuinely local setting, with no overriding domain GPO | `secpol.msc` for security settings; `gpedit.msc` for Administrative Templates; use the card's scoped Core alternative where provided. | Reopen/read back the setting and confirm a policy refresh does not reverse it. |
| Domain user's password/lockout policy or AD membership | Domain-level account policy, a user/group fine-grained policy, or the AD object owns it. Record the exact domain identity and have the authorized directory operator handle its approved scope. | Local `net accounts`, local user creation and a local policy template cannot set domain-user password policy. Verify this member's required domain login/resource access instead. |

In a local editor, policy paths start **Computer Configuration → Windows Settings**; in a domain GPO editor, insert **Policies** after **Computer Configuration**. Do not unlink/disable a whole GPO to fix one value. A local administrator on this member is not automatically authorized to change every affected domain machine.

<a id="member-identity-map"></a>
### Local and domain identities

| Item you see | Meaning | Where to inspect or correct it |
| --- | --- | --- |
| `SERVERNAME\Alex` or `.\Alex` | A local account on this member server. A same-named domain account is a different identity. | `lusrmgr.msc`, `Get-LocalUser`, or the local-account cards below. |
| `DOMAIN\Alex` or an approved domain UPN | An Active Directory account. It is not listed by `Get-LocalUser`. | Use the authorized domain-administration workflow for that exact AD account. Do not create a same-named local replacement to make a test pass. |
| `DOMAIN\Group` inside local Administrators | Members of that domain group, possibly through nested groups, gain local admin access. | Inspect the local membership here; have the authorized AD administrator inspect domain group nesting. |
| `net accounts` without `/domain` | Local account password and lockout settings on this member. | [S016](#s016) and [S019](#s019), plus [MB003](#mb003) if domain policy controls the local settings. |
| A domain user's password requirements | Domain account policy, or an applicable fine-grained password policy. | The domain policy owner. A local `net accounts` change cannot fix this user's domain password policy. |
| A setting that is greyed out or returns after refresh | Often a domain GPO owns it; a local change may not persist. | Find its winning GPO in [MB003](#mb003). |
| A service/task identity, account ending in `$`, or Windows-managed account | It may be needed for a service, scheduled task, managed service account, or machine account. | Identify the dependency before changing membership, password, rights, or enabled status. |

A member server has its own local account database even though it is domain joined. Domain-level account policy can provide local defaults; account policy applied to a member's OU affects that member's **local** accounts, not the passwords of every domain user signing in there. Domain password policy and fine-grained policy belong to the AD workflow. [Microsoft account-policy scope](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj852214%28v%3Dws.11%29).

Keep the current administrator session open. Before removing administrators, changing deny rights, or disabling the built-in Administrator, verify that an **existing approved local recovery administrator** can actually sign in and elevate from the VM console. A cached domain sign-in alone does not prove that the server can reach a DC. Do not invent an extra account unless the README authorizes it.

## 1 · Preparation and recovery

**Time block: 0:00–0:10.**

<a id="s003"></a>
### S003 — Keep a working administrator and console

🟦 **CHECK:**

~~~powershell
whoami.exe
whoami.exe /groups
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
~~~
**Expected:** the last line is `True`; the account is an approved administrator. On Desktop Experience the title normally begins **Administrator**.

🟨 **FIX / DO:** Keep the VM console available and this elevated window open. Test another login using an **existing approved administrator** before changing credentials, admin membership, rights, RDP or firewall. At this member's console, `.\username` selects a local account; `DOMAIN\username` selects a domain account. In a remote prompt, use the explicit server name for a local account. Preserve an existing approved local recovery administrator as well as required domain access. Do not create an unlisted “backup admin.”

🟩 **VERIFY:** A new session can authenticate and elevate.

↩️ **UNDO / RECOVERY:** If it cannot, correct that problem using the still-open authorized session before continuing.

<a id="s004"></a>
### S004 — Save protected, non-overwriting backups

🟦 **CHECK:** Complete S003 first and confirm the intended backup location is `C:\CP-Backup`. If it already exists, preserve its previous exports; inspect the displayed ACL before writing new files. The instructions below retain Administrators and SYSTEM and identify any unrelated explicit grants.

🟨 **FIX / DO — once, in the same elevated PowerShell window:**

~~~powershell
New-Item -ItemType Directory -Path 'C:\CP-Backup' -Force | Out-Null
icacls.exe 'C:\CP-Backup' /inheritance:r /grant:r '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F'
if ($LASTEXITCODE -ne 0) { throw 'Backup-folder permissions failed; stop and inspect.' }
icacls.exe 'C:\CP-Backup'
~~~
**Before writing exports:** the SID grants represent **Administrators** and **SYSTEM**, even on a localized OS. Disabling inheritance and replacing these two grants does **not** remove unrelated explicit grants from a pre-existing folder. In the displayed ACL, identify any explicit grant to an unapproved ordinary user/group. Remove only that entry through **Properties → Security → Advanced**, retaining the two required principals, then rerun icacls. On Core, after identifying the exact unwanted principal, use `icacls.exe 'C:\CP-Backup' /remove:g 'EXACT_UNAPPROVED_PRINCIPAL'` and check again. Confirm your approved elevated admin can access the folder.

**Only after that ACL check passes, create the initial exports:**

~~~powershell
$CPBackup = Join-Path 'C:\CP-Backup' (Get-Date -Format 'yyyyMMdd-HHmmss')
New-Item -ItemType Directory -Path $CPBackup -ErrorAction Stop | Out-Null
secedit.exe /export /cfg "$CPBackup\security-before.inf"
if ($LASTEXITCODE -ne 0) { throw 'Security-policy export failed.' }
netsh.exe advfirewall export "$CPBackup\firewall-before.wfw"
if ($LASTEXITCODE -ne 0) { throw 'Firewall export failed.' }
gpresult.exe /scope computer /h "$CPBackup\computer-policy-before.html"
Get-ChildItem -LiteralPath $CPBackup | Select-Object Name,Length
icacls.exe 'C:\CP-Backup'
$CPBackup
~~~
🟩 **VERIFY:** INF and WFW files exist and have nonzero lengths. Do not put passwords, private keys or backups in a public share. A `gpresult` “no RSoP data” result is not proof that no domain policy applies; follow [MB003](#mb003) to identify this member's winning policy.

Before an individual edit, copy/export that exact file, registry key, ACL, task or GPO to a new file here. Record its original setting. Use the VM's supported snapshot function only if image rules allow it; a domain snapshot is not a routine AD recovery plan.

↩️ **UNDO / RECOVERY:** Restore the **one changed value/object** first. These exports are references, not a reason to import all security policy or replace the whole firewall. Such an import can erase other successful fixes. A configuration export does not back up user data or Active Directory.

<a id="s005"></a>
### S005 — Record required roles and working client tests

🟦 **CHECK:**

~~~powershell
Get-WindowsFeature | Where-Object Installed |
    Format-Table Name,DisplayName,InstallState -AutoSize
Get-CimInstance Win32_Service |
    Select-Object Name,State,StartMode,StartName,PathName |
    Export-Csv "$CPBackup\services-before.csv" -NoTypeInformation
Get-NetTCPConnection -State Listen |
    Sort-Object LocalPort | Format-Table LocalAddress,LocalPort,OwningProcess
Get-NetUDPEndpoint |
    Sort-Object LocalPort | Format-Table LocalAddress,LocalPort,OwningProcess
Get-NetIPConfiguration
~~~
🟨 **FIX / DO:** Match installed roles to the README. Record actual server hostname, domain, IPs, client subnets, URLs, share names and test account names. Keep existing network configuration unless a specific value is wrong.

| Required role | Real test to record now and repeat later |
|---|---|
| Domain membership | Fresh approved domain login, internal DNS/DC locator lookup, time and secure-channel checks in [MB001–MB005](#mb001) |
| DNS | Query a required internal name and an allowed external name through this DNS server |
| DHCP | An approved test client receives its expected subnet, router and DNS options |
| IIS / FTP | Open the expected page / authenticate and list or transfer a permitted test file |
| SMB | Approved ordinary user reads and, when allowed, writes to the named share |
| RDP / WinRM | Fresh authenticated session from an approved management computer |

🟩 **VERIFY:** Each required role has its actual hostname/path, approved account, client location and one successful starting transaction recorded. An installed but unnecessary feature is a finding to inspect in [S040–S041](#s040), not a reason to remove dependencies immediately.

↩️ **UNDO / RECOVERY:** This inventory changes no role, service, listener or network setting. Keep its initial reports. If a later role change fails, use that card’s exact recovery and repeat the recorded client transaction.

### Save member diagnostics after S003–S005

Complete [S003–S005](#s003) first. Use the protected backup location prepared in [S004](#s004). The following creates a subfolder and collects initial diagnostic reports; it does not repair the machine. Run it **once at the start**, so the `before` files remain an initial record.

~~~powershell
if (Test-Path 'C:\CP-Backup\Member\identity-before.txt') {
    Write-Host 'Initial member reports already exist. Keeping them unchanged.'
} else {
    New-Item -ItemType Directory -Path 'C:\CP-Backup\Member' -Force | Out-Null
    Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole | Format-List | Out-File 'C:\CP-Backup\Member\identity-before.txt'
    Get-DnsClientServerAddress | Format-List * | Out-File 'C:\CP-Backup\Member\dns-before.txt'
    gpresult /scope computer /r > 'C:\CP-Backup\Member\gpresult-before.txt'
    gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-before.html'
    net accounts > 'C:\CP-Backup\Member\local-accounts-before.txt'
    auditpol /backup /file:'C:\CP-Backup\Member\audit-before.csv'
}
~~~
Expected: reports exist and each native command reports success. A failed `gpresult` report is a finding; inspect its error in [MB003](#mb003), rather than treating an absent report as a clean policy. These reports describe settings; they do not create a complete AD or GPO backup. Never put passwords, password hashes, or recovery secrets into notes or command arguments.

## 2 · Updates, domain health and local access

**Time block: 0:10–0:50.**

Start updates through the approved source, then inspect domain health before changing domain-dependent access. A failed domain dependency does not authorize a broad domain repair.

<a id="s031"></a>
### S031 — Start trusted Windows security updates early

🟦 **CHECK** / 🟨 **FIX:** Desktop → **Settings → Update & Security → Windows Update** (or **Settings → Windows Update**) → **Check for updates** → install applicable security/cumulative updates through the configured authorized source. Core: run `sconfig` → **Download and Install Updates** → choose appropriate quality updates. Record “restart required.”

Do not switch away from a required WSUS server, install a new Windows release, download a random update script, or reboot while a teammate is changing accounts/roles. If a scan fails, record the exact error, then check [AD DNS client settings](#mb002), [hosts](#s071), clock, disk space and the configured update source.

🟩 **VERIFY:** Update interface/history shows the selected update installed successfully, a fresh check completes, and any required restart is handled at [S092](#s092). `Get-HotFix` is a useful inventory, but its count does not prove every applicable update is installed.

↩️ **UNDO / RECOVERY:** use the specific update's supported uninstall/recovery procedure only if a confirmed regression requires it; avoid broad rollback of successful fixes. [SConfig](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig).


<a id="mb001"></a>
### MB001 — Verify domain membership and test the secure channel

**When:** early in the account block, again after DNS/time repairs, and in the final check.

🟦 **CHECK — read only — safe first check:**

~~~powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
Test-ComputerSecureChannel -Verbose
~~~
**Expected:** the intended domain, `PartOfDomain = True`, `DomainRole = 3`, and the final Boolean `True`. The verbose message should describe a working trust relationship. `False`, an exception, or an unreachable DC needs investigation. Do not run this test on a DC; the cmdlet is intended for members and can give misleading DC results. [Microsoft secure-channel documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel).

If it fails, follow this order:

1. Confirm the adapter is connected and the README's server IP, gateway, and domain are unchanged. Do not unjoin the domain.
2. Complete [MB002](#mb002): use the correct internal DNS servers and resolve the domain's DC locator record.
3. Complete [MB005](#mb005): confirm sensible date/time and the domain time hierarchy.
4. Retest the command above. If a DC is offline or the network is unavailable, record that dependency. Repeated trust repair will not fix it.
5. Only if DNS/time/DC reachability are correct and a broken channel remains, use the targeted repair below **when the README authorizes repairing this computer account and you have a permitted domain credential**. Local administrator access alone does not grant domain repair rights.

🟨 **FIX — conditional repair, never a routine hardening step:**

~~~powershell
$CpMemberRepairCredential = Get-Credential -Message 'Approved domain credential permitted to repair this member computer account'
Test-ComputerSecureChannel -Repair -Credential $CpMemberRepairCredential -Verbose
Remove-Variable CpMemberRepairCredential
Test-ComputerSecureChannel -Verbose
~~~
Enter the username as `DOMAIN\ApprovedAccount` in the credential window. Keep the credential out of command text. The repair changes the machine's trust relationship; it is not a read-only test and has no useful one-click local undo. Do not unjoin/rejoin, delete the AD computer account, or reset unrelated machine accounts as a fallback.

🟩 **VERIFY:** `True`, then a fresh approved domain login and a real required domain transaction, such as opening the authorized share by its DNS name. A successful cached login without a reachable DC is insufficient. If repair fails, preserve the console session, record the exact error, and continue only independent local checks. Have the authorized domain owner address the failing domain dependency.

↩️ **UNDO / RECOVERY:** The secure-channel test changes nothing. The conditional repair has no simple local rollback; if it fails, keep the approved console session, preserve the exact error and use the authorized domain owner’s recovery path. Do not unjoin/rejoin or delete the computer account as a guessed undo.


<a id="mb002"></a>
### MB002 — Use the correct internal AD DNS servers

🟦 **CHECK — read only:**

~~~powershell
Get-NetAdapter | Format-Table Name,InterfaceIndex,Status,MacAddress
Get-DnsClientServerAddress | Format-Table InterfaceAlias,InterfaceIndex,AddressFamily,ServerAddresses -AutoSize
ipconfig /all
$CpMemberDomain = (Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.$CpMemberDomain" -Type SRV
~~~
**Expected:** the active domain-facing adapter uses the README-approved internal DNS server(s), and the SRV lookup returns domain controller names and LDAP port **389**. Record the interface index and original IPv4/IPv6 DNS settings. The index identifies the actual adapter; it is safer than assuming its name is `Ethernet`.

Public DNS such as a home router, `8.8.8.8`, or `1.1.1.1` is not a substitute for the internal AD namespace. Do not add a public resolver as a fallback on the domain adapter. External names should be resolved through the approved internal DNS infrastructure. A DNS service running on this member does not automatically mean its own IP is the right AD DNS server. [Microsoft DNS client recommendations](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings).

🟨 **FIX — easiest GUI method, only if the current value is wrong:**

1. Press **Win+R**, enter `ncpa.cpl`, and press **Enter**.
2. Right-click the adapter shown as connected in the inventory → **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Preserve its current IP address, subnet mask, and gateway. Under DNS, enter the exact approved **Preferred DNS server** and, only if supplied, **Alternate DNS server**. Click **OK**.
5. Inspect IPv6 DNS as well. Preserve working approved IPv6 configuration; do not disable IPv6 to avoid an IPv6 DNS problem.
6. If the README says DNS is supplied by DHCP, retain or restore **Obtain DNS server address automatically** instead of inventing static values.

🟨 **FIX — alternative for a known IPv4 DNS correction; it prompts for real values:**

~~~powershell
$CpMemberIfIndex = [int](Read-Host 'InterfaceIndex of the active domain adapter from Get-NetAdapter')
$CpMemberDns = (Read-Host 'Approved internal IPv4 DNS IPs, separated by commas').Split(',') | ForEach-Object { $_.Trim() }
Get-DnsClientServerAddress -InterfaceIndex $CpMemberIfIndex
Get-DnsClientServerAddress -InterfaceIndex $CpMemberIfIndex -AddressFamily IPv4 | Set-DnsClientServerAddress -ServerAddresses $CpMemberDns
Clear-DnsClientCache
$CpMemberDomain = (Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.$CpMemberDomain" -Type SRV
~~~
Use only the approved DNS addresses for that adapter; do not paste example IPs. Review both address families afterward. A failed name lookup can also indicate an upstream DNS/DC problem, not a need to keep changing the member.

🟩 **VERIFY:** the DNS listing shows the intended servers; the SRV lookup succeeds; a returned DC hostname resolves; [MB001](#mb001) returns `True`; the required website/share still resolves. Use a real DC hostname from the returned records when testing it.

↩️ **UNDO / RECOVERY:** restore the recorded DNS entries through the same adapter dialog. If the adapter previously obtained DNS from DHCP, select automatic DNS again. The equivalent command is `Set-DnsClientServerAddress -InterfaceIndex <the recorded index> -ResetServerAddresses`; replace the bracketed text before use, and use it only for a previously DHCP-managed adapter. Preserve the original static IP/gateway throughout.

<a id="mb005"></a>
### MB005 — Keep member-server time on the domain hierarchy

🟦 **CHECK — read only:**

~~~powershell
Get-Date
Get-Service W32Time
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
~~~
**Expected:** the date/time is plausible, Windows Time can run, configuration normally shows **Type: NT5DS**, the source normally names a domain time source/DC, and status shows a recent successful synchronization. `NT5DS` is the **configuration type**, not the literal hostname expected from `/query /source`. `Local CMOS Clock`, an unsynchronized status, or an unrelated manual internet peer needs investigation. If a VM time provider appears, check the documented lab design and actual domain synchronization before replacing it. [Microsoft Windows Time tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

🟨 **FIX — only for an incorrect local configuration, after DNS works:**

~~~powershell
w32tm /config /syncfromflags:domhier /update
Start-Service W32Time
w32tm /resync /rediscover
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
~~~
If the service is **Disabled**, first inspect its winning policy and original startup type; use **Win+R → `services.msc` → Windows Time → Properties** to restore the intended startup type, normally **Automatic** for a member, then **Start**. Do not keep retrying a resync while DNS, DC connectivity, or UDP 123 access is broken. If output marks the configuration as **Policy**, correct the authorized winning policy in [MB003](#mb003) instead of repeatedly applying a local override.

🟩 **VERIFY:** the member uses the expected domain source, synchronization succeeds, and a domain login and [MB001](#mb001) work. Do not change the PDC emulator's upstream NTP configuration or set this member to be a reliable domain time source. Restore the recorded exact local/GPO setting if an explicitly required custom time arrangement is disrupted.

↩️ **UNDO / RECOVERY:** Restore the recorded exact time source/type or service setting in the same local/GPO owner if a change disrupted a documented required design. Retest synchronization and domain access; do not alter the PDC’s upstream source from this member.


<a id="mb003"></a>
### MB003 — Find the winning GPO before correcting a managed setting

🟦 **CHECK — read only:**

~~~powershell
gpresult /scope computer /r
gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-current.html' /f
Start-Process 'C:\CP-Backup\Member\gpresult-current.html'
~~~
The `/f` refreshes the **current report**, not the initial `before` report. In the HTML report, expand **Computer Details → Settings** and find the relevant policy and **Winning GPO**. `gpresult /r` lists applied and denied GPOs, but that short list alone does not identify every setting's owner. **Win+R → `rsop.msc`** can help inspect effective security settings. [Microsoft `gpresult` reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult).

On an already authorized management workstation with Group Policy Management installed, open **`gpmc.msc` → Forest → Domains → your domain**. Inspect the server's actual OU, **Group Policy Inheritance**, and **Group Policy Results → Group Policy Results Wizard** for this computer. Use **Results**, not a Modeling simulation, to verify what was applied. Do not install RSAT or change AD merely to obtain a report during the round.

For every setting that must change, write down:

| Record | Why it matters |
| --- | --- |
| Exact setting and old/new value | Allows a targeted correction and targeted undo. |
| Winning GPO name **and GUID** | Display names alone are not a reliable identity. |
| Link location, inheritance, security filtering, and any WMI filter | The same GPO can affect other machines and users. |
| Whether the README authorizes changing that source and its affected scope | Admin access to this member is not permission to alter every domain computer. |

🟨 **FIX — choose the correct branch:**

- **Local policy owns it:** use the local GUI card below, then refresh policy and verify it stays changed.
- **An authorized GPO owns it and its affected scope is authorized:** in GPMC, locate that exact object under **Group Policy Objects**, right-click → **Back Up**, save to the approved backup location, and record its original setting. Edit only the intended value in that GPO. Keep its links, inheritance, security filtering, and unrelated settings intact.
- **The winning GPO affects machines outside the permitted scope, or you lack delegated rights:** record the GPO/setting/error and continue other work. A local override may disappear; mark it blocked instead of claiming success. Have the domain-policy operator make the authorized correction.

An unfamiliar GPO, OU, group, or deny entry is not proof of an attack. **Do not delete, unlink, disable, reset, or replace an entire GPO to remove one setting.** Do not run a downloaded baseline across the domain.

🟩 **VERIFY — after a deliberate policy change:**

~~~powershell
gpupdate /target:computer /force
gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-after.html' /f
Start-Process 'C:\CP-Backup\Member\gpresult-after.html'
~~~
Expected: computer policy completes successfully, the intended setting has the correct effective value/owner, and unrelated required GPOs still apply. Refresh can reapply other settings and may report a required sign-out/reboot; keep the recovery session and schedule that during your verification window. Test the affected login/service, then check the setting again. Errors reaching a DC belong in [MB001–MB002](#mb001).

**If a removed administrator reappears:** inspect these two sources in the winning GPO:

- **Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups.** The **Members of this group** list can remove existing members that are absent from the list. **This group is a member of** describes groups to which it is added. Preserve required members rather than replacing the entire list from memory. [Microsoft Restricted Groups behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/description-of-group-policy-restricted-groups).
- **Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups.** Inspect the exact item's action, member additions/removals, and **Delete all member users/groups** checkboxes. A **Replace** or broad membership removal can remove approved access. Inspect preferences directly; a basic RSoP view does not show every preference item. Change only an authorized item after backing up its GPO.

↩️ **UNDO / RECOVERY:** restore the old value in the same owning policy and refresh again. A whole-GPO backup is a fallback for the authorized domain operator; restoring it can overwrite other concurrent changes. Do not import an old merged security template or reset all local policy to repair one value.

<a id="s032"></a>
### S032 — Keep automatic updates configured

🟦 **CHECK:** Complete [MB003](#mb003) before changing this policy. In its authorized owning local/domain GPO, **Computer Configuration → Administrative Templates → Windows Components → Windows Update**. Newer templates place **Configure Automatic Updates** under **Manage end user experience**. Inspect:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
~~~
🟨 **FIX — if the README has no schedule and no working managed schedule already exists:** **Configure Automatic Updates = Enabled → 4 - Auto download and schedule the install → Every day → 03:00**. Keep intended WSUS/intranet update URL. Where available, **No auto-restart with logged on users for scheduled automatic updates installations = Enabled**. Do not weaken an existing enforced deadline or assume this option cancels every restart policy.

🟩 **VERIFY:** Refresh computer policy, reopen Group Policy Results and check Windows Update for intended management source/schedule. A local registry value can be overridden.

↩️ **UNDO / RECOVERY:** restore the one prior policy choice and schedule. [Windows Server update policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/4-configure-group-policy-settings-for-automatic-updates).

<a id="s006"></a>
### S006 — Inventory local users without confusing them with AD users

**GUI:** **Win+R → `lusrmgr.msc` → Users**. Open each relevant user's **Properties** and record whether it is disabled, its group memberships, and its purpose.

🟦 **CHECK — read only:**

~~~powershell
Get-LocalUser | Sort-Object Name | Format-Table Name,Enabled,PasswordRequired,PasswordExpires,LastLogon,SID -AutoSize
Get-CimInstance Win32_Service | Select-Object Name,State,StartMode,StartName | Sort-Object StartName
Get-ScheduledTask | Select-Object TaskPath,TaskName,@{Name='RunAs';Expression={$_.Principal.UserId}}
~~~
Classify each local account as **approved human**, **approved service/recovery**, **Windows-managed**, or **confirmed unauthorized**. Compare with the README's scope: a list of domain users does not automatically declare every Windows-managed local account unauthorized. `DefaultAccount`, `WDAGUtilityAccount` when present, and similarly managed accounts need identification. A missing `LastLogon` or blank expiration timestamp alone does not prove misuse. [Microsoft local-account reference](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts).

For approved ordinary local humans, inspect **Properties** for **Password never expires**, **User cannot change password**, and **User must change password at next logon**. Correct a planted exception only when it conflicts with the README/selected policy. Preserve documented service-account requirements. `PasswordExpires` is a date or empty value, not a switch to set directly.

🟨 **FIX — enable an existing approved local human only when the README says it must be usable:** first confirm its exact local identity, intended groups, and approved password. In **`lusrmgr.msc` → Users → exact user → Properties**, clear **Account is disabled → Apply → OK**. Do not enable every disabled account or a Windows-managed/service account from this human-user instruction.

**PowerShell alternative — inspect first:**

~~~powershell
$CpMemberEnableName = Read-Host 'Exact approved LOCAL human username that must be enabled'
Get-LocalUser -Name $CpMemberEnableName -ErrorAction Stop | Format-List Name,Enabled,SID,Description
~~~
After confirming that displayed identity, run in the same window:

~~~powershell
Enable-LocalUser -Name $CpMemberEnableName -ErrorAction Stop
Get-LocalUser -Name $CpMemberEnableName | Format-Table Name,Enabled,SID
~~~
🟨 **FIX — create a missing local human only if the README explicitly requires a LOCAL account that is absent from the inventory:** a missing `DOMAIN\User` must be handled by the authorized domain operator. Never create a same-named local substitute to work around domain login, DNS, or trust problems.

1. Open **`lusrmgr.msc` → Users → right-click the empty list area → New User**.
2. Enter the exact required **User name**, then the approved strong password and confirmation. Follow a protected/required credential from the README; otherwise choose a unique password meeting the effective local policy.
3. Set **User must change password at next logon** only when required. For an ordinary human, leave **User cannot change password** and **Password never expires** unchecked unless the README specifies an exception. Leave **Account is disabled** unchecked only when this account is meant to be active.
4. Click **Create → Close**. Open the new user's **Properties → Member Of** and confirm ordinary **Users** membership. Add only additional groups explicitly required by the README through **Groups → exact group → Properties → Add → Locations → this computer → exact username → Check Names → OK**. Do not add Administrators by default.

**PowerShell alternative — one explicitly required missing LOCAL human:** this creates the account enabled. If the README requires it to start disabled, add `-Disabled` to `New-LocalUser` before running the block.

~~~powershell
$CpMemberNewName = Read-Host 'Exact missing LOCAL username explicitly required by the README'
$CpMemberNewPassword = Read-Host 'Approved strong password for this new local human' -AsSecureString
New-LocalUser -Name $CpMemberNewName -Password $CpMemberNewPassword -ErrorAction Stop
Remove-Variable CpMemberNewPassword
~~~
Proceed only after creation succeeds. This creates an ordinary local account; add its ordinary Users membership with the localized built-in group selected by SID:

~~~powershell
$CpMemberUsers = Get-LocalGroup -SID 'S-1-5-32-545'
Add-LocalGroupMember -Group $CpMemberUsers -Member "$env:COMPUTERNAME\$CpMemberNewName" -ErrorAction Stop
Get-LocalUser -Name $CpMemberNewName | Format-Table Name,Enabled,SID
Get-LocalGroupMember -Group $CpMemberUsers | Format-Table Name,SID -AutoSize
~~~
If any command fails, inspect the exact error; do not create another username or add a domain identity as a substitute. The creation command does not set **User must change password at next logon**; set that only when required through the account's GUI properties or the already authorized management path. [Microsoft local-user creation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser?view=powershell-5.1); [enabling an existing local user](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/enable-localuser?view=powershell-5.1).

🟩 **VERIFY:** every local identity has a reason to exist or an explicit action in your notes. Confirm whether each username you plan to change is `SERVERNAME\User` or `DOMAIN\User`. Test a fresh login as any approved account you enabled/created, using `.\User` at this server's console or `SERVERNAME\User` in a remote credential prompt, and confirm only its intended rights. Keep the recovery session open. Then continue to the matching card below.

↩️ **UNDO / RECOVERY:** if you enabled the wrong account, restore its recorded disabled status through **Properties → Account is disabled**. If you created the wrong account, disable that exact new account using [S007](#s007), then review its dependencies before any required deletion. Recreating a deleted name does not recover the original SID.

<a id="s007"></a>
### S007 — Disable one confirmed unauthorized local user

🟦 **CHECK — before changing it:** finish any existing question that depends on the account/files. Check [S006](#s006) for a service/task dependency, ensure it is not your current account, and preserve the verified recovery administrator. This card does not delete AD users.

🟨 **FIX — GUI:** **`lusrmgr.msc` → Users → exact user → Properties → check Account is disabled → Apply → OK**.

🟦 **CHECK — PowerShell target inspection, one exact local name:**

~~~powershell
$CpMemberUser = Read-Host 'Exact unauthorized LOCAL username to disable; do not enter DOMAIN\user'
Get-LocalUser -Name $CpMemberUser -ErrorAction Stop | Format-Table Name,Enabled,SID
~~~
🟨 **FIX:** Check that displayed identity before pasting the disable block in the **same window**:

~~~powershell
Disable-LocalUser -Name $CpMemberUser -ErrorAction Stop
Get-LocalUser -Name $CpMemberUser | Format-Table Name,Enabled,SID
~~~
**Expected:** `Enabled = False`. Disabling preserves the profile and is easier to reverse. If the README explicitly requires deletion, complete the needed evidence review first; then use **Users → exact disabled user → Delete**. Deleting an account discards its SID, so recreating the same name does not restore its old access. Do not batch-delete users or profiles.

🟩 **VERIFY:** the approved accounts still log in; required services/tasks still run. If an unauthorized account has an existing logged-on session, disabling it does not by itself remove that session's token. Review **Task Manager → Users** and sign off only the confirmed unauthorized session after preserving needed evidence.

↩️ **UNDO / RECOVERY:** for an account disabled by mistake, **Properties → clear Account is disabled**, or `Enable-LocalUser -Name $CpMemberUser` in the same window. Restore only the previously approved state. A deletion cannot be undone by enabling the old name.

<a id="mb004"></a>
### MB004 — Check domain groups that grant local administrator access

Use this together with [S008](#s008); one inspected membership list satisfies both cards.

🟦 **CHECK — read only — language-independent built-in Administrators SID:**

~~~powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
$CpMemberAdmins | Format-Table Name,SID
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource,SID -AutoSize
~~~
**Expected:** only the approved local recovery/admin accounts and approved domain users/groups. `DOMAIN\Domain Admins` can be legitimate; do not remove it merely because it is a domain group. Broad groups such as **Domain Users**, **Authenticated Users**, or **Everyone** granting local admin require explicit justification. Match the domain and SID as well as the display name.

The list shows **direct members**, not all people hidden inside nested domain groups. If the README names allowed administrators individually, have the authorized AD operator expand each approved domain group in **Active Directory Users and Computers → group Properties → Members** and check nested groups. If the ActiveDirectory module already exists and directory reads are allowed, this read-only alternative shows recursive leaf members:

~~~powershell
$CpMemberDomainGroupSid = Read-Host 'SID of the approved DOMAIN group from the membership inventory'
Get-ADGroupMember -Identity $CpMemberDomainGroupSid -Recursive | Select-Object Name,SamAccountName,ObjectClass
~~~
Use a domain group SID, not a local group SID or an unqualified display name. Do not install the module just for this optional read. Removing someone from a domain group would affect other systems; this member guide changes only its **local** group memberships. An unresolved SID or lookup error is a reason to investigate connectivity and provenance, not to delete every unknown SID.

🟨 **FIX:** remove the exact unauthorized **local group membership** using [S008](#s008). If Restricted Groups or a preference item supplies it, correct the authorized source with [MB003](#mb003) so it does not return.

🟩 **VERIFY:** repeat the list after `gpupdate /target:computer /force`. Confirm approved administrators can elevate in a fresh session and an approved ordinary domain user is not an administrator. Existing sessions may keep an old access token until sign-out; do not judge removal solely from an already-open elevated window.

↩️ **UNDO / RECOVERY:** Restore only a mistakenly removed approved local membership through [S008](#s008), or restore the exact authorized GPO item through [MB003](#mb003) if policy supplies it. Retest fresh approved administrator and ordinary-user access.

<a id="s008"></a>
### S008 — Correct local Administrators membership

Read [MB004](#mb004) first for domain groups and policy-supplied membership. Record the exact members before removal.

**GUI:** **`lusrmgr.msc` → Groups → Administrators → Properties**. On a non-English image, use the group name returned by its SID below.

🟦 **CHECK — read only:**

~~~powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource,SID -AutoSize
~~~
🟨 **FIX:** select one confirmed unauthorized member → **Remove → Apply**. Preserve the required domain administrators and the existing approved local recovery admin. Removing an entry from Administrators does not delete the user and does not remove unrelated memberships.

🟨 **FIX — alternative after matching the exact inventory entry:**

~~~powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
$CpMemberPrincipal = Read-Host 'Exact unauthorized member as shown above: COMPUTER\User or DOMAIN\Group'
Remove-LocalGroupMember -Group $CpMemberAdmins -Member $CpMemberPrincipal -ErrorAction Stop
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
~~~
Do not remove an entire approved domain group just because one of its nested users is unauthorized. Record the domain-group issue for the authorized domain operator. If the membership returns on refresh, fix its source using [MB003](#mb003).

🟩 **VERIFY:** approved admins elevate in a fresh session. For an existing approved ordinary user, open a fresh non-elevated command prompt and run `whoami /groups`; it should not show Administrators membership. An admin's normal filtered UAC token can show Administrators as **deny only**, so that output is not proof the person has lost administrator membership. Match the intended ordinary identity and its actual group list.

↩️ **UNDO / RECOVERY:** **Administrators → Add → enter the exact previously approved principal → Check Names → OK**. If needed, select **Locations** to choose this computer for a local user or the domain for a domain user. Restore the owning GPO's prior membership instead if policy controls it.


<a id="s009"></a>
### S009 — Review Remote Desktop Users and Backup Operators

🟦 **CHECK — read only:**

~~~powershell
$CpMemberRdp = Get-LocalGroup -SID 'S-1-5-32-555'
$CpMemberBackup = Get-LocalGroup -SID 'S-1-5-32-551'
Get-LocalGroupMember -Group $CpMemberRdp | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
Get-LocalGroupMember -Group $CpMemberBackup | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
~~~
**Expected:** Remote Desktop Users contains only approved RDP users/groups; Backup Operators contains only required, approved backup operators. An empty group can be correct when no such access is required. Do not add **Domain Users** to make an individual RDP test pass. Backup rights can bypass normal file access checks, so this is a privileged group, not a convenient way to grant access to one folder.

🟨 **FIX — GUI:** **`lusrmgr.msc` → Groups → the exact group → Properties → select the unauthorized member → Remove → Apply**. Use the localized names returned above. Preserve required service/backup identities. For adding an approved RDP user, use **Add → Locations → correct computer/domain → type the exact account → Check Names → OK**.

RDP also requires the **Allow log on through Remote Desktop Services** right, no applicable **Deny** right, the RDP service/setting, and a working firewall rule. Administrators can have RDP rights without appearing in Remote Desktop Users. Check [S024](#s024) and [S035](#s035); group membership alone does not prove RDP works.

🟩 **VERIFY:** use a fresh RDP connection as the approved account from the approved client if RDP is required. Confirm the required backup task completes or has the expected access. If neither feature is required, confirm it remains restricted and record N/A for the client transaction. Recheck membership after Group Policy refresh.

↩️ **UNDO / RECOVERY:** re-add only the exact removed approved principal to its original group, or restore the membership in its authorized owning GPO. Never add broad groups as a repair shortcut.

<a id="s010"></a>
### S010 — Identify renamed Guest and Administrator by SID

Names can be changed. The local built-in Administrator ends in **`-500`**; Guest ends in **`-501`**.

🟦 **CHECK — read only:**

~~~powershell
Get-LocalUser | Where-Object { $_.SID.Value -match '-(500|501)$' } | Format-Table Name,Enabled,PasswordRequired,SID -AutoSize
~~~
🟨 **FIX — disable Guest unless the README explicitly requires it:**

~~~powershell
$CpMemberGuest = Get-LocalUser | Where-Object { $_.SID.Value -match '-501$' }
$CpMemberGuest | Disable-LocalUser
Get-LocalUser -SID $CpMemberGuest.SID | Format-Table Name,Enabled,SID
~~~
In the GUI, use the actual name found by the SID, then **Properties → Account is disabled**. Expected: Guest `Enabled = False`. Do not create or rename another user to mimic a missing built-in account.

For the `-500` Administrator, follow the README. First verify a **different approved local administrator** can sign in and elevate from the console; then disable the built-in account only if authorized. Keep a permitted recovery path if domain trust fails. Microsoft specifically notes the importance of another local administrator before disabling it. [Administrator account status](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/accounts-administrator-account-status).

🟩 **VERIFY:** Guest is disabled where required, the chosen approved local administrator works, and the built-in Administrator has the intended status after policy refresh. If a built-in account was disabled by mistake, restore its recorded status through **Properties** in the still-open approved admin session.

↩️ **UNDO / RECOVERY:** Restore only the recorded status of a built-in account changed by mistake, using its actual RID-identified name in Properties from the retained approved admin session. Keep Guest disabled unless its previous enabled state was explicitly required.

## 3 · Effective policy, passwords and auditing

**Time block: 0:50–1:30.**

Use the README values and the winning-policy procedure in [MB003](#mb003). When the README is silent, the worked local-account example is **14 characters / 24 remembered / 90-day maximum / 1-day minimum / complexity enabled / reversible encryption disabled**, with lockout **10 attempts / 15-minute duration / 15-minute reset**. Keep stronger compatible existing settings and required service-account exceptions.

<a id="s016"></a>
### S016 — Local password policy: exact GUI path and values

🟦 **CHECK — read only:** run `net accounts`, then **Win+R → `secpol.msc` → Account Policies → Password Policy**. Record the current values before editing. `net accounts` does not display every GUI option, including complexity and reversible encryption.

| Setting in Password Policy | Worked example | What to check |
| --- | --- | --- |
| Enforce password history | **24 passwords remembered** | Prevent ordinary humans from immediately reusing recent passwords. |
| Maximum password age | **90 days** | README-specific; do not replace an explicitly managed service-account policy. |
| Minimum password age | **1 day** | Prevent repeated cycling through password history. It can prevent an ordinary user from changing again immediately. |
| Minimum password length | **14 characters** | Keep a stronger compatible current length. Do not lower it to match this example. |
| Password must meet complexity requirements | **Enabled** | Windows checks name-related restrictions and characters from at least three categories; it does not simply require all four of uppercase/lowercase/digit/symbol. |
| Store passwords using reversible encryption | **Disabled** | A change does not retroactively rewrite an existing password; follow required password-change instructions. |

🟨 **FIX — GUI, preferred:** double-click each setting that needs correction → enter the intended value or select **Enabled/Disabled** → **Apply → OK**. If domain policy controls it, edit only its authorized owner in [MB003](#mb003). Do not remove the server from the domain to make a local field editable.

🟨 **FIX — optional alternative for the four numeric local settings, only if all four values below are your intended policy:**

~~~powershell
net accounts /minpwlen:14 /maxpwage:90 /minpwage:1 /uniquepw:24
net accounts
~~~
This command does **not** enable complexity or disable reversible encryption; use the GUI for those. Do not add `/domain`. The command's target is the local account policy, and an applied domain GPO can overwrite it. [Microsoft net-accounts reference](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/net-commands-on-operating-systems); [Microsoft complexity behavior](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements).

**Server Core scope check:** use the method below only when [MB003](#mb003) confirms that **local policy owns all six settings**. If a domain GPO owns a setting, use the already authorized remote GPMC path in MB003 to edit that exact winning GPO within its permitted scope. Do not apply this local template as an override. If authorized management is unavailable, record the exact blocked setting and continue other applicable work.

🟦 **CHECK — preserve the original local account settings before the Core change:**

~~~powershell
if (Test-Path 'C:\CP-Backup\member-password-before.inf') {
    Write-Warning 'Original member password-policy backup exists; keeping it unchanged.'
} else {
    secedit /export /cfg C:\CP-Backup\member-password-before.inf /areas SECURITYPOLICY
    if ($LASTEXITCODE -ne 0) { throw 'Password-policy export failed. Stop this change and inspect the error.' }
}
~~~
🟨 **FIX — local-owned Server Core alternative for all six settings:** after preserving the before export above, edit the six values in this small template to match the README. Use this instead of the GUI, not in addition to a different policy. The file contains only these password fields; never use a generic full-policy reset template.

~~~powershell
@'
[Unicode]
Unicode=yes
[Version]
signature="$CHICAGO$"
Revision=1
[System Access]
MinimumPasswordAge=1
MaximumPasswordAge=90
MinimumPasswordLength=14
PasswordComplexity=1
PasswordHistorySize=24
ClearTextPassword=0
'@ | Set-Content -Path C:\CP-Backup\member-password-change.inf -Encoding Unicode
secedit /validate C:\CP-Backup\member-password-change.inf
~~~
Proceed only if validation succeeds. Apply the reviewed template to a dedicated database:

~~~powershell
secedit /configure /db C:\CP-Backup\member-password-change.sdb /cfg C:\CP-Backup\member-password-change.inf /overwrite /areas SECURITYPOLICY /log C:\CP-Backup\member-password-change.log
~~~
If **validation fails**, do not run the configuration command; correct the stated template error first. If **configuration fails**, some fields may already have changed: export/read back the six values using VERIFY below, inspect `member-password-change.log`, and restore only the affected original values through the small template as described in UNDO. A failed configuration command is not an automatic rollback. Do not reset all local security settings to get around the error. Microsoft documents the [configuration areas and `/overwrite` behavior](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit-configure).

🟩 **VERIFY — on Desktop Experience reopen the six entries; for the local-owned Core method read back all six fields:**

~~~powershell
net accounts
secedit /export /cfg C:\CP-Backup\member-password-after.inf /areas SECURITYPOLICY
Select-String -Path C:\CP-Backup\member-password-after.inf -Pattern '^(MinimumPasswordAge|MaximumPasswordAge|MinimumPasswordLength|PasswordComplexity|PasswordHistorySize|ClearTextPassword)\s*='
~~~
For the example, expect `1, 90, 14, 1, 24, 0` against the matching names. Refresh computer policy with `gpupdate /target:computer /force`, repeat the readback, and confirm the values persist. If they change, use [MB003](#mb003) to resolve the winning policy instead of repeatedly forcing local settings. A successful domain password change does not test this member's local account policy. Verify a required password change under S020. A permitted administrative reset is not proof that an ordinary user's password-history/minimum-age restrictions work. Do not create an unapproved test account or deliberately weaken an existing password for a test.

↩️ **UNDO / RECOVERY:** restore only the affected settings to the recorded values in the GUI. On Core, edit the six fields in the small template to their original values from `member-password-before.inf`, validate, apply it again, and re-export. Do not import the full before export: that could revert unrelated good changes. Restoring policy does not restore anyone's old password.

If the README specifies a required credential that conflicts with a proposed example, follow that image's instructions and record the conflict. Do not silently weaken unrelated settings.

<a id="s020"></a>
### S020 — Change only the required account passwords, using a masked prompt

🟦 **CHECK:** First identify whether the target is local or domain. **This card changes local passwords only.** A domain account, group-managed service account, service identity, or IIS application-pool identity needs the appropriate authorized owner/workflow.

Before a local reset, check the service/task inventory in [S006](#s006). Resetting a service password without updating its service/task credential can stop a required role. An administrative password reset can also make some EFS-encrypted files and protected stored credentials inaccessible; use the user's normal **Ctrl+Alt+Delete → Change a password** when the old password is known and that preserves needed access. Do not reset an account solely to generate an audit event. [Microsoft documents the protected-data risk of administrative password resets.](https://learn.microsoft.com/en-us/windows/win32/seccrypto/example-c-program-using-cryptprotectdata)

**If the README gives a required password, use that exact value.** Otherwise use a strong unique password that meets the effective policy and keep it only in the approved team password handoff. Do not paste a password from an online example or reuse a published guide password. Set policy in [S016](#s016)/[S019](#s019) first when practical; if an exposed human password needs immediate replacement, use one that meets the intended policy and verify after policy changes.

🟨 **FIX — local reset with a hidden password prompt:**

~~~powershell
$CpMemberUser = Read-Host 'Exact approved LOCAL username whose password must be changed'
Get-LocalUser -Name $CpMemberUser -ErrorAction Stop | Format-Table Name,Enabled,SID
~~~
Check the identity, then paste in the same window:

~~~powershell
$CpMemberPassword = Read-Host 'Enter the approved new password; input is hidden' -AsSecureString
Set-LocalUser -Name $CpMemberUser -Password $CpMemberPassword -ErrorAction Stop
Remove-Variable CpMemberPassword
~~~
**GUI alternative:** **`lusrmgr.msc` → Users → right-click exact user → Set Password**. Read the reset warning, and proceed only after checking the dependencies above. Enter and confirm the approved new password. Set **User must change password at next logon** only when the README requires it; this can interfere with service and some RDP logons. Preserve documented service-account password exceptions.

For an **ordinary local human** whose README requires normal password aging and self-service changes, open **Users → exact user → Properties** and clear **Password never expires** and **User cannot change password**. Do not apply those flags to a documented service identity. In the same PowerShell window, the equivalent is:

~~~powershell
$CpMemberUser = Read-Host 'Exact approved LOCAL human username whose password flags need correction'
Set-LocalUser -Name $CpMemberUser -PasswordNeverExpires $false -UserMayChangePassword $true -ErrorAction Stop
Get-LocalUser -Name $CpMemberUser | Format-List Name,PasswordRequired,PasswordLastSet,PasswordExpires,UserMayChangePassword
~~~
If the README requires a password-required account and that last output says `PasswordRequired = False`, set the flag for that exact inspected local user with `net user "$CpMemberUser" /passwordreq:yes`. This flag does not create a password or prove that the old password was strong. `Set-LocalUser` has no `-PasswordRequired` switch. [Microsoft Set-LocalUser parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/set-localuser?view=powershell-5.1).

🟩 **VERIFY:** use the approved account for a fresh login at the console; confirm its expected rights and needed resource access. Keep the original administrator session open during the test. Verify any service/task whose credential was intentionally updated. A command that reports success is not a login test. If a new password is rejected, inspect effective length/complexity/history/minimum-age rules; do not weaken policy to accept a weak password. A lost password is not recovered from these reports; use the authorized reset/recovery process.

↩️ **UNDO / RECOVERY:** Restore a changed account-option checkbox to its recorded state if it was wrong. Password resets do not reveal the old password; a further authorized reset and an update to the exact dependent service/task credential may be needed. Keep the verified recovery session until the new login works.


<a id="s019"></a>
### S019 — Local lockout policy: keep threshold, duration, and reset consistent

🟦 **CHECK — GUI:** **`secpol.msc` → Account Policies → Account Lockout Policy**. These are local-account settings on the member. Do not edit domain account lockout through this machine's local policy.

| Setting | Worked example when README is silent |
| --- | --- |
| Account lockout threshold | **10 invalid logon attempts** |
| Account lockout duration | **15 minutes** |
| Reset account lockout counter after | **15 minutes** |

🟨 **FIX — GUI:** set threshold first. If Windows proposes matching duration/reset values, read the dialog and then explicitly set all three intended values. Duration must be at least the reset-counter interval. Do not use duration **0** unless the README specifically wants manual administrative unlock; it means the account stays locked until unlocked. Newer builds may show an additional Administrator-account lockout option; do not invent a matching option on older builds, and preserve the working recovery plan.

🟨 **FIX — optional command alternative for this exact worked example:**

~~~powershell
net accounts /lockoutthreshold:10 /lockoutduration:15 /lockoutwindow:15
net accounts
~~~
If the command rejects an existing policy combination, use the GUI to set the three values consistently. Do not set a zero threshold to bypass a troublesome lockout. Inspect repeated failures from a service/task using an outdated password instead.

🟩 **VERIFY:** `net accounts` displays the intended threshold, duration, and observation window after policy refresh. Review the GUI if a field is managed. **Do not deliberately exhaust login attempts on your administrator or a service account.** Check a normal successful login with correct credentials instead.

↩️ **UNDO / RECOVERY:** restore the previous specific policy values if you accidentally changed the wrong scope. For an approved local user locked out during a legitimate test, stop the failing retry source; wait for the configured duration or use the approved admin's **`lusrmgr.msc` → user Properties → clear Account is locked out**, when that box is available. Domain lockouts require the authorized domain workflow, not local-user editing.

<a id="s022"></a>
### S022 — Enable useful advanced auditing and prove an event appears

🟦 **CHECK — read only:**

~~~powershell
auditpol /get /category:*
~~~
Use **`secpol.msc` → Advanced Audit Policy Configuration → System Audit Policies**. In a domain GPO, the path is **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**. Check the winning GPO first.

🟨 **FIX — a focused worked baseline when the README does not specify otherwise:**

| Category → subcategory | Configure these audit events |
| --- | --- |
| Account Logon → Audit Credential Validation | **Success and Failure** |
| Logon/Logoff → Audit Logon | **Success and Failure** |
| Logon/Logoff → Audit Special Logon | **Success** |
| Account Management → Audit User Account Management | **Success and Failure** |
| Account Management → Audit Security Group Management | **Success and Failure** |
| Policy Change → Audit Audit Policy Change | **Success and Failure** |
| System → Audit Security System Extension | **Success and Failure** |
| System → Audit System Integrity | **Success and Failure** |

Double-click the exact subcategory, select **Configure the following audit events**, check the requested boxes, and **Apply**. Some subcategories do not generate every kind of failure event; the setting alone is not evidence an event occurred. Add any explicitly requested file/process auditing through the appropriate card on this page; do not enable every high-volume category without a requirement.

Also open **Local Policies → Security Options → Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings** → **Enabled**. Use advanced policy consistently rather than toggling the old broad **Local Policies → Audit Policy** categories afterward. [Microsoft advanced-policy precedence](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/audit-force-audit-policy-subcategory-settings-to-override).

🟨 **FIX — English-language command alternative, only for local-owned settings:**

~~~powershell
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Special Logon" /success:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable /failure:enable
auditpol /set /subcategory:"Security System Extension" /success:enable /failure:enable
auditpol /set /subcategory:"System Integrity" /success:enable /failure:enable
~~~
On a non-English image, use the GUI or the exact localized subcategory names printed by `auditpol /list /subcategory:*`. These commands are not a replacement for correcting an authorized GPO that owns the setting.

🟩 **VERIFY:** refresh policy, repeat `auditpol /get /category:*`, and check **Event Viewer → Windows Logs → Security → Filter Current Log**. A fresh approved local/domain login to this server should produce a recent **4624** with the intended account and appropriate logon type; a legitimate recent password/account/group change may produce related events. Do not force a lockout or change a password just to manufacture evidence. Keep logs; do not clear them. [S074](#s074) covers retention.

↩️ **UNDO / RECOVERY:** revert the individual subcategory in the same policy source. The initial `audit-before.csv` is a full audit-policy backup; restoring it would undo other audit improvements, so use that only for an authorized full rollback, not for one incorrect checkbox.

<a id="s024"></a>
### S024 — Correct User Rights Assignment without breaking logons or services

🟦 **CHECK — GUI:** **`secpol.msc` → Local Policies → User Rights Assignment**. Use [MB003](#mb003) to identify domain-controlled settings. A user right is different from membership in Administrators and different from a folder permission.

**Record the whole existing list before editing a right.** The table gives an ordinary member-server starting point, not permission to overwrite an application-specific list. Required service identities, managed accounts, and domain management groups must be understood first.

| Exact right | Normal starting expectation / action |
| --- | --- |
| **Act as part of the operating system** | **No explicitly assigned users/groups** on an ordinary member. Do not add Administrators or SYSTEM to make a list look secure. LocalSystem does not need an explicit entry. |
| **Debug programs** | Normally **Administrators**. Remove a confirmed planted ordinary user/group; preserve a documented application exception only when authorized. |
| **Load and unload device drivers** | Normally **Administrators**; do not grant broad ordinary-user groups. |
| **Take ownership of files or other objects** | Normally **Administrators**. This is not needed for routine access to one shared folder. |
| **Back up files and directories / Restore files and directories** | Normally **Administrators** plus authorized **Backup Operators** or the exact required backup identity. Check the real backup dependency first. |
| **Log on as a service** | Exact required service identities and platform-managed entries. Do not add every administrator or ordinary user as a generic baseline. |
| **Log on as a batch job** | Exact required scheduled-task identities and any documented legitimate default/operator entries. Preserve working approved tasks. |
| **Allow log on locally** | Approved console users/administrators; preserve the verified local recovery account's access. |
| **Allow log on through Remote Desktop Services** | Normally **Administrators** and approved **Remote Desktop Users** when RDP is required. |
| **Access this computer from the network** | Preserve the groups that required SMB, application, and management clients use. Do not reduce it to Administrators on a file/application server without checking the client role. |
| **Deny log on locally / through Remote Desktop Services / as a service / as a batch job / Deny access to this computer from the network** | Inspect each exact deny list for conflicts with approved people/services. An applicable deny overrides an allow. Do not add broad **Users**, **Domain Users**, **Authenticated Users**, or **Everyone** as a shortcut. |

The first row is deliberate: **Act as part of the operating system is not a normal administrator right.** Microsoft recommends not assigning it to ordinary users or administrators. [Microsoft `SeTcbPrivilege` guidance](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system).

🟨 **FIX — one right at a time:**

1. Double-click the right to correct; record its current principals.
2. If the needed approved entry is missing, choose **Add User or Group → Locations** and select this computer or the domain as appropriate. Enter the exact principal → **Check Names → OK**.
3. Select only the confirmed unauthorized entry → **Remove → Apply**. Do not clear a whole service/task or network list from a generic checklist.
4. For an unintended deny, remove that exact conflicting entry in the owning policy. Adding another allow does not defeat the deny.
5. Refresh computer policy, then check that the effective list persists. Changing a right may require a fresh logon/service restart to receive a new token; plan that test without ending your recovery session.

For a local administrator who cannot RDP, inspect both **Allow** and **Deny log on through Remote Desktop Services**. A deny for a group that includes local accounts can intentionally block local-account network access even if RDP is otherwise enabled; preserve the README's approved login design and use the intended domain account. Do not remove an entire protective deny list just to make an unapproved account work.

🟩 **VERIFY:** test approved console login, required RDP, the required share/application transaction, and the service/task affected by the changed right. Run a client test under the intended ordinary user, not only the administrator. If it fails, restore the original exact principal list in the owning policy and refresh before trying a different change.

↩️ **UNDO / RECOVERY:** If a changed right breaks required access, restore its complete recorded principal list in the same policy owner, refresh policy, then perform the affected fresh login/service test. Do not import a whole security template or grant a broad group as a shortcut.


<a id="s025"></a>
### S025 — Set useful security options and verify their owner

🟦 **CHECK — GUI:** **`secpol.msc` → Local Policies → Security Options**. Record the old value and winning GPO for each change. The following are useful member-server checks when compatible with the image; follow a specific README requirement first.

| Exact setting | Intended value / condition |
| --- | --- |
| Accounts: Guest account status | **Disabled** unless explicitly required; identify the actual account by RID in [S010](#s010). |
| Accounts: Limit local account use of blank passwords to console logon only | **Enabled**. Also fix required local human passwords; this option does not itself set a password. |
| Interactive logon: Do not require CTRL+ALT+DEL | **Disabled**. On a VM use the hypervisor's **Send Ctrl+Alt+Delete** command when signing in. |
| Interactive logon: Machine inactivity limit | Worked example **900 seconds (15 minutes)** if the README is silent; keep a stronger compatible limit. Follow [S078](#s078) once; record the required restart and verify the actual idle timeout afterward. |
| Network access: Allow anonymous SID/Name translation | **Disabled**. |
| Network access: Do not allow anonymous enumeration of SAM accounts | **Enabled**. |
| Network access: Do not allow anonymous enumeration of SAM accounts and shares | **Enabled**, after confirming no required anonymous legacy application. |
| Network access: Let Everyone permissions apply to anonymous users | **Disabled**. |
| Network access: Sharing and security model for local accounts | **Classic — local users authenticate as themselves** for required authenticated local-account access; do not switch a member to Guest-only. |
| Network security: Do not store LAN Manager hash value on next password change | **Enabled**. The name matters: existing affected credentials require the approved subsequent password change. |
| Network security: LAN Manager authentication level | **Send NTLMv2 response only. Refuse LM & NTLM** when the README/required clients support it. Keep a documented necessary compatibility setting until the required client path is tested. This is not a blanket ban on all NTLM, including NTLMv2. |
| Shutdown: Allow system to be shut down without having to log on | **Disabled** unless specifically required. |

UAC/elevation settings are in [S021](#s021); SMB signing is in [S057](#s057). Use those exact cards rather than changing the same setting twice. Do not enable an **all NTLM deny**, mandatory LDAP/TLS changes, or unrelated authentication restrictions merely because a stricter name sounds better. Member applications can depend on domain authentication paths that need a real client test. [Microsoft LAN Manager authentication levels](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level).

🟨 **FIX:** double-click the specific local-owned setting → select its intended option/value → **Apply → OK**. For domain-managed settings, edit only the authorized winning GPO as described in [MB003](#mb003). Do not blindly apply a full security template.

🟩 **VERIFY:** `gpupdate /target:computer /force`, reopen the setting, regenerate the result report, and test the affected login/share/application. For **Machine inactivity limit**, [Microsoft requires a restart for the changed policy to become effective](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit). Record that pending restart and use [S078](#s078) and [S092](#s092) to schedule it with recovery time. After the restart, leave an approved interactive session idle for its configured interval while doing other work outside that session; confirm it locks automatically and requires the approved credentials to unlock. A manual **Win+L** test alone proves neither the idle timeout nor adoption of the changed policy. Start this test early enough to observe the full interval. A new authentication failure after a single option change is a reason to restore that recorded value and investigate client compatibility.

↩️ **UNDO / RECOVERY:** Restore only the last relevant security option in its owning policy and retest the failed login/share/application. If the option requires a restart, record and complete that requirement with recovery time; do not disable the whole GPO.


<a id="s021"></a>
### S021 — Enable UAC and secure elevation

🟦 **CHECK:** `secpol.msc` → **Local Policies → Security Options**; on a managed machine use its winning GPO. Read current values:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA,ConsentPromptBehaviorAdmin,ConsentPromptBehaviorUser,
        PromptOnSecureDesktop,EnableUIADesktopToggle,FilterAdministratorToken
~~~
🟨 **FIX — compatible example when the README is silent:**

| Exact security option after “User Account Control:” | Set to |
|---|---|
| Run all administrators in Admin Approval Mode | **Enabled** |
| Behavior of the elevation prompt for administrators in Admin Approval Mode | **Prompt for consent on the secure desktop** |
| Behavior of the elevation prompt for standard users | **Prompt for credentials on the secure desktop**; retain an existing compatible **Automatically deny** policy |
| Switch to the secure desktop when prompting for elevation | **Enabled** |
| Allow UIAccess applications to prompt for elevation without using the secure desktop | **Disabled** |

For **Core only when [MB003](#mb003) confirms these UAC settings are locally owned**, the same five settings are:

~~~powershell
$CPUac = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System'
New-ItemProperty $CPUac -Name EnableLUA -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorAdmin -PropertyType DWord -Value 2 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorUser -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name PromptOnSecureDesktop -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name EnableUIADesktopToggle -PropertyType DWord -Value 0 -Force | Out-Null
~~~
Record/export the original key before the command alternative. Do not run its standard-user line if retaining an existing deny policy. The built-in RID-500 Administrator has a separate Admin Approval Mode policy; use [S010](#s010) before changing that account's behavior.

🟩 **VERIFY:** Requery values and start a new elevated PowerShell from a fresh approved admin sign-in. EnableLUA changes need a restart; mark that pending instead of claiming immediate completion.

↩️ **UNDO / RECOVERY:** restore the original individual value through the same owner; retest elevation. [Microsoft UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration).

## 4 · Protection and prohibited software/files

**Time block: 1:30–1:55.**

<a id="s027"></a>
### S027 — Confirm the intended antivirus is active

🟦 **CHECK:** Desktop → **Windows Security → Virus & threat protection** if present. Core or no UI:

~~~powershell
Get-Command Get-MpComputerStatus -ErrorAction SilentlyContinue
Get-MpComputerStatus |
    Select-Object AMRunningMode,AMServiceEnabled,AntivirusEnabled,
        RealTimeProtectionEnabled,IsTamperProtected,AntivirusSignatureLastUpdated
Get-Service WinDefend -ErrorAction SilentlyContinue
Get-WindowsFeature '*Defender*'
~~~
**Expected:** the README-approved antivirus provides active protection. For active Defender, AntivirusEnabled and RealTimeProtectionEnabled should be `True`; AMRunningMode should indicate its intended active mode. Approved third-party antivirus can legitimately change Defender's role. A missing property on an older platform is not the same as `False`.

🟨 **FIX:** If Defender is the intended installed provider, correct a disabling policy in its winning GPO (**Windows Components → Microsoft Defender Antivirus**, called **Windows Defender Antivirus** on older templates): **Turn off Microsoft Defender Antivirus = Disabled**. Refresh policy and check status. If a required Defender feature was removed, use **Server Manager → Add Roles and Features → Features → Windows Defender Antivirus** only for the exact required feature/version and trusted source. Record any restart request.

Do not bypass tamper protection, change protected service registry permissions, remove approved competing antivirus or force passive-mode changes to make a status field green. Diagnose the displayed policy/provider instead.

🟩 **VERIFY:** Confirm active protection in the approved product and required server transactions still work.

↩️ **UNDO / RECOVERY:** Restore only the changed policy/feature if it caused a regression. [Defender on Windows Server](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure).

<a id="s028"></a>
### S028 — Enable Defender real-time, cloud and unwanted-app protection

🟦 **CHECK — only when Defender is the intended active provider:**

~~~powershell
Get-MpPreference |
    Select-Object DisableRealtimeMonitoring,DisableBehaviorMonitoring,
        MAPSReporting,SubmitSamplesConsent,PUAProtection
~~~
🟨 **FIX:** **Windows Security → Virus & threat protection → Manage settings**: Real-time protection **On**, Cloud-delivered protection **On**, Automatic sample submission **On** when permitted. For locally managed settings:

~~~powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -DisableBehaviorMonitoring $false
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
~~~
Cloud/sample settings require the image's allowed connectivity and data policy. If the installed platform lacks a parameter, do not substitute a registry hack. Under a domain GPO, edit matching **Real-time Protection**, **MAPS**, and **Configure detection for potentially unwanted applications** policies instead.

🟩 **VERIFY:** Re-run Get-MpPreference and S027; disabled flags should be `False`, intended protections enabled. An accepted command alone does not overcome policy/tamper restrictions.

↩️ **UNDO / RECOVERY:** restore only the recorded changed preference if a required workload fails, then investigate its exact detection rather than excluding a whole drive. [Set-MpPreference reference](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference).

<a id="s029"></a>
### S029 — Remove an unauthorized Defender exclusion

🟦 **CHECK:**

~~~powershell
Get-MpPreference |
    Format-List ExclusionPath,ExclusionProcess,ExclusionExtension,ExclusionIpAddress
~~~
**Look for:** unapproved whole-drive exclusions, user Downloads/Temp folders, an entire script/file extension or unknown executable. Confirm each against the README and required app's documented exclusions; server roles can have automatic exclusions.

🟨 **FIX:** **Windows Security → Manage settings → Exclusions → Add or remove exclusions** → select the **one confirmed unwanted entry** → Remove. Command alternative, choosing only the matching type:

~~~powershell
Remove-MpPreference -ExclusionPath 'EXACT_UNAUTHORIZED_PATH'
~~~
For a process or extension use `-ExclusionProcess` or `-ExclusionExtension` with the exact displayed value instead. If domain policy owns it, remove that one value from the owning GPO. Do not replace all exclusion lists.

🟩 **VERIFY:** The exact entry is gone after policy refresh; the required workload still functions.

↩️ **UNDO / RECOVERY:** `Add-MpPreference` with the original type/value restores a mistakenly removed legitimate exception. [Server exclusions](https://learn.microsoft.com/en-us/defender-endpoint/configure-server-exclusions-microsoft-defender-antivirus).

<a id="s030"></a>
### S030 — Update definitions and finish a quick scan

🟦 **CHECK:** Complete [S027–S029](#s027) first so the intended provider and exclusions are understood. Record the current signature/scan times from the status output and preserve evidence before allowing a scan to remediate an item.

🟨 **FIX — after preserving evidence:**

~~~powershell
Update-MpSignature
Start-MpScan -ScanType QuickScan -AsJob
~~~
Keep working on another low-risk check while the scan runs. A running job is not a finished scan. GUI alternative: **Windows Security → Protection updates → Check for updates**, then **Quick scan**.

🟩 **VERIFY:**

~~~powershell
Get-MpComputerStatus |
    Select-Object AntivirusSignatureLastUpdated,QuickScanStartTime,QuickScanEndTime
Get-MpThreatDetection |
    Select-Object InitialDetectionTime,ThreatID,ActionSuccess,Resources
Get-Job
~~~
Check scan end time and **Protection history** / **Microsoft-Windows-Windows Defender/Operational** log. Resolve failed detections through the approved antivirus interface after evidence review. Do not spend the remaining window waiting for an unnecessary full-disk scan.

↩️ **UNDO / RECOVERY:** if a required file was quarantined, validate it with the README/vendor before restoring that exact item; do not turn off protection globally. [Start-MpScan](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan).

<a id="s059"></a>
### S059 — Uninstall a prohibited application

🟦 **CHECK:** Desktop → `appwiz.cpl` → match installed names/publishers to the README. Read-only inventory:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
    Where-Object DisplayName |
    Sort-Object DisplayName |
    Select-Object DisplayName,DisplayVersion,Publisher,UninstallString
~~~
🟨 **FIX:** Select the exact prohibited application → **Uninstall** → follow its publisher's uninstaller. Core: use the documented uninstaller for that exact app and inspect its executable/arguments first; do not execute every string from the registry. Preserve approved antivirus, remote management, role tools, runtimes, scoring and virtual-machine integration.

🟩 **VERIFY:** It is absent from the relevant installed-app list, its prohibited service/task/listener is gone, and required apps still work. Do not use `Win32_Product` for inventory; it can trigger MSI repair.

↩️ **UNDO / RECOVERY:** reinstall only a mistakenly removed legitimate app from its trusted installer and restore its saved configuration. [Microsoft's Win32_Product caution](https://learn.microsoft.com/en-us/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications).

<a id="s060"></a>
### S060 — Remove games/launchers without deleting system components

🟦 **CHECK:** Review **Programs and Features**, Start menu and user Downloads/Desktop for actual game titles or launchers prohibited by the README. Store/Appx support may be absent on Server/Core; that is normal. If available:

~~~powershell
if (Get-Command Get-AppxPackage -ErrorAction SilentlyContinue) {
    Get-AppxPackage -AllUsers | Select-Object Name,PackageFullName
} else {
    Write-Host 'Appx inventory unavailable on this installation; inspect normal installed/portable apps.'
}
~~~
🟨 **FIX:** Use the exact game's normal uninstaller or **Settings → Apps → exact game → Uninstall**. For a portable game, complete S063 and remove only its confirmed folder/files after evidence review. Do not uninstall all Appx packages, all “Xbox” components or every application without a familiar name.

🟩 **VERIFY:** The title/launcher is absent for the affected users and no prohibited startup/service remains. An all-users inventory does not imply a current-user uninstall removed every user's instance.

↩️ **UNDO / RECOVERY:** reinstall only a mistakenly removed required application from its trusted source; do not use blanket package re-registration.

<a id="s061"></a>
### S061 — Find and remove prohibited audio

🟦 **CHECK:** File Explorer → **View → Hidden items** and **File name extensions**. Review each relevant user's **Music, Downloads, Desktop**, plus **C:\Users\Public**. Paste this read-only profile search:

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp3','.wav','.flac','.m4a','.aac','.ogg' |
    Select-Object FullName,Length
~~~
🟨 **FIX:** Check each finding against the README, forensic evidence and required site/app content. Delete only the confirmed prohibited file:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_AUDIO_PATH' -Confirm
~~~
The confirmation is intentional; check the exact path before answering Yes. Preserve required application sounds/training material. Do not wildcard-delete every audio file on the disk.

🟩 **VERIFY:** Repeat the search for the affected folder and review its user's Recycle Bin for that same prohibited item. Search access errors can hide files; “no output” is not proof that unreadable profiles were checked.

↩️ **UNDO / RECOVERY:** recover a mistakenly removed legitimate file from a reviewed backup/Recycle Bin; direct PowerShell deletion does not normally send it to the Recycle Bin.

<a id="s062"></a>
### S062 — Find and remove prohibited video or media archives

🟦 **CHECK:** Review users' **Videos, Downloads, Desktop**, Public and any README-named folders.

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp4','.avi','.mkv','.mov','.wmv','.webm','.torrent' |
    Select-Object FullName,Length
~~~
🟨 **FIX:** Open only safe, necessary metadata/content to establish what a file is; do not run unknown executables disguised as videos. After preserving evidence, remove the **one confirmed prohibited file** with:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_VIDEO_OR_ARCHIVE_PATH' -Confirm
~~~
Inspect a named archive's listing through the normal archive viewer if needed; do not execute its contents. Keep required web uploads, training media and role data.

🟩 **VERIFY:** The exact file is absent; required content still loads; its reviewed Recycle Bin copy is handled if present.

↩️ **UNDO / RECOVERY:** use the original backup for a mistaken deletion. Do not empty everyone's Recycle Bin without reviewing its contents.

<a id="s063"></a>
### S063 — Identify prohibited portable tools and archives

🟦 **CHECK:** Start with the affected user's **Downloads/Desktop**, **C:\Users\Public** and the exact README-named location; avoid an unbounded whole-disk search during the first pass.

~~~powershell
$CPSearchFolder = Read-Host 'Full path of the specific folder to review'
Get-ChildItem -LiteralPath $CPSearchFolder -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.exe','.msi','.ps1','.bat','.cmd','.vbs','.zip','.7z','.rar' |
    Select-Object FullName,Length,LastWriteTime
Get-AuthenticodeSignature -LiteralPath 'EXACT_EXECUTABLE_TO_INSPECT'
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
~~~
**Look for:** a README-banned hacking/remote-access tool, a clearly unauthorized installer or a payload tied to a confirmed bad startup/task/service. An unsigned script or archive alone is not proof of wrongdoing.

🟨 **FIX:** Preserve required evidence, disable its confirmed persistence through S066–S069, and delete only the identified prohibited file/folder. For a folder, inspect its contents first; only then use **Explorer → exact folder → Delete**. Do not delete all scripts, installers or administration tools.

🟩 **VERIFY:** Exact file/folder is absent and its process does not return. Approved role scripts and management tools still work.

↩️ **UNDO / RECOVERY:** restore only a mistakenly removed legitimate item from the recorded backup.

<a id="s064"></a>
### S064 — Remove unauthorized torrent or remote-control software

🟦 **CHECK:** Programs and Features plus service inventory:

~~~powershell
Get-Service |
    Where-Object DisplayName -match 'TeamViewer|AnyDesk|VNC|RustDesk|torrent' |
    Format-Table Name,DisplayName,Status
~~~
These names are review hints, not a verdict. Required remote-management/scoring software may be authorized; other products may not match this filter.

🟨 **FIX:** If prohibited, use its exact uninstaller (S059). For an orphaned confirmed unauthorized service, follow S037/S038; remove its exact unwanted startup/task/firewall rule only after recording it. Keep authorized RDP/WinRM and required support agents.

🟩 **VERIFY:** Product is absent, service is stopped/removed and associated listener is gone; fresh approved remote administration still works.

↩️ **UNDO / RECOVERY:** restore only the mistakenly removed approved product/configuration.

<a id="s065"></a>
### S065 — Fix browser policies, extensions and protection

🟦 **CHECK — browser installed/used only:** Edge → `edge://extensions` and `edge://policy`; record each suspicious extension's **ID**, name and policy owner. Settings → **Privacy, search and services → Security** → inspect **Microsoft Defender SmartScreen** and **Block potentially unwanted apps**, where available.

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
~~~
🟨 **FIX:** Remove the **exact confirmed unauthorized extension** in edge://extensions. Enable SmartScreen and unwanted-app blocking when supported/required. For a forced extension, unauthorized proxy or search redirect:

1. Identify its exact policy/value and owning GPO using policy results; do not assume “managed” means malicious.
2. Edit that setting in the owner. For an unapproved locally planted registry value, **Registry Editor → exact parent key → File → Export**, then delete only the corresponding **value**, not the whole browser policy key.
3. Preserve required enterprise extensions, proxy, certificate and management settings. Updating a browser is different from changing the OS release.

🟩 **VERIFY:** edge://policy → **Reload policies**, restart the browser, check the extension/protection state and load required management sites.

↩️ **UNDO / RECOVERY:** restore the one saved setting/value if it was legitimate. [Edge policy reference](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies).

## 5 · Required services, shares and installed roles

**Time block: 1:55–2:40.**

<a id="member-role-modules"></a>
Use [S005](#s005) and [S040](#s040) to identify what is installed. Run only the relevant module inside the **1:55–2:40** block. Being domain joined does not mean this member is a DC or requires every AD-related server role.

| Required role or feature | Detailed cards on this page | Member-server check and real transaction |
| --- | --- | --- |
| File server / SMB shares | [S054–S058](#s054) | Preserve the correct domain groups in both share and NTFS permissions. Test the exact required `\\server\share` under an approved ordinary user; confirm intended read/write and forbidden access. Do not use only your administrator's successful test. |
| IIS web application | [S042–S045](#s042) and [S088](#s088) | Preserve its application-pool identity, content permissions, required Windows authentication, bindings, and certificate. Test the exact required URL by DNS name from the intended client, including authenticated paths. A service marked Running is insufficient. |
| FTP | [S046](#s046) | Preserve required authentication, authorization, content folder, TLS mode, and data-channel firewall access. Test the approved client's login and required transfer, not just the control port. |
| DNS server | [S047–S049](#s047) | Distinguish the server's DNS role from its **DNS client** settings in [MB002](#mb002). Secure-only dynamic updates require an AD-integrated zone; do not convert/delete a standard zone just to expose a checkbox. Query the required records from the client. |
| DHCP server | [S050–S051](#s050) | Preserve the scope, reservations, exclusions, gateway and internal domain DNS options. Verify authorization when the domain design requires it. Renew only an appropriate test client's lease, not the server's adapter blindly. |
| RDP / WinRM management | [S035–S036](#s035) | Preserve the intended domain or local identity, group/right, listener, firewall scope and transport. Test the approved remote client while keeping console recovery available. |
| Backup, printing, or other required application | [S037–S041](#s037), [S068](#s068) | Preserve its service account, password dependency, logon rights and resource permissions. Run its actual approved task. Do not disable a core service because its name is unfamiliar. |

Do not disable Netlogon, Windows Time, DNS Client, Group Policy Client, RPC, or other required dependencies to reduce a service count. Read each service's purpose and dependencies in **`services.msc` → Properties → Dependencies**. Do not change the domain adapter to public DNS, disable IPv6, or blanket-block traffic to DCs to obtain an apparently simpler firewall policy.

<a id="s037"></a>
### S037 — Identify a service before changing it

🟦 **CHECK:** `services.msc` → double-click the service → record **Service name**, executable, Startup type, Log On account and Dependencies. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact service Name to inspect'
Get-CimInstance Win32_Service |
    Where-Object Name -eq $CPServiceName |
    Format-List Name,DisplayName,State,StartMode,StartName,PathName
Get-Service -Name $CPServiceName -RequiredServices
Get-Service -Name $CPServiceName -DependentServices
sc.exe qc $CPServiceName
~~~
🟨 **FIX / DECIDE:** Keep services needed by the README and dependencies. Examples include RPC, EventLog, BFE/MpsSvc, approved antivirus, scoring, DNS/DHCP, LanmanServer, WinRM and AD DS/KDC/Netlogon/DFSR/W32Time where applicable. A stopped trigger-start service is not automatically broken. “Manual” is not automatically insecure.

🟩 **VERIFY:** You know the exact service, why it is required or prohibited, and what stopping it would affect. This check changes nothing. Use S038 for a confirmed unauthorized service or S068 for a binary/permission problem.

↩️ **UNDO / RECOVERY:** This card only inspects and classifies the service. If a later S038/S068 change fails, restore that exact service setting or ACL using its recorded original and repeat the required client transaction.


<a id="s038"></a>
### S038 — Stop and disable one confirmed unauthorized service

🟦 **CHECK:** Complete S037 and preserve evidence. Record original Startup type, including **Automatic (Delayed Start)** if shown. Do not stop a dependency of a required service.

🟨 **FIX — GUI:** `services.msc` → exact service → **Stop** → confirm **Stopped** → Startup type **Disabled** → Apply. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact confirmed unauthorized service Name'
Get-Service -Name $CPServiceName -ErrorAction Stop
Stop-Service -Name $CPServiceName -ErrorAction Stop
Set-Service -Name $CPServiceName -StartupType Disabled -ErrorAction Stop
~~~
If stopping fails because of dependencies or protection, stop this check and investigate; do not add `-Force` blindly. Removing its owning prohibited application through its uninstaller is preferable to deleting service registry keys.

🟩 **VERIFY:** `Get-Service -Name $CPServiceName` reports Stopped; `sc.exe qc $CPServiceName` reports DISABLED; required transactions still work.

↩️ **UNDO / RECOVERY:** set the exact original Startup type in Services, then Start only if it was previously running. Restore delayed-start behavior when applicable.

<a id="s039"></a>
### S039 — Decide whether printing is needed; protect driver installation

🟦 **CHECK:**

~~~powershell
Get-Service Spooler -ErrorAction SilentlyContinue
Get-WindowsFeature '*Print*'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint' -ErrorAction SilentlyContinue
~~~
🟨 **FIX — choose one branch:**

| Printing requirement | Exact action |
|---|---|
| No required printing, print-to-PDF or application dependency | Services → **Print Spooler → Stop → Startup type: Disabled**. Core: `Stop-Service Spooler -ErrorAction Stop`, then `Set-Service Spooler -StartupType Disabled`. |
| Printing required | Keep Spooler and required queues; install applicable security updates and apply the driver policies below. |

For required printing, in the winning GPO → **Computer Configuration → Administrative Templates → Printers**:

- **Limits print driver installation to Administrators = Enabled**, where the installed template exposes it.
- **Point and Print Restrictions = Enabled**; **When installing drivers for a new connection** and **When updating drivers for an existing connection** = **Show warning and elevation prompt**. If restricting servers, enter every approved print-server FQDN.

Expected explicit registry values are `RestrictDriverInstallationToAdministrators=1`, `NoWarningNoElevationOnInstall=0`, `UpdatePromptSettings=0`. Missing values on an appropriately patched server can already use secure defaults; do not set them to zero indiscriminately.

🟩 **VERIFY:** Unneeded Spooler is stopped/disabled, or required printing succeeds and a standard user cannot silently install an arbitrary driver.

↩️ **UNDO / RECOVERY:** restore exact previous service/policy values if a required printing dependency was overlooked. [Microsoft driver policy and defaults](https://support.microsoft.com/en-us/servicing/os/windows/2021/08/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481).

<a id="s040"></a>
### S040 — Match installed roles/features to the README

🟦 **CHECK:**

~~~powershell
Get-WindowsFeature | Where-Object Installed |
    Format-Table Name,DisplayName,InstallState -AutoSize
~~~
Desktop: **Server Manager → Manage → Remove Roles and Features** lets you inspect the same roles; cancel without removing anything until you have chosen an exact prohibited item.

🟨 **FIX / DECIDE:** Retain required role services, .NET/IIS dependencies, management tools, Hyper-V integration, AD components and scoring dependencies. An installed DNS role is not proof that the server is a DC; an installed RSAT tool is not a running server role. IIS/FTP, DNS, DHCP and SMB checks below apply to their actual workloads.

🟩 **VERIFY:** The required/prohibited list names exact feature IDs. Missing required roles are unresolved; do not label them N/A. Use S041/S088 only for a confirmed removable feature.

↩️ **UNDO / RECOVERY:** Cancel the role-removal wizard while only inspecting. No role is changed by this inventory; use [S041](#s041) for recovery of a specifically mistaken feature removal and preserve required dependencies.


<a id="s041"></a>
### S041 — Remove only a prohibited feature after a preview

🟦 **CHECK:** Record the installed feature and dependencies, application data, configuration and any required installation source for recovery. Do not use this to remove AD DS/promote/demote a DC.

🟨 **FIX — preview first:**

~~~powershell
$CPFeature = Read-Host 'Exact prohibited feature Name from Get-WindowsFeature'
Get-WindowsFeature -Name $CPFeature
Uninstall-WindowsFeature -Name $CPFeature -WhatIf
~~~
If the preview removes required components, stop. Otherwise use **Server Manager → Remove Roles and Features**, clear only the exact item, read the removal summary, leave **Restart automatically** unchecked, then **Remove**. Core alternative after approving the preview:

~~~powershell
Uninstall-WindowsFeature -Name $CPFeature
Get-WindowsFeature -Name $CPFeature
~~~
🟩 **VERIFY:** The selected feature is absent, remaining required roles pass their real tests, and any **RestartNeeded** is recorded.

↩️ **UNDO / RECOVERY:** reinstall only the exact removed feature with its trusted source and restore its saved configuration; feature reinstallation alone does not restore lost application data. [Feature removal](https://learn.microsoft.com/en-us/powershell/module/servermanager/uninstall-windowsfeature).

<a id="s042"></a>
### S042 — Keep the right website, binding and authentication

🟦 **CHECK / BACK UP:**

~~~powershell
$CPAppCmd = Join-Path $env:windir 'System32\inetsrv\appcmd.exe'
& $CPAppCmd list site
& $CPAppCmd list app
& $CPAppCmd list vdir
& $CPAppCmd list apppool
$CPIisBackup = 'CP-before-' + (Get-Date -Format 'yyyyMMdd-HHmmss')
& $CPAppCmd add backup $CPIisBackup
~~~
Record the backup name. AppCmd backs up IIS configuration, not website files or certificate private keys. For each required site, **Sites → exact site → Basic Settings / Bindings**: record its application pool, physical path, protocol, IP, port, hostname and HTTPS certificate.

🟨 **FIX — change only a known wrong value:**

1. **Site → Bindings → select the wrong binding → Edit**. Enter the README hostname/IP/port. Preserve an intentional **All Unassigned** binding or host header if required. Match HTTPS certificate to the actual service name; use [S089](#s089).
2. **Site → Authentication**: public content may require **Anonymous Authentication = Enabled**. An internal Windows-authenticated site may require **Windows Authentication = Enabled** and Anonymous **Disabled**. Select the actual required model; do not turn authentication off indiscriminately.
3. For a confirmed unauthorized extra site, **Manage Website → Stop** first. Preserve its configuration/content until evidence review and dependency checks are complete.

🟩 **VERIFY:** From the required client, browse the **actual hostname/URL**, then authenticate and use the required page or app function. A localhost page or HTTP 200 from a default site does not prove the correct binding works. Command alternative for a simple public page:

~~~powershell
Invoke-WebRequest -Uri 'REQUIRED_FULL_URL' -UseBasicParsing |
    Select-Object StatusCode,StatusDescription
~~~
Do not disable certificate validation to pass the test.

↩️ **UNDO / RECOVERY:** restore the changed binding/authentication setting or restart the mistakenly stopped site. Use the AppCmd backup only if narrow recovery fails and you have accounted for all later IIS edits. [AppCmd configuration and backups](https://learn.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe).

<a id="s043"></a>
### S043 — Disable unwanted directory listings and WebDAV

🟦 **CHECK:** Select the exact required site/application → **Directory Browsing**. Expected **Disabled** unless the README explicitly needs listings. **WebDAV Authoring Rules** should be disabled/absent unless WebDAV is required.

🟨 **FIX — GUI:** **Directory Browsing → Disable**. If WebDAV is installed but unneeded for that site: **WebDAV Authoring Rules → Disable WebDAV**. For a required WebDAV workload, retain it and restrict its authoring rules to approved users and required Read/Write access.

**Command alternative — set the exact site name first:**

~~~powershell
$CPAppCmd = Join-Path $env:windir 'System32\inetsrv\appcmd.exe'
$CPSite = Read-Host 'Exact IIS site name from appcmd list site'
& $CPAppCmd list config $CPSite /section:system.webServer/directoryBrowse
& $CPAppCmd set config $CPSite /section:system.webServer/directoryBrowse /enabled:false /commit:apphost
& $CPAppCmd list config $CPSite /section:system.webServer/directoryBrowse
~~~
Only if WebDAV is installed and unneeded:

~~~powershell
& $CPAppCmd set config $CPSite /section:system.webServer/webdav/authoring /enabled:false /commit:apphost
& $CPAppCmd list config $CPSite /section:system.webServer/webdav/authoring
~~~
🟩 **VERIFY:** Test a known directory without a default document: it must not list files. A normal index page still loading does not test listing. Check child applications/directories for explicit overrides and verify required uploads/WebDAV clients if applicable.

↩️ **UNDO / RECOVERY:** restore the one original setting at the same site/application scope. A configuration-lock error means the parent owns the setting; inspect that owner instead of unlocking every section. [Directory browsing](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/directorybrowse) · [WebDAV commands](https://learn.microsoft.com/en-us/iis/publish/using-webdav/how-to-configure-webdav-settings-using-appcmd).

<a id="s044"></a>
### S044 — Set a suitable app-pool identity and folder permissions

🟦 **CHECK:** IIS Manager → **Application Pools → exact pool → Advanced Settings → Process Model → Identity**. Expected a documented service identity, commonly **ApplicationPoolIdentity**; an ordinary web application should not run as a domain administrator. Record existing identity and dependencies first.

🟨 **FIX — only if the app does not require its existing custom identity:**

1. **Identity → … → Built-in account → ApplicationPoolIdentity → OK**. Preserve required custom/gMSA identities and their network access.
2. Open the site's **actual physical folder → Properties → Security → Advanced**. Add `IIS AppPool\EXACT_POOL_NAME` (Location = this server) with **Read & execute, List folder contents, Read** for application code.
3. Grant **Modify** only on the specific upload/cache/data folder that the application must write. Do not grant the whole web root Full Control.
4. Keep SYSTEM/Administrators and required deployment/service identities. Anonymous authentication may use **IUSR** or the pool identity; inspect **Authentication → Anonymous Authentication → Edit** and retain necessary Read access for the identity actually used.
5. Remove only confirmed excess Write/Modify/Full Control entries for ordinary users from code and writable parent folders. Inherited permissions must be corrected at their source; do not wipe the entire ACL.

**Core / readback:** If the WebAdministration module is installed:

~~~powershell
Import-Module WebAdministration
Get-ChildItem IIS:\AppPools |
    Select-Object Name,@{Name='Identity';Expression={$_.processModel.identityType}},
        @{Name='User';Expression={$_.processModel.userName}}
icacls.exe 'EXACT_PHYSICAL_WEB_FOLDER'
~~~
🟩 **VERIFY:** Recycle only the changed pool if needed, then test the actual application, authenticated features and permitted upload. Check the denied user cannot modify code. A site displaying 500/503 is a failure even if its ACL looks “secure.”

↩️ **UNDO / RECOVERY:** restore the exact former identity and changed ACE; do not reset a service password or all folder permissions. [IIS identities and access](https://learn.microsoft.com/en-us/troubleshoot/iis/understanding-identities).

<a id="s045"></a>
### S045 — Enable useful IIS logs and inspect web content

🟦 **CHECK** / 🟨 **FIX — logging:** IIS Manager → exact site → **Logging** → Format **W3C** → choose a protected existing log directory → **Select Fields**. Keep **Date, Time, Client IP, User Name, Method, URI Stem, URI Query, HTTP Status, HTTP Substatus, Win32 Status, User Agent, Time Taken** where available → Apply. Enable logging in the Actions pane if disabled. Do not store logs in a publicly served folder.

🟦 **CHECK — content:** Use the physical paths from S042, including virtual directories and upload folders:

~~~powershell
Get-ChildItem -LiteralPath 'EXACT_PHYSICAL_WEB_FOLDER' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 50 FullName,Length,LastWriteTime
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
Get-Content -LiteralPath 'EXACT_TEXT_SCRIPT_TO_INSPECT' -TotalCount 100
~~~
**Look for:** a file not belonging to the required site that provides command execution, accepts commands through request parameters, launches shells or downloads another program. ASPX/PHP/JS extensions, recent dates and unsigned code alone do not establish malware.

🟨 **FIX:** After evidence review, stop the exact confirmed unauthorized site's exposure or preserve the **one confirmed malicious file** at a new path in the protected backup/evidence folder, verify its hash and destination ACL, then delete its original web-served copy. Do not execute it. A move on the same NTFS volume can retain the old file ACL, so the destination folder alone does not prove the file is protected. Example for a required evidence copy:

~~~powershell
$CPWebEvidenceSource = Read-Host 'Exact confirmed malicious file path'
$CPWebEvidenceCopy = Join-Path $CPBackup ('web-evidence-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.bin')
Copy-Item -LiteralPath $CPWebEvidenceSource -Destination $CPWebEvidenceCopy -ErrorAction Stop
Get-FileHash -LiteralPath $CPWebEvidenceSource,$CPWebEvidenceCopy -Algorithm SHA256
icacls.exe $CPWebEvidenceCopy
~~~
Confirm matching hashes and no unapproved file access before `Remove-Item -LiteralPath $CPWebEvidenceSource -Confirm`. If the finding requires removal from the image, follow that requirement after recording permitted evidence; retaining a copy may not satisfy removal scoring. Merely renaming it in the web root leaves it exposed. [Copy/move ACL behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/permissions-on-copying-moving-files).

🟩 **VERIFY:** Make a harmless client request and confirm a new matching entry in the site's configured log after its buffer flushes. Required site content works and the malicious URL no longer serves executable content.

↩️ **UNDO / RECOVERY:** restore only a mistakenly moved legitimate file with its original ACL; do not restore confirmed malware. [IIS log fields](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/logfile).

<a id="s046"></a>
### S046 — Secure required FTP and test its data connection

🟦 **CHECK:** IIS Manager → **Sites → exact FTP site**. Record **Bindings**, physical path, FTP Authentication, FTP Authorization Rules, FTP SSL Settings, FTP User Isolation and FTP Firewall Support.

🟨 **FIX — choose settings to match the actual service:**

| Page | Exact setting / decision |
|---|---|
| FTP Authentication | **Anonymous Authentication: Disabled** unless explicitly required; **Basic Authentication: Enabled** only for required authenticated access with the intended transport protection. |
| FTP Authorization Rules | Add **Specified users / roles or user groups** named in README; grant **Read**, plus **Write** only when needed. Remove the exact unauthorized **All Users**, anonymous or extra-user rule after approved access exists. |
| FTP SSL Settings | Select the valid service certificate. If encrypted FTP is required and clients support it, choose **Require SSL** for both control and data. **Allow SSL** still permits unencrypted connections. |
| FTP User Isolation | Preserve the required isolation model and user folder structure. Do not select a new mode without matching its directories. |
| Server-level FTP Firewall Support | Keep/set the approved **Data Channel Port Range**; site-level external address must match the required NAT setup, if any. Scope inbound TCP 21 and that exact passive range to approved clients. |

IIS FTP is **FTP/FTPS**, not SFTP. Do not replace the required protocol with another one. Changing the passive range can require restarting **Microsoft FTP Service**, which interrupts transfers; record settings and schedule that brief interruption.

🟩 **VERIFY:** Use the approved client and actual credentials to connect, list a directory and download a permitted file. If Write is required, upload and delete only your small test file. This tests the passive data channel; a successful TCP-21 connection alone does not. Verify anonymous/unapproved access is rejected and, when required, the client confirms encrypted control **and data**.

↩️ **UNDO / RECOVERY:** restore the changed auth rule, certificate, range or isolation setting and repeat the same transaction. [FTP SSL controls](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/ftpserver/security/ssl) · [passive port range](https://learn.microsoft.com/en-us/iis/configuration/system.ftpserver/firewallsupport).

<a id="s047"></a>
### S047 — Correct DNS records/forwarders without breaking AD DNS

🟦 **CHECK — only when the DNS Server role is installed:**

~~~powershell
Get-Service DNS
Get-DnsServerZone |
    Format-Table ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Get-DnsServerForwarder
Get-DnsClientServerAddress
~~~
**Expected:** required zones and records exist; approved forwarding servers are correct. This member's network adapter normally queries the image's **internal AD DNS**, not a public resolver substituted to fix Internet access. A public authoritative DNS server and an internal AD DNS server have different recursion needs.

🟨 **FIX — GUI:** `dnsmgmt.msc` → server → **Properties → Forwarders → Edit**. Add the approved forwarder before removing an unauthorized entry. If a specific host record is wrong, **Forward Lookup Zones → exact zone → exact record → Properties** and correct the README-provided IP. Preserve SOA, NS, `_msdcs` and required SRV records; do not delete a zone.

**Command alternative for one known forwarder change:**

~~~powershell
Add-DnsServerForwarder -IPAddress 'APPROVED_FORWARDER_IP'
Remove-DnsServerForwarder -IPAddress 'CONFIRMED_UNAUTHORIZED_FORWARDER_IP'
~~~
These are two separate decisions; run only the needed line. Do not add an arbitrary public resolver or disable recursion on a DC/internal resolver that needs it.

🟩 **VERIFY — from an approved client:** replace each name/IP with real values.

~~~powershell
Resolve-DnsName -Name 'REQUIRED_INTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
Resolve-DnsName -Name 'ALLOWED_EXTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
~~~
Compare returned addresses to the expected ones. Also repeat this member's [DC locator lookup](#mb002), [secure-channel test](#mb001), and fresh approved domain login.

↩️ **UNDO / RECOVERY:** restore the exact old record/forwarder if mistaken. [DNS server management](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones).

<a id="s048"></a>
### S048 — Restrict conventional DNS zone transfers

🟦 **CHECK:** `dnsmgmt.msc` → **Forward Lookup Zones / Reverse Lookup Zones → exact primary zone → Properties → Zone Transfers**. Repeat for each applicable primary zone in both branches. Note whether the README names any secondary DNS servers.

🟨 **FIX:**

- No required conventional secondaries: clear **Allow zone transfers**.
- Required secondaries: enable **Allow zone transfers → Only to the following servers** → enter **all and only** their approved IPs. Keep necessary TCP 53 access. Use **Only to servers listed on the Name Servers tab** only if that list is itself the intended trusted transfer list.

**Command alternative — NO required conventional secondary:**

~~~powershell
$CPZone = Read-Host 'Exact primary zone name'
Get-DnsServerZone -Name $CPZone | Format-List *
Set-DnsServerPrimaryZone -Name $CPZone -SecureSecondaries NoTransfer
Get-DnsServerZone -Name $CPZone | Format-List *
~~~
AD-integrated zone replication uses AD replication; this control is about conventional zone transfers. Do not turn off AD replication.

🟩 **VERIFY:** The zone transfer setting matches the selected branch; required secondary servers still update their zone and answer required names. Normal Resolve-DnsName success alone does not prove a transfer restriction.

↩️ **UNDO / RECOVERY:** restore prior permitted secondary IPs and transfer mode. [Transfer modes](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone).

<a id="s049"></a>
### S049 — Set the correct dynamic-update mode for this zone type

🟦 **CHECK — only if the DNS Server role is installed:** `Get-DnsServerZone` → note **IsDsIntegrated** and **DynamicUpdate**, or DNS Manager → zone Properties → General.

| Zone type / requirement | Correct action |
|---|---|
| AD-integrated zone requiring domain registration | **Dynamic updates: Secure only** |
| Static zone with no required dynamic registration | **None**, when compatible with its documented clients |
| File-backed primary zone on this member | **Secure only is unavailable.** Preserve required updates or choose None if clients do not need them. Do not join/promote the server to manufacture this option. |

A Windows DNS zone hosted locally on a normal member is file-backed. Use **DNS Manager → exact zone → Properties → General → Dynamic updates** to retain the required update mode, or select **None** only when no client registration is required. An AD-integrated result means confirm which server you are managing and its authorized scope; do not promote this member or change a remote DC merely to expose a secure-only checkbox.

🟨 **FIX — AD-integrated reference only, when inventory actually confirms that zone type and the exact remote DNS scope is authorized:**

~~~powershell
$CPZone = Read-Host 'Exact AD-integrated primary zone name'
Get-DnsServerZone -Name $CPZone |
    Format-List ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Set-DnsServerPrimaryZone -Name $CPZone -DynamicUpdate Secure
Get-DnsServerZone -Name $CPZone | Select-Object ZoneName,DynamicUpdate
~~~
🟩 **VERIFY:** An approved domain client can still register its intended record and resolve required names. If DHCP registers records, preserve its authorized DNS-update identity and test a real DHCP client renewal.

↩️ **UNDO / RECOVERY:** restore the original mode only when a required, documented client dependency was missed; investigate DNS registration permissions before weakening an AD zone. [Secure dynamic-update prerequisites](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone) · [dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update).

<a id="s050"></a>
### S050 — Correct DHCP scope options and preserve reservations

🟦 **CHECK — only for the installed, required DHCP Server role:**

~~~powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue
$CPScope = Read-Host 'Exact ScopeId shown above, not a client address'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
Get-DhcpServerv4Reservation -ScopeId $CPScope
Get-DhcpServerv4ExclusionRange -ScopeId $CPScope
~~~
**GUI:** `dhcpmgmt.msc` → server → IPv4 → exact scope. Record address range, exclusions, reservations, leases, policies and options. In **Scope Options → Configure Options**:

| Option | Required value |
|---|---|
| **003 Router** | README gateway for this subnet |
| **006 DNS Servers** | Approved internal DNS IP(s) for domain clients; preserve every required redundant server |
| **015 DNS Domain Name** | Exact required DNS suffix |

🟨 **FIX:** Change only a wrong option at the level that actually supplies it. Server-wide options, scope policies and reservation options can affect/override what a client receives. Do not replace the scope, erase reservations, activate an unapproved second DHCP server or shrink a live range.

**Command alternative — example for scope DNS only:**

~~~powershell
Set-DhcpServerv4OptionValue -ScopeId $CPScope -DnsServer 'APPROVED_DNS_IP_1','APPROVED_DNS_IP_2'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
~~~
Use only the real approved addresses; remove the second argument if there is only one. For the individual gateway/suffix use `-Router` or `-DnsDomain` with its exact README value instead. Save original values before changing.

🟩 **VERIFY:** On a **separate approved test client**, run `ipconfig.exe /renew`, then `ipconfig.exe /all`. Verify DHCP server, subnet, router, DNS servers and suffix, then test name resolution/network access. Do not release the server's address or disconnect your only management client to perform this test.

↩️ **UNDO / RECOVERY:** restore only the changed option at its original scope, then renew that test client again. [DHCP options](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optionvalue) · [effective option levels](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue).

<a id="s051"></a>
### S051 — Check DHCP authorization only in an AD environment

**APPLIES:** This domain member runs a README-required DHCP Server role. If DHCP is absent, mark this card N/A; do not install it to obtain an authorization entry. Directory authorization is broader than local service configuration: change only an exact server entry within the README-authorized scope, with the permitted directory credentials.

🟦 **CHECK:**

~~~powershell
Get-DhcpServerInDC | Format-Table DnsName,IPAddress
Get-Service DHCPServer
~~~
Authorization entries can cover the forest; other legitimate DHCP servers need not be this image's server. Match entries against the authorized environment, not just whether you recognize the name.

🟨 **FIX:** DHCP console → right-click the **exact required server → Authorize**, using authorized directory permissions. Command alternative:

~~~powershell
Add-DhcpServerInDC -DnsName 'APPROVED_SERVER_FQDN' -IPAddress 'APPROVED_SERVER_IP'
~~~
To remove an **explicitly confirmed rogue authorization**, first record both its DNS name and IP, then:

~~~powershell
Remove-DhcpServerInDC -DnsName 'CONFIRMED_ROGUE_FQDN' -IPAddress 'CONFIRMED_ROGUE_IP'
~~~
Do not remove all other entries. An authorization removal does not by itself stop every non-Windows/rogue DHCP service.

🟩 **VERIFY:** Refresh authorization and DHCP console status, then obtain a valid lease/options from the approved server using S050. An entry in Get-DhcpServerInDC alone is insufficient.

↩️ **UNDO / RECOVERY:** use Add-DhcpServerInDC with the exact saved pair for a mistakenly removed legitimate authorization. [DHCP installation/authorization](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

<a id="s054"></a>
### S054 — Keep required shares and reject unintended guest access

🟦 **CHECK:**

~~~powershell
Get-SmbShare | Format-Table Name,Path,Description,Special
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol,EnableSMB2Protocol,RequireSecuritySignature
Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,RequireSecuritySignature
~~~
**Expected:** keep required data shares and system shares **ADMIN$, C$, IPC$**. A dollar suffix makes a share hidden, not automatically malicious. SMB2/3 stay enabled. Use [S010](#s010) for the actual RID-501 Guest account and [S025](#s025) for applicable local-account sharing/security options.

🟨 **FIX — unauthorized data share only:** `fsmgmt.msc` → **Shares → exact share → Stop Sharing**. This removes access through that share name without deleting its folder. Record path, description and all share permissions first; do not target system/AD shares.

For this server acting as an **SMB client**, reject unintended insecure guest logons:

~~~powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $false -Force
~~~
Domain GPO equivalent: **Administrative Templates → Network → Lanman Workstation → Enable insecure guest logons = Disabled**. This is an **outbound client setting**; it is not a server-side substitute for Guest/account/share permissions. There is no `Set-SmbServerConfiguration -EnableGuestAccess` procedure here.

🟩 **VERIFY:** Required authenticated share access works; unauthorized share is absent; an unapproved account cannot access protected data.

↩️ **UNDO / RECOVERY:** recreate only a mistakenly removed share through **New Share**, using saved path/name and exact previous permissions; do not recreate with Everyone Full Control. [SMB guest behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/enable-insecure-guest-logons-smb2-and-smb3).

<a id="s055"></a>
### S055 — Give each share only its required users and access

🟦 **CHECK:**

~~~powershell
$CPShare = Read-Host 'Exact required share Name from Get-SmbShare'
Get-SmbShare -Name $CPShare | Format-List Name,Path,Description
Get-SmbShareAccess -Name $CPShare
~~~
🟨 **FIX — GUI:** `fsmgmt.msc` → Shares → exact data share → **Properties → Share Permissions**. **Add** approved users/groups first, select **Read** for readers or **Change** for users who must write, then remove the exact excessive grant. Retain required administrator/service access. A deliberately broad share ACL may rely on restrictive NTFS permissions; inspect S056 before changing it.

**Command alternative — replace identities using one backslash:**

~~~powershell
Grant-SmbShareAccess -Name $CPShare -AccountName 'DOMAIN\ApprovedReaders' -AccessRight Read -Force
~~~
Use `'DOMAIN\ApprovedReaders'` for an approved domain group or `'SERVERNAME\ApprovedLocalUser'` when this member's local account is the intended identity. Do not substitute an unrelated same-named account. If needed, separately grant a real approved writer **Change**. After approved access is verified, remove one unapproved allow:

~~~powershell
Revoke-SmbShareAccess -Name $CPShare -AccountName 'EXACT_UNAPPROVED_PRINCIPAL' -Force
Get-SmbShareAccess -Name $CPShare
~~~
🟩 **VERIFY:** In a fresh session as an approved ordinary user, read/write only as intended. Test an existing unapproved account without provoking lockout. NTFS and share permissions both apply; broad Deny entries can override legitimate group access.

↩️ **UNDO / RECOVERY:** restore that principal's original Read/Change/Full permission with Grant-SmbShareAccess, or remove only the new grant if it was incorrect. [Grant](https://learn.microsoft.com/en-us/powershell/module/smbshare/grant-smbshareaccess) · [revoke](https://learn.microsoft.com/en-us/powershell/module/smbshare/revoke-smbshareaccess).

<a id="s056"></a>
### S056 — Correct NTFS permissions on the actual share folder

🟦 **CHECK:** Run [S055’s inspection block](#s055) first in this PowerShell window to select `$CPShare`. Use the share's **Path**, not an assumed drive. Folder **Properties → Security → Advanced → Effective Access → Select a user**: choose an approved reader, writer and relevant unapproved account.

~~~powershell
$CPSharePath = (Get-SmbShare -Name $CPShare -ErrorAction Stop).Path
Get-Acl -LiteralPath $CPSharePath | Format-List Owner,AccessToString
icacls.exe $CPSharePath
~~~
🟨 **FIX — exact GUI procedure:**

1. **Advanced Security → Add → Select a principal** → enter approved group → **Check Names**.
2. Choose **Allow** and required scope, normally **This folder, subfolders and files**. Readers: **Read & execute / List folder contents / Read**. Writers: **Modify**. Keep SYSTEM/Administrators and documented service identities.
3. Apply approved access before removing an unwanted **Write / Modify / Full Control** entry.
4. If the bad permission is inherited, use **Inherited from** to locate its parent. Change that parent only when its scope is authorized. For a specifically isolated data folder, **Disable inheritance → Convert inherited permissions into explicit permissions**, then remove only the bad entry while keeping all required entries.

Do not apply `icacls /reset /T`, change an entire drive/Windows tree, or remove every inherited permission. Do not apply a member data-folder ACL procedure to a DC's SYSVOL/NETLOGON or to a remote folder outside the authorized scope.

🟩 **VERIFY:** Fresh real read/write tests through `\\SERVER\SHARE`; the ordinary user cannot write to read-only data. Effective Access is a useful preview but actual access also depends on share ACLs and current logon tokens.

↩️ **UNDO / RECOVERY:** restore the exact changed ACE/inheritance decision from the recorded ACL; preserve other fixes. [NTFS permission command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).

<a id="s057"></a>
### S057 — Require SMB signing in the required direction

🟦 **CHECK:**

~~~powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
~~~
**Expected:** signing required where the README/security policy calls for it and required peers support it. **Server** controls inbound connections; **Client** controls outbound connections. Defaults vary by version, server role and policy; do not assume a fresh Server 2025 default matches an upgraded image.

🟨 **FIX:** In Security Options, set the relevant **Microsoft network server: Digitally sign communications (always)** and/or **Microsoft network client: Digitally sign communications (always)** to **Enabled**. Locally managed alternatives:

~~~powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
~~~
Run each line only after verifying the corresponding required clients/servers support it. Preserve already-required signing. Do not solve a guest/legacy failure by automatically disabling signing.

🟩 **VERIFY:** Requery both effective settings, establish a **new** connection from each required client, and test its file operation. On a compatible Windows client, `Get-SmbConnection | Format-List *` shows connection details, including Signed where that version exposes it. A previously open connection is insufficient.

↩️ **UNDO / RECOVERY:** restore only the original direction/value if a documented required dependency was missed, then resolve compatibility. [SMB signing directions and version behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing).

<a id="s058"></a>
### S058 — Disable SMB1 while retaining SMB2/3

🟦 **CHECK:**

~~~powershell
Get-WindowsFeature -Name FS-SMB1
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSMB2Protocol
~~~
🟨 **FIX — no required legacy dependency:** turn off the SMB1 server component:

~~~powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
~~~
If **FS-SMB1** is installed and unneeded, use S041 to preview/remove that feature. Turning off the server protocol alone does not remove every SMB1 client component. Keep **EnableSMB2Protocol = True**; disabling SMB2 also affects SMB3.

🟩 **VERIFY:** Server setting is False, optional feature removal is complete after any requested restart, and new SMB2/3 connections access all required shares.

↩️ **UNDO / RECOVERY:** restore only a mistakenly removed documented legacy dependency and record why it is still required; do not enable all old protocols. [SMB protocol detection/removal](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3).

<a id="s088"></a>
### S088 — Recheck application dependencies before removing a role

🟦 **CHECK:** Required roles can depend on IIS/.NET, certificate services, database connectors, scheduled jobs, service identities and open ports even when they do not appear in the site's name. Use S040 and the actual app configuration to identify those connections.

🟨 **FIX:** For a specifically prohibited role service, follow S041's **WhatIf / removal-summary** procedure. On IIS, record websites, applications, virtual directories, app pools and bindings (S042) before touching the feature. Do not remove a shared runtime merely because one unwanted application used it.

🟩 **VERIFY:** Every required app still completes its client workflow and prohibited role service is absent.

↩️ **UNDO / RECOVERY:** reinstall only the mistaken removed dependency from its trusted source and restore its saved configuration. If you cannot identify a dependency within five minutes and it is not an explicit finding, mark it unresolved and continue.

<a id="s089"></a>
### S089 — Correct the service certificate and its private-key access

🟦 **CHECK:** `certlm.msc` → **Personal → Certificates**. Inspect subject/SAN hostname, issuer/trust, validity dates, Server Authentication purpose, thumbprint and private-key presence.

~~~powershell
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject,Issuer,Thumbprint,NotAfter,HasPrivateKey,EnhancedKeyUsageList
netsh.exe http show sslcert
~~~
HTTP.sys bindings do not inventory every RDP/LDAPS/application certificate. Use the actual service's binding and the certificate seen by its client.

🟨 **FIX:** Renew/import the approved certificate using its intended CA/enrollment process, then change only the required binding. For IIS: **site → Bindings → https → Edit → SSL certificate**; verify hostname/SNI/port remain correct.

For private-key ACLs: **certificate → All Tasks → Manage Private Keys** → retain SYSTEM, Administrators and the exact required service identity with appropriate access, normally **Read** for the service. Remove only an unapproved ordinary user's grant. If the key is missing, hardware-backed or has no Manage Private Keys option, use its provider/enrollment process rather than editing random files under Crypto.

🟩 **VERIFY:** A new HTTPS/RDP/LDAPS connection from an approved client sees the intended hostname, valid dates/trust chain and successful authentication/transaction. Do not click through a certificate error and count it fixed.

↩️ **UNDO / RECOVERY:** preserve the previously bound certificate until the replacement works; restore its exact binding if needed. Do not delete a trusted root, private key or in-use certificate just because its name is unfamiliar. [Certificate stores](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/certificate-stores) · [IIS SSL configuration](https://learn.microsoft.com/en-us/iis/manage/configuring-security/how-to-set-up-ssl-on-iis).

<a id="s090"></a>
### S090 — Disable a legacy TLS protocol only after client compatibility is known

**APPLIES:** Explicit protocol finding or spare time after required services work. Do not spend the final recovery window on an untested TLS migration.

🟦 **CHECK:**

~~~powershell
$CPSchannel = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
Get-ChildItem -LiteralPath $CPSchannel -Recurse -ErrorAction SilentlyContinue |
    ForEach-Object { Get-ItemProperty -LiteralPath $_.PSPath }
~~~
Missing keys mean **OS defaults**, not “disabled.” TLS 1.2 is supported throughout this guide's versions; TLS 1.3 begins with **Server 2022** and cannot be added to Server 2016/2019 through registry values. Inspect required IIS, FTPS, LDAPS, .NET and management clients before disabling their older protocol.

🟨 **FIX — worked example: disable TLS 1.0 for incoming Schannel connections only**, after proving required clients can use a newer protocol:

1. In Registry Editor, export the existing **Protocols** key to a new file in the protected backup folder. If absent, record that fact and the exact new subkey/values you will create.
2. Apply only this intended branch:

~~~powershell
$CPTLSKey = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server'
New-Item -Path $CPTLSKey -Force | Out-Null
New-ItemProperty -Path $CPTLSKey -Name Enabled -PropertyType DWord -Value 0 -Force | Out-Null
New-ItemProperty -Path $CPTLSKey -Name DisabledByDefault -PropertyType DWord -Value 1 -Force | Out-Null
Get-ItemProperty -LiteralPath $CPTLSKey
~~~
3. If TLS 1.1 must also be disabled, repeat **only** for its `TLS 1.1\Server` key after the same compatibility check. The `Client` branch controls outbound connections and is a separate decision.
4. Schedule a restart with enough recovery time. Do not disable TLS 1.2/1.3, invent cipher lists or assume a registry read proves the running process adopted the change.

🟩 **VERIFY:** After restart, every required client completes its real TLS service transaction. When an approved protocol test tool is available, confirm the intended legacy handshake fails and the modern handshake succeeds. Without a protocol-specific test, record “configured; protocol rejection not independently tested.” Applications using their own TLS library may not follow Schannel.

↩️ **UNDO / RECOVERY:** Restore the exact old values, or remove only values you created when they were originally absent, then restart as required. Importing a .reg export does not remove new values that were absent from it. [Schannel registry behavior](https://learn.microsoft.com/en-us/windows-server/security/tls/tls-registry-settings) · [version support](https://learn.microsoft.com/en-us/windows/win32/secauthn/protocols-in-tls-ssl--schannel-ssp-).

## 6 · Firewall and approved remote access

**Time block: 2:40–3:05.**

<a id="s033"></a>
### S033 — Enable all firewall profiles without losing required traffic

🟦 **CHECK — from the VM console:**

~~~powershell
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,AllowInboundRules,AllowLocalFirewallRules
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
    Select-Object Name,DisplayName,Action,Profile
~~~
**Expected:** Domain, Private and Public firewall profiles are **On**. Inbound defaults to **Block** with scoped allows for required services. Keep a working stricter outbound policy; **Allow outbound** is only the usual example when no stricter requirement exists. A domain machine unexpectedly using Public needs its DNS/domain connectivity fixed, not its network forcibly relabeled.

🟨 **FIX — GUI:** `wf.msc` → right-click **Windows Defender Firewall with Advanced Security** → **Properties** → each profile tab → **Firewall state: On**, **Inbound connections: Block (default)**. Do **not** choose **Block all connections**, which also blocks allowed services. Confirm the active profile contains required management/service allows before applying.

**Command alternative for locally owned profiles:**

~~~powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
~~~
If **AllowInboundRules = False**, a “block all” override can still suppress required allows even when DefaultInboundAction is Block. In the actual owner, change the affected profile to **Block (default)** instead of **Block all connections**; for a locally owned profile, use `Set-NetFirewallProfile -Profile 'ACTUAL_PROFILE' -AllowInboundRules True` after confirming its required rules. Replace ACTUAL_PROFILE with Domain, Private or Public from the inventory.

If **AllowLocalFirewallRules = False**, domain policy is excluding local rules. Put the required allow in the authorized owning GPO; do not enable local merging as a shortcut.

If a required allow rule is absent, `wf.msc` → **Inbound Rules → New Rule → Custom** → select exact program/service → exact protocol/port → **Scope: approved client IPs/subnets** → **Allow the connection** → actual required profiles → descriptive name. Select **Predefined** instead when the installed server role provides its own appropriate rules. This member still needs its approved DNS, domain authentication, time, policy and management paths. Preserve required traffic to DCs and installed-role rules; a DNS/LDAP-only rule list is not a complete domain-connectivity policy. Use [MB002](#mb002), [MB005](#mb005), and [MB001](#mb001) to test these dependencies.

🟩 **VERIFY:** Requery **ActiveStore**. Open new authorized RDP/WinRM sessions and test every required service from its client. An existing connected session can conceal a new-connection failure.

↩️ **UNDO / RECOVERY:** From the console, restore the one profile value or allow rule you just changed. Do not reset the whole firewall or disable every profile. [Firewall configuration](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure) · [profile command](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile).

<a id="s034"></a>
### S034 — Remove one unauthorized firewall exposure

🟦 **CHECK:** In `wf.msc` → **Inbound Rules**, examine enabled **Allow** rules with all programs, all ports, all remote addresses or an unexpected program. “Any” alone is not proof of a bad rule; required domain services may need broad port ranges.

Copy the exact rule **Name** from this inventory, not merely a duplicate DisplayName:

~~~powershell
Get-NetFirewallRule -PolicyStore ActiveStore -TracePolicyStore -Enabled True |
    Select-Object Name,DisplayName,Direction,Action,PolicyStoreSourceType,PolicyStoreSource
$CPRuleName = Read-Host 'Exact Name of the rule to inspect'
$CPRule = Get-NetFirewallRule -PolicyStore ActiveStore -Name $CPRuleName -ErrorAction Stop
$CPRule | Format-List Name,DisplayName,Enabled,Direction,Action,Profile
$CPRule | Get-NetFirewallPortFilter
$CPRule | Get-NetFirewallAddressFilter
$CPRule | Get-NetFirewallApplicationFilter
$CPRule | Get-NetFirewallServiceFilter
~~~
🟨 **FIX:** If the entire rule is confirmed unauthorized and locally owned:

~~~powershell
Disable-NetFirewallRule -Name $CPRuleName
~~~
If a required service merely has excessive scope, edit **that rule → Properties → Scope → Remote IP address → These IP addresses** and add all approved IPv4/IPv6 client addresses/subnets before removing **Any**. Do not change `LocalAddress` when you mean client addresses. For a GroupPolicy source, edit that exact rule in the identified winning GPO; a local disabled copy cannot cancel a domain allow.

🟩 **VERIFY:** Repeat the ActiveStore/filter queries; test an allowed client and, if available, a known unapproved source. Required traffic works and the unwanted exposure is gone.

↩️ **UNDO / RECOVERY:** `Enable-NetFirewallRule -Name $CPRuleName` for the locally disabled rule, or restore the original scope in its actual owner. [Rule source/effective policy](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule).

<a id="s035"></a>
### S035 — Set RDP access and require NLA when RDP is needed

🟦 **CHECK:**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
    Select-Object UserAuthentication,SecurityLayer,PortNumber
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -ErrorAction SilentlyContinue
~~~
🟨 **FIX — Desktop:** `SystemPropertiesRemote.exe` → **Remote**.

| README requirement | Select |
|---|---|
| RDP required | **Allow remote connections to this computer**, and **Allow connections only from computers running Remote Desktop with Network Level Authentication** |
| RDP explicitly unnecessary/prohibited and console works | **Don't allow remote connections to this computer** |

For required RDP, **Select Users** → remove only unapproved members; add only the exact approved RDP user/group. Administrators can already have access through their rights. Use [S009](#s009) for the local group and [S024](#s024) for **Allow/Deny log on through Remote Desktop Services**; a Deny right wins over Allow. Grant access only to the README-approved local or domain identities.

**Locally owned Core alternative — required RDP only:**

~~~powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication -Value 1
~~~
If prohibited instead, set only `fDenyTSConnections` to `1` from the console. Domain GPO equivalents are under **Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections / Security**: **Allow users to connect remotely by using Remote Desktop Services** and **Require user authentication for remote connections by using Network Level Authentication**. Preserve required certificates and compatible TLS settings.

🟩 **VERIFY:** Apply policy, inspect the effective settings and [firewall scope](#s034), then use `mstsc.exe` from the approved client for a **new actual login**. Required account succeeds; unauthorized account is denied without repeated bad-password attempts.

↩️ **UNDO / RECOVERY:** restore the single setting/membership/rule from the console. Never change RDP while it is your only working management path. [Remote Desktop access](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access).

<a id="s036"></a>
### S036 — Secure WinRM without breaking required management

🟦 **CHECK — WinRM is used by PowerShell remoting and server-management tools:**

~~~powershell
Get-Service WinRM
~~~
**If Stopped/Disabled and not required, stop this check and mark the remote-management portion N/A.** Do not accept a prompt to start it just to inspect endpoints. If required but stopped, first investigate the service/policy using S037; that is a repair, not a read-only check. **Only when already Running**, inspect:

~~~powershell
winrm.exe enumerate winrm/config/listener
winrm.exe get winrm/config/service
winrm.exe get winrm/config/service/auth
winrm.exe get winrm/config/client
Get-PSSessionConfiguration | Select-Object Name,Permission
~~~
**Expected:** only required listeners/endpoints and approved administrators; `AllowUnencrypted = false`. Basic authentication should be **false** unless an explicit, properly protected integration requires it. HTTP WinRM with Kerberos/Negotiate can encrypt message contents; port 5985 alone does not mean cleartext passwords. **TrustedHosts is a client-side destination list, not a server allowlist.**

🟨 **FIX — when locally managed and no required exception:**

~~~powershell
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $false
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $false
~~~
In a GPO, use **Windows Components → Windows Remote Management (WinRM) → WinRM Service** → **Allow unencrypted traffic = Disabled**, **Allow Basic authentication = Disabled**. Scope the actual WinRM firewall rules to approved management clients using S034. Do not change `TrustedHosts` to `*` or turn off authentication to solve a connection problem. Retain a required HTTPS listener/certificate.

For a workgroup, preserve the documented HTTPS or exact TrustedHosts configuration of the approved **client**. An empty TrustedHosts list is normal for domain Kerberos use. If WinRM is explicitly prohibited, confirm Server Manager/automation does not require it; then from the console stop **Windows Remote Management** in `services.msc`, set Startup type **Disabled**, and disable only its identified local inbound rules.

🟩 **VERIFY — domain example from the approved management client, using the actual FQDN:**

~~~powershell
$CPSession = New-PSSession -ComputerName 'SERVER_FQDN' -Credential (Get-Credential) -ErrorAction Stop
Invoke-Command -Session $CPSession -ScriptBlock { hostname.exe; whoami.exe }
Remove-PSSession $CPSession
~~~
For an existing HTTPS workgroup endpoint, add `-UseSSL` to New-PSSession and use its certificate-matching hostname. Do not bypass certificate validation. `Test-WSMan` alone only proves a service responds.

↩️ **UNDO / RECOVERY:** restore the precise previous authentication value, service startup mode or firewall rule and repeat the actual session. [WinRM security](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/winrm-security) · [WinRM settings](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management).

<a id="s091"></a>
### S091 — Apply the same firewall intent to IPv6

🟦 **CHECK:**

~~~powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias,IPAddress,PrefixLength
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess
~~~
An address of `::` means listening on all relevant IPv6 addresses; it is not automatically an unauthorized service. Windows firewall profiles cover IPv4 and IPv6. Rule scopes still need to include the approved clients in each address family.

🟨 **FIX:** Use S034 to inspect each relevant rule with its name/port/application/scope. **Rule → Properties → Scope → Remote IP address → These IP addresses** → add all required approved IPv4 **and** IPv6 addresses/prefixes; remove only the unauthorized broad scope. Do not blanket-disable IPv6 or ICMPv6 on domain machines.

🟩 **VERIFY:** Where IPv6 clients exist, test required access from an approved IPv6 client and denied access from an **authorized test client whose source IP should be blocked**. If none are available, record that live IPv6 access was not tested; do not claim a pass solely because IPv4 works.

↩️ **UNDO / RECOVERY:** restore the exact prior rule scope through its owner. [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).

## 7 · Targeted persistence, logging and session settings

**Time block: 3:05–3:30.**

Follow concrete findings and README requirements. WMI, service paths, protocol restrictions and device controls are conditional checks; do not rewrite every normal object or enable an unnecessary feature to finish a checkbox.

<a id="s066"></a>
### S066 — Remove one unauthorized startup entry

🟦 **CHECK:** Task Manager → **Startup** where available; File Explorer → `shell:startup` and `shell:common startup`. Read startup registry values:

~~~powershell
Get-CimInstance Win32_StartupCommand |
    Format-Table Name,Command,Location,User -Wrap
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue
~~~
HKCU is the **currently signed-in user**, not all users. If the finding concerns another profile, inspect its startup folder or an authorized session for that user; do not claim the current HKCU query covered everyone.

**Look for:** an unknown script/binary in user-writable Public/Temp/Downloads, an unexpected encoded PowerShell command, or an entry tied to a prohibited application. Verify its file, publisher and purpose; legitimate management software can use these locations too.

🟨 **FIX:** Task Manager → exact item → **Disable**, or export the exact registry parent key and delete the one confirmed planted **value**:

~~~powershell
Remove-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -Name 'EXACT_UNAUTHORIZED_VALUE'
~~~
Use the actual discovered key. Do not delete Run/RunOnce itself. For a Startup folder shortcut, record target/arguments before removing that one shortcut.

🟩 **VERIFY:** Requery and use a fresh affected-user sign-in; the unwanted process does not return and approved agents still start.

↩️ **UNDO / RECOVERY:** re-enable the exact legitimate item or restore its saved value/shortcut.

<a id="s067"></a>
### S067 — Disable a confirmed planted scheduled task

🟦 **CHECK:** `taskschd.msc` → **Task Scheduler Library**, including subfolders. Select a task → **General, Triggers, Actions**. Read exact actions **with their task identity**:

~~~powershell
Get-ScheduledTask | Select-Object TaskPath,TaskName,State
$CPTaskName = Read-Host 'Exact TaskName'
$CPTaskPath = Read-Host 'Exact TaskPath, including leading and trailing backslashes'
$CPTask = Get-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath -ErrorAction Stop
$CPTask | Format-List TaskPath,TaskName,State,Author
$CPTask.Actions | Format-List *
$CPTask.Principal | Format-List *
$CPTask.Triggers | Format-List *
~~~
**Look for:** an unauthorized payload/script, misleading author, unexpected SYSTEM execution or a trigger that recreates a prohibited account/service. A task under `\Microsoft\Windows` is not automatically genuine; an unsigned task is not automatically malicious.

🟨 **FIX:** Right-click that task → **Export** to a new protected backup file → **Disable**. Command alternative:

~~~powershell
Export-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath |
    Set-Content -LiteralPath (Join-Path $CPBackup ('task-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml')) -Encoding Unicode
Disable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath
~~~
If it is currently executing, inspect its running instance/payload before using **End**; disabling does not terminate an already-running action. Delete only if the README requires removal after evidence preservation.

🟩 **VERIFY:** Exact task is Disabled/absent, its confirmed unauthorized action is no longer running or recurring, and approved update/backup/domain tasks remain functional.

↩️ **UNDO / RECOVERY:** `Enable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath` for an incorrectly disabled legitimate task. An XML export does not preserve a stored run-as password.

<a id="s068"></a>
### S068 — Fix an unsafe service binary or replaceable path

🟦 **CHECK:** Complete S037. For the **exact executable**, without its command-line arguments:

~~~powershell
Get-AuthenticodeSignature -LiteralPath 'EXACT_SERVICE_EXE_PATH'
Get-FileHash -LiteralPath 'EXACT_SERVICE_EXE_PATH' -Algorithm SHA256
icacls.exe 'EXACT_SERVICE_EXE_PATH'
icacls.exe 'EXACT_PARENT_FOLDER'
~~~
**Expected:** executable and replaceable parent folders are not writable by ordinary users; the service uses its documented identity. Windows services running as SYSTEM are common and must not all be downgraded.

🟨 **FIX — select the actual problem:**

| Confirmed issue | Exact action |
|---|---|
| Unauthorized service/payload | Preserve config/hash, then S038; remove its prohibited owning software through the uninstaller. |
| Legitimate service file/folder grants ordinary users Modify/Write | **Properties → Security → Advanced** → add/retain required service/admin access, then remove only the excessive ACE from both file and replaceable parent. Follow inheritance handling in S056. |
| Executable path containing spaces is unquoted and a preceding path is user-writable | Record the complete original ImagePath; quote **only the executable path**, preserving arguments. Prefer the vendor's repair/configuration tool; do not wrap executable plus arguments in one quoted filename. |
| Windows-protected/vendor file replaced or corrupted | Preserve evidence and repair that component from its trusted source. Do not download a random replacement executable. |

For an exact locally configured service needing a corrected quoted path, export its one registry key first. This command alternative works in Windows PowerShell 5.1:

~~~powershell
$CPServiceName = Read-Host 'Exact service Name already verified'
Get-Service -Name $CPServiceName -ErrorAction Stop
$CPServiceKey = "HKLM:\SYSTEM\CurrentControlSet\Services\$CPServiceName"
Get-ItemProperty -LiteralPath $CPServiceKey -Name ImagePath
$CPServiceExport = Join-Path $CPBackup ('service-path-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.reg')
reg.exe export "HKLM\SYSTEM\CurrentControlSet\Services\$CPServiceName" $CPServiceExport
if ($LASTEXITCODE -ne 0) { throw 'Export failed; do not change the service path.' }
$CPBinaryPath = Read-Host 'Correct full command line, with only executable path double-quoted'
Set-ItemProperty -LiteralPath $CPServiceKey -Name ImagePath -Value $CPBinaryPath
sc.exe qc $CPServiceName
~~~
Use a new export filename for each service; do not overwrite the first record. In the prompt, a valid format is `"C:\Program Files\Vendor\Service.exe" --existing-argument`; use the actual executable/arguments, not that example. If any other service value, registry type or executable identity is uncertain, use its vendor repair instead.

🟩 **VERIFY:** Service still starts through its normal controlled restart, required client operation succeeds, and ordinary users cannot replace the executable/path.

↩️ **UNDO / RECOVERY:** restore exactly the old ImagePath or ACE, then restart only that service as needed.

<a id="s069"></a>
### S069 — Inspect WMI persistence; delete only an exact confirmed binding

🟦 **CHECK — advanced / finding-driven:**

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
    Format-List Filter,Consumer,CreatorSID
~~~
**Look for:** a filter bound to a consumer launching a confirmed unwanted script, download or executable. Legitimate monitoring/security products also use subscriptions. Record the filter's query, consumer command/script and binding; do not execute the payload.

🟨 **FIX — select the actual object:** save the relevant properties to the protected evidence folder first. Number the existing bindings so you can choose an object without retyping a wrapped or escaped WMI reference:

~~~powershell
$CPAllBindings = @(Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding)
for ($CPBindingNumber = 0; $CPBindingNumber -lt $CPAllBindings.Count; $CPBindingNumber++) {
    [pscustomobject]@{
        Index = $CPBindingNumber
        Filter = [string]$CPAllBindings[$CPBindingNumber].Filter
        Consumer = [string]$CPAllBindings[$CPBindingNumber].Consumer
    } | Format-List
}
$CPBindingChoice = Read-Host 'Index of the ONE confirmed malicious binding; cancel if uncertain'
if ($CPBindingChoice -notmatch '^\d+$') { throw 'No valid index selected; no removal made.' }
$CPBindingIndex = [int]$CPBindingChoice
if ($CPBindingIndex -ge $CPAllBindings.Count) { throw 'Index outside inventory; no removal made.' }
$CPSelectedBinding = $CPAllBindings[$CPBindingIndex]
$CPSelectedBinding | Format-List *
~~~
Proceed only if that stored object is the exact intended malicious binding:

~~~powershell
Remove-CimInstance -InputObject $CPSelectedBinding -Confirm
~~~
Do not clear `root\subscription`. Removing the binding stops that subscription's delivery but does not remove an already-running payload. If removal of the filter/consumer itself is explicitly required, requery **all remaining bindings first**. Only when none reference the exact malicious object, select its exact class and Name from the earlier inventory:

~~~powershell
$CPWmiClass = Read-Host 'Exact unused malicious object class: __EventFilter, CommandLineEventConsumer, or ActiveScriptEventConsumer'
if ($CPWmiClass -notin '__EventFilter','CommandLineEventConsumer','ActiveScriptEventConsumer') {
    throw 'Unexpected class; no removal made.'
}
$CPWmiName = Read-Host 'Exact Name of the unused confirmed malicious object'
$CPWmiObject = @(Get-CimInstance -Namespace root/subscription -ClassName $CPWmiClass |
    Where-Object Name -eq $CPWmiName)
if ($CPWmiObject.Count -ne 1) { throw 'Expected exactly one object; no removal made.' }
$CPWmiObject[0] | Format-List *
~~~
After checking its full identity and absence of remaining references, remove **only this displayed object** with `Remove-CimInstance -InputObject $CPWmiObject[0] -Confirm`. Repeat only for another separately confirmed unused malicious object.

🟩 **VERIFY:** That binding is absent, no remaining binding references the malicious consumer, its unwanted behavior stops, and legitimate monitoring still works.

↩️ **UNDO / RECOVERY:** a CIM text/XML export is evidence, not an automatic restoration command. If you cannot establish the exact object or restoration path for a legitimate product, leave the uncertain item unresolved and use the product's supported repair. [WMI bindings](https://learn.microsoft.com/en-us/windows/win32/wmisdk/--filtertoconsumerbinding).

<a id="s070"></a>
### S070 — Remove an unauthorized accessibility debugger redirect

🟦 **CHECK:**

~~~powershell
$CPIFEO = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options'
Get-ItemProperty "$CPIFEO\sethc.exe" -Name Debugger -ErrorAction SilentlyContinue
Get-ItemProperty "$CPIFEO\utilman.exe" -Name Debugger -ErrorAction SilentlyContinue
~~~
**Expected:** no unauthorized Debugger redirect from these accessibility tools to a shell or other planted executable. Missing key/value is normal. This check alone does not detect a replaced Windows binary.

🟨 **FIX:** `regedit` → exact affected key → **File → Export** to a new protected filename. Remove **only** the confirmed unauthorized Debugger value:

~~~powershell
Remove-ItemProperty -LiteralPath "$CPIFEO\sethc.exe" -Name Debugger
~~~
Use the utilman.exe path instead if that is the affected key; run both only if both are confirmed. If the binary itself was replaced, preserve evidence and use Windows component repair, not a downloaded copy.

🟩 **VERIFY:** Both queries show no planted redirect; normal accessibility tools still work without exposing a command shell.

↩️ **UNDO / RECOVERY:** restore only a mistakenly removed documented legitimate debugger value, never a confirmed backdoor.

<a id="s071"></a>
### S071 — Remove an unauthorized hosts-file redirect

🟦 **CHECK / BACK UP:**

~~~powershell
$CPHosts = Join-Path $env:SystemRoot 'System32\drivers\etc\hosts'
Get-Content -LiteralPath $CPHosts
Copy-Item -LiteralPath $CPHosts -Destination (Join-Path $CPBackup ('hosts-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.txt'))
notepad.exe $CPHosts
~~~
On Core without Notepad, use an approved editor/management method; do not overwrite the file with an assumed empty template.

🟨 **FIX:** Remove only the confirmed unauthorized hostname/IP line, such as a redirect of an update/scoring site to a wrong address. Preserve comments, legitimate localhost and README-required mappings. Save to the **same filename with no .txt suffix**.

🟩 **VERIFY:**

~~~powershell
ipconfig.exe /flushdns
[System.Net.Dns]::GetHostAddresses('REQUIRED_HOSTNAME')
~~~
Compare the application's normal name resolution and actual site access to the expected address. A direct DNS-server query bypassing local hosts behavior is not enough to test this edit.

↩️ **UNDO / RECOVERY:** restore the exact removed legitimate line or reviewed file backup.

<a id="s072"></a>
### S072 — Map an unexpected listener to its real owner

🟦 **CHECK:**

~~~powershell
Get-NetTCPConnection -State Listen |
    Sort-Object LocalPort |
    Format-Table LocalAddress,LocalPort,OwningProcess
Get-NetUDPEndpoint |
    Sort-Object LocalPort |
    Format-Table LocalAddress,LocalPort,OwningProcess
$CPProcessId = [int](Read-Host 'OwningProcess number to inspect')
Get-Process -Id $CPProcessId -ErrorAction SilentlyContinue |
    Select-Object Id,ProcessName,Path
Get-CimInstance Win32_Service |
    Where-Object ProcessId -eq $CPProcessId |
    Select-Object Name,DisplayName,StartName,PathName
~~~
Use `$CPProcessId`, not PowerShell's automatic read-only `$PID` variable. Shared host processes can own several legitimate services.

🟨 **FIX:** Match the actual application/service to the README. For a confirmed prohibited service use S038/S059; for an authorized service exposed to excessive networks use S034. Do not kill an unknown PID, block every high port or treat AD's dynamic RPC ports as automatically malicious.

🟩 **VERIFY:** The unwanted listener/exposure is gone, required listeners remain, and their approved clients still complete transactions.

↩️ **UNDO / RECOVERY:** restore the exact changed service/rule if the dependency was legitimate.

<a id="s073"></a>
### S073 — Enable PowerShell logging and confirm new events

🟦 **CHECK:** Winning local/domain GPO → **Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell**.

🟨 **FIX — when required or compatible with the image's logging policy:**

| Policy | Value |
|---|---|
| Turn on PowerShell Script Block Logging | **Enabled**; leave optional invocation start/stop logging off unless required |
| Turn on Module Logging | **Enabled → Module Names → Show → `*`** for all modules, or the exact required module list |
| Turn on PowerShell Transcription | Only if required; use an approved protected destination, not a public folder |

For **Core only when [MB003](#mb003) confirms these logging settings are locally owned**, after exporting the original exact policy key or recording that it was absent:

~~~powershell
$CPPSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell'
New-Item "$CPPSPolicy\ScriptBlockLogging" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ScriptBlockLogging" -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-Item "$CPPSPolicy\ModuleLogging\ModuleNames" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging" -Name EnableModuleLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging\ModuleNames" -Name '*' -PropertyType String -Value '*' -Force | Out-Null
~~~
🟩 **VERIFY:** Refresh policy, launch a **new** Windows PowerShell process and generate a harmless event:

~~~powershell
powershell.exe -NoProfile -Command "Get-Date"
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4103,4104
    StartTime=(Get-Date).AddMinutes(-5)
} -MaxEvents 10 | Select-Object TimeCreated,Id,Message
~~~
Look for the actual recent command: **4104** = script block, **4103** = module logging. Event Viewer path: **Applications and Services Logs → Microsoft → Windows → PowerShell → Operational**. These are Windows PowerShell 5.1 instructions; PowerShell 7 has a different policy/log arrangement. Command text may contain secrets, so use credential prompts instead of plaintext passwords and protect logs.

↩️ **UNDO / RECOVERY:** restore only the changed logging value/module list through its owner; remove a newly created value only if it was originally absent. [Windows PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1).

<a id="s074"></a>
### S074 — Give event logs useful capacity without stopping new events

🟦 **CHECK:** `eventvwr.msc` → **Windows Logs → Security → Properties**, then System/Application. Record maximum size and full-log behavior.

~~~powershell
wevtutil.exe gl Security
wevtutil.exe gl System
wevtutil.exe gl Application
Get-PSDrive -Name C | Select-Object Name,Used,Free
~~~
🟨 **FIX:** Use README retention rules. If none exist and the current policy is not stronger, a practical example is **Security: 196608 KB (192 MiB)** and **System/Application: 32768 KB (32 MiB)**, with **Overwrite events as needed (oldest events first)**. Keep larger valid limits. If evidence retention requires archiving, select **Archive the log when full, do not overwrite events** and confirm adequate protected disk space.

Do not choose **Do not overwrite events** without an archive/collection plan; a full log can stop accepting new events. Do not clear logs. Preserve needed evidence before changing retention.

**Command alternative — only for the explicitly chosen overwrite example:**

~~~powershell
wevtutil.exe sl Security /ms:201326592 /rt:false /ab:false
wevtutil.exe sl System /ms:33554432 /rt:false /ab:false
wevtutil.exe sl Application /ms:33554432 /rt:false /ab:false
~~~
🟩 **VERIFY:** Repeat `wevtutil gl`; native commands use **bytes**, the GUI uses **KB**. Check a new authorized logon to this member using [S022](#s022). Its interactive logon event is on this server; domain credential-validation events may instead be on the authenticating DC. Match the event host, account and actual test.

↩️ **UNDO / RECOVERY:** restore prior size/retention through the same owner without clearing existing events. [wevtutil options](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).

<a id="s075"></a>
### S075 — Disable LLMNR after confirming proper DNS works

🟦 **CHECK:** Resolve required server/share names normally first. In the winning GPO → **Administrative Templates → Network → DNS Client → Turn off multicast name resolution**.

🟨 **FIX:** Set that policy to **Enabled**. The wording is inverted: enabling “Turn off…” disables LLMNR.

For locally managed Core only:

~~~powershell
$CPDNSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient'
New-Item -Path $CPDNSPolicy -Force | Out-Null
New-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast -PropertyType DWord -Value 0 -Force | Out-Null
Get-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast
~~~
🟩 **VERIFY:** Policy results show Enabled / effective value **0**; required FQDN and intended short-name access still work. Fix a missing DNS record/suffix rather than relying on fallback name resolution.

↩️ **UNDO / RECOVERY:** restore the original one policy/value if a documented requirement depends on LLMNR. [DNS Client policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient).

<a id="s076"></a>
### S076 — Disable NetBIOS only on a compatible interface

🟦 **CHECK:** Legacy applications/WINS can require NetBIOS. Inventory:

~~~powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
~~~
Values: **0 = DHCP/default**, **1 = Enabled**, **2 = Disabled**.

🟨 **FIX — when no required dependency exists:** `ncpa.cpl` → correct adapter → **Properties → Internet Protocol Version 4 → Properties → Advanced → WINS → Disable NetBIOS over TCP/IP** → OK.

**Core alternative — one adapter, using the Index just shown:**

~~~powershell
$CPAdapterIndex = [int](Read-Host 'Index of the one adapter to change')
$CPAdapter = Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "Index=$CPAdapterIndex"
$CPAdapter | Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
Invoke-CimMethod -InputObject $CPAdapter -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=[uint32]2}
~~~
🟩 **VERIFY:** A method ReturnValue of **0** indicates success, **1** requests a restart; other values require investigation. Requery the adapter and test required DNS/SMB/domain access.

↩️ **UNDO / RECOVERY:** restore that adapter's exact former 0/1/2 setting, not every network interface. [Adapter settings](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration) · [SetTcpipNetbios](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/settcpipnetbios-method-in-class-win32-networkadapterconfiguration).

<a id="s077"></a>
### S077 — Turn off AutoPlay and automatic AutoRun commands

🟦 **CHECK:** Open the AutoPlay Policies path below and record the current three settings and their winning GPO using [MB003](#mb003). Confirm which automatic media actions the README prohibits; ordinary authorized storage access is a separate decision.

🟨 **FIX:** Winning local/domain GPO → **Computer Configuration → Administrative Templates → Windows Components → AutoPlay Policies**:

| Policy | Exact value |
|---|---|
| Turn off AutoPlay | **Enabled → All drives** |
| Set the default behavior for AutoRun | **Enabled → Do not execute any autorun commands** |
| Disallow AutoPlay for non-volume devices | **Enabled**, if available/required |

These policies suppress automatic actions; they do not prohibit ordinary access to authorized storage. Use S080 only if storage access itself must be restricted.

🟩 **VERIFY:** Refresh policy and inspect Group Policy Results. An approved benign removable device does not automatically launch software, while intended access still works. Do not insert untrusted test media.

↩️ **UNDO / RECOVERY:** restore the exact prior policy if required workflow needs a documented exception. [AutoRun/AutoPlay policy settings](https://learn.microsoft.com/en-us/azure/governance/policy/samples/guest-configuration-baseline-windows).

<a id="s078"></a>
### S078 — Lock an idle interactive session

🟦 **CHECK:** Record the current Machine inactivity limit and applicable screen-saver/session settings. Confirm their owner with [MB003](#mb003), preserve a working approved unlock credential, and leave time for the required restart plus the actual idle interval.

🟨 **FIX — computer policy:** **Security Options → Interactive logon: Machine inactivity limit** → README seconds; a compatible example is **900 seconds (15 minutes)**. Keep a stricter working timeout. A value of **0** disables this limit.

For locally managed settings:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -ErrorAction SilentlyContinue
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -PropertyType DWord -Value 900 -Force | Out-Null
~~~
The machine-inactivity policy requires a **restart** to take effect; record it for S092. On Desktop Experience, ensure a supported screen saver is active as required for the policy: **User Configuration → Administrative Templates → Control Panel → Personalization** → **Enable screen saver = Enabled**, **Password protect the screen saver = Enabled**, **Screen saver timeout = 900**. Use **Screen Saver Settings** to select an existing supported screen saver, rather than assuming “None” will prove the intended timeout. Keep a stronger compatible policy.

🟩 **VERIFY:** Test the **actual session** locks and requires credentials. At the VM console use **Win+L**; inside RDP use **Ctrl+Alt+End → Lock** so you lock the server session rather than your client. Manual lock proves credential protection; after the required restart, leave an appropriate session idle during other work to verify its configured timeout. Do not confuse lock with forced logoff/disconnection, which may terminate required work. Server Core has no desktop screen saver: verify its supported console/remote-session protection and record any idle-lock behavior you could not test; do not install a desktop or label an untested desktop timeout as passed.

↩️ **UNDO / RECOVERY:** restore only the prior timeout/screen-saver setting. [Machine inactivity policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).

<a id="s079"></a>
### S079 — Enable browser protection appropriate to the version

🟦 **CHECK:** Identify the installed Server version and browser, then inspect its current protection and required management sites using [S065](#s065). Determine whether IE ESC actually exists on this installation before attempting its version-specific setting.

🟨 **FIX:** For installed Edge, use S065: SmartScreen **On** and required unwanted-app blocking **On**. If Explorer SmartScreen policy is required, in **Windows Components → Windows Defender SmartScreen → Explorer** set **Configure Windows Defender SmartScreen = Enabled**, with **Warn and prevent bypass** when compatible.

On versions with Internet Explorer Enhanced Security Configuration, **Server Manager → Local Server → IE Enhanced Security Configuration → Administrators: On, Users: On**, unless an explicit legacy requirement specifies otherwise. Add only a required trusted site through its approved policy rather than disabling protection globally.

**VERSION:** Windows Server **2025 removes the standalone Internet Explorer application**. Do not install it or hunt for an absent IE ESC switch. Server Core/browser-absent machines mark the absent browser-only item N/A.

🟩 **VERIFY:** Browser effective policy/protection matches the requirement and required management pages load.

↩️ **UNDO / RECOVERY:** restore only an incorrect site/policy change. [Removed Server features](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) · [IE ESC scope](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-ie-esc).

<a id="s080"></a>
### S080 — Restrict only the removable-storage access actually prohibited

🟦 **CHECK:** Compare the README with existing Removable Storage Access policy and its winning GPO. Record the exact permitted read/write/execute operations and any approved backup/evidence device before choosing a deny setting.

**APPLIES:** README explicitly restricts removable media; otherwise this is optional, not a universal server fix.

🟨 **FIX:** Winning GPO → **Computer Configuration → Administrative Templates → System → Removable Storage Access**:

| Requirement | Set to Enabled |
|---|---|
| Read-only removable disks | **Removable Disks: Deny write access** |
| No execution from removable disks | **Removable Disks: Deny execute access** |
| No removable-storage access at all | **All Removable Storage classes: Deny all access**, only when explicitly required and compatible |

A deny-all setting overrides narrower allowances. Do not apply unrelated **Device Installation Restrictions** that would disable keyboards, VM integration or an approved backup/evidence drive.

🟩 **VERIFY:** Refresh policy; use only approved benign media to test the exact denied operation and required permitted operation. Keyboard/VM input still works.

↩️ **UNDO / RECOVERY:** restore that one policy and retest. [Removable storage policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage).

## 8 · Final verification and recovery

**Time block: 3:30–4:00.**

Begin this section at 3:30 even if optional items remain. Complete the general final transaction checks and the member-specific health pass in this same reserve.

<a id="s092"></a>
### S092 — Final thirty minutes: fresh sessions, actual work and recovery

🟦 **CHECK — at 3:30, stop optional changes.** Finish current verification; list pending restarts and unresolved findings.

🟨 **FIX — finish only required work and use the following verification sequence:**

1. **Fresh approved administrator login:** confirm the right local/domain identity and elevation. Keep the existing console session until this succeeds.
2. **Fresh approved ordinary-user test:** test that user's required share/app/domain access. Use the intended ordinary-user resource path; do not grant new administrator or interactive-server rights merely to make a test pass.
3. **Effective policy:** refresh the appropriate policies, inspect current results and recheck any setting previously reverting. Close/reopen user sessions after group changes; an old token is not proof.
4. **Required role transactions:** use the table below. A service being Running or a TCP port answering is insufficient.
5. **Restart only if required by completed updates/features/settings:** use **Start → Power → Restart** or `Restart-Computer` from the console after coordinating with teammates and saving work. Do this early enough in the reserve to allow boot and recovery. Do not kill an active update installation to meet the schedule.
6. **After restart:** repeat admin login, required transactions, antivirus/firewall status, update status and Scoring Report. Read any exact remaining penalty, change one relevant item and verify it.

🟩 **VERIFY — record the actual required transaction results:**

| Role / requirement | Pass evidence |
|---|---|
| Domain member | Approved domain user authenticates; internal DNS/time/trust and intended GPOs work; complete the [member health pass](#member-final) below |
| DNS / DHCP | Correct answers from the intended DNS server / a real approved client receives correct lease options |
| IIS / FTP | Correct client URL/content/authentication / real list/download/upload using required encryption |
| SMB | New approved read/write operation works; unauthorized access does not |
| RDP / WinRM | New authenticated connection from the permitted management client succeeds |
| Logging / antivirus / updates | Recent expected events, active approved protection, finished update status; pending work explicitly recorded |

↩️ **UNDO / RECOVERY — if a regression appears:** record the failed transaction and score change → identify the last relevant edit in your log → restore its exact original setting/object → retry the same client action → refresh score. Do not restore all policy, reset the firewall, unjoin/rejoin the domain or repeatedly reboot as a guess.

**Finish:** Save required answers/evidence and your change log; note final score, time, tested services and unresolved items. Use the image's official finish/submission procedure if it has one. A checkbox with no working verification remains unresolved.

<a id="member-final"></a>
### Final member health pass

Finish [S092](#s092), including score/status and any required update reboot. Keep your console session and verified local recovery credentials available. Perform this read-only member health pass after the last policy refresh/reboot:

~~~powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
Test-ComputerSecureChannel -Verbose
Get-DnsClientServerAddress | Format-Table InterfaceAlias,AddressFamily,ServerAddresses -AutoSize
$CpMemberDomain = (Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.$CpMemberDomain" -Type SRV
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-final.html' /f
net accounts
auditpol /get /category:*
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
~~~
Check these outcomes, not just whether the commands ran:

- [ ] Correct domain/member role and `Test-ComputerSecureChannel = True`.
- [ ] Approved internal DNS and successful domain locator lookup.
- [ ] Intended domain time configuration and successful synchronization.
- [ ] Effective policy values persist, with expected winning GPOs and no unresolved refresh error.
- [ ] Required local and domain users can make fresh authorized logins; the recovery administrator still works.
- [ ] Approved ordinary users have the correct permissions, with no unintended local administrator membership.
- [ ] Each README-required client transaction passes under its intended identity.
- [ ] Updates/protection/firewall are in the intended state, logs remain available, and final score/time plus unresolved issues are recorded.

<a id="member-recovery"></a>
### If a required function fails, use the smallest matching recovery

| Symptom after a change | First check | Targeted recovery |
| --- | --- | --- |
| Domain logon, policy refresh, or trust fails | DNS entries, DC SRV resolution, time, adapter connectivity | Restore the recorded adapter DNS/time setting if it was changed incorrectly. Retest before considering the conditional trust repair in [MB001](#mb001). |
| A local membership returns | Restricted Groups or Group Policy Preferences | Correct the exact authorized policy item; repeated local removal will not persist. |
| Authorized user loses console/RDP access | Identity, group, Allow/Deny right, RDP/firewall, fresh token | Restore the exact removed approved membership/right or last relevant rule from the open recovery session. Do not add Everyone/Domain Users. |
| A service/task fails after a password or rights change | Its configured identity, password dependency, service/batch right | Restore the prior authorized right or update that exact service/task credential through its management UI. Test the actual task. |
| Share/application fails after policy hardening | Last changed ACL, authentication option, signing/TLS requirement | Restore only that recorded value and rerun the approved ordinary-client test. |
| Local policy changes vanish after refresh | Winning GPO | Fix the authorized owner, or document the scope/permission blocker. Do not disable Group Policy. |
| One change caused a score drop or required transaction failure | The change log and last passing test | Undo the last relevant change, wait for the normal status update, and repeat the functional test. Avoid stacking more changes while the cause is unclear. |

If a dependency outside your authorized member-server scope remains broken, record its exact error, the required owner/action, and the checks you could still complete. Do not label an untested required service as verified.

## 9 · Microsoft references and verification scope

The commands and policy distinctions above were checked against the following Microsoft references. Apply documentation for the installed Server release; feature availability and effective settings can differ by build, installed role, GPO, and third-party protection. This is a documentation review, not a claim of executing hardening or obtaining a particular score on a competition image.

- [Local accounts and built-in identities](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
- [Local group membership, SID selection, and 64-bit PowerShell limitation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember)
- [Test-ComputerSecureChannel, member scope, and conditional repair](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel)
- [DNS client settings for domain members](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Windows Time tools, domain hierarchy, and NT5DS](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [gpresult and Resultant Set of Policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)
- [Restricted Groups membership behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/description-of-group-policy-restricted-groups)
- [Account-policy scope on domain members](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj852214%28v%3Dws.11%29)
- [Local account policy with net accounts](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/net-commands-on-operating-systems)
- [Password complexity requirements](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements)
- [Built-in Administrator status and recovery access](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/accounts-administrator-account-status)
- [Advanced audit subcategory precedence](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/audit-force-audit-policy-subcategory-settings-to-override)
- [Act as part of the operating system](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system)
- [LAN Manager authentication levels](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level)
