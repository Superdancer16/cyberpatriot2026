# Windows Server — standalone / workgroup four-hour beginner guide

**After the starting page identifies this server as standalone, stay in this guide.** It contains the full preparation, account, policy, antivirus, software, service, firewall and final-verification instructions. Use the [one complete standalone checklist](Checklists/windows-server-standalone-checklist.md) to record all 73 task results.

Use this guide only when **`ProductType = 3`, `DomainRole = 2`, and `PartOfDomain = False`**. These procedures cover Windows Server **2016, 2019, 2022 and 2025** with each relevant version exception stated in its card. The image README supplies the actual requirements and overrides every example; keep stronger compatible settings. A guide cannot know hidden point values or guarantee a score.

Keep open the image README, Scoring Report, this guide, its checklist, and an elevated Windows PowerShell window. Preserve required question evidence before deleting anything; [Server forensics](forensics.md) remains a separate reference. If the identified role is wrong, return only to the [initial identification and chooser](windows-server.md#s002).

## Four-hour route

The clock includes the first few minutes already spent reading the README and identifying the image. Continue from that elapsed time; do not restart a separate four-hour timer here.

| Elapsed time | What to do in this guide | Finish condition |
|---|---|---|
| **0:00–0:10** | [ST001 and S003–S005: confirm role, console, backups and client tests](#st001) | README allowed list, starting score, usable admin recovery, protected backups |
| **0:10–0:50** | [S031–S032: start trusted updates](#s031), then [S006–S010: local users and groups](#s006) | Accounts match the README; update errors/pending restart recorded |
| **0:50–1:30** | [S016/S020/S019: passwords and lockout](#s016), then [UAC, auditing, rights and Security Options](#s021) | Correct local settings and a fresh approved login; required services retain their credentials |
| **1:30–1:55** | [S027–S030: Defender](#s027), [S059–S065: prohibited software/media and browser](#s059) | Active approved protection; confirmed prohibited items addressed; required content preserved |
| **1:55–2:40** | [Services/features](#s037), then only the required [IIS/FTP](#s042), [DNS/DHCP](#s047), [SMB](#s054) cards | Real approved client transactions pass for every required role |
| **2:40–3:05** | [S033–S036: firewall and remote access](#s033), [S072 listeners](#s072), [S091 IPv6](#s091) | New approved connections work; unauthorized exposure removed |
| **3:05–3:30** | [Targeted persistence/redirects](#s066), [logging](#s073), [AutoPlay/screen/browser protection](#s077); only relevant optional checks below | Exact findings corrected and verified; updates/restarts reviewed |
| **3:30–4:00** | [S092: fresh sessions, necessary restart, actual role tests and recovery](#s092) | Final score, verified client operations and unresolved items recorded |

**At 3:30, stop adding optional hardening changes and start final verification.** An unclear optional item gets an exact follow-up note after about five minutes. A broken login, required service or scoring function takes priority. Required-role and advanced cards are lookups for what the image actually needs, not a second complete pass.

### Choose the required service cards

| Required workgroup service | Local cards | Decision to preserve |
|---|---|---|
| Websites / FTP | [S042–S046](#s042), [S088 dependencies](#s088) | Actual site, authentication model, pool identity, content access and FTP control/data connections |
| SMB file sharing | [S054–S058](#s054) | `SERVERNAME\username`, approved share plus NTFS access, and compatible signing |
| DNS | [S047–S049](#s047) | Required records/forwarders; secure-only AD updates are unavailable on a file-backed workgroup zone |
| DHCP | [S050–S051](#s050) | Approved lease range/options; AD authorization is N/A here |
| Printing | [S039](#s039) | Required print/application dependency before stopping Spooler |
| Other services / certificates / protocol findings | [S037](#s037), [S040](#s040), [S089–S090](#s089) | Required workload and actual client compatibility |

### Legend

🟦 **CHECK** = inspect the named account/setting and record its original state.

🟨 **FIX** = choose the applicable action; GUI and command paths are alternatives.

🟩 **VERIFY** = read the result back and test the required login/service.

↩️ **UNDO / RECOVERY** = restore only the mistaken change when a real regression needs it.

After a small related change, verify it, refresh the Scoring Report and record the actual point change. No point change does not prove failure; a successful command does not prove a required service still works.

## Copy, paste and edit correctly

1. **Desktop Experience:** Start → type **Windows PowerShell** → right-click → **Run as administrator**. Use built-in **64-bit Windows PowerShell 5.1**, not **Windows PowerShell (x86)**. All command blocks below use PowerShell even when they call `net.exe`, `reg.exe` or `sc.exe`.
2. **Server Core:** use the VM console and Windows PowerShell; `sconfig` provides update and remote-access menus. Choose the option by its displayed label. Missing desktop snap-ins are normal. Use a supported command alternative or an already approved remote management method; do not install Desktop Experience or open broad management access just to follow a GUI path.
3. Copy one code block at a time, without its surrounding fence. Read the check and the conditions before pasting a fix. Recovery commands are not part of the normal fix.
4. Replace quoted placeholders such as `'EXACT_SHARE'`, `'SERVERNAME\ApprovedReaders'`, `'SERVER_FQDN'` and `'APPROVED_IP'` with values from the README and preceding inventory. Account names use **one backslash**; a UNC share path starts with **two**: `\\server\share`. A `Read-Host` prompt asks for the actual value, without quote marks.
5. Keep the same elevated window open. [S004](#s004) creates the protected backup folder and initializes `$CPBackup` before any later command uses it. After a restart, restore that variable using `$CPBackup = Read-Host 'Full path to your original backup folder'`; check that this is the existing protected folder. Other card variables require rerunning that card's read-only inventory.
6. **A failed command stops that step.** Check elevation, version, installed role and the actual policy owner. Missing commands/parameters do not mean a setting is absent or secure. Do not install an unneeded role or unrelated replacement module to make an optional check run. An absent unneeded feature is N/A; an absent required feature is unresolved.
7. Keep the approved recovery administrator at the VM console until fresh login and required service tests succeed. Do not put passwords into commands, screenshots, transcripts or the checklist.

~~~powershell
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
Get-Command Get-LocalUser,Get-LocalGroupMember,Set-LocalUser
~~~

**Expected:** PowerShell 5.1, `True`, and the three local-account commands. If missing, reopen the normal 64-bit Windows PowerShell or use **Computer Management → Local Users and Groups** where available. Microsoft documents the [32-bit LocalAccounts limitation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/?view=powershell-5.1).

### Where to change this server's policy

| Setting | Local editor | Verify |
|---|---|---|
| Accounts, audit policy, User Rights Assignment and Security Options | `secpol.msc` → the exact named category | Reopen the setting; use the card's readback and fresh-login test |
| Administrative Templates | `gpedit.msc` → **Computer Configuration → Administrative Templates**; user settings use **User Configuration** | Refresh the appropriate local policy, reopen it and test actual behavior |
| Firewall | `wf.msc`; inspect the effective **ActiveStore** and the rule's policy source | New approved client connection and actual required transaction |
| A setting controlled by an approved management product | Its existing authorized management owner | Confirm the intended value persists and required behavior works |

This standalone server has no domain-root password GPO to edit. In `gpedit.msc`, security settings are under **Computer Configuration → Windows Settings → Security Settings**; `secpol.msc` opens those security categories directly. Use [S025](#s025) if a setting reverts, rather than repeatedly forcing a registry value. The Core password-policy alternative is included in [S016](#s016).

## 1 · Preparation and standalone identity — finish by 0:10

The first ten minutes include the README/OS identification already completed in the starting guide. Confirm that result, preserve local administrator access, then create the backup folder before any later card uses `$CPBackup`.

<a id="st001"></a>

### ST001 — Confirm standalone / workgroup state

🟦 **CHECK** — Read the actual role, before changing accounts.

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory,IPv4Connectivity
whoami
~~~

**Expected for this guide:** `ProductType = 3`, `DomainRole = 2`, `PartOfDomain = False`. `Domain` contains the workgroup name; the property name does not prove domain membership. A workgroup interface normally uses Public or Private, not DomainAuthenticated.

🟨 **FIX** — Confirm the chosen guide. If `DomainRole = 3`, or `DomainRole = 4/5` with `ProductType = 2`, stop using this guide and return to the [initial server identification and chooser](windows-server.md#s002). Investigate an inconsistent result before account changes. Changing workgroup/domain membership is not a routine hardening fix. Do not unjoin, join, rename, or promote the server to match this guide.

For a local sign-in, choose **Other user** and enter `.\ActualUserName` or `SERVERNAME\ActualUserName`, using the server name just displayed. In remote client credential prompts, use the explicit **server name**, because `.` can refer to that client.

🟩 **VERIFY**: an approved local administrator can sign in and launch an elevated PowerShell window. Keep that recovery session open.

↩️ **UNDO / RECOVERY**: This identification card changes nothing and needs no undo.

<a id="s003"></a>

### S003 — Keep a working administrator and console

🟦 **CHECK**:

~~~powershell
whoami.exe
whoami.exe /groups
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
~~~

**Expected:** the last line is `True`; the account is an approved administrator. On Desktop Experience the title normally begins **Administrator**.

🟨 **FIX**: Keep the VM console available and this elevated window open. Test another login using an **existing approved administrator** before changing credentials, admin membership, rights, RDP or firewall. On this standalone server, `.\username` selects a local account at its console. From another computer, use `SERVERNAME\username` with this server's actual name. Do not create an unlisted “backup admin.”

🟩 **VERIFY**: A new session can authenticate and elevate.

↩️ **UNDO / RECOVERY**: If it cannot, correct that problem using the still-open authorized session before continuing.

<a id="s004"></a>

### S004 — Save protected, non-overwriting backups

🟦 **CHECK**: Complete [S003](#s003) first. Keep the approved elevated administrator session open; inspect the backup folder permissions before writing any exports.

🟨 **FIX** — once, in the same elevated PowerShell window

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

🟩 **VERIFY**: INF and WFW files exist and have nonzero lengths. Do not put passwords, private keys or backups in a public share. A workgroup `gpresult` report may show only Local Group Policy or no RSoP data. Inspect the exact local settings in [S025](#s025); absence of a report does not prove a policy is correct.

Before an individual edit, copy/export that exact file, registry key, ACL, task or local policy to a new file here. Record its original setting. Use the VM's supported snapshot function only if image rules allow it.

↩️ **UNDO / RECOVERY**: Restore the **one changed value/object** first. These exports are references, not a reason to import all security policy or replace the whole firewall. Such an import can erase other successful fixes. A configuration export does not back up user data or application databases.

<a id="s005"></a>

### S005 — Record required roles and working client tests

🟦 **CHECK**:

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

🟨 **FIX**: Match installed roles to the README. Record actual server hostname, workgroup, IPs, client subnets, URLs, share names and local test account names. Keep existing network configuration unless a specific value is wrong.

| Required role | Real test to record now and repeat later |
|---|---|
| DNS | Query a required internal name and an allowed external name through this DNS server |
| DHCP | An approved test client receives its expected subnet, router and DNS options |
| IIS / FTP | Open the expected page / authenticate and list or transfer a permitted test file |
| SMB | Approved ordinary user reads and, when allowed, writes to the named share |
| RDP / WinRM | Fresh authenticated session from an approved management computer |

🟩 **VERIFY**: The recorded list identifies each required role, its approved clients and the real transaction to repeat after changes.

↩️ **UNDO / RECOVERY**: This card inventories configuration and saves a reference CSV; it does not change a role or network setting.

## 2 · Start updates and fix local accounts — 0:10–0:50

Start trusted updates, then work on accounts while downloads run. Keep the current administrator console open and use the exact README-approved local names.

<a id="s031"></a>

### S031 — Start trusted Windows security updates early

🟦 **CHECK**: Record the current update state and any pending restart.

🟨 **FIX**: Desktop → **Settings → Update & Security → Windows Update** (or **Settings → Windows Update**) → **Check for updates** → install applicable security/cumulative updates through the configured authorized source. Core: run `sconfig` → **Download and Install Updates** → choose appropriate quality updates. Record “restart required.”

Do not switch away from a required WSUS server, install a new Windows release, download a random update script, or reboot while a teammate is changing accounts/roles. If a scan fails, record the exact error, then check [DNS](#s047), [hosts](#s071), clock, disk space and the configured update source.

🟩 **VERIFY**: Update interface/history shows the selected update installed successfully, a fresh check completes, and any required restart is handled at [S092](#s092). `Get-HotFix` is a useful inventory, but its count does not prove every applicable update is installed.

↩️ **UNDO / RECOVERY**: use the specific update's supported uninstall/recovery procedure only if a confirmed regression requires it; avoid broad rollback of successful fixes. [SConfig](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig).

<a id="s032"></a>

### S032 — Keep automatic updates configured

🟦 **CHECK**: In `gpedit.msc` → Local Group Policy, **Computer Configuration → Administrative Templates → Windows Components → Windows Update**. Newer templates place **Configure Automatic Updates** under **Manage end user experience**. Inspect:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — if the README has no schedule and no working managed schedule already exists **Configure Automatic Updates = Enabled → 4 - Auto download and schedule the install → Every day → 03:00**. Keep intended WSUS/intranet update URL. Where available, **No auto-restart with logged on users for scheduled automatic updates installations = Enabled**. Do not weaken an existing enforced deadline or assume this option cancels every restart policy.

🟩 **VERIFY**: Refresh local computer policy with `gpupdate /target:computer /force`, reopen the exact local setting and check Windows Update for intended management source/schedule. A local registry value can be overridden.

↩️ **UNDO / RECOVERY**: restore the one prior policy choice and schedule. [Windows Server update policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/4-configure-group-policy-settings-for-automatic-updates).

<a id="s006"></a>

### S006 — Inventory and classify local users

🟦 **CHECK** — List all accounts, including disabled accounts. Open **Win+R → `lusrmgr.msc` → Users**. The **Name** column is the sign-in name; Full Name is not necessarily the same. Double-click an account to see its disabled/expiry options and **Member Of** tab.

~~~powershell
Get-LocalUser | Sort-Object Name | Format-Table Name,Enabled,PasswordRequired,PasswordExpires,LastLogon,SID -AutoSize
whoami /user
~~~

In the tracker, mark each account **approved administrator**, **approved ordinary user**, **built-in/service**, or **confirmed unauthorized**. A missing last-logon date or an unfamiliar name alone is not proof that an account should be removed. Preserve built-in identities such as DefaultAccount/WDAGUtilityAccount where present; identify Guest/Administrator by their SIDs in [S010](#s010).

Before changing an account used by a service or task, inventory those dependencies:

~~~powershell
Get-CimInstance Win32_Service | Select-Object Name,StartName,State | Sort-Object StartName
Get-ScheduledTask | Select-Object TaskPath,TaskName,@{Name='RunAs';Expression={$_.Principal.UserId}}
~~~

🟨 **FIX** — Compare the exact usernames with the README. Do not add every authorized user to Administrators. If an existing account must be usable but is disabled, first confirm its approved purpose and password, then open its Properties and clear **Account is disabled**. If the README explicitly requires a missing local user, right-click **Users → New User**, enter the exact username and an approved strong password. For a normal required human account, leave **Account is disabled**, **User cannot change password**, and **Password never expires** unchecked unless the README specifies an exception. Clear the initially selected **User must change password at next logon** unless the scenario requests it; do not require that interactive change for unattended service identities. Create the user as an ordinary user; add only the groups the README requires.

Command alternative for **one missing required human account**; run only after confirming it is absent:

~~~powershell
$NewLocalName = Read-Host 'Exact missing username required by the README'
$NewLocalPassword = Read-Host 'New approved password' -AsSecureString
New-LocalUser -Name $NewLocalName -Password $NewLocalPassword
$UsersGroup = Get-LocalGroup -SID 'S-1-5-32-545'
Add-LocalGroupMember -Group $UsersGroup.Name -Member "$env:COMPUTERNAME\$NewLocalName"
Remove-Variable NewLocalPassword
~~~

🟩 **VERIFY**: rerun the inventory; the required account is present and only has the intended memberships. [S008](#s008) covers administrator membership. The `PasswordRequired` flag is an account setting; it does not reveal whether an existing password is empty or strong.

↩️ **UNDO / RECOVERY**: if you created the wrong account, disable that exact new account in [S007](#s007) while checking its dependencies. Deleting an account destroys its SID; creating the same name later does not restore its permissions.

<a id="s007"></a>

### S007 — Disable a confirmed unauthorized local user

🟦 **CHECK** — Confirm identity, approval status, and dependencies first. In **`lusrmgr.msc` → Users → account → Properties**, record its username, enabled state and memberships. Check the service/task inventory from S006. Never disable the current recovery administrator, a required service identity, or an account solely because it is unfamiliar.

~~~powershell
$TargetLocalName = Read-Host 'Exact confirmed unauthorized local username'
Get-LocalUser -Name $TargetLocalName | Format-List Name,Enabled,SID,Description
whoami /user
~~~

Compare the account SID with the current account. This **CHECK does not disable anything**.

🟨 **FIX** — Disable that account. GUI: double-click the account → tick **Account is disabled** → **Apply → OK**. Or, after confirming the account shown above:

~~~powershell
Disable-LocalUser -Name $TargetLocalName
~~~

Disabling preserves the account, SID and profile while stopping new logons. If the README explicitly requires **deletion**, preserve required evidence first, confirm that no required role depends on the account, and then delete only that account in Users → right-click → **Delete**. Do not recursively delete user profiles or home folders as part of this step.

🟩 **VERIFY**:

~~~powershell
Get-LocalUser -Name $TargetLocalName | Select-Object Name,Enabled,SID
~~~

Expected: `Enabled = False`, or absent if explicitly deleted. The approved admin must still elevate. Existing logon sessions can remain after an account is disabled; if the scenario requires ending an unauthorized session, use **Task Manager → Users**, select only that confirmed session and **Sign off** after preserving needed evidence. This closes its applications and can discard its unsaved work.

↩️ **UNDO / RECOVERY**: to reverse an accidental disable of an approved account, untick **Account is disabled**, or use `Enable-LocalUser -Name $TargetLocalName` after rechecking the name. Deletion has no simple local undo: recreating the username produces a new SID and does not restore the former account's access.

<a id="s008"></a>

### S008 — Correct local Administrators membership

🟦 **CHECK** — Keep at least one known, approved admin. Open **`lusrmgr.msc` → Groups → Administrators → Properties**. On a non-English installation the name differs; the following SID selects the built-in group regardless of language:

~~~powershell
$AdminGroup = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $AdminGroup.Name | Format-Table Name,ObjectClass,SID -AutoSize
~~~

Compare every returned member to the README's **administrator** list. Ordinary authorized users are not automatically authorized administrators. Do not remove the only usable admin or assume a renamed built-in Administrator is unauthorized; check S010.

🟨 **FIX** — Remove one unapproved membership. GUI: select the exact member → **Remove → Apply**. Keep the account itself if it is an approved ordinary user. To add a required missing administrator, **Add → Locations → select this server → enter the local username → Check Names → OK → Apply**.

Command alternative for removing one displayed member:

~~~powershell
$AdminMember = Read-Host 'Exact unapproved member from the Name column (SERVER\username)'
Remove-LocalGroupMember -Group $AdminGroup.Name -Member $AdminMember -Confirm
~~~

The returned name uses one backslash, for example `SERVER\username`. This guide does not use a domain account placeholder. If a tool reports an unresolved SID, record it and inspect the GUI/README before removing it; an unresolved name is not enough evidence on its own.

🟩 **VERIFY**: rerun `Get-LocalGroupMember -Group $AdminGroup.Name`. In a **fresh approved admin session**, run PowerShell as administrator successfully. Group changes do not rewrite an already signed-in user's token. An ordinary user who was demoted should sign out and sign in again; the UAC prompt should require an approved administrator's credentials.

↩️ **UNDO / RECOVERY**: re-add only the member removed by this step, after verifying it was required:

~~~powershell
Add-LocalGroupMember -Group $AdminGroup.Name -Member $AdminMember
~~~

If that PowerShell window was closed, rerun the two variable assignments in CHECK/FIX with the exact original member before using the undo command.

<a id="s009"></a>

### S009 — Review Remote Desktop Users and Backup Operators

🟦 **CHECK** — These groups give access beyond an ordinary local account. Open **`lusrmgr.msc` → Groups**, then inspect both groups. The command names below work on localized systems:

~~~powershell
$RdpGroup = Get-LocalGroup -SID 'S-1-5-32-555'
$BackupGroup = Get-LocalGroup -SID 'S-1-5-32-551'
Get-LocalGroupMember -Group $RdpGroup.Name | Format-Table Name,SID -AutoSize
Get-LocalGroupMember -Group $BackupGroup.Name | Format-Table Name,SID -AutoSize
~~~

Keep only README-approved remote users and backup operators. Backup privileges can bypass ordinary file access checks. An empty group can be correct when the corresponding role is unused; do not add ordinary users just to make output nonempty.

🟨 **FIX**: in the relevant group's Properties, select **one confirmed unapproved member → Remove → Apply**. If remote access is required for a missing approved user, use **Add → Locations → this server → username → Check Names → OK**. Keep the exact identity that runs a required backup job. Do not add a user to Administrators to solve an RDP or share permission issue.

Command alternative for removing one RDP membership:

~~~powershell
$RdpMember = Read-Host 'Exact unapproved RDP member from the Name column'
Remove-LocalGroupMember -Group $RdpGroup.Name -Member $RdpMember -Confirm
~~~

For a Backup Operators change, use the GUI procedure above, or deliberately substitute `$BackupGroup.Name` and the exact backup member in that command. Do not paste the same username into both groups without checking both memberships.

🟩 **VERIFY**: repeat both group lists. For required RDP, follow [S035](#s035) and establish a **new** approved client session using `SERVERNAME\username`; keep the recovery console open. A group membership alone does not prove RDP will work: the service, firewall, NLA and logon rights also matter. Run the approved backup transaction if Backup Operators changed.

↩️ **UNDO / RECOVERY**: restore only the removed membership through **Properties → Add**. For the RDP example: `Add-LocalGroupMember -Group $RdpGroup.Name -Member $RdpMember`. Check [S024](#s024) if a deny right blocks an otherwise approved member; do not broaden groups repeatedly.

<a id="s010"></a>

### S010 — Identify Guest and built-in Administrator by SID

🟦 **CHECK** — Renaming does not change the built-in account SID. The local Administrator ends in `-500`; Guest ends in `-501`.

~~~powershell
$BuiltinAdmin = Get-LocalUser | Where-Object { $_.SID.Value -match '-500$' }
$BuiltinGuest = Get-LocalUser | Where-Object { $_.SID.Value -match '-501$' }
$BuiltinAdmin,$BuiltinGuest | Select-Object Name,Enabled,SID
~~~

🟨 **FIX**: unless the README specifically requires Guest, disable the **Guest account just identified**, using its actual name in `lusrmgr.msc → Users → Properties → Account is disabled`, or:

~~~powershell
$BuiltinGuest | Disable-LocalUser
~~~

For built-in Administrator, follow the README: keep its protected password if specified. Disable it only if that is permitted and **another approved administrator has already completed a fresh login and elevation**. Do not delete it, rename it without a requirement, or disable all admins. Its lockout behavior can differ by Windows build/policy; never use it to test the lockout threshold.

🟩 **VERIFY**: rerun the CHECK block. Guest should show `Enabled = False` when not required. Verify the approved recovery admin still works before closing any console session.

↩️ **UNDO / RECOVERY**: enable only an account that you accidentally disabled and that the README requires, through its Properties or `$BuiltinGuest | Enable-LocalUser` for that exact Guest change. Restore a prior Administrator state from the still-open recovery session if its change blocked required access. Do not enable Guest as a general solution for broken file sharing.

## 3 · Local passwords, policy and auditing — 0:50–1:30

Set the required local policy, change only approved passwords, and prove a fresh login works. The worked values apply only when the README is silent and the existing setting is weaker but compatible.

<a id="s016"></a>

### S016 — Configure all six local password-policy settings

🟦 **CHECK** — Record all six current values before editing. Open **Win+R → `secpol.msc` → Account Policies → Password Policy**. Also run:

~~~powershell
net accounts
if (Test-Path C:\CP-Backup\standalone-password-before.inf) {
    Write-Warning 'Original password-policy backup already exists; keeping it.'
} else {
    secedit /export /cfg C:\CP-Backup\standalone-password-before.inf /areas SECURITYPOLICY
}
~~~

The protected `C:\CP-Backup` folder comes from [S004](#s004). Do not overwrite the `before` file after making changes. `net accounts` shows length/history/age, but not complexity or reversible encryption.

🟨 **FIX** — Double-click each setting → enter the README value → Apply → OK. If the README is silent and existing settings are weaker, this is the worked example:

| Exact setting | Worked example | What it controls |
|---|---|---|
| Enforce password history | **24 passwords remembered** | Discourages immediate reuse. |
| Maximum password age | **90 days** | Use the scenario's age; this example is not a reason to replace a specified non-expiring service credential. |
| Minimum password age | **1 day** | Stops ordinary users cycling through history immediately; must be lower than a finite maximum age. |
| Minimum password length | **14 characters** | Compatible with the older policy/`net accounts` limit; retain a working longer requirement if supported. |
| Password must meet complexity requirements | **Enabled** | New/changed passwords must satisfy Windows complexity rules. |
| Store passwords using reversible encryption | **Disabled** | Do not retain recoverable password storage unless the scenario explicitly depends on it. |

Windows complexity is enforced at password creation/change; it does not strengthen an unchanged password. Disabling reversible encryption also does not replace existing credentials; carry out only the authorized password changes in S020. Use a unique long password that does not contain the username/full-name components. Windows normally requires three character categories; ordinary uppercase, lowercase, digits and punctuation give a straightforward way to satisfy this. Do not reuse a published example password across accounts. See [Microsoft's password policy reference](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy) and [complexity rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements).

**Optional command alternative for length/history/age only:** edit the four numbers to the required values before pasting. It does **not** set the other two policies.

~~~powershell
net accounts /minpwlen:14 /maxpwage:90 /minpwage:1 /uniquepw:24
~~~

**Server Core alternative for all six settings:** after preserving the before export, edit the six values in this small template to match the README. Use this instead of the GUI, not in addition to a different policy. The file contains only these password fields; never use a generic full-policy reset template.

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
'@ | Set-Content -Path C:\CP-Backup\standalone-password-change.inf -Encoding Unicode
secedit /validate C:\CP-Backup\standalone-password-change.inf
~~~

Proceed only if validation succeeds. Apply the reviewed template to a dedicated database:

~~~powershell
secedit /configure /db C:\CP-Backup\standalone-password-change.sdb /cfg C:\CP-Backup\standalone-password-change.inf /overwrite /areas SECURITYPOLICY /log C:\CP-Backup\standalone-password-change.log
~~~

If **validation fails**, do not run the configuration command; correct the stated template error first. If **configuration fails**, some fields may already have changed: export/read back the six values using VERIFY below, inspect `standalone-password-change.log`, and restore only the affected original values through the small template as described in UNDO. A failed configuration command is not an automatic rollback. Do not reset all local security settings to get around the error. Microsoft documents the [configuration areas and `/overwrite` behavior](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit-configure).

🟩 **VERIFY** — Reopen the six GUI entries, then read back the stored local policy.

~~~powershell
net accounts
secedit /export /cfg C:\CP-Backup\standalone-password-after.inf /areas SECURITYPOLICY
Select-String -Path C:\CP-Backup\standalone-password-after.inf -Pattern '^(MinimumPasswordAge|MaximumPasswordAge|MinimumPasswordLength|PasswordComplexity|PasswordHistorySize|ClearTextPassword)\s*='
~~~

For the example, expect `1, 90, 14, 1, 24, 0` against the matching names. Verify a required password change under S020. A permitted administrative reset is not proof that an ordinary user's password-history/minimum-age restrictions work. Do not create an unapproved test account or deliberately weaken an existing password for a test.

↩️ **UNDO / RECOVERY**: restore only the affected settings to the recorded values in the GUI. On Core, edit the six fields in the small template to their original values from `standalone-password-before.inf`, validate, apply it again, and re-export. Do not import the full before export: that could revert unrelated good changes. Restoring policy does not restore anyone's old password.

<a id="s020"></a>

### S020 — Change only approved local passwords and account flags

🟦 **CHECK** — Read the protected-password exceptions first. Work on one named account at a time. Keep the recovery administrator signed in. Do not bulk-reset all users, the scoring account, application identities, or service/task credentials.

~~~powershell
$PasswordUser = Read-Host 'Exact approved local username to inspect'
Get-LocalUser -Name $PasswordUser | Format-List Name,Enabled,PasswordRequired,PasswordLastSet,PasswordExpires,UserMayChangePassword,AccountExpires,SID
net user "$PasswordUser"
~~~

Check S006's **service Log On As** and **task RunAs** inventory for this account. A service/task that stores its password may fail on its next start if only the account password changes. If such a reset is specifically required, first identify each dependent **services.msc → service → Properties → Log On** entry and **Task Scheduler → task → Properties → General** identity. Coordinate the exact credential update and test the affected task/service individually.

🟨 **FIX** — Choose the appropriate password operation.

- If the signed-in user knows the old password, use the VM's **Send Ctrl+Alt+Delete → Change a password**. In an RDP session, **Ctrl+Alt+End** opens the remote Windows Security screen. This is the user's password change.
- If an administrator is authorized to reset another ordinary local user, use **`lusrmgr.msc` → Users → right-click exact account → Set Password**, read the warning, and enter/confirm the new password. An administrative reset can break access to that user's EFS-encrypted files and stored credentials; preserve the required recovery material first if such data is involved. Microsoft describes the [DPAPI password-reset limitation](https://learn.microsoft.com/en-us/windows/win32/seccrypto/example-c-program-using-cryptprotectdata).
- If the README supplies a required password, follow it exactly. Otherwise use a unique strong password satisfying S016. Do not put passwords into the tracker, command text, transcript, or screenshots.

Command alternative for an authorized reset prompts without putting the password in command history:

~~~powershell
$NewApprovedPassword = Read-Host 'New approved password for this account' -AsSecureString
Set-LocalUser -Name $PasswordUser -Password $NewApprovedPassword
Remove-Variable NewApprovedPassword
~~~

For an **ordinary human user**, inspect **Properties** in `lusrmgr.msc`. When the README calls for normal password aging, clear **Password never expires**; when users should manage their own passwords, clear **User cannot change password**. Do not apply these changes to required service identities without their scenario-specific instructions. Set **User must change password at next logon** only if requested; it can prevent unattended logons and [RDP authentication with NLA](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/error-password-change-expired-password). Use an approved console password-change path if needed; do not turn off NLA to get around an expired password.

Command alternative for those two ordinary-user flags:

~~~powershell
Set-LocalUser -Name $PasswordUser -PasswordNeverExpires $false -UserMayChangePassword $true
~~~

If the README requires a password-required account flag and `PasswordRequired = False`, set that flag for the inspected account:

~~~powershell
net user "$PasswordUser" /passwordreq:yes
~~~

That flag change does not set a new password or prove the old password was strong. `Set-LocalUser` has no `-PasswordRequired` parameter. [Microsoft's Set-LocalUser reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/set-localuser?view=powershell-5.1) lists the supported flags.

🟩 **VERIFY**: rerun `Get-LocalUser` and `net user` above. In a separate approved session, sign in as `SERVERNAME\username` with the new password and test the required service access. Keep the recovery console open until this passes. For an ordinary user, a second self-service change within one day may correctly fail because S016 set minimum age to one day. If the reset is rejected, check policy, username, and password composition; do not disable complexity/history just to accept a weak password.

↩️ **UNDO / RECOVERY**: account option checkboxes can be restored to their recorded states. There is no command to recover an unknown old password. If a required dependency fails, update its saved credentials through the approved service/task dialog or restore the known, scenario-approved credential when permitted. Never claim that restoring password policy undoes an administrative password reset.

<a id="s019"></a>

### S019 — Configure local account lockout without locking out the team

🟦 **CHECK**: **Win+R → `secpol.msc` → Account Policies → Account Lockout Policy**. Record all three values. Keep a known working administrator at the console.

~~~powershell
net accounts
~~~

🟨 **FIX** — Use README values. If it is silent and a change is needed, the worked example is **10 attempts**, **15 minutes locked**, **15 minutes to reset the bad-attempt counter**. Microsoft recommends threshold 10 in its Windows security baseline; duration/reset must also be considered. A stricter compatible existing threshold need not be replaced.

1. Double-click **Account lockout threshold** → enter **10** → **Apply**. Windows may offer suggested duration/reset values; accept the prompt, then explicitly inspect both remaining settings.
2. Set **Account lockout duration** to **15 minutes**.
3. Set **Reset account lockout counter after** to **15 minutes** → **Apply**.
4. The reset interval must be no longer than the lockout duration. **Threshold 0** means no lockouts. **Duration 0** means an administrator must unlock the account; these zeros mean different things.

Command alternative, after editing the numbers to the required values:

~~~powershell
net accounts /lockoutthreshold:10 /lockoutduration:15 /lockoutwindow:15
~~~

🟩 **VERIFY**: rerun `net accounts` and reopen the three settings. Confirm a normal approved user can sign in once with the correct password. Do not deliberately reach the threshold on the active admin, built-in Administrator, service identity, or the only usable account. Lockout affects availability as well as guessing attempts; correct configuration plus a successful normal logon is the normal competition check.

↩️ **UNDO / RECOVERY**: if an ordinary account is accidentally locked, stop retrying. With the example policy, wait at least 15 minutes without more bad attempts, or use another approved admin → **`lusrmgr.msc` → Users → exact account → Properties → clear Account is locked out → Apply**. The checkbox may be greyed out when it is not locked. Investigate a task/service repeatedly supplying its old password. Restore the three prior values only if this change caused a required compatibility problem, then verify again.

References: Microsoft [threshold](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-threshold), [duration](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-duration), and [reset interval](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/reset-account-lockout-counter-after).

<a id="s021"></a>

### S021 — Enable UAC and secure elevation

🟦 **CHECK**: `secpol.msc` → **Local Policies → Security Options**. If an approved management tool owns the setting, preserve its intended policy and correct the setting there. Read current values:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA,ConsentPromptBehaviorAdmin,ConsentPromptBehaviorUser,
        PromptOnSecureDesktop,EnableUIADesktopToggle,FilterAdministratorToken
~~~

🟨 **FIX** — compatible example when the README is silent

| Exact security option after “User Account Control:” | Set to |
|---|---|
| Run all administrators in Admin Approval Mode | **Enabled** |
| Behavior of the elevation prompt for administrators in Admin Approval Mode | **Prompt for consent on the secure desktop** |
| Behavior of the elevation prompt for standard users | **Prompt for credentials on the secure desktop**; retain an existing compatible **Automatically deny** policy |
| Switch to the secure desktop when prompting for elevation | **Enabled** |
| Allow UIAccess applications to prompt for elevation without using the secure desktop | **Disabled** |

For **unmanaged Core only**, the same five settings are:

~~~powershell
$CPUac = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System'
New-ItemProperty $CPUac -Name EnableLUA -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorAdmin -PropertyType DWord -Value 2 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorUser -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name PromptOnSecureDesktop -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name EnableUIADesktopToggle -PropertyType DWord -Value 0 -Force | Out-Null
~~~

Record/export the original key before the command alternative. Do not run its standard-user line if retaining an existing deny policy. The built-in RID-500 Administrator has a separate Admin Approval Mode policy; use [S010](#s010) before changing that account's behavior.

🟩 **VERIFY**: Requery values and start a new elevated PowerShell from a fresh approved admin sign-in. EnableLUA changes need a restart; mark that pending instead of claiming immediate completion.

↩️ **UNDO / RECOVERY**: restore the original individual value through the same owner; retest elevation. [Microsoft UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration).

<a id="s022"></a>

### S022 — Configure and verify advanced local auditing

🟦 **CHECK** — Save the effective audit state before changing it.

~~~powershell
auditpol /get /category:*
if (Test-Path C:\CP-Backup\standalone-audit-before.csv) {
    Write-Warning 'Original audit backup already exists; keeping it.'
} else {
    auditpol /backup /file:C:\CP-Backup\standalone-audit-before.csv
}
reg query 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa' /v SCENoApplyLegacyAuditPolicy
~~~

Record the override's old value as well as the audit backup. `0x1` means enabled, `0x0` means disabled. If the value is absent, record **absent**; that registry-query error is not a reason to create other settings. Keep the before file from the start of this card.

🟨 **FIX** — Use Advanced Audit Policy, and enable the override that makes it authoritative over basic categories.

1. Open **`secpol.msc` → Local Policies → Security Options**.
2. Double-click **Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings** → **Enabled → Apply → OK**.
3. Open **Advanced Audit Policy Configuration → System Audit Policies**. In some consoles the node is named **System Audit Policies – Local Group Policy Object**.
4. Open each category in the table, double-click the named subcategory, tick **Configure the following audit events**, select the required Success/Failure boxes, and **Apply**. Preserve any additional valid auditing the README requires; do not disable it to match this small set.

| Category → subcategory | Worked example to enable | Why check it |
|---|---|---|
| Account Logon → **Audit Credential Validation** | Success and Failure | Local credential validation. |
| Logon/Logoff → **Audit Logon** | Success and Failure | New successful/failed logons. |
| Logon/Logoff → **Audit Account Lockout** | Failure | Attempts involving locked accounts. |
| Logon/Logoff → **Audit Special Logon** | Success | Logons receiving sensitive privileges. |
| Account Management → **Audit User Account Management** | Success and Failure | User-account changes. |
| Account Management → **Audit Security Group Management** | Success | Membership changes. |
| Policy Change → **Audit Audit Policy Change** | Success and Failure | Changes to auditing itself. |
| System → **Audit Security System Extension** | Success | Security extension/service installation activity. |
| System → **Audit System Integrity** | Success and Failure | Integrity and security subsystem failures. |

**Command alternative on an English installation:** the following adds the listed success/failure auditing. A flag not specified by a command is left as it was. For a non-English installation, use `auditpol /list /subcategory:* /v` and the exact translated name or GUID shown there; do not guess the translation.

~~~powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy -PropertyType DWord -Value 1 -Force
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /failure:enable
auditpol /set /subcategory:"Special Logon" /success:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable /failure:enable
auditpol /set /subcategory:"Security System Extension" /success:enable
auditpol /set /subcategory:"System Integrity" /success:enable /failure:enable
~~~

Do not turn on every subcategory. **File System/Registry object auditing also needs the relevant object SACL**; selecting an audit subcategory alone does not cause every file/registry access to be logged. Add Process Creation, File Share or other high-volume auditing only if required or useful for a specific finding. Do not enable “shut down immediately if unable to log security audits” as a generic fix.

🟩 **VERIFY** — Read runtime policy, then observe an actual new event.

~~~powershell
auditpol /get /category:*
Get-ItemPropertyValue -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624;StartTime=(Get-Date).AddMinutes(-15)} -MaxEvents 5 | Select-Object TimeCreated,Id,Message
~~~

Expected: the requested subcategories enabled and override value `1`. Perform one successful fresh approved login; **Event Viewer → Windows Logs → Security → Filter Current Log → Event IDs `4624`** should include that new login. Expand the event to confirm the account, time and logon type; an older service logon is not your new test. If no event matches, verify the time range, that a new logon occurred, and the effective subcategory. Do not clear logs.

↩️ **UNDO / RECOVERY**: restore only the subcategory/override value changed if one setting is wrong. If this entire audit change must be rolled back immediately and **no later good audit changes would be lost**, use `auditpol /restore /file:C:\CP-Backup\standalone-audit-before.csv`; then restore the override's recorded prior state separately. This restore replaces audit policy, including per-user policy/options; it does not restore the registry override or erased logs. Restore an old override of `0` through its **Disabled** GUI setting, or use `New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy -PropertyType DWord -Value 0 -Force`. If the value was originally **absent**, remove only that value with `Remove-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy`. Choose only the recovery that matches the recorded original state. Recheck `auditpol` afterward.

References: Microsoft [advanced/basic audit interaction](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/advanced-security-auditing-faq), [override setting](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/audit-force-audit-policy-subcategory-settings-to-override), [auditpol set](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-set), and [restore scope](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-restore).

<a id="s024"></a>

### S024 — Remove unauthorized User Rights Assignments

🟦 **CHECK** — These permissions can bypass ordinary group membership. Open **`secpol.msc` → Local Policies → User Rights Assignment**. Before editing a right, record **every existing entry**, not just the one that looks wrong.

~~~powershell
if (Test-Path C:\CP-Backup\standalone-rights-before.inf) {
    Write-Warning 'Original user-rights backup already exists; keeping it.'
} else {
    secedit /export /cfg C:\CP-Backup\standalone-rights-before.inf /areas USER_RIGHTS
}
Select-String -Path C:\CP-Backup\standalone-rights-before.inf -Pattern '^Se'
~~~

Use the following review table. It is a guide to spotting planted assignments, not a command to replace every list. Exact required identities and server-role dependencies take priority.

| Exact right | What a beginner should check |
|---|---|
| **Act as part of the operating system** | Normally **no explicitly assigned accounts**. Administrators should not be added. Local System has the needed operating-system capabilities without a new explicit grant here. |
| **Create a token object** | Normally no explicitly assigned ordinary users. Investigate any added user/group. |
| **Debug programs** | Normally Administrators; remove a confirmed unapproved ordinary user or broad group. |
| **Load and unload device drivers** | Normally Administrators on a standalone server; preserve a documented role-specific exception. |
| **Take ownership of files or other objects** | Normally Administrators; ordinary users/Everyone should not gain this privilege. |
| **Back up files and directories / Restore files and directories** | Preserve approved Administrators/Backup Operators and required backup identities; remove planted ordinary-user grants. |
| **Allow log on locally** | Preserve approved console administrators and any README-required interactive users. Do not reduce it to an empty list. |
| **Allow log on through Remote Desktop Services** | Preserve approved Administrators/Remote Desktop Users when RDP is required, together with S009/S035. |
| **Access this computer from the network** | Preserve the exact identities/groups needed by SMB, web applications and management. Removing all Users/Authenticated Users without a replacement can break approved access. |
| **Log on as a service / Log on as a batch job** | Preserve required service/task identities. Do not replace the whole list with Administrators. |
| **Impersonate a client after authentication / Replace a process level token / Create global objects** | Service principals can legitimately need these. Preserve required `SERVICE`, `LOCAL SERVICE`, `NETWORK SERVICE`, `NT SERVICE\...`, and application-pool entries; remove only an identified unauthorized grant. |
| All five **Deny ... logon** rights | A deny wins over an allow. Check both direct membership and broader groups; adding Everyone, Users, Authenticated Users or Administrators can lock out required accounts. |

🟨 **FIX** — One right at a time.

1. Double-click the exact right identified by the README or a confirmed unauthorized assignment.
2. If replacing a broad allow with a required narrower allow, **Add User or Group → Locations → this server → exact approved local group/user → Check Names → OK** before removing the old entry.
3. Select only the unapproved principal → **Remove → Apply → OK**. Do not put a blank list into a logon right that required users need.
4. Inspect the corresponding **Deny** right before testing. Avoid adding new deny entries during a generic cleanup; remove a planted deny only after confirming its effect and the intended access.

For example, an ordinary unauthorized account in **Act as part of the operating system** should be removed from that right; do not replace it with Administrators or an explicit SYSTEM entry. In **Debug programs**, retain the legitimate Administrators entry unless the README sets another policy.

🟩 **VERIFY**: reopen each changed right and export a new copy:

~~~powershell
secedit /export /cfg C:\CP-Backup\standalone-rights-after.inf /areas USER_RIGHTS
Select-String -Path C:\CP-Backup\standalone-rights-after.inf -Pattern '^Se'
~~~

Compare only the edited entries. Test a **new** approved console logon, and required new RDP/network/service/task logons as applicable. Existing tokens do not prove changed rights work. `gpupdate /force` does not refresh an already signed-in user's token or prove the application still works. Reopen/restart only the affected service when an authorized verification requires a fresh service logon, leaving time for recovery.

↩️ **UNDO / RECOVERY**: from the preserved admin console, restore the exact prior membership of the affected right in `secpol.msc`, then repeat the appropriate fresh-logon test. Use the before export to recover the exact list. Do not import the entire security export or reset all user rights. On Core, review the export and use an already approved remote management method for rights changes; do not invent a broad replacement template under time pressure.

References: Microsoft [User Rights Assignment](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment), [Act as part of the operating system](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system), and [Debug programs](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/debug-programs).

<a id="s025"></a>

### S025 — Set concrete local Security Options and test authentication

🟦 **CHECK**: open **`secpol.msc` → Local Policies → Security Options**. Record each old value before editing. This is a workgroup server: do not search for a domain GPO to fix its local policy.

~~~powershell
gpresult /scope computer /h C:\CP-Backup\standalone-policy.html /f
~~~

A workgroup policy report can show only local policy, and `gpresult` may have no RSoP data for some settings. That is not proof that all security settings are correct; inspect the exact policy and perform its functional test. If a setting repeatedly reverts, identify the local policy, management tool or task rewriting it; stop repeatedly forcing registry values.

🟨 **FIX** — For each applicable row, double-click the exact option → set the stated value → Apply → OK. The README wins over these ordinary standalone-server examples. Preserve required compatibility; do not change every security option alphabetically.

| Exact Security Options label | Worked example / action | Verification or dependency |
|---|---|---|
| **Accounts: Limit local account use of blank passwords to console logon only** | **Enabled** | This restricts remote use of blank passwords; it does not set strong passwords. Complete S020. |
| **Accounts: Guest account status** | **Disabled**, unless explicitly required | Confirm the actual `-501` account in S010. |
| **Network access: Do not allow anonymous enumeration of SAM accounts** | **Enabled** | Test the required authenticated network service afterward. |
| **Network access: Do not allow anonymous enumeration of SAM accounts and shares** | **Enabled** | Do not enable anonymous sharing to bypass a client-login problem. |
| **Network access: Let Everyone permissions apply to anonymous users** | **Disabled** | This is distinct from authenticated users' legitimate share permissions. |
| **Network access: Allow anonymous SID/Name translation** | **Disabled** | Prevent anonymous translation of account names and identifiers. |
| **Interactive logon: Do not require CTRL+ALT+DEL** | **Disabled** | Use the VM's Send Ctrl+Alt+Delete control at the sign-in screen. |
| **Shutdown: Allow system to be shut down without having to log on** | **Disabled**, unless the README requires it | The sign-in screen should not offer an unauthenticated shutdown path; approved admins can still shut down after signing in. |
| **Network access: Sharing and security model for local accounts** | **Classic – local users authenticate as themselves** | Test sharing as `SERVERNAME\username`, not Guest. |
| **Network access: Restrict anonymous access to Named Pipes and Shares** | **Enabled**, retaining any documented required exceptions | Review the next two options together; test dependent applications. |
| **Network access: Named Pipes that can be accessed anonymously** / **Shares that can be accessed anonymously** | Remove a confirmed unauthorized entry; empty only if no listed entry is required | Record all entries first. Do not blank a required application list blindly. |
| **Network security: Do not store LAN Manager hash value on next password change** | **Enabled** | Existing LM hashes are addressed on a subsequent authorized password change, not merely by checking this box. |
| **Network security: LAN Manager authentication level** | If the README requires it and clients support it: **Send NTLMv2 response only. Refuse LM & NTLM** | Test approved SMB/remote clients. Workgroup authentication can require NTLMv2; do not also set “Restrict NTLM” to deny all. |
| **Audit: Force audit policy subcategory settings ...** | **Enabled** | S022 configures and verifies the effective audit subcategories. |

The UAC settings are in [S021](#s021), SMB signing in [S057](#s057), and idle lock in [S078](#s078); follow those cards once. Do not disable UAC or set `LocalAccountTokenFilterPolicy = 1` simply to make a remote admin command work.

🟩 **VERIFY**: reopen each changed option; run `gpupdate /target:computer /force` if you edited Local Group Policy, then check the exact setting again. A message saying policy updated is not a runtime login test. Follow each policy dialog's restart requirement, grouping a necessary restart into the planned recovery window. Before and after a needed reboot:

1. Complete a fresh approved local admin login and elevation.
2. From the authorized client, open the required SMB share/site or other service using its approved account.
3. Confirm Guest remains disabled and no newly broadened anonymous access was needed.
4. Refresh the scoring report; if a required transaction fails, restore the last related value first and retest.

↩️ **UNDO / RECOVERY**: restore only the changed option's recorded value, refresh the relevant policy, and use a fresh connection to test. Keep the successful unrelated settings. Reverting every security option at once makes it harder to find the actual cause.

References: Microsoft [security options catalog](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/security-options), [local-account sharing model](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-sharing-and-security-model-for-local-accounts), [anonymous SAM/share enumeration](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-do-not-allow-anonymous-enumeration-of-sam-accounts-and-shares), [anonymous named-pipe restrictions](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-restrict-anonymous-access-to-named-pipes-and-shares), [SID/name translation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-allow-anonymous-sidname-translation), [Ctrl+Alt+Delete](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-do-not-require-ctrl-alt-del), [unauthenticated shutdown](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/shutdown-allow-system-to-be-shut-down-without-having-to-log-on), and [LAN Manager authentication level](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level).

## 4 · Protection and prohibited software — 1:30–1:55

Keep scans running while reviewing the prohibited software/content that is actually present. Preserve required evidence and application data.

<a id="s027"></a>

### S027 — Confirm the intended antivirus is active

🟦 **CHECK**: Desktop → **Windows Security → Virus & threat protection** if present. Core or no UI:

~~~powershell
Get-Command Get-MpComputerStatus -ErrorAction SilentlyContinue
Get-MpComputerStatus |
    Select-Object AMRunningMode,AMServiceEnabled,AntivirusEnabled,
        RealTimeProtectionEnabled,IsTamperProtected,AntivirusSignatureLastUpdated
Get-Service WinDefend -ErrorAction SilentlyContinue
Get-WindowsFeature '*Defender*'
~~~

**Expected:** the README-approved antivirus provides active protection. For active Defender, AntivirusEnabled and RealTimeProtectionEnabled should be `True`; AMRunningMode should indicate its intended active mode. Approved third-party antivirus can legitimately change Defender's role. A missing property on an older platform is not the same as `False`.

🟨 **FIX**: If Defender is the intended installed provider, correct a disabling local policy in `gpedit.msc` → **Computer Configuration → Administrative Templates** (**Windows Components → Microsoft Defender Antivirus**, called **Windows Defender Antivirus** on older templates): **Turn off Microsoft Defender Antivirus = Disabled**. Refresh policy and check status. If a required Defender feature was removed, use **Server Manager → Add Roles and Features → Features → Windows Defender Antivirus** only for the exact required feature/version and trusted source. Record any restart request.

Do not bypass tamper protection, change protected service registry permissions, remove approved competing antivirus or force passive-mode changes to make a status field green. Diagnose the displayed policy/provider instead.

🟩 **VERIFY**: Confirm active protection in the approved product and required server transactions still work.

↩️ **UNDO / RECOVERY**: Restore only the changed policy/feature if it caused a regression. [Defender on Windows Server](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure).

<a id="s028"></a>

### S028 — Enable Defender real-time, cloud and unwanted-app protection

🟦 **CHECK** — only when Defender is the intended active provider

~~~powershell
Get-MpPreference |
    Select-Object DisableRealtimeMonitoring,DisableBehaviorMonitoring,
        MAPSReporting,SubmitSamplesConsent,PUAProtection
~~~

🟨 **FIX**: **Windows Security → Virus & threat protection → Manage settings**: Real-time protection **On**, Cloud-delivered protection **On**, Automatic sample submission **On** when permitted. For locally managed settings:

~~~powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -DisableBehaviorMonitoring $false
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
~~~

Cloud/sample settings require the image's allowed connectivity and data policy. If the installed platform lacks a parameter, do not substitute a registry hack. When Local Group Policy controls the preference, open `gpedit.msc` → **Computer Configuration → Administrative Templates → Windows Components → Microsoft Defender Antivirus** and edit the matching **Real-time Protection**, **MAPS**, and **Configure detection for potentially unwanted applications** policies instead.

🟩 **VERIFY**: Re-run Get-MpPreference and S027; disabled flags should be `False`, intended protections enabled. An accepted command alone does not overcome policy/tamper restrictions.

↩️ **UNDO / RECOVERY**: restore only the recorded changed preference if a required workload fails, then investigate its exact detection rather than excluding a whole drive. [Set-MpPreference reference](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference).

<a id="s029"></a>

### S029 — Remove an unauthorized Defender exclusion

🟦 **CHECK**:

~~~powershell
Get-MpPreference |
    Format-List ExclusionPath,ExclusionProcess,ExclusionExtension,ExclusionIpAddress
~~~

**Look for:** unapproved whole-drive exclusions, user Downloads/Temp folders, an entire script/file extension or unknown executable. Confirm each against the README and required app's documented exclusions; server roles can have automatic exclusions.

🟨 **FIX**: **Windows Security → Manage settings → Exclusions → Add or remove exclusions** → select the **one confirmed unwanted entry** → Remove. Command alternative, choosing only the matching type:

~~~powershell
Remove-MpPreference -ExclusionPath 'EXACT_UNAUTHORIZED_PATH'
~~~

For a process or extension use `-ExclusionProcess` or `-ExclusionExtension` with the exact displayed value instead. If Local Group Policy or an approved management tool owns it, remove that one value through its actual owner. Do not replace all exclusion lists.

🟩 **VERIFY**: The exact entry is gone after policy refresh; the required workload still functions.

↩️ **UNDO / RECOVERY**: `Add-MpPreference` with the original type/value restores a mistakenly removed legitimate exception. [Server exclusions](https://learn.microsoft.com/en-us/defender-endpoint/configure-server-exclusions-microsoft-defender-antivirus).

<a id="s030"></a>

### S030 — Update definitions and finish a quick scan

🟦 **CHECK**: Confirm [S027](#s027) shows Defender is the intended active provider and that any required evidence has been preserved. Record the current signature and scan timestamps before starting another scan.

🟨 **FIX** — after preserving evidence

~~~powershell
Update-MpSignature
Start-MpScan -ScanType QuickScan -AsJob
~~~

Keep working on another low-risk check while the scan runs. A running job is not a finished scan. GUI alternative: **Windows Security → Protection updates → Check for updates**, then **Quick scan**.

🟩 **VERIFY**:

~~~powershell
Get-MpComputerStatus |
    Select-Object AntivirusSignatureLastUpdated,QuickScanStartTime,QuickScanEndTime
Get-MpThreatDetection |
    Select-Object InitialDetectionTime,ThreatID,ActionSuccess,Resources
Get-Job
~~~

Check scan end time and **Protection history** / **Microsoft-Windows-Windows Defender/Operational** log. Resolve failed detections through the approved antivirus interface after evidence review. Do not spend the remaining window waiting for an unnecessary full-disk scan.

↩️ **UNDO / RECOVERY**: if a required file was quarantined, validate it with the README/vendor before restoring that exact item; do not turn off protection globally. [Start-MpScan](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan).

<a id="s059"></a>

### S059 — Uninstall a prohibited application

🟦 **CHECK**: Desktop → `appwiz.cpl` → match installed names/publishers to the README. Read-only inventory:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
    Where-Object DisplayName |
    Sort-Object DisplayName |
    Select-Object DisplayName,DisplayVersion,Publisher,UninstallString
~~~

🟨 **FIX**: Select the exact prohibited application → **Uninstall** → follow its publisher's uninstaller. Core: use the documented uninstaller for that exact app and inspect its executable/arguments first; do not execute every string from the registry. Preserve approved antivirus, remote management, role tools, runtimes, scoring and virtual-machine integration.

🟩 **VERIFY**: It is absent from the relevant installed-app list, its prohibited service/task/listener is gone, and required apps still work. Do not use `Win32_Product` for inventory; it can trigger MSI repair.

↩️ **UNDO / RECOVERY**: reinstall only a mistakenly removed legitimate app from its trusted installer and restore its saved configuration. [Microsoft's Win32_Product caution](https://learn.microsoft.com/en-us/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications).

<a id="s060"></a>

### S060 — Remove games/launchers without deleting system components

🟦 **CHECK**: Review **Programs and Features**, Start menu and user Downloads/Desktop for actual game titles or launchers prohibited by the README. Store/Appx support may be absent on Server/Core; that is normal. If available:

~~~powershell
if (Get-Command Get-AppxPackage -ErrorAction SilentlyContinue) {
    Get-AppxPackage -AllUsers | Select-Object Name,PackageFullName
} else {
    Write-Host 'Appx inventory unavailable on this installation; inspect normal installed/portable apps.'
}
~~~

🟨 **FIX**: Use the exact game's normal uninstaller or **Settings → Apps → exact game → Uninstall**. For a portable game, complete S063 and remove only its confirmed folder/files after evidence review. Do not uninstall all Appx packages, all “Xbox” components or every application without a familiar name.

🟩 **VERIFY**: The title/launcher is absent for the affected users and no prohibited startup/service remains. An all-users inventory does not imply a current-user uninstall removed every user's instance.

↩️ **UNDO / RECOVERY**: reinstall only a mistakenly removed required application from its trusted source; do not use blanket package re-registration.

<a id="s061"></a>

### S061 — Find and remove prohibited audio

🟦 **CHECK**: File Explorer → **View → Hidden items** and **File name extensions**. Review each relevant user's **Music, Downloads, Desktop**, plus **C:\Users\Public**. Paste this read-only profile search:

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp3','.wav','.flac','.m4a','.aac','.ogg' |
    Select-Object FullName,Length
~~~

🟨 **FIX**: Check each finding against the README, forensic evidence and required site/app content. Delete only the confirmed prohibited file:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_AUDIO_PATH' -Confirm
~~~

The confirmation is intentional; check the exact path before answering Yes. Preserve required application sounds/training material. Do not wildcard-delete every audio file on the disk.

🟩 **VERIFY**: Repeat the search for the affected folder and review its user's Recycle Bin for that same prohibited item. Search access errors can hide files; “no output” is not proof that unreadable profiles were checked.

↩️ **UNDO / RECOVERY**: recover a mistakenly removed legitimate file from a reviewed backup/Recycle Bin; direct PowerShell deletion does not normally send it to the Recycle Bin.

<a id="s062"></a>

### S062 — Find and remove prohibited video or media archives

🟦 **CHECK**: Review users' **Videos, Downloads, Desktop**, Public and any README-named folders.

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp4','.avi','.mkv','.mov','.wmv','.webm','.torrent' |
    Select-Object FullName,Length
~~~

🟨 **FIX**: Open only safe, necessary metadata/content to establish what a file is; do not run unknown executables disguised as videos. After preserving evidence, remove the **one confirmed prohibited file** with:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_VIDEO_OR_ARCHIVE_PATH' -Confirm
~~~

Inspect a named archive's listing through the normal archive viewer if needed; do not execute its contents. Keep required web uploads, training media and role data.

🟩 **VERIFY**: The exact file is absent; required content still loads; its reviewed Recycle Bin copy is handled if present.

↩️ **UNDO / RECOVERY**: use the original backup for a mistaken deletion. Do not empty everyone's Recycle Bin without reviewing its contents.

<a id="s063"></a>

### S063 — Identify prohibited portable tools and archives

🟦 **CHECK**: Start with the affected user's **Downloads/Desktop**, **C:\Users\Public** and the exact README-named location; avoid an unbounded whole-disk search during the first pass.

~~~powershell
$CPSearchFolder = Read-Host 'Full path of the specific folder to review'
Get-ChildItem -LiteralPath $CPSearchFolder -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.exe','.msi','.ps1','.bat','.cmd','.vbs','.zip','.7z','.rar' |
    Select-Object FullName,Length,LastWriteTime
Get-AuthenticodeSignature -LiteralPath 'EXACT_EXECUTABLE_TO_INSPECT'
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
~~~

**Look for:** a README-banned hacking/remote-access tool, a clearly unauthorized installer or a payload tied to a confirmed bad startup/task/service. An unsigned script or archive alone is not proof of wrongdoing.

🟨 **FIX**: Preserve required evidence, disable its confirmed persistence through S066–S069, and delete only the identified prohibited file/folder. For a folder, inspect its contents first; only then use **Explorer → exact folder → Delete**. Do not delete all scripts, installers or administration tools.

🟩 **VERIFY**: Exact file/folder is absent and its process does not return. Approved role scripts and management tools still work.

↩️ **UNDO / RECOVERY**: restore only a mistakenly removed legitimate item from the recorded backup.

<a id="s064"></a>

### S064 — Remove unauthorized torrent or remote-control software

🟦 **CHECK**: Programs and Features plus service inventory:

~~~powershell
Get-Service |
    Where-Object DisplayName -match 'TeamViewer|AnyDesk|VNC|RustDesk|torrent' |
    Format-Table Name,DisplayName,Status
~~~

These names are review hints, not a verdict. Required remote-management/scoring software may be authorized; other products may not match this filter.

🟨 **FIX**: If prohibited, use its exact uninstaller (S059). For an orphaned confirmed unauthorized service, follow S037/S038; remove its exact unwanted startup/task/firewall rule only after recording it. Keep authorized RDP/WinRM and required support agents.

🟩 **VERIFY**: Product is absent, service is stopped/removed and associated listener is gone; fresh approved remote administration still works.

↩️ **UNDO / RECOVERY**: restore only the mistakenly removed approved product/configuration.

<a id="s065"></a>

### S065 — Fix browser policies, extensions and protection

🟦 **CHECK** — browser installed/used only Edge → `edge://extensions` and `edge://policy`; record each suspicious extension's **ID**, name and policy owner. Settings → **Privacy, search and services → Security** → inspect **Microsoft Defender SmartScreen** and **Block potentially unwanted apps**, where available.

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
~~~

🟨 **FIX**: Remove the **exact confirmed unauthorized extension** in edge://extensions. Enable SmartScreen and unwanted-app blocking when supported/required. For a forced extension, unauthorized proxy or search redirect:

1. Identify its exact local policy/value or management owner using browser policy results; do not assume “managed” means malicious.
2. Edit that setting in the owner. For an unapproved locally planted registry value, **Registry Editor → exact parent key → File → Export**, then delete only the corresponding **value**, not the whole browser policy key.
3. Preserve required enterprise extensions, proxy, certificate and management settings. Updating a browser is different from changing the OS release.

🟩 **VERIFY**: edge://policy → **Reload policies**, restart the browser, check the extension/protection state and load required management sites.

↩️ **UNDO / RECOVERY**: restore the one saved setting/value if it was legitimate. [Edge policy reference](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies).

## 5 · Services, features and printing — within 1:55–2:40

Sections 5–8 share the same 45-minute required-service window. Use only the installed required roles and specific unauthorized findings; an absent required role remains unresolved.

<a id="s037"></a>

### S037 — Identify a service before changing it

🟦 **CHECK**: `services.msc` → double-click the service → record **Service name**, executable, Startup type, Log On account and Dependencies. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact service Name to inspect'
Get-CimInstance Win32_Service |
    Where-Object Name -eq $CPServiceName |
    Format-List Name,DisplayName,State,StartMode,StartName,PathName
Get-Service -Name $CPServiceName -RequiredServices
Get-Service -Name $CPServiceName -DependentServices
sc.exe qc $CPServiceName
~~~

🟨 **FIX**: Keep services needed by the README and dependencies. Examples include RPC, EventLog, BFE/MpsSvc, approved antivirus, scoring, DNS/DHCP, LanmanServer, WinRM and W32Time where applicable. A stopped trigger-start service is not automatically broken. “Manual” is not automatically insecure.

🟩 **VERIFY**: You know the exact service, why it is required or prohibited, and what stopping it would affect. This check changes nothing. Use S038 for a confirmed unauthorized service or S068 for a binary/permission problem.

↩️ **UNDO / RECOVERY**: This inspection does not change the service. Leave an uncertain required dependency running and record the finding.

<a id="s040"></a>

### S040 — Match installed roles/features to the README

🟦 **CHECK**:

~~~powershell
Get-WindowsFeature | Where-Object Installed |
    Format-Table Name,DisplayName,InstallState -AutoSize
~~~

Desktop: **Server Manager → Manage → Remove Roles and Features** lets you inspect the same roles; cancel without removing anything until you have chosen an exact prohibited item.

🟨 **FIX**: Retain required role services, .NET/IIS dependencies, management tools, Hyper-V integration and scoring dependencies. An installed DNS role is not proof that the server is a DC; an installed RSAT tool is not a running server role. IIS/FTP, DNS, DHCP and SMB checks below apply to their actual workloads.

🟩 **VERIFY**: The required/prohibited list names exact feature IDs. Missing required roles are unresolved; do not label them N/A. Use S041/S088 only for a confirmed removable feature.

↩️ **UNDO / RECOVERY**: This inventory changes no role. Cancel the removal wizard if no exact prohibited feature has been selected; use S041 only for a confirmed removal.

<a id="s088"></a>

### S088 — Recheck application dependencies before removing a role

🟦 **CHECK**: Required roles can depend on IIS/.NET, certificate services, database connectors, scheduled jobs, service identities and open ports even when they do not appear in the site's name. Use S040 and the actual app configuration to identify those connections.

🟨 **FIX**: For a specifically prohibited role service, follow S041's **WhatIf / removal-summary** procedure. On IIS, record websites, applications, virtual directories, app pools and bindings (S042) before touching the feature. Do not remove a shared runtime merely because one unwanted application used it.

🟩 **VERIFY**: Every required app still completes its client workflow and prohibited role service is absent.

↩️ **UNDO / RECOVERY**: reinstall only the mistaken removed dependency from its trusted source and restore its saved configuration. If you cannot identify a dependency within five minutes and it is not an explicit finding, mark it unresolved and continue.

<a id="s038"></a>

### S038 — Stop and disable one confirmed unauthorized service

🟦 **CHECK**: Complete S037 and preserve evidence. Record original Startup type, including **Automatic (Delayed Start)** if shown. Do not stop a dependency of a required service.

🟨 **FIX** — GUI `services.msc` → exact service → **Stop** → confirm **Stopped** → Startup type **Disabled** → Apply. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact confirmed unauthorized service Name'
Get-Service -Name $CPServiceName -ErrorAction Stop
Stop-Service -Name $CPServiceName -ErrorAction Stop
Set-Service -Name $CPServiceName -StartupType Disabled -ErrorAction Stop
~~~

If stopping fails because of dependencies or protection, stop this check and investigate; do not add `-Force` blindly. Removing its owning prohibited application through its uninstaller is preferable to deleting service registry keys.

🟩 **VERIFY**: `Get-Service -Name $CPServiceName` reports Stopped; `sc.exe qc $CPServiceName` reports DISABLED; required transactions still work.

↩️ **UNDO / RECOVERY**: set the exact original Startup type in Services, then Start only if it was previously running. Restore delayed-start behavior when applicable.

<a id="s041"></a>

### S041 — Remove only a prohibited feature after a preview

🟦 **CHECK**: Record the installed feature and dependencies, application data, configuration and any required installation source for recovery. Do not change the server's workgroup/domain role as part of feature cleanup.

🟨 **FIX** — preview first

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

🟩 **VERIFY**: The selected feature is absent, remaining required roles pass their real tests, and any **RestartNeeded** is recorded.

↩️ **UNDO / RECOVERY**: reinstall only the exact removed feature with its trusted source and restore its saved configuration; feature reinstallation alone does not restore lost application data. [Feature removal](https://learn.microsoft.com/en-us/powershell/module/servermanager/uninstall-windowsfeature).

<a id="s039"></a>

### S039 — Decide whether printing is needed; protect driver installation

🟦 **CHECK**:

~~~powershell
Get-Service Spooler -ErrorAction SilentlyContinue
Get-WindowsFeature '*Print*'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — choose one branch

| Printing requirement | Exact action |
|---|---|
| No required printing, print-to-PDF or application dependency | Services → **Print Spooler → Stop → Startup type: Disabled**. Core: `Stop-Service Spooler -ErrorAction Stop`, then `Set-Service Spooler -StartupType Disabled`. |
| Printing required | Keep Spooler and required queues; install applicable security updates and apply the driver policies below. |

For required printing, in `gpedit.msc` → **Computer Configuration → Administrative Templates → Printers**:

- **Limits print driver installation to Administrators = Enabled**, where the installed template exposes it.
- **Point and Print Restrictions = Enabled**; **When installing drivers for a new connection** and **When updating drivers for an existing connection** = **Show warning and elevation prompt**. If restricting servers, enter every approved print-server FQDN.

Expected explicit registry values are `RestrictDriverInstallationToAdministrators=1`, `NoWarningNoElevationOnInstall=0`, `UpdatePromptSettings=0`. Missing values on an appropriately patched server can already use secure defaults; do not set them to zero indiscriminately.

🟩 **VERIFY**: Unneeded Spooler is stopped/disabled, or required printing succeeds and a standard user cannot silently install an arbitrary driver.

↩️ **UNDO / RECOVERY**: restore exact previous service/policy values if a required printing dependency was overlooked. [Microsoft driver policy and defaults](https://support.microsoft.com/en-us/servicing/os/windows/2021/08/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481).

## 6 · Required IIS websites and FTP — within 1:55–2:40

Skip this section only if IIS/FTP is absent and unneeded. Test the actual website or FTP client transaction after each relevant change.

<a id="s042"></a>

### S042 — Keep the right website, binding and authentication

🟦 **CHECK** — back up the current configuration:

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

🟨 **FIX** — change only a known wrong value

1. **Site → Bindings → select the wrong binding → Edit**. Enter the README hostname/IP/port. Preserve an intentional **All Unassigned** binding or host header if required. Match HTTPS certificate to the actual service name; use [S089](#s089).
2. **Site → Authentication**: public content may require **Anonymous Authentication = Enabled**. An internal Windows-authenticated site may require **Windows Authentication = Enabled** and Anonymous **Disabled**. Select the actual required model; do not turn authentication off indiscriminately.
3. For a confirmed unauthorized extra site, **Manage Website → Stop** first. Preserve its configuration/content until evidence review and dependency checks are complete.

🟩 **VERIFY**: From the required client, browse the **actual hostname/URL**, then authenticate and use the required page or app function. A localhost page or HTTP 200 from a default site does not prove the correct binding works. Command alternative for a simple public page:

~~~powershell
Invoke-WebRequest -Uri 'REQUIRED_FULL_URL' -UseBasicParsing |
    Select-Object StatusCode,StatusDescription
~~~

Do not disable certificate validation to pass the test.

↩️ **UNDO / RECOVERY**: restore the changed binding/authentication setting or restart the mistakenly stopped site. Use the AppCmd backup only if narrow recovery fails and you have accounted for all later IIS edits. [AppCmd configuration and backups](https://learn.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe).

<a id="s043"></a>

### S043 — Disable unwanted directory listings and WebDAV

🟦 **CHECK**: Select the exact required site/application → **Directory Browsing**. Expected **Disabled** unless the README explicitly needs listings. **WebDAV Authoring Rules** should be disabled/absent unless WebDAV is required.

🟨 **FIX** — GUI **Directory Browsing → Disable**. If WebDAV is installed but unneeded for that site: **WebDAV Authoring Rules → Disable WebDAV**. For a required WebDAV workload, retain it and restrict its authoring rules to approved users and required Read/Write access.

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

🟩 **VERIFY**: Test a known directory without a default document: it must not list files. A normal index page still loading does not test listing. Check child applications/directories for explicit overrides and verify required uploads/WebDAV clients if applicable.

↩️ **UNDO / RECOVERY**: restore the one original setting at the same site/application scope. A configuration-lock error means the parent owns the setting; inspect that owner instead of unlocking every section. [Directory browsing](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/directorybrowse) · [WebDAV commands](https://learn.microsoft.com/en-us/iis/publish/using-webdav/how-to-configure-webdav-settings-using-appcmd).

<a id="s044"></a>

### S044 — Set a suitable app-pool identity and folder permissions

🟦 **CHECK**: IIS Manager → **Application Pools → exact pool → Advanced Settings → Process Model → Identity**. Expected a documented service identity, commonly **ApplicationPoolIdentity**; an ordinary web application should not run as a local administrator. Record existing identity and dependencies first.

🟨 **FIX** — only if the app does not require its existing custom identity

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

🟩 **VERIFY**: Recycle only the changed pool if needed, then test the actual application, authenticated features and permitted upload. Check the denied user cannot modify code. A site displaying 500/503 is a failure even if its ACL looks “secure.”

↩️ **UNDO / RECOVERY**: restore the exact former identity and changed ACE; do not reset a service password or all folder permissions. [IIS identities and access](https://learn.microsoft.com/en-us/troubleshoot/iis/understanding-identities).

<a id="s045"></a>

### S045 — Enable useful IIS logs and inspect web content

🟦 **CHECK** / 🟨 **FIX** — logging IIS Manager → exact site → **Logging** → Format **W3C** → choose a protected existing log directory → **Select Fields**. Keep **Date, Time, Client IP, User Name, Method, URI Stem, URI Query, HTTP Status, HTTP Substatus, Win32 Status, User Agent, Time Taken** where available → Apply. Enable logging in the Actions pane if disabled. Do not store logs in a publicly served folder.

🟦 **CHECK** — content Use the physical paths from S042, including virtual directories and upload folders:

~~~powershell
Get-ChildItem -LiteralPath 'EXACT_PHYSICAL_WEB_FOLDER' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 50 FullName,Length,LastWriteTime
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
Get-Content -LiteralPath 'EXACT_TEXT_SCRIPT_TO_INSPECT' -TotalCount 100
~~~

**Look for:** a file not belonging to the required site that provides command execution, accepts commands through request parameters, launches shells or downloads another program. ASPX/PHP/JS extensions, recent dates and unsigned code alone do not establish malware.

🟨 **FIX**: After evidence review, stop the exact confirmed unauthorized site's exposure or preserve the **one confirmed malicious file** at a new path in the protected backup/evidence folder, verify its hash and destination ACL, then delete its original web-served copy. Do not execute it. A move on the same NTFS volume can retain the old file ACL, so the destination folder alone does not prove the file is protected. Example for a required evidence copy:

~~~powershell
$CPWebEvidenceSource = Read-Host 'Exact confirmed malicious file path'
$CPWebEvidenceCopy = Join-Path $CPBackup ('web-evidence-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.bin')
Copy-Item -LiteralPath $CPWebEvidenceSource -Destination $CPWebEvidenceCopy -ErrorAction Stop
Get-FileHash -LiteralPath $CPWebEvidenceSource,$CPWebEvidenceCopy -Algorithm SHA256
icacls.exe $CPWebEvidenceCopy
~~~

Confirm matching hashes and no unapproved file access before `Remove-Item -LiteralPath $CPWebEvidenceSource -Confirm`. If the finding requires removal from the image, follow that requirement after recording permitted evidence; retaining a copy may not satisfy removal scoring. Merely renaming it in the web root leaves it exposed. [Copy/move ACL behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/permissions-on-copying-moving-files).

🟩 **VERIFY**: Make a harmless client request and confirm a new matching entry in the site's configured log after its buffer flushes. Required site content works and the malicious URL no longer serves executable content.

↩️ **UNDO / RECOVERY**: restore only a mistakenly moved legitimate file with its original ACL; do not restore confirmed malware. [IIS log fields](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/logfile).

<a id="s046"></a>

### S046 — Secure required FTP and test its data connection

🟦 **CHECK**: IIS Manager → **Sites → exact FTP site**. Record **Bindings**, physical path, FTP Authentication, FTP Authorization Rules, FTP SSL Settings, FTP User Isolation and FTP Firewall Support.

🟨 **FIX** — choose settings to match the actual service

| Page | Exact setting / decision |
|---|---|
| FTP Authentication | **Anonymous Authentication: Disabled** unless explicitly required; **Basic Authentication: Enabled** only for required authenticated access with the intended transport protection. |
| FTP Authorization Rules | Add **Specified users / roles or user groups** named in README; grant **Read**, plus **Write** only when needed. Remove the exact unauthorized **All Users**, anonymous or extra-user rule after approved access exists. |
| FTP SSL Settings | Select the valid service certificate. If encrypted FTP is required and clients support it, choose **Require SSL** for both control and data. **Allow SSL** still permits unencrypted connections. |
| FTP User Isolation | Preserve the required isolation model and user folder structure. Do not select a new mode without matching its directories. |
| Server-level FTP Firewall Support | Keep/set the approved **Data Channel Port Range**; site-level external address must match the required NAT setup, if any. Scope inbound TCP 21 and that exact passive range to approved clients. |

IIS FTP is **FTP/FTPS**, not SFTP. Do not replace the required protocol with another one. Changing the passive range can require restarting **Microsoft FTP Service**, which interrupts transfers; record settings and schedule that brief interruption.

🟩 **VERIFY**: Use the approved client and actual credentials to connect, list a directory and download a permitted file. If Write is required, upload and delete only your small test file. This tests the passive data channel; a successful TCP-21 connection alone does not. Verify anonymous/unapproved access is rejected and, when required, the client confirms encrypted control **and data**.

↩️ **UNDO / RECOVERY**: restore the changed auth rule, certificate, range or isolation setting and repeat the same transaction. [FTP SSL controls](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/ftpserver/security/ssl) · [passive port range](https://learn.microsoft.com/en-us/iis/configuration/system.ftpserver/firewallsupport).

## 7 · Required workgroup DNS and DHCP — within 1:55–2:40

Use the actual installed DNS/DHCP roles. A standalone DNS zone is not AD-integrated, and AD DHCP authorization is N/A on a workgroup server.

<a id="s047"></a>

### S047 — Correct required DNS records and forwarders

🟦 **CHECK** — only when the DNS Server role is installed

~~~powershell
Get-Service DNS
Get-DnsServerZone |
    Format-Table ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Get-DnsServerForwarder
Get-DnsClientServerAddress
~~~

**Expected:** required zones and records exist; approved forwarding servers are correct. Keep the README's approved DNS server addresses on this workgroup server and its clients; do not substitute a public resolver merely to fix Internet access. A public authoritative DNS server and an internal AD DNS server have different recursion needs.

🟨 **FIX** — GUI `dnsmgmt.msc` → server → **Properties → Forwarders → Edit**. Add the approved forwarder before removing an unauthorized entry. If a specific host record is wrong, **Forward Lookup Zones → exact zone → exact record → Properties** and correct the README-provided IP. Preserve SOA, NS, `_msdcs` and required SRV records; do not delete a zone.

**Command alternative for one known forwarder change:**

~~~powershell
Add-DnsServerForwarder -IPAddress 'APPROVED_FORWARDER_IP'
Remove-DnsServerForwarder -IPAddress 'CONFIRMED_UNAUTHORIZED_FORWARDER_IP'
~~~

These are two separate decisions; run only the needed line. Do not add an arbitrary public resolver or disable recursion on an internal resolver that needs it.

🟩 **VERIFY** — from an approved client replace each name/IP with real values.

~~~powershell
Resolve-DnsName -Name 'REQUIRED_INTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
Resolve-DnsName -Name 'ALLOWED_EXTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
~~~

Compare returned addresses to the expected ones and test the required workgroup applications that depend on those names.

↩️ **UNDO / RECOVERY**: restore the exact old record/forwarder if mistaken. [DNS server management](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones).

<a id="s048"></a>

### S048 — Restrict conventional DNS zone transfers

🟦 **CHECK**: `dnsmgmt.msc` → **Forward Lookup Zones / Reverse Lookup Zones → exact primary zone → Properties → Zone Transfers**. Repeat for each applicable primary zone in both branches. Note whether the README names any secondary DNS servers.

🟨 **FIX**:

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

🟩 **VERIFY**: The zone transfer setting matches the selected branch; required secondary servers still update their zone and answer required names. Normal Resolve-DnsName success alone does not prove a transfer restriction.

↩️ **UNDO / RECOVERY**: restore prior permitted secondary IPs and transfer mode. [Transfer modes](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone).

<a id="s049"></a>

### S049 — Set dynamic updates for a workgroup DNS zone

🟦 **CHECK**: `Get-DnsServerZone` → note **IsDsIntegrated** and **DynamicUpdate**, or **DNS Manager → Forward/Reverse Lookup Zones → exact primary zone → Properties → General**.

~~~powershell
$CPZone = Read-Host 'Exact workgroup primary zone name'
Get-DnsServerZone -Name $CPZone |
    Format-List ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
~~~

**Expected:** a standalone server's primary zone is file-backed, with `IsDsIntegrated = False`. **Secure only** dynamic updates require an AD-integrated zone and are unavailable here. Do not join/promote this server to manufacture that option.

| Zone requirement | Correct action |
|---|---|
| Static zone with no required dynamic registration | **Dynamic updates: None**, when compatible with its documented clients |
| File-backed primary zone requiring dynamic registration | Preserve the required working update mode and its approved network access; do not select None without testing those clients |
| A secondary, stub or other zone | Preserve its appropriate existing behavior; the primary-zone setting procedure does not apply |

🟨 **FIX**: In **zone Properties → General → Dynamic updates**, change only the wrong mode according to the table and README → **Apply → OK**. Record the original mode first. Do not copy an AD-only `-DynamicUpdate Secure` command onto this server.

🟩 **VERIFY**: Reopen the zone setting and rerun the readback above. An approved client resolves the required names and, if dynamic registration is required, can still register its intended record. If DHCP registers records, preserve its configured update behavior and test a real approved DHCP client renewal.

↩️ **UNDO / RECOVERY**: Restore the one original update mode if a documented client dependency was missed, then repeat the same client operation. Do not change the zone's storage type or server membership as a workaround. [Secure dynamic-update prerequisites](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone) · [dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update).

<a id="s050"></a>

### S050 — Correct DHCP scope options and preserve reservations

🟦 **CHECK** — only for the installed, required DHCP Server role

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
| **006 DNS Servers** | README-approved DNS IP(s) for these clients; preserve every required redundant server |
| **015 DNS Domain Name** | Exact required DNS suffix |

🟨 **FIX**: Change only a wrong option at the level that actually supplies it. Server-wide options, scope policies and reservation options can affect/override what a client receives. Do not replace the scope, erase reservations, activate an unapproved second DHCP server or shrink a live range.

**Command alternative — example for scope DNS only:**

~~~powershell
Set-DhcpServerv4OptionValue -ScopeId $CPScope -DnsServer 'APPROVED_DNS_IP_1','APPROVED_DNS_IP_2'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
~~~

Use only the real approved addresses; remove the second argument if there is only one. For the individual gateway/suffix use `-Router` or `-DnsDomain` with its exact README value instead. Save original values before changing.

🟩 **VERIFY**: On a **separate approved test client**, run `ipconfig.exe /renew`, then `ipconfig.exe /all`. Verify DHCP server, subnet, router, DNS servers and suffix, then test name resolution/network access. Do not release the server's address or disconnect your only management client to perform this test.

↩️ **UNDO / RECOVERY**: restore only the changed option at its original scope, then renew that test client again. [DHCP options](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optionvalue) · [effective option levels](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue).

<a id="s051"></a>

### S051 — Mark AD DHCP authorization N/A on this workgroup server

🟦 **CHECK**: Confirm [ST001](#st001) still identifies this server as standalone: `PartOfDomain = False`, `DomainRole = 2`. If DHCP is installed and required, check its actual local service:

~~~powershell
Get-Service DHCPServer
~~~

🟨 **FIX**: Mark **Active Directory authorization = N/A — workgroup server**. No directory authorization change is appropriate here. Do not run `Add-DhcpServerInDC`/`Remove-DhcpServerInDC`, join the server to a domain, or invent an AD authorization entry to complete this card. If the required DHCP service is stopped, use [S037](#s037) to inspect its dependency/configuration; keep the scope and option instructions in [S050](#s050).

🟩 **VERIFY**: Required workgroup DHCP is verified by [S050](#s050): an approved test client receives a lease from the intended server with the correct subnet, router, DNS servers and suffix. N/A for AD authorization does not mark a broken required DHCP service complete. If DHCP is absent and unneeded, mark the whole role N/A with that reason.

↩️ **UNDO / RECOVERY**: This card makes no authorization change. Recover a local DHCP regression by restoring only the changed service/scope option and repeating the client test. [Microsoft DHCP deployment and authorization scope](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

## 8 · Required SMB shares and permissions — within 1:55–2:40

Use local server account names and both share/NTFS permissions. Preserve required authenticated file access and SMB2/3.

<a id="s054"></a>

### S054 — Keep required shares and reject unintended guest access

🟦 **CHECK**:

~~~powershell
Get-SmbShare | Format-Table Name,Path,Description,Special
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol,EnableSMB2Protocol,RequireSecuritySignature
Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,RequireSecuritySignature
~~~

**Expected:** keep required data shares and system shares **ADMIN$, C$, IPC$**. A dollar suffix makes a share hidden, not automatically malicious. SMB2/3 stay enabled. Use [S010](#s010) for the actual RID-501 Guest account and [S025](#s025) for local-account sharing/security options.

🟨 **FIX** — unauthorized data share only `fsmgmt.msc` → **Shares → exact share → Stop Sharing**. This removes access through that share name without deleting its folder. Record path, description and all share permissions first; do not target system/AD shares.

For this server acting as an **SMB client**, reject unintended insecure guest logons:

~~~powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $false -Force
~~~

Local Group Policy equivalent in `gpedit.msc` → **Computer Configuration**: **Administrative Templates → Network → Lanman Workstation → Enable insecure guest logons = Disabled**. This is an **outbound client setting**; it is not a server-side substitute for Guest/account/share permissions. There is no `Set-SmbServerConfiguration -EnableGuestAccess` procedure here.

🟩 **VERIFY**: Required authenticated share access works; unauthorized share is absent; an unapproved account cannot access protected data.

↩️ **UNDO / RECOVERY**: recreate only a mistakenly removed share through **New Share**, using saved path/name and exact previous permissions; do not recreate with Everyone Full Control. [SMB guest behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/enable-insecure-guest-logons-smb2-and-smb3).

<a id="s055"></a>

### S055 — Give each share only its required users and access

🟦 **CHECK**:

~~~powershell
$CPShare = Read-Host 'Exact required share Name from Get-SmbShare'
Get-SmbShare -Name $CPShare | Format-List Name,Path,Description
Get-SmbShareAccess -Name $CPShare
~~~

🟨 **FIX** — GUI `fsmgmt.msc` → Shares → exact data share → **Properties → Share Permissions**. **Add** approved users/groups first, select **Read** for readers or **Change** for users who must write, then remove the exact excessive grant. Retain required administrator/service access. A deliberately broad share ACL may rely on restrictive NTFS permissions; inspect S056 before changing it.

**Command alternative — replace identities using one backslash:**

~~~powershell
Grant-SmbShareAccess -Name $CPShare -AccountName 'SERVERNAME\ApprovedReaders' -AccessRight Read -Force
~~~

Replace that example with a real local group from this server; use `'SERVERNAME\ApprovedLocalUser'` if the README grants access to an individual local user. If needed, separately grant a real approved writer **Change**. After approved access is verified, remove one unapproved allow:

~~~powershell
Revoke-SmbShareAccess -Name $CPShare -AccountName 'EXACT_UNAPPROVED_PRINCIPAL' -Force
Get-SmbShareAccess -Name $CPShare
~~~

🟩 **VERIFY**: In a fresh session as an approved ordinary user, read/write only as intended. Test an existing unapproved account without provoking lockout. NTFS and share permissions both apply; broad Deny entries can override legitimate group access.

↩️ **UNDO / RECOVERY**: restore that principal's original Read/Change/Full permission with Grant-SmbShareAccess, or remove only the new grant if it was incorrect. [Grant](https://learn.microsoft.com/en-us/powershell/module/smbshare/grant-smbshareaccess) · [revoke](https://learn.microsoft.com/en-us/powershell/module/smbshare/revoke-smbshareaccess).

<a id="s056"></a>

### S056 — Correct NTFS permissions on the actual share folder

Run [S055](#s055) in this same PowerShell window first so `$CPShare` contains the exact required share name. If the window was reopened, repeat that name prompt and inventory before using the command below.

🟦 **CHECK**: Use the share's **Path**, not an assumed drive. Folder **Properties → Security → Advanced → Effective Access → Select a user**: choose an approved reader, writer and relevant unapproved account.

~~~powershell
$CPSharePath = (Get-SmbShare -Name $CPShare -ErrorAction Stop).Path
Get-Acl -LiteralPath $CPSharePath | Format-List Owner,AccessToString
icacls.exe $CPSharePath
~~~

🟨 **FIX** — exact GUI procedure

1. **Advanced Security → Add → Select a principal** → enter approved group → **Check Names**.
2. Choose **Allow** and required scope, normally **This folder, subfolders and files**. Readers: **Read & execute / List folder contents / Read**. Writers: **Modify**. Keep SYSTEM/Administrators and documented service identities.
3. Apply approved access before removing an unwanted **Write / Modify / Full Control** entry.
4. If the bad permission is inherited, use **Inherited from** to locate its parent. Change that parent only when its scope is authorized. For a specifically isolated data folder, **Disable inheritance → Convert inherited permissions into explicit permissions**, then remove only the bad entry while keeping all required entries.

Do not apply `icacls /reset /T`, change an entire drive/Windows tree, or remove every inherited permission. Keep this operation limited to the actual approved data share folder.

🟩 **VERIFY**: Fresh real read/write tests through `\\SERVER\SHARE`; the ordinary user cannot write to read-only data. Effective Access is a useful preview but actual access also depends on share ACLs and current logon tokens.

↩️ **UNDO / RECOVERY**: restore the exact changed ACE/inheritance decision from the recorded ACL; preserve other fixes. [NTFS permission command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).

<a id="s057"></a>

### S057 — Require SMB signing in the required direction

🟦 **CHECK**:

~~~powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
~~~

**Expected:** signing required where the README/security policy calls for it and required peers support it. **Server** controls inbound connections; **Client** controls outbound connections. Defaults vary by version, server role and policy; do not assume a fresh Server 2025 default matches an upgraded image.

🟨 **FIX**: In Security Options, set the relevant **Microsoft network server: Digitally sign communications (always)** and/or **Microsoft network client: Digitally sign communications (always)** to **Enabled**. Locally managed alternatives:

~~~powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
~~~

Run each line only after verifying the corresponding required clients/servers support it. Preserve already-required signing. Do not solve a guest/legacy failure by automatically disabling signing.

🟩 **VERIFY**: Requery both effective settings, establish a **new** connection from each required client, and test its file operation. On a compatible Windows client, `Get-SmbConnection | Format-List *` shows connection details, including Signed where that version exposes it. A previously open connection is insufficient.

↩️ **UNDO / RECOVERY**: restore only the original direction/value if a documented required dependency was missed, then resolve compatibility. [SMB signing directions and version behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing).

<a id="s058"></a>

### S058 — Disable SMB1 while retaining SMB2/3

🟦 **CHECK**:

~~~powershell
Get-WindowsFeature -Name FS-SMB1
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSMB2Protocol
~~~

🟨 **FIX** — no required legacy dependency turn off the SMB1 server component:

~~~powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
~~~

If **FS-SMB1** is installed and unneeded, use S041 to preview/remove that feature. Turning off the server protocol alone does not remove every SMB1 client component. Keep **EnableSMB2Protocol = True**; disabling SMB2 also affects SMB3.

🟩 **VERIFY**: Server setting is False, optional feature removal is complete after any requested restart, and new SMB2/3 connections access all required shares.

↩️ **UNDO / RECOVERY**: restore only a mistakenly removed documented legacy dependency and record why it is still required; do not enable all old protocols. [SMB protocol detection/removal](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3).

## 9 · Firewall, RDP and WinRM — 2:40–3:05

Work from the retained VM console. Test a new approved client connection after changing a rule or authentication setting.

<a id="s033"></a>

### S033 — Enable all firewall profiles without losing required traffic

🟦 **CHECK** — from the VM console

~~~powershell
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,AllowInboundRules,AllowLocalFirewallRules
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
    Select-Object Name,DisplayName,Action,Profile
~~~

**Expected:** Domain, Private and Public firewall profiles are **On**. Inbound defaults to **Block** with scoped allows for required services. Keep a working stricter outbound policy; **Allow outbound** is only the usual example when no stricter requirement exists. A workgroup server normally uses Public or Private. Inspect the actual profile; do not try to force DomainAuthenticated on a standalone server.

🟨 **FIX** — GUI `wf.msc` → right-click **Windows Defender Firewall with Advanced Security** → **Properties** → each profile tab → **Firewall state: On**, **Inbound connections: Block (default)**. Do **not** choose **Block all connections**, which also blocks allowed services. Confirm the active profile contains required management/service allows before applying.

**Command alternative for locally owned profiles:**

~~~powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
~~~

If **AllowInboundRules = False**, a “block all” override can still suppress required allows even when DefaultInboundAction is Block. In the actual owner, change the affected profile to **Block (default)** instead of **Block all connections**; for a locally owned profile, use `Set-NetFirewallProfile -Profile 'ACTUAL_PROFILE' -AllowInboundRules True` after confirming its required rules. Replace ACTUAL_PROFILE with Domain, Private or Public from the inventory.

If **AllowLocalFirewallRules = False**, policy is excluding ordinary local rules. Identify its actual local policy/management owner with [S034](#s034) and [S025](#s025), then put the required allow in that authorized policy. Do not enable local merging as a shortcut.

If a required allow rule is absent, `wf.msc` → **Inbound Rules → New Rule → Custom** → select exact program/service → exact protocol/port → **Scope: approved client IPs/subnets** → **Allow the connection** → actual required profiles → descriptive name. Select **Predefined** instead when the installed server role provides its own appropriate rules. Retain the complete set of rules needed by the installed role, including separate control/data connections where applicable.

🟩 **VERIFY**: Requery **ActiveStore**. Open new authorized RDP/WinRM sessions and test every required service from its client. An existing connected session can conceal a new-connection failure.

↩️ **UNDO / RECOVERY**: From the console, restore the one profile value or allow rule you just changed. Do not reset the whole firewall or disable every profile. [Firewall configuration](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure) · [profile command](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile).

<a id="s034"></a>

### S034 — Remove one unauthorized firewall exposure

🟦 **CHECK**: In `wf.msc` → **Inbound Rules**, examine enabled **Allow** rules with all programs, all ports, all remote addresses or an unexpected program. “Any” alone is not proof of a bad rule; required application or management services may need broad port ranges.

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

🟨 **FIX**: If the entire rule is confirmed unauthorized and locally owned:

~~~powershell
Disable-NetFirewallRule -Name $CPRuleName
~~~

If a required service merely has excessive scope, edit **that rule → Properties → Scope → Remote IP address → These IP addresses** and add all approved IPv4/IPv6 client addresses/subnets before removing **Any**. Do not change `LocalAddress` when you mean client addresses. For a GroupPolicy source on this workgroup server, identify the local policy/management owner and edit that exact rule there; a disabled ordinary local copy cannot cancel an allow supplied by another policy store.

🟩 **VERIFY**: Repeat the ActiveStore/filter queries; test an allowed client and, if available, a known unapproved source. Required traffic works and the unwanted exposure is gone.

↩️ **UNDO / RECOVERY**: `Enable-NetFirewallRule -Name $CPRuleName` for the locally disabled rule, or restore the original scope in its actual owner. [Rule source/effective policy](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule).

For an identified **Local Group Policy** rule, open `gpedit.msc` → **Computer Configuration → Windows Settings → Security Settings → Windows Defender Firewall with Advanced Security → Inbound Rules**, then edit the exact rule there. Keep its original values and repeat the ActiveStore/client checks above.

<a id="s035"></a>

### S035 — Set RDP access and require NLA when RDP is needed

🟦 **CHECK**:

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
    Select-Object UserAuthentication,SecurityLayer,PortNumber
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — Desktop `SystemPropertiesRemote.exe` → **Remote**.

| README requirement | Select |
|---|---|
| RDP required | **Allow remote connections to this computer**, and **Allow connections only from computers running Remote Desktop with Network Level Authentication** |
| RDP explicitly unnecessary/prohibited and console works | **Don't allow remote connections to this computer** |

For required RDP, **Select Users** → remove only unapproved members; add only the exact approved RDP user/group. Administrators can already have access through their rights. Use [S009](#s009) for local RDP membership and [S024](#s024) for **Allow/Deny log on through Remote Desktop Services**; a Deny right wins over Allow. Use `SERVERNAME\username` for the required local account.

**Locally owned Core alternative — required RDP only:**

~~~powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication -Value 1
~~~

If prohibited instead, set only `fDenyTSConnections` to `1` from the console. Local Group Policy equivalents in `gpedit.msc` are under **Computer Configuration → Administrative Templates** → **Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections / Security**: **Allow users to connect remotely by using Remote Desktop Services** and **Require user authentication for remote connections by using Network Level Authentication**. Preserve required certificates and compatible TLS settings.

🟩 **VERIFY**: Apply policy, inspect the effective settings and [firewall scope](#s034), then use `mstsc.exe` from the approved client for a **new actual login**. Required account succeeds; unauthorized account is denied without repeated bad-password attempts.

↩️ **UNDO / RECOVERY**: restore the single setting/membership/rule from the console. Never change RDP while it is your only working management path. [Remote Desktop access](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access).

<a id="s036"></a>

### S036 — Secure WinRM without breaking required management

🟦 **CHECK** — WinRM is used by PowerShell remoting and server-management tools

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

🟨 **FIX** — when locally managed and no required exception

~~~powershell
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $false
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $false
~~~

In `gpedit.msc` → **Computer Configuration → Administrative Templates**, use **Windows Components → Windows Remote Management (WinRM) → WinRM Service** → **Allow unencrypted traffic = Disabled**, **Allow Basic authentication = Disabled**. Scope the actual WinRM firewall rules to approved management clients using S034. Do not change `TrustedHosts` to `*` or turn off authentication to solve a connection problem. Retain a required HTTPS listener/certificate.

Preserve the documented HTTPS or exact TrustedHosts configuration of the approved **client**. Workgroup connections do not use domain Kerberos authentication; do not create a wildcard TrustedHosts entry to bypass that difference. If WinRM is explicitly prohibited, confirm Server Manager/automation does not require it; then from the console stop **Windows Remote Management** in `services.msc`, set Startup type **Disabled**, and disable only its identified local inbound rules.

🟩 **VERIFY** — existing approved HTTPS workgroup endpoint, from the approved management client

Use the server hostname matching its certificate and enter `SERVERNAME\username` in the credential prompt.

~~~powershell
$CPSession = New-PSSession -ComputerName 'SERVER_FQDN' -UseSSL -Credential (Get-Credential) -ErrorAction Stop
Invoke-Command -Session $CPSession -ScriptBlock { hostname.exe; whoami.exe }
Remove-PSSession $CPSession
~~~

If the README instead requires an existing HTTP/TrustedHosts setup, omit `-UseSSL` only for that approved connection method, with this exact server already in the client's approved TrustedHosts list. Do not bypass certificate validation for HTTPS. `Test-WSMan` alone only proves a service responds.

↩️ **UNDO / RECOVERY**: restore the precise previous authentication value, service startup mode or firewall rule and repeat the actual session. [WinRM security](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/winrm-security) · [WinRM settings](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management).

<a id="s072"></a>

### S072 — Map an unexpected listener to its real owner

🟦 **CHECK**:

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

🟨 **FIX**: Match the actual application/service to the README. For a confirmed prohibited service use S038/S059; for an authorized service exposed to excessive networks use S034. Do not kill an unknown PID, block every high port or treat required dynamic RPC ports as automatically malicious.

🟩 **VERIFY**: The unwanted listener/exposure is gone, required listeners remain, and their approved clients still complete transactions.

↩️ **UNDO / RECOVERY**: restore the exact changed service/rule if the dependency was legitimate.

<a id="s091"></a>

### S091 — Apply the same firewall intent to IPv6

🟦 **CHECK**:

~~~powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias,IPAddress,PrefixLength
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess
~~~

An address of `::` means listening on all relevant IPv6 addresses; it is not automatically an unauthorized service. Windows firewall profiles cover IPv4 and IPv6. Rule scopes still need to include the approved clients in each address family.

🟨 **FIX**: Use S034 to inspect each relevant rule with its name/port/application/scope. **Rule → Properties → Scope → Remote IP address → These IP addresses** → add all required approved IPv4 **and** IPv6 addresses/prefixes; remove only the unauthorized broad scope. Do not blanket-disable IPv6 or ICMPv6 on this server.

🟩 **VERIFY**: Where IPv6 clients exist, test required access from an approved IPv6 client and denied access from an **authorized test client whose source IP should be blocked**. If none are available, record that live IPv6 access was not tested; do not claim a pass solely because IPv4 works.

↩️ **UNDO / RECOVERY**: restore the exact prior rule scope through its owner. [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).

## 10 · Targeted persistence and redirects — within 3:05–3:30

Follow concrete findings. Do not spend more than about five minutes on an unclear optional item; record its exact blocker and continue.

<a id="s066"></a>

### S066 — Remove one unauthorized startup entry

🟦 **CHECK**: Task Manager → **Startup** where available; File Explorer → `shell:startup` and `shell:common startup`. Read startup registry values:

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

🟨 **FIX**: Task Manager → exact item → **Disable**, or export the exact registry parent key and delete the one confirmed planted **value**:

~~~powershell
Remove-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -Name 'EXACT_UNAUTHORIZED_VALUE'
~~~

Use the actual discovered key. Do not delete Run/RunOnce itself. For a Startup folder shortcut, record target/arguments before removing that one shortcut.

🟩 **VERIFY**: Requery and use a fresh affected-user sign-in; the unwanted process does not return and approved agents still start.

↩️ **UNDO / RECOVERY**: re-enable the exact legitimate item or restore its saved value/shortcut.

<a id="s067"></a>

### S067 — Disable a confirmed planted scheduled task

🟦 **CHECK**: `taskschd.msc` → **Task Scheduler Library**, including subfolders. Select a task → **General, Triggers, Actions**. Read exact actions **with their task identity**:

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

🟨 **FIX**: Right-click that task → **Export** to a new protected backup file → **Disable**. Command alternative:

~~~powershell
Export-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath |
    Set-Content -LiteralPath (Join-Path $CPBackup ('task-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml')) -Encoding Unicode
Disable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath
~~~

If it is currently executing, inspect its running instance/payload before using **End**; disabling does not terminate an already-running action. Delete only if the README requires removal after evidence preservation.

🟩 **VERIFY**: Exact task is Disabled/absent, its confirmed unauthorized action is no longer running or recurring, and approved update/backup/application tasks remain functional.

↩️ **UNDO / RECOVERY**: `Enable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath` for an incorrectly disabled legitimate task. An XML export does not preserve a stored run-as password.

<a id="s068"></a>

### S068 — Fix an unsafe service binary or replaceable path

🟦 **CHECK**: Complete S037. For the **exact executable**, without its command-line arguments:

~~~powershell
Get-AuthenticodeSignature -LiteralPath 'EXACT_SERVICE_EXE_PATH'
Get-FileHash -LiteralPath 'EXACT_SERVICE_EXE_PATH' -Algorithm SHA256
icacls.exe 'EXACT_SERVICE_EXE_PATH'
icacls.exe 'EXACT_PARENT_FOLDER'
~~~

**Expected:** executable and replaceable parent folders are not writable by ordinary users; the service uses its documented identity. Windows services running as SYSTEM are common and must not all be downgraded.

🟨 **FIX** — select the actual problem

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

🟩 **VERIFY**: Service still starts through its normal controlled restart, required client operation succeeds, and ordinary users cannot replace the executable/path.

↩️ **UNDO / RECOVERY**: restore exactly the old ImagePath or ACE, then restart only that service as needed.

<a id="s069"></a>

### S069 — Inspect WMI persistence; delete only an exact confirmed binding

🟦 **CHECK** — advanced / finding-driven

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
    Format-List Filter,Consumer,CreatorSID
~~~

**Look for:** a filter bound to a consumer launching a confirmed unwanted script, download or executable. Legitimate monitoring/security products also use subscriptions. Record the filter's query, consumer command/script and binding; do not execute the payload.

🟨 **FIX** — select the actual object save the relevant properties to the protected evidence folder first. Number the existing bindings so you can choose an object without retyping a wrapped or escaped WMI reference:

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

🟩 **VERIFY**: That binding is absent, no remaining binding references the malicious consumer, its unwanted behavior stops, and legitimate monitoring still works.

↩️ **UNDO / RECOVERY**: a CIM text/XML export is evidence, not an automatic restoration command. If you cannot establish the exact object or restoration path for a legitimate product, leave the uncertain item unresolved and use the product's supported repair. [WMI bindings](https://learn.microsoft.com/en-us/windows/win32/wmisdk/--filtertoconsumerbinding).

<a id="s070"></a>

### S070 — Remove an unauthorized accessibility debugger redirect

🟦 **CHECK**:

~~~powershell
$CPIFEO = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options'
Get-ItemProperty "$CPIFEO\sethc.exe" -Name Debugger -ErrorAction SilentlyContinue
Get-ItemProperty "$CPIFEO\utilman.exe" -Name Debugger -ErrorAction SilentlyContinue
~~~

**Expected:** no unauthorized Debugger redirect from these accessibility tools to a shell or other planted executable. Missing key/value is normal. This check alone does not detect a replaced Windows binary.

🟨 **FIX**: `regedit` → exact affected key → **File → Export** to a new protected filename. Remove **only** the confirmed unauthorized Debugger value:

~~~powershell
Remove-ItemProperty -LiteralPath "$CPIFEO\sethc.exe" -Name Debugger
~~~

Use the utilman.exe path instead if that is the affected key; run both only if both are confirmed. If the binary itself was replaced, preserve evidence and use Windows component repair, not a downloaded copy.

🟩 **VERIFY**: Both queries show no planted redirect; normal accessibility tools still work without exposing a command shell.

↩️ **UNDO / RECOVERY**: restore only a mistakenly removed documented legitimate debugger value, never a confirmed backdoor.

<a id="s071"></a>

### S071 — Remove an unauthorized hosts-file redirect

🟦 **CHECK** — back up the current configuration:

~~~powershell
$CPHosts = Join-Path $env:SystemRoot 'System32\drivers\etc\hosts'
Get-Content -LiteralPath $CPHosts
Copy-Item -LiteralPath $CPHosts -Destination (Join-Path $CPBackup ('hosts-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.txt'))
notepad.exe $CPHosts
~~~

On Core without Notepad, use an approved editor/management method; do not overwrite the file with an assumed empty template.

🟨 **FIX**: Remove only the confirmed unauthorized hostname/IP line, such as a redirect of an update/scoring site to a wrong address. Preserve comments, legitimate localhost and README-required mappings. Save to the **same filename with no .txt suffix**.

🟩 **VERIFY**:

~~~powershell
ipconfig.exe /flushdns
[System.Net.Dns]::GetHostAddresses('REQUIRED_HOSTNAME')
~~~

Compare the application's normal name resolution and actual site access to the expected address. A direct DNS-server query bypassing local hosts behavior is not enough to test this edit.

↩️ **UNDO / RECOVERY**: restore the exact removed legitimate line or reviewed file backup.

## 11 · Logging and interactive protections — within 3:05–3:30

Verify new events and the actual affected session. Record any needed restart now so the final window includes recovery time.

<a id="s073"></a>

### S073 — Enable PowerShell logging and confirm new events

🟦 **CHECK**: `gpedit.msc` → **Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell**.

🟨 **FIX** — when required or compatible with the image's logging policy

| Policy | Value |
|---|---|
| Turn on PowerShell Script Block Logging | **Enabled**; leave optional invocation start/stop logging off unless required |
| Turn on Module Logging | **Enabled → Module Names → Show → `*`** for all modules, or the exact required module list |
| Turn on PowerShell Transcription | Only if required; use an approved protected destination, not a public folder |

For **unmanaged Core**, after exporting the original exact policy key or recording that it was absent:

~~~powershell
$CPPSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell'
New-Item "$CPPSPolicy\ScriptBlockLogging" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ScriptBlockLogging" -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-Item "$CPPSPolicy\ModuleLogging\ModuleNames" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging" -Name EnableModuleLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging\ModuleNames" -Name '*' -PropertyType String -Value '*' -Force | Out-Null
~~~

🟩 **VERIFY**: Refresh policy, launch a **new** Windows PowerShell process and generate a harmless event:

~~~powershell
powershell.exe -NoProfile -Command "Get-Date"
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4103,4104
    StartTime=(Get-Date).AddMinutes(-5)
} -MaxEvents 10 | Select-Object TimeCreated,Id,Message
~~~

Look for the actual recent command: **4104** = script block, **4103** = module logging. Event Viewer path: **Applications and Services Logs → Microsoft → Windows → PowerShell → Operational**. These are Windows PowerShell 5.1 instructions; PowerShell 7 has a different policy/log arrangement. Command text may contain secrets, so use credential prompts instead of plaintext passwords and protect logs.

↩️ **UNDO / RECOVERY**: restore only the changed logging value/module list through its owner; remove a newly created value only if it was originally absent. [Windows PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1).

<a id="s074"></a>

### S074 — Give event logs useful capacity without stopping new events

🟦 **CHECK**: `eventvwr.msc` → **Windows Logs → Security → Properties**, then System/Application. Record maximum size and full-log behavior.

~~~powershell
wevtutil.exe gl Security
wevtutil.exe gl System
wevtutil.exe gl Application
Get-PSDrive -Name C | Select-Object Name,Used,Free
~~~

🟨 **FIX**: Use README retention rules. If none exist and the current policy is not stronger, a practical example is **Security: 196608 KB (192 MiB)** and **System/Application: 32768 KB (32 MiB)**, with **Overwrite events as needed (oldest events first)**. Keep larger valid limits. If evidence retention requires archiving, select **Archive the log when full, do not overwrite events** and confirm adequate protected disk space.

Do not choose **Do not overwrite events** without an archive/collection plan; a full log can stop accepting new events. Do not clear logs. Preserve needed evidence before changing retention.

**Command alternative — only for the explicitly chosen overwrite example:**

~~~powershell
wevtutil.exe sl Security /ms:201326592 /rt:false /ab:false
wevtutil.exe sl System /ms:33554432 /rt:false /ab:false
wevtutil.exe sl Application /ms:33554432 /rt:false /ab:false
~~~

🟩 **VERIFY**: Repeat `wevtutil gl`; native commands use **bytes**, the GUI uses **KB**. The next authorized local test login generates new events on this server according to [S022](#s022). Confirm the account and timestamp match your actual test.

↩️ **UNDO / RECOVERY**: restore prior size/retention through the same owner without clearing existing events. [wevtutil options](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).

<a id="s077"></a>

### S077 — Turn off AutoPlay and automatic AutoRun commands

🟦 **CHECK**: Open the local policies below and record their current values. Confirm that automatic launch is the issue; ordinary approved storage access is a separate setting.

🟨 **FIX**: `gpedit.msc` → **Computer Configuration → Administrative Templates → Windows Components → AutoPlay Policies**:

| Policy | Exact value |
|---|---|
| Turn off AutoPlay | **Enabled → All drives** |
| Set the default behavior for AutoRun | **Enabled → Do not execute any autorun commands** |
| Disallow AutoPlay for non-volume devices | **Enabled**, if available/required |

These policies suppress automatic actions; they do not prohibit ordinary access to authorized storage. Use S080 only if storage access itself must be restricted.

🟩 **VERIFY**: Refresh local policy with `gpupdate /target:computer /force` and reopen the exact settings. An approved benign removable device does not automatically launch software, while intended access still works. Do not insert untrusted test media.

↩️ **UNDO / RECOVERY**: restore the exact prior policy if required workflow needs a documented exception. [AutoRun/AutoPlay policy settings](https://learn.microsoft.com/en-us/azure/governance/policy/samples/guest-configuration-baseline-windows).

<a id="s078"></a>

### S078 — Lock an idle interactive session

🟦 **CHECK**: Record the current machine-inactivity limit and the affected user's screen-saver settings. Keep a stricter compatible timeout and the approved administrator recovery session.

🟨 **FIX** — computer policy **Security Options → Interactive logon: Machine inactivity limit** → README seconds; a compatible example is **900 seconds (15 minutes)**. Keep a stricter working timeout. A value of **0** disables this limit.

For locally managed settings:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -ErrorAction SilentlyContinue
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -PropertyType DWord -Value 900 -Force | Out-Null
~~~

The machine-inactivity policy requires a **restart** to take effect; record it for S092. On Desktop Experience, ensure a supported screen saver is active as required for the policy: **User Configuration → Administrative Templates → Control Panel → Personalization** → **Enable screen saver = Enabled**, **Password protect the screen saver = Enabled**, **Screen saver timeout = 900**. Use **Screen Saver Settings** to select an existing supported screen saver, rather than assuming “None” will prove the intended timeout. Keep a stronger compatible policy.

🟩 **VERIFY**: Test the **actual session** locks and requires credentials. At the VM console use **Win+L**; inside RDP use **Ctrl+Alt+End → Lock** so you lock the server session rather than your client. Manual lock proves credential protection; after the required restart, leave an appropriate session idle during other work to verify its configured timeout. Do not confuse lock with forced logoff/disconnection, which may terminate required work. Server Core has no desktop screen saver: verify its supported console/remote-session protection and record any idle-lock behavior you could not test; do not install a desktop or label an untested desktop timeout as passed.

↩️ **UNDO / RECOVERY**: restore only the prior timeout/screen-saver setting. [Machine inactivity policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).

<a id="s079"></a>

### S079 — Enable browser protection appropriate to the version

🟦 **CHECK**: Identify which browser/Explorer features are actually installed, record their current protection settings, and apply the version notes below. An absent browser feature is N/A only when it is not required.

🟨 **FIX**: For installed Edge, use S065: SmartScreen **On** and required unwanted-app blocking **On**. If Explorer SmartScreen policy is required, in **Windows Components → Windows Defender SmartScreen → Explorer** set **Configure Windows Defender SmartScreen = Enabled**, with **Warn and prevent bypass** when compatible.

On versions with Internet Explorer Enhanced Security Configuration, **Server Manager → Local Server → IE Enhanced Security Configuration → Administrators: On, Users: On**, unless an explicit legacy requirement specifies otherwise. Add only a required trusted site through its approved policy rather than disabling protection globally.

**VERSION:** Windows Server **2025 removes the standalone Internet Explorer application**. Do not install it or hunt for an absent IE ESC switch. Server Core/browser-absent machines mark the absent browser-only item N/A.

🟩 **VERIFY**: Browser effective policy/protection matches the requirement and required management pages load.

↩️ **UNDO / RECOVERY**: restore only an incorrect site/policy change. [Removed Server features](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) · [IE ESC scope](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-ie-esc).

## 12 · Optional compatibility checks — only for a finding or requirement

Use these within the existing service/targeted-check time, not as another pass. Preserve functioning name resolution, approved storage, certificates and required client protocols. Do not start an untested TLS change near the end.

<a id="s075"></a>

### S075 — Disable LLMNR after confirming proper DNS works

🟦 **CHECK**: Resolve required server/share names normally first. In `gpedit.msc` → **Computer Configuration** → **Administrative Templates → Network → DNS Client → Turn off multicast name resolution**.

🟨 **FIX**: Set that policy to **Enabled**. The wording is inverted: enabling “Turn off…” disables LLMNR.

For locally managed Core only:

~~~powershell
$CPDNSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient'
New-Item -Path $CPDNSPolicy -Force | Out-Null
New-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast -PropertyType DWord -Value 0 -Force | Out-Null
Get-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast
~~~

🟩 **VERIFY**: Policy results show Enabled / effective value **0**; required FQDN and intended short-name access still work. Fix a missing DNS record/suffix rather than relying on fallback name resolution.

↩️ **UNDO / RECOVERY**: restore the original one policy/value if a documented requirement depends on LLMNR. [DNS Client policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient).

<a id="s076"></a>

### S076 — Disable NetBIOS only on a compatible interface

🟦 **CHECK**: Legacy applications/WINS can require NetBIOS. Inventory:

~~~powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
~~~

Values: **0 = DHCP/default**, **1 = Enabled**, **2 = Disabled**.

🟨 **FIX** — when no required dependency exists `ncpa.cpl` → correct adapter → **Properties → Internet Protocol Version 4 → Properties → Advanced → WINS → Disable NetBIOS over TCP/IP** → OK.

**Core alternative — one adapter, using the Index just shown:**

~~~powershell
$CPAdapterIndex = [int](Read-Host 'Index of the one adapter to change')
$CPAdapter = Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "Index=$CPAdapterIndex"
$CPAdapter | Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
Invoke-CimMethod -InputObject $CPAdapter -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=[uint32]2}
~~~

🟩 **VERIFY**: A method ReturnValue of **0** indicates success, **1** requests a restart; other values require investigation. Requery the adapter and test required DNS/SMB/application access.

↩️ **UNDO / RECOVERY**: restore that adapter's exact former 0/1/2 setting, not every network interface. [Adapter settings](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration) · [SetTcpipNetbios](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/settcpipnetbios-method-in-class-win32-networkadapterconfiguration).

<a id="s080"></a>

### S080 — Restrict only the removable-storage access actually prohibited

**APPLIES:** README explicitly restricts removable media; otherwise this is optional, not a universal server fix.

🟦 **CHECK**: Confirm the exact prohibited operation from the README and record the current policies below; retain required keyboard, VM and approved storage access.

🟨 **FIX**: `gpedit.msc` → **Computer Configuration → Administrative Templates → System → Removable Storage Access**:

| Requirement | Set to Enabled |
|---|---|
| Read-only removable disks | **Removable Disks: Deny write access** |
| No execution from removable disks | **Removable Disks: Deny execute access** |
| No removable-storage access at all | **All Removable Storage classes: Deny all access**, only when explicitly required and compatible |

A deny-all setting overrides narrower allowances. Do not apply unrelated **Device Installation Restrictions** that would disable keyboards, VM integration or an approved backup/evidence drive.

🟩 **VERIFY**: Refresh policy; use only approved benign media to test the exact denied operation and required permitted operation. Keyboard/VM input still works.

↩️ **UNDO / RECOVERY**: restore that one policy and retest. [Removable storage policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage).

<a id="s089"></a>

### S089 — Correct the service certificate and its private-key access

🟦 **CHECK**: `certlm.msc` → **Personal → Certificates**. Inspect subject/SAN hostname, issuer/trust, validity dates, Server Authentication purpose, thumbprint and private-key presence.

~~~powershell
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject,Issuer,Thumbprint,NotAfter,HasPrivateKey,EnhancedKeyUsageList
netsh.exe http show sslcert
~~~

HTTP.sys bindings do not inventory every RDP/LDAPS/application certificate. Use the actual service's binding and the certificate seen by its client.

🟨 **FIX**: Renew/import the approved certificate using its intended CA/enrollment process, then change only the required binding. For IIS: **site → Bindings → https → Edit → SSL certificate**; verify hostname/SNI/port remain correct.

For private-key ACLs: **certificate → All Tasks → Manage Private Keys** → retain SYSTEM, Administrators and the exact required service identity with appropriate access, normally **Read** for the service. Remove only an unapproved ordinary user's grant. If the key is missing, hardware-backed or has no Manage Private Keys option, use its provider/enrollment process rather than editing random files under Crypto.

🟩 **VERIFY**: A new HTTPS/RDP/LDAPS connection from an approved client sees the intended hostname, valid dates/trust chain and successful authentication/transaction. Do not click through a certificate error and count it fixed.

↩️ **UNDO / RECOVERY**: preserve the previously bound certificate until the replacement works; restore its exact binding if needed. Do not delete a trusted root, private key or in-use certificate just because its name is unfamiliar. [Certificate stores](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/certificate-stores) · [IIS SSL configuration](https://learn.microsoft.com/en-us/iis/manage/configuring-security/how-to-set-up-ssl-on-iis).

<a id="s090"></a>

### S090 — Disable a legacy TLS protocol only after client compatibility is known

**APPLIES:** Explicit protocol finding or spare time after required services work. Do not spend the final recovery window on an untested TLS migration.

🟦 **CHECK**:

~~~powershell
$CPSchannel = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
Get-ChildItem -LiteralPath $CPSchannel -Recurse -ErrorAction SilentlyContinue |
    ForEach-Object { Get-ItemProperty -LiteralPath $_.PSPath }
~~~

Missing keys mean **OS defaults**, not “disabled.” TLS 1.2 is supported throughout this guide's versions; TLS 1.3 begins with **Server 2022** and cannot be added to Server 2016/2019 through registry values. Inspect required IIS, FTPS, LDAPS, .NET and management clients before disabling their older protocol.

🟨 **FIX** — worked example: disable TLS 1.0 for incoming Schannel connections only, after proving required clients can use a newer protocol:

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

🟩 **VERIFY**: After restart, every required client completes its real TLS service transaction. When an approved protocol test tool is available, confirm the intended legacy handshake fails and the modern handshake succeeds. Without a protocol-specific test, record “configured; protocol rejection not independently tested.” Applications using their own TLS library may not follow Schannel.

↩️ **UNDO / RECOVERY**: Restore the exact old values, or remove only values you created when they were originally absent, then restart as required. Importing a .reg export does not remove new values that were absent from it. [Schannel registry behavior](https://learn.microsoft.com/en-us/windows-server/security/tls/tls-registry-settings) · [version support](https://learn.microsoft.com/en-us/windows/win32/secauthn/protocols-in-tls-ssl--schannel-ssp-).

<a id="finish"></a>

## 13 · Final verification and recovery — 3:30–4:00

Stop optional hardening at 3:30. This is the final check for the entire standalone image.

<a id="s092"></a>

### S092 — Final thirty minutes: fresh sessions, actual work and recovery

🟦 **CHECK**: **At 3:30, stop optional changes.** Finish current verification; list pending restarts and unresolved findings.

🟨 **FIX**: Complete only the needed restart/recovery work in the sequence below; do not start a new optional hardening pass.

🟩 **VERIFY**: Complete these tests with the real approved accounts and clients:

1. **Fresh approved administrator login:** confirm `SERVERNAME\username` is the approved local identity and elevation works. Keep the existing console session until this succeeds.
2. **Fresh approved ordinary-user test:** test that user's required share/application access without granting extra administrator privileges.
3. **Effective policy:** refresh the appropriate policies, inspect current results and recheck any setting previously reverting. Close/reopen user sessions after group changes; an old token is not proof.
4. **Required role transactions:** use the table below. A service being Running or a TCP port answering is insufficient.
5. **Restart only if required by completed updates/features/settings:** use **Start → Power → Restart** or `Restart-Computer` from the console after coordinating with teammates and saving work. Do this early enough in the reserve to allow boot and recovery. Do not kill an active update installation to meet the schedule.
6. **After restart:** repeat admin login, required transactions, antivirus/firewall status, update status and Scoring Report. Read any exact remaining penalty, change one relevant item and verify it.

| Role / requirement | Pass evidence |
|---|---|
| Standalone | Approved local admin elevates; approved local users access their required resources; no unauthorized admin |
| DNS / DHCP | Correct answers from the intended DNS server / a real approved client receives correct lease options |
| IIS / FTP | Correct client URL/content/authentication / real list/download/upload using required encryption |
| SMB | New approved read/write operation works; unauthorized access does not |
| RDP / WinRM | New authenticated connection from the permitted management client succeeds |
| Logging / antivirus / updates | Recent expected events, active approved protection, finished update status; pending work explicitly recorded |

↩️ **UNDO / RECOVERY**: If a regression appears: record the failed transaction and score change → identify the last relevant edit in your log → restore its exact original setting/object → retry the same client action → refresh score. Do not restore all policy, reset the firewall, change workgroup/domain membership or repeatedly reboot as a guess.

**Finish:** Save required answers/evidence and your change log; note final score, time, tested services and unresolved items. Use the image's official finish/submission procedure if it has one. A checkbox with no working verification remains unresolved.

### Fast problem lookup

| Symptom | Check first | Recovery that preserves useful work |
|---|---|---|
| `Get-LocalUser` is not recognized | 64-bit Windows PowerShell 5.1; correct role | Reopen the correct shell, or use Local Users and Groups. Do not treat missing tooling as an absent account. |
| Access is denied / System error 5 | Elevated shell and an approved admin | Reopen **Run as administrator**. Do not grant a random user admin rights to make a command pass. |
| A local username is not found | Name column versus Full Name; exact account scope | Copy the real name from the inventory. Use `SERVERNAME\username` for remote authentication. |
| New admin membership appears, but elevation fails | Old session token; deny rights; wrong credential scope | Use a new approved local session. Restore the last incorrect membership/right from the console if necessary. |
| Password reset succeeds, then a service/task fails | Its stored old password and Log On As/RunAs identity | Update only the required dependency with the approved new credential; test it. |
| Password change is rejected | Length/complexity/history/minimum age, required protected password | Follow the scenario and correct password choice. Do not disable all password rules. |
| Account is locked | Wrong/stale saved credentials and configured duration | Stop retries; wait or unlock from another approved admin. Fix the repeated bad credential source. |
| Security event query returns no events | Time window, actual new action, effective subcategory | Perform one approved fresh login and inspect its new event. Do not clear logs or enable all auditing. |
| Approved client loses access after policy changes | Last edited right, authentication/security option, firewall change | Undo that single recorded change, establish a new connection, and retest. |

### Verification basis

This guide's command syntax and policy behavior were reviewed against Microsoft documentation for Windows Server and Windows PowerShell 5.1. The group/account identifiers follow [Microsoft's SID reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers); policy exports follow [secedit export](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit-export). GUI labels can vary by language, build and installed management tools. Documentation review is not a scored Windows VM test; record what the actual image accepts and what its approved clients can still do.
