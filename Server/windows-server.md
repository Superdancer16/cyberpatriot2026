# Windows Server — beginner four-hour starting guide

**Start here, identify the server, then follow ONE role guide.** That guide sends you back to the shared checks below at the right time. Shared and role checks together form one four-hour session.

| Your server | Guide to keep open | Matching tracker |
|---|---|---|
| Workgroup / standalone | [Standalone Server](windows-server-standalone.md) | [Standalone tracker](Checklists/windows-server-standalone-checklist.md) |
| Joined to a domain, but not a domain controller | [Domain Member Server](windows-server-member.md) | [Member tracker](Checklists/windows-server-member-checklist.md) |
| Active Directory domain controller | [Domain Controller](windows-server-dc.md) | [DC tracker](Checklists/windows-server-dc-checklist.md) |

Use the [shared tracker](Checklists/windows-server-common-checklist.md) alongside your one role tracker. Check IDs are reference labels, not a requirement to perform every optional check. **The image README overrides example settings. Preserve stronger settings that already work.** Actual scoring varies; record observed points instead of assuming a check is worth points.

## Four-hour route

| Elapsed time | Do this | Stop rule |
|---|---|---|
| 0:00–0:10 | [S001–S005: requirements, server identification, console, backups, starting tests](#s001) | Know which accounts and services must survive. |
| 0:10–0:50 | Your role guide: users, administrators, privileged groups. Start [updates](#s031). | Finish confirmed unauthorized accounts and excess privileges first. |
| 0:50–1:30 | Your role guide: passwords, lockout, audit policy, user rights, security options; [UAC](#s021) | Verify effective policy and a fresh approved login. |
| 1:30–1:55 | [Prohibited software/media](#s059) and [antivirus](#s027) | Preserve required content; let updates/scans finish in the background. |
| 1:55–2:40 | Required role modules: [IIS/FTP](#s042), [DNS](#s047), [DHCP](#s050), [SMB](#s054); DC guide adds AD health | Do only installed/required roles and explicit findings. |
| 2:40–3:05 | [Firewall, RDP, WinRM](#s033) | Test a NEW remote connection after each change. |
| 3:05–3:30 | Targeted [services](#s037), [persistence](#s066), [logging](#s073) and remaining explicit findings | Spend at most five minutes investigating an unclear item, then record it and move on. |
| **3:30–4:00** | **[S092: fresh logins, actual role transactions, necessary restart, score and recovery](#s092)** | **Stop optional hardening. Leave time to recover points.** |

A DC needs its initial DNS/time/AD health check before account or GPO changes; its role guide places that check early. If a required service is already broken, fix that before optional settings. An absent, unneeded feature is **N/A**. An absent required feature is **unresolved**, not a completed check.

## How to use the commands

- **Desktop Experience:** Start → type **Windows PowerShell** → right-click → **Run as administrator**. Use built-in **64-bit Windows PowerShell 5.1**. Commands below use PowerShell even when they call `net.exe`, `reg.exe` or `sc.exe`.
- **Server Core:** use the VM console and Windows PowerShell; `sconfig` provides update and remote-access menus. Pick the labeled option shown on your version. Missing desktop snap-ins are normal. Use a supported command alternative or an already approved remote management console.
- Paste **one code block at a time**. A **CHECK** block reads settings; a **FIX** block changes them. GUI and command methods are alternatives. Use one.
- **Replace quoted placeholders** such as `'EXACT_SHARE'`, `'DOMAIN\ApprovedGroup'`, `'SERVER_FQDN'` and `'APPROVED_IP'` using the README and preceding inventory. Account names use **one backslash**; UNC paths begin with **two**: `\\server\share`.
- Keep the same elevated window open; variables such as `$CPBackup` are lost when you close it. After a restart, select the saved folder with `$CPBackup = Read-Host 'Full path to your original backup folder'`.
- If a command reports **Access denied**, a missing module/parameter or an unexpected object, stop that check. Verify elevation, server version, installed role and policy owner. Do not treat an error as success or install a role just to make an optional check run.
- Use **CHECK → FIX one item → VERIFY → refresh Scoring Report → record the change**. A port opening, command succeeding or checkbox changing is only part of verification; the required user must still complete the actual task.

### Where to change a policy

| Server / setting owner | Edit here | Prove the effective result |
|---|---|---|
| Standalone local security policy | `secpol.msc` → exact setting; Administrative Templates are in `gpedit.msc` | Reopen the setting and run its verification command. |
| Member / DC managed by a domain GPO | `gpmc.msc` → identify the **winning GPO** in Group Policy Results → inspect its links/security filtering → edit only the authorized setting | `gpupdate /target:computer /force`, fresh Group Policy Results, then actual behavior. |
| A domain machine with a genuinely unconfigured local setting | Local edit only after checking the role guide's GPO procedure | Confirm a later policy refresh does not reverse it. |

In the local editor, paths begin **Computer Configuration → Windows Settings**. In a domain GPO editor, insert **Policies** after **Computer Configuration**. Domain account policies and fine-grained password policies belong in the DC guide. A local `net accounts` change on a member does not set domain-user passwords. Do not unlink an entire GPO to fix one value.

## 1. Preparation — ten minutes

<a id="s001"></a>
### S001 — Read README and preserve needed evidence

**CHECK:** Open the image README and Scoring Report. Write down approved users/admins, protected passwords/accounts, required roles/sites/shares, approved client networks, banned applications/media and starting score/time. Read any forensic questions before altering their evidence; complete them using the separate forensics guide.

**DO:** Keep a short change log: `time | check ID | exact change | result | score change`. Preserve needed evidence before uninstalling software or deleting users, files, tasks or logs. Do not clear event logs.

**VERIFY:** You can name the admin you will keep, accounts you must not reset and services you must test. If the README gives no expected value, use this guide's labeled example only when compatible.

<a id="s002"></a>
### S002 — Identify version, installation type and server role

**CHECK — paste:**

~~~powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain,DomainRole
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName,InstallationType,CurrentBuild,UBR
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
~~~

| Result | Meaning / next step |
|---|---|
| ProductType **3**, DomainRole **2**, PartOfDomain **False** | [Standalone](windows-server-standalone.md) |
| ProductType **3**, DomainRole **3**, PartOfDomain **True** | [Domain Member](windows-server-member.md) |
| ProductType **2**, DomainRole **4 or 5** | [Domain Controller](windows-server-dc.md) |
| ProductType **1** or DomainRole **0/1** | Workstation: use the Windows client guide, not this server guide. |

**DO:** Record the displayed version and installation type. These procedures target Windows Server **2016, 2019, 2022 and 2025**; follow each version exception and inspect available parameters with `Get-Help COMMAND -Parameter PARAMETER`. GUI names differ slightly between releases. DomainRole 4/5 both mean DC here; they do not identify the current PDC emulator FSMO owner.

**VERIFY:** The chosen role, ProductType and domain membership agree. Do not join/unjoin a domain, promote/demote a DC or upgrade the OS to make the image match a guide.

<a id="s003"></a>
### S003 — Keep a working administrator and console

**CHECK:**

~~~powershell
whoami.exe
whoami.exe /groups
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
~~~

**Expected:** the last line is `True`; the account is an approved administrator. On Desktop Experience the title normally begins **Administrator**.

**DO:** Keep the VM console available and this elevated window open. Test another login using an **existing approved administrator** before changing credentials, admin membership, rights, RDP or firewall. On standalone/member, `.\username` selects a local account; `DOMAIN\username` selects a domain account. DCs use the domain guide, not local SAM commands. Do not create an unlisted “backup admin.”

**VERIFY / RECOVER:** A new session can authenticate and elevate. If it cannot, correct that problem using the still-open authorized session before continuing.

<a id="s004"></a>
### S004 — Save protected, non-overwriting backups

**DO — once, in the same elevated PowerShell window:**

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

**VERIFY:** INF and WFW files exist and have nonzero lengths. Do not put passwords, private keys or backups in a public share. A `gpresult` “no RSoP data” result is not proof that no domain policy applies; follow the member/DC policy procedure.

Before an individual edit, copy/export that exact file, registry key, ACL, task or GPO to a new file here. Record its original setting. Use the VM's supported snapshot function only if image rules allow it; a domain snapshot is not a routine AD recovery plan.

**UNDO:** Restore the **one changed value/object** first. These exports are references, not a reason to import all security policy or replace the whole firewall. Such an import can erase other successful fixes. A configuration export does not back up user data or Active Directory.

<a id="s005"></a>
### S005 — Record required roles and working client tests

**CHECK:**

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

**DO:** Match installed roles to the README. Record actual server hostname, domain, IPs, client subnets, URLs, share names and test account names. Keep existing network configuration unless a specific value is wrong.

| Required role | Real test to record now and repeat later |
|---|---|
| AD DS | Approved domain login; DC DNS/service/replication checks in the DC guide |
| DNS | Query a required internal name and an allowed external name through this DNS server |
| DHCP | An approved test client receives its expected subnet, router and DNS options |
| IIS / FTP | Open the expected page / authenticate and list or transfer a permitted test file |
| SMB | Approved ordinary user reads and, when allowed, writes to the named share |
| RDP / WinRM | Fresh authenticated session from an approved management computer |

## 2. UAC, antivirus and updates

<a id="s021"></a>
### S021 — Enable UAC and secure elevation

**CHECK:** `secpol.msc` → **Local Policies → Security Options**; on a managed machine use its winning GPO. Read current values:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA,ConsentPromptBehaviorAdmin,ConsentPromptBehaviorUser,
        PromptOnSecureDesktop,EnableUIADesktopToggle,FilterAdministratorToken
~~~

**FIX — compatible example when the README is silent:**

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

Record/export the original key before the command alternative. Do not run its standard-user line if retaining an existing deny policy. The built-in RID-500 Administrator has a separate Admin Approval Mode policy; use the role guide's account instructions before changing that account's behavior.

**VERIFY:** Requery values and start a new elevated PowerShell from a fresh approved admin sign-in. EnableLUA changes need a restart; mark that pending instead of claiming immediate completion. **UNDO:** restore the original individual value through the same owner; retest elevation. [Microsoft UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration).

<a id="s027"></a>
### S027 — Confirm the intended antivirus is active

**CHECK:** Desktop → **Windows Security → Virus & threat protection** if present. Core or no UI:

~~~powershell
Get-Command Get-MpComputerStatus -ErrorAction SilentlyContinue
Get-MpComputerStatus |
    Select-Object AMRunningMode,AMServiceEnabled,AntivirusEnabled,
        RealTimeProtectionEnabled,IsTamperProtected,AntivirusSignatureLastUpdated
Get-Service WinDefend -ErrorAction SilentlyContinue
Get-WindowsFeature '*Defender*'
~~~

**Expected:** the README-approved antivirus provides active protection. For active Defender, AntivirusEnabled and RealTimeProtectionEnabled should be `True`; AMRunningMode should indicate its intended active mode. Approved third-party antivirus can legitimately change Defender's role. A missing property on an older platform is not the same as `False`.

**FIX:** If Defender is the intended installed provider, correct a disabling policy in its winning GPO (**Windows Components → Microsoft Defender Antivirus**, called **Windows Defender Antivirus** on older templates): **Turn off Microsoft Defender Antivirus = Disabled**. Refresh policy and check status. If a required Defender feature was removed, use **Server Manager → Add Roles and Features → Features → Windows Defender Antivirus** only for the exact required feature/version and trusted source. Record any restart request.

Do not bypass tamper protection, change protected service registry permissions, remove approved competing antivirus or force passive-mode changes to make a status field green. Diagnose the displayed policy/provider instead.

**VERIFY / UNDO:** Confirm active protection in the approved product and required server transactions still work. Restore only the changed policy/feature if it caused a regression. [Defender on Windows Server](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure).

<a id="s028"></a>
### S028 — Enable Defender real-time, cloud and unwanted-app protection

**CHECK — only when Defender is the intended active provider:**

~~~powershell
Get-MpPreference |
    Select-Object DisableRealtimeMonitoring,DisableBehaviorMonitoring,
        MAPSReporting,SubmitSamplesConsent,PUAProtection
~~~

**FIX:** **Windows Security → Virus & threat protection → Manage settings**: Real-time protection **On**, Cloud-delivered protection **On**, Automatic sample submission **On** when permitted. For locally managed settings:

~~~powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -DisableBehaviorMonitoring $false
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
~~~

Cloud/sample settings require the image's allowed connectivity and data policy. If the installed platform lacks a parameter, do not substitute a registry hack. Under a domain GPO, edit matching **Real-time Protection**, **MAPS**, and **Configure detection for potentially unwanted applications** policies instead.

**VERIFY:** Re-run Get-MpPreference and S027; disabled flags should be `False`, intended protections enabled. An accepted command alone does not overcome policy/tamper restrictions. **UNDO:** restore only the recorded changed preference if a required workload fails, then investigate its exact detection rather than excluding a whole drive. [Set-MpPreference reference](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference).

<a id="s029"></a>
### S029 — Remove an unauthorized Defender exclusion

**CHECK:**

~~~powershell
Get-MpPreference |
    Format-List ExclusionPath,ExclusionProcess,ExclusionExtension,ExclusionIpAddress
~~~

**Look for:** unapproved whole-drive exclusions, user Downloads/Temp folders, an entire script/file extension or unknown executable. Confirm each against the README and required app's documented exclusions; server roles can have automatic exclusions.

**FIX:** **Windows Security → Manage settings → Exclusions → Add or remove exclusions** → select the **one confirmed unwanted entry** → Remove. Command alternative, choosing only the matching type:

~~~powershell
Remove-MpPreference -ExclusionPath 'EXACT_UNAUTHORIZED_PATH'
~~~

For a process or extension use `-ExclusionProcess` or `-ExclusionExtension` with the exact displayed value instead. If domain policy owns it, remove that one value from the owning GPO. Do not replace all exclusion lists.

**VERIFY:** The exact entry is gone after policy refresh; the required workload still functions. **UNDO:** `Add-MpPreference` with the original type/value restores a mistakenly removed legitimate exception. [Server exclusions](https://learn.microsoft.com/en-us/defender-endpoint/configure-server-exclusions-microsoft-defender-antivirus).

<a id="s030"></a>
### S030 — Update definitions and finish a quick scan

**FIX — after preserving evidence:**

~~~powershell
Update-MpSignature
Start-MpScan -ScanType QuickScan -AsJob
~~~

Keep working on another low-risk check while the scan runs. A running job is not a finished scan. GUI alternative: **Windows Security → Protection updates → Check for updates**, then **Quick scan**.

**VERIFY:**

~~~powershell
Get-MpComputerStatus |
    Select-Object AntivirusSignatureLastUpdated,QuickScanStartTime,QuickScanEndTime
Get-MpThreatDetection |
    Select-Object InitialDetectionTime,ThreatID,ActionSuccess,Resources
Get-Job
~~~

Check scan end time and **Protection history** / **Microsoft-Windows-Windows Defender/Operational** log. Resolve failed detections through the approved antivirus interface after evidence review. Do not spend the remaining window waiting for an unnecessary full-disk scan. **RECOVER:** if a required file was quarantined, validate it with the README/vendor before restoring that exact item; do not turn off protection globally. [Start-MpScan](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan).

<a id="s031"></a>
### S031 — Start trusted Windows security updates early

**CHECK / FIX:** Desktop → **Settings → Update & Security → Windows Update** (or **Settings → Windows Update**) → **Check for updates** → install applicable security/cumulative updates through the configured authorized source. Core: run `sconfig` → **Download and Install Updates** → choose appropriate quality updates. Record “restart required.”

Do not switch away from a required WSUS server, install a new Windows release, download a random update script, or reboot while a teammate is changing accounts/roles. If a scan fails, record the exact error, then check [DNS](#s047), [hosts](#s071), clock, disk space and the configured update source.

**VERIFY:** Update interface/history shows the selected update installed successfully, a fresh check completes, and any required restart is handled at [S092](#s092). `Get-HotFix` is a useful inventory, but its count does not prove every applicable update is installed. **RECOVER:** use the specific update's supported uninstall/recovery procedure only if a confirmed regression requires it; avoid broad rollback of successful fixes. [SConfig](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig).

<a id="s032"></a>
### S032 — Keep automatic updates configured

**CHECK:** In the appropriate local/domain GPO, **Computer Configuration → Administrative Templates → Windows Components → Windows Update**. Newer templates place **Configure Automatic Updates** under **Manage end user experience**. Inspect:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
~~~

**FIX — if the README has no schedule and no working managed schedule already exists:** **Configure Automatic Updates = Enabled → 4 - Auto download and schedule the install → Every day → 03:00**. Keep intended WSUS/intranet update URL. Where available, **No auto-restart with logged on users for scheduled automatic updates installations = Enabled**. Do not weaken an existing enforced deadline or assume this option cancels every restart policy.

**VERIFY:** Refresh computer policy, reopen Group Policy Results and check Windows Update for intended management source/schedule. A local registry value can be overridden. **UNDO:** restore the one prior policy choice and schedule. [Windows Server update policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/4-configure-group-policy-settings-for-automatic-updates).

## 3. Firewall and remote access

<a id="s033"></a>
### S033 — Enable all firewall profiles without losing required traffic

**CHECK — from the VM console:**

~~~powershell
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,AllowInboundRules,AllowLocalFirewallRules
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
    Select-Object Name,DisplayName,Action,Profile
~~~

**Expected:** Domain, Private and Public firewall profiles are **On**. Inbound defaults to **Block** with scoped allows for required services. Keep a working stricter outbound policy; **Allow outbound** is only the usual example when no stricter requirement exists. A domain machine unexpectedly using Public needs its DNS/domain connectivity fixed, not its network forcibly relabeled.

**FIX — GUI:** `wf.msc` → right-click **Windows Defender Firewall with Advanced Security** → **Properties** → each profile tab → **Firewall state: On**, **Inbound connections: Block (default)**. Do **not** choose **Block all connections**, which also blocks allowed services. Confirm the active profile contains required management/service allows before applying.

**Command alternative for locally owned profiles:**

~~~powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
~~~

If **AllowInboundRules = False**, a “block all” override can still suppress required allows even when DefaultInboundAction is Block. In the actual owner, change the affected profile to **Block (default)** instead of **Block all connections**; for a locally owned profile, use `Set-NetFirewallProfile -Profile 'ACTUAL_PROFILE' -AllowInboundRules True` after confirming its required rules. Replace ACTUAL_PROFILE with Domain, Private or Public from the inventory.

If **AllowLocalFirewallRules = False**, domain policy is excluding local rules. Put the required allow in the authorized owning GPO; do not enable local merging as a shortcut.

If a required allow rule is absent, `wf.msc` → **Inbound Rules → New Rule → Custom** → select exact program/service → exact protocol/port → **Scope: approved client IPs/subnets** → **Allow the connection** → actual required profiles → descriptive name. Select **Predefined** instead when the installed server role provides its own appropriate rules. AD requires multiple service ports; retain its role rules and use the DC guide instead of allowing only DNS/LDAP.

**VERIFY:** Requery **ActiveStore**. Open new authorized RDP/WinRM sessions and test every required service from its client. An existing connected session can conceal a new-connection failure.

**UNDO:** From the console, restore the one profile value or allow rule you just changed. Do not reset the whole firewall or disable every profile. [Firewall configuration](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure) · [profile command](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile).

<a id="s034"></a>
### S034 — Remove one unauthorized firewall exposure

**CHECK:** In `wf.msc` → **Inbound Rules**, examine enabled **Allow** rules with all programs, all ports, all remote addresses or an unexpected program. “Any” alone is not proof of a bad rule; required domain services may need broad port ranges.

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

**FIX:** If the entire rule is confirmed unauthorized and locally owned:

~~~powershell
Disable-NetFirewallRule -Name $CPRuleName
~~~

If a required service merely has excessive scope, edit **that rule → Properties → Scope → Remote IP address → These IP addresses** and add all approved IPv4/IPv6 client addresses/subnets before removing **Any**. Do not change `LocalAddress` when you mean client addresses. For a GroupPolicy source, edit that exact rule in the identified winning GPO; a local disabled copy cannot cancel a domain allow.

**VERIFY:** Repeat the ActiveStore/filter queries; test an allowed client and, if available, a known unapproved source. Required traffic works and the unwanted exposure is gone. **UNDO:** `Enable-NetFirewallRule -Name $CPRuleName` for the locally disabled rule, or restore the original scope in its actual owner. [Rule source/effective policy](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule).

<a id="s035"></a>
### S035 — Set RDP access and require NLA when RDP is needed

**CHECK:**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
    Select-Object UserAuthentication,SecurityLayer,PortNumber
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -ErrorAction SilentlyContinue
~~~

**FIX — Desktop:** `SystemPropertiesRemote.exe` → **Remote**.

| README requirement | Select |
|---|---|
| RDP required | **Allow remote connections to this computer**, and **Allow connections only from computers running Remote Desktop with Network Level Authentication** |
| RDP explicitly unnecessary/prohibited and console works | **Don't allow remote connections to this computer** |

For required RDP, **Select Users** → remove only unapproved members; add only the exact approved RDP user/group. Administrators can already have access through their rights. Use the role guide's group and **Allow/Deny log on through Remote Desktop Services** checks; a Deny right wins over Allow. On a DC, do not grant ordinary domain users access merely to test RDP.

**Locally owned Core alternative — required RDP only:**

~~~powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication -Value 1
~~~

If prohibited instead, set only `fDenyTSConnections` to `1` from the console. Domain GPO equivalents are under **Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections / Security**: **Allow users to connect remotely by using Remote Desktop Services** and **Require user authentication for remote connections by using Network Level Authentication**. Preserve required certificates and compatible TLS settings.

**VERIFY:** Apply policy, inspect the effective settings and [firewall scope](#s034), then use `mstsc.exe` from the approved client for a **new actual login**. Required account succeeds; unauthorized account is denied without repeated bad-password attempts. **UNDO:** restore the single setting/membership/rule from the console. Never change RDP while it is your only working management path. [Remote Desktop access](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access).

<a id="s036"></a>
### S036 — Secure WinRM without breaking required management

**CHECK — WinRM is used by PowerShell remoting and server-management tools:**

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

**FIX — when locally managed and no required exception:**

~~~powershell
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $false
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $false
~~~

In a GPO, use **Windows Components → Windows Remote Management (WinRM) → WinRM Service** → **Allow unencrypted traffic = Disabled**, **Allow Basic authentication = Disabled**. Scope the actual WinRM firewall rules to approved management clients using S034. Do not change `TrustedHosts` to `*` or turn off authentication to solve a connection problem. Retain a required HTTPS listener/certificate.

For a workgroup, preserve the documented HTTPS or exact TrustedHosts configuration of the approved **client**. An empty TrustedHosts list is normal for domain Kerberos use. If WinRM is explicitly prohibited, confirm Server Manager/automation does not require it; then from the console stop **Windows Remote Management** in `services.msc`, set Startup type **Disabled**, and disable only its identified local inbound rules.

**VERIFY — domain example from the approved management client, using the actual FQDN:**

~~~powershell
$CPSession = New-PSSession -ComputerName 'SERVER_FQDN' -Credential (Get-Credential) -ErrorAction Stop
Invoke-Command -Session $CPSession -ScriptBlock { hostname.exe; whoami.exe }
Remove-PSSession $CPSession
~~~

For an existing HTTPS workgroup endpoint, add `-UseSSL` to New-PSSession and use its certificate-matching hostname. Do not bypass certificate validation. `Test-WSMan` alone only proves a service responds. **UNDO:** restore the precise previous authentication value, service startup mode or firewall rule and repeat the actual session. [WinRM security](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/winrm-security) · [WinRM settings](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management).

## 4. Services and installed features

<a id="s037"></a>
### S037 — Identify a service before changing it

**CHECK:** `services.msc` → double-click the service → record **Service name**, executable, Startup type, Log On account and Dependencies. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact service Name to inspect'
Get-CimInstance Win32_Service |
    Where-Object Name -eq $CPServiceName |
    Format-List Name,DisplayName,State,StartMode,StartName,PathName
Get-Service -Name $CPServiceName -RequiredServices
Get-Service -Name $CPServiceName -DependentServices
sc.exe qc $CPServiceName
~~~

**DECIDE:** Keep services needed by the README and dependencies. Examples include RPC, EventLog, BFE/MpsSvc, approved antivirus, scoring, DNS/DHCP, LanmanServer, WinRM and AD DS/KDC/Netlogon/DFSR/W32Time where applicable. A stopped trigger-start service is not automatically broken. “Manual” is not automatically insecure.

**VERIFY:** You know the exact service, why it is required or prohibited, and what stopping it would affect. This check changes nothing. Use S038 for a confirmed unauthorized service or S068 for a binary/permission problem.

<a id="s038"></a>
### S038 — Stop and disable one confirmed unauthorized service

**CHECK:** Complete S037 and preserve evidence. Record original Startup type, including **Automatic (Delayed Start)** if shown. Do not stop a dependency of a required service.

**FIX — GUI:** `services.msc` → exact service → **Stop** → confirm **Stopped** → Startup type **Disabled** → Apply. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact confirmed unauthorized service Name'
Get-Service -Name $CPServiceName -ErrorAction Stop
Stop-Service -Name $CPServiceName -ErrorAction Stop
Set-Service -Name $CPServiceName -StartupType Disabled -ErrorAction Stop
~~~

If stopping fails because of dependencies or protection, stop this check and investigate; do not add `-Force` blindly. Removing its owning prohibited application through its uninstaller is preferable to deleting service registry keys.

**VERIFY:** `Get-Service -Name $CPServiceName` reports Stopped; `sc.exe qc $CPServiceName` reports DISABLED; required transactions still work. **UNDO:** set the exact original Startup type in Services, then Start only if it was previously running. Restore delayed-start behavior when applicable.

<a id="s039"></a>
### S039 — Decide whether printing is needed; protect driver installation

**CHECK:**

~~~powershell
Get-Service Spooler -ErrorAction SilentlyContinue
Get-WindowsFeature '*Print*'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint' -ErrorAction SilentlyContinue
~~~

**FIX — choose one branch:**

| Printing requirement | Exact action |
|---|---|
| No required printing, print-to-PDF or application dependency | Services → **Print Spooler → Stop → Startup type: Disabled**. Core: `Stop-Service Spooler -ErrorAction Stop`, then `Set-Service Spooler -StartupType Disabled`. |
| Printing required | Keep Spooler and required queues; install applicable security updates and apply the driver policies below. |

For required printing, in the winning GPO → **Computer Configuration → Administrative Templates → Printers**:

- **Limits print driver installation to Administrators = Enabled**, where the installed template exposes it.
- **Point and Print Restrictions = Enabled**; **When installing drivers for a new connection** and **When updating drivers for an existing connection** = **Show warning and elevation prompt**. If restricting servers, enter every approved print-server FQDN.

Expected explicit registry values are `RestrictDriverInstallationToAdministrators=1`, `NoWarningNoElevationOnInstall=0`, `UpdatePromptSettings=0`. Missing values on an appropriately patched server can already use secure defaults; do not set them to zero indiscriminately.

**VERIFY:** Unneeded Spooler is stopped/disabled, or required printing succeeds and a standard user cannot silently install an arbitrary driver. **UNDO:** restore exact previous service/policy values if a required printing dependency was overlooked. [Microsoft driver policy and defaults](https://support.microsoft.com/en-us/servicing/os/windows/2021/08/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481).

<a id="s040"></a>
### S040 — Match installed roles/features to the README

**CHECK:**

~~~powershell
Get-WindowsFeature | Where-Object Installed |
    Format-Table Name,DisplayName,InstallState -AutoSize
~~~

Desktop: **Server Manager → Manage → Remove Roles and Features** lets you inspect the same roles; cancel without removing anything until you have chosen an exact prohibited item.

**DECIDE:** Retain required role services, .NET/IIS dependencies, management tools, Hyper-V integration, AD components and scoring dependencies. An installed DNS role is not proof that the server is a DC; an installed RSAT tool is not a running server role. IIS/FTP, DNS, DHCP and SMB checks below apply to their actual workloads.

**VERIFY:** The required/prohibited list names exact feature IDs. Missing required roles are unresolved; do not label them N/A. Use S041/S088 only for a confirmed removable feature.

<a id="s041"></a>
### S041 — Remove only a prohibited feature after a preview

**CHECK:** Record the installed feature and dependencies, application data, configuration and any required installation source for recovery. Do not use this to remove AD DS/promote/demote a DC.

**FIX — preview first:**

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

**VERIFY:** The selected feature is absent, remaining required roles pass their real tests, and any **RestartNeeded** is recorded. **UNDO:** reinstall only the exact removed feature with its trusted source and restore its saved configuration; feature reinstallation alone does not restore lost application data. [Feature removal](https://learn.microsoft.com/en-us/powershell/module/servermanager/uninstall-windowsfeature).

## 5. Required IIS / FTP role

**Run only for an installed, required web/FTP workload.** Desktop: **Server Manager → Tools → Internet Information Services (IIS) Manager** (`inetmgr`). For Core, use its existing approved remote IIS management connection or the commands shown. Do not install IIS/FTP merely to complete these checks.

<a id="s042"></a>
### S042 — Keep the right website, binding and authentication

**CHECK / BACK UP:**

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

**FIX — change only a known wrong value:**

1. **Site → Bindings → select the wrong binding → Edit**. Enter the README hostname/IP/port. Preserve an intentional **All Unassigned** binding or host header if required. Match HTTPS certificate to the actual service name; use [S089](#s089).
2. **Site → Authentication**: public content may require **Anonymous Authentication = Enabled**. An internal Windows-authenticated site may require **Windows Authentication = Enabled** and Anonymous **Disabled**. Select the actual required model; do not turn authentication off indiscriminately.
3. For a confirmed unauthorized extra site, **Manage Website → Stop** first. Preserve its configuration/content until evidence review and dependency checks are complete.

**VERIFY:** From the required client, browse the **actual hostname/URL**, then authenticate and use the required page or app function. A localhost page or HTTP 200 from a default site does not prove the correct binding works. Command alternative for a simple public page:

~~~powershell
Invoke-WebRequest -Uri 'REQUIRED_FULL_URL' -UseBasicParsing |
    Select-Object StatusCode,StatusDescription
~~~

Do not disable certificate validation to pass the test. **UNDO:** restore the changed binding/authentication setting or restart the mistakenly stopped site. Use the AppCmd backup only if narrow recovery fails and you have accounted for all later IIS edits. [AppCmd configuration and backups](https://learn.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe).

<a id="s043"></a>
### S043 — Disable unwanted directory listings and WebDAV

**CHECK:** Select the exact required site/application → **Directory Browsing**. Expected **Disabled** unless the README explicitly needs listings. **WebDAV Authoring Rules** should be disabled/absent unless WebDAV is required.

**FIX — GUI:** **Directory Browsing → Disable**. If WebDAV is installed but unneeded for that site: **WebDAV Authoring Rules → Disable WebDAV**. For a required WebDAV workload, retain it and restrict its authoring rules to approved users and required Read/Write access.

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

**VERIFY:** Test a known directory without a default document: it must not list files. A normal index page still loading does not test listing. Check child applications/directories for explicit overrides and verify required uploads/WebDAV clients if applicable.

**UNDO:** restore the one original setting at the same site/application scope. A configuration-lock error means the parent owns the setting; inspect that owner instead of unlocking every section. [Directory browsing](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/directorybrowse) · [WebDAV commands](https://learn.microsoft.com/en-us/iis/publish/using-webdav/how-to-configure-webdav-settings-using-appcmd).

<a id="s044"></a>
### S044 — Set a suitable app-pool identity and folder permissions

**CHECK:** IIS Manager → **Application Pools → exact pool → Advanced Settings → Process Model → Identity**. Expected a documented service identity, commonly **ApplicationPoolIdentity**; an ordinary web application should not run as a domain administrator. Record existing identity and dependencies first.

**FIX — only if the app does not require its existing custom identity:**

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

**VERIFY:** Recycle only the changed pool if needed, then test the actual application, authenticated features and permitted upload. Check the denied user cannot modify code. A site displaying 500/503 is a failure even if its ACL looks “secure.”

**UNDO:** restore the exact former identity and changed ACE; do not reset a service password or all folder permissions. [IIS identities and access](https://learn.microsoft.com/en-us/troubleshoot/iis/understanding-identities).

<a id="s045"></a>
### S045 — Enable useful IIS logs and inspect web content

**CHECK / FIX — logging:** IIS Manager → exact site → **Logging** → Format **W3C** → choose a protected existing log directory → **Select Fields**. Keep **Date, Time, Client IP, User Name, Method, URI Stem, URI Query, HTTP Status, HTTP Substatus, Win32 Status, User Agent, Time Taken** where available → Apply. Enable logging in the Actions pane if disabled. Do not store logs in a publicly served folder.

**CHECK — content:** Use the physical paths from S042, including virtual directories and upload folders:

~~~powershell
Get-ChildItem -LiteralPath 'EXACT_PHYSICAL_WEB_FOLDER' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 50 FullName,Length,LastWriteTime
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
Get-Content -LiteralPath 'EXACT_TEXT_SCRIPT_TO_INSPECT' -TotalCount 100
~~~

**Look for:** a file not belonging to the required site that provides command execution, accepts commands through request parameters, launches shells or downloads another program. ASPX/PHP/JS extensions, recent dates and unsigned code alone do not establish malware.

**FIX:** After evidence review, stop the exact confirmed unauthorized site's exposure or preserve the **one confirmed malicious file** at a new path in the protected backup/evidence folder, verify its hash and destination ACL, then delete its original web-served copy. Do not execute it. A move on the same NTFS volume can retain the old file ACL, so the destination folder alone does not prove the file is protected. Example for a required evidence copy:

~~~powershell
$CPWebEvidenceSource = Read-Host 'Exact confirmed malicious file path'
$CPWebEvidenceCopy = Join-Path $CPBackup ('web-evidence-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.bin')
Copy-Item -LiteralPath $CPWebEvidenceSource -Destination $CPWebEvidenceCopy -ErrorAction Stop
Get-FileHash -LiteralPath $CPWebEvidenceSource,$CPWebEvidenceCopy -Algorithm SHA256
icacls.exe $CPWebEvidenceCopy
~~~

Confirm matching hashes and no unapproved file access before `Remove-Item -LiteralPath $CPWebEvidenceSource -Confirm`. If the finding requires removal from the image, follow that requirement after recording permitted evidence; retaining a copy may not satisfy removal scoring. Merely renaming it in the web root leaves it exposed. [Copy/move ACL behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/permissions-on-copying-moving-files).

**VERIFY:** Make a harmless client request and confirm a new matching entry in the site's configured log after its buffer flushes. Required site content works and the malicious URL no longer serves executable content. **UNDO:** restore only a mistakenly moved legitimate file with its original ACL; do not restore confirmed malware. [IIS log fields](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/logfile).

<a id="s046"></a>
### S046 — Secure required FTP and test its data connection

**CHECK:** IIS Manager → **Sites → exact FTP site**. Record **Bindings**, physical path, FTP Authentication, FTP Authorization Rules, FTP SSL Settings, FTP User Isolation and FTP Firewall Support.

**FIX — choose settings to match the actual service:**

| Page | Exact setting / decision |
|---|---|
| FTP Authentication | **Anonymous Authentication: Disabled** unless explicitly required; **Basic Authentication: Enabled** only for required authenticated access with the intended transport protection. |
| FTP Authorization Rules | Add **Specified users / roles or user groups** named in README; grant **Read**, plus **Write** only when needed. Remove the exact unauthorized **All Users**, anonymous or extra-user rule after approved access exists. |
| FTP SSL Settings | Select the valid service certificate. If encrypted FTP is required and clients support it, choose **Require SSL** for both control and data. **Allow SSL** still permits unencrypted connections. |
| FTP User Isolation | Preserve the required isolation model and user folder structure. Do not select a new mode without matching its directories. |
| Server-level FTP Firewall Support | Keep/set the approved **Data Channel Port Range**; site-level external address must match the required NAT setup, if any. Scope inbound TCP 21 and that exact passive range to approved clients. |

IIS FTP is **FTP/FTPS**, not SFTP. Do not replace the required protocol with another one. Changing the passive range can require restarting **Microsoft FTP Service**, which interrupts transfers; record settings and schedule that brief interruption.

**VERIFY:** Use the approved client and actual credentials to connect, list a directory and download a permitted file. If Write is required, upload and delete only your small test file. This tests the passive data channel; a successful TCP-21 connection alone does not. Verify anonymous/unapproved access is rejected and, when required, the client confirms encrypted control **and data**.

**UNDO:** restore the changed auth rule, certificate, range or isolation setting and repeat the same transaction. [FTP SSL controls](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/ftpserver/security/ssl) · [passive port range](https://learn.microsoft.com/en-us/iis/configuration/system.ftpserver/firewallsupport).

## 6. Required DNS / DHCP roles

<a id="s047"></a>
### S047 — Correct DNS records/forwarders without breaking AD DNS

**CHECK — only when the DNS Server role is installed:**

~~~powershell
Get-Service DNS
Get-DnsServerZone |
    Format-Table ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Get-DnsServerForwarder
Get-DnsClientServerAddress
~~~

**Expected:** required zones and records exist; approved forwarding servers are correct. A member/DC's network adapter normally queries the image's **internal AD DNS**, not a public resolver substituted to fix Internet access. A public authoritative DNS server and an internal AD DNS server have different recursion needs.

**FIX — GUI:** `dnsmgmt.msc` → server → **Properties → Forwarders → Edit**. Add the approved forwarder before removing an unauthorized entry. If a specific host record is wrong, **Forward Lookup Zones → exact zone → exact record → Properties** and correct the README-provided IP. Preserve SOA, NS, `_msdcs` and required SRV records; do not delete a zone.

**Command alternative for one known forwarder change:**

~~~powershell
Add-DnsServerForwarder -IPAddress 'APPROVED_FORWARDER_IP'
Remove-DnsServerForwarder -IPAddress 'CONFIRMED_UNAUTHORIZED_FORWARDER_IP'
~~~

These are two separate decisions; run only the needed line. Do not add an arbitrary public resolver or disable recursion on a DC/internal resolver that needs it.

**VERIFY — from an approved client:** replace each name/IP with real values.

~~~powershell
Resolve-DnsName -Name 'REQUIRED_INTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
Resolve-DnsName -Name 'ALLOWED_EXTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
~~~

Compare returned addresses to the expected ones. On AD, also perform the DC guide's SRV/domain login checks. **UNDO:** restore the exact old record/forwarder if mistaken. [DNS server management](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones).

<a id="s048"></a>
### S048 — Restrict conventional DNS zone transfers

**CHECK:** `dnsmgmt.msc` → **Forward Lookup Zones / Reverse Lookup Zones → exact primary zone → Properties → Zone Transfers**. Repeat for each applicable primary zone in both branches. Note whether the README names any secondary DNS servers.

**FIX:**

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

**VERIFY:** The zone transfer setting matches the selected branch; required secondary servers still update their zone and answer required names. Normal Resolve-DnsName success alone does not prove a transfer restriction. **UNDO:** restore prior permitted secondary IPs and transfer mode. [Transfer modes](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone).

<a id="s049"></a>
### S049 — Set the correct dynamic-update mode for this zone type

**CHECK:** `Get-DnsServerZone` → note **IsDsIntegrated** and **DynamicUpdate**, or DNS Manager → zone Properties → General.

| Zone type / requirement | Correct action |
|---|---|
| AD-integrated zone requiring domain registration | **Dynamic updates: Secure only** |
| Static zone with no required dynamic registration | **None**, when compatible with its documented clients |
| File-backed primary zone, including a workgroup server | **Secure only is unavailable.** Preserve required updates or choose None if clients do not need them. Do not join/promote the server to manufacture this option. |

**FIX — for an AD-integrated primary zone only:**

~~~powershell
$CPZone = Read-Host 'Exact AD-integrated primary zone name'
Get-DnsServerZone -Name $CPZone |
    Format-List ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Set-DnsServerPrimaryZone -Name $CPZone -DynamicUpdate Secure
Get-DnsServerZone -Name $CPZone | Select-Object ZoneName,DynamicUpdate
~~~

**VERIFY:** An approved domain client can still register its intended record and resolve required names. If DHCP registers records, preserve its authorized DNS-update identity and test a real DHCP client renewal. **UNDO:** restore the original mode only when a required, documented client dependency was missed; investigate DNS registration permissions before weakening an AD zone. [Secure dynamic-update prerequisites](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone) · [dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update).

<a id="s050"></a>
### S050 — Correct DHCP scope options and preserve reservations

**CHECK — only for the installed, required DHCP Server role:**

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

**FIX:** Change only a wrong option at the level that actually supplies it. Server-wide options, scope policies and reservation options can affect/override what a client receives. Do not replace the scope, erase reservations, activate an unapproved second DHCP server or shrink a live range.

**Command alternative — example for scope DNS only:**

~~~powershell
Set-DhcpServerv4OptionValue -ScopeId $CPScope -DnsServer 'APPROVED_DNS_IP_1','APPROVED_DNS_IP_2'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
~~~

Use only the real approved addresses; remove the second argument if there is only one. For the individual gateway/suffix use `-Router` or `-DnsDomain` with its exact README value instead. Save original values before changing.

**VERIFY:** On a **separate approved test client**, run `ipconfig.exe /renew`, then `ipconfig.exe /all`. Verify DHCP server, subnet, router, DNS servers and suffix, then test name resolution/network access. Do not release the server's address or disconnect your only management client to perform this test.

**UNDO:** restore only the changed option at its original scope, then renew that test client again. [DHCP options](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optionvalue) · [effective option levels](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue).

<a id="s051"></a>
### S051 — Check DHCP authorization only in an AD environment

**APPLIES:** Domain-based DHCP deployment. **Workgroup DHCP: mark AD authorization N/A** and use S050/service/client tests; do not try to add it to AD.

**CHECK:**

~~~powershell
Get-DhcpServerInDC | Format-Table DnsName,IPAddress
Get-Service DHCPServer
~~~

Authorization entries can cover the forest; other legitimate DHCP servers need not be this image's server. Match entries against the authorized environment, not just whether you recognize the name.

**FIX:** DHCP console → right-click the **exact required server → Authorize**, using authorized directory permissions. Command alternative:

~~~powershell
Add-DhcpServerInDC -DnsName 'APPROVED_SERVER_FQDN' -IPAddress 'APPROVED_SERVER_IP'
~~~

To remove an **explicitly confirmed rogue authorization**, first record both its DNS name and IP, then:

~~~powershell
Remove-DhcpServerInDC -DnsName 'CONFIRMED_ROGUE_FQDN' -IPAddress 'CONFIRMED_ROGUE_IP'
~~~

Do not remove all other entries. An authorization removal does not by itself stop every non-Windows/rogue DHCP service.

**VERIFY:** Refresh authorization and DHCP console status, then obtain a valid lease/options from the approved server using S050. An entry in Get-DhcpServerInDC alone is insufficient. **UNDO:** use Add-DhcpServerInDC with the exact saved pair for a mistakenly removed legitimate authorization. [DHCP installation/authorization](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

## 7. Required SMB / file sharing

<a id="s054"></a>
### S054 — Keep required shares and reject unintended guest access

**CHECK:**

~~~powershell
Get-SmbShare | Format-Table Name,Path,Description,Special
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol,EnableSMB2Protocol,RequireSecuritySignature
Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,RequireSecuritySignature
~~~

**Expected:** keep required data shares and system shares **ADMIN$, C$, IPC$**, plus **SYSVOL/NETLOGON** on a DC. A dollar suffix makes a share hidden, not automatically malicious. SMB2/3 stay enabled. Use the role guide to disable the actual RID-501 Guest account and configure local-account sharing/security options when appropriate.

**FIX — unauthorized data share only:** `fsmgmt.msc` → **Shares → exact share → Stop Sharing**. This removes access through that share name without deleting its folder. Record path, description and all share permissions first; do not target system/AD shares.

For this server acting as an **SMB client**, reject unintended insecure guest logons:

~~~powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $false -Force
~~~

Domain GPO equivalent: **Administrative Templates → Network → Lanman Workstation → Enable insecure guest logons = Disabled**. This is an **outbound client setting**; it is not a server-side substitute for Guest/account/share permissions. There is no `Set-SmbServerConfiguration -EnableGuestAccess` procedure here.

**VERIFY:** Required authenticated share access works; unauthorized share is absent; an unapproved account cannot access protected data. **UNDO:** recreate only a mistakenly removed share through **New Share**, using saved path/name and exact previous permissions; do not recreate with Everyone Full Control. [SMB guest behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/enable-insecure-guest-logons-smb2-and-smb3).

<a id="s055"></a>
### S055 — Give each share only its required users and access

**CHECK:**

~~~powershell
$CPShare = Read-Host 'Exact required share Name from Get-SmbShare'
Get-SmbShare -Name $CPShare | Format-List Name,Path,Description
Get-SmbShareAccess -Name $CPShare
~~~

**FIX — GUI:** `fsmgmt.msc` → Shares → exact data share → **Properties → Share Permissions**. **Add** approved users/groups first, select **Read** for readers or **Change** for users who must write, then remove the exact excessive grant. Retain required administrator/service access. A deliberately broad share ACL may rely on restrictive NTFS permissions; inspect S056 before changing it.

**Command alternative — replace identities using one backslash:**

~~~powershell
Grant-SmbShareAccess -Name $CPShare -AccountName 'DOMAIN\ApprovedReaders' -AccessRight Read -Force
~~~

Use `'SERVERNAME\ApprovedLocalUser'` on a standalone server. If needed, separately grant a real approved writer **Change**. After approved access is verified, remove one unapproved allow:

~~~powershell
Revoke-SmbShareAccess -Name $CPShare -AccountName 'EXACT_UNAPPROVED_PRINCIPAL' -Force
Get-SmbShareAccess -Name $CPShare
~~~

**VERIFY:** In a fresh session as an approved ordinary user, read/write only as intended. Test an existing unapproved account without provoking lockout. NTFS and share permissions both apply; broad Deny entries can override legitimate group access.

**UNDO:** restore that principal's original Read/Change/Full permission with Grant-SmbShareAccess, or remove only the new grant if it was incorrect. [Grant](https://learn.microsoft.com/en-us/powershell/module/smbshare/grant-smbshareaccess) · [revoke](https://learn.microsoft.com/en-us/powershell/module/smbshare/revoke-smbshareaccess).

<a id="s056"></a>
### S056 — Correct NTFS permissions on the actual share folder

**CHECK:** Use the share's **Path**, not an assumed drive. Folder **Properties → Security → Advanced → Effective Access → Select a user**: choose an approved reader, writer and relevant unapproved account.

~~~powershell
$CPSharePath = (Get-SmbShare -Name $CPShare -ErrorAction Stop).Path
Get-Acl -LiteralPath $CPSharePath | Format-List Owner,AccessToString
icacls.exe $CPSharePath
~~~

**FIX — exact GUI procedure:**

1. **Advanced Security → Add → Select a principal** → enter approved group → **Check Names**.
2. Choose **Allow** and required scope, normally **This folder, subfolders and files**. Readers: **Read & execute / List folder contents / Read**. Writers: **Modify**. Keep SYSTEM/Administrators and documented service identities.
3. Apply approved access before removing an unwanted **Write / Modify / Full Control** entry.
4. If the bad permission is inherited, use **Inherited from** to locate its parent. Change that parent only when its scope is authorized. For a specifically isolated data folder, **Disable inheritance → Convert inherited permissions into explicit permissions**, then remove only the bad entry while keeping all required entries.

Do not apply `icacls /reset /T`, change an entire drive/Windows tree, or remove every inherited permission. On a DC leave SYSVOL/NETLOGON ACLs to the DC-specific recovery procedure.

**VERIFY:** Fresh real read/write tests through `\\SERVER\SHARE`; the ordinary user cannot write to read-only data. Effective Access is a useful preview but actual access also depends on share ACLs and current logon tokens. **UNDO:** restore the exact changed ACE/inheritance decision from the recorded ACL; preserve other fixes. [NTFS permission command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).

<a id="s057"></a>
### S057 — Require SMB signing in the required direction

**CHECK:**

~~~powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
~~~

**Expected:** signing required where the README/security policy calls for it and required peers support it. **Server** controls inbound connections; **Client** controls outbound connections. Defaults vary by version, server role and policy; do not assume a fresh Server 2025 default matches an upgraded image.

**FIX:** In Security Options, set the relevant **Microsoft network server: Digitally sign communications (always)** and/or **Microsoft network client: Digitally sign communications (always)** to **Enabled**. Locally managed alternatives:

~~~powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
~~~

Run each line only after verifying the corresponding required clients/servers support it. Preserve already-required signing. Do not solve a guest/legacy failure by automatically disabling signing.

**VERIFY:** Requery both effective settings, establish a **new** connection from each required client, and test its file operation. On a compatible Windows client, `Get-SmbConnection | Format-List *` shows connection details, including Signed where that version exposes it. A previously open connection is insufficient.

**UNDO:** restore only the original direction/value if a documented required dependency was missed, then resolve compatibility. [SMB signing directions and version behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing).

<a id="s058"></a>
### S058 — Disable SMB1 while retaining SMB2/3

**CHECK:**

~~~powershell
Get-WindowsFeature -Name FS-SMB1
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSMB2Protocol
~~~

**FIX — no required legacy dependency:** turn off the SMB1 server component:

~~~powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
~~~

If **FS-SMB1** is installed and unneeded, use S041 to preview/remove that feature. Turning off the server protocol alone does not remove every SMB1 client component. Keep **EnableSMB2Protocol = True**; disabling SMB2 also affects SMB3.

**VERIFY:** Server setting is False, optional feature removal is complete after any requested restart, and new SMB2/3 connections access all required shares. **UNDO:** restore only a mistakenly removed documented legacy dependency and record why it is still required; do not enable all old protocols. [SMB protocol detection/removal](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3).

## 8. Prohibited software, media and browser settings

<a id="s059"></a>
### S059 — Uninstall a prohibited application

**CHECK:** Desktop → `appwiz.cpl` → match installed names/publishers to the README. Read-only inventory:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
    Where-Object DisplayName |
    Sort-Object DisplayName |
    Select-Object DisplayName,DisplayVersion,Publisher,UninstallString
~~~

**FIX:** Select the exact prohibited application → **Uninstall** → follow its publisher's uninstaller. Core: use the documented uninstaller for that exact app and inspect its executable/arguments first; do not execute every string from the registry. Preserve approved antivirus, remote management, role tools, runtimes, scoring and virtual-machine integration.

**VERIFY:** It is absent from the relevant installed-app list, its prohibited service/task/listener is gone, and required apps still work. Do not use `Win32_Product` for inventory; it can trigger MSI repair. **UNDO:** reinstall only a mistakenly removed legitimate app from its trusted installer and restore its saved configuration. [Microsoft's Win32_Product caution](https://learn.microsoft.com/en-us/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications).

<a id="s060"></a>
### S060 — Remove games/launchers without deleting system components

**CHECK:** Review **Programs and Features**, Start menu and user Downloads/Desktop for actual game titles or launchers prohibited by the README. Store/Appx support may be absent on Server/Core; that is normal. If available:

~~~powershell
if (Get-Command Get-AppxPackage -ErrorAction SilentlyContinue) {
    Get-AppxPackage -AllUsers | Select-Object Name,PackageFullName
} else {
    Write-Host 'Appx inventory unavailable on this installation; inspect normal installed/portable apps.'
}
~~~

**FIX:** Use the exact game's normal uninstaller or **Settings → Apps → exact game → Uninstall**. For a portable game, complete S063 and remove only its confirmed folder/files after evidence review. Do not uninstall all Appx packages, all “Xbox” components or every application without a familiar name.

**VERIFY:** The title/launcher is absent for the affected users and no prohibited startup/service remains. An all-users inventory does not imply a current-user uninstall removed every user's instance. **UNDO:** reinstall only a mistakenly removed required application from its trusted source; do not use blanket package re-registration.

<a id="s061"></a>
### S061 — Find and remove prohibited audio

**CHECK:** File Explorer → **View → Hidden items** and **File name extensions**. Review each relevant user's **Music, Downloads, Desktop**, plus **C:\Users\Public**. Paste this read-only profile search:

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp3','.wav','.flac','.m4a','.aac','.ogg' |
    Select-Object FullName,Length
~~~

**FIX:** Check each finding against the README, forensic evidence and required site/app content. Delete only the confirmed prohibited file:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_AUDIO_PATH' -Confirm
~~~

The confirmation is intentional; check the exact path before answering Yes. Preserve required application sounds/training material. Do not wildcard-delete every audio file on the disk.

**VERIFY:** Repeat the search for the affected folder and review its user's Recycle Bin for that same prohibited item. Search access errors can hide files; “no output” is not proof that unreadable profiles were checked. **UNDO:** recover a mistakenly removed legitimate file from a reviewed backup/Recycle Bin; direct PowerShell deletion does not normally send it to the Recycle Bin.

<a id="s062"></a>
### S062 — Find and remove prohibited video or media archives

**CHECK:** Review users' **Videos, Downloads, Desktop**, Public and any README-named folders.

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp4','.avi','.mkv','.mov','.wmv','.webm','.torrent' |
    Select-Object FullName,Length
~~~

**FIX:** Open only safe, necessary metadata/content to establish what a file is; do not run unknown executables disguised as videos. After preserving evidence, remove the **one confirmed prohibited file** with:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_VIDEO_OR_ARCHIVE_PATH' -Confirm
~~~

Inspect a named archive's listing through the normal archive viewer if needed; do not execute its contents. Keep required web uploads, training media and role data.

**VERIFY:** The exact file is absent; required content still loads; its reviewed Recycle Bin copy is handled if present. **UNDO:** use the original backup for a mistaken deletion. Do not empty everyone's Recycle Bin without reviewing its contents.

<a id="s063"></a>
### S063 — Identify prohibited portable tools and archives

**CHECK:** Start with the affected user's **Downloads/Desktop**, **C:\Users\Public** and the exact README-named location; avoid an unbounded whole-disk search during the first pass.

~~~powershell
$CPSearchFolder = Read-Host 'Full path of the specific folder to review'
Get-ChildItem -LiteralPath $CPSearchFolder -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.exe','.msi','.ps1','.bat','.cmd','.vbs','.zip','.7z','.rar' |
    Select-Object FullName,Length,LastWriteTime
Get-AuthenticodeSignature -LiteralPath 'EXACT_EXECUTABLE_TO_INSPECT'
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
~~~

**Look for:** a README-banned hacking/remote-access tool, a clearly unauthorized installer or a payload tied to a confirmed bad startup/task/service. An unsigned script or archive alone is not proof of wrongdoing.

**FIX:** Preserve required evidence, disable its confirmed persistence through S066–S069, and delete only the identified prohibited file/folder. For a folder, inspect its contents first; only then use **Explorer → exact folder → Delete**. Do not delete all scripts, installers or administration tools.

**VERIFY:** Exact file/folder is absent and its process does not return. Approved role scripts and management tools still work. **UNDO:** restore only a mistakenly removed legitimate item from the recorded backup.

<a id="s064"></a>
### S064 — Remove unauthorized torrent or remote-control software

**CHECK:** Programs and Features plus service inventory:

~~~powershell
Get-Service |
    Where-Object DisplayName -match 'TeamViewer|AnyDesk|VNC|RustDesk|torrent' |
    Format-Table Name,DisplayName,Status
~~~

These names are review hints, not a verdict. Required remote-management/scoring software may be authorized; other products may not match this filter.

**FIX:** If prohibited, use its exact uninstaller (S059). For an orphaned confirmed unauthorized service, follow S037/S038; remove its exact unwanted startup/task/firewall rule only after recording it. Keep authorized RDP/WinRM and required support agents.

**VERIFY:** Product is absent, service is stopped/removed and associated listener is gone; fresh approved remote administration still works. **UNDO:** restore only the mistakenly removed approved product/configuration.

<a id="s065"></a>
### S065 — Fix browser policies, extensions and protection

**CHECK — browser installed/used only:** Edge → `edge://extensions` and `edge://policy`; record each suspicious extension's **ID**, name and policy owner. Settings → **Privacy, search and services → Security** → inspect **Microsoft Defender SmartScreen** and **Block potentially unwanted apps**, where available.

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
~~~

**FIX:** Remove the **exact confirmed unauthorized extension** in edge://extensions. Enable SmartScreen and unwanted-app blocking when supported/required. For a forced extension, unauthorized proxy or search redirect:

1. Identify its exact policy/value and owning GPO using policy results; do not assume “managed” means malicious.
2. Edit that setting in the owner. For an unapproved locally planted registry value, **Registry Editor → exact parent key → File → Export**, then delete only the corresponding **value**, not the whole browser policy key.
3. Preserve required enterprise extensions, proxy, certificate and management settings. Updating a browser is different from changing the OS release.

**VERIFY:** edge://policy → **Reload policies**, restart the browser, check the extension/protection state and load required management sites. **UNDO:** restore the one saved setting/value if it was legitimate. [Edge policy reference](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies).

## 9. Targeted persistence and unexpected listeners

These checks follow a concrete finding or spare time. **An unusual name/location is a reason to inspect; confirm the purpose before disabling it.** Keep needed evidence and never clear logs to “clean” a server.

<a id="s066"></a>
### S066 — Remove one unauthorized startup entry

**CHECK:** Task Manager → **Startup** where available; File Explorer → `shell:startup` and `shell:common startup`. Read startup registry values:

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

**FIX:** Task Manager → exact item → **Disable**, or export the exact registry parent key and delete the one confirmed planted **value**:

~~~powershell
Remove-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -Name 'EXACT_UNAUTHORIZED_VALUE'
~~~

Use the actual discovered key. Do not delete Run/RunOnce itself. For a Startup folder shortcut, record target/arguments before removing that one shortcut.

**VERIFY:** Requery and use a fresh affected-user sign-in; the unwanted process does not return and approved agents still start. **UNDO:** re-enable the exact legitimate item or restore its saved value/shortcut.

<a id="s067"></a>
### S067 — Disable a confirmed planted scheduled task

**CHECK:** `taskschd.msc` → **Task Scheduler Library**, including subfolders. Select a task → **General, Triggers, Actions**. Read exact actions **with their task identity**:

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

**FIX:** Right-click that task → **Export** to a new protected backup file → **Disable**. Command alternative:

~~~powershell
Export-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath |
    Set-Content -LiteralPath (Join-Path $CPBackup ('task-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml')) -Encoding Unicode
Disable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath
~~~

If it is currently executing, inspect its running instance/payload before using **End**; disabling does not terminate an already-running action. Delete only if the README requires removal after evidence preservation.

**VERIFY:** Exact task is Disabled/absent, its confirmed unauthorized action is no longer running or recurring, and approved update/backup/domain tasks remain functional. **UNDO:** `Enable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath` for an incorrectly disabled legitimate task. An XML export does not preserve a stored run-as password.

<a id="s068"></a>
### S068 — Fix an unsafe service binary or replaceable path

**CHECK:** Complete S037. For the **exact executable**, without its command-line arguments:

~~~powershell
Get-AuthenticodeSignature -LiteralPath 'EXACT_SERVICE_EXE_PATH'
Get-FileHash -LiteralPath 'EXACT_SERVICE_EXE_PATH' -Algorithm SHA256
icacls.exe 'EXACT_SERVICE_EXE_PATH'
icacls.exe 'EXACT_PARENT_FOLDER'
~~~

**Expected:** executable and replaceable parent folders are not writable by ordinary users; the service uses its documented identity. Windows services running as SYSTEM are common and must not all be downgraded.

**FIX — select the actual problem:**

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

**VERIFY:** Service still starts through its normal controlled restart, required client operation succeeds, and ordinary users cannot replace the executable/path. **UNDO:** restore exactly the old ImagePath or ACE, then restart only that service as needed.

<a id="s069"></a>
### S069 — Inspect WMI persistence; delete only an exact confirmed binding

**CHECK — advanced / finding-driven:**

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
    Format-List Filter,Consumer,CreatorSID
~~~

**Look for:** a filter bound to a consumer launching a confirmed unwanted script, download or executable. Legitimate monitoring/security products also use subscriptions. Record the filter's query, consumer command/script and binding; do not execute the payload.

**FIX — select the actual object:** save the relevant properties to the protected evidence folder first. Number the existing bindings so you can choose an object without retyping a wrapped or escaped WMI reference:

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

**VERIFY:** That binding is absent, no remaining binding references the malicious consumer, its unwanted behavior stops, and legitimate monitoring still works. **RECOVER:** a CIM text/XML export is evidence, not an automatic restoration command. If you cannot establish the exact object or restoration path for a legitimate product, leave the uncertain item unresolved and use the product's supported repair. [WMI bindings](https://learn.microsoft.com/en-us/windows/win32/wmisdk/--filtertoconsumerbinding).

<a id="s070"></a>
### S070 — Remove an unauthorized accessibility debugger redirect

**CHECK:**

~~~powershell
$CPIFEO = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options'
Get-ItemProperty "$CPIFEO\sethc.exe" -Name Debugger -ErrorAction SilentlyContinue
Get-ItemProperty "$CPIFEO\utilman.exe" -Name Debugger -ErrorAction SilentlyContinue
~~~

**Expected:** no unauthorized Debugger redirect from these accessibility tools to a shell or other planted executable. Missing key/value is normal. This check alone does not detect a replaced Windows binary.

**FIX:** `regedit` → exact affected key → **File → Export** to a new protected filename. Remove **only** the confirmed unauthorized Debugger value:

~~~powershell
Remove-ItemProperty -LiteralPath "$CPIFEO\sethc.exe" -Name Debugger
~~~

Use the utilman.exe path instead if that is the affected key; run both only if both are confirmed. If the binary itself was replaced, preserve evidence and use Windows component repair, not a downloaded copy.

**VERIFY:** Both queries show no planted redirect; normal accessibility tools still work without exposing a command shell. **UNDO:** restore only a mistakenly removed documented legitimate debugger value, never a confirmed backdoor.

<a id="s071"></a>
### S071 — Remove an unauthorized hosts-file redirect

**CHECK / BACK UP:**

~~~powershell
$CPHosts = Join-Path $env:SystemRoot 'System32\drivers\etc\hosts'
Get-Content -LiteralPath $CPHosts
Copy-Item -LiteralPath $CPHosts -Destination (Join-Path $CPBackup ('hosts-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.txt'))
notepad.exe $CPHosts
~~~

On Core without Notepad, use an approved editor/management method; do not overwrite the file with an assumed empty template.

**FIX:** Remove only the confirmed unauthorized hostname/IP line, such as a redirect of an update/scoring site to a wrong address. Preserve comments, legitimate localhost and README-required mappings. Save to the **same filename with no .txt suffix**.

**VERIFY:**

~~~powershell
ipconfig.exe /flushdns
[System.Net.Dns]::GetHostAddresses('REQUIRED_HOSTNAME')
~~~

Compare the application's normal name resolution and actual site access to the expected address. A direct DNS-server query bypassing local hosts behavior is not enough to test this edit. **UNDO:** restore the exact removed legitimate line or reviewed file backup.

<a id="s072"></a>
### S072 — Map an unexpected listener to its real owner

**CHECK:**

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

**FIX:** Match the actual application/service to the README. For a confirmed prohibited service use S038/S059; for an authorized service exposed to excessive networks use S034. Do not kill an unknown PID, block every high port or treat AD's dynamic RPC ports as automatically malicious.

**VERIFY:** The unwanted listener/exposure is gone, required listeners remain, and their approved clients still complete transactions. **UNDO:** restore the exact changed service/rule if the dependency was legitimate.

## 10. Logging, name resolution and desktop controls

<a id="s073"></a>
### S073 — Enable PowerShell logging and confirm new events

**CHECK:** Winning local/domain GPO → **Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell**.

**FIX — when required or compatible with the image's logging policy:**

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

**VERIFY:** Refresh policy, launch a **new** Windows PowerShell process and generate a harmless event:

~~~powershell
powershell.exe -NoProfile -Command "Get-Date"
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4103,4104
    StartTime=(Get-Date).AddMinutes(-5)
} -MaxEvents 10 | Select-Object TimeCreated,Id,Message
~~~

Look for the actual recent command: **4104** = script block, **4103** = module logging. Event Viewer path: **Applications and Services Logs → Microsoft → Windows → PowerShell → Operational**. These are Windows PowerShell 5.1 instructions; PowerShell 7 has a different policy/log arrangement. Command text may contain secrets, so use credential prompts instead of plaintext passwords and protect logs.

**UNDO:** restore only the changed logging value/module list through its owner; remove a newly created value only if it was originally absent. [Windows PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1).

<a id="s074"></a>
### S074 — Give event logs useful capacity without stopping new events

**CHECK:** `eventvwr.msc` → **Windows Logs → Security → Properties**, then System/Application. Record maximum size and full-log behavior.

~~~powershell
wevtutil.exe gl Security
wevtutil.exe gl System
wevtutil.exe gl Application
Get-PSDrive -Name C | Select-Object Name,Used,Free
~~~

**FIX:** Use README retention rules. If none exist and the current policy is not stronger, a practical example is **Security: 196608 KB (192 MiB)** and **System/Application: 32768 KB (32 MiB)**, with **Overwrite events as needed (oldest events first)**. Keep larger valid limits. If evidence retention requires archiving, select **Archive the log when full, do not overwrite events** and confirm adequate protected disk space.

Do not choose **Do not overwrite events** without an archive/collection plan; a full log can stop accepting new events. Do not clear logs. Preserve needed evidence before changing retention.

**Command alternative — only for the explicitly chosen overwrite example:**

~~~powershell
wevtutil.exe sl Security /ms:201326592 /rt:false /ab:false
wevtutil.exe sl System /ms:33554432 /rt:false /ab:false
wevtutil.exe sl Application /ms:33554432 /rt:false /ab:false
~~~

**VERIFY:** Repeat `wevtutil gl`; native commands use **bytes**, the GUI uses **KB**. The next authorized test login generates events on the correct host according to your role's audit policy. On a DC, domain authentication events and the client's interactive logon event can be on different machines.

**UNDO:** restore prior size/retention through the same owner without clearing existing events. [wevtutil options](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).

<a id="s075"></a>
### S075 — Disable LLMNR after confirming proper DNS works

**CHECK:** Resolve required server/share names normally first. In the winning GPO → **Administrative Templates → Network → DNS Client → Turn off multicast name resolution**.

**FIX:** Set that policy to **Enabled**. The wording is inverted: enabling “Turn off…” disables LLMNR.

For locally managed Core only:

~~~powershell
$CPDNSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient'
New-Item -Path $CPDNSPolicy -Force | Out-Null
New-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast -PropertyType DWord -Value 0 -Force | Out-Null
Get-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast
~~~

**VERIFY:** Policy results show Enabled / effective value **0**; required FQDN and intended short-name access still work. Fix a missing DNS record/suffix rather than relying on fallback name resolution. **UNDO:** restore the original one policy/value if a documented requirement depends on LLMNR. [DNS Client policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient).

<a id="s076"></a>
### S076 — Disable NetBIOS only on a compatible interface

**CHECK:** Legacy applications/WINS can require NetBIOS. Inventory:

~~~powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
~~~

Values: **0 = DHCP/default**, **1 = Enabled**, **2 = Disabled**.

**FIX — when no required dependency exists:** `ncpa.cpl` → correct adapter → **Properties → Internet Protocol Version 4 → Properties → Advanced → WINS → Disable NetBIOS over TCP/IP** → OK.

**Core alternative — one adapter, using the Index just shown:**

~~~powershell
$CPAdapterIndex = [int](Read-Host 'Index of the one adapter to change')
$CPAdapter = Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "Index=$CPAdapterIndex"
$CPAdapter | Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
Invoke-CimMethod -InputObject $CPAdapter -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=[uint32]2}
~~~

**VERIFY:** A method ReturnValue of **0** indicates success, **1** requests a restart; other values require investigation. Requery the adapter and test required DNS/SMB/domain access. **UNDO:** restore that adapter's exact former 0/1/2 setting, not every network interface. [Adapter settings](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration) · [SetTcpipNetbios](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/settcpipnetbios-method-in-class-win32-networkadapterconfiguration).

<a id="s077"></a>
### S077 — Turn off AutoPlay and automatic AutoRun commands

**FIX:** Winning local/domain GPO → **Computer Configuration → Administrative Templates → Windows Components → AutoPlay Policies**:

| Policy | Exact value |
|---|---|
| Turn off AutoPlay | **Enabled → All drives** |
| Set the default behavior for AutoRun | **Enabled → Do not execute any autorun commands** |
| Disallow AutoPlay for non-volume devices | **Enabled**, if available/required |

These policies suppress automatic actions; they do not prohibit ordinary access to authorized storage. Use S080 only if storage access itself must be restricted.

**VERIFY:** Refresh policy and inspect Group Policy Results. An approved benign removable device does not automatically launch software, while intended access still works. Do not insert untrusted test media. **UNDO:** restore the exact prior policy if required workflow needs a documented exception. [AutoRun/AutoPlay policy settings](https://learn.microsoft.com/en-us/azure/governance/policy/samples/guest-configuration-baseline-windows).

<a id="s078"></a>
### S078 — Lock an idle interactive session

**FIX — computer policy:** **Security Options → Interactive logon: Machine inactivity limit** → README seconds; a compatible example is **900 seconds (15 minutes)**. Keep a stricter working timeout. A value of **0** disables this limit.

For locally managed settings:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -ErrorAction SilentlyContinue
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -PropertyType DWord -Value 900 -Force | Out-Null
~~~

The machine-inactivity policy requires a **restart** to take effect; record it for S092. On Desktop Experience, ensure a supported screen saver is active as required for the policy: **User Configuration → Administrative Templates → Control Panel → Personalization** → **Enable screen saver = Enabled**, **Password protect the screen saver = Enabled**, **Screen saver timeout = 900**. Use **Screen Saver Settings** to select an existing supported screen saver, rather than assuming “None” will prove the intended timeout. Keep a stronger compatible policy.

**VERIFY:** Test the **actual session** locks and requires credentials. At the VM console use **Win+L**; inside RDP use **Ctrl+Alt+End → Lock** so you lock the server session rather than your client. Manual lock proves credential protection; after the required restart, leave an appropriate session idle during other work to verify its configured timeout. Do not confuse lock with forced logoff/disconnection, which may terminate required work. Server Core has no desktop screen saver: verify its supported console/remote-session protection and record any idle-lock behavior you could not test; do not install a desktop or label an untested desktop timeout as passed.

**UNDO:** restore only the prior timeout/screen-saver setting. [Machine inactivity policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).

<a id="s079"></a>
### S079 — Enable browser protection appropriate to the version

**FIX:** For installed Edge, use S065: SmartScreen **On** and required unwanted-app blocking **On**. If Explorer SmartScreen policy is required, in **Windows Components → Windows Defender SmartScreen → Explorer** set **Configure Windows Defender SmartScreen = Enabled**, with **Warn and prevent bypass** when compatible.

On versions with Internet Explorer Enhanced Security Configuration, **Server Manager → Local Server → IE Enhanced Security Configuration → Administrators: On, Users: On**, unless an explicit legacy requirement specifies otherwise. Add only a required trusted site through its approved policy rather than disabling protection globally.

**VERSION:** Windows Server **2025 removes the standalone Internet Explorer application**. Do not install it or hunt for an absent IE ESC switch. Server Core/browser-absent machines mark the absent browser-only item N/A.

**VERIFY:** Browser effective policy/protection matches the requirement and required management pages load. **UNDO:** restore only an incorrect site/policy change. [Removed Server features](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) · [IE ESC scope](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-ie-esc).

<a id="s080"></a>
### S080 — Restrict only the removable-storage access actually prohibited

**APPLIES:** README explicitly restricts removable media; otherwise this is optional, not a universal server fix.

**FIX:** Winning GPO → **Computer Configuration → Administrative Templates → System → Removable Storage Access**:

| Requirement | Set to Enabled |
|---|---|
| Read-only removable disks | **Removable Disks: Deny write access** |
| No execution from removable disks | **Removable Disks: Deny execute access** |
| No removable-storage access at all | **All Removable Storage classes: Deny all access**, only when explicitly required and compatible |

A deny-all setting overrides narrower allowances. Do not apply unrelated **Device Installation Restrictions** that would disable keyboards, VM integration or an approved backup/evidence drive.

**VERIFY:** Refresh policy; use only approved benign media to test the exact denied operation and required permitted operation. Keyboard/VM input still works. **UNDO:** restore that one policy and retest. [Removable storage policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage).

## 11. Dependencies, certificates, TLS and final verification

<a id="s088"></a>
### S088 — Recheck application dependencies before removing a role

**CHECK:** Required roles can depend on IIS/.NET, certificate services, database connectors, scheduled jobs, service identities and open ports even when they do not appear in the site's name. Use S040 and the actual app configuration to identify those connections.

**FIX:** For a specifically prohibited role service, follow S041's **WhatIf / removal-summary** procedure. On IIS, record websites, applications, virtual directories, app pools and bindings (S042) before touching the feature. Do not remove a shared runtime merely because one unwanted application used it.

**VERIFY:** Every required app still completes its client workflow and prohibited role service is absent. **UNDO:** reinstall only the mistaken removed dependency from its trusted source and restore its saved configuration. If you cannot identify a dependency within five minutes and it is not an explicit finding, mark it unresolved and continue.

<a id="s089"></a>
### S089 — Correct the service certificate and its private-key access

**CHECK:** `certlm.msc` → **Personal → Certificates**. Inspect subject/SAN hostname, issuer/trust, validity dates, Server Authentication purpose, thumbprint and private-key presence.

~~~powershell
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject,Issuer,Thumbprint,NotAfter,HasPrivateKey,EnhancedKeyUsageList
netsh.exe http show sslcert
~~~

HTTP.sys bindings do not inventory every RDP/LDAPS/application certificate. Use the actual service's binding and the certificate seen by its client.

**FIX:** Renew/import the approved certificate using its intended CA/enrollment process, then change only the required binding. For IIS: **site → Bindings → https → Edit → SSL certificate**; verify hostname/SNI/port remain correct.

For private-key ACLs: **certificate → All Tasks → Manage Private Keys** → retain SYSTEM, Administrators and the exact required service identity with appropriate access, normally **Read** for the service. Remove only an unapproved ordinary user's grant. If the key is missing, hardware-backed or has no Manage Private Keys option, use its provider/enrollment process rather than editing random files under Crypto.

**VERIFY:** A new HTTPS/RDP/LDAPS connection from an approved client sees the intended hostname, valid dates/trust chain and successful authentication/transaction. Do not click through a certificate error and count it fixed.

**UNDO:** preserve the previously bound certificate until the replacement works; restore its exact binding if needed. Do not delete a trusted root, private key or in-use certificate just because its name is unfamiliar. [Certificate stores](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/certificate-stores) · [IIS SSL configuration](https://learn.microsoft.com/en-us/iis/manage/configuring-security/how-to-set-up-ssl-on-iis).

<a id="s090"></a>
### S090 — Disable a legacy TLS protocol only after client compatibility is known

**APPLIES:** Explicit protocol finding or spare time after required services work. Do not spend the final recovery window on an untested TLS migration.

**CHECK:**

~~~powershell
$CPSchannel = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
Get-ChildItem -LiteralPath $CPSchannel -Recurse -ErrorAction SilentlyContinue |
    ForEach-Object { Get-ItemProperty -LiteralPath $_.PSPath }
~~~

Missing keys mean **OS defaults**, not “disabled.” TLS 1.2 is supported throughout this guide's versions; TLS 1.3 begins with **Server 2022** and cannot be added to Server 2016/2019 through registry values. Inspect required IIS, FTPS, LDAPS, .NET and management clients before disabling their older protocol.

**FIX — worked example: disable TLS 1.0 for incoming Schannel connections only**, after proving required clients can use a newer protocol:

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

**VERIFY:** After restart, every required client completes its real TLS service transaction. When an approved protocol test tool is available, confirm the intended legacy handshake fails and the modern handshake succeeds. Without a protocol-specific test, record “configured; protocol rejection not independently tested.” Applications using their own TLS library may not follow Schannel.

**UNDO:** Restore the exact old values, or remove only values you created when they were originally absent, then restart as required. Importing a .reg export does not remove new values that were absent from it. [Schannel registry behavior](https://learn.microsoft.com/en-us/windows-server/security/tls/tls-registry-settings) · [version support](https://learn.microsoft.com/en-us/windows/win32/secauthn/protocols-in-tls-ssl--schannel-ssp-).

<a id="s091"></a>
### S091 — Apply the same firewall intent to IPv6

**CHECK:**

~~~powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias,IPAddress,PrefixLength
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess
~~~

An address of `::` means listening on all relevant IPv6 addresses; it is not automatically an unauthorized service. Windows firewall profiles cover IPv4 and IPv6. Rule scopes still need to include the approved clients in each address family.

**FIX:** Use S034 to inspect each relevant rule with its name/port/application/scope. **Rule → Properties → Scope → Remote IP address → These IP addresses** → add all required approved IPv4 **and** IPv6 addresses/prefixes; remove only the unauthorized broad scope. Do not blanket-disable IPv6 or ICMPv6 on domain machines.

**VERIFY:** Where IPv6 clients exist, test required access from an approved IPv6 client and denied access from an **authorized test client whose source IP should be blocked**. If none are available, record that live IPv6 access was not tested; do not claim a pass solely because IPv4 works. **UNDO:** restore the exact prior rule scope through its owner. [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).

<a id="s092"></a>
### S092 — Final thirty minutes: fresh sessions, actual work and recovery

**At 3:30, stop optional changes.** Finish current verification; list pending restarts and unresolved findings.

1. **Fresh approved administrator login:** confirm the right local/domain identity and elevation. Keep the existing console session until this succeeds.
2. **Fresh approved ordinary-user test:** test that user's required share/app/domain access. Do not give a normal user interactive DC access just to test credentials.
3. **Effective policy:** refresh the appropriate policies, inspect current results and recheck any setting previously reverting. Close/reopen user sessions after group changes; an old token is not proof.
4. **Required role transactions:** use the table below. A service being Running or a TCP port answering is insufficient.
5. **Restart only if required by completed updates/features/settings:** use **Start → Power → Restart** or `Restart-Computer` from the console after coordinating with teammates and saving work. Do this early enough in the reserve to allow boot and recovery. Do not kill an active update installation to meet the schedule.
6. **After restart:** repeat admin login, required transactions, antivirus/firewall status, update status and Scoring Report. Read any exact remaining penalty, change one relevant item and verify it.

| Role / requirement | Pass evidence |
|---|---|
| Standalone | Approved local admin elevates; approved local users access their required resources; no unauthorized admin |
| Member | Approved domain user authenticates; internal DNS/time/trust and intended GPOs work, as in the member guide |
| DC | AD services, SYSVOL/NETLOGON, required domain authentication, DNS and applicable replication/diagnostics pass, as in the DC guide |
| DNS / DHCP | Correct answers from the intended DNS server / a real approved client receives correct lease options |
| IIS / FTP | Correct client URL/content/authentication / real list/download/upload using required encryption |
| SMB | New approved read/write operation works; unauthorized access does not |
| RDP / WinRM | New authenticated connection from the permitted management client succeeds |
| Logging / antivirus / updates | Recent expected events, active approved protection, finished update status; pending work explicitly recorded |

**If a regression appears:** record the failed transaction and score change → identify the last relevant edit in your log → restore its exact original setting/object → retry the same client action → refresh score. Do not restore all policy, reset the firewall, unjoin/rejoin the domain or repeatedly reboot as a guess.

**Finish:** Save required answers/evidence and your change log; note final score, time, tested services and unresolved items. Use the image's official finish/submission procedure if it has one. A checkbox with no working verification remains unresolved.

## Reference and verification scope

The linked Microsoft references document command/policy behavior; the numeric examples and four-hour allocation are practical guide choices, not a promised scoring rubric. These Markdown procedures are reviewed documentation, not a script to run in bulk. Verify behavior on the actual supplied image and follow its README.
