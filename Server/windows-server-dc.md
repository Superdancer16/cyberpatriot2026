# Windows Server — Domain Controller: a beginner's four-hour guide

Use this guide when **DomainRole is 4 or 5**, **ProductType is 2**, and Active Directory Domain Services (AD DS) is installed. This is the domain-controller version; [standalone](windows-server-standalone.md) and [member-server](windows-server-member.md) instructions use different account and policy tools.

**Start with the route below.** It combines this guide with the [shared Windows Server cards](windows-server.md). You do not need to finish the shared guide before starting this one. Use the [DC checklist](Checklists/windows-server-dc-checklist.md) to track this guide's 27 checks and the [shared checklist](Checklists/windows-server-common-checklist.md) for common checks.

The aim is to find clear scoring fixes early and keep domain logon, DNS, Group Policy, and required applications working. The image README and competition rules decide the requirements; neither this guide nor a particular setting can guarantee maximum points. **Check → make one change → verify the required service → refresh the score report → write down the result.**

## The four-hour route

Times are elapsed time, not deadlines for every individual card. Skip absent roles. If one investigation takes more than about five minutes without a clear cause, record the exact error and move to the next applicable task. Return to it after clear fixes.

| Elapsed time | Follow this sequence | What should be finished |
|---|---|---|
| **0:00–0:10** | Shared [S001–S005 preparation](windows-server.md#s001); then read-only [DC001–DC005](#dc001). | README lists, starting score, version/role, console access, backups, and a quick DNS/SYSVOL/time health baseline. |
| **0:10–0:50** | [S011–S015 accounts/groups](#s011), required [S020 passwords](#s020); start approved [S031–S032 updates](windows-server.md#s031). | Unauthorized access removed, required accounts preserved, updates downloading while you work. |
| **0:50–1:30** | [S026 GPO source/backup](#s026) first; [S017–S019 password/lockout policy](#s017), [S023–S025 audit/rights/options](#s023), shared [S021 UAC](windows-server.md#s021). | Exact policy values set in the correct GPO, with effective results checked. |
| **1:30–1:55** | Shared [S027–S030 Defender](windows-server.md#s027), [S059–S065 prohibited software/files/browser](windows-server.md#s059). | Approved antivirus working, confirmed unwanted items handled after evidence preservation. |
| **1:55–2:40** | [S052–S053 AD health/time](#s052); shared [S037–S041 services/roles](windows-server.md#s037). Only installed roles: [S042–S046 IIS/FTP](windows-server.md#s042), [S047–S051 DNS/DHCP](windows-server.md#s047), [S054–S056 file permissions](windows-server.md#s054), [S088–S090 dependencies/certificates/TLS](windows-server.md#s088). Use [S081–S087](#s081) for a matching README requirement or confirmed DC finding. | Required domain and role transactions pass; specific role weaknesses fixed. Advanced protocol changes are conditional work, not a required migration in this window. |
| **2:40–3:05** | Shared [S033–S036 firewall/RDP/WinRM](windows-server.md#s033), [S057–S058 SMB](windows-server.md#s057), [S075–S076 name resolution](windows-server.md#s075), [S091 IPv6 firewall](windows-server.md#s091). | Approved management and client paths work; unnecessary access is removed without blocking AD. |
| **3:05–3:30** | Shared [S066–S074 persistence/logging](windows-server.md#s066), [S077–S080 session/device settings](windows-server.md#s077). | Targeted findings checked; logging and session protection verified. |
| **3:30–4:00** | [DC finish checks](#finish) plus shared [S092](windows-server.md#s092). | Fresh client logon, SYSVOL, DNS, required services, score review, and time for a small correction or necessary reboot. Stop introducing large changes. |

**Preserve question evidence before removing anything:** use shared [S001](windows-server.md#s001). Keep one working admin console open while testing a second approved login. An existing session is not proof that a new logon will succeed.

## How to follow the commands

On Desktop Experience: **Start → type Windows PowerShell → right-click → Run as administrator**. Use **64-bit Windows PowerShell 5.1**, not PowerShell (x86). Paste a whole fenced block, wait for it to finish, and read the output before the next block. Commands labelled **Inspect** do not harden the machine. Commands labelled **Change** change the stated object only.

On Server Core, run `powershell.exe` from the console. Use the PowerShell procedures and, when GPMC/ADUC is required, an already approved Windows management computer with RSAT connected to this domain. Do not install a desktop, promote/demote the DC, or create a new management path merely to follow a screenshot-free GUI procedure.

Where a block uses `Read-Host`, type the **real value from this image** when prompted. For an AD user, use the exact **sAMAccountName** shown by the inventory or its distinguished name; do not paste `DOMAIN\USER` into an AD `-Identity` argument. A prompt for a password uses `-AsSecureString`; nothing should echo or be recorded in this guide/checklist.

Run the setup in **DC001** once in each new PowerShell session. It creates `$ADServer`, `$Domain`, `$Forest`, and `$DCBackup` for later blocks. After a reboot, run it again; the notes folder stays the same. If an inspection errors, fix the error or record the task as blocked. Empty output from a failed command is not a passing result.

## Identity and preflight: inspect before changing AD

<a id="dc001"></a>
### DC001 — Confirm the DC, OS version, and writable status

**Inspect — paste this first:**

~~~powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, ProductType
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain, DomainRole
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName, InstallationType
Get-WindowsFeature AD-Domain-Services, DNS, DHCP
Get-Service NTDS, KDC, Netlogon, DFSR, W32Time
~~~

Expected: **ProductType 2**, **DomainRole 4 or 5**, **PartOfDomain True**, and AD DS installed. `NTDS`, `KDC`, and `Netlogon` should normally be running. DNS/DHCP need only be installed when this machine is assigned those roles. A stopped service is a finding to investigate in [S052](#s052), not permission to reinstall AD.

**Set up the session and record identity:**

~~~powershell
Import-Module ActiveDirectory -ErrorAction Stop
Import-Module GroupPolicy -ErrorAction Stop
$ADServer = $env:COMPUTERNAME
$ThisDC = Get-ADDomainController -Identity $ADServer -Server $ADServer -ErrorAction Stop
$Domain = Get-ADDomain -Server $ADServer -ErrorAction Stop
$Forest = Get-ADForest -Server $ADServer -ErrorAction Stop
$DCBackup = Join-Path $env:USERPROFILE 'Documents\CP-DC'
New-Item -ItemType Directory -Path $DCBackup -Force | Out-Null
$ThisDC | Select-Object HostName, Domain, Forest, Site, IsReadOnly, ComputerObjectDN
$Domain | Select-Object DNSRoot, DistinguishedName, DomainSID, PDCEmulator, DomainMode
$DCBackup
~~~

Keep the notes folder inside this approved admin profile; do not share its exports with ordinary users. This folder stores configuration evidence, **not** an AD system-state backup. A missing AD/GroupPolicy module means use existing RSAT or resolve the installation issue; do not interpret it as “no policies.”

**RODC branch:** if `IsReadOnly` is `True`, local inspection still works, but directory changes must be made through the README-authorized **writable** DC/management path. Stop before `Set-AD*`, `Disable-ADAccount`, or group-membership edits on this host. Do not promote the RODC, change its password-replication policy, or change DSRM credentials as a substitute. If no writable path is authorized, record these directory edits as blocked and continue applicable local checks.

**Verify:** the recorded host and domain match the README. Do not change the hostname, domain, IP address, functional level, or DC role merely because it differs from an example.

<a id="dc002"></a>
### DC002 — Point the DC's DNS client at the correct internal DNS

A DC's network adapter must use DNS servers that can resolve its AD domain. Public resolvers belong in an approved DNS **forwarder** configuration, not as an “alternate DNS” on the DC's adapter. See [Microsoft DNS client guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings).

**Inspect:**

~~~powershell
Get-NetIPConfiguration
Get-DnsClientServerAddress | Format-Table InterfaceIndex, InterfaceAlias, AddressFamily, ServerAddresses -AutoSize
Resolve-DnsName -Name ("_ldap._tcp.dc._msdcs." + $Domain.DNSRoot) -Type SRV
Resolve-DnsName -Name $ThisDC.HostName
~~~

Expected: the active domain adapter uses the README's internal DNS addresses; SRV results name the real domain controllers, and the DC name resolves to its intended address. An isolated single-DC image may use itself. A multi-DC site may prefer a partner DNS server. **Do not invent a second server, gateway, subnet mask, or public resolver.** Keep working IPv6 DNS and addressing intact.

**Change — GUI, only if the adapter's DNS is wrong:**

1. Press **Win+R → `ncpa.cpl` → Enter**. Find the adapter whose address matches the README.
2. Right-click it → **Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.
3. Record the entire original dialog. Leave the IP address, subnet mask, and gateway alone.
4. Under DNS, enter the approved internal **Preferred** and, if one exists, **Alternate** address. Click **OK → Close**. Review IPv6 separately if the image uses it; do not disable IPv6.
5. Clear cached answers and repeat the two `Resolve-DnsName` checks:

~~~powershell
Clear-DnsClientCache
dcdiag /test:dns /q
~~~

**Verify:** internal host and SRV lookups work, the test has no unexplained DNS failures, and an approved client's domain logon still works. External lookup is only a test if the README requires it. If client DNS is correct but external names fail, inspect [S085 forwarders](#s085), not the adapter's DNS list.

**Undo:** reopen that same adapter dialog and restore only the original DNS entries you changed. Do not reset the network stack or switch a statically addressed DC to DHCP.

<a id="dc003"></a>
### DC003 — Identify the FSMO owners without moving roles

**Inspect:**

~~~powershell
netdom query fsmo
$Domain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
$Forest | Select-Object RootDomain, SchemaMaster, DomainNamingMaster
$ForestRoot = Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain
$ForestRoot | Select-Object DNSRoot, PDCEmulator
~~~

There are five operations-master roles. It is normal for a lab's only DC to own all five; it is also normal for a larger forest to distribute them. `DomainRole 5` alone is not the time-server decision: compare the actual **forest-root PDC emulator** in this output with this host.

**Do:** record the owners and use them in [DC005](#dc005). If an owner name fails to resolve, investigate DNS and health first. Do not transfer/seize roles, remove a domain controller, or clean AD metadata as a generic scoring fix. These are separate recovery operations, not account hardening.

**Verify:** known owners resolve and match the scenario. A connectivity error is not proof that the role owner should be replaced. [Microsoft's FSMO reference](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) explains each role.

<a id="dc004"></a>
### DC004 — Check SYSVOL and NETLOGON before policy changes

**Inspect:**

~~~powershell
Get-SmbShare -Name SYSVOL, NETLOGON
Get-Service DFSR, Netlogon
dcdiag /test:sysvolcheck /test:advertising /q
~~~

Expected: both shares exist, the services support this DC's configuration, and the checks report no unexplained failures. On a normal modern DC, SYSVOL uses DFS Replication. If an old image uses FRS, identify its existing design before deciding the missing DFSR activity is a fault; do not migrate SYSVOL during the round.

**Client check:** from a designated domain client's **Win+R**, open `\\YOUR-DOMAIN-DNS-NAME\SYSVOL`, then `\\YOUR-DOMAIN-DNS-NAME\NETLOGON`, substituting `$Domain.DNSRoot` from DC001. The folders should open with an approved domain account. Use a domain path, not a mapped drive that may hide cached access.

**If it fails:** check [DC002 DNS](#dc002), [DC005 time](#dc005), and [S052 events/replication](#s052). Record the error before any change. Do not manually create replacement shares, delete SYSVOL, copy another DC's policy folder over it, or run an authoritative DFSR restore from a checklist.

**Verify:** repeat the share and client checks after relevant repairs. A share being listed on the server alone does not prove clients can read it. [Microsoft `dcdiag` reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag).

<a id="dc005"></a>
### DC005 — Use the correct forest-root time hierarchy

**Inspect:**

~~~powershell
$ForestRoot = Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain
$ForestRoot | Select-Object DNSRoot, PDCEmulator
$ThisDC | Select-Object HostName
w32tm /query /source
w32tm /query /status
w32tm /query /configuration
Get-Service W32Time
~~~

Record the **source**, effective **Type** (`NT5DS` or an approved manual configuration), and **Last Successful Sync Time**. `Local CMOS Clock`/free-running time on a DC that should use a reachable source deserves investigation. A virtualization time provider can be intentional; compare the configured design before changing it.

| This host | Normal decision |
|---|---|
| The **PDC emulator in the forest-root domain** | Use the approved authoritative upstream time source/design. Do not configure it to follow itself through the domain hierarchy. |
| Another DC, including a **child-domain PDC** | Normally use the AD domain hierarchy (`NT5DS`). Do not point every DC at a public NTP pool. |

This distinction comes from [Microsoft's time hierarchy](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/how-the-windows-time-service-works) and [time command reference](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

**Before changing:** save the current source/configuration, and check `w32tm /query /configuration` for values marked **Policy**. If policy owns them, edit the actual GPO through [S026](#s026); a local command will not fix the source permanently.

~~~powershell
$TimeStamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$TimeConfigBackup = Join-Path $DCBackup ("time-before-$TimeStamp.txt")
$TimeSourceBackup = Join-Path $DCBackup ("time-source-before-$TimeStamp.txt")
w32tm /query /configuration | Out-File $TimeConfigBackup
w32tm /query /source | Out-File $TimeSourceBackup
$TimeConfigBackup
$TimeSourceBackup
~~~

**Change A — this is not the forest-root PDC, hierarchy is intended, and no GPO owns the setting:**

~~~powershell
w32tm /config /syncfromflags:domhier /update
Restart-Service W32Time
w32tm /resync /rediscover
~~~

**Change B — only on the confirmed forest-root PDC, with a README-approved upstream and no owning GPO:**

~~~powershell
$ApprovedNtp = Read-Host 'Approved upstream NTP DNS name or IP (one server, no spaces)'
if ([string]::IsNullOrWhiteSpace($ApprovedNtp) -or $ApprovedNtp -match '\s') {
    throw 'Enter one approved upstream, not an example or a list.'
}
w32tm /config /manualpeerlist:"$ApprovedNtp,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service W32Time
w32tm /resync /rediscover
~~~

If the README specifies several peers or a different approved architecture, keep that configuration rather than replacing it with this one-peer example.

**Verify:** repeat `/source`, `/status`, and `/configuration`; expect the intended source and a recent successful synchronization. “No time data was available” is a failure: check source resolution, upstream service, and permitted UDP 123. Do not manually jump the clock to make the output look current.

**Undo:** restore the previously recorded source/type and reliability setting in the owning GPO or with `w32tm /config`, then re-query. Do not import another DC's time configuration. [S053](#s053) is the later recheck of this same work.

## Domain accounts and administrator access

<a id="s011"></a>
### S011 — Inventory real domain users, including other OUs

On a DC, use **Active Directory Users and Computers** (`dsa.msc`) or the AD cmdlets below. `lusrmgr.msc`, `Get-LocalUser`, and `net user` without `/domain` are not the domain-account workflow.

**Inspect:**

~~~powershell
$DomainUsers = Get-ADUser -Filter * -Server $ADServer -Properties Enabled, PasswordNeverExpires, PasswordNotRequired, LastLogonDate, DistinguishedName
$DomainUsers | Sort-Object SamAccountName |
    Select-Object SamAccountName, Enabled, PasswordNeverExpires, PasswordNotRequired, LastLogonDate, DistinguishedName |
    Format-Table -AutoSize
$DomainUsers | Export-Clixml (Join-Path $DCBackup ('users-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml'))
whoami /user
~~~

**Do:** compare every human account with the README's approved users/admins. In ADUC, expand the domain and each relevant OU, not just **Users**. Use **Find** at the domain root if you cannot locate a returned account. Record which users must remain enabled and which credentials must not be changed.

Keep the built-in domain Administrator (SID ending **-500**) available unless the scenario explicitly requires otherwise; names can be changed. Preserve `krbtgt`, DC/computer objects, approved service identities, managed service accounts, and your working approved administrator. An old/blank `LastLogonDate` is a clue, not proof of an unauthorized user; the underlying replicated logon timestamp can lag.

**Verify:** you have a specific authorized/unauthorized decision for each human user and a separate service-account list. Continue to [S012](#s012), not a bulk “delete all users except this list” command. [Microsoft `Get-ADUser`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser?view=windowsserver2022-ps).

<a id="s012"></a>
### S012 — Disable one confirmed unauthorized domain user

**Inspect first:**

~~~powershell
$UserName = Read-Host 'Exact sAMAccountName of the confirmed unauthorized human user'
$TargetUser = Get-ADUser -Identity $UserName -Server $ADServer -Properties Enabled, MemberOf, ServicePrincipalNames -ErrorAction Stop
$TargetUser | Format-List Name, SamAccountName, SID, DistinguishedName, Enabled, MemberOf, ServicePrincipalNames
~~~

Confirm the object is the user you intend. **Stop** if it is your current account, the only working approved admin, SID `-500`, `krbtgt`/an RODC krbtgt account, or a required service identity. Preserve required evidence first.

**Change — easiest GUI:** `dsa.msc` → locate that exact user → right-click → **Disable Account**. A disabled account shows a down-arrow overlay. Do not delete it just because its name looks unusual.

**PowerShell alternative — after the inspection above:**

~~~powershell
Disable-ADAccount -Identity $TargetUser -Server $ADServer -Confirm
Get-ADUser -Identity $TargetUser -Server $ADServer -Properties Enabled |
    Select-Object SamAccountName, Enabled
~~~

Expected: `Enabled` is **False**. Disabling an account does not instantly terminate every existing session or cached ticket; test a **new** logon and review any existing unauthorized session through the relevant service tools.

If the README specifically requires **deletion**, complete evidence preservation and dependency checks first, then use ADUC **Delete** on that one confirmed object. Disabling may not satisfy a deletion-specific scoring requirement. Do not delete as the first reversible step; directory-object restoration is not a dependable four-hour undo.

**Undo a mistaken disable:** if the account was originally enabled, ADUC → **Enable Account**, or `Enable-ADAccount -Identity $TargetUser -Server $ADServer`. Do not re-enable unrelated disabled accounts. [Microsoft `Disable-ADAccount`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/disable-adaccount?view=windowsserver2022-ps).

<a id="s013"></a>
### S013 — Review Domain, Enterprise, and Schema Admins by SID

Names can be renamed/localized. The domain SID plus **512** identifies Domain Admins. Enterprise Admins (**519**) and Schema Admins (**518**) belong to the **forest-root domain**, not every child domain.

**Inspect:**

~~~powershell
$DomainAdmins = Get-ADGroup -Identity ($Domain.DomainSID.Value + '-512') -Server $ADServer
$ForestRoot = Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain
$EnterpriseAdmins = Get-ADGroup -Identity ($ForestRoot.DomainSID.Value + '-519') -Server $Forest.RootDomain
$SchemaAdmins = Get-ADGroup -Identity ($ForestRoot.DomainSID.Value + '-518') -Server $Forest.RootDomain
foreach ($Group in @($DomainAdmins, $EnterpriseAdmins, $SchemaAdmins)) {
    $GroupServer = $ADServer
    if ($Group.SID.Value -ne $DomainAdmins.SID.Value) { $GroupServer = $Forest.RootDomain }
    $Group | Select-Object Name, SID, DistinguishedName
    Get-ADGroupMember -Identity $Group -Server $GroupServer |
        Select-Object Name, SamAccountName, ObjectClass, DistinguishedName
    Get-ADGroupMember -Identity $Group -Server $GroupServer -Recursive |
        Select-Object Name, SamAccountName, ObjectClass, DistinguishedName
}
~~~

The first membership list shows **direct members**. The recursive list shows effective leaf members through nested groups; it does not tell you which containing group needs editing. Check the **Members** tab of each nested group until you find the exact direct membership path. A permission/network error reading another domain is not an empty group.

**Change — GUI:** ADUC → connect to the correct domain if needed → group **Properties → Members** → select the unauthorized direct user or group → **Remove → Apply**. If an approved team group contains one unauthorized user, remove the user from that group rather than removing the whole team group from its legitimate role. If a whole group is unauthorized, remove that exact group membership. Retain the required approved administration path.

**PowerShell alternative — resolve the exact direct objects first:**

~~~powershell
$GroupServer = Read-Host 'DNS name of the domain containing the group'
$GroupDN = Read-Host 'Exact group DistinguishedName from the inspection'
$MemberDN = Read-Host 'Exact direct member DistinguishedName from the inspection'
$ChosenGroup = Get-ADGroup -Identity $GroupDN -Server $GroupServer -ErrorAction Stop
$DirectMembers = @(Get-ADGroupMember -Identity $ChosenGroup -Server $GroupServer -ErrorAction Stop)
$ChosenMembers = @($DirectMembers | Where-Object { $_.DistinguishedName -eq $MemberDN })
if ($ChosenMembers.Count -ne 1) {
    throw 'This is not a direct member. Find the containing group first.'
}
Remove-ADGroupMember -Identity $ChosenGroup -Members $ChosenMembers[0] -Server $GroupServer -Confirm
~~~

**Verify:** repeat both direct and recursive membership checks. Check other privileged groups too; removing one path does not remove all effective admin access. Use a fresh approved admin login before closing your original console.

**Undo:** restore only the specific recorded direct membership in the group's **Members** tab. [Microsoft AD security-group SIDs and purposes](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups).

<a id="s014"></a>
### S014 — Review other privileged AD groups

**Inspect these groups with the same direct/nested method as S013:**

| Group | Stable SID or lookup | What to check |
|---|---|---|
| Builtin Administrators | `S-1-5-32-544` | Approved domain administration paths only; examine nested groups. |
| Account Operators | `S-1-5-32-548` | No ordinary users without an explicit account-management duty. |
| Server Operators | `S-1-5-32-549` | Only approved server operators. |
| Print Operators | `S-1-5-32-550` | Only required print operators; a DC does not need casual printer users here. |
| Backup Operators | `S-1-5-32-551` | Approved backup identities only; this right can bypass ordinary file access. |
| Group Policy Creator Owners | Domain SID + `-520` | Only users permitted to create GPOs. |
| DnsAdmins, if present | Locate the actual group in ADUC and inspect its SID/DN | Only authorized DNS administrators; do not invent a fixed RID for this group. |

**Copy/paste inspection of the fixed-SID groups:**

~~~powershell
$ReviewGroupSids = @('S-1-5-32-544', 'S-1-5-32-548', 'S-1-5-32-549', 'S-1-5-32-550', 'S-1-5-32-551', ($Domain.DomainSID.Value + '-520'))
foreach ($GroupSid in $ReviewGroupSids) {
    $Group = Get-ADGroup -Identity $GroupSid -Server $ADServer -ErrorAction Stop
    $Group | Select-Object Name, SID, DistinguishedName
    Get-ADGroupMember -Identity $Group -Server $ADServer |
        Select-Object Name, SamAccountName, ObjectClass, DistinguishedName
    Get-ADGroupMember -Identity $Group -Server $ADServer -Recursive |
        Select-Object Name, SamAccountName, ObjectClass, DistinguishedName
}
~~~

**Change:** use the exact-member removal procedure in [S013](#s013). Empty operator groups may be correct, but do not empty every group as a universal baseline. Keep default required nesting such as authorized Domain Admins in Builtin Administrators. Do not change a group type/scope to “fix” its membership.

**Verify/undo:** repeat direct and recursive lists; reverse only the membership you changed if a required function breaks. Also inspect the GPO that might be re-adding members in [S026](#s026). [Microsoft group reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups).

<a id="s015"></a>
### S015 — Correct ordinary-user flags without breaking service identities

**Inspect:**

~~~powershell
Get-ADUser -Filter * -Server $ADServer -Properties PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption, TrustedForDelegation, ServicePrincipalNames |
    Where-Object { $_.PasswordNeverExpires -or $_.PasswordNotRequired -or $_.DoesNotRequirePreAuth -or $_.AllowReversiblePasswordEncryption -or $_.TrustedForDelegation -or $_.ServicePrincipalNames.Count -gt 0 } |
    Select-Object SamAccountName, PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption, TrustedForDelegation, ServicePrincipalNames
Get-ADServiceAccount -Filter * -Server $ADServer |
    Select-Object Name, SamAccountName, DistinguishedName
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State, PathName
~~~

Compare service logon names with the user list. Also check **Task Scheduler → task Properties → General** and, if IIS is installed, application-pool identities. An account can be required even without a service principal name.

**Change — one confirmed ordinary human user:** ADUC → user **Properties → Account**. Unless the README says otherwise, clear **Password never expires**, clear **Do not require Kerberos preauthentication**, and clear **Store password using reversible encryption** where shown. Do not set “User must change password at next logon” on every account.

**PowerShell alternative for the same confirmed ordinary user:**

~~~powershell
$HumanName = Read-Host 'Exact approved ordinary human sAMAccountName (not a service/admin-protected account)'
$Human = Get-ADUser -Identity $HumanName -Server $ADServer -Properties PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption -ErrorAction Stop
$Human | Format-List SamAccountName, SID, DistinguishedName, PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption
~~~

Record the four original flags. After confirming this is the intended human account:

~~~powershell
Set-ADUser -Identity $Human -Server $ADServer -PasswordNeverExpires $false -PasswordNotRequired $false
Set-ADAccountControl -Identity $Human -Server $ADServer -DoesNotRequirePreAuth $false -AllowReversiblePasswordEncryption $false
Get-ADUser -Identity $Human -Server $ADServer -Properties PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption |
    Select-Object SamAccountName, PasswordNeverExpires, PasswordNotRequired, DoesNotRequirePreAuth, AllowReversiblePasswordEncryption
~~~

Expected: these four flags are **False** unless the README has an explicit exception. Changing a flag does not retroactively replace a weak password; use [S020](#s020) if a reset is required.

**Keep these identities separate:**

- **Ordinary service user:** investigate the dependent service/task before expiring or resetting its password. Update all authorized dependencies together if a change is required.
- **gMSA/sMSA:** Windows manages the password. Do not manually reset it or turn it into an ordinary user.
- **`krbtgt` and RODC krbtgt accounts:** preserve them; ticket-key rotation needs a planned AD recovery procedure.
- **DC computer accounts:** normal delegation and trust settings differ from human accounts. Do not clear delegation across every AD object.
- **DSRM password:** this is the DC's recovery-mode Administrator credential, distinct from the domain Administrator. Do not reset it unless the scenario specifically requires that operation.

**Undo:** restore only the original flag on that exact user if a legitimate dependency was identified. For suspected delegation abuse, document the exact user/computer, SPNs, allowed delegation targets, and README role; do not run a forest-wide “clear delegation” command. [Microsoft `Set-ADAccountControl`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountcontrol?view=windowsserver2025-ps).

## Domain policy: edit the policy that actually applies

Complete [S026](#s026) first to find the winning GPO and back it up. **Default domain password/lockout policy applies to domain accounts; local policy on a DC is not a substitute.** Fine-grained password policies can override that default for individual users/groups.

<a id="s017"></a>
### S017 — Set the default domain password policy

**Inspect:**

~~~powershell
Get-ADDefaultDomainPasswordPolicy -Identity $Domain.DNSRoot -Server $ADServer |
    Format-List MinPasswordLength, PasswordHistoryCount, MaxPasswordAge, MinPasswordAge, ComplexityEnabled, ReversibleEncryptionEnabled, LockoutThreshold, LockoutDuration, LockoutObservationWindow
~~~

**Value rule:** use exact README requirements. If none are given, the following is a **worked practice example**, not a Microsoft universal default or a known scoring key. Keep an existing stronger compatible policy instead of weakening it to match the table. Password aging in this example is a competition/practice choice, not a claim that forced periodic changes are appropriate for every real organization.

| Password Policy setting | Worked value | Meaning |
|---|---:|---|
| Enforce password history | **24 passwords remembered** | Prevent immediate reuse of recent passwords. |
| Maximum password age | **90 days** | Example expiration interval; preserve protected/service-account requirements. |
| Minimum password age | **1 day** | Avoid cycling through password history immediately. |
| Minimum password length | **14 characters** | Compatible with the traditional policy UI on these versions. |
| Password must meet complexity requirements | **Enabled** | Windows' complexity rules apply; do not use a shared example password. |
| Store passwords using reversible encryption | **Disabled** | Remove this storage mode unless a documented required dependency explicitly needs it. |

**Change — exact GUI path:**

1. **Win+R → `gpmc.msc`**. Expand **Forest → Domains → your domain**.
2. Find the existing **domain-root-linked GPO** that controls account policy using [S026](#s026); normally this is **Default Domain Policy**, but inspect actual scope and precedence. Back it up before editing.
3. Right-click that GPO → **Edit → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy**.
4. Open each setting → check **Define this policy setting** if available → enter the required value → **Apply → OK**. Record the old value first.
5. Do not try to give an OU a separate domain-password policy through an OU-linked account-policy GPO; use the existing authorized FGPP in [S018](#s018).
6. Run the refresh below and repeat the inspection. Allow normal AD replication to the authenticating DC; an immediate unchanged value is a reason to check the winning policy, not to create several competing GPOs.

~~~powershell
gpupdate /target:computer /force
Get-ADDefaultDomainPasswordPolicy -Identity $Domain.DNSRoot -Server $ADServer |
    Format-List MinPasswordLength, PasswordHistoryCount, MaxPasswordAge, MinPasswordAge, ComplexityEnabled, ReversibleEncryptionEnabled
~~~

**Verify:** the effective values match the README; then check an approved ordinary user's **resultant** policy in [S018](#s018). Existing passwords are not all rechecked just because a length/complexity setting changed. An administrator password reset is not a reliable test of the user's password-history/change path.

**Undo:** restore only the changed settings in the same source GPO and refresh. Do not overwrite the whole domain policy with a downloaded template. [Microsoft password-policy scope](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy).

<a id="s018"></a>
### S018 — Check fine-grained policies and the actual policy for a user

Fine-grained password policies (PSOs) apply to users and **global security groups**, not directly to OUs. A direct user assignment takes precedence over group assignments; among competing policies at the same level, the **lowest precedence number wins**. The resultant-policy command resolves this for you. [Microsoft FGPP guide](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/fine-grained-password-policies), [resultant-policy precedence](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduserresultantpasswordpolicy?view=windowsserver2022-ps).

**Inspect all existing PSOs and then one approved user's effective policy:**

~~~powershell
Get-ADFineGrainedPasswordPolicy -Filter * -Server $ADServer |
    Format-List Name, Precedence, AppliesTo, MinPasswordLength, PasswordHistoryCount, MaxPasswordAge, MinPasswordAge, ComplexityEnabled, ReversibleEncryptionEnabled, LockoutThreshold, LockoutDuration, LockoutObservationWindow
$PolicyUserName = Read-Host 'Exact sAMAccountName of an approved ordinary user to verify'
$PolicyUser = Get-ADUser -Identity $PolicyUserName -Server $ADServer -ErrorAction Stop
$ResultantPSO = Get-ADUserResultantPasswordPolicy -Identity $PolicyUser -Server $ADServer -ErrorAction Stop
if ($null -eq $ResultantPSO) {
    'No fine-grained policy applies: the default DOMAIN password/lockout policy is effective.'
    Get-ADDefaultDomainPasswordPolicy -Identity $Domain.DNSRoot -Server $ADServer | Format-List *
} else {
    $ResultantPSO | Format-List Name, Precedence, AppliesTo, MinPasswordLength, PasswordHistoryCount, MaxPasswordAge, MinPasswordAge, ComplexityEnabled, ReversibleEncryptionEnabled, LockoutThreshold, LockoutDuration, LockoutObservationWindow
}
~~~

No PSO returned after a **successful** query means use the default domain policy; it does not mean the user has no password policy. Check an approved privileged user too if the scenario gives admins a different policy.

**Change — existing policy only:** **Win+R → `dsac.exe` → select the correct domain → System → Password Settings Container**. Open the exact PSO, record its name, precedence, settings, and **Directly Applies To** members. Correct only the confirmed wrong values or unintended assignment. Use the [S017](#s017) and [S019](#s019) tables where the README calls for those settings.

Do not delete every PSO or create a new policy for all users just to make the output uniform. A deliberately stricter administrator PSO may be correct. A PSO is an **AD object**, so a GPO backup does not back it up. Record its settings and assignments separately before editing:

~~~powershell
Get-ADFineGrainedPasswordPolicy -Filter * -Server $ADServer |
    Export-Clixml (Join-Path $DCBackup ('password-policies-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml'))
~~~

**Verify:** repeat the resultant-policy block for an affected user. It must identify the intended policy and values, not merely show that a PSO exists.

**Undo:** restore that PSO's recorded values/assignment in ADAC. The XML is a configuration record, not a one-command directory restore. Do not change unrelated memberships to force a policy to win.

<a id="s019"></a>
### S019 — Set the domain account-lockout values

**Inspect:** use [S017](#s017) for the default and [S018](#s018) for the user-specific result. Lockout belongs in the same approved domain account-policy GPO/PSO as the password settings.

| Account Lockout Policy setting | Worked practice value when README is silent |
|---|---:|
| Account lockout threshold | **10 invalid logon attempts** |
| Account lockout duration | **15 minutes** |
| Reset account lockout counter after | **15 minutes** |

Preserve an existing suitable policy unless the README or a confirmed weakness requires a change. “Smaller threshold” is not automatically better: accidental lockouts can break required services. The observation/reset window must not exceed the duration when duration is nonzero. Duration **0** requires an administrator to unlock; it is not “disabled.” [Microsoft threshold guidance](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-threshold), [duration constraints](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-duration).

**Change — GUI:** GPMC → edit the owning **domain-root account-policy GPO** → **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy**. Set threshold first; Windows may offer related duration/reset values. Enter all three intended values and click **Apply**. For a user governed by an existing PSO, change its corresponding values in ADAC instead.

**Verify:** refresh computer policy and repeat the effective-policy query. Use a normal successful sign-in with an approved user. Do **not** intentionally lock out the active administrator or a service account to test this. If the README/practice exercise specifically calls for a lockout test, use its designated ordinary test account and keep the original admin console open.

**If an approved user is accidentally locked:** ADUC → user **Properties → Account → Unlock account** (if shown), or after verifying identity:

~~~powershell
$LockedName = Read-Host 'Exact approved sAMAccountName to inspect for accidental lockout'
Get-ADUser -Identity $LockedName -Server $ADServer -Properties LockedOut |
    Select-Object SamAccountName, LockedOut
~~~

Only if that exact lockout is accidental and release is authorized:

~~~powershell
Unlock-ADAccount -Identity $LockedName -Server $ADServer -Confirm
~~~

**Undo:** restore the three previous values in the owning GPO/PSO. Unlock only the affected authorized account; do not disable lockout domain-wide to cure one bad stored password.

<a id="s020"></a>
### S020 — Reset only the passwords the scenario allows

**Before doing anything:** read protected-password exceptions, identify ordinary humans versus services from [S015](#s015), and retain a working approved admin. Use a unique compliant password for each required reset; never use a password printed in a public guide. If the README supplies a required credential, follow that instruction.

**GUI:** ADUC → locate the exact user → right-click **Reset Password** → type/confirm the new password. Choose **User must change password at next logon** only when required; that choice can prevent an unattended service or some remote-login paths from working. Do not reset service, gMSA, computer, `krbtgt`, or DSRM credentials through a bulk human-user reset.

**PowerShell alternative, one user:**

~~~powershell
$ResetName = Read-Host 'Exact sAMAccountName whose password the README allows you to reset'
$ResetUser = Get-ADUser -Identity $ResetName -Server $ADServer -Properties PasswordLastSet, ServicePrincipalNames -ErrorAction Stop
$ResetUser | Format-List SamAccountName, SID, DistinguishedName, PasswordLastSet, ServicePrincipalNames
~~~

After confirming the displayed identity and exceptions:

~~~powershell
$NewUserPassword = Read-Host 'New unique compliant password' -AsSecureString
Set-ADAccountPassword -Identity $ResetUser -Server $ADServer -Reset -NewPassword $NewUserPassword -Confirm
Remove-Variable NewUserPassword
Get-ADUser -Identity $ResetUser -Server $ADServer -Properties PasswordLastSet |
    Select-Object SamAccountName, PasswordLastSet
~~~

**Verify:** use a fresh approved client login and test the required resource. `PasswordLastSet` changing alone does not prove a working login. If the task is specifically to verify password **history/minimum age**, use an authorized user's actual password-change flow; an administrator's reset has different behavior.

**Recovery:** a password reset has no “read old password back” undo. A further authorized reset and updates to any dependent stored credentials may be necessary. Preserve encrypted-data/recovery requirements in the README. Never record passwords in the shared checklist or score log. [Microsoft `Set-ADAccountPassword`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountpassword?view=windowsserver2022-ps).

## DC Group Policy, rights, and auditing

<a id="s023"></a>
### S023 — Configure useful DC audit subcategories

**Inspect:**

~~~powershell
auditpol /get /category:*
$AuditBackup = Join-Path $DCBackup ('audit-before-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.csv')
auditpol /backup /file:"$AuditBackup"
$AuditBackup
~~~

Use [S026](#s026) to identify the GPO that actually applies to this DC's computer account. It is often linked to **Domain Controllers**, but inspect the computer's actual OU and resultant policy. Edit **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**.

For each selected subcategory, open it → check **Configure the following audit events** → select the indicated boxes → **Apply**. The table is a worked starting point; use the README and preserve compatible existing auditing.

| Category → Subcategory | Worked setting |
|---|---|
| Account Logon → Audit Credential Validation | Success and Failure |
| Account Logon → Audit Kerberos Authentication Service | Success and Failure |
| Account Logon → Audit Kerberos Service Ticket Operations | Success and Failure |
| Account Management → Audit User Account Management | Success and Failure |
| Account Management → Audit Security Group Management | Success |
| Account Management → Audit Computer Account Management | Success |
| Logon/Logoff → Audit Logon | Success and Failure |
| Logon/Logoff → Audit Special Logon | Success |
| Logon/Logoff → Audit Account Lockout | Failure; this subcategory has no Success events |
| Policy Change → Audit Audit Policy Change | Success |
| DS Access → Audit Directory Service Changes | Success; object SACLs determine which changes generate events |

In the **same GPO → Local Policies → Security Options**, set **Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings** to **Enabled**. Do not configure a second conflicting legacy audit-category policy or turn on every possible object-access event just to fill the logs.

**Verify:**

~~~powershell
gpupdate /target:computer /force
auditpol /get /category:*
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625,4719,4720,4725,4728,4732,4756,4768,4769,4771,4776,5136; StartTime=(Get-Date).AddHours(-4)} -MaxEvents 40 |
    Select-Object TimeCreated, Id, Message
~~~

Use an ordinary authorized fresh **client** login or a legitimate change already required by the README as the event source. On the authenticating DC, Kerberos activity can produce **4768/4769** (ticket requests) or **4771** (preauthentication failure); NTLM credential validation uses **4776**. A client's interactive **4624/4625** is recorded on that client, while a direct approved logon/network session on the DC can produce those events on the DC. Do not grant an ordinary user interactive DC access just to test logging. **4719** records audit-policy changes. Directory-change **5136** needs an applicable object SACL; no 5136 is not proof the policy failed. “No events found” is not proof auditing is disabled—check the authenticating host, effective subcategory, and whether that activity occurred.

**Undo:** restore only the changed subcategory/override setting in the source GPO. The CSV is a record of the old effective audit state; do not import it as a lasting fix while a different domain GPO still applies. Use shared [S074](windows-server.md#s074) to size/retain logs; never clear evidence. [Microsoft advanced audit policy and event mapping](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration), [account-lockout audit events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-account-lockout), [5136 prerequisites](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5136).

<a id="s024"></a>
### S024 — Remove inappropriate user rights without blocking AD

A **user right** is different from group membership. A malicious ordinary user may retain a powerful right after removal from an admin group. Conversely, a broad **Deny** entry can prevent administrators, services, or all domain clients from signing in.

**Inspect the effective assignments:**

~~~powershell
$RightsBefore = Join-Path $DCBackup ('rights-before-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.inf')
secedit /export /mergedpolicy /cfg "$RightsBefore" /areas USER_RIGHTS
Select-String -Path $RightsBefore -Pattern '^Se.*='
$RightsBefore
~~~

In GPMC, edit the owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → User Rights Assignment**. Open each relevant right and record the **entire existing list** before editing. SID entries in the export are not automatically suspicious; resolve the account/group in ADUC.

| Right | What to do |
|---|---|
| **Act as part of the operating system** (`SeTcbPrivilege`) | Normally no explicit user/group assignment. Do not add Administrators; Local System already has what it needs. Remove confirmed planted human accounts. |
| **Create a token object** (`SeCreateTokenPrivilege`) | Normally no explicit human/group grant. Preserve the operating system's Local System behavior; do not grant Administrators “for safety.” |
| **Debug programs** | Remove unauthorized ordinary users; retain the approved administrator baseline. |
| **Back up files and directories / Restore files and directories / Load and unload device drivers / Take ownership of files or other objects** | Review every principal against the README's approved administrators/operators and role needs. Do not replace all four lists with an assumed identical list. |
| **Log on as a service / Log on as a batch job** | Keep the exact identities required by approved services/tasks. Never grant Domain Users or Everyone just to make one service work. |
| **Access this computer from the network** | Preserve required AD-client/DC access. Restricting this DC right to Administrators can break ordinary authentication, SYSVOL, and other domain functions. |
| **Allow log on locally / Allow log on through Remote Desktop Services** | Retain the required approved admin paths and only the README-authorized interactive users. |
| **Deny log on locally / Deny log on through Remote Desktop Services / Deny access to this computer from the network** | Check all nested memberships first. A deny entry overrides an allow; do not add Everyone, Authenticated Users, Domain Users, or another broad group to a deny list as a generic fix. |
| **Deny log on as a service / Deny log on as a batch job** | Check approved service/task identities and their groups. These denies can override their required service/batch allow rights. |

**Change:** select only the confirmed unauthorized principal → **Remove → Apply**. When defining an assignment, include all remaining legitimate principals: a GPO assignment is a complete list, not an “append this one item” operation. Check **Enable computer and user accounts to be trusted for delegation** as well; ordinary users should not receive it without a specific approved role.

**Verify:** run `gpupdate /target:computer /force`, export again to a **different** file, and compare the changed right:

~~~powershell
$RightsAfter = Join-Path $DCBackup ('rights-after-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.inf')
secedit /export /mergedpolicy /cfg "$RightsAfter" /areas USER_RIGHTS
Select-String -Path $RightsAfter -Pattern '^Se.*='
~~~

Then test a fresh approved admin login, ordinary domain-client access, and the affected service/task. Existing access tokens do not immediately reflect all changed rights.

**Undo:** restore that one right's original complete membership in the same GPO. Do not import a standalone workstation security template onto a DC. [Microsoft Act as OS guidance](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system), [token-object right](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/create-a-token-object), [deny network logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/deny-access-to-this-computer-from-the-network).

<a id="s025"></a>
### S025 — Set DC security options in the actual source GPO

**Inspect:** use [S026](#s026) and open the owning GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. Record each original value. A local greyed-out field or a setting that returns after refresh means inspect the source GPO; do not keep forcing local registry values.

These are worked choices when consistent with the README and required services. Leave an already stronger compatible setting intact.

| Exact option | Worked setting / condition |
|---|---|
| **Accounts: Guest account status** | **Disabled**, unless the README explicitly requires that built-in account. This DC account setting must come from a **domain-root-linked GPO**, not only a DC-OU link. Also verify the domain Guest object (domain SID + `-501`) is disabled in ADUC. |
| **Interactive logon: Do not require CTRL+ALT+DEL** | **Disabled**. The double negative means secure attention is required. |
| **Interactive logon: Don't display last signed-in** (older UI: **Do not display last user name**) | **Enabled** if the scenario calls for hiding the previous identity. |
| **Interactive logon: Machine inactivity limit** | Worked example **900 seconds**; use the README's interval. Record the required restart, then test the actual idle session and password protection using shared [S078](windows-server.md#s078). |
| **Network access: Let Everyone permissions apply to anonymous users** | **Disabled**. |
| **Network access: Restrict anonymous access to Named Pipes and Shares** | **Enabled**, while preserving documented required pipe/share exceptions; test the actual role. |
| **Network security: Do not store LAN Manager hash value on next password change** | **Enabled**. Existing stored hashes are not removed until the relevant password is changed. |
| **Audit: Force audit policy subcategory settings … to override audit policy category settings** | **Enabled**, coordinated with [S023](#s023). |

For domain Guest status, use the source domain-root GPO just as with domain account policy. The same special scope applies to domain Administrator/Guest renaming and account status; do not assume every Security Option belongs only in the DC OU. [Microsoft's DC policy-application rules](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/group-policy-application-rules-for-domain-controller).

Do not treat local-SAM enumeration settings as proof that the **AD directory** is inaccessible. Domain clients legitimately query parts of AD. Do not harden a DC by blocking all anonymous/LDAP/RPC traffic at once.

Use shared [S021](windows-server.md#s021) for UAC; [S057](windows-server.md#s057) for SMB signing; [S081–S084](#s081) for the compatibility-sensitive domain protocols. Do not blindly apply the standalone/member security template to this DC.

**Verify:** `gpupdate /target:computer /force` → [S026 resultant policy](#s026) → confirm each setting's effective value. Test fresh client logon, SYSVOL, and any service whose authentication changed. Machine inactivity policy requires a restart; after that, check the actual session's lock behavior and supported screen-saver/session configuration through [S078](windows-server.md#s078), rather than counting a registry value as an idle-lock test. [Microsoft inactivity policy activation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).

**Undo:** restore the precise changed option in the owning GPO. Do not disable the entire GPO to reverse one option. [Microsoft security-option reference](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/security-options), [LM hash policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-do-not-store-lan-manager-hash-value-on-next-password-change).

<a id="s026"></a>
### S026 — Find the winning GPO, back it up, and fix only confirmed changes

Use this card **before** other policy edits. A GPO can affect many computers; its display name alone does not prove it is malicious. Do not delete **Default Domain Policy**, **Default Domain Controllers Policy**, an entire OU, or an unknown policy because it contains “legacy,” “test,” or “old.”

**Inspect:**

~~~powershell
$GpoStamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$GpoResult = Join-Path $DCBackup ("gpresult-$GpoStamp.html")
gpresult /scope computer /h "$GpoResult"
Get-GPO -All -Domain $Domain.DNSRoot | Select-Object DisplayName, Id, GpoStatus, ModificationTime
Get-GPInheritance -Target $Domain.DistinguishedName -Domain $Domain.DNSRoot
$ThisDC.ComputerObjectDN
$GpoResult
~~~

Open the HTML report and read **Computer Details → Applied Group Policy Objects** and the setting's **Winning GPO** where reported. To see the authoritative policy path graphically: `gpmc.msc` → **Group Policy Results → Group Policy Results Wizard → this computer** → review **Settings**. Use ADUC **View → Advanced Features → this DC computer → Properties → Object** to identify its actual OU; do not assume it was left in the default OU.

In GPMC, select that OU/domain → **Group Policy Inheritance** to inspect link order, enforced links, and inheritance. Select a candidate GPO → inspect **Scope** (links/security filtering/WMI filter), **Details**, **Settings**, and **Delegation**. A GPO's security filter and user/computer sections matter; a linked GPO does not necessarily apply to this DC.

**Scope gate:** confirm the README authorizes the affected domain/computers before writing to a linked GPO. Permission to edit a GPO does not by itself authorize changing every linked system. If a shared GPO reaches machines outside the permitted scope, record the edit as blocked and use only an already authorized management/policy path. Do not invent a new domain-wide link or delegation to get around that scope.

**Back up the exact GPO before changing it:** select **Group Policy Objects → exact GPO → right-click → Back Up → Browse to the DC notes folder → add a useful description → Back Up**. Or use its GUID from the inspection:

~~~powershell
$GpoGuidText = Read-Host 'Exact GUID of the source GPO (not its display name)'
$ChosenGpo = Get-GPO -Guid $GpoGuidText -Domain $Domain.DNSRoot -ErrorAction Stop
$ChosenGpo | Select-Object DisplayName, Id, GpoStatus
$GpoBackupPath = Join-Path $DCBackup ('GPO-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
New-Item -ItemType Directory -Path $GpoBackupPath -Force | Out-Null
Backup-GPO -Guid $ChosenGpo.Id -Domain $Domain.DNSRoot -Path $GpoBackupPath
Get-GPOReport -Guid $ChosenGpo.Id -Domain $Domain.DNSRoot -ReportType Html -Path (Join-Path $GpoBackupPath 'settings.html')
~~~

**Change:** edit the confirmed wrong setting in that GPO; preserve all unrelated settings and links. For planted preferences, inspect **Computer/User Configuration → Preferences → Control Panel Settings → Local Users and Groups / Scheduled Tasks / Services**, plus **Windows Settings → Registry**, as applicable. A preference that was deleted or made Not Configured can leave its previous change behind; verify and correct the actual local account/task/value too.

If the README explicitly identifies a whole rogue GPO, first save its report/backup and record **every link, target, order, enforcement, and enabled state**. Disabling the **specific unauthorized link** in GPMC is reversible: select that link under the confirmed target → right-click → clear **Link Enabled**. This affects every computer/user covered by that link; inspect its scope first. Do not remove other legitimate links or disable the GPO globally to fix one DC. Use permanent deletion only for a clearly required, fully reviewed task, not as an initial troubleshooting step.

**Verify:**

~~~powershell
gpupdate /target:computer /force
$GpoAfter = Join-Path $DCBackup ('gpresult-after-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.html')
gpresult /scope computer /h "$GpoAfter"
$GpoAfter
~~~

Read the new report, query the actual effective policy, and test a **fresh** domain login and SYSVOL access. `gpupdate` succeeding alone does not prove the intended value won.

**Undo:** put back the exact changed setting or the original **Link Enabled** state at the same target. A full **Restore-GPO** restores all settings in that object and can affect every linked scope; do not use it to reverse one setting while teammates have made other valid edits. Configuration exports and VM snapshots are not a safe generic AD replication rollback plan. [Microsoft GPO processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing), [`Backup-GPO`](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/backup-gpo?view=windowsserver2025-ps), [`Get-GPInheritance`](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/get-gpinheritance?view=windowsserver2025-ps).

## AD DS health and conditional protocol/role checks

<a id="s052"></a>
### S052 — Recheck AD DS, DNS, SYSVOL, and replication health

Run this once before major policy/network changes and again after them. Use [DC004](#dc004) for the share/client test. A healthy score report does not replace a working domain transaction.

**Inspect:**

~~~powershell
Get-Service NTDS, KDC, Netlogon, DFSR, W32Time
Get-SmbShare -Name SYSVOL, NETLOGON
dcdiag /q
dcdiag /test:dns /q
repadmin /replsummary
repadmin /showrepl
~~~

`dcdiag /q` prints problems rather than a full success report. Read every reported failure. On a multi-DC domain, replication output should show successful recent attempts and no unexplained failures. A **single-DC lab has no replication partners**; an empty partner summary alone is normal, not a reason to add another DC.

**When a check fails, inspect the related log:** **Win+R → `eventvwr.msc`** → **Windows Logs → System**, then **Applications and Services Logs → Directory Service**, **DFS Replication**, and **DNS Server** when that role is installed. Use **Filter Current Log → Last 24 hours → Critical/Error/Warning**; open the event and record the time, event ID, failing server/path, and full error.

Read recent Directory Service errors directly if useful:

~~~powershell
Get-WinEvent -FilterHashtable @{LogName='Directory Service'; Level=2,3; StartTime=(Get-Date).AddHours(-4)} -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
~~~

“No events were found” means the time/filter had no matches; it does not prove every AD component is healthy. Older startup errors may no longer be current—compare event times with the failure you just reproduced.

| Finding | First useful action |
|---|---|
| DC/SRV name cannot resolve | Recheck [DC002](#dc002); confirm the required zone/records and DNS service. |
| Authentication errors accompanied by time skew | Recheck [DC005](#dc005); restore the intended source, not an arbitrary clock value. |
| A required service was changed to Disabled | Record its original mode/error and dependencies; undo the specific unauthorized service configuration through shared [S037–S038](windows-server.md#s037). Start it only after the cause is understood. |
| SYSVOL/NETLOGON missing or replication failing | Use the actual Directory Service/DFSR error; check DNS, time, connectivity, and disk space first. Do not fabricate shares or perform a forced authoritative restore. |
| Failure began just after your change | Restore that one setting, refresh policy if relevant, and repeat the failed client transaction. |

Do not use `Test-ComputerSecureChannel -Repair` on a DC: that cmdlet is for domain members and can produce misleading DC results. Do not seize FSMO roles, demote/promote, delete AD metadata, reset machine passwords, or roll back a replicated DC snapshot as a generic fix. [Microsoft `Test-ComputerSecureChannel` scope](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel?view=powershell-5.1), [`dcdiag`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag), [`repadmin /replsummary`](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc835092(v=ws.11)).

**Verify:** repeat only the failed test and the affected domain transaction. If the cause needs an AD recovery operation outside the scenario, keep the exact finding in your notes and move on; repeated invasive repair attempts can destroy otherwise working scoring services.

<a id="s053"></a>
### S053 — Confirm time still works after updates and policy refresh

This is the verification pass for [DC005](#dc005), **not a second time configuration**.

~~~powershell
w32tm /query /source
w32tm /query /status
w32tm /query /configuration
~~~

Confirm the intended source/type survived the policy refresh or reboot and **Last Successful Sync Time** is recent. Test a fresh approved domain-client login. If you need to compare with the authorized source, substitute its real name at the prompt:

~~~powershell
$TimeCheckHost = Read-Host 'Approved time-source DNS name or IP to compare'
w32tm /stripchart /computer:$TimeCheckHost /samples:5 /dataonly
~~~

A timeout is a connectivity/source failure to investigate, not a measured zero offset. Follow the image's required time tolerance. Use [DC005](#dc005) for correction/undo; preserve the forest-root PDC versus other-DC distinction. [Microsoft time-tool reference](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

<a id="s081"></a>
### S081 — Require LDAP signing only with the correct version and client checks

**When to use:** the README requires signing or you have a confirmed weak signing configuration and can test all required LDAP-dependent services. Do not confuse LDAP signing with blocking TCP 389 or forcing every application to LDAPS. Signing is an authentication/session protection requirement; the domain still needs its directory service.

**Inspect current policy, version, and recent events:**

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' |
    Select-Object LDAPServerIntegrity
Get-WinEvent -FilterHashtable @{LogName='Directory Service'; Id=2886,2887,2888,2889; StartTime=(Get-Date).AddDays(-1)} -MaxEvents 30 |
    Select-Object TimeCreated, Id, Message
~~~

Use [S026](#s026) to read resultant **Security Options** too. An absent registry value is **not** enough to infer a version's effective default or the effect of the newer enforcement policy.

| Version/deployment | What to inspect |
|---|---|
| **Server 2016 / 2019 / 2022** (and older lab images with the legacy policy) | **Domain controller: LDAP server signing requirements**. To enforce, its dropdown must be **Require signing**. Checking **Define this policy setting** alone is insufficient. |
| **Server 2025, new AD deployment** | Signing is required by default through **Domain controller: LDAP server signing requirements enforcement**. This newer policy takes precedence over the legacy setting. |
| **Server 2025, upgraded deployment** | Existing policy is preserved. Inspect both settings; do not assume an upgrade has enforced signing. |

[Microsoft's version-specific signing instructions](https://learn.microsoft.com/en-us/windows-server/identity/manage-ldap-signing-group-policy) explain the newer enforcement policy. [LDAP signing overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing) explains which binds are protected.

**Identify dependencies first:** Directory Service **2887** summarizes accepted unsigned binds over a day; **2888** summarizes rejected unsigned binds. For client details, use this short diagnostic session if needed:

1. **Win+R → `regedit`** → `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics`.
2. Record whether **16 LDAP Interface Events** exists, its type, and its original value. Export that selected key to a uniquely named file in the DC notes folder.
3. Set just that **DWORD (32-bit) Value** to **2** (Decimal). If absent, create that exact value name as DWORD; do not change other diagnostic categories.
4. Run the required client application/login/query and inspect **Directory Service event 2889** for client identity/address details.
5. Return this value to its original state after the test; if you created it, remove only that new value. No events in a short window do not prove every occasional client is compatible.

**Change — after required clients support the intended setting:** GPMC → the owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. On the legacy policy select **Define this policy setting → Require signing**. On 2025, use **Domain controller: LDAP server signing requirements enforcement → Enabled** for explicit enforcement; when that policy is **Disabled**, the legacy policy determines behavior. Keep an existing effective stronger requirement.

Run `gpupdate /target:computer /force`. Query the resultant GPO again. For the legacy setting, `LDAPServerIntegrity = 2` represents Require signing, but on 2025 also inspect the enforcement policy.

**Verify actual behavior:** from a required client/application, perform its normal authenticated directory query and dependent transaction; then test a fresh domain login and SYSVOL. An open port, a successful ping, or a logged-in ADUC session alone does not verify the application's bind compatibility. Use the current event messages to identify any newly rejected client.

**Undo:** restore the exact changed signing policy in the same GPO and refresh if your change broke a required client. Do not globally disable signing to hide an unrelated DNS/certificate error. Fixing every client may exceed the remaining round time; retain the documented intended configuration and record an unresolved dependency instead of guessing.

<a id="s082"></a>
### S082 — Inspect LDAP channel binding separately from signing

Channel binding connects TLS authentication to its TLS session for applicable **SASL** authentication (such as Kerberos/NTLM). It does not turn a simple LDAP bind into that protection. A working LDAPS port/certificate is not proof that a required application sends valid channel-binding tokens. [Microsoft channel-binding overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-channel-binding).

**Inspect:**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' |
    Select-Object LdapEnforceChannelBinding
Get-WinEvent -FilterHashtable @{LogName='Directory Service'; Id=3039,3040,3041,3074,3075; StartTime=(Get-Date).AddDays(-1)} -MaxEvents 30 |
    Select-Object TimeCreated, Id, Message
~~~

Read the resultant **Domain controller: LDAP server channel binding token requirements** policy in [S026](#s026). An unset registry property does not prove **Never** on every version.

| Policy dropdown / registry value | Meaning |
|---|---|
| **Never / 0** | Does not validate channel-binding tokens. |
| **When supported / 1** | Clients supporting CBT must send a valid token; clients without support can still connect. This is not full enforcement. |
| **Always / 2** | All applicable TLS/SASL clients must provide valid CBT; incompatible authentication fails. |

New Server **2025** AD deployments default to **When supported**. Server **2022 and earlier** default to **Never**, subject to updates and explicit existing policy. Inspect an upgraded image's effective configuration instead of applying a default table blindly.

**Change — only for the scenario's intended protection with required-client compatibility checked:** back up the owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Domain controller: LDAP server channel binding token requirements** → check **Define this policy setting** → choose the required value → **Apply**. **Always** is the enforcing choice; use it only when that required behavior and the required applications are supported. Do not downgrade an already working Always configuration to When supported. If this option is missing on an old/unpatched image, inspect its build and official update guidance; do not invent a registry-only policy workaround.

Run `gpupdate /target:computer /force`. Microsoft documents that this policy does not require a device restart. Test the required application using its actual TLS hostname, trusted certificate chain, and authentication method.

**Verify:** inspect resultant policy and run a new application bind/query. Event **3039** indicates a CBT validation problem; **3040/3041** concern unprotected binds/configuration. Newer **3074/3075** diagnostics depend on update level and diagnostic logging; their absence is not a universal pass. Use the time-limited logging procedure in [S081](#s081) only when needed, then restore its original value.

**Undo:** restore the one changed policy to its recorded state and repeat the same application test. Do not remove the required TLS certificate or disable TLS to work around CBT. [Microsoft policy values/restart behavior](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/domain-controller-ldap-server-channel-binding-token-requirements), [LDAP update/event reference](https://support.microsoft.com/en-us/servicing/os/windows/2020/02/2020-2023-and-2024-ldap-channel-binding-and-ldap-signing-requirements-for-windows-kb4520412).

<a id="s083"></a>
### S083 — Distinguish NTLMv2 settings from a domain-wide NTLM ban

**Inspect:**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' |
    Select-Object LmCompatibilityLevel, NoLMHash
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' |
    Select-Object AuditReceivingNTLMTraffic, RestrictReceivingNTLMTraffic, RestrictSendingNTLMTraffic
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters' |
    Select-Object AuditNTLMInDomain, RestrictNTLMInDomain
~~~

Also read resultant GPO values. Blank properties are “not explicitly present here,” not proof that NTLM is disabled.

**Where:** owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**.

| Exact setting | Decision |
|---|---|
| **Network security: LAN Manager authentication level** | If the README requires refusal of LM/NTLMv1 and required clients support it, select **Send NTLMv2 response only. Refuse LM & NTLM** (registry level **5**). |
| Same setting: **Send NTLMv2 response only** | Registry level **3** changes what is sent, but on older DCs still permits LM/NTLMv1 authentication. Do not label it “refuse LM & NTLM.” |
| **Network security: Do not store LAN Manager hash value on next password change** | **Enabled** (`NoLMHash = 1`); only takes effect for stored hashes when the relevant password is changed. |

Server **2025 removes NTLMv1**. Do not try to reinstall/enable it to make an old application work. On all versions, a general NTLM deny policy is different from refusing old LM/NTLMv1 protocols: it can also block required NTLMv2 use. [Microsoft level mapping](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-lan-manager-authentication-level), [Server 2025 removed features](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server-2025).

**If a broader NTLM restriction is being considered, audit first:**

| Audit setting | Dropdown |
|---|---|
| **Network security: Restrict NTLM: Audit NTLM authentication in this domain** | **Enable all** |
| **Network security: Restrict NTLM: Audit Incoming NTLM Traffic** | **Enable auditing for all accounts** |
| **Network security: Restrict NTLM: Outgoing NTLM traffic to remote servers** | **Audit all**; do not choose Deny all while merely trying to log traffic. |

Refresh policy, run the required clients, then open **Event Viewer → Applications and Services Logs → Microsoft → Windows → NTLM → Operational**. Read the application, user, source, and server from each event. Keep this audit distinct from the **Incoming NTLM traffic** and **NTLM authentication in this domain** deny settings. [Microsoft incoming NTLM auditing](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-audit-incoming-ntlm-traffic), [outgoing audit/deny options](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-outgoing-ntlm-traffic-to-remote-servers).

**Verify:** new domain-client logon, required file shares, service startup, and every application whose authentication is affected. A four-hour window with no audit events cannot prove a domain-wide NTLM shutdown is safe. Make a deny-policy change only for an explicit scenario requirement with its allowed exceptions and client tests understood.

**Undo:** restore the exact changed setting/exceptions in the source GPO, refresh, and repeat the failed transaction. Do not drop every authentication option to its weakest value.

<a id="s084"></a>
### S084 — Verify Netlogon secure RPC and remove only confirmed bad exceptions

**Inspect updates and recent Netlogon events:**

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, InstalledOn
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='NETLOGON'; Id=5827,5828,5829,5830,5831; StartTime=(Get-Date).AddDays(-1)} -MaxEvents 30 |
    Select-Object TimeCreated, Id, Message
~~~

Follow shared [S031 updates](windows-server.md#s031) for the approved current security updates. A `Get-HotFix` list alone does not prove every relevant fix is installed; use the correct OS build/update history and cumulative update documentation. Do not copy a fixed 2020 KB number onto every Server release.

In the source DC GPO, open **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Domain controller: Allow vulnerable Netlogon secure channel connections**. Inspect every listed account/group and any nested membership. This is an **exception list**, not a setting that should be enabled for all computers.

**Version detail:** updates from **February 9, 2021 onward** enforce the CVE-2020-1472 secure-RPC behavior regardless of the old `FullSecureChannelProtection` toggle. Adding that old DWORD is not a replacement for patching. Explicit vulnerable-channel exceptions can still weaken protection. **5827/5828** identify denied vulnerable connections; **5830/5831** identify allowed exceptions. **5829** belongs to the older initial deployment phase, so its absence on current systems is expected. [Microsoft's Netlogon deployment/event reference](https://support.microsoft.com/en-us/servicing/os/windows-server/2020/10/how-to-manage-the-changes-in-netlogon-secure-channel-connections-associated-with-cve-2020-1472).

**Change:** after backup, remove only a confirmed unauthorized exception from that policy. If a required legacy device appears, record it and follow the README's approved compatibility requirement; update/fix that client before removing an exception that it still needs. Do not add broad Everyone/Domain Computers exceptions or disable Netlogon to suppress errors.

**Verify:** refresh policy; perform a new required client/domain transaction and review any newly generated events. No event is not a patch-attestation check. Keep Netlogon, KDC, DNS, and AD DS functioning.

**Undo:** restore only the exception you changed if it was required and authorized. Do not set a forest-wide weak exception as a troubleshooting shortcut.

<a id="s085"></a>
### S085 — Keep AD DNS working while checking forwarders and recursion

**Only if DNS is installed on this DC.** First use shared [S047 inventory](windows-server.md#s047), [S048 zone transfers](windows-server.md#s048), and [S049 dynamic updates](windows-server.md#s049). These are the same DNS tasks, not another round of changes.

**Inspect:**

~~~powershell
Get-DnsServerZone | Select-Object ZoneName, ZoneType, IsDsIntegrated, DynamicUpdate
Get-DnsServerForwarder | Format-List *
Get-DnsServerRecursion | Format-List *
~~~

**DC-specific decisions:**

- The AD domain and forest locator zones must remain available. **Secure only** dynamic updates apply to **AD-integrated** zones. A standard primary/secondary zone cannot simply be given that AD security mode without a separate design change.
- Approved DNS forwarders can be internal resolvers or scenario-approved external resolvers. A public address is not automatically planted. An undocumented address is a reason to compare with the README and current required resolution.
- Internal AD DNS often needs recursion to resolve names outside its authoritative zones. Do not disable recursion on every DC as a generic hardening step. Restrict which networks can query it using the required service/firewall scope; an authoritative-only server is a different role.
- Keep the DC's adapter on **internal AD DNS** even if a forwarding error affects external lookups.

**Change forwarders — GUI:** **Win+R → `dnsmgmt.msc` → select this server → right-click Properties → Forwarders → Edit**. Record the current entries; remove the confirmed unauthorized IP and add a missing approved one only if required. Click **OK → Apply**. Do not replace the entire list with a public resolver from an internet example.

**Change recursion only for an explicitly authoritative-only configuration:** DNS Manager → server **Properties → Advanced → Disable recursion (also disables forwarders)**. Read that label carefully: enabling this checkbox also prevents using forwarders. If domain clients require recursive resolution, leave recursion available with the intended network access restrictions.

**Verify on the actual DNS server:**

~~~powershell
$DnsServerToTest = Read-Host 'This DNS server IP or fully qualified name'
Resolve-DnsName -Server $DnsServerToTest -Name ("_ldap._tcp.dc._msdcs." + $Domain.DNSRoot) -Type SRV
Resolve-DnsName -Server $DnsServerToTest -Name $ThisDC.HostName
~~~

Also resolve the README's required external/application hostname from a designated client, if applicable. Expect the intended addresses and working domain login. Do not count a cached application session as a DNS test.

**Undo:** restore the recorded single forwarder/recursion change. Keep TCP **and** UDP DNS working for approved clients; do not replace the DC's role-aware firewall rules with a “DNS only” port list, since AD also needs other protocols. [Microsoft DNS dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update), [DNS forwarding](https://learn.microsoft.com/en-us/windows-server/networking/dns/forwarding).

<a id="s086"></a>
### S086 — Inspect DNS aging without deleting live AD records

**Only if DNS is installed.** Scavenging removes eligible old dynamic records; it is not a safe way to “clean all unfamiliar names.” AD-integrated record deletion replicates to other DNS servers. Do not enable an immediate cleanup just to produce a change.

**Inspect the relevant zone:**

~~~powershell
Get-DnsServerScavenging | Format-List *
$ZoneName = Read-Host 'Exact AD DNS zone name shown by Get-DnsServerZone'
Get-DnsServerZoneAging -Name $ZoneName | Format-List *
$RecordName = Read-Host 'One relative record name in that zone to inspect (for example, the actual DC host label)'
Get-DnsServerResourceRecord -ZoneName $ZoneName -Name $RecordName |
    Format-List HostName, RecordType, Timestamp, TimeToLive, RecordData
~~~

**Interpretation:** static records normally have a zero/no aging timestamp and are not eligible for scavenging. Dynamic DC locator/host records can legitimately have timestamps—**do not convert every DC record to static** or delete SRV records just because they are old. A powered-off but authorized client can still have a legitimate record.

**If the README requires aging/scavenging:** use its no-refresh interval, refresh interval, server scavenging interval, and authorized scavenging server. Compare them with DHCP leases, normal offline-client periods, and working dynamic updates first. There is no universal “7 days everywhere” value in this guide.

1. DNS Manager → **View → Advanced**.
2. Zone → **Properties → General → Aging**. Record the old state. Set **Scavenge stale resource records** and the exact required **No-refresh interval** / **Refresh interval**.
3. Server → **Properties → Advanced** → configure **Enable automatic scavenging of stale records** and its required interval on the intended scavenging server only.
4. Do not use **Age all records**, `dnscmd /ageallrecords`, or **Scavenge Stale Resource Records** to force immediate deletion. Enabling aging is not a reason to rewrite static records.

**If the task is one planted record instead:** record that exact record's name, type, value, TTL, and evidence; remove/correct only that confirmed record in DNS Manager. Never delete an entire AD zone, `_msdcs`, `_sites`, `_tcp`, or `_udp` folder to remove one false entry.

**Verify:** re-query the zone's aging settings and required DC host/SRV answers, then test a fresh client login. A successful scavenging run is not expected instantly; eligibility includes record age and server scheduling. If you only inspected and existing settings match the scenario, record **checked/no change**.

**Undo:** restore only the aging intervals/enabled state you changed. Turning scavenging off does **not** restore records already deleted; this is why the guide avoids forced cleanup. Restore a single mistakenly edited record only from its recorded authoritative data and repeat name resolution. [Microsoft aging/scavenging behavior](https://learn.microsoft.com/en-us/windows-server/networking/dns/aging-scavenging), [configuration procedure](https://learn.microsoft.com/en-us/windows-server/networking/dns/configure-aging-scavenging).

<a id="s087"></a>
### S087 — Enable DHCP audit logging when this DC also runs DHCP

**Skip if DHCP is not installed/required.** Use shared [S050 scope/options/reservations](windows-server.md#s050) and [S051 authorization](windows-server.md#s051) once. A DHCP server in an AD domain must have its intended AD authorization; do not deauthorize a required server or add a second server because its name looks unfamiliar.

**Inspect:**

~~~powershell
Get-WindowsFeature DHCP
Get-Service DHCPServer
Get-DhcpServerAuditLog | Format-List *
Get-DhcpServerInDC
~~~

If the role is absent, stop this card instead of installing it. If the required role exists but its service is stopped, inspect why through shared [S037](windows-server.md#s037). Missing permission or an unavailable DHCP management module is an error to resolve, not proof that no authorized server exists.

**Change — GUI:** **Win+R → `dhcpmgmt.msc`** → expand this server → right-click **IPv4 → Properties → General → Enable DHCP audit logging** → **Apply**. In **Advanced**, inspect the **Audit log file path**; retain the existing approved writable path unless it is a confirmed finding. IPv6 has separate configuration if the image uses DHCPv6.

**PowerShell alternative for enabling the same audit logging:**

~~~powershell
Set-DhcpServerAuditLog -Enable $true
Get-DhcpServerAuditLog | Format-List *
~~~

**Verify:** `Enable` is **True** and its path exists with sufficient free space. Default IPv4 audit files are usually under `%windir%\System32\dhcp` with names like `DhcpSrvLog-*.log`; use the **actual configured path** rather than assuming it. Inspect recent records after an authorized client obtains/renews a lease. Use that designated **DHCP client**, not `ipconfig /release` or `/renew` on the statically addressed DC. Confirm the client receives the intended address, gateway, and internal DNS options.

Do not clear audit logs, delete the DHCP database/leases, reset the scope, or grant Everyone write access to the log folder. A full disk or logging threshold can prevent new records even when the checkbox is enabled.

**Undo:** restore only the original logging flag/path if your change caused a confirmed problem. Keep a required logging policy enabled and fix its path/space issue rather than hiding the symptom. [Microsoft `Set-DhcpServerAuditLog`](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverauditlog?view=windowsserver2022-ps), [AD authorization](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

## Optional installed roles: do the matching shared cards once

A DC can also host DNS, DHCP, IIS/FTP, or a file share in a competition image. Preserve required roles even when a production design might separate them. Use **Server Manager → Manage → Remove Roles and Features** only for a confirmed prohibited feature after its dependencies are understood; do not remove AD DS, DNS, SYSVOL, or NETLOGON merely to reduce the feature count.

| Installed required role | Exact shared cards | DC-specific follow-up |
|---|---|---|
| DNS | [S047](windows-server.md#s047), [S048](windows-server.md#s048), [S049](windows-server.md#s049) | [DC002](#dc002), [S085](#s085), [S086](#s086) |
| DHCP | [S050](windows-server.md#s050), [S051](windows-server.md#s051) | [S087](#s087) |
| IIS / FTP | [S042–S046](windows-server.md#s042), [S088–S090](windows-server.md#s088) | Test the actual application authentication after LDAP/NTLM changes. |
| File services | [S054–S058](windows-server.md#s054) | Preserve DC default shares/permissions; test SYSVOL/NETLOGON separately in [DC004](#dc004). |

<a id="finish"></a>
## Finish: reserve the last 30 minutes

Use shared [S092](windows-server.md#s092) and the DC list below. Schedule a necessary update reboot with enough time to log back in and repeat the affected tests; do not reboot several DCs together. Do not start a large role removal, full-domain protocol migration, or forced DNS cleanup near the end.

If the image provides no approved client/management machine for a required external transaction, complete the available server checks and record that client test as **not tested**. Do not grant ordinary users interactive access to the DC or invent a new client/domain join solely for verification.

1. **Fresh admin access:** keep the original console until a second approved admin login succeeds. Check that the intended account/group changes persist after policy refresh.
2. **Fresh domain-client access:** use an approved ordinary user on an approved client. Confirm the client can reach the DC and is authenticating to the domain; a cached offline workstation logon is not sufficient. Open a required domain resource after sign-in.
3. **AD DNS:** resolve the actual DC host and `_ldap._tcp.dc._msdcs.<your-domain>` SRV records. Use [DC002](#dc002) for exact commands.
4. **SYSVOL/NETLOGON:** open both domain UNC paths from that client; confirm the shares and [DC004](#dc004) health checks on the DC.
5. **Effective policy:** re-run [S017](#s017) and [S018](#s018) for the default and a representative user's password/lockout policy. Check that the changed audit/rights/options win in the latest report.
6. **Health/time:** run [S052](#s052) and [S053](#s053); investigate new errors caused by your changes before chasing unrelated older events.
7. **Required roles:** load the actual IIS page, transfer an approved FTP file if required, access the intended SMB share, obtain the expected DHCP lease, and test approved remote administration as applicable. A listening port alone does not pass these transactions.
8. **Score:** refresh the local scoring report after changes have had time to be evaluated; record the actual score and completed/blocked task IDs. If points or required functionality dropped, use your change log to undo the most recent relevant **single** change and retest.

Do not “undo” AD problems by blindly rolling the DC back to an old snapshot or importing an entire security template. Keep evidence and logs. Your final notes should identify what changed, the original value, the effective new value, the successful client test, and anything still blocked—without storing passwords.

## Verification scope of this guide

These procedures were reviewed against the linked Microsoft documentation and checked for consistency, navigation, and copy/paste structure. They were **not run on the competition VM**, and no hidden scoring key is available. GUI labels, supported settings, and behavior can depend on the exact Windows Server build, installed updates, language, role, and existing domain policies. The version branches and verification steps are part of each task; do not mark a setting fixed solely because its command printed no error.
