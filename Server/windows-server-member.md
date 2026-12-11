# Windows Server — Domain Member Server: four-hour guide

Use this guide for a **server joined to an Active Directory domain that is not a domain controller**: `ProductType = 3`, `PartOfDomain = True`, and `DomainRole = 3`. Windows Server 2016, 2019, 2022, and 2025 use the member-server workflow below; identify the actual release and installed roles in [S002](windows-server.md#s002). A workgroup server belongs in the [standalone guide](windows-server-standalone.md); a domain controller belongs in the [DC guide](windows-server-dc.md).

**Start with the timed route below.** It combines this guide with selected cards in the [shared Windows Server guide](windows-server.md). The shared cards and member cards fit inside the **same four hours**. The image README, approved users, required services, and competition rules determine what applies. This route prioritizes common, quick corrections and working services; no generic guide can know the hidden scoring checks or promise a maximum score.

Keep the [member tracker](Checklists/windows-server-member-checklist.md) open. Record the original value, one change, its result, and any score movement. Mark a task **verified**, **N/A with a reason**, or **blocked with the exact cause**. An unchanged score does not mean a required service is working.

<a id="member-four-hour-route"></a>
## 1. Follow this one four-hour route

| Elapsed time | Do these steps in order | Finish this block when |
| --- | --- | --- |
| **0:00–0:10** | Shared [S001–S005](windows-server.md#s001): read the README and existing questions, identify OS/role, open elevated PowerShell, preserve access/configuration, record the starting score and one working transaction for each required service. | You know the approved users, role, services, domain, and what must keep working. |
| **0:10–0:50** | Start approved updates using shared [S031–S032](windows-server.md#s031), then leave their window open. Check [MB001](#mb001), [MB002](#mb002), [MB005](#mb005), and [MB003](#mb003) before changing domain-dependent settings. Complete [S006–S010](#s006), [MB004](#mb004), and needed password changes in [S020](#s020). | Required access works, obvious unauthorized local access is removed, and updates are progressing. |
| **0:50–1:30** | [S016](#s016), [S019](#s019), [S022](#s022), [S024](#s024), [S025](#s025), and shared [S021](windows-server.md#s021). Check the winning GPO before making policy changes. Do a fresh approved login after access changes. | Local account policy, rights, auditing, and elevation have verified settings that survive policy refresh. |
| **1:30–1:55** | Shared Defender [S027–S030](windows-server.md#s027) and confirmed prohibited software/media [S059–S064](windows-server.md#s059). Preserve anything needed by the existing questions before removal. | Protection is working and obvious prohibited items are dealt with. |
| **1:55–2:40** | Select only installed, required role modules from [section 6](#member-role-modules). Start with the services named in the README. Check one role setting, then one client transaction. | Required website, share, DNS, DHCP, FTP, or application tasks still succeed. |
| **2:40–3:05** | Shared firewall/RDP/WinRM [S033–S036](windows-server.md#s033), IPv6 parity [S091](windows-server.md#s091), and recheck [S009](#s009). Preserve AD DNS, domain authentication, required client access, and management. | Firewall profiles are on with the necessary scoped rules, and approved remote access works. |
| **3:05–3:30** | Shared targeted startup/task/service checks [S065–S072](windows-server.md#s065), logging [S073–S074](windows-server.md#s073), and README-specific desktop/network settings [S075–S080](windows-server.md#s075). Investigate a concrete suspicious item; skip unrelated optional work. | Obvious persistence is checked and every significant change has a result recorded. |
| **3:30–4:00** | Stop adding optional changes. Finish necessary updates, reboot early in this window if required and safe, then perform [member final checks](#member-final) and shared [S092](windows-server.md#s092). Leave time to undo a failed change. | A fresh authorized user can log in, trust and policies are healthy, required client transactions pass, and final score/status is recorded. |

If an optional check takes more than about five minutes without producing a clear finding, record the blocker and move on. If a required service breaks, stop that batch and restore the last relevant change immediately. Avoid starting a major role removal, OS upgrade, broad GPO change, or lengthy optional scan in the final thirty minutes.

### Open the right tools once

These instructions use **elevated, 64-bit Windows PowerShell 5.1**, which is included with these Server releases. Start → type **Windows PowerShell** → right-click **Windows PowerShell** → **Run as administrator**. Do not choose **Windows PowerShell (x86)**. A title containing **Administrator** is a useful first check; accept the UAC prompt. [Microsoft documents the 32-bit limitation of the LocalAccounts module.](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember)

**READ ONLY — paste into that PowerShell window:**

```powershell
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
whoami
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
```

Expected: PowerShell `5.1`, `True` for the 64-bit process, `ProductType` **3**, `PartOfDomain` **True**, and `DomainRole` **3**. `ProductType = 2` or `DomainRole = 4/5` means a DC: switch guides. If LocalAccounts commands are unavailable, use **Win+R → `lusrmgr.msc` → Enter** on Desktop Experience. Do not install another shell or change execution policy just to follow this guide. Server Core lacks many local GUI tools; use the compatible command alternatives or an already authorized management workstation.

**Command labels matter:** `READ ONLY` inspects the machine; `CHANGE` changes it; `RECOVERY` restores an exact prior value. Copy only the block for the step you are doing. A prompt asking for an exact username or IP requires a value from the README or your verified inventory. Literal examples such as `DOMAIN\User` show the format, not a name to paste. PowerShell uses **one backslash** between a domain/computer name and account name.

### Prepare member-specific notes

Use the protected backup location prepared in shared [S004](windows-server.md#s004). The following creates a subfolder and collects initial diagnostic reports; it does not repair the machine. Run it **once at the start**, so the `before` files remain an initial record.

```powershell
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
```

Expected: reports exist and each native command reports success. A failed `gpresult` report is a finding; inspect its error in [MB003](#mb003), rather than treating an absent report as a clean policy. These reports describe settings; they do not create a complete AD or GPO backup. Never put passwords, password hashes, or recovery secrets into notes or command arguments.

<a id="member-identity-map"></a>
## 2. Know whether an account or policy is local or domain-wide

| Item you see | Meaning | Where to inspect or correct it |
| --- | --- | --- |
| `SERVERNAME\Alex` or `.\Alex` | A local account on this member server. A same-named domain account is a different identity. | `lusrmgr.msc`, `Get-LocalUser`, or the local-account cards below. |
| `DOMAIN\Alex` or an approved domain UPN | An Active Directory account. It is not listed by `Get-LocalUser`. | Authorized AD administration in the [DC guide](windows-server-dc.md). Do not create a same-named local replacement to make a test pass. |
| `DOMAIN\Group` inside local Administrators | Members of that domain group, possibly through nested groups, gain local admin access. | Inspect the local membership here; have the authorized AD administrator inspect domain group nesting. |
| `net accounts` without `/domain` | Local account password and lockout settings on this member. | [S016](#s016) and [S019](#s019), plus [MB003](#mb003) if domain policy controls the local settings. |
| A domain user's password requirements | Domain account policy, or an applicable fine-grained password policy. | The domain policy owner. A local `net accounts` change cannot fix this user's domain password policy. |
| A setting that is greyed out or returns after refresh | Often a domain GPO owns it; a local change may not persist. | Find its winning GPO in [MB003](#mb003). |
| A service/task identity, account ending in `$`, or Windows-managed account | It may be needed for a service, scheduled task, managed service account, or machine account. | Identify the dependency before changing membership, password, rights, or enabled status. |

A member server has its own local account database even though it is domain joined. Domain-level account policy can provide local defaults; account policy applied to a member's OU affects that member's **local** accounts, not the passwords of every domain user signing in there. Domain password policy and fine-grained policy belong to the AD workflow. [Microsoft account-policy scope](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj852214%28v%3Dws.11%29).

Keep the current administrator session open. Before removing administrators, changing deny rights, or disabling the built-in Administrator, verify that an **existing approved local recovery administrator** can actually sign in and elevate from the VM console. A cached domain sign-in alone does not prove that the server can reach a DC. Do not invent an extra account unless the README authorizes it.

## 3. Check domain health before changing access or policy

<a id="mb001"></a>
### MB001 — Verify domain membership and test the secure channel

**When:** early in the account block, again after DNS/time repairs, and in the final check.

**READ ONLY — safe first check:**

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,PartOfDomain,Domain,DomainRole
Test-ComputerSecureChannel -Verbose
```

**Expected:** the intended domain, `PartOfDomain = True`, `DomainRole = 3`, and the final Boolean `True`. The verbose message should describe a working trust relationship. `False`, an exception, or an unreachable DC needs investigation. Do not run this test on a DC; the cmdlet is intended for members and can give misleading DC results. [Microsoft secure-channel documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel).

If it fails, follow this order:

1. Confirm the adapter is connected and the README's server IP, gateway, and domain are unchanged. Do not unjoin the domain.
2. Complete [MB002](#mb002): use the correct internal DNS servers and resolve the domain's DC locator record.
3. Complete [MB005](#mb005): confirm sensible date/time and the domain time hierarchy.
4. Retest the command above. If a DC is offline or the network is unavailable, record that dependency. Repeated trust repair will not fix it.
5. Only if DNS/time/DC reachability are correct and a broken channel remains, use the targeted repair below **when the README authorizes repairing this computer account and you have a permitted domain credential**. Local administrator access alone does not grant domain repair rights.

**CHANGE — conditional repair, never a routine hardening step:**

```powershell
$CpMemberRepairCredential = Get-Credential -Message 'Approved domain credential permitted to repair this member computer account'
Test-ComputerSecureChannel -Repair -Credential $CpMemberRepairCredential -Verbose
Remove-Variable CpMemberRepairCredential
Test-ComputerSecureChannel -Verbose
```

Enter the username as `DOMAIN\ApprovedAccount` in the credential window. Keep the credential out of command text. The repair changes the machine's trust relationship; it is not a read-only test and has no useful one-click local undo. Do not unjoin/rejoin, delete the AD computer account, or reset unrelated machine accounts as a fallback.

**VERIFY:** `True`, then a fresh approved domain login and a real required domain transaction, such as opening the authorized share by its DNS name. A successful cached login without a reachable DC is insufficient. If repair fails, preserve the console session, record the exact error, and continue only independent local checks. Have the authorized domain owner address the failing domain dependency.

<a id="mb002"></a>
### MB002 — Use the correct internal AD DNS servers

**READ ONLY:**

```powershell
Get-NetAdapter | Format-Table Name,InterfaceIndex,Status,MacAddress
Get-DnsClientServerAddress | Format-Table InterfaceAlias,InterfaceIndex,AddressFamily,ServerAddresses -AutoSize
ipconfig /all
$CpMemberDomain = (Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.$CpMemberDomain" -Type SRV
```

**Expected:** the active domain-facing adapter uses the README-approved internal DNS server(s), and the SRV lookup returns domain controller names and LDAP port **389**. Record the interface index and original IPv4/IPv6 DNS settings. The index identifies the actual adapter; it is safer than assuming its name is `Ethernet`.

Public DNS such as a home router, `8.8.8.8`, or `1.1.1.1` is not a substitute for the internal AD namespace. Do not add a public resolver as a fallback on the domain adapter. External names should be resolved through the approved internal DNS infrastructure. A DNS service running on this member does not automatically mean its own IP is the right AD DNS server. [Microsoft DNS client recommendations](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings).

**CHANGE — easiest GUI method, only if the current value is wrong:**

1. Press **Win+R**, enter `ncpa.cpl`, and press **Enter**.
2. Right-click the adapter shown as connected in the inventory → **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Preserve its current IP address, subnet mask, and gateway. Under DNS, enter the exact approved **Preferred DNS server** and, only if supplied, **Alternate DNS server**. Click **OK**.
5. Inspect IPv6 DNS as well. Preserve working approved IPv6 configuration; do not disable IPv6 to avoid an IPv6 DNS problem.
6. If the README says DNS is supplied by DHCP, retain or restore **Obtain DNS server address automatically** instead of inventing static values.

**CHANGE — alternative for a known IPv4 DNS correction; it prompts for real values:**

```powershell
$CpMemberIfIndex = [int](Read-Host 'InterfaceIndex of the active domain adapter from Get-NetAdapter')
$CpMemberDns = (Read-Host 'Approved internal IPv4 DNS IPs, separated by commas').Split(',') | ForEach-Object { $_.Trim() }
Get-DnsClientServerAddress -InterfaceIndex $CpMemberIfIndex
Get-DnsClientServerAddress -InterfaceIndex $CpMemberIfIndex -AddressFamily IPv4 | Set-DnsClientServerAddress -ServerAddresses $CpMemberDns
Clear-DnsClientCache
$CpMemberDomain = (Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.$CpMemberDomain" -Type SRV
```

Use only the approved DNS addresses for that adapter; do not paste example IPs. Review both address families afterward. A failed name lookup can also indicate an upstream DNS/DC problem, not a need to keep changing the member.

**VERIFY:** the DNS listing shows the intended servers; the SRV lookup succeeds; a returned DC hostname resolves; [MB001](#mb001) returns `True`; the required website/share still resolves. Use a real DC hostname from the returned records when testing it.

**RECOVERY:** restore the recorded DNS entries through the same adapter dialog. If the adapter previously obtained DNS from DHCP, select automatic DNS again. The equivalent command is `Set-DnsClientServerAddress -InterfaceIndex <the recorded index> -ResetServerAddresses`; replace the bracketed text before use, and use it only for a previously DHCP-managed adapter. Preserve the original static IP/gateway throughout.

<a id="mb005"></a>
### MB005 — Keep member-server time on the domain hierarchy

**READ ONLY:**

```powershell
Get-Date
Get-Service W32Time
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
```

**Expected:** the date/time is plausible, Windows Time can run, configuration normally shows **Type: NT5DS**, the source normally names a domain time source/DC, and status shows a recent successful synchronization. `NT5DS` is the **configuration type**, not the literal hostname expected from `/query /source`. `Local CMOS Clock`, an unsynchronized status, or an unrelated manual internet peer needs investigation. If a VM time provider appears, check the documented lab design and actual domain synchronization before replacing it. [Microsoft Windows Time tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

**CHANGE — only for an incorrect local configuration, after DNS works:**

```powershell
w32tm /config /syncfromflags:domhier /update
Start-Service W32Time
w32tm /resync /rediscover
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
```

If the service is **Disabled**, first inspect its winning policy and original startup type; use **Win+R → `services.msc` → Windows Time → Properties** to restore the intended startup type, normally **Automatic** for a member, then **Start**. Do not keep retrying a resync while DNS, DC connectivity, or UDP 123 access is broken. If output marks the configuration as **Policy**, correct the authorized winning policy in [MB003](#mb003) instead of repeatedly applying a local override.

**VERIFY:** the member uses the expected domain source, synchronization succeeds, and a domain login and [MB001](#mb001) work. Do not change the PDC emulator's upstream NTP configuration or set this member to be a reliable domain time source. Restore the recorded exact local/GPO setting if an explicitly required custom time arrangement is disrupted.

<a id="mb003"></a>
### MB003 — Find the winning GPO before correcting a managed setting

**READ ONLY:**

```powershell
gpresult /scope computer /r
gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-current.html' /f
Start-Process 'C:\CP-Backup\Member\gpresult-current.html'
```

The `/f` refreshes the **current report**, not the initial `before` report. In the HTML report, expand **Computer Details → Settings** and find the relevant policy and **Winning GPO**. `gpresult /r` lists applied and denied GPOs, but that short list alone does not identify every setting's owner. **Win+R → `rsop.msc`** can help inspect effective security settings. [Microsoft `gpresult` reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult).

On an already authorized management workstation with Group Policy Management installed, open **`gpmc.msc` → Forest → Domains → your domain**. Inspect the server's actual OU, **Group Policy Inheritance**, and **Group Policy Results → Group Policy Results Wizard** for this computer. Use **Results**, not a Modeling simulation, to verify what was applied. Do not install RSAT or change AD merely to obtain a report during the round.

For every setting that must change, write down:

| Record | Why it matters |
| --- | --- |
| Exact setting and old/new value | Allows a targeted correction and targeted undo. |
| Winning GPO name **and GUID** | Display names alone are not a reliable identity. |
| Link location, inheritance, security filtering, and any WMI filter | The same GPO can affect other machines and users. |
| Whether the README authorizes changing that source and its affected scope | Admin access to this member is not permission to alter every domain computer. |

**CHANGE — choose the correct branch:**

- **Local policy owns it:** use the local GUI card below, then refresh policy and verify it stays changed.
- **An authorized GPO owns it and its affected scope is authorized:** in GPMC, locate that exact object under **Group Policy Objects**, right-click → **Back Up**, save to the approved backup location, and record its original setting. Edit only the intended value in that GPO. Keep its links, inheritance, security filtering, and unrelated settings intact.
- **The winning GPO affects machines outside the permitted scope, or you lack delegated rights:** record the GPO/setting/error and continue other work. A local override may disappear; mark it blocked instead of claiming success. Have the domain-policy operator make the authorized correction.

An unfamiliar GPO, OU, group, or deny entry is not proof of an attack. **Do not delete, unlink, disable, reset, or replace an entire GPO to remove one setting.** Do not run a downloaded baseline across the domain.

**VERIFY — after a deliberate policy change:**

```powershell
gpupdate /target:computer /force
gpresult /scope computer /h 'C:\CP-Backup\Member\gpresult-after.html' /f
Start-Process 'C:\CP-Backup\Member\gpresult-after.html'
```

Expected: computer policy completes successfully, the intended setting has the correct effective value/owner, and unrelated required GPOs still apply. Refresh can reapply other settings and may report a required sign-out/reboot; keep the recovery session and schedule that during your verification window. Test the affected login/service, then check the setting again. Errors reaching a DC belong in [MB001–MB002](#mb001).

**If a removed administrator reappears:** inspect these two sources in the winning GPO:

- **Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups.** The **Members of this group** list can remove existing members that are absent from the list. **This group is a member of** describes groups to which it is added. Preserve required members rather than replacing the entire list from memory. [Microsoft Restricted Groups behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/description-of-group-policy-restricted-groups).
- **Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups.** Inspect the exact item's action, member additions/removals, and **Delete all member users/groups** checkboxes. A **Replace** or broad membership removal can remove approved access. Inspect preferences directly; a basic RSoP view does not show every preference item. Change only an authorized item after backing up its GPO.

**RECOVERY:** restore the old value in the same owning policy and refresh again. A whole-GPO backup is a fallback for the authorized domain operator; restoring it can overwrite other concurrent changes. Do not import an old merged security template or reset all local policy to repair one value.

<a id="mb004"></a>
### MB004 — Check domain groups that grant local administrator access

Use this together with [S008](#s008); one inspected membership list satisfies both cards.

**READ ONLY — language-independent built-in Administrators SID:**

```powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
$CpMemberAdmins | Format-Table Name,SID
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource,SID -AutoSize
```

**Expected:** only the approved local recovery/admin accounts and approved domain users/groups. `DOMAIN\Domain Admins` can be legitimate; do not remove it merely because it is a domain group. Broad groups such as **Domain Users**, **Authenticated Users**, or **Everyone** granting local admin require explicit justification. Match the domain and SID as well as the display name.

The list shows **direct members**, not all people hidden inside nested domain groups. If the README names allowed administrators individually, have the authorized AD operator expand each approved domain group in **Active Directory Users and Computers → group Properties → Members** and check nested groups. If the ActiveDirectory module already exists and directory reads are allowed, this read-only alternative shows recursive leaf members:

```powershell
$CpMemberDomainGroupSid = Read-Host 'SID of the approved DOMAIN group from the membership inventory'
Get-ADGroupMember -Identity $CpMemberDomainGroupSid -Recursive | Select-Object Name,SamAccountName,ObjectClass
```

Use a domain group SID, not a local group SID or an unqualified display name. Do not install the module just for this optional read. Removing someone from a domain group would affect other systems; this member guide changes only its **local** group memberships. An unresolved SID or lookup error is a reason to investigate connectivity and provenance, not to delete every unknown SID.

**CHANGE:** remove the exact unauthorized **local group membership** using [S008](#s008). If Restricted Groups or a preference item supplies it, correct the authorized source with [MB003](#mb003) so it does not return.

**VERIFY:** repeat the list after `gpupdate /target:computer /force`. Confirm approved administrators can elevate in a fresh session and an approved ordinary domain user is not an administrator. Existing sessions may keep an old access token until sign-out; do not judge removal solely from an already-open elevated window.

## 4. Fix local users and local privileged groups

<a id="s006"></a>
### S006 — Inventory local users without confusing them with AD users

**GUI:** **Win+R → `lusrmgr.msc` → Users**. Open each relevant user's **Properties** and record whether it is disabled, its group memberships, and its purpose.

**READ ONLY:**

```powershell
Get-LocalUser | Sort-Object Name | Format-Table Name,Enabled,PasswordRequired,PasswordExpires,LastLogon,SID -AutoSize
Get-CimInstance Win32_Service | Select-Object Name,State,StartMode,StartName | Sort-Object StartName
Get-ScheduledTask | Select-Object TaskPath,TaskName,@{Name='RunAs';Expression={$_.Principal.UserId}}
```

Classify each local account as **approved human**, **approved service/recovery**, **Windows-managed**, or **confirmed unauthorized**. Compare with the README's scope: a list of domain users does not automatically declare every Windows-managed local account unauthorized. `DefaultAccount`, `WDAGUtilityAccount` when present, and similarly managed accounts need identification. A missing `LastLogon` or blank expiration timestamp alone does not prove misuse. [Microsoft local-account reference](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts).

For approved ordinary local humans, inspect **Properties** for **Password never expires**, **User cannot change password**, and **User must change password at next logon**. Correct a planted exception only when it conflicts with the README/selected policy. Preserve documented service-account requirements. `PasswordExpires` is a date or empty value, not a switch to set directly.

**CHANGE — enable an existing approved local human only when the README says it must be usable:** first confirm its exact local identity, intended groups, and approved password. In **`lusrmgr.msc` → Users → exact user → Properties**, clear **Account is disabled → Apply → OK**. Do not enable every disabled account or a Windows-managed/service account from this human-user instruction.

**PowerShell alternative — inspect first:**

```powershell
$CpMemberEnableName = Read-Host 'Exact approved LOCAL human username that must be enabled'
Get-LocalUser -Name $CpMemberEnableName -ErrorAction Stop | Format-List Name,Enabled,SID,Description
```

After confirming that displayed identity, run in the same window:

```powershell
Enable-LocalUser -Name $CpMemberEnableName -ErrorAction Stop
Get-LocalUser -Name $CpMemberEnableName | Format-Table Name,Enabled,SID
```

**CHANGE — create a missing local human only if the README explicitly requires a LOCAL account that is absent from the inventory:** a missing `DOMAIN\User` must be handled by the authorized domain operator. Never create a same-named local substitute to work around domain login, DNS, or trust problems.

1. Open **`lusrmgr.msc` → Users → right-click the empty list area → New User**.
2. Enter the exact required **User name**, then the approved strong password and confirmation. Follow a protected/required credential from the README; otherwise choose a unique password meeting the effective local policy.
3. Set **User must change password at next logon** only when required. For an ordinary human, leave **User cannot change password** and **Password never expires** unchecked unless the README specifies an exception. Leave **Account is disabled** unchecked only when this account is meant to be active.
4. Click **Create → Close**. Open the new user's **Properties → Member Of** and confirm ordinary **Users** membership. Add only additional groups explicitly required by the README through **Groups → exact group → Properties → Add → Locations → this computer → exact username → Check Names → OK**. Do not add Administrators by default.

**PowerShell alternative — one explicitly required missing LOCAL human:** this creates the account enabled. If the README requires it to start disabled, add `-Disabled` to `New-LocalUser` before running the block.

```powershell
$CpMemberNewName = Read-Host 'Exact missing LOCAL username explicitly required by the README'
$CpMemberNewPassword = Read-Host 'Approved strong password for this new local human' -AsSecureString
New-LocalUser -Name $CpMemberNewName -Password $CpMemberNewPassword -ErrorAction Stop
Remove-Variable CpMemberNewPassword
```

Proceed only after creation succeeds. This creates an ordinary local account; add its ordinary Users membership with the localized built-in group selected by SID:

```powershell
$CpMemberUsers = Get-LocalGroup -SID 'S-1-5-32-545'
Add-LocalGroupMember -Group $CpMemberUsers -Member "$env:COMPUTERNAME\$CpMemberNewName" -ErrorAction Stop
Get-LocalUser -Name $CpMemberNewName | Format-Table Name,Enabled,SID
Get-LocalGroupMember -Group $CpMemberUsers | Format-Table Name,SID -AutoSize
```

If any command fails, inspect the exact error; do not create another username or add a domain identity as a substitute. The creation command does not set **User must change password at next logon**; set that only when required through the account's GUI properties or the already authorized management path. [Microsoft local-user creation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser?view=powershell-5.1); [enabling an existing local user](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/enable-localuser?view=powershell-5.1).

**VERIFY:** every local identity has a reason to exist or an explicit action in your notes. Confirm whether each username you plan to change is `SERVERNAME\User` or `DOMAIN\User`. Test a fresh login as any approved account you enabled/created, using `.\User` at this server's console or `SERVERNAME\User` in a remote credential prompt, and confirm only its intended rights. Keep the recovery session open. Then continue to the matching card below.

**RECOVERY:** if you enabled the wrong account, restore its recorded disabled status through **Properties → Account is disabled**. If you created the wrong account, disable that exact new account using [S007](#s007), then review its dependencies before any required deletion. Recreating a deleted name does not recover the original SID.

<a id="s007"></a>
### S007 — Disable one confirmed unauthorized local user

**Before changing it:** finish any existing question that depends on the account/files. Check [S006](#s006) for a service/task dependency, ensure it is not your current account, and preserve the verified recovery administrator. This card does not delete AD users.

**CHANGE — GUI:** **`lusrmgr.msc` → Users → exact user → Properties → check Account is disabled → Apply → OK**.

**CHANGE — PowerShell alternative, one exact local name:**

```powershell
$CpMemberUser = Read-Host 'Exact unauthorized LOCAL username to disable; do not enter DOMAIN\user'
Get-LocalUser -Name $CpMemberUser -ErrorAction Stop | Format-Table Name,Enabled,SID
```

Check that displayed identity before pasting the next block in the **same window**:

```powershell
Disable-LocalUser -Name $CpMemberUser -ErrorAction Stop
Get-LocalUser -Name $CpMemberUser | Format-Table Name,Enabled,SID
```

**Expected:** `Enabled = False`. Disabling preserves the profile and is easier to reverse. If the README explicitly requires deletion, complete the needed evidence review first; then use **Users → exact disabled user → Delete**. Deleting an account discards its SID, so recreating the same name does not restore its old access. Do not batch-delete users or profiles.

**VERIFY:** the approved accounts still log in; required services/tasks still run. If an unauthorized account has an existing logged-on session, disabling it does not by itself remove that session's token. Review **Task Manager → Users** and sign off only the confirmed unauthorized session after preserving needed evidence.

**RECOVERY:** for an account disabled by mistake, **Properties → clear Account is disabled**, or `Enable-LocalUser -Name $CpMemberUser` in the same window. Restore only the previously approved state. A deletion cannot be undone by enabling the old name.

<a id="s008"></a>
### S008 — Correct local Administrators membership

Read [MB004](#mb004) first for domain groups and policy-supplied membership. Record the exact members before removal.

**GUI:** **`lusrmgr.msc` → Groups → Administrators → Properties**. On a non-English image, use the group name returned by its SID below.

**READ ONLY:**

```powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource,SID -AutoSize
```

**CHANGE:** select one confirmed unauthorized member → **Remove → Apply**. Preserve the required domain administrators and the existing approved local recovery admin. Removing an entry from Administrators does not delete the user and does not remove unrelated memberships.

**CHANGE — alternative after matching the exact inventory entry:**

```powershell
$CpMemberAdmins = Get-LocalGroup -SID 'S-1-5-32-544'
$CpMemberPrincipal = Read-Host 'Exact unauthorized member as shown above: COMPUTER\User or DOMAIN\Group'
Remove-LocalGroupMember -Group $CpMemberAdmins -Member $CpMemberPrincipal -ErrorAction Stop
Get-LocalGroupMember -Group $CpMemberAdmins | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
```

Do not remove an entire approved domain group just because one of its nested users is unauthorized. Record the domain-group issue for the authorized domain operator. If the membership returns on refresh, fix its source using [MB003](#mb003).

**VERIFY:** approved admins elevate in a fresh session. For an existing approved ordinary user, open a fresh non-elevated command prompt and run `whoami /groups`; it should not show Administrators membership. An admin's normal filtered UAC token can show Administrators as **deny only**, so that output is not proof the person has lost administrator membership. Match the intended ordinary identity and its actual group list.

**RECOVERY:** **Administrators → Add → enter the exact previously approved principal → Check Names → OK**. If needed, select **Locations** to choose this computer for a local user or the domain for a domain user. Restore the owning GPO's prior membership instead if policy controls it.

<a id="s009"></a>
### S009 — Review Remote Desktop Users and Backup Operators

**READ ONLY:**

```powershell
$CpMemberRdp = Get-LocalGroup -SID 'S-1-5-32-555'
$CpMemberBackup = Get-LocalGroup -SID 'S-1-5-32-551'
Get-LocalGroupMember -Group $CpMemberRdp | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
Get-LocalGroupMember -Group $CpMemberBackup | Format-Table Name,ObjectClass,PrincipalSource -AutoSize
```

**Expected:** Remote Desktop Users contains only approved RDP users/groups; Backup Operators contains only required, approved backup operators. An empty group can be correct when no such access is required. Do not add **Domain Users** to make an individual RDP test pass. Backup rights can bypass normal file access checks, so this is a privileged group, not a convenient way to grant access to one folder.

**CHANGE — GUI:** **`lusrmgr.msc` → Groups → the exact group → Properties → select the unauthorized member → Remove → Apply**. Use the localized names returned above. Preserve required service/backup identities. For adding an approved RDP user, use **Add → Locations → correct computer/domain → type the exact account → Check Names → OK**.

RDP also requires the **Allow log on through Remote Desktop Services** right, no applicable **Deny** right, the RDP service/setting, and a working firewall rule. Administrators can have RDP rights without appearing in Remote Desktop Users. Check [S024](#s024) and shared [S035](windows-server.md#s035); group membership alone does not prove RDP works.

**VERIFY:** use a fresh RDP connection as the approved account from the approved client if RDP is required. Confirm the required backup task completes or has the expected access. If neither feature is required, confirm it remains restricted and record N/A for the client transaction. Recheck membership after Group Policy refresh.

**RECOVERY:** re-add only the exact removed approved principal to its original group, or restore the membership in its authorized owning GPO. Never add broad groups as a repair shortcut.

<a id="s010"></a>
### S010 — Identify renamed Guest and Administrator by SID

Names can be changed. The local built-in Administrator ends in **`-500`**; Guest ends in **`-501`**.

**READ ONLY:**

```powershell
Get-LocalUser | Where-Object { $_.SID.Value -match '-(500|501)$' } | Format-Table Name,Enabled,PasswordRequired,SID -AutoSize
```

**CHANGE — disable Guest unless the README explicitly requires it:**

```powershell
$CpMemberGuest = Get-LocalUser | Where-Object { $_.SID.Value -match '-501$' }
$CpMemberGuest | Disable-LocalUser
Get-LocalUser -SID $CpMemberGuest.SID | Format-Table Name,Enabled,SID
```

In the GUI, use the actual name found by the SID, then **Properties → Account is disabled**. Expected: Guest `Enabled = False`. Do not create or rename another user to mimic a missing built-in account.

For the `-500` Administrator, follow the README. First verify a **different approved local administrator** can sign in and elevate from the console; then disable the built-in account only if authorized. Keep a permitted recovery path if domain trust fails. Microsoft specifically notes the importance of another local administrator before disabling it. [Administrator account status](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/accounts-administrator-account-status).

**VERIFY:** Guest is disabled where required, the chosen approved local administrator works, and the built-in Administrator has the intended status after policy refresh. If a built-in account was disabled by mistake, restore its recorded status through **Properties** in the still-open approved admin session.

<a id="s020"></a>
### S020 — Change only the required account passwords, using a masked prompt

First identify whether the target is local or domain. **This card changes local passwords only.** A domain account, group-managed service account, service identity, or IIS application-pool identity needs the appropriate authorized owner/workflow.

Before a local reset, check the service/task inventory in [S006](#s006). Resetting a service password without updating its service/task credential can stop a required role. An administrative password reset can also make some EFS-encrypted files and protected stored credentials inaccessible; use the user's normal **Ctrl+Alt+Delete → Change a password** when the old password is known and that preserves needed access. Do not reset an account solely to generate an audit event. [Microsoft documents the protected-data risk of administrative password resets.](https://learn.microsoft.com/en-us/windows/win32/seccrypto/example-c-program-using-cryptprotectdata)

**If the README gives a required password, use that exact value.** Otherwise use a strong unique password that meets the effective policy and keep it only in the approved team password handoff. Do not paste a password from an online example or reuse a published guide password. Set policy in [S016](#s016)/[S019](#s019) first when practical; if an exposed human password needs immediate replacement, use one that meets the intended policy and verify after policy changes.

**CHANGE — local reset with a hidden password prompt:**

```powershell
$CpMemberUser = Read-Host 'Exact approved LOCAL username whose password must be changed'
Get-LocalUser -Name $CpMemberUser -ErrorAction Stop | Format-Table Name,Enabled,SID
```

Check the identity, then paste in the same window:

```powershell
$CpMemberPassword = Read-Host 'Enter the approved new password; input is hidden' -AsSecureString
Set-LocalUser -Name $CpMemberUser -Password $CpMemberPassword -ErrorAction Stop
Remove-Variable CpMemberPassword
```

**GUI alternative:** **`lusrmgr.msc` → Users → right-click exact user → Set Password**. Read the reset warning, and proceed only after checking the dependencies above. Enter and confirm the approved new password. Set **User must change password at next logon** only when the README requires it; this can interfere with service and some RDP logons. Preserve documented service-account password exceptions.

For an **ordinary local human** whose README requires normal password aging and self-service changes, open **Users → exact user → Properties** and clear **Password never expires** and **User cannot change password**. Do not apply those flags to a documented service identity. In the same PowerShell window, the equivalent is:

```powershell
$CpMemberUser = Read-Host 'Exact approved LOCAL human username whose password flags need correction'
Set-LocalUser -Name $CpMemberUser -PasswordNeverExpires $false -UserMayChangePassword $true -ErrorAction Stop
Get-LocalUser -Name $CpMemberUser | Format-List Name,PasswordRequired,PasswordLastSet,PasswordExpires,UserMayChangePassword
```

If the README requires a password-required account and that last output says `PasswordRequired = False`, set the flag for that exact inspected local user with `net user "$CpMemberUser" /passwordreq:yes`. This flag does not create a password or prove that the old password was strong. `Set-LocalUser` has no `-PasswordRequired` switch. [Microsoft Set-LocalUser parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/set-localuser?view=powershell-5.1).

**VERIFY:** use the approved account for a fresh login at the console; confirm its expected rights and needed resource access. Keep the original administrator session open during the test. Verify any service/task whose credential was intentionally updated. A command that reports success is not a login test. If a new password is rejected, inspect effective length/complexity/history/minimum-age rules; do not weaken policy to accept a weak password. A lost password is not recovered from these reports; use the authorized reset/recovery process.

## 5. Set the effective local policy with exact values

The following values are a **worked example when the README is silent**, aligned with the other Server guides. They are **not universal Microsoft defaults or known scorer thresholds**. Preserve an existing stronger, compatible policy unless the README requires a specific change. A stricter lockout is not automatically better: it can lock out legitimate service identities. On a member, use [MB003](#mb003) to determine whether these local-account settings are owned by a GPO.

<a id="s016"></a>
### S016 — Local password policy: exact GUI path and values

**READ ONLY:** run `net accounts`, then **Win+R → `secpol.msc` → Account Policies → Password Policy**. Record the current values before editing. `net accounts` does not display every GUI option, including complexity and reversible encryption.

| Setting in Password Policy | Worked example | What to check |
| --- | --- | --- |
| Enforce password history | **24 passwords remembered** | Prevent ordinary humans from immediately reusing recent passwords. |
| Maximum password age | **90 days** | README-specific; do not replace an explicitly managed service-account policy. |
| Minimum password age | **1 day** | Prevent repeated cycling through password history. It can prevent an ordinary user from changing again immediately. |
| Minimum password length | **14 characters** | Keep a stronger compatible current length. Do not lower it to match this example. |
| Password must meet complexity requirements | **Enabled** | Windows checks name-related restrictions and characters from at least three categories; it does not simply require all four of uppercase/lowercase/digit/symbol. |
| Store passwords using reversible encryption | **Disabled** | A change does not retroactively rewrite an existing password; follow required password-change instructions. |

**CHANGE — GUI, preferred:** double-click each setting that needs correction → enter the intended value or select **Enabled/Disabled** → **Apply → OK**. If domain policy controls it, edit only its authorized owner in [MB003](#mb003). Do not remove the server from the domain to make a local field editable.

**CHANGE — optional alternative for the four numeric local settings, only if all four values below are your intended policy:**

```powershell
net accounts /minpwlen:14 /maxpwage:90 /minpwage:1 /uniquepw:24
net accounts
```

This command does **not** enable complexity or disable reversible encryption; use the GUI for those. Do not add `/domain`. The command's target is the local account policy, and an applied domain GPO can overwrite it. [Microsoft net-accounts reference](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/net-commands-on-operating-systems); [Microsoft complexity behavior](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements).

**Server Core — only when [MB003](#mb003) confirms the local policy owns these settings:** use the [standalone S016 narrow six-field Core method](windows-server-standalone.md#s016), following **only its Server Core alternative**, guarded initial export, template validation, dedicated database, six-field readback, and narrow undo. Apply your intended values; remain on this member-server route. If a domain GPO owns any setting, use already authorized remote GPMC to edit that winning GPO within the permitted scope. Do not use the local template to override a domain policy. If that management path is unavailable, record the exact blocked setting and continue other work.

**VERIFY:** on Desktop Experience, reopen all six GUI settings; on Core, use the linked six-field export/readback. Run `net accounts` as well. After `gpupdate /target:computer /force`, the intended values must still apply. Perform a required password change for an existing approved **local** human with [S020](#s020); do not create an unauthorized test account or repeatedly change passwords just to test history. A successful domain password change does not test these local settings. Policy changes do not automatically replace existing weak passwords.

**RECOVERY:** restore only the particular incorrect value in the same owning local/GPO setting, then refresh and verify. If the README specifies an incompatible required credential, record the conflict and follow that image's instructions; do not silently weaken unrelated settings.

<a id="s019"></a>
### S019 — Local lockout policy: keep threshold, duration, and reset consistent

**GUI:** **`secpol.msc` → Account Policies → Account Lockout Policy**. These are local-account settings on the member. Do not edit domain account lockout through this machine's local policy.

| Setting | Worked example when README is silent |
| --- | --- |
| Account lockout threshold | **10 invalid logon attempts** |
| Account lockout duration | **15 minutes** |
| Reset account lockout counter after | **15 minutes** |

**CHANGE — GUI:** set threshold first. If Windows proposes matching duration/reset values, read the dialog and then explicitly set all three intended values. Duration must be at least the reset-counter interval. Do not use duration **0** unless the README specifically wants manual administrative unlock; it means the account stays locked until unlocked. Newer builds may show an additional Administrator-account lockout option; do not invent a matching option on older builds, and preserve the working recovery plan.

**CHANGE — optional command alternative for this exact worked example:**

```powershell
net accounts /lockoutthreshold:10 /lockoutduration:15 /lockoutwindow:15
net accounts
```

If the command rejects an existing policy combination, use the GUI to set the three values consistently. Do not set a zero threshold to bypass a troublesome lockout. Inspect repeated failures from a service/task using an outdated password instead.

**VERIFY:** `net accounts` displays the intended threshold, duration, and observation window after policy refresh. Review the GUI if a field is managed. **Do not deliberately exhaust login attempts on your administrator or a service account.** Check a normal successful login with correct credentials instead.

**RECOVERY:** restore the previous specific policy values if you accidentally changed the wrong scope. For an approved local user locked out during a legitimate test, stop the failing retry source; wait for the configured duration or use the approved admin's **`lusrmgr.msc` → user Properties → clear Account is locked out**, when that box is available. Domain lockouts require the authorized domain workflow, not local-user editing.

<a id="s022"></a>
### S022 — Enable useful advanced auditing and prove an event appears

**READ ONLY:**

```powershell
auditpol /get /category:*
```

Use **`secpol.msc` → Advanced Audit Policy Configuration → System Audit Policies**. In a domain GPO, the path is **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**. Check the winning GPO first.

**CHANGE — a focused worked baseline when the README does not specify otherwise:**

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

Double-click the exact subcategory, select **Configure the following audit events**, check the requested boxes, and **Apply**. Some subcategories do not generate every kind of failure event; the setting alone is not evidence an event occurred. Add any explicitly requested file/process auditing through its appropriate shared card; do not enable every high-volume category without a requirement.

Also open **Local Policies → Security Options → Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings** → **Enabled**. Use advanced policy consistently rather than toggling the old broad **Local Policies → Audit Policy** categories afterward. [Microsoft advanced-policy precedence](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/audit-force-audit-policy-subcategory-settings-to-override).

**CHANGE — English-language command alternative, only for local-owned settings:**

```powershell
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Special Logon" /success:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable /failure:enable
auditpol /set /subcategory:"Security System Extension" /success:enable /failure:enable
auditpol /set /subcategory:"System Integrity" /success:enable /failure:enable
```

On a non-English image, use the GUI or the exact localized subcategory names printed by `auditpol /list /subcategory:*`. These commands are not a replacement for correcting an authorized GPO that owns the setting.

**VERIFY:** refresh policy, repeat `auditpol /get /category:*`, and check **Event Viewer → Windows Logs → Security → Filter Current Log**. A fresh approved local/domain login to this server should produce a recent **4624** with the intended account and appropriate logon type; a legitimate recent password/account/group change may produce related events. Do not force a lockout or change a password just to manufacture evidence. Keep logs; do not clear them. Shared [S074](windows-server.md#s074) covers retention.

**RECOVERY:** revert the individual subcategory in the same policy source. The initial `audit-before.csv` is a full audit-policy backup; restoring it would undo other audit improvements, so use that only for an authorized full rollback, not for one incorrect checkbox.

<a id="s024"></a>
### S024 — Correct User Rights Assignment without breaking logons or services

**GUI:** **`secpol.msc` → Local Policies → User Rights Assignment**. Use [MB003](#mb003) to identify domain-controlled settings. A user right is different from membership in Administrators and different from a folder permission.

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

**CHANGE — one right at a time:**

1. Double-click the right to correct; record its current principals.
2. If the needed approved entry is missing, choose **Add User or Group → Locations** and select this computer or the domain as appropriate. Enter the exact principal → **Check Names → OK**.
3. Select only the confirmed unauthorized entry → **Remove → Apply**. Do not clear a whole service/task or network list from a generic checklist.
4. For an unintended deny, remove that exact conflicting entry in the owning policy. Adding another allow does not defeat the deny.
5. Refresh computer policy, then check that the effective list persists. Changing a right may require a fresh logon/service restart to receive a new token; plan that test without ending your recovery session.

For a local administrator who cannot RDP, inspect both **Allow** and **Deny log on through Remote Desktop Services**. A deny for a group that includes local accounts can intentionally block local-account network access even if RDP is otherwise enabled; preserve the README's approved login design and use the intended domain account. Do not remove an entire protective deny list just to make an unapproved account work.

**VERIFY:** test approved console login, required RDP, the required share/application transaction, and the service/task affected by the changed right. Run a client test under the intended ordinary user, not only the administrator. If it fails, restore the original exact principal list in the owning policy and refresh before trying a different change.

<a id="s025"></a>
### S025 — Set useful security options and verify their owner

**GUI:** **`secpol.msc` → Local Policies → Security Options**. Record the old value and winning GPO for each change. The following are useful member-server checks when compatible with the image; follow a specific README requirement first.

| Exact setting | Intended value / condition |
| --- | --- |
| Accounts: Guest account status | **Disabled** unless explicitly required; identify the actual account by RID in [S010](#s010). |
| Accounts: Limit local account use of blank passwords to console logon only | **Enabled**. Also fix required local human passwords; this option does not itself set a password. |
| Interactive logon: Do not require CTRL+ALT+DEL | **Disabled**. On a VM use the hypervisor's **Send Ctrl+Alt+Delete** command when signing in. |
| Interactive logon: Machine inactivity limit | Worked example **900 seconds (15 minutes)** if the README is silent; keep a stronger compatible limit. Follow shared [S078](windows-server.md#s078) once; record the required restart and verify the actual idle timeout afterward. |
| Network access: Allow anonymous SID/Name translation | **Disabled**. |
| Network access: Do not allow anonymous enumeration of SAM accounts | **Enabled**. |
| Network access: Do not allow anonymous enumeration of SAM accounts and shares | **Enabled**, after confirming no required anonymous legacy application. |
| Network access: Let Everyone permissions apply to anonymous users | **Disabled**. |
| Network access: Sharing and security model for local accounts | **Classic — local users authenticate as themselves** for required authenticated local-account access; do not switch a member to Guest-only. |
| Network security: Do not store LAN Manager hash value on next password change | **Enabled**. The name matters: existing affected credentials require the approved subsequent password change. |
| Network security: LAN Manager authentication level | **Send NTLMv2 response only. Refuse LM & NTLM** when the README/required clients support it. Keep a documented necessary compatibility setting until the required client path is tested. This is not a blanket ban on all NTLM, including NTLMv2. |
| Shutdown: Allow system to be shut down without having to log on | **Disabled** unless specifically required. |

UAC/elevation settings are in shared [S021](windows-server.md#s021); SMB signing is in [S057](windows-server.md#s057). Use those exact cards rather than changing the same setting twice. Do not enable an **all NTLM deny**, mandatory LDAP/TLS changes, or unrelated authentication restrictions merely because a stricter name sounds better. Member applications can depend on domain authentication paths that need a real client test. [Microsoft LAN Manager authentication levels](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level).

**CHANGE:** double-click the specific local-owned setting → select its intended option/value → **Apply → OK**. For domain-managed settings, edit only the authorized winning GPO as described in [MB003](#mb003). Do not blindly apply a full security template.

**VERIFY:** `gpupdate /target:computer /force`, reopen the setting, regenerate the result report, and test the affected login/share/application. For **Machine inactivity limit**, [Microsoft requires a restart for the changed policy to become effective](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit). Record that pending restart and use shared [S078](windows-server.md#s078) and [S092](windows-server.md#s092) to schedule it with recovery time. After the restart, leave an approved interactive session idle for its configured interval while doing other work outside that session; confirm it locks automatically and requires the approved credentials to unlock. A manual **Win+L** test alone proves neither the idle timeout nor adoption of the changed policy. Start this test early enough to observe the full interval. A new authentication failure after a single option change is a reason to restore that recorded value and investigate client compatibility.

## 6. Select installed roles and preserve their domain dependencies

<a id="member-role-modules"></a>
Use shared [S005](windows-server.md#s005) and [S040](windows-server.md#s040) to identify what is installed. Run only the relevant module inside the **1:55–2:40** block. Being domain joined does not mean this member is a DC or requires every AD-related server role.

| Required role or feature | Detailed shared cards | Member-server check and real transaction |
| --- | --- | --- |
| File server / SMB shares | [S054–S058](windows-server.md#s054) | Preserve the correct domain groups in both share and NTFS permissions. Test the exact required `\\server\share` under an approved ordinary user; confirm intended read/write and forbidden access. Do not use only your administrator's successful test. |
| IIS web application | [S042–S045](windows-server.md#s042) and [S088](windows-server.md#s088) | Preserve its application-pool identity, content permissions, required Windows authentication, bindings, and certificate. Test the exact required URL by DNS name from the intended client, including authenticated paths. A service marked Running is insufficient. |
| FTP | [S046](windows-server.md#s046) | Preserve required authentication, authorization, content folder, TLS mode, and data-channel firewall access. Test the approved client's login and required transfer, not just the control port. |
| DNS server | [S047–S049](windows-server.md#s047) | Distinguish the server's DNS role from its **DNS client** settings in [MB002](#mb002). Secure-only dynamic updates require an AD-integrated zone; do not convert/delete a standard zone just to expose a checkbox. Query the required records from the client. |
| DHCP server | [S050–S051](windows-server.md#s050) | Preserve the scope, reservations, exclusions, gateway and internal domain DNS options. Verify authorization when the domain design requires it. Renew only an appropriate test client's lease, not the server's adapter blindly. |
| RDP / WinRM management | [S035–S036](windows-server.md#s035) | Preserve the intended domain or local identity, group/right, listener, firewall scope and transport. Test the approved remote client while keeping console recovery available. |
| Backup, printing, or other required application | [S037–S041](windows-server.md#s037), [S068](windows-server.md#s068) | Preserve its service account, password dependency, logon rights and resource permissions. Run its actual approved task. Do not disable a core service because its name is unfamiliar. |

Do not disable Netlogon, Windows Time, DNS Client, Group Policy Client, RPC, or other required dependencies to reduce a service count. Read each service's purpose and dependencies in **`services.msc` → Properties → Dependencies**. Do not change the domain adapter to public DNS, disable IPv6, or blanket-block traffic to DCs to obtain an apparently simpler firewall policy.

<a id="member-final"></a>
## 7. Reserve 3:30–4:00 for verification and recovery

Finish shared [S092](windows-server.md#s092), including score/status and any required update reboot. Keep your console session and verified local recovery credentials available. Perform this read-only member health pass after the last policy refresh/reboot:

```powershell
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
```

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

## Microsoft references and validation scope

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
