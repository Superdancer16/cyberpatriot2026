# Windows Server — Standalone / workgroup: four-hour guide

Use this guide when **`DomainRole = 2`, `PartOfDomain = False`, and `ProductType = 3`**. Its account and policy changes affect this server's local accounts. Keep the [shared Windows Server guide](windows-server.md) open beside it; follow the single schedule below, which includes both guides.

The goal is to finish useful, verified changes within four hours. An image's README, protected credentials, required services, and scoring report determine the work. No generic checklist can promise a particular score. The values below are worked examples when the README is silent; preserve an already stronger, compatible setting.

**Keep open:** the image README, scoring report, [standalone tracker](Checklists/windows-server-standalone-checklist.md), shared guide, and an elevated Windows PowerShell window. Preserve evidence needed for the image questions before deleting anything; the [forensics guide](forensics.md) has the separate workflow.

## One four-hour route

Start the clock when the competition image starts. Check the scoring report after a small related group of changes, then record the result in the tracker. A zero point change does not prove a fix failed; verify the setting and the required service as well.

| Elapsed time | Follow these cards, in this order | Checkpoint before moving on |
|---|---|---|
| **0:00–0:10** | Shared [S001](windows-server.md#s001)–[S005](windows-server.md#s005), then [ST001](#st001). Read requirements, keep console recovery, create the protected backup folder, record roles and score. | Correct server guide; approved admin works; required client tests recorded. |
| **0:10–0:50** | Start shared [S031 updates](windows-server.md#s031) and [S032 update policy](windows-server.md#s032); work through [S006](#s006)–[S010](#s010) while downloads run. | Every human account classified; unauthorized access removed; an approved admin still elevates. |
| **0:50–1:30** | [S016 password policy](#s016) → [S020 approved password changes](#s020) → [S019 lockout](#s019) → [S022 auditing](#s022) → [S024 rights](#s024) → [S025 security options](#s025); shared [S021 UAC](windows-server.md#s021). | Correct local policy, a fresh approved login, and no broken service credentials. |
| **1:30–1:55** | Shared [S027](windows-server.md#s027)–[S030](windows-server.md#s030) for Defender; [S059](windows-server.md#s059)–[S065](windows-server.md#s065) for the prohibited software/files actually present. | Protection works; prohibited items addressed after evidence preservation. |
| **1:55–2:40** | Select required roles using the table below. Check relevant [S037 services](windows-server.md#s037) and [S040 features](windows-server.md#s040). | A real approved client can use every required role. |
| **2:40–3:05** | Shared [S033](windows-server.md#s033)–[S036](windows-server.md#s036), [S072 listeners](windows-server.md#s072), and [S091 IPv6 parity](windows-server.md#s091). | Firewall is enabled; approved remote access still works; prohibited access is closed. |
| **3:05–3:30** | Follow concrete findings through shared [S066](windows-server.md#s066)–[S071](windows-server.md#s071); apply relevant [S073 logging](windows-server.md#s073), [S074 log retention](windows-server.md#s074), [S077 AutoPlay](windows-server.md#s077), and [S078 screen lock](windows-server.md#s078). | Suspicious items investigated individually; no evidence/logs erased; updates reviewed. |
| **3:30–4:00** | Shared [S092 final verification](windows-server.md#s092), plus the [standalone finish checks](#finish). Perform a needed reboot with time to recover. | Fresh local admin login and required client transactions pass; final score recorded. |

If a card takes more than a few minutes and the requirement is unclear, write down the exact blocker and continue with a known issue. At **3:30**, begin final verification even if optional checks remain. Do not spend the recovery window adding a new role or replacing a working authentication design.

### Choose only the installed, required role modules

| Required workgroup service | Shared cards to use | Workgroup detail that matters |
|---|---|---|
| IIS website / FTP | [S042–S046](windows-server.md#s042), [S088 dependencies](windows-server.md#s088) | Test the actual site/FTP operation from the approved client; keep required application-pool identities and content permissions. |
| SMB file sharing | [S054–S058](windows-server.md#s054) | Authenticate to the server as `SERVERNAME\username`. Both share and NTFS permissions apply. Preserve the approved local user/group access. |
| DNS | [S047–S049](windows-server.md#s047) | A standalone primary zone is not AD-integrated. **Secure-only dynamic updates are an AD-integrated-zone feature**; do not try to enable them by promoting this server. |
| DHCP | [S050–S051](windows-server.md#s050) | A workgroup DHCP server is not authorized in Active Directory. Preserve approved scopes/options; do not join a domain to make an AD-only check pass. |
| Printing | [S039](windows-server.md#s039) | Leave the required print service usable; do not disable Spooler just because the computer is a server. |
| Certificates / old protocols / other roles | [S089–S090](windows-server.md#s089), and the matching installed-role instructions | Change compatibility only after identifying the approved client and testing it. Skip absent roles. |

## Before copying a command

1. In **Start**, type **Windows PowerShell** → right-click → **Run as administrator** → approve the prompt. Use the normal 64-bit entry, not **Windows PowerShell (x86)**. The commands target Windows PowerShell 5.1 and built-in server tools.
2. Copy the contents of one code block, not its surrounding fence. When the command asks for an account, type the actual account name from the inventory; do not type the words `USER`, `DOMAIN`, or an example username.
3. Read **CHECK**, choose either the GUI or command **FIX**, then perform **VERIFY**. Do not paste recovery commands as part of a normal fix.
4. Keep the approved recovery administrator signed in at the VM console. A successful command usually has no output; it still needs a separate verification.

~~~powershell
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
Get-Command Get-LocalUser,Get-LocalGroupMember,Set-LocalUser
~~~

**Expected:** PowerShell 5.1, `True`, and all three commands listed. Microsoft documents that the LocalAccounts module is unavailable inside 32-bit PowerShell on a 64-bit system. If it is missing, reopen the correct Windows PowerShell. Use **Computer Management → Local Users and Groups** for the equivalent GUI operation if available; do not install an unrelated module with the same name. See [Microsoft's LocalAccounts reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/?view=powershell-5.1).

**Server Core:** there is no local desktop MMC interface. Use the command alternative where shown. For a GUI-only setting, use an already configured, approved remote management console or record the blocked check. Do not install Desktop Experience or open broad remote-management access during the round just to follow a screenshot path. The password-policy section supplies a small Core alternative.

## Identity and local accounts

<a id="st001"></a>
### ST001 — Confirm standalone / workgroup state

**CHECK — Read the actual role, before changing accounts.**

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory,IPv4Connectivity
whoami
~~~

**Expected for this guide:** `ProductType = 3`, `DomainRole = 2`, `PartOfDomain = False`. `Domain` contains the workgroup name; the property name does not prove domain membership. A workgroup interface normally uses Public or Private, not DomainAuthenticated.

**FIX — Select the matching guide.** If the server is already a domain member (`DomainRole = 3`) use the [member guide](windows-server-member.md). If it is a DC (`DomainRole = 4/5`, `ProductType = 2`) use the [DC guide](windows-server-dc.md). Investigate an inconsistent result before account changes. Changing workgroup/domain membership is not a routine hardening fix. Do not unjoin, join, rename, or promote the server to match this guide.

For a local sign-in, choose **Other user** and enter `.\ActualUserName` or `SERVERNAME\ActualUserName`, using the server name just displayed. In remote client credential prompts, use the explicit **server name**, because `.` can refer to that client.

**VERIFY:** an approved local administrator can sign in and launch an elevated PowerShell window. Keep that recovery session open. This identification card changes nothing and needs no undo.

<a id="s006"></a>
### S006 — Inventory and classify local users

**CHECK — List all accounts, including disabled accounts.** Open **Win+R → `lusrmgr.msc` → Users**. The **Name** column is the sign-in name; Full Name is not necessarily the same. Double-click an account to see its disabled/expiry options and **Member Of** tab.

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

**FIX — Compare the exact usernames with the README.** Do not add every authorized user to Administrators. If an existing account must be usable but is disabled, first confirm its approved purpose and password, then open its Properties and clear **Account is disabled**. If the README explicitly requires a missing local user, right-click **Users → New User**, enter the exact username and an approved strong password. For a normal required human account, leave **Account is disabled**, **User cannot change password**, and **Password never expires** unchecked unless the README specifies an exception. Clear the initially selected **User must change password at next logon** unless the scenario requests it; do not require that interactive change for unattended service identities. Create the user as an ordinary user; add only the groups the README requires.

Command alternative for **one missing required human account**; run only after confirming it is absent:

~~~powershell
$NewLocalName = Read-Host 'Exact missing username required by the README'
$NewLocalPassword = Read-Host 'New approved password' -AsSecureString
New-LocalUser -Name $NewLocalName -Password $NewLocalPassword
$UsersGroup = Get-LocalGroup -SID 'S-1-5-32-545'
Add-LocalGroupMember -Group $UsersGroup.Name -Member "$env:COMPUTERNAME\$NewLocalName"
Remove-Variable NewLocalPassword
~~~

**VERIFY:** rerun the inventory; the required account is present and only has the intended memberships. [S008](#s008) covers administrator membership. The `PasswordRequired` flag is an account setting; it does not reveal whether an existing password is empty or strong.

**UNDO:** if you created the wrong account, disable that exact new account in [S007](#s007) while checking its dependencies. Deleting an account destroys its SID; creating the same name later does not restore its permissions.

<a id="s007"></a>
### S007 — Disable a confirmed unauthorized local user

**CHECK — Confirm identity, approval status, and dependencies first.** In **`lusrmgr.msc` → Users → account → Properties**, record its username, enabled state and memberships. Check the service/task inventory from S006. Never disable the current recovery administrator, a required service identity, or an account solely because it is unfamiliar.

~~~powershell
$TargetLocalName = Read-Host 'Exact confirmed unauthorized local username'
Get-LocalUser -Name $TargetLocalName | Format-List Name,Enabled,SID,Description
whoami /user
~~~

Compare the account SID with the current account. This **CHECK does not disable anything**.

**FIX — Disable that account.** GUI: double-click the account → tick **Account is disabled** → **Apply → OK**. Or, after confirming the account shown above:

~~~powershell
Disable-LocalUser -Name $TargetLocalName
~~~

Disabling preserves the account, SID and profile while stopping new logons. If the README explicitly requires **deletion**, preserve required evidence first, confirm that no required role depends on the account, and then delete only that account in Users → right-click → **Delete**. Do not recursively delete user profiles or home folders as part of this step.

**VERIFY:**

~~~powershell
Get-LocalUser -Name $TargetLocalName | Select-Object Name,Enabled,SID
~~~

Expected: `Enabled = False`, or absent if explicitly deleted. The approved admin must still elevate. Existing logon sessions can remain after an account is disabled; if the scenario requires ending an unauthorized session, use **Task Manager → Users**, select only that confirmed session and **Sign off** after preserving needed evidence. This closes its applications and can discard its unsaved work.

**UNDO:** to reverse an accidental disable of an approved account, untick **Account is disabled**, or use `Enable-LocalUser -Name $TargetLocalName` after rechecking the name. Deletion has no simple local undo: recreating the username produces a new SID and does not restore the former account's access.

<a id="s008"></a>
### S008 — Correct local Administrators membership

**CHECK — Keep at least one known, approved admin.** Open **`lusrmgr.msc` → Groups → Administrators → Properties**. On a non-English installation the name differs; the following SID selects the built-in group regardless of language:

~~~powershell
$AdminGroup = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $AdminGroup.Name | Format-Table Name,ObjectClass,SID -AutoSize
~~~

Compare every returned member to the README's **administrator** list. Ordinary authorized users are not automatically authorized administrators. Do not remove the only usable admin or assume a renamed built-in Administrator is unauthorized; check S010.

**FIX — Remove one unapproved membership.** GUI: select the exact member → **Remove → Apply**. Keep the account itself if it is an approved ordinary user. To add a required missing administrator, **Add → Locations → select this server → enter the local username → Check Names → OK → Apply**.

Command alternative for removing one displayed member:

~~~powershell
$AdminMember = Read-Host 'Exact unapproved member from the Name column (SERVER\username)'
Remove-LocalGroupMember -Group $AdminGroup.Name -Member $AdminMember -Confirm
~~~

The returned name uses one backslash, for example `SERVER\username`. This guide does not use a domain account placeholder. If a tool reports an unresolved SID, record it and inspect the GUI/README before removing it; an unresolved name is not enough evidence on its own.

**VERIFY:** rerun `Get-LocalGroupMember -Group $AdminGroup.Name`. In a **fresh approved admin session**, run PowerShell as administrator successfully. Group changes do not rewrite an already signed-in user's token. An ordinary user who was demoted should sign out and sign in again; the UAC prompt should require an approved administrator's credentials.

**UNDO:** re-add only the member removed by this step, after verifying it was required:

~~~powershell
Add-LocalGroupMember -Group $AdminGroup.Name -Member $AdminMember
~~~

If that PowerShell window was closed, rerun the two variable assignments in CHECK/FIX with the exact original member before using the undo command.

<a id="s009"></a>
### S009 — Review Remote Desktop Users and Backup Operators

**CHECK — These groups give access beyond an ordinary local account.** Open **`lusrmgr.msc` → Groups**, then inspect both groups. The command names below work on localized systems:

~~~powershell
$RdpGroup = Get-LocalGroup -SID 'S-1-5-32-555'
$BackupGroup = Get-LocalGroup -SID 'S-1-5-32-551'
Get-LocalGroupMember -Group $RdpGroup.Name | Format-Table Name,SID -AutoSize
Get-LocalGroupMember -Group $BackupGroup.Name | Format-Table Name,SID -AutoSize
~~~

Keep only README-approved remote users and backup operators. Backup privileges can bypass ordinary file access checks. An empty group can be correct when the corresponding role is unused; do not add ordinary users just to make output nonempty.

**FIX:** in the relevant group's Properties, select **one confirmed unapproved member → Remove → Apply**. If remote access is required for a missing approved user, use **Add → Locations → this server → username → Check Names → OK**. Keep the exact identity that runs a required backup job. Do not add a user to Administrators to solve an RDP or share permission issue.

Command alternative for removing one RDP membership:

~~~powershell
$RdpMember = Read-Host 'Exact unapproved RDP member from the Name column'
Remove-LocalGroupMember -Group $RdpGroup.Name -Member $RdpMember -Confirm
~~~

For a Backup Operators change, use the GUI procedure above, or deliberately substitute `$BackupGroup.Name` and the exact backup member in that command. Do not paste the same username into both groups without checking both memberships.

**VERIFY:** repeat both group lists. For required RDP, follow shared [S035](windows-server.md#s035) and establish a **new** approved client session using `SERVERNAME\username`; keep the recovery console open. A group membership alone does not prove RDP will work: the service, firewall, NLA and logon rights also matter. Run the approved backup transaction if Backup Operators changed.

**UNDO:** restore only the removed membership through **Properties → Add**. For the RDP example: `Add-LocalGroupMember -Group $RdpGroup.Name -Member $RdpMember`. Check [S024](#s024) if a deny right blocks an otherwise approved member; do not broaden groups repeatedly.

<a id="s010"></a>
### S010 — Identify Guest and built-in Administrator by SID

**CHECK — Renaming does not change the built-in account SID.** The local Administrator ends in `-500`; Guest ends in `-501`.

~~~powershell
$BuiltinAdmin = Get-LocalUser | Where-Object { $_.SID.Value -match '-500$' }
$BuiltinGuest = Get-LocalUser | Where-Object { $_.SID.Value -match '-501$' }
$BuiltinAdmin,$BuiltinGuest | Select-Object Name,Enabled,SID
~~~

**FIX:** unless the README specifically requires Guest, disable the **Guest account just identified**, using its actual name in `lusrmgr.msc → Users → Properties → Account is disabled`, or:

~~~powershell
$BuiltinGuest | Disable-LocalUser
~~~

For built-in Administrator, follow the README: keep its protected password if specified. Disable it only if that is permitted and **another approved administrator has already completed a fresh login and elevation**. Do not delete it, rename it without a requirement, or disable all admins. Its lockout behavior can differ by Windows build/policy; never use it to test the lockout threshold.

**VERIFY:** rerun the CHECK block. Guest should show `Enabled = False` when not required. Verify the approved recovery admin still works before closing any console session.

**UNDO:** enable only an account that you accidentally disabled and that the README requires, through its Properties or `$BuiltinGuest | Enable-LocalUser` for that exact Guest change. Restore a prior Administrator state from the still-open recovery session if its change blocked required access. Do not enable Guest as a general solution for broken file sharing.

## Local account policy and passwords

The following policies are for the local account database on this standalone server. There is no domain-root password GPO to edit. The example values are practical checklist values, not a claim about hidden scoring criteria or a universal Microsoft password-rotation recommendation.

<a id="s016"></a>
### S016 — Configure all six local password-policy settings

**CHECK — Record all six current values before editing.** Open **Win+R → `secpol.msc` → Account Policies → Password Policy**. Also run:

~~~powershell
net accounts
if (Test-Path C:\CP-Backup\standalone-password-before.inf) {
    Write-Warning 'Original password-policy backup already exists; keeping it.'
} else {
    secedit /export /cfg C:\CP-Backup\standalone-password-before.inf /areas SECURITYPOLICY
}
~~~

The protected `C:\CP-Backup` folder comes from shared S004. Do not overwrite the `before` file after making changes. `net accounts` shows length/history/age, but not complexity or reversible encryption.

**FIX — Double-click each setting → enter the README value → Apply → OK.** If the README is silent and existing settings are weaker, this is the worked example:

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

**VERIFY — Reopen the six GUI entries, then read back the stored local policy.**

~~~powershell
net accounts
secedit /export /cfg C:\CP-Backup\standalone-password-after.inf /areas SECURITYPOLICY
Select-String -Path C:\CP-Backup\standalone-password-after.inf -Pattern '^(MinimumPasswordAge|MaximumPasswordAge|MinimumPasswordLength|PasswordComplexity|PasswordHistorySize|ClearTextPassword)\s*='
~~~

For the example, expect `1, 90, 14, 1, 24, 0` against the matching names. Verify a required password change under S020. A permitted administrative reset is not proof that an ordinary user's password-history/minimum-age restrictions work. Do not create an unapproved test account or deliberately weaken an existing password for a test.

**UNDO:** restore only the affected settings to the recorded values in the GUI. On Core, edit the six fields in the small template to their original values from `standalone-password-before.inf`, validate, apply it again, and re-export. Do not import the full before export: that could revert unrelated good changes. Restoring policy does not restore anyone's old password.

<a id="s020"></a>
### S020 — Change only approved local passwords and account flags

**CHECK — Read the protected-password exceptions first.** Work on one named account at a time. Keep the recovery administrator signed in. Do not bulk-reset all users, the scoring account, application identities, or service/task credentials.

~~~powershell
$PasswordUser = Read-Host 'Exact approved local username to inspect'
Get-LocalUser -Name $PasswordUser | Format-List Name,Enabled,PasswordRequired,PasswordLastSet,PasswordExpires,UserMayChangePassword,AccountExpires,SID
net user "$PasswordUser"
~~~

Check S006's **service Log On As** and **task RunAs** inventory for this account. A service/task that stores its password may fail on its next start if only the account password changes. If such a reset is specifically required, first identify each dependent **services.msc → service → Properties → Log On** entry and **Task Scheduler → task → Properties → General** identity. Coordinate the exact credential update and test the affected task/service individually.

**FIX — Choose the appropriate password operation.**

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

**VERIFY:** rerun `Get-LocalUser` and `net user` above. In a separate approved session, sign in as `SERVERNAME\username` with the new password and test the required service access. Keep the recovery console open until this passes. For an ordinary user, a second self-service change within one day may correctly fail because S016 set minimum age to one day. If the reset is rejected, check policy, username, and password composition; do not disable complexity/history just to accept a weak password.

**UNDO:** account option checkboxes can be restored to their recorded states. There is no command to recover an unknown old password. If a required dependency fails, update its saved credentials through the approved service/task dialog or restore the known, scenario-approved credential when permitted. Never claim that restoring password policy undoes an administrative password reset.

<a id="s019"></a>
### S019 — Configure local account lockout without locking out the team

**CHECK:** **Win+R → `secpol.msc` → Account Policies → Account Lockout Policy**. Record all three values. Keep a known working administrator at the console.

~~~powershell
net accounts
~~~

**FIX — Use README values.** If it is silent and a change is needed, the worked example is **10 attempts**, **15 minutes locked**, **15 minutes to reset the bad-attempt counter**. Microsoft recommends threshold 10 in its Windows security baseline; duration/reset must also be considered. A stricter compatible existing threshold need not be replaced.

1. Double-click **Account lockout threshold** → enter **10** → **Apply**. Windows may offer suggested duration/reset values; accept the prompt, then explicitly inspect both remaining settings.
2. Set **Account lockout duration** to **15 minutes**.
3. Set **Reset account lockout counter after** to **15 minutes** → **Apply**.
4. The reset interval must be no longer than the lockout duration. **Threshold 0** means no lockouts. **Duration 0** means an administrator must unlock the account; these zeros mean different things.

Command alternative, after editing the numbers to the required values:

~~~powershell
net accounts /lockoutthreshold:10 /lockoutduration:15 /lockoutwindow:15
~~~

**VERIFY:** rerun `net accounts` and reopen the three settings. Confirm a normal approved user can sign in once with the correct password. Do not deliberately reach the threshold on the active admin, built-in Administrator, service identity, or the only usable account. Lockout affects availability as well as guessing attempts; correct configuration plus a successful normal logon is the normal competition check.

**RECOVER / UNDO:** if an ordinary account is accidentally locked, stop retrying. With the example policy, wait at least 15 minutes without more bad attempts, or use another approved admin → **`lusrmgr.msc` → Users → exact account → Properties → clear Account is locked out → Apply**. The checkbox may be greyed out when it is not locked. Investigate a task/service repeatedly supplying its old password. Restore the three prior values only if this change caused a required compatibility problem, then verify again.

References: Microsoft [threshold](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-threshold), [duration](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-duration), and [reset interval](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/reset-account-lockout-counter-after).

## Auditing, rights and security options

<a id="s022"></a>
### S022 — Configure and verify advanced local auditing

**CHECK — Save the effective audit state before changing it.**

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

**FIX — Use Advanced Audit Policy, and enable the override that makes it authoritative over basic categories.**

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

**VERIFY — Read runtime policy, then observe an actual new event.**

~~~powershell
auditpol /get /category:*
Get-ItemPropertyValue -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624;StartTime=(Get-Date).AddMinutes(-15)} -MaxEvents 5 | Select-Object TimeCreated,Id,Message
~~~

Expected: the requested subcategories enabled and override value `1`. Perform one successful fresh approved login; **Event Viewer → Windows Logs → Security → Filter Current Log → Event IDs `4624`** should include that new login. Expand the event to confirm the account, time and logon type; an older service logon is not your new test. If no event matches, verify the time range, that a new logon occurred, and the effective subcategory. Do not clear logs.

**UNDO:** restore only the subcategory/override value changed if one setting is wrong. If this entire audit change must be rolled back immediately and **no later good audit changes would be lost**, use `auditpol /restore /file:C:\CP-Backup\standalone-audit-before.csv`; then restore the override's recorded prior state separately. This restore replaces audit policy, including per-user policy/options; it does not restore the registry override or erased logs. Restore an old override of `0` through its **Disabled** GUI setting, or use `New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy -PropertyType DWord -Value 0 -Force`. If the value was originally **absent**, remove only that value with `Remove-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name SCENoApplyLegacyAuditPolicy`. Choose only the recovery that matches the recorded original state. Recheck `auditpol` afterward.

References: Microsoft [advanced/basic audit interaction](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/advanced-security-auditing-faq), [override setting](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/audit-force-audit-policy-subcategory-settings-to-override), [auditpol set](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-set), and [restore scope](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-restore).

<a id="s024"></a>
### S024 — Remove unauthorized User Rights Assignments

**CHECK — These permissions can bypass ordinary group membership.** Open **`secpol.msc` → Local Policies → User Rights Assignment**. Before editing a right, record **every existing entry**, not just the one that looks wrong.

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

**FIX — One right at a time.**

1. Double-click the exact right identified by the README or a confirmed unauthorized assignment.
2. If replacing a broad allow with a required narrower allow, **Add User or Group → Locations → this server → exact approved local group/user → Check Names → OK** before removing the old entry.
3. Select only the unapproved principal → **Remove → Apply → OK**. Do not put a blank list into a logon right that required users need.
4. Inspect the corresponding **Deny** right before testing. Avoid adding new deny entries during a generic cleanup; remove a planted deny only after confirming its effect and the intended access.

For example, an ordinary unauthorized account in **Act as part of the operating system** should be removed from that right; do not replace it with Administrators or an explicit SYSTEM entry. In **Debug programs**, retain the legitimate Administrators entry unless the README sets another policy.

**VERIFY:** reopen each changed right and export a new copy:

~~~powershell
secedit /export /cfg C:\CP-Backup\standalone-rights-after.inf /areas USER_RIGHTS
Select-String -Path C:\CP-Backup\standalone-rights-after.inf -Pattern '^Se'
~~~

Compare only the edited entries. Test a **new** approved console logon, and required new RDP/network/service/task logons as applicable. Existing tokens do not prove changed rights work. `gpupdate /force` does not refresh an already signed-in user's token or prove the application still works. Reopen/restart only the affected service when an authorized verification requires a fresh service logon, leaving time for recovery.

**UNDO:** from the preserved admin console, restore the exact prior membership of the affected right in `secpol.msc`, then repeat the appropriate fresh-logon test. Use the before export to recover the exact list. Do not import the entire security export or reset all user rights. On Core, review the export and use an already approved remote management method for rights changes; do not invent a broad replacement template under time pressure.

References: Microsoft [User Rights Assignment](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment), [Act as part of the operating system](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system), and [Debug programs](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/debug-programs).

<a id="s025"></a>
### S025 — Set concrete local Security Options and test authentication

**CHECK:** open **`secpol.msc` → Local Policies → Security Options**. Record each old value before editing. This is a workgroup server: do not search for a domain GPO to fix its local policy.

~~~powershell
gpresult /scope computer /h C:\CP-Backup\standalone-policy.html /f
~~~

A workgroup policy report can show only local policy, and `gpresult` may have no RSoP data for some settings. That is not proof that all security settings are correct; inspect the exact policy and perform its functional test. If a setting repeatedly reverts, identify the local policy, management tool or task rewriting it; stop repeatedly forcing registry values.

**FIX — For each applicable row, double-click the exact option → set the stated value → Apply → OK.** The README wins over these ordinary standalone-server examples. Preserve required compatibility; do not change every security option alphabetically.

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

The UAC settings belong in shared [S021](windows-server.md#s021), SMB signing in [S057](windows-server.md#s057), and idle lock in [S078](windows-server.md#s078); follow those cards once. Do not disable UAC or set `LocalAccountTokenFilterPolicy = 1` simply to make a remote admin command work.

**VERIFY:** reopen each changed option; run `gpupdate /target:computer /force` if you edited Local Group Policy, then check the exact setting again. A message saying policy updated is not a runtime login test. Follow each policy dialog's restart requirement, grouping a necessary restart into the planned recovery window. Before and after a needed reboot:

1. Complete a fresh approved local admin login and elevation.
2. From the authorized client, open the required SMB share/site or other service using its approved account.
3. Confirm Guest remains disabled and no newly broadened anonymous access was needed.
4. Refresh the scoring report; if a required transaction fails, restore the last related value first and retest.

**UNDO:** restore only the changed option's recorded value, refresh the relevant policy, and use a fresh connection to test. Keep the successful unrelated settings. Reverting every security option at once makes it harder to find the actual cause.

References: Microsoft [security options catalog](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/security-options), [local-account sharing model](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-sharing-and-security-model-for-local-accounts), [anonymous SAM/share enumeration](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-do-not-allow-anonymous-enumeration-of-sam-accounts-and-shares), [anonymous named-pipe restrictions](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-restrict-anonymous-access-to-named-pipes-and-shares), [SID/name translation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-access-allow-anonymous-sidname-translation), [Ctrl+Alt+Delete](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-do-not-require-ctrl-alt-del), [unauthenticated shutdown](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/shutdown-allow-system-to-be-shut-down-without-having-to-log-on), and [LAN Manager authentication level](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level).

<a id="finish"></a>
## Standalone finish: start by 3:30

Return to shared **[S092](windows-server.md#s092)**. The final check covers this entire integrated route, not a second round of shared hardening.

- [ ] A fresh approved **local** administrator login and UAC elevation succeed after any restart.
- [ ] Approved ordinary users retain the required access and have no extra administrator/backup privileges.
- [ ] Disabled/deleted unauthorized accounts match the README, and required Guest exceptions are documented.
- [ ] Local password/lockout policy, account flags, advanced audit settings and edited rights read back correctly.
- [ ] Required website, share, DNS/DHCP or other client transactions work; a listening port or “Running” service alone is insufficient.
- [ ] Required RDP uses a new authenticated session; the VM console remains available.
- [ ] Updates and Defender results are reviewed; no unintended pending reboot is ignored.
- [ ] Scoring report is refreshed; record actual point changes, final time, unresolved issues and the exact rollback for a recent risky change.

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
