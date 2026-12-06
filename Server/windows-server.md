# 🪟 Windows Server — State Round runbook

> 🟦 **CHECK** = find the exact setting · 🟨 **FIX** = make the listed change · 🟩 **VERIFY** = run the stated test · 🟥 **STOP** = do not risk admin access or a required server role.

**Execution order:** preparation → accounts → password policy → local/domain policy → Defender/updates → firewall/remote access → services/roles → AD/DNS/DHCP → shares → prohibited software/media → persistence → niche checks → final tests.

This replaces the old 246-item reference checklist with **92 execution checks**. Each check has one place to look, an exact fix and a result to confirm. Use the [92-check tracker](Checklists/windows-server-checklist.md).

- **Standalone/member server:** use local users/local security policy; a member server may also receive domain GPO.
- **Domain Controller (DC):** use domain accounts, AD groups and domain/DC-linked GPOs. Do not use local SAM cmdlets for domain users.
- **Desktop Experience:** GUI routes are included. **Server Core:** use the PowerShell commands.
- Run role checks only for roles listed in the image README.

Do not run bulk hardening scripts, wildcard deletions, blanket service disables or recursive ACL resets. After each fix, refresh the Scoring Report and record the point change. No version-history review is needed.

> **🧭 Jump to a stage:** [Start](#s001) · [Accounts](#s006) · [Passwords](#s016) · [Policies and auditing](#s021) · [Defender and updates](#s027) · [Firewall and remote access](#s033) · [Services and roles](#s037) · [AD/DNS/DHCP](#s047) · [Shares and SMB](#s054) · [Software and media](#s059) · [Persistence](#s066) · [Advanced checks](#s081) · [Final verification](#s092)

## How to use this guide

- [ ] **🎯 DO THIS:** Read the README, answer forensics and establish the server role before remediation.
- [ ] **🎯 DO THIS:** Complete each applicable check in order: CHECK → FIX → VERIFY → refresh the Scoring Report.
- **⭐ EASIEST WAY — GUI:** Use the listed Server Manager, MMC, Control Panel or Settings path first when available.
- **🔁 ALTERNATE — PowerShell:** Use the command method only when it is clearer/faster or the server is Core. Do not perform both methods for the same change.
- **↩️ UNDO:** Before changing a setting, record/export its original value. If the test fails, restore that exact value or the task-specific backup; don't roll back unrelated completed work.
- **⚠️ STOP:** If a change risks the only admin session, domain authentication, a required role, or client connectivity, keep the console open and resolve the dependency before proceeding.
- **Point tracking:** A completed hardening task is not automatically a scored task. Refresh the report after each change and record the actual point delta; don't make unrelated changes just to increase the count.

## Quick start — do these once

1. Open README and forensic questions. Record approved admins/users, required roles/services/ports, prohibited apps/files and protected passwords.
2. Answer/preserve forensic evidence before deleting accounts, files, apps, tasks or logs.
3. Identify server role:

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain,DomainRole
whoami /all
~~~

4. Keep VM console and one elevated PowerShell session open. Verify a second approved admin path.
5. Back up current policy and firewall:

~~~powershell
New-Item -ItemType Directory C:\CP-Backup -Force
secedit /export /cfg C:\CP-Backup\local-security.inf
netsh advfirewall export C:\CP-Backup\firewall.wfw
gpresult /h C:\CP-Backup\gpresult.html
~~~

6. Open Scoring Report and record starting score/time. Before each later registry/GPO/file change, export that exact object.

## 01 · Preparation and image identification

<a id="s001"></a>
### S001 — Read README and forensic questions

- [ ] **🎯 DO THIS — Read README and forensic questions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Open image README and all Forensics Question files. Record approved admins/users, server roles, services/ports, prohibited apps/files and protected passwords. Open Scoring Report and record starting score/time.

🟨 **FIX — Do this**

Answer or preserve forensic evidence before deleting users, files, applications, tasks or logs. Do not clear logs. Use the original question file for answers.

🟩 **VERIFY — Prove it**

Forensic answers are saved; required/prohibited lists and starting score are recorded.

<a id="s002"></a>
### S002 — Identify Server version, installation type and role

- [ ] **🎯 DO THIS — Identify Server version, installation type and role** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Server Manager → Local Server. PowerShell: Get-CimInstance Win32_OperatingSystem | Select Caption,Version,BuildNumber,ProductType; Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain,DomainRole.

🟨 **FIX — Do this**

ProductType 2 = DC; ProductType 3 = member/standalone. DomainRole 4/5 = DC, 3 = member, 2 = standalone. Do not use local-account commands for domain users on a DC.

🟩 **VERIFY — Prove it**

Correct OS/version and standalone/member/DC branch are known.

<a id="s003"></a>
### S003 — Open elevated PowerShell and preserve admin access

- [ ] **🎯 DO THIS — Open elevated PowerShell and preserve admin access** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Desktop: Start → type PowerShell → right-click → Run as administrator. Core: sign in with approved admin. Run whoami /all and whoami /groups.

🟨 **FIX — Do this**

Keep VM console and one elevated PowerShell open. Verify a second approved admin login before changing users, RDP, firewall, WinRM or GPO.

🟩 **VERIFY — Prove it**

Second admin path works; current PowerShell is elevated.

<a id="s004"></a>
### S004 — Create configuration backups

- [ ] **🎯 DO THIS — Create configuration backups** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run New-Item -ItemType Directory C:\CP-Backup -Force; secedit /export /cfg C:\CP-Backup\local-security.inf; netsh advfirewall export C:\CP-Backup\firewall.wfw; gpresult /h C:\CP-Backup\gpresult.html.

🟨 **FIX — Do this**

Before each later file/registry/GPO edit, export/copy that exact object to C:\CP-Backup. VMware snapshot: VM → Snapshot → Take Snapshot if permitted. Never overwrite originals.

🟩 **VERIFY — Prove it**

Backup folder contains exports and is accessible to admin.

<a id="s005"></a>
### S005 — Inventory roles, services, listeners and scoring

- [ ] **🎯 DO THIS — Inventory roles, services, listeners and scoring** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run Get-WindowsFeature | ? Installed; Get-Service | ? Status -eq Running; Get-NetTCPConnection -State Listen; Get-NetUDPEndpoint. Open Scoring Report.

🟨 **FIX — Do this**

Write down README-required client tests: domain login, DNS lookup, DHCP lease, IIS page, FTP transfer, SMB file access, RDP/WinRM. Do not disable a running service until its role is known.

🟩 **VERIFY — Prove it**

Baseline and client tests are documented; no changes made.

## 02 · Accounts, groups and administrator access

<a id="s006"></a>
### S006 — List local users (standalone/member only)

- [ ] **🎯 DO THIS — List local users (standalone/member only)** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Win+R → lusrmgr.msc → Users. PowerShell: Get-LocalUser | Format-Table Name,Enabled,PasswordRequired,PasswordExpires,LastLogon.

🟨 **FIX — Do this**

Compare local human users with README. Do not use Get-LocalUser to enumerate domain accounts on a DC; use ADUC/Get-ADUser instead.

🟩 **VERIFY — Prove it**

Every local account is approved, built-in/service or a confirmed unauthorized human account.

<a id="s007"></a>
### S007 — Disable an unauthorized local user

- [ ] **🎯 DO THIS — Disable an unauthorized local user** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

lusrmgr.msc → Users → exact user → Properties → Account is disabled. PowerShell: Disable-LocalUser -Name 'USER'.

🟨 **FIX — Do this**

Disable first and preserve home/evidence. If README explicitly requires deletion after evidence review: Remove-LocalUser -Name 'USER'. Do not delete built-in Administrator or service accounts.

🟩 **VERIFY — Prove it**

Get-LocalUser -Name USER shows Enabled=False or account absent; required logins work.

<a id="s008"></a>
### S008 — Correct local Administrators membership

- [ ] **🎯 DO THIS — Correct local Administrators membership** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

lusrmgr.msc → Groups → Administrators → Properties. PowerShell: Get-LocalGroupMember Administrators.

🟨 **FIX — Do this**

Remove exact unapproved member in GUI → select → Remove → Apply. PowerShell: Remove-LocalGroupMember -Group Administrators -Member 'DOMAIN\\USER'. Keep at least one approved admin and required domain admin group.

🟩 **VERIFY — Prove it**

Repeat Get-LocalGroupMember; approved admin can elevate in a fresh session.

<a id="s009"></a>
### S009 — Correct local Remote Desktop Users and Backup Operators

- [ ] **🎯 DO THIS — Correct local Remote Desktop Users and Backup Operators** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

lusrmgr.msc → Groups → Remote Desktop Users / Backup Operators. PowerShell: Get-LocalGroupMember 'Remote Desktop Users'; repeat for Backup Operators.

🟨 **FIX — Do this**

Remove exact unapproved member with Remove-LocalGroupMember -Group 'Remote Desktop Users' -Member 'DOMAIN\\USER' or GUI → Remove. Preserve required backup/RDP service identities.

🟩 **VERIFY — Prove it**

Group output matches README; required backup/RDP task works.

<a id="s010"></a>
### S010 — Disable Guest and check built-in Administrator

- [ ] **🎯 DO THIS — Disable Guest and check built-in Administrator** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run Get-LocalUser Guest,Administrator | Format-Table Name,Enabled,PasswordRequired. GUI: lusrmgr.msc → Users → Properties.

🟨 **FIX — Do this**

Disable Guest unless README requires it: Disable-LocalUser Guest. Do not disable built-in Administrator until another approved admin has elevated and README permits it.

🟩 **VERIFY — Prove it**

Guest is disabled where required; approved admin recovery remains.

<a id="s011"></a>
### S011 — Inventory domain users on a DC

- [ ] **🎯 DO THIS — Inventory domain users on a DC** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: dsa.msc → domain → Users and README-relevant OUs. PowerShell: Get-ADUser -Filter * -Properties Enabled,PasswordNeverExpires,PasswordNotRequired,LastLogonDate | Select Name,SamAccountName,Enabled,PasswordNeverExpires,PasswordNotRequired,LastLogonDate.

🟨 **FIX — Do this**

Compare human accounts with README. Preserve Administrator, krbtgt, computer objects, managed service accounts and required service users.

🟩 **VERIFY — Prove it**

Every human domain account is approved or identified for a specific correction.

<a id="s012"></a>
### S012 — Disable an unauthorized domain user

- [ ] **🎯 DO THIS — Disable an unauthorized domain user** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: dsa.msc → exact user → right-click → Disable Account. PowerShell: Disable-ADAccount -Identity 'USER'.

🟨 **FIX — Do this**

Disable rather than delete unless README specifically requires removal after evidence review. Never disable krbtgt, computer objects or required service accounts.

🟩 **VERIFY — Prove it**

Get-ADUser USER -Properties Enabled shows Enabled=False; domain logon still works.

<a id="s013"></a>
### S013 — Remove unauthorized Domain Admins / Enterprise Admins members

- [ ] **🎯 DO THIS — Remove unauthorized Domain Admins / Enterprise Admins members** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: dsa.msc → Users → Domain Admins / Enterprise Admins / Schema Admins → Properties → Members. PowerShell: Get-ADGroupMember 'Domain Admins' -Recursive.

🟨 **FIX — Do this**

Select exact unapproved person/group → Remove → Apply. PowerShell: Remove-ADGroupMember -Identity 'Domain Admins' -Members 'USER' -Confirm:$false. Preserve built-in Administrator and required nested groups.

🟩 **VERIFY — Prove it**

Repeat Get-ADGroupMember -Recursive; approved domain admin still works.

<a id="s014"></a>
### S014 — Remove unauthorized members from privileged AD groups

- [ ] **🎯 DO THIS — Remove unauthorized members from privileged AD groups** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Exact groups and expected membership**

On a DC open Server Manager → Tools → Active Directory Users and Computers. Inspect Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators, Server Operators, Print Operators, DnsAdmins and Group Policy Creator Owners.

PowerShell:

~~~powershell
$groups = 'Domain Admins','Enterprise Admins','Schema Admins','Administrators','Account Operators','Backup Operators','Server Operators','Print Operators','DnsAdmins','Group Policy Creator Owners'
foreach ($g in $groups) { Get-ADGroupMember -Identity $g -Recursive | Select @{n='Group';e={$g}},Name,SamAccountName,ObjectClass }
~~~

**Expected baseline:** Domain Admins, Enterprise Admins and Schema Admins contain only built-in Administrator and explicitly approved admin identities/groups. Administrators normally contains Domain Admins and Enterprise Admins plus built-in Administrator; preserve these. Operator groups should be empty unless README authorizes named operators. DnsAdmins and Group Policy Creator Owners should contain only approved DNS/GPO administrators.

🟨 **FIX — Exact GUI and PowerShell**

1. In ADUC open the exact group → Members.
2. Select the unapproved user/group object → Remove → Apply → OK.
3. PowerShell for one confirmed member: Remove-ADGroupMember -Identity 'GROUP' -Members 'DOMAIN\USER' -Confirm:$false.
4. If the unapproved person is nested inside a legitimate group, remove the person from the nested group, not the legitimate nested group.
5. Never remove Administrator, Domain Admins/Enterprise Admins from Administrators, or required service identities.

🟩 **VERIFY**

Repeat Get-ADGroupMember -Identity 'GROUP' -Recursive. Confirm only approved identities remain; test fresh authorized domain-admin logon and required DNS/GPO/backup operations.

<a id="s015"></a>
### S015 — Inspect nested groups and service identities

- [ ] **🎯 DO THIS — Inspect nested groups and service identities** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find exact risky identities**

DC only:

~~~powershell
Get-ADGroupMember 'Domain Admins' -Recursive
Get-ADUser -Filter * -Properties ServicePrincipalName,TrustedForDelegation,PasswordNeverExpires,PasswordNotRequired,DoesNotRequirePreAuth | Where-Object {$_.TrustedForDelegation -or $_.PasswordNotRequired -or $_.DoesNotRequirePreAuth}
Get-ADServiceAccount -Filter *
Get-CimInstance Win32_Service | Select Name,StartName,State,PathName
~~~

**Expected baseline:** nested privileged membership resolves only to README-approved admins. Service accounts/gMSAs are used by named services/tasks and are not Domain Admins. Unconstrained delegation, PasswordNotRequired and DoNotRequirePreAuth should be absent from ordinary human accounts; delegation exceptions must match a named service role.

🟨 **FIX**

- For an unauthorized nested human member: ADUC → nested group → Members → select user → Remove.
- For an ordinary user with PasswordNotRequired: Set-ADUser USER -PasswordNotRequired $false.
- For an ordinary user with PasswordNeverExpires: Set-ADUser USER -PasswordNeverExpires $false.
- For an ordinary user with unconstrained delegation: Set-ADAccountControl USER -TrustedForDelegation $false.
- Do not change service-account flags until you identify its service and confirm it does not depend on that setting.

🟩 **VERIFY**

Re-run the AD queries. Confirm required services/tasks still run under intended identities and no unapproved human remains in privileged groups.

<a id="s016"></a>
### S016 — Check local password policy (standalone/member)

- [ ] **🎯 DO THIS — Check local password policy (standalone/member)** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Win+R → secpol.msc → Account Policies → Password Policy. PowerShell: net accounts.

🟨 **FIX — Do this**

Set README values in secpol.msc by double-clicking each item → enter value → Apply. Terminal alternative for age/length/history: net accounts /minpwlen:VALUE /maxpwage:DAYS /minpwage:DAYS /uniquepw:COUNT. Enable complexity in secpol.msc.

🟩 **VERIFY — Prove it**

net accounts and secpol.msc show requested values; test only a disposable account.

<a id="s017"></a>
### S017 — Check domain password policy on a DC

- [ ] **🎯 DO THIS — Check domain password policy on a DC** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: gpmc.msc → Forest → Domains → domain → Group Policy Objects → Default Domain Policy (or actual domain-root-linked account-policy GPO) → Edit → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy.

🟨 **FIX — Do this**

Set only README values for length, complexity, history, age and reversible encryption. Right-click the owning GPO → Back Up before editing. Do not create an OU GPO for domain-wide password policy.

🟩 **VERIFY — Prove it**

Get-ADDefaultDomainPasswordPolicy shows intended values; disposable domain test account can change password.

<a id="s018"></a>
### S018 — Inspect fine-grained password policies

- [ ] **🎯 DO THIS — Inspect fine-grained password policies** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: PowerShell Get-ADFineGrainedPasswordPolicy -Filter *; Get-ADUserResultantPasswordPolicy USER. GUI: ADAC → System → Password Settings Container.

🟨 **FIX — Do this**

Do not delete a FGPP simply because it exists. Open the policy → Properties → Directly Applies To; remove only a planted principal. Correct only the bad policy value; preserve intended scope.

🟩 **VERIFY — Prove it**

Get-ADUserResultantPasswordPolicy USER shows intended effective policy.

<a id="s019"></a>
### S019 — Set account lockout policy

- [ ] **🎯 DO THIS — Set account lockout policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Standalone/member: secpol.msc → Account Policies → Account Lockout Policy. DC: GPMC → domain-root account-policy GPO → same path.

🟨 **FIX — Do this**

Set README threshold, duration and reset counter. Do not set no-lockout unless required. Never deliberately lock the active administrator.

🟩 **VERIFY — Prove it**

Standalone: net accounts. DC: Get-ADDefaultDomainPasswordPolicy | Select LockoutThreshold,LockoutDuration,LockoutObservationWindow.

<a id="s020"></a>
### S020 — Reset required user password safely

- [ ] **🎯 DO THIS — Reset required user password safely** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Local: lusrmgr.msc → Users → right-click user → Set Password. AD: dsa.msc → user → Reset Password. PowerShell local: Set-LocalUser -Name USER -Password (Read-Host -AsSecureString). AD: Set-ADAccountPassword -Identity USER -Reset -NewPassword (Read-Host -AsSecureString).

🟨 **FIX — Do this**

Use only the README-required password. Never put passwords in commands, scripts or notes. Require change at next logon only if the README says so.

🟩 **VERIFY — Prove it**

User completes a fresh authorized logon; password policy accepts the password.

## 04 · Local security policy, Group Policy and auditing

<a id="s021"></a>
### S021 — Enable UAC and secure elevation

- [ ] **🎯 DO THIS — Enable UAC and secure elevation** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

secpol.msc → Local Policies → Security Options → User Account Control entries. PowerShell: Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System.

🟨 **FIX — Do this**

Enable UAC; never set EnableLUA=0. Set admin prompt and secure desktop to README values in secpol.msc or winning GPO. Do not edit registry if GPO owns the value.

🟩 **VERIFY — Prove it**

Re-query registry and test that an admin operation prompts/elevates correctly.

<a id="s022"></a>
### S022 — Set local audit policy

- [ ] **🎯 DO THIS — Set local audit policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Standalone/member: secpol.msc → Local Policies → Audit Policy / Advanced Audit Policy Configuration. PowerShell: auditpol /get /category:*.

🟨 **FIX — Do this**

Enable README-required subcategories in GUI or auditpol /set /subcategory:"Logon" /success:enable /failure:enable. Repeat only for required categories; do not enable all high-volume auditing.

🟩 **VERIFY — Prove it**

auditpol /get /category:* shows requested state; test logon event appears in Event Viewer → Windows Logs → Security.

<a id="s023"></a>
### S023 — Set DC audit policy in Domain Controllers GPO

- [ ] **🎯 DO THIS — Set DC audit policy in Domain Controllers GPO** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: gpmc.msc → GPO linked to Domain Controllers OU → Edit → Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration.

🟨 **FIX — Do this**

Enable required Account Logon, Account Management, Logon/Logoff, Policy Change and Directory Service Changes subcategories. Back up exact GPO first; do not edit domain-root GPO for DC-only auditing.

🟩 **VERIFY — Prove it**

gpupdate /target:computer /force; auditpol /get /category:*; inspect fresh Security/Directory Service events.

<a id="s024"></a>
### S024 — Correct User Rights Assignment

- [ ] **🎯 DO THIS — Correct User Rights Assignment** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find the exact right and expected principals**

Open secpol.msc → Local Policies → User Rights Assignment. On a DC use GPMC → Group Policy Results to identify the winning GPO; DC-specific rights normally belong in the Domain Controllers OU GPO.

Common expectations:
- Act as part of the operating system, Debug programs, Load/unload device drivers and Take ownership: normally Administrators/SYSTEM only.
- Log on as a service / Log on as a batch job: only the exact service/task identities plus administrators.
- Allow log on locally / through Remote Desktop Services: approved users/admins only.
- Deny logon rights: must not accidentally include Administrators or required service identities.
- Access this computer from the network: preserve domain/client groups required for AD, SMB and management.

🟨 **FIX**

1. Double-click the exact right named by the README.
2. Select the unauthorized principal → Remove. To add the approved principal, Add User or Group → enter DOMAIN\GROUP → Check Names → OK.
3. Add the approved replacement before removing a broad entry.
4. On a DC edit the GPO that owns the setting, not a local policy that will be overwritten.

🟩 **VERIFY**

Run gpupdate /force; gpresult /h C:\CP-Backup\rights.html. Reopen the exact right and test approved console, network, RDP and service logons.

<a id="s025"></a>
### S025 — Correct security options and winning GPO

- [ ] **🎯 DO THIS — Correct security options and winning GPO** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run gpresult /h C:\CP-Backup\policy.html; open secpol.msc → Local Policies → Security Options. DC/member: use GPMC to identify the winning GPO.

🟨 **FIX — Do this**

Open the exact option from README → set requested Enabled/Disabled/value → Apply. If GPO overrides local policy, edit that GPO, not secpol.msc. Do not change NTLM/LDAP/SMB compatibility blindly.

🟩 **VERIFY — Prove it**

gpupdate /force; rerun gpresult; test required login and service.

<a id="s026"></a>
### S026 — Find and remove a planted Group Policy

- [ ] **🎯 DO THIS — Find and remove a planted Group Policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Identify GPOs, links and effective settings**

DC only:

~~~powershell
Get-GPO -All | Select DisplayName,Id,GpoStatus,CreationTime,ModificationTime
Get-GPInheritance -Target 'DC=DOMAIN,DC=LOCAL'
Get-GPInheritance -Target 'OU=Domain Controllers,DC=DOMAIN,DC=LOCAL'
gpresult /h C:\CP-Backup\before.html
~~~

**Expected baseline:** Default Domain Policy and Default Domain Controllers Policy are normal. Other GPOs can be legitimate. Inspect each candidate's Settings report, links, security filtering and owner. An unfamiliar name alone is not evidence of compromise.

🟨 **FIX**

1. GPMC → Group Policy Objects → select candidate → Settings tab; identify the exact bad setting.
2. If one setting is wrong, right-click GPO → Edit → navigate to that exact policy and set it to Not Configured or the README-required value.
3. If the whole GPO is confirmed planted, remove its links from each domain/OU first (OU → Linked Group Policy Objects → select exact GPO → Remove), then right-click the GPO → Delete.
4. Never delete Default Domain Policy or Default Domain Controllers Policy as a shortcut.

🟩 **VERIFY**

Run gpupdate /force and gpresult /h C:\CP-Backup\after.html. Confirm the bad setting/link is gone and required GPOs still apply.

<a id="s027"></a>
### S027 — Check Defender provider and service

- [ ] **🎯 DO THIS — Check Defender provider and service** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Windows Security → Virus & threat protection. PowerShell: Get-MpComputerStatus; Get-Service WinDefend; inspect approved third-party AV provider.

🟨 **FIX — Do this**

If Defender is the required provider and installed, set WinDefend Automatic and start it: Set-Service WinDefend -StartupType Automatic; Start-Service WinDefend. Do not force Defender out of passive mode when approved AV is active.

🟩 **VERIFY — Prove it**

Get-MpComputerStatus shows expected state; approved AV remains active.

<a id="s028"></a>
### S028 — Enable Defender real-time and cloud protection

- [ ] **🎯 DO THIS — Enable Defender real-time and cloud protection** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Windows Security → Virus & threat protection → Manage settings. PowerShell: Get-MpPreference | Select DisableRealtimeMonitoring,MAPSReporting,SubmitSamplesConsent.

🟨 **FIX — Do this**

Turn on README-required protections. If not policy-managed: Set-MpPreference -DisableRealtimeMonitoring $false; Set-MpPreference -MAPSReporting Advanced. Do not override domain GPO/third-party AV policy.

🟩 **VERIFY — Prove it**

Get-MpComputerStatus/Get-MpPreference show required protection; server app still works.

<a id="s029"></a>
### S029 — Remove planted Defender exclusions

- [ ] **🎯 DO THIS — Remove planted Defender exclusions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

PowerShell: Get-MpPreference | Select -Expand ExclusionPath; repeat ExclusionProcess, ExclusionExtension. GUI: Windows Security → Manage settings → Exclusions.

🟨 **FIX — Do this**

Remove exact confirmed planted value: Remove-MpPreference -ExclusionPath 'C:\BADPATH'; or -ExclusionProcess 'bad.exe'; or -ExclusionExtension '.bad'. Do not remove documented IIS/SQL/backup exclusions.

🟩 **VERIFY — Prove it**

Re-run Get-MpPreference; bad value absent; required workload still functions.

<a id="s030"></a>
### S030 — Update Defender signatures and scan

- [ ] **🎯 DO THIS — Update Defender signatures and scan** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Windows Security → Virus & threat protection → Protection updates → Check for updates. PowerShell: Get-MpComputerStatus | Select AntivirusSignatureLastUpdated; Update-MpSignature.

🟨 **FIX — Do this**

After evidence preservation and if workload permits: Start-MpScan -ScanType QuickScan. Do not delete quarantine evidence needed for forensics.

🟩 **VERIFY — Prove it**

Signature timestamp is current; scan completes; required service remains healthy.

<a id="s031"></a>
### S031 — Install Windows security updates

- [ ] **🎯 DO THIS — Install Windows security updates** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Settings → Windows Update / Update & Security → Check for updates. Server Core: sconfig → Download and Install Updates. PowerShell: Get-HotFix | Sort InstalledOn -Descending | Select -First 10.

🟨 **FIX — Do this**

Use configured WSUS/domain update source. Install approved updates; do not force a Windows Server release upgrade. Reboot only when permitted and needed.

🟩 **VERIFY — Prove it**

Get-HotFix shows installed updates; required AD/DNS/IIS/SMB roles pass tests after reboot.

## 06 · Firewall, RDP and remote management

<a id="s032"></a>
### S032 — Set automatic update policy

- [ ] **🎯 DO THIS — Set automatic update policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

gpedit.msc → Computer Configuration → Administrative Templates → Windows Components → Windows Update → Configure Automatic Updates. DC: edit owning GPO. Core: sconfig update settings.

🟨 **FIX — Do this**

Set the README-required mode/schedule. Do not override WSUS/domain policy with public Microsoft Update. Apply policy and run gpupdate.

🟩 **VERIFY — Prove it**

gpresult /h C:\CP-Backup\updates.html shows effective setting; Windows Update service remains available.

<a id="s033"></a>
### S033 — Enable Windows Firewall profiles

- [ ] **🎯 DO THIS — Enable Windows Firewall profiles** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: wf.msc → Windows Defender Firewall Properties → Domain/Private/Public. PowerShell: Get-NetFirewallProfile.

🟨 **FIX — Do this**

Set required profiles on: Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True. Keep inbound default Block only after required role rules are confirmed; do not change outbound policy blindly.

🟩 **VERIFY — Prove it**

Get-NetFirewallProfile shows Enabled=True; test RDP/WinRM and required role clients.

<a id="s034"></a>
### S034 — Disable one unauthorized firewall rule

- [ ] **🎯 DO THIS — Disable one unauthorized firewall rule** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected firewall baseline**

Run:

~~~powershell
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
Get-NetFirewallRule -Enabled True -Direction Inbound | Select DisplayName,Name,Action,Profile
Get-NetFirewallRule -Enabled True -Direction Inbound | Get-NetFirewallAddressFilter
~~~

**Expected baseline:** Domain, Private and Public profiles enabled; inbound default Block; outbound default Allow unless README says otherwise. Allow rules should be limited to the profiles, programs, ports and remote IP ranges needed for actual server roles. On a DC preserve AD DS, DNS, Kerberos, LDAP, RPC, SMB, DFSR and management traffic.

🟨 **FIX**

1. Open wf.msc → Inbound Rules → double-click the exact suspicious rule.
2. Inspect Programs and Services, Protocols and Ports, Scope, Advanced and General.
3. If it is confirmed unauthorized, right-click → Disable Rule. PowerShell: Disable-NetFirewallRule -Name 'EXACT_RULE_NAME'.
4. Do not delete broad rule groups or built-in AD/DNS/SMB/RPC rules. If a required rule is too broad, edit Scope → Remote IP address → These IP addresses and enter approved management/client subnets.

🟩 **VERIFY**

Get-NetFirewallRule -Name 'EXACT_RULE_NAME' shows disabled; Get-NetFirewallProfile shows profiles enabled. Test RDP/WinRM and every required client transaction.

<a id="s035"></a>
### S035 — Secure Remote Desktop and authorized users

- [ ] **🎯 DO THIS — Secure Remote Desktop and authorized users** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Server Manager → Local Server → Remote Desktop; System Properties → Remote tab. Review lusrmgr.msc → Groups → Remote Desktop Users. PowerShell: Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server -Name fDenyTSConnections.

🟨 **FIX — Do this**

If RDP required, enable NLA and limit group membership to approved accounts. If prohibited, disable RDP in System Properties and disable exact RDP firewall rules. Prove console access before disconnecting.

🟩 **VERIFY — Prove it**

Test second RDP session from approved client; if disabled, port 3389 is not reachable from unauthorized client.

<a id="s036"></a>
### S036 — Secure WinRM and PowerShell remoting

- [ ] **🎯 DO THIS — Secure WinRM and PowerShell remoting** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run Get-Service WinRM; winrm get winrm/config; Get-NetFirewallRule -DisplayGroup 'Windows Remote Management'. GUI: Server Manager → Local Server → Remote Management.

🟨 **FIX — Do this**

If required, keep WinRM enabled and restrict firewall RemoteAddress to approved management IPs. Remove unapproved TrustedHosts entries. If not required, disable only after checking Server Manager/automation dependency.

🟩 **VERIFY — Prove it**

From approved admin host run Test-WSMan SERVER; unapproved source cannot connect when scope restriction is required.

## 07 · Services, roles and required applications

<a id="s037"></a>
### S037 — Inventory running services and dependencies

- [ ] **🎯 DO THIS — Inventory running services and dependencies** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: services.msc; PowerShell: Get-CimInstance Win32_Service | Select Name,DisplayName,State,StartMode,StartName,PathName | Sort Name.

🟨 **FIX — Do this**

For suspicious service, record exact service name, binary path, account and dependencies. Do not disable services by unfamiliar name alone; compare with README role list.

🟩 **VERIFY — Prove it**

Every running service is required, security-related or explicitly identified for removal.

<a id="s038"></a>
### S038 — Disable a confirmed unauthorized service

- [ ] **🎯 DO THIS — Disable a confirmed unauthorized service** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

services.msc → exact service → Stop → Startup type Disabled → Apply. PowerShell: Stop-Service -Name 'SERVICE'; Set-Service -Name 'SERVICE' -StartupType Disabled.

🟨 **FIX — Do this**

Run only for a service identified as prohibited/unneeded. If Stop-Service reports dependent services, inspect Get-Service SERVICE -DependentServices and cancel rather than force. Never disable required AD/DNS/KDC/Netlogon/DFSR/RPC/EventLog/SMB services.

🟩 **VERIFY — Prove it**

Get-Service SERVICE shows Stopped; startup type Disabled; required client tests pass.

<a id="s039"></a>
### S039 — Secure Print Spooler and Point-and-Print

- [ ] **🎯 DO THIS — Secure Print Spooler and Point-and-Print** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

services.msc → Print Spooler. GPO/gpedit → Computer Configuration → Administrative Templates → Printers → Limits print driver installation to Administrators / Point and Print Restrictions.

🟨 **FIX — Do this**

If printing not required, set Spooler Disabled and stop it. If required, keep service and enable driver installation restriction in winning GPO; set elevation prompts per README.

🟩 **VERIFY — Prove it**

Required printer works; standard users cannot install print drivers.

<a id="s040"></a>
### S040 — Inspect installed roles and features

- [ ] **🎯 DO THIS — Inspect installed roles and features** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Compare actual roles with README**

~~~powershell
Get-WindowsFeature | Where-Object Installed | Format-Table Name,DisplayName
Get-Service | Where-Object Status -eq Running | Sort-Object Name | Format-Table Name,DisplayName
~~~

**Expected baseline:** only README-required roles and their dependencies should be installed. AD-Domain-Services, DNS, DHCP, File-Services, Web-Server, Hyper-V and Remote-Desktop-Services are legitimate when assigned. A role being installed is not itself a vulnerability.

🟨 **FIX**

1. Open Server Manager → Manage → Remove Roles and Features.
2. Select the exact prohibited role/feature named by README/scoring evidence.
3. On Role Services, uncheck only that component.
4. Read the dependency/removal warning. If it lists a required role, cancel.
5. Confirm removal only when explicitly prohibited and no required role depends on it. PowerShell: Uninstall-WindowsFeature -Name FEATURE.

🟩 **VERIFY**

Run Get-WindowsFeature | Where-Object Installed. Test every required role function from an approved client; reboot only if the wizard requires it and time permits.

<a id="s041"></a>
### S041 — Remove one prohibited Windows feature

- [ ] **🎯 DO THIS — Remove one prohibited Windows feature** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

PowerShell: Get-WindowsFeature FEATURE; GUI: Server Manager → Remove Roles and Features → select exact feature → review dependencies.

🟨 **FIX — Do this**

Remove only README-prohibited feature: Uninstall-WindowsFeature -Name FEATURE. Do not use wildcard removal or remove management tools unless explicitly required.

🟩 **VERIFY — Prove it**

Get-WindowsFeature FEATURE shows not installed; required server roles still work.

<a id="s042"></a>
### S042 — Secure IIS site and bindings

- [ ] **🎯 DO THIS — Secure IIS site and bindings** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

IIS Manager (inetmgr) → Sites → site → Bindings. PowerShell: Get-Website; Get-WebBinding.

🟨 **FIX — Do this**

Remove an unused test site only if prohibited. Correct required hostname/IP/port/certificate to README. Do not delete a site hosting required application.

🟩 **VERIFY — Prove it**

Browse required hostname from client; Get-Website/bindings match intended service.

<a id="s043"></a>
### S043 — Disable IIS directory browsing and unused WebDAV

- [ ] **🎯 DO THIS — Disable IIS directory browsing and unused WebDAV** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

IIS Manager → site → Directory Browsing → Disable. PowerShell: Get-WebConfigurationProperty -Filter /system.webServer/directoryBrowse -Name enabled -PSPath 'IIS:\'.

🟨 **FIX — Do this**

Set-WebConfigurationProperty -Filter /system.webServer/directoryBrowse -Name enabled -Value $false -PSPath 'IIS:\'. Remove WebDAV role feature only if unused; do not break required upload endpoint.

🟩 **VERIFY — Prove it**

Directory URL no longer lists files; required pages/upload still work.

<a id="s044"></a>
### S044 — Correct IIS application-pool identity and folder access

- [ ] **🎯 DO THIS — Correct IIS application-pool identity and folder access** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

IIS Manager → Application Pools → pool → Advanced Settings → Identity. Inspect site folder Properties → Security. PowerShell: Get-ChildItem IIS:\AppPools.

🟨 **FIX — Do this**

Use ApplicationPoolIdentity or approved service account unless app requires a different identity. Grant Modify only to upload/data folders and Read/Execute to site content. Do not run pool as Administrator.

🟩 **VERIFY — Prove it**

Recycle pool; site returns expected page; identity and NTFS permissions are least privilege.

<a id="s045"></a>
### S045 — Enable IIS logs and inspect suspicious web files

- [ ] **🎯 DO THIS — Enable IIS logs and inspect suspicious web files** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

IIS Manager → site → Logging; inspect web root and upload directories. PowerShell: Get-ChildItem C:\inetpub\wwwroot -Recurse -Force -File | Select FullName,Length,LastWriteTime.

🟨 **FIX — Do this**

Enable logs to protected directory if required. Preserve evidence/hash before quarantining a confirmed web shell; move exact file to C:\CP-Backup\Quarantine. Do not delete unknown app code by extension alone.

🟩 **VERIFY — Prove it**

A test request appears in logs; confirmed malicious file is not served; required site works.

## 08 · AD, DNS, DHCP and domain health

<a id="s046"></a>
### S046 — Secure FTP authentication and authorization

- [ ] **🎯 DO THIS — Secure FTP authentication and authorization** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

IIS Manager → FTP site → FTP Authentication, FTP Authorization Rules, FTP SSL Settings, User Isolation. Inspect FTP firewall ports.

🟨 **FIX — Do this**

Disable Anonymous Authentication unless README requires it. Add exact approved users/groups with required read/write rights. Require SSL if client supports it; preserve passive port range.

🟩 **VERIFY — Prove it**

Approved FTP client logs in/transfers; anonymous and unapproved login is rejected.

<a id="s047"></a>
### S047 — Inspect DNS service, zones and forwarders

- [ ] **🎯 DO THIS — Inspect DNS service, zones and forwarders** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected DNS configuration**

DNS Manager → server → Forward Lookup Zones / Reverse Lookup Zones; server Properties → Forwarders. PowerShell:

~~~powershell
Get-Service DNS
Get-DnsServerZone | Format-Table ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Get-DnsServerForwarder
Get-DnsServerRecursion
~~~

**Expected baseline:** a DC normally hosts its AD-integrated domain zone and required _msdcs/SRV records; domain clients use internal DNS. Forwarders are the README/network-approved resolver IPs. Recursion is normally enabled for intended internal clients, not exposed to untrusted networks. No unknown zone or unexpected A/NS/SRV record should point to an unauthorized host.

🟨 **FIX**

1. DNS Manager → Forward Lookup Zones → actual domain → inspect records. Delete a record only when hostname/IP is confirmed unauthorized and not a DC/service/client record.
2. Server → Properties → Forwarders → Edit → remove the exact unapproved IP; add only approved forwarder IPs.
3. Preserve AD-integrated zones, _msdcs and DC SRV records.
4. Keep DNS running on a required DC.

🟩 **VERIFY**

From a domain client run Resolve-DnsName DOMAIN and Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.DOMAIN. Confirm internal names and required external lookups resolve.

<a id="s048"></a>
### S048 — Restrict DNS zone transfers

- [ ] **🎯 DO THIS — Restrict DNS zone transfers** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DNS Manager → zone → Properties → Zone Transfers. PowerShell: Get-DnsServerZone | Select ZoneName,SecureSecondaries,SecondaryServers.

🟨 **FIX — Do this**

If no secondary is required: Set-DnsServerPrimaryZone -Name 'ZONE' -SecureSecondaries NoTransfer. If required, choose TransferToSecureServers and add exact secondary IPs.

🟩 **VERIFY — Prove it**

Approved secondary transfer succeeds; unauthorized host AXFR is denied.

<a id="s049"></a>
### S049 — Set secure dynamic DNS updates

- [ ] **🎯 DO THIS — Set secure dynamic DNS updates** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DNS Manager → AD-integrated zone → Properties → General → Dynamic updates → Secure only. PowerShell: Get-DnsServerZone | Select ZoneName,IsDsIntegrated,DynamicUpdate.

🟨 **FIX — Do this**

Select Secure only for AD-integrated zone where supported. Do not apply to file-backed zones or clients that require another update mode without a plan.

🟩 **VERIFY — Prove it**

Authorized domain client updates record; unauthorized update is rejected.

<a id="s050"></a>
### S050 — Inspect DHCP scope, options and reservations

- [ ] **🎯 DO THIS — Inspect DHCP scope, options and reservations** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected scope values**

~~~powershell
Get-DhcpServerv4Scope | Format-Table ScopeId,StartRange,EndRange,SubnetMask,State
Get-DhcpServerv4OptionValue
Get-DhcpServerv4Reservation -ScopeId SUBNET
Get-DhcpServerv4Lease -ScopeId SUBNET
~~~

**Expected baseline:** each active scope matches the README subnet/range; exclusions protect server/static addresses; option 003 is the correct gateway, 006 the internal DNS server(s), and 015 the correct domain suffix. Reservations match documented MAC-to-IP assignments. The DHCP server must not lease outside the intended subnet or advertise public DNS to domain clients.

🟨 **FIX**

1. DHCP console → IPv4 → exact scope → Scope Options. Double-click Router (003), DNS Servers (006) or DNS Domain Name (015); enter the approved values.
2. Address Pool → add required exclusions; Reservations → delete only a confirmed planted reservation.
3. PowerShell examples: Set-DhcpServerv4OptionValue -ScopeId SUBNET -Router GATEWAY; Set-DhcpServerv4OptionValue -ScopeId SUBNET -DnsServer INTERNAL_DNS.
4. Do not change the range or delete leases without a specific mismatch.

🟩 **VERIFY**

Renew a test client lease with ipconfig /release then ipconfig /renew. Run ipconfig /all; verify address, gateway, DNS and suffix. Confirm required reservations remain.

<a id="s051"></a>
### S051 — Check DHCP server authorization

- [ ] **🎯 DO THIS — Check DHCP server authorization** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**

~~~powershell
Get-DhcpServerInDC
Get-Service DHCPServer
~~~

**Expected baseline:** only approved DHCP server(s) for this AD domain appear in Get-DhcpServerInDC. A rogue authorized server can hand out malicious gateway/DNS options; an unlisted required server may be unable to serve clients.

🟨 **FIX**

Authorize the exact approved server: Add-DhcpServerInDC -DnsName 'SERVER.DOMAIN' -IPAddress 'SERVER_IP'. Remove a confirmed rogue authorization: Remove-DhcpServerInDC -DnsName 'BADSERVER.DOMAIN' -IPAddress 'BAD_IP'. Do not remove the active required server.

🟩 **VERIFY**

Run Get-DhcpServerInDC again and renew a test client lease. Confirm it receives the approved server's scope/options.

<a id="s052"></a>
### S052 — Check AD DS, SYSVOL and replication health

- [ ] **🎯 DO THIS — Check AD DS, SYSVOL and replication health** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: dcdiag /q; dcdiag /test:dns; repadmin /replsummary; Get-Service NTDS,KDC,Netlogon,DFSR,DNS,W32Time. Event Viewer → Directory Service, DNS Server, DFS Replication.

🟨 **FIX — Do this**

Do not repair imaginary replication partners in a single-DC lab. Fix only a specific reported issue with the relevant AD/DNS/DFSR procedure. Never disable NTDS or Netlogon as hardening.

🟩 **VERIFY — Prove it**

dcdiag has no unexplained errors; SYSVOL/NETLOGON open; domain logon works.

<a id="s053"></a>
### S053 — Check domain time synchronization

- [ ] **🎯 DO THIS — Check domain time synchronization** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run w32tm /query /status; w32tm /query /source; Get-Service W32Time. DC: netdom query fsmo.

🟨 **FIX — Do this**

Keep W32Time enabled. Domain members use domain hierarchy. Configure approved upstream peers only on the PDC emulator if required; do not set every DC to public NTP.

🟩 **VERIFY — Prove it**

w32tm reports synchronized; Kerberos/domain logon and TLS work.

<a id="s054"></a>
### S054 — Inspect SMB shares and guest access

- [ ] **🎯 DO THIS — Inspect SMB shares and guest access** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected shares**

~~~powershell
Get-SmbShare | Format-Table Name,Path,Description,Special
Get-SmbServerConfiguration | Select EnableSMB1Protocol,EnableSMB2Protocol,EnableSecuritySignature,RequireSecuritySignature,EnableGuestAccess
Get-SmbShareAccess -Name 'SHARE'
~~~

**Expected baseline:** keep administrative shares ADMIN$, C$, IPC$, and on a DC SYSVOL/NETLOGON. Keep every README-required data share. Guest access should be disabled unless README explicitly requires it. SMB2/SMB3 should be enabled; SMB1 should be disabled unless a documented legacy client requires it.

🟨 **FIX**

For a confirmed prohibited data share: Remove-SmbShare -Name 'SHARE' -Force. To disable guest access when not required: Set-SmbServerConfiguration -EnableGuestAccess $false -Force. Do not remove built-in administrative or AD shares.

🟩 **VERIFY**

Run Get-SmbShare and Get-SmbServerConfiguration again. Test approved client access to every required share; confirm guest access is rejected.

<a id="s055"></a>
### S055 — Correct share permissions

- [ ] **🎯 DO THIS — Correct share permissions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Share Properties → Share Permissions. PowerShell: Get-SmbShareAccess -Name SHARE.

🟨 **FIX — Do this**

Remove exact unapproved share grant: Revoke-SmbShareAccess -Name SHARE -AccountName 'DOMAIN\\USER' -Force. Add approved read/change with Grant-SmbShareAccess. Preserve service identities.

🟩 **VERIFY — Prove it**

Get-SmbShareAccess shows intended entries; approved read/write succeeds; unauthorized access denied.

<a id="s056"></a>
### S056 — Correct NTFS permissions on share folder

- [ ] **🎯 DO THIS — Correct NTFS permissions on share folder** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Folder Properties → Security → Advanced → Effective Access. PowerShell: Get-Acl 'D:\SHARE' | Format-List.

🟨 **FIX — Do this**

Add approved access before removing broad ACE. In Advanced Security → Add → Select a principal → choose exact Read/Modify. Remove only the exact unwanted ACE. Never run icacls /reset /T on a whole share.

🟩 **VERIFY — Prove it**

Test as approved and unapproved accounts; effective access matches README.

<a id="s057"></a>
### S057 — Require SMB signing when compatible

- [ ] **🎯 DO THIS — Require SMB signing when compatible** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run Get-SmbServerConfiguration | Select EnableSecuritySignature,RequireSecuritySignature; identify required clients.

🟨 **FIX — Do this**

If README requires and all clients support it: Set-SmbServerConfiguration -RequireSecuritySignature $true -Force. Do not enforce blindly on legacy clients or DC shares.

🟩 **VERIFY — Prove it**

Re-query setting; test every required SMB client.

<a id="s058"></a>
### S058 — Disable SMB1 when no required legacy dependency

- [ ] **🎯 DO THIS — Disable SMB1 when no required legacy dependency** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Run Get-WindowsFeature FS-SMB1; Get-SmbServerConfiguration | Select EnableSMB1Protocol.

🟨 **FIX — Do this**

If prohibited and no required client uses it: Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force; remove FS-SMB1 only if installed and permitted. Keep SMB2/3 enabled.

🟩 **VERIFY — Prove it**

SMB1 disabled; SMB2/3 share access works.

<a id="s059"></a>
### S059 — Remove prohibited installed applications

- [ ] **🎯 DO THIS — Remove prohibited installed applications** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: appwiz.cpl → select exact README-banned app → Uninstall. Inventory: Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Select DisplayName,UninstallString.

🟨 **FIX — Do this**

Use the app's own uninstaller for the exact prohibited app. Do not use Win32_Product (can trigger MSI repair). Preserve server management tools, scoring software, antivirus and required dependencies.

🟩 **VERIFY — Prove it**

App absent from Programs and Features; required applications still launch.

<a id="s060"></a>
### S060 — Remove prohibited games

- [ ] **🎯 DO THIS — Remove prohibited games** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: Start → All Apps / Settings → Apps / appwiz.cpl. Store inventory: Get-AppxPackage -AllUsers | Select Name,PackageFullName.

🟨 **FIX — Do this**

Uninstall exact game/launcher through its uninstaller. Store package: Get-AppxPackage -AllUsers -Name 'PACKAGE' | Remove-AppxPackage -AllUsers only if supported; otherwise Settings → Apps → Installed apps → Uninstall. Do not remove system/Xbox components by wildcard.

🟩 **VERIFY — Prove it**

Game and launcher absent; server roles and required apps work.

## 10 · Prohibited software, games and media

<a id="s061"></a>
### S061 — Remove prohibited music/audio files

- [ ] **🎯 DO THIS — Remove prohibited music/audio files** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

File Explorer: each C:\Users\USER\Music, Downloads, Desktop, Public and Recycle Bin; View → Show → Hidden items. Search: Get-ChildItem C:\Users,C:\Public,C:\Temp -Recurse -Force -File -Include *.mp3,*.wav,*.flac,*.m4a,*.aac,*.ogg -ErrorAction SilentlyContinue.

🟨 **FIX — Do this**

Preserve forensic evidence first. Delete only exact README-prohibited file: Remove-Item -LiteralPath 'C:\Users\USER\Music\file.mp3'. Empty Recycle Bin only after review. Keep app sounds and required media.

🟩 **VERIFY — Prove it**

Repeat search; prohibited audio absent from profiles and Recycle Bin.

<a id="s062"></a>
### S062 — Remove prohibited videos and media archives

- [ ] **🎯 DO THIS — Remove prohibited videos and media archives** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

File Explorer: inspect Videos, Downloads, Desktop, Public, hidden folders and Recycle Bin. Search: Get-ChildItem C:\Users,C:\Public,C:\Temp -Recurse -Force -File -Include *.mp4,*.avi,*.mkv,*.mov,*.wmv,*.webm,*.torrent -ErrorAction SilentlyContinue.

🟨 **FIX — Do this**

Check each exact file against README/forensics; remove only prohibited file with Remove-Item -LiteralPath 'EXACT_PATH'. Do not wildcard-delete media, archives or IIS upload content.

🟩 **VERIFY — Prove it**

Repeat search; prohibited files absent; required app/content folders remain.

<a id="s063"></a>
### S063 — Remove prohibited portable tools and archives

- [ ] **🎯 DO THIS — Remove prohibited portable tools and archives** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

File Explorer: View → Show → Hidden items; inspect Downloads, Desktop, Public, ProgramData and Temp. PowerShell: Get-ChildItem C:\Users,C:\ProgramData,C:\Temp -Recurse -Force -File -Include *.exe,*.ps1,*.bat,*.cmd,*.zip -ErrorAction SilentlyContinue.

🟨 **FIX — Do this**

Identify exact prohibited tool from README. Preserve evidence/hash, then remove exact path with Remove-Item -LiteralPath 'PATH'. Do not delete signed admin utilities or role scripts.

🟩 **VERIFY — Prove it**

Prohibited portable tools absent; required management utilities remain.

<a id="s064"></a>
### S064 — Remove prohibited torrent and remote-control applications

- [ ] **🎯 DO THIS — Remove prohibited torrent and remote-control applications** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

appwiz.cpl; inspect services: Get-Service | Where DisplayName -Match 'TeamViewer|AnyDesk|VNC|RustDesk|torrent'.

🟨 **FIX — Do this**

Uninstall exact prohibited app via Programs and Features. Stop/disable its exact service only after confirmation: Stop-Service NAME; Set-Service NAME -StartupType Disabled. Preserve authorized RDP/WinRM and management agents.

🟩 **VERIFY — Prove it**

Prohibited app/service absent or disabled; approved remote admin works.

<a id="s065"></a>
### S065 — Inspect browser policies and extensions

- [ ] **🎯 DO THIS — Inspect browser policies and extensions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected browser baseline**

Edge: open edge://policy and edge://extensions. Inspect Settings → Privacy, search and services → Security. PowerShell:

~~~powershell
Get-ChildItem 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ChildItem 'HKCU:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
~~~

**Expected baseline:** Microsoft Defender SmartScreen and potentially unwanted app blocking enabled where supported; security updates enabled; no unknown forced extension, proxy, homepage or search provider. Enterprise-managed policies and required internal proxy/certificate settings may be legitimate.

🟨 **FIX**

1. Edge → edge://extensions → Remove only an extension identified as prohibited/unauthorized.
2. Edge → edge://policy → identify policy name and source. If Group Policy owns it, edit the owning GPO → Computer Configuration → Administrative Templates → Microsoft Edge. If a local registry policy is planted, export the exact key and remove only the exact value with Remove-ItemProperty.
3. Do not delete the whole Edge policy key or remove required proxy/certificates.

🟩 **VERIFY**

Open edge://policy → Reload policies. Confirm unwanted extension/policy is absent, SmartScreen state matches policy and required management sites still load.

<a id="s066"></a>
### S066 — Inspect startup applications and Run/RunOnce keys

- [ ] **🎯 DO THIS — Inspect startup applications and Run/RunOnce keys** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Exact locations and expected baseline**

GUI: Task Manager → Startup apps. PowerShell:

~~~powershell
Get-CimInstance Win32_StartupCommand | Format-Table Name,Command,Location,User
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce'
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce'
~~~

**Expected baseline:** each entry points to an installed, signed/known application in Program Files or Windows, or a documented management agent. Unknown commands from AppData, Temp, Public, Downloads, encoded PowerShell, cmd /c download, wscript or mshta require investigation. A user startup item is not automatically malicious.

🟨 **FIX**

1. Task Manager → Startup apps → select exact confirmed unauthorized item → Disable.
2. For a confirmed planted registry value, export its exact parent key in Registry Editor (File → Export).
3. Remove only that value: Remove-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run' -Name 'VALUE'. Use HKCU path if per-user.
4. Do not delete the Run/RunOnce key or remove approved antivirus/backup/domain management entries.

🟩 **VERIFY**

Repeat the four registry queries and Win32_StartupCommand. Sign out/in and confirm the unauthorized process does not return; required management agents start.

<a id="s067"></a>
### S067 — Disable a planted scheduled task

- [ ] **🎯 DO THIS — Disable a planted scheduled task** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — What a normal task looks like**

GUI: taskschd.msc → Task Scheduler Library → select task → General, Triggers, Actions, Conditions, Settings. PowerShell:

~~~powershell
Get-ScheduledTask | Select TaskPath,TaskName,State
Get-ScheduledTask | ForEach-Object { $_.Actions } | Format-List *
~~~

**Expected baseline:** Microsoft tasks under \Microsoft\Windows and tasks from installed software are normally vendor-managed. Check Author, executable path, arguments, run-as account and trigger. A task launching from user-writable Temp/AppData/Public, encoded PowerShell, cmd /c download, or an unknown script as SYSTEM is suspicious; confirm the file and purpose before disabling.

🟨 **FIX**

1. In Task Scheduler, right-click only the confirmed malicious task → Disable. If README requires removal, right-click → Delete.
2. PowerShell: Disable-ScheduledTask -TaskName 'NAME' -TaskPath '\PATH\'. Remove only if confirmed: Unregister-ScheduledTask -TaskName 'NAME' -TaskPath '\PATH\' -Confirm:$false.
3. Preserve task XML and payload hash for forensics before removal. Do not disable Windows Update, Defender, backup or domain maintenance tasks.

🟩 **VERIFY**

Repeat Get-ScheduledTask for the exact path/name; confirm Disabled/absent. Check Task Scheduler → History and ensure required maintenance tasks still run.

<a id="s068"></a>
### S068 — Inspect suspicious service binaries and service accounts

- [ ] **🎯 DO THIS — Inspect suspicious service binaries and service accounts** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected service baseline**

Run elevated PowerShell:

~~~powershell
Get-CimInstance Win32_Service | Select Name,DisplayName,State,StartMode,StartName,PathName | Sort Name
Get-CimInstance Win32_Service | Where-Object {$_.PathName -match 'AppData|\\Users\\Public|\\Temp|\\Downloads'} | Format-List *
~~~

For each unexpected service inspect its executable:

~~~powershell
Get-AuthenticodeSignature 'C:\FULL\PATH\service.exe'
Get-FileHash 'C:\FULL\PATH\service.exe' -Algorithm SHA256
icacls 'C:\FULL\PATH\service.exe'
sc.exe qc SERVICE_NAME
~~~

**Expected baseline:** Windows services normally execute from C:\Windows\System32, C:\Program Files or a documented application directory. Their executable and parent folders must not be writable by ordinary Users. A service running as LocalSystem is common for core Windows components, but a third-party app should normally use its documented service identity or virtual service account. An unsigned file is not automatically malicious; confirm publisher, package and purpose.

🟨 **FIX**

1. If the binary belongs to an installed package, repair/reinstall that package from a trusted source; do not delete its file manually.
2. For a confirmed unauthorized service: preserve its executable/hash and configuration for forensics, then run sc.exe stop SERVICE_NAME and sc.exe config SERVICE_NAME start= disabled.
3. If a normal user can replace a service binary, open Properties → Security → Advanced and remove only that user's Write/Modify permission from the file and its replaceable parent directory. Keep SYSTEM and Administrators Full Control.
4. Do not disable AD DS, DNS, KDC, Netlogon, DFSR, RPC, EventLog, LanmanServer, W32Time or any README-required service.

🟩 **VERIFY**

Run sc.exe qc SERVICE_NAME and Get-Service SERVICE_NAME. The unauthorized service is stopped/disabled or the binary is no longer writable by ordinary users; required server roles still work.

<a id="s069"></a>
### S069 — Check WMI permanent event subscriptions

- [ ] **🎯 DO THIS — Check WMI permanent event subscriptions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find filters, consumers and bindings**

Elevated PowerShell:

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __EventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding | Format-List *
~~~

**Expected baseline:** WMI permanent subscriptions are uncommon on a simple server, but legitimate management, monitoring, inventory and security products may use them. A suspicious subscription is a filter bound to a CommandLineEventConsumer or ActiveScriptEventConsumer that launches encoded PowerShell, cmd, wscript, an executable under Temp/AppData/Public, or a download command as SYSTEM. Verify its creator, consumer command, referenced file and installed product before removal.

🟨 **FIX**

1. Record the exact Filter, Consumer and Binding properties before editing.
2. If a confirmed malicious binding exists, remove that binding first:
   $binding = Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding | Where-Object {$_.Filter -match 'FILTER_NAME' -and $_.Consumer -match 'CONSUMER_NAME'}
   $binding | Remove-CimInstance
3. Remove only the matching confirmed malicious consumer/filter if no other binding references it:
   Get-CimInstance -Namespace root/subscription -ClassName __EventConsumer | Where-Object Name -eq 'CONSUMER_NAME' | Remove-CimInstance
   Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Where-Object Name -eq 'FILTER_NAME' | Remove-CimInstance
4. Do not clear the entire root\subscription namespace.

🟩 **VERIFY**

Re-run all three queries. The planted binding/consumer/filter is gone; legitimate management subscriptions and monitoring still function.

<a id="s070"></a>
### S070 — Check Sticky Keys / Utility Manager debugger backdoor

- [ ] **🎯 DO THIS — Check Sticky Keys / Utility Manager debugger backdoor** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Inspect HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\sethc.exe and utilman.exe; query Debugger values.

🟨 **FIX — Do this**

If Debugger redirects sethc.exe/utilman.exe to cmd.exe or unauthorized binary, export exact key, then Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\sethc.exe' -Name Debugger. Repeat utilman only if confirmed.

🟩 **VERIFY — Prove it**

Query both keys; no unauthorized Debugger value; accessibility tools work normally.

<a id="s071"></a>
### S071 — Correct hosts file redirects

- [ ] **🎯 DO THIS — Correct hosts file redirects** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Open C:\Windows\System32\drivers\etc\hosts as Administrator in Notepad. PowerShell: Get-Content $env:SystemRoot\System32\drivers\etc\hosts.

🟨 **FIX — Do this**

Back up file; remove only unapproved hostname/IP lines. Keep localhost, comments and README-required mappings. Save as plain text without .txt extension.

🟩 **VERIFY — Prove it**

ipconfig /flushdns; Resolve-DnsName REQUIRED_HOST returns intended address.

<a id="s072"></a>
### S072 — Inventory listening ports and owning processes

- [ ] **🎯 DO THIS — Inventory listening ports and owning processes** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

PowerShell: Get-NetTCPConnection -State Listen | Select LocalAddress,LocalPort,OwningProcess; map PID with Get-Process -Id PID. UDP: Get-NetUDPEndpoint. GUI: Resource Monitor → Network → Listening Ports.

🟨 **FIX — Do this**

For unexpected listener, identify service/application and compare README. Disable exact prohibited service or firewall exposure; do not kill PID before identification.

🟩 **VERIFY — Prove it**

Repeat listener inventory; only required services listen; required client ports connect.

<a id="s073"></a>
### S073 — Enable required PowerShell logging

- [ ] **🎯 DO THIS — Enable required PowerShell logging** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GPO/gpedit: Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell → Turn on PowerShell Script Block Logging / Module Logging.

🟨 **FIX — Do this**

Enable only README-required logging. Script Block Logging → Enabled. Module Logging → Enabled and specify modules required by policy. Do not write transcripts to a world-readable folder.

🟩 **VERIFY — Prove it**

Run harmless PowerShell command; inspect Event Viewer → Applications and Services Logs → Microsoft → Windows → PowerShell → Operational.

<a id="s074"></a>
### S074 — Protect Security/System event log retention

- [ ] **🎯 DO THIS — Protect Security/System event log retention** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Event Viewer → Windows Logs → Security → Properties; inspect maximum size and overwrite policy. PowerShell: wevtutil gl Security; wevtutil gl System.

🟨 **FIX — Do this**

Set size/retention to README values in log Properties. Do not clear logs. Ensure disk space supports retention.

🟩 **VERIFY — Prove it**

wevtutil gl Security shows intended values; new test logon event is recorded.

<a id="s075"></a>
### S075 — Disable LLMNR when required

- [ ] **🎯 DO THIS — Disable LLMNR when required** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GPO: Computer Configuration → Policies → Administrative Templates → Network → DNS Client → Turn off multicast name resolution. Registry query: Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient.

🟨 **FIX — Do this**

Enable Turn off multicast name resolution if README requires. If no GPO owns it, set EnableMulticast DWORD 0; prefer domain GPO on member/DC.

🟩 **VERIFY — Prove it**

Registry/GPO shows LLMNR disabled; required DNS resolution works.

<a id="s076"></a>
### S076 — Disable NetBIOS over TCP/IP only if compatible

- [ ] **🎯 DO THIS — Disable NetBIOS over TCP/IP only if compatible** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GUI: ncpa.cpl → active adapter → IPv4 → Properties → Advanced → WINS → Disable NetBIOS over TCP/IP. Query: Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' | Select Description,TcpipNetbiosOptions.

🟨 **FIX — Do this**

Set option 2 only on interfaces where legacy NetBIOS is not required. Preserve legacy SMB/name resolution if README needs it.

🟩 **VERIFY — Prove it**

TcpipNetbiosOptions shows 2 on intended adapters; domain/SMB connectivity works.

## 12 · Directory, protocol and niche server checks

<a id="s077"></a>
### S077 — Disable AutoPlay/AutoRun

- [ ] **🎯 DO THIS — Disable AutoPlay/AutoRun** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GPO: Computer Configuration → Administrative Templates → Windows Components → AutoPlay Policies → Turn off AutoPlay. GUI: Settings → Bluetooth & devices → AutoPlay.

🟨 **FIX — Do this**

Enable Turn off AutoPlay for all drives if required; apply gpupdate /force. Do not disable removable storage itself unless README says.

🟩 **VERIFY — Prove it**

Test permitted media; it does not auto-run; keyboard and approved storage work.

<a id="s078"></a>
### S078 — Enable password-protected screen lock

- [ ] **🎯 DO THIS — Enable password-protected screen lock** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GPO: User Configuration → Administrative Templates → Control Panel → Personalization → Password protect the screen saver and Screen saver timeout. GUI: Settings → Personalization → Lock screen → Screen saver settings.

🟨 **FIX — Do this**

Enable password protection and set README timeout. Server Core: mark desktop-only N/A.

🟩 **VERIFY — Prove it**

Win+L; unlock requires password; policy remains after sign-in.

<a id="s079"></a>
### S079 — Enable SmartScreen and IE ESC where available

- [ ] **🎯 DO THIS — Enable SmartScreen and IE ESC where available** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Edge: edge://settings/privacyAndServices → Microsoft Defender SmartScreen. IE ESC: Server Manager → Local Server → IE Enhanced Security Configuration.

🟨 **FIX — Do this**

Enable SmartScreen if supported/required. Keep IE ESC enabled unless README-required legacy app needs otherwise. Do not install legacy browser to satisfy this check.

🟩 **VERIFY — Prove it**

Edge policy shows SmartScreen on; IE ESC state matches policy; required management sites work.

<a id="s080"></a>
### S080 — Restrict removable-media access only when required

- [ ] **🎯 DO THIS — Restrict removable-media access only when required** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

GPO: Computer Configuration → Administrative Templates → System → Removable Storage Access. Inspect Device Installation Restrictions and AutoPlay policies.

🟨 **FIX — Do this**

Disable prohibited removable storage/write access named in README. Do not block keyboard, VM integration, approved backup drives or forensic evidence media.

🟩 **VERIFY — Prove it**

Approved input/storage works; prohibited write/execute behavior is blocked.

<a id="s081"></a>
### S081 — Check LDAP signing on Domain Controllers

- [ ] **🎯 DO THIS — Check LDAP signing on Domain Controllers** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected setting and client compatibility**

DC only: Event Viewer → Applications and Services Logs → Directory Service. Look for event 2886 (server is not requiring signing) and 2889 (client performed unsigned bind). Also inspect GPMC → Domain Controllers OU GPO → Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Domain controller: LDAP server signing requirements.

**Expected secure setting:** Require signing. In the policy this is Enabled / Require signing. Before enforcing it, identify every client generating unsigned-bind events and update its LDAP library/configuration.

🟨 **FIX**

1. Update or reconfigure the unsigned client to sign LDAP binds.
2. In the winning DC GPO open Domain controller: LDAP server signing requirements → Enabled → Require signing.
3. Run gpupdate /target:computer /force. Do not change this setting on a member server as a substitute for the DC policy.

🟩 **VERIFY**

Check the effective GPO and Directory Service events after client tests. Required LDAP clients bind successfully and no new unsigned-bind failures appear.

<a id="s082"></a>
### S082 — Check LDAP channel binding on Domain Controllers

- [ ] **🎯 DO THIS — Check LDAP channel binding on Domain Controllers** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Read current value and inspect clients**

DC only:

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name LdapEnforceChannelBinding -ErrorAction SilentlyContinue
~~~

Check Directory Service events for channel-binding failures and identify LDAPS clients, TLS termination/proxy devices and certificate configuration.

**Expected secure setting:** channel binding value 2 (Always) is strongest; value 1 (When supported) is the compatibility transition; 0 (Never) is weakest. Do not jump to 2 until all required LDAPS clients support CBT. If the value is absent, record the OS/version default rather than assuming a specific effective state.

🟨 **FIX**

1. Upgrade/reconfigure legacy LDAP clients and TLS proxies first.
2. In the applicable DC policy/registry setting, set the README-required level. If explicitly required and all clients support it, set DWORD LdapEnforceChannelBinding=2 under the NTDS Parameters key.
3. Export the key before changing it. Do not set 2 just to maximize hardening if a required application will fail.

🟩 **VERIFY**

Test each required LDAPS application with its real certificate and bind operation. Check Directory Service events for new channel-binding failures.

<a id="s083"></a>
### S083 — Check NTLM and LAN Manager restrictions

- [ ] **🎯 DO THIS — Check NTLM and LAN Manager restrictions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find current effective values**

Open secpol.msc → Local Policies → Security Options. Inspect:
- Network security: LAN Manager authentication level.
- Network security: Do not store LAN Manager hash value on next password change.
- Network security: Restrict NTLM: Audit Incoming NTLM Traffic / Audit NTLM authentication in this domain.
Use gpresult /h C:\CP-Backup\ntlm.html to identify the winning GPO. Check Event Viewer → Applications and Services Logs → Microsoft → Windows → NTLM → Operational.

**Expected secure baseline:** LAN Manager authentication level should be Send NTLMv2 response only. Refuse LM & NTLM (level 5) is stronger but can break legacy clients; test before applying. Do not store LM hash should be Enabled. Restrict NTLM should be audited first, then denied only after required clients/services have been migrated.

🟨 **FIX**

1. Set Send NTLMv2 response only in the winning policy if compatible.
2. Enable Do not store LAN Manager hash value on next password change.
3. Use NTLM audit policy to identify legacy use. Remove or migrate those dependencies before setting Deny all.
4. Do not disable NTLM wholesale on a domain that still needs it for an approved application.

🟩 **VERIFY**

Run gpupdate /force; confirm effective policy with gpresult. Test domain logon, SMB, IIS and every required legacy application; check NTLM Operational for new failures.

<a id="s084"></a>
### S084 — Check Netlogon secure RPC / Zerologon protection

- [ ] **🎯 DO THIS — Check Netlogon secure RPC / Zerologon protection** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

DC only: Get-HotFix; inspect Netlogon event log and HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters for unsafe exceptions.

🟨 **FIX — Do this**

Install permitted security updates. Remove only a confirmed unsafe compatibility exception identified by README/vendor guidance. Do not disable Netlogon or invent registry values.

🟩 **VERIFY — Prove it**

Domain logon and secure-channel operations succeed; required updates are present.

<a id="s085"></a>
### S085 — Restrict DNS forwarders and recursion

- [ ] **🎯 DO THIS — Restrict DNS forwarders and recursion** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected resolver configuration**

~~~powershell
Get-DnsServerForwarder | Format-List *
Get-DnsServerRecursion | Format-List *
Get-DnsServerSetting -All | Select ListeningIpAddress,EnableDnsSec
~~~

**Expected baseline:** forwarders should be exact approved internal/upstream resolver IPs; no unknown public or attacker-controlled IP. Recursion is enabled for the internal clients that require external resolution. A server exposed to untrusted networks must not provide open recursion to the Internet.

🟨 **FIX**

DNS Manager → server → Properties → Forwarders → Edit; remove the exact unapproved IP and add only approved resolvers. If recursion must be restricted, apply the appropriate DNS policy/firewall scope to trusted client subnets; do not simply turn recursion off on a domain DNS server.

🟩 **VERIFY**

From a domain client test Resolve-DnsName internal-host and Resolve-DnsName example.com -Server DNS_IP. Confirm both required internal and external resolution work and no unapproved forwarder remains.

<a id="s086"></a>
### S086 — Check DNS scavenging and stale records

- [ ] **🎯 DO THIS — Check DNS scavenging and stale records** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected aging configuration**

~~~powershell
Get-DnsServerScavenging
Get-DnsServerZoneAging -Name 'DOMAIN'
Get-DnsServerResourceRecord -ZoneName 'DOMAIN' | Select HostName,RecordType,Timestamp,RecordData
~~~

**Expected baseline:** scavenging is not universally required. If DHCP clients dynamically register records, aging/scavenging may be enabled with a refresh + no-refresh interval long enough for client update behavior. Static DC, DNS, DHCP, file and application server records must be timestamp 0/static or otherwise excluded from scavenging. Never delete AD SRV records.

🟨 **FIX**

1. If stale dynamic records are confirmed, enable scavenging only after verifying DHCP DNS registration and static server records.
2. DNS Manager → server Properties → Advanced → Enable automatic scavenging; set the README-approved interval. Zone Properties → Aging → enable aging only on the intended dynamic zone.
3. Remove only a record whose hostname/IP is proven obsolete or planted. Do not bulk-delete timestamped records.

🟩 **VERIFY**

Check required A/PTR/SRV records and renew a test DHCP client lease. Confirm dynamic records refresh and static server records remain.

<a id="s087"></a>
### S087 — Enable DHCP audit logging

- [ ] **🎯 DO THIS — Enable DHCP audit logging** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected audit log state**

GUI: DHCP Manager → IPv4 → Properties → General/Advanced → Enable DHCP audit logging. PowerShell:

~~~powershell
Get-DhcpServerAuditLog
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId SUBNET
~~~

**Expected baseline:** audit logging enabled for a DHCP server that is part of the assigned role; the log path should be the default DHCP audit directory or an approved protected directory. Log files should be writable by DHCP service/SYSTEM and administrators, not ordinary users. The server must retain adequate disk space.

🟨 **FIX**

DHCP Manager → server → Properties → Advanced → check Enable DHCP audit logging → Apply. If changing the path, choose a local protected directory and grant write only to SYSTEM/Administrators/DHCP service identity. Do not delete active leases or log history.

🟩 **VERIFY**

Generate a test lease renewal and confirm a new entry appears in the DHCP audit log. Confirm clients retain valid leases and options.

<a id="s088"></a>
### S088 — Secure IIS and role-service dependencies before removing roles

- [ ] **🎯 DO THIS — Secure IIS and role-service dependencies before removing roles** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Server Manager → Manage → Remove Roles and Features → inspect role services/dependencies. Record IIS sites, app pools, bindings and services.

🟨 **FIX — Do this**

Do not remove a role until its dependent applications, ports, certificates and data are identified. If a role is prohibited, remove only the exact role service after backup and dependency review.

🟩 **VERIFY — Prove it**

Required site/service remains available; prohibited role feature is absent.

## 13 · Certificates, TLS, IPv6 and final verification

<a id="s089"></a>
### S089 — Inspect certificates and private-key permissions

- [ ] **🎯 DO THIS — Inspect certificates and private-key permissions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected certificate state**

Open certlm.msc → Personal → Certificates. Inspect Subject, Issuer, Enhanced Key Usage, NotAfter, thumbprint and whether a private key exists. PowerShell:

~~~powershell
Get-ChildItem Cert:\LocalMachine\My | Select Subject,Issuer,Thumbprint,NotAfter,HasPrivateKey,EnhancedKeyUsageList
netsh http show sslcert
~~~

**Expected baseline:** each IIS/RDP/LDAPS certificate matches the service hostname, is within validity dates, chains to a trusted CA, has Server Authentication EKU where applicable, and has a private key. The bound thumbprint must match the intended certificate. Private keys should be readable only by SYSTEM, Administrators and the exact service identity that needs them.

🟨 **FIX**

1. Do not delete a certificate while it is bound to IIS/RDP/LDAPS. Renew/replace it first and update the binding.
2. IIS: inetmgr → site → Bindings → https → Edit → select correct certificate.
3. Private key: certlm.msc → certificate → All Tasks → Manage Private Keys → remove unapproved users; retain SYSTEM/Administrators and grant Read to the exact service account if needed.
4. Remove an expired/untrusted certificate only after confirming no service uses its thumbprint.

🟩 **VERIFY**

Re-check the binding/thumbprint and test the actual HTTPS/RDP/LDAPS handshake from an approved client. Required service remains reachable without certificate warnings.

<a id="s090"></a>
### S090 — Disable legacy TLS only after compatibility check

- [ ] **🎯 DO THIS — Disable legacy TLS only after compatibility check** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected protocol baseline**

Inspect SCHANNEL protocol keys:

~~~powershell
$base='HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
Get-ChildItem $base -Recurse -ErrorAction SilentlyContinue | ForEach-Object { Get-ItemProperty $_.PSPath }
~~~

**Expected secure baseline:** SSL 2.0/3.0 and TLS 1.0/1.1 disabled for Server role when supported clients no longer need them; TLS 1.2 enabled. TLS 1.3 support depends on Windows Server version/build. Missing registry values mean Windows defaults apply; do not assume missing = disabled. Check required .NET, LDAP, FTP, IIS and management clients before changing.

🟨 **FIX**

1. Export the exact SCHANNEL Protocols key first: reg export "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols" C:\CP-Backup\schannel.reg.
2. If README requires disabling a legacy protocol and all clients pass compatibility tests, create the exact Server subkey and DWORDs Enabled=0 and DisabledByDefault=1 for that protocol.
3. Do not disable TLS 1.2 or 1.3. Do not apply a generic registry script across every protocol.
4. Schedule the required restart; SCHANNEL settings may not fully apply until reboot.

🟩 **VERIFY**

After restart, test HTTPS, LDAPS and FTPS from every required client. Confirm modern TLS works and legacy protocols are rejected.

<a id="s091"></a>
### S091 — Apply IPv6 firewall parity

- [ ] **🎯 DO THIS — Apply IPv6 firewall parity** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Expected IPv6 protection**

~~~powershell
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction
Get-NetTCPConnection -State Listen | Select LocalAddress,LocalPort,OwningProcess
Get-NetIPAddress -AddressFamily IPv6 | Select InterfaceAlias,IPAddress
Get-NetFirewallRule -Enabled True -Direction Inbound | Get-NetFirewallAddressFilter
~~~

**Expected baseline:** firewall profiles are enabled for IPv6 as well as IPv4; inbound is blocked by default; each required IPv6 listener has a matching scoped allow rule for the approved client subnet. IPv6 loopback/link-local and required domain services must remain functional. Do not disable IPv6 on a DC/member as a shortcut.

🟨 **FIX**

In wf.msc → Inbound Rules → exact exposed rule → Scope → Remote IP address → These IP addresses, add only approved IPv6 prefixes. Disable an unauthorized IPv6-specific rule by exact rule name with Disable-NetFirewallRule. Do not remove IPv6 bindings or blanket-block ICMPv6 required for network operation.

🟩 **VERIFY**

From an approved IPv6 client test required service access; from an unapproved source confirm access is blocked. Re-query the rule scopes and verify domain/DNS/SMB functionality.

<a id="s092"></a>
### S092 — Verify final fresh login, role transactions and score

- [ ] **🎯 DO THIS — Verify final fresh login, role transactions and score** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Open fresh approved admin session. Run Get-Service; Get-NetTCPConnection -State Listen; on DC run dcdiag /q; run Get-WindowsFeature | ? Installed. Test each README-required client transaction.

🟨 **FIX — Do this**

Fix only exact remaining scoring finding. Reboot only if update/feature requires it and time permits. After reboot repeat applicable domain login, DNS, DHCP, IIS/FTP/SMB/RDP/WinRM tests.

🟩 **VERIFY — Prove it**

Scoring Report has no unexplained penalties; all required roles pass client tests; forensic answers are saved.

## Role rules — read once

- Never disable AD DS, NTDS, KDC, Netlogon, DNS on a required DC, DFSR, RPC, Event Log, LanmanServer, W32Time, DHCP, IIS, SMB, WinRM or backup services when the README requires them.
- Never remove built-in Administrator, Guest, krbtgt, computer objects, managed service accounts, SYSVOL/NETLOGON, ADMIN$, C$, IPC$, or required nested AD groups merely to shorten a list.
- On a DC, edit domain password policy in the domain-root-linked account-policy GPO; edit DC audit/security policy in the GPO linked to the Domain Controllers OU.
- For LDAP signing, channel binding, NTLM, SMB signing and TLS, identify legacy clients before enforcement. These settings can break required domain/application traffic.
- A check is N/A only when the role/feature is genuinely absent. Do not install a server role just to complete a checklist item.

## Official references

- [Microsoft Security Compliance Toolkit](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10) — compare supported Server baselines; do not import a full baseline blindly.
- [Windows Server 2016/2019/2022 security baselines](https://www.microsoft.com/en-us/download/details.aspx?id=55319).
- [LDAP signing configuration](https://learn.microsoft.com/en-us/windows-server/identity/manage-ldap-signing-group-policy) — identify unsigned clients before requiring signing.
- [System audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations).
- [SMB security hardening](https://learn.microsoft.com/windows-server/storage/file-server/smb-security-hardening).
- [Active Directory security best practices](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory).

**Scoring note:** these are actionable checks for common and niche Windows Server weaknesses, not guaranteed scoring items. The active image README and Scoring Report decide what earns points.
