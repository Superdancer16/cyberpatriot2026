# Windows Server — Domain Controller: four-hour beginner guide

**Everything after server identification is in this guide.** Use it when **DomainRole is 4 or 5**, **ProductType is 2**, and AD DS is installed. If that does not match, return to [initial server identification](windows-server.md#s002) before changing anything. This guide supports the version/role you identified; do not upgrade, promote, demote, or change the domain just to match an example.

Start with the timed route below and use the **[one complete DC checklist](Checklists/windows-server-dc-checklist.md)**. It covers all **88 tasks** here, including preparation, antivirus, applications, firewall, optional roles, DC-specific policy, and final verification. Every hardening link stays within this guide.

The image README supplies the allowed users/admins, protected credentials, required services/ports, client networks, and prohibited content. It overrides all examples. A general guide cannot know the hidden point values or guarantee maximum points. Preserve required question evidence before removing anything; use the [separate Server forensics guide](forensics.md) for those questions, then continue here.

<a id="route"></a>

## Four-hour route

The README and initial identification already count toward the first ten minutes. Finish the remaining preparation here, then move through the timed categories. Skip absent roles and already-correct settings. After about five minutes on an unclear finding, record its exact error and move on unless it prevents login, a required service, or scoring. **At 3:30, stop optional changes and protect the final 30-minute verification/recovery window.**

| Elapsed time | Do this, in order | Finish condition |
|---|---|---|
| **0:00–0:10** | [Preparation S003–S005](#s003), then [DC identity/DNS/SYSVOL/time preflight](#dc001) | Working approved admin/console, protected backups, required-service list, quick domain health baseline. |
| **0:10–0:50** | [Start approved updates](#s031), then [domain users/groups](#s011) and [allowed password resets](#s020) | Unauthorized access handled; approved admins/services preserved; updates progressing. |
| **0:50–1:30** | [GPO source/scope/backup](#s026) first; [domain password/lockout](#s017), [UAC](#s021), [audit/rights/security options](#s023), [update policy](#s032) | Required values apply through the correct policy; fresh login works. |
| **1:30–1:55** | [Defender](#s027), [prohibited applications/media](#s059), [browser settings](#s065) | Approved protection works; confirmed unwanted items handled after evidence preservation. |
| **1:55–2:40** | [AD health/time](#s052), [services/dependencies](#s037), and **only** the [installed required role modules](#roles) | Real domain and role transactions work; relevant role weaknesses fixed. LDAP/NTLM/TLS changes are conditional lookup work. |
| **2:40–3:05** | [Firewall](#s033), [RDP/WinRM](#s035), [SMB signing/SMB1](#s057), [name resolution](#s075), [IPv6 parity](#s091) | Intended new client connections work; unauthorized exposure removed. |
| **3:05–3:30** | [Targeted persistence](#s066), [logs](#s073), [session/device controls](#s077) | Specific findings corrected; useful logging and supported session protection verified. |
| **3:30–4:00** | [Fresh sessions, role tests, scoring and recovery](#s092) | Final tested result, pending reboot handled when necessary, regressions corrected with time left. |

If several required roles need attention, borrow time from optional protocol/system tweaks rather than the final verification window. The **88 tasks are a complete reference**, not 88 mandatory changes: an absent optional role is N/A, and a correct setting is checked/no change.

<a id="commands"></a>

## Copy, paste and choose settings correctly

- **Desktop Experience:** Start → type **Windows PowerShell** → right-click → **Run as administrator**. Use built-in **64-bit Windows PowerShell 5.1**, not PowerShell (x86). Commands below use PowerShell even when they call `net.exe`, `reg.exe`, `sc.exe`, or `w32tm`.
- **Server Core:** use the VM console and `powershell.exe`; `sconfig` supplies labeled update/remote-access options. Missing desktop snap-ins are normal. Use a supplied command alternative or an already approved Windows management computer with RSAT for GPMC/ADUC. Do not install a desktop or invent a new management path.
- Paste **one fenced block at a time**, wait, and read the result. GUI and PowerShell methods are alternatives; choose one. A failed command stops that task: check elevation, installed role, exact name, version, and policy owner. An error or unreadable object is not a passing result.
- **Replace quoted placeholders** such as `'EXACT_SHARE'`, `'DOMAIN\ApprovedGroup'`, `'SERVER_FQDN'`, and `'APPROVED_IP'` with this image's actual values. Account names use **one backslash** (`DOMAIN\user`); UNC paths start with **two** (`\\server\share`). Where `Read-Host` appears, type the actual value at its prompt.
- **AD cmdlet identity is different:** for `Get-ADUser`, `Disable-ADAccount`, and similar `-Identity` parameters, use the exact **sAMAccountName**, distinguished name, SID, or returned object shown by the inventory. Do not paste `DOMAIN\USER` as an AD `-Identity` value. Keep ordinary users, services, gMSAs, computer accounts, `krbtgt`, and DSRM credentials separate.
- Keep the same elevated window open. [S004](#s004) creates **`$CPBackup`** before any export uses it. [DC001](#dc001) then creates **`$ADServer`, `$Domain`, `$Forest`, `$ThisDC`, and `$DCBackup`**. Run those setup steps before jumping to another card.
- **After a new shell/reboot:** set `$CPBackup = Read-Host 'Full path to your original protected backup folder'`, verify that it is the saved folder, and rerun the [DC001 session setup](#dc001). Do not overwrite the original exports as if they were a new baseline. Role-specific notes remain in the approved admin's `Documents\CP-DC` folder.
- Use **CHECK → FIX one confirmed item → VERIFY the actual login/service → refresh Scoring Report → record the result**. Never post passwords in the tracker. A command returning without an error, an open port, or a changed checkbox is not enough to prove a required service still works.

**Card legend:** 🟦 **CHECK** = inspect and record the current state · 🟨 **FIX** = choose the applicable change · 🟩 **VERIFY** = prove the required result · ↩️ **UNDO / RECOVERY** = reverse the exact recorded mistake. Read-only cards explicitly say when no configuration change is needed.

### Where DC policies belong

| Setting | Edit here | Verify here |
|---|---|---|
| Default domain password/lockout policy | Authorized **domain-root-linked GPO**, using [S017](#s017)/[S019](#s019) | Default domain policy plus the user's [resultant policy](#s018) |
| Fine-grained password policy | Existing intended AD password-settings object through [S018](#s018) | Resultant policy for an affected approved user |
| DC computer settings, rights, audit, firewall, update policy | The **winning GPO** and authorized scope from [S026](#s026) | Refresh policy, read the new report, test the actual behavior |
| Domain Administrator/Guest status or renaming | The special **domain-root policy** scope explained in [S025](#s025) | Actual domain object and effective policy |
| A genuinely locally owned setting on this DC | Local change only after [S026](#s026) confirms no owning domain GPO | Confirm policy refresh does not reverse it |

In a domain GPO editor, use **Computer Configuration → Policies → Windows Settings** or **Policies → Administrative Templates**. In a local editor the **Policies** level is absent. A local-SAM/account-policy command does not substitute for domain policy. If [DC001](#dc001) identifies an **RODC**, directory edits require the README-authorized writable DC path; do not promote it or work around that restriction.


<a id="preparation"></a>

## 1 · Finish preparation and establish the DC baseline (0:00–0:10)

The README and role identification are already done. Keep that allowed-user/service list visible. Run the preparation blocks before the DC setup; they initialize the backup paths used later. Treat the DC preflight as a quick read-only baseline and repair a blocking DNS/time issue before dependent changes.


<a id="s003"></a>

### S003 — Keep a working administrator and console

🟦 **CHECK**

~~~powershell
whoami.exe
whoami.exe /groups
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
~~~

**Expected:** the last line is `True`; the account is an approved administrator. On Desktop Experience the title normally begins **Administrator**.

🟨 **FIX** — Keep the VM console available and this elevated window open. Test another login using an **existing approved administrator** before changing credentials, admin membership, rights, RDP or firewall. On this DC, `DOMAIN\username` selects the approved domain account. Use [S011–S020](#s011) for directory accounts; ordinary local-SAM account commands do not manage this DC's domain users. Do not create an unlisted “backup admin.”

🟩 **VERIFY** — A new approved domain-admin session can authenticate and elevate.

↩️ **UNDO / RECOVERY** — If it cannot, correct that problem using the still-open authorized session before continuing. Do not close the working console or create an unlisted administrator.


<a id="s004"></a>

### S004 — Save protected, non-overwriting backups

🟦 **CHECK** — Keep the approved elevated console from [S003](#s003). Have the README requirements and starting score available. Inspect the backup-folder ACL before storing any exports; the first block displays it.

🟨 **FIX** — once, in the same elevated PowerShell window:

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

🟩 **VERIFY** — INF and WFW files exist and have nonzero lengths. Do not put passwords, private keys or backups in a public share. A `gpresult` “no RSoP data” result is not proof that no domain policy applies; identify the winning DC policy using [S026](#s026).

Before an individual edit, copy/export that exact file, registry key, ACL, task or GPO to a new file here. Record its original setting. Use the VM's supported snapshot function only if image rules allow it; a domain snapshot is not a routine AD recovery plan.

↩️ **UNDO / RECOVERY** — Restore the **one changed value/object** first. These exports are references, not a reason to import all security policy or replace the whole firewall. Such an import can erase other successful fixes. A configuration export does not back up user data or Active Directory.


<a id="s005"></a>

### S005 — Record required roles and working client tests

🟦 **CHECK**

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

🟨 **FIX** — Match installed roles to the README. Record actual server hostname, domain, IPs, client subnets, URLs, share names and test account names. Keep existing network configuration unless a specific value is wrong.

| Required role | Real test to record now and repeat later |
|---|---|
| AD DS | Approved domain login; [DC002 DNS](#dc002), [DC004 SYSVOL/NETLOGON](#dc004), and [S052 replication/health](#s052) |
| DNS | Query a required internal name and an allowed external name through this DNS server |
| DHCP | An approved test client receives its expected subnet, router and DNS options |
| IIS / FTP | Open the expected page / authenticate and list or transfer a permitted test file |
| SMB | Approved ordinary user reads and, when allowed, writes to the named share |
| RDP / WinRM | Fresh authenticated session from an approved management computer |

🟩 **VERIFY** — Every installed required role has a named approved user/client, actual hostname/URL/share, and a transaction you can repeat after changes. The services export exists in `$CPBackup`.

↩️ **UNDO / RECOVERY** — This is an inventory and export. Correct an inaccurate note rather than changing a working role or address to fit an example.


<a id="dc001"></a>

### DC001 — Confirm the DC, OS version, and writable status

🟦 **CHECK** — paste this first:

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

🟨 **FIX** — Set up the session and record identity:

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

🟩 **VERIFY** — the recorded host and domain match the README. Do not change the hostname, domain, IP address, functional level, or DC role merely because it differs from an example.

↩️ **UNDO / RECOVERY** — Identity discovery does not need an AD rollback. If the role is wrong, return to the [initial identification page](windows-server.md#s002); do not promote/demote or change the domain to match this guide.


<a id="dc002"></a>

### DC002 — Point the DC's DNS client at the correct internal DNS

A DC's network adapter must use DNS servers that can resolve its AD domain. Public resolvers belong in an approved DNS **forwarder** configuration, not as an “alternate DNS” on the DC's adapter. See [Microsoft DNS client guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings).

🟦 **CHECK**

~~~powershell
Get-NetIPConfiguration
Get-DnsClientServerAddress | Format-Table InterfaceIndex, InterfaceAlias, AddressFamily, ServerAddresses -AutoSize
Resolve-DnsName -Name ("_ldap._tcp.dc._msdcs." + $Domain.DNSRoot) -Type SRV
Resolve-DnsName -Name $ThisDC.HostName
~~~

Expected: the active domain adapter uses the README's internal DNS addresses; SRV results name the real domain controllers, and the DC name resolves to its intended address. An isolated single-DC image may use itself. A multi-DC site may prefer a partner DNS server. **Do not invent a second server, gateway, subnet mask, or public resolver.** Keep working IPv6 DNS and addressing intact.

🟨 **FIX** — GUI, only if the adapter's DNS is wrong:

1. Press **Win+R → `ncpa.cpl` → Enter**. Find the adapter whose address matches the README.
2. Right-click it → **Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.
3. Record the entire original dialog. Leave the IP address, subnet mask, and gateway alone.
4. Under DNS, enter the approved internal **Preferred** and, if one exists, **Alternate** address. Click **OK → Close**. Review IPv6 separately if the image uses it; do not disable IPv6.
5. Clear cached answers and repeat the two `Resolve-DnsName` checks:

~~~powershell
Clear-DnsClientCache
dcdiag /test:dns /q
~~~

🟩 **VERIFY** — internal host and SRV lookups work, the test has no unexplained DNS failures, and an approved client's domain logon still works. External lookup is only a test if the README requires it. If client DNS is correct but external names fail, inspect [S085 forwarders](#s085), not the adapter's DNS list.

↩️ **UNDO / RECOVERY** — reopen that same adapter dialog and restore only the original DNS entries you changed. Do not reset the network stack or switch a statically addressed DC to DHCP.


<a id="dc003"></a>

### DC003 — Identify the FSMO owners without moving roles

🟦 **CHECK**

~~~powershell
netdom query fsmo
$Domain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
$Forest | Select-Object RootDomain, SchemaMaster, DomainNamingMaster
$ForestRoot = Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain
$ForestRoot | Select-Object DNSRoot, PDCEmulator
~~~

There are five operations-master roles. It is normal for a lab's only DC to own all five; it is also normal for a larger forest to distribute them. `DomainRole 5` alone is not the time-server decision: compare the actual **forest-root PDC emulator** in this output with this host.

🟨 **FIX** — record the owners and use them in [DC005](#dc005). If an owner name fails to resolve, investigate DNS and health first. Do not transfer/seize roles, remove a domain controller, or clean AD metadata as a generic scoring fix. These are separate recovery operations, not account hardening.

🟩 **VERIFY** — known owners resolve and match the scenario. A connectivity error is not proof that the role owner should be replaced. [Microsoft's FSMO reference](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) explains each role.

↩️ **UNDO / RECOVERY** — This card does not move roles. Correct a mistaken owner note after re-querying; do not transfer or seize a role to make the notes match an example.


<a id="dc004"></a>

### DC004 — Check SYSVOL and NETLOGON before policy changes

🟦 **CHECK**

~~~powershell
Get-SmbShare -Name SYSVOL, NETLOGON
Get-Service DFSR, Netlogon
dcdiag /test:sysvolcheck /test:advertising /q
~~~

Expected: both shares exist, the services support this DC's configuration, and the checks report no unexplained failures. On a normal modern DC, SYSVOL uses DFS Replication. If an old image uses FRS, identify its existing design before deciding the missing DFSR activity is a fault; do not migrate SYSVOL during the round.

🟦 **CHECK** — Client check: from a designated domain client's **Win+R**, open `\\YOUR-DOMAIN-DNS-NAME\SYSVOL`, then `\\YOUR-DOMAIN-DNS-NAME\NETLOGON`, substituting `$Domain.DNSRoot` from DC001. The folders should open with an approved domain account. Use a domain path, not a mapped drive that may hide cached access.

🟨 **FIX** — If it fails: check [DC002 DNS](#dc002), [DC005 time](#dc005), and [S052 events/replication](#s052). Record the error before any change. Do not manually create replacement shares, delete SYSVOL, copy another DC's policy folder over it, or run an authoritative DFSR restore from a checklist.

🟩 **VERIFY** — repeat the share and client checks after relevant repairs. A share being listed on the server alone does not prove clients can read it. [Microsoft `dcdiag` reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag).

↩️ **UNDO / RECOVERY** — If a preceding DNS/time/service change caused the failure, reverse only that recorded setting and repeat the client test. Do not create replacement SYSVOL/NETLOGON shares or restore a DC snapshot.


<a id="dc005"></a>

### DC005 — Use the correct forest-root time hierarchy

🟦 **CHECK**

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

🟦 **CHECK** — Before changing: save the current source/configuration, and check `w32tm /query /configuration` for values marked **Policy**. If policy owns them, edit the actual GPO through [S026](#s026); a local command will not fix the source permanently.

~~~powershell
$TimeStamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$TimeConfigBackup = Join-Path $DCBackup ("time-before-$TimeStamp.txt")
$TimeSourceBackup = Join-Path $DCBackup ("time-source-before-$TimeStamp.txt")
w32tm /query /configuration | Out-File $TimeConfigBackup
w32tm /query /source | Out-File $TimeSourceBackup
$TimeConfigBackup
$TimeSourceBackup
~~~

🟨 **FIX** — A — this is not the forest-root PDC, hierarchy is intended, and no GPO owns the setting:

~~~powershell
w32tm /config /syncfromflags:domhier /update
Restart-Service W32Time
w32tm /resync /rediscover
~~~

🟨 **FIX** — B — only on the confirmed forest-root PDC, with a README-approved upstream and no owning GPO:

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

🟩 **VERIFY** — repeat `/source`, `/status`, and `/configuration`; expect the intended source and a recent successful synchronization. “No time data was available” is a failure: check source resolution, upstream service, and permitted UDP 123. Do not manually jump the clock to make the output look current.

↩️ **UNDO / RECOVERY** — restore the previously recorded source/type and reliability setting in the owning GPO or with `w32tm /config`, then re-query. Do not import another DC's time configuration. [S053](#s053) is the later recheck of this same work.


<a id="accounts"></a>

## 2 · Domain accounts and approved updates (0:10–0:50)

Start the approved update download first, then work on the exact directory users and group memberships. Preserve protected/service credentials and keep the original approved admin console until a fresh approved login succeeds.


<a id="s031"></a>

### S031 — Start trusted Windows security updates early

🟦 **CHECK** — Identify the configured authorized update source and any pending reboot before starting another installation. Keep the approved admin console open.

🟨 **FIX** — Desktop → **Settings → Update & Security → Windows Update** (or **Settings → Windows Update**) → **Check for updates** → install applicable security/cumulative updates through the configured authorized source. Core: run `sconfig` → **Download and Install Updates** → choose appropriate quality updates. Record “restart required.”

Do not switch away from a required WSUS server, install a new Windows release, download a random update script, or reboot while a teammate is changing accounts/roles. If a scan fails, record the exact error, then check [DNS](#s047), [hosts](#s071), clock, disk space and the configured update source.

🟩 **VERIFY** — Update interface/history shows the selected update installed successfully, a fresh check completes, and any required restart is handled at [S092](#s092). `Get-HotFix` is a useful inventory, but its count does not prove every applicable update is installed.

↩️ **UNDO / RECOVERY** — use the specific update's supported uninstall/recovery procedure only if a confirmed regression requires it; avoid broad rollback of successful fixes. [SConfig](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig).


<a id="s011"></a>

### S011 — Inventory real domain users, including other OUs

On a DC, use **Active Directory Users and Computers** (`dsa.msc`) or the AD cmdlets below. `lusrmgr.msc`, `Get-LocalUser`, and `net user` without `/domain` are not the domain-account workflow.

🟦 **CHECK**

~~~powershell
$DomainUsers = Get-ADUser -Filter * -Server $ADServer -Properties Enabled, PasswordNeverExpires, PasswordNotRequired, LastLogonDate, DistinguishedName
$DomainUsers | Sort-Object SamAccountName |
    Select-Object SamAccountName, Enabled, PasswordNeverExpires, PasswordNotRequired, LastLogonDate, DistinguishedName |
    Format-Table -AutoSize
$DomainUsers | Export-Clixml (Join-Path $DCBackup ('users-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml'))
whoami /user
~~~

🟨 **FIX** — compare every human account with the README's approved users/admins. In ADUC, expand the domain and each relevant OU, not just **Users**. Use **Find** at the domain root if you cannot locate a returned account. Record which users must remain enabled and which credentials must not be changed.

Keep the built-in domain Administrator (SID ending **-500**) available unless the scenario explicitly requires otherwise; names can be changed. Preserve `krbtgt`, DC/computer objects, approved service identities, managed service accounts, and your working approved administrator. An old/blank `LastLogonDate` is a clue, not proof of an unauthorized user; the underlying replicated logon timestamp can lag.

🟩 **VERIFY** — you have a specific authorized/unauthorized decision for each human user and a separate service-account list. Continue to [S012](#s012), not a bulk “delete all users except this list” command. [Microsoft `Get-ADUser`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser?view=windowsserver2022-ps).

↩️ **UNDO / RECOVERY** — The inventory changes no accounts. Correct the authorized-user list using the README; account changes and their recovery steps are in [S012](#s012) and [S020](#s020).


<a id="s012"></a>

### S012 — Disable one confirmed unauthorized domain user

🟦 **CHECK** — first:

~~~powershell
$UserName = Read-Host 'Exact sAMAccountName of the confirmed unauthorized human user'
$TargetUser = Get-ADUser -Identity $UserName -Server $ADServer -Properties Enabled, MemberOf, ServicePrincipalNames -ErrorAction Stop
$TargetUser | Format-List Name, SamAccountName, SID, DistinguishedName, Enabled, MemberOf, ServicePrincipalNames
~~~

Confirm the object is the user you intend. **Stop** if it is your current account, the only working approved admin, SID `-500`, `krbtgt`/an RODC krbtgt account, or a required service identity. Preserve required evidence first.

🟨 **FIX** — easiest GUI: `dsa.msc` → locate that exact user → right-click → **Disable Account**. A disabled account shows a down-arrow overlay. Do not delete it just because its name looks unusual.

**PowerShell alternative — after the inspection above:**

~~~powershell
Disable-ADAccount -Identity $TargetUser -Server $ADServer -Confirm
Get-ADUser -Identity $TargetUser -Server $ADServer -Properties Enabled |
    Select-Object SamAccountName, Enabled
~~~

🟩 **VERIFY** — `Enabled` is **False**. Disabling an account does not instantly terminate every existing session or cached ticket; test a **new** logon and review any existing unauthorized session through the relevant service tools.

If the README specifically requires **deletion**, complete evidence preservation and dependency checks first, then use ADUC **Delete** on that one confirmed object. Disabling may not satisfy a deletion-specific scoring requirement. Do not delete as the first reversible step; directory-object restoration is not a dependable four-hour undo.

↩️ **UNDO / RECOVERY** — a mistaken disable: if the account was originally enabled, ADUC → **Enable Account**, or `Enable-ADAccount -Identity $TargetUser -Server $ADServer`. Do not re-enable unrelated disabled accounts. [Microsoft `Disable-ADAccount`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/disable-adaccount?view=windowsserver2022-ps).


<a id="s013"></a>

### S013 — Review Domain, Enterprise, and Schema Admins by SID

Names can be renamed/localized. The domain SID plus **512** identifies Domain Admins. Enterprise Admins (**519**) and Schema Admins (**518**) belong to the **forest-root domain**, not every child domain.

🟦 **CHECK**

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

🟨 **FIX** — GUI: ADUC → connect to the correct domain if needed → group **Properties → Members** → select the unauthorized direct user or group → **Remove → Apply**. If an approved team group contains one unauthorized user, remove the user from that group rather than removing the whole team group from its legitimate role. If a whole group is unauthorized, remove that exact group membership. Retain the required approved administration path.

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

🟩 **VERIFY** — repeat both direct and recursive membership checks. Check other privileged groups too; removing one path does not remove all effective admin access. Use a fresh approved admin login before closing your original console.

↩️ **UNDO / RECOVERY** — restore only the specific recorded direct membership in the group's **Members** tab. [Microsoft AD security-group SIDs and purposes](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups).


<a id="s014"></a>

### S014 — Review other privileged AD groups

🟦 **CHECK** — these groups with the same direct/nested method as S013:

| Group | Stable SID or lookup | What to check |
|---|---|---|
| Builtin Administrators | `S-1-5-32-544` | Approved domain administration paths only; examine nested groups. |
| Account Operators | `S-1-5-32-548` | No ordinary users without an explicit account-management duty. |
| Server Operators | `S-1-5-32-549` | Only approved server operators. |
| Print Operators | `S-1-5-32-550` | Only required print operators; a DC does not need casual printer users here. |
| Backup Operators | `S-1-5-32-551` | Approved backup identities only; this right can bypass ordinary file access. |
| Group Policy Creator Owners | Domain SID + `-520` | Only users permitted to create GPOs. |
| DnsAdmins, if present | Locate the actual group in ADUC and inspect its SID/DN | Only authorized DNS administrators; do not invent a fixed RID for this group. |

🟦 **CHECK** — Copy/paste inspection of the fixed-SID groups:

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

🟨 **FIX** — use the exact-member removal procedure in [S013](#s013). Empty operator groups may be correct, but do not empty every group as a universal baseline. Keep default required nesting such as authorized Domain Admins in Builtin Administrators. Do not change a group type/scope to “fix” its membership.

🟩 **VERIFY** — Repeat the direct and recursive membership lists. Also inspect the GPO that might be re-adding members in [S026](#s026).

↩️ **UNDO / RECOVERY** — Reverse only the membership you changed if a required function breaks. [Microsoft group reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups).


<a id="s015"></a>

### S015 — Correct ordinary-user flags without breaking service identities

🟦 **CHECK**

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

🟨 **FIX** — one confirmed ordinary human user: ADUC → user **Properties → Account**. Unless the README says otherwise, clear **Password never expires**, clear **Do not require Kerberos preauthentication**, and clear **Store password using reversible encryption** where shown. Do not set “User must change password at next logon” on every account.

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

🟩 **VERIFY** — these four flags are **False** unless the README has an explicit exception. Changing a flag does not retroactively replace a weak password; use [S020](#s020) if a reset is required.

**Keep these identities separate:**

- **Ordinary service user:** investigate the dependent service/task before expiring or resetting its password. Update all authorized dependencies together if a change is required.
- **gMSA/sMSA:** Windows manages the password. Do not manually reset it or turn it into an ordinary user.
- **`krbtgt` and RODC krbtgt accounts:** preserve them; ticket-key rotation needs a planned AD recovery procedure.
- **DC computer accounts:** normal delegation and trust settings differ from human accounts. Do not clear delegation across every AD object.
- **DSRM password:** this is the DC's recovery-mode Administrator credential, distinct from the domain Administrator. Do not reset it unless the scenario specifically requires that operation.

↩️ **UNDO / RECOVERY** — restore only the original flag on that exact user if a legitimate dependency was identified. For suspected delegation abuse, document the exact user/computer, SPNs, allowed delegation targets, and README role; do not run a forest-wide “clear delegation” command. [Microsoft `Set-ADAccountControl`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountcontrol?view=windowsserver2025-ps).


<a id="s020"></a>

### S020 — Reset only the passwords the scenario allows

🟦 **CHECK** — Before doing anything: read protected-password exceptions, identify ordinary humans versus services from [S015](#s015), and retain a working approved admin. Use a unique compliant password for each required reset; never use a password printed in a public guide. If the README supplies a required credential, follow that instruction.

🟨 **FIX** — GUI: ADUC → locate the exact user → right-click **Reset Password** → type/confirm the new password. Choose **User must change password at next logon** only when required; that choice can prevent an unattended service or some remote-login paths from working. Do not reset service, gMSA, computer, `krbtgt`, or DSRM credentials through a bulk human-user reset.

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

🟩 **VERIFY** — use a fresh approved client login and test the required resource. `PasswordLastSet` changing alone does not prove a working login. If the task is specifically to verify password **history/minimum age**, use an authorized user's actual password-change flow; an administrator's reset has different behavior.

↩️ **UNDO / RECOVERY** — a password reset has no “read old password back” undo. A further authorized reset and updates to any dependent stored credentials may be necessary. Preserve encrypted-data/recovery requirements in the README. Never record passwords in the shared checklist or score log. [Microsoft `Set-ADAccountPassword`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountpassword?view=windowsserver2022-ps).


<a id="policy"></a>

## 3 · Domain policy, rights, auditing and update settings (0:50–1:30)

Find and back up the winning GPO before any policy edit. The password/lockout tables are worked examples, not a scoring key; use the README and retain stronger compatible settings. Changing local DC policy is not a substitute for changing domain account policy.


<a id="s026"></a>

### S026 — Find the winning GPO, back it up, and fix only confirmed changes

Use this card **before** other policy edits. A GPO can affect many computers; its display name alone does not prove it is malicious. Do not delete **Default Domain Policy**, **Default Domain Controllers Policy**, an entire OU, or an unknown policy because it contains “legacy,” “test,” or “old.”

🟦 **CHECK**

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

🟨 **FIX** — edit the confirmed wrong setting in that GPO; preserve all unrelated settings and links. For planted preferences, inspect **Computer/User Configuration → Preferences → Control Panel Settings → Local Users and Groups / Scheduled Tasks / Services**, plus **Windows Settings → Registry**, as applicable. A preference that was deleted or made Not Configured can leave its previous change behind; verify and correct the actual local account/task/value too.

If the README explicitly identifies a whole rogue GPO, first save its report/backup and record **every link, target, order, enforcement, and enabled state**. Disabling the **specific unauthorized link** in GPMC is reversible: select that link under the confirmed target → right-click → clear **Link Enabled**. This affects every computer/user covered by that link; inspect its scope first. Do not remove other legitimate links or disable the GPO globally to fix one DC. Use permanent deletion only for a clearly required, fully reviewed task, not as an initial troubleshooting step.

🟩 **VERIFY**

~~~powershell
gpupdate /target:computer /force
$GpoAfter = Join-Path $DCBackup ('gpresult-after-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.html')
gpresult /scope computer /h "$GpoAfter"
$GpoAfter
~~~

Read the new report, query the actual effective policy, and test a **fresh** domain login and SYSVOL access. `gpupdate` succeeding alone does not prove the intended value won.

↩️ **UNDO / RECOVERY** — put back the exact changed setting or the original **Link Enabled** state at the same target. A full **Restore-GPO** restores all settings in that object and can affect every linked scope; do not use it to reverse one setting while teammates have made other valid edits. Configuration exports and VM snapshots are not a safe generic AD replication rollback plan. [Microsoft GPO processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing), [`Backup-GPO`](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/backup-gpo?view=windowsserver2025-ps), [`Get-GPInheritance`](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/get-gpinheritance?view=windowsserver2025-ps).


<a id="s017"></a>

### S017 — Set the default domain password policy

🟦 **CHECK**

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

🟨 **FIX** — exact GUI path:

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

🟩 **VERIFY** — the effective values match the README; then check an approved ordinary user's **resultant** policy in [S018](#s018). Existing passwords are not all rechecked just because a length/complexity setting changed. An administrator password reset is not a reliable test of the user's password-history/change path.

↩️ **UNDO / RECOVERY** — restore only the changed settings in the same source GPO and refresh. Do not overwrite the whole domain policy with a downloaded template. [Microsoft password-policy scope](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy).


<a id="s018"></a>

### S018 — Check fine-grained policies and the actual policy for a user

Fine-grained password policies (PSOs) apply to users and **global security groups**, not directly to OUs. A direct user assignment takes precedence over group assignments; among competing policies at the same level, the **lowest precedence number wins**. The resultant-policy command resolves this for you. [Microsoft FGPP guide](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/fine-grained-password-policies), [resultant-policy precedence](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduserresultantpasswordpolicy?view=windowsserver2022-ps).

🟦 **CHECK** — all existing PSOs and then one approved user's effective policy:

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

🟨 **FIX** — existing policy only: **Win+R → `dsac.exe` → select the correct domain → System → Password Settings Container**. Open the exact PSO, record its name, precedence, settings, and **Directly Applies To** members. Correct only the confirmed wrong values or unintended assignment. Use the [S017](#s017) and [S019](#s019) tables where the README calls for those settings.

Do not delete every PSO or create a new policy for all users just to make the output uniform. A deliberately stricter administrator PSO may be correct. A PSO is an **AD object**, so a GPO backup does not back it up. Record its settings and assignments separately before editing:

~~~powershell
Get-ADFineGrainedPasswordPolicy -Filter * -Server $ADServer |
    Export-Clixml (Join-Path $DCBackup ('password-policies-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml'))
~~~

🟩 **VERIFY** — repeat the resultant-policy block for an affected user. It must identify the intended policy and values, not merely show that a PSO exists.

↩️ **UNDO / RECOVERY** — restore that PSO's recorded values/assignment in ADAC. The XML is a configuration record, not a one-command directory restore. Do not change unrelated memberships to force a policy to win.


<a id="s019"></a>

### S019 — Set the domain account-lockout values

🟦 **CHECK** — use [S017](#s017) for the default and [S018](#s018) for the user-specific result. Lockout belongs in the same approved domain account-policy GPO/PSO as the password settings.

| Account Lockout Policy setting | Worked practice value when README is silent |
|---|---:|
| Account lockout threshold | **10 invalid logon attempts** |
| Account lockout duration | **15 minutes** |
| Reset account lockout counter after | **15 minutes** |

Preserve an existing suitable policy unless the README or a confirmed weakness requires a change. “Smaller threshold” is not automatically better: accidental lockouts can break required services. The observation/reset window must not exceed the duration when duration is nonzero. Duration **0** requires an administrator to unlock; it is not “disabled.” [Microsoft threshold guidance](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-threshold), [duration constraints](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-duration).

🟨 **FIX** — GUI: GPMC → edit the owning **domain-root account-policy GPO** → **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy**. Set threshold first; Windows may offer related duration/reset values. Enter all three intended values and click **Apply**. For a user governed by an existing PSO, change its corresponding values in ADAC instead.

🟩 **VERIFY** — refresh computer policy and repeat the effective-policy query. Use a normal successful sign-in with an approved user. Do **not** intentionally lock out the active administrator or a service account to test this. If the README/practice exercise specifically calls for a lockout test, use its designated ordinary test account and keep the original admin console open.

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

↩️ **UNDO / RECOVERY** — restore the three previous values in the owning GPO/PSO. Unlock only the affected authorized account; do not disable lockout domain-wide to cure one bad stored password.


<a id="s021"></a>

### S021 — Enable UAC and secure elevation

🟦 **CHECK** — Use [S026](#s026) to identify the winning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. Use `secpol.msc` only for a genuinely locally owned setting. Read current values:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA,ConsentPromptBehaviorAdmin,ConsentPromptBehaviorUser,
        PromptOnSecureDesktop,EnableUIADesktopToggle,FilterAdministratorToken
~~~

🟨 **FIX** — compatible example when the README is silent:

| Exact security option after “User Account Control:” | Set to |
|---|---|
| Run all administrators in Admin Approval Mode | **Enabled** |
| Behavior of the elevation prompt for administrators in Admin Approval Mode | **Prompt for consent on the secure desktop** |
| Behavior of the elevation prompt for standard users | **Prompt for credentials on the secure desktop**; retain an existing compatible **Automatically deny** policy |
| Switch to the secure desktop when prompting for elevation | **Enabled** |
| Allow UIAccess applications to prompt for elevation without using the secure desktop | **Disabled** |

For a **Core DC with no owning domain GPO for these values**, after the [S026](#s026) check, the same five settings are:

~~~powershell
$CPUac = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System'
New-ItemProperty $CPUac -Name EnableLUA -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorAdmin -PropertyType DWord -Value 2 -Force | Out-Null
New-ItemProperty $CPUac -Name ConsentPromptBehaviorUser -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name PromptOnSecureDesktop -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty $CPUac -Name EnableUIADesktopToggle -PropertyType DWord -Value 0 -Force | Out-Null
~~~

Record/export the original key before the command alternative. Do not run its standard-user line if retaining an existing deny policy. The built-in RID-500 Administrator has a separate Admin Approval Mode policy; use [S011](#s011) and [S025](#s025) before changing that domain account's behavior.

🟩 **VERIFY** — Requery values and start a new elevated PowerShell from a fresh approved admin sign-in. EnableLUA changes need a restart; mark that pending instead of claiming immediate completion.

↩️ **UNDO / RECOVERY** — restore the original individual value through the same owner; retest elevation. [Microsoft UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration).


<a id="s023"></a>

### S023 — Configure useful DC audit subcategories

🟦 **CHECK**

~~~powershell
auditpol /get /category:*
$AuditBackup = Join-Path $DCBackup ('audit-before-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.csv')
auditpol /backup /file:"$AuditBackup"
$AuditBackup
~~~

🟨 **FIX** — Use [S026](#s026) to identify the GPO that actually applies to this DC's computer account. It is often linked to **Domain Controllers**, but inspect the computer's actual OU and resultant policy. Edit **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**.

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

🟩 **VERIFY**

~~~powershell
gpupdate /target:computer /force
auditpol /get /category:*
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625,4719,4720,4725,4728,4732,4756,4768,4769,4771,4776,5136; StartTime=(Get-Date).AddHours(-4)} -MaxEvents 40 |
    Select-Object TimeCreated, Id, Message
~~~

Use an ordinary authorized fresh **client** login or a legitimate change already required by the README as the event source. On the authenticating DC, Kerberos activity can produce **4768/4769** (ticket requests) or **4771** (preauthentication failure); NTLM credential validation uses **4776**. A client's interactive **4624/4625** is recorded on that client, while a direct approved logon/network session on the DC can produce those events on the DC. Do not grant an ordinary user interactive DC access just to test logging. **4719** records audit-policy changes. Directory-change **5136** needs an applicable object SACL; no 5136 is not proof the policy failed. “No events found” is not proof auditing is disabled—check the authenticating host, effective subcategory, and whether that activity occurred.

↩️ **UNDO / RECOVERY** — restore only the changed subcategory/override setting in the source GPO. The CSV is a record of the old effective audit state; do not import it as a lasting fix while a different domain GPO still applies. Use [S074](#s074) to size/retain logs; never clear evidence. [Microsoft advanced audit policy and event mapping](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration), [account-lockout audit events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-account-lockout), [5136 prerequisites](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5136).


<a id="s024"></a>

### S024 — Remove inappropriate user rights without blocking AD

A **user right** is different from group membership. A malicious ordinary user may retain a powerful right after removal from an admin group. Conversely, a broad **Deny** entry can prevent administrators, services, or all domain clients from signing in.

🟦 **CHECK** — the effective assignments:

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

🟨 **FIX** — select only the confirmed unauthorized principal → **Remove → Apply**. When defining an assignment, include all remaining legitimate principals: a GPO assignment is a complete list, not an “append this one item” operation. Check **Enable computer and user accounts to be trusted for delegation** as well; ordinary users should not receive it without a specific approved role.

🟩 **VERIFY** — run `gpupdate /target:computer /force`, export again to a **different** file, and compare the changed right:

~~~powershell
$RightsAfter = Join-Path $DCBackup ('rights-after-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.inf')
secedit /export /mergedpolicy /cfg "$RightsAfter" /areas USER_RIGHTS
Select-String -Path $RightsAfter -Pattern '^Se.*='
~~~

Then test a fresh approved admin login, ordinary domain-client access, and the affected service/task. Existing access tokens do not immediately reflect all changed rights.

↩️ **UNDO / RECOVERY** — restore that one right's original complete membership in the same GPO. Do not import a standalone workstation security template onto a DC. [Microsoft Act as OS guidance](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/act-as-part-of-the-operating-system), [token-object right](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/create-a-token-object), [deny network logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/deny-access-to-this-computer-from-the-network).


<a id="s025"></a>

### S025 — Set DC security options in the actual source GPO

🟦 **CHECK** — use [S026](#s026) and open the owning GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. Record each original value. A local greyed-out field or a setting that returns after refresh means inspect the source GPO; do not keep forcing local registry values.

🟨 **FIX** — These are worked choices when consistent with the README and required services. Leave an already stronger compatible setting intact.

| Exact option | Worked setting / condition |
|---|---|
| **Accounts: Guest account status** | **Disabled**, unless the README explicitly requires that built-in account. This DC account setting must come from a **domain-root-linked GPO**, not only a DC-OU link. Also verify the domain Guest object (domain SID + `-501`) is disabled in ADUC. |
| **Interactive logon: Do not require CTRL+ALT+DEL** | **Disabled**. The double negative means secure attention is required. |
| **Interactive logon: Don't display last signed-in** (older UI: **Do not display last user name**) | **Enabled** if the scenario calls for hiding the previous identity. |
| **Interactive logon: Machine inactivity limit** | Worked example **900 seconds**; use the README's interval. Record the required restart, then test the actual idle session and password protection using [S078](#s078). |
| **Network access: Let Everyone permissions apply to anonymous users** | **Disabled**. |
| **Network access: Restrict anonymous access to Named Pipes and Shares** | **Enabled**, while preserving documented required pipe/share exceptions; test the actual role. |
| **Network security: Do not store LAN Manager hash value on next password change** | **Enabled**. Existing stored hashes are not removed until the relevant password is changed. |
| **Audit: Force audit policy subcategory settings … to override audit policy category settings** | **Enabled**, coordinated with [S023](#s023). |

For domain Guest status, use the source domain-root GPO just as with domain account policy. The same special scope applies to domain Administrator/Guest renaming and account status; do not assume every Security Option belongs only in the DC OU. [Microsoft's DC policy-application rules](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/group-policy-application-rules-for-domain-controller).

Do not treat local-SAM enumeration settings as proof that the **AD directory** is inaccessible. Domain clients legitimately query parts of AD. Do not harden a DC by blocking all anonymous/LDAP/RPC traffic at once.

Use [S021](#s021) for UAC; [S057](#s057) for SMB signing; [S081–S084](#s081) for the compatibility-sensitive domain protocols. Do not blindly apply the standalone/member security template to this DC.

🟩 **VERIFY** — `gpupdate /target:computer /force` → [S026 resultant policy](#s026) → confirm each setting's effective value. Test fresh client logon, SYSVOL, and any service whose authentication changed. Machine inactivity policy requires a restart; after that, check the actual session's lock behavior and supported screen-saver/session configuration through [S078](#s078), rather than counting a registry value as an idle-lock test. [Microsoft inactivity policy activation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).

↩️ **UNDO / RECOVERY** — restore the precise changed option in the owning GPO. Do not disable the entire GPO to reverse one option. [Microsoft security-option reference](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/security-options), [LM hash policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-do-not-store-lan-manager-hash-value-on-next-password-change).


<a id="s032"></a>

### S032 — Keep automatic updates configured

🟦 **CHECK** — In the owning domain GPO identified in [S026](#s026), **Computer Configuration → Policies → Administrative Templates → Windows Components → Windows Update**. Newer templates place **Configure Automatic Updates** under **Manage end user experience**. Inspect:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — if the README has no schedule and no working managed schedule already exists: **Configure Automatic Updates = Enabled → 4 - Auto download and schedule the install → Every day → 03:00**. Keep intended WSUS/intranet update URL. Where available, **No auto-restart with logged on users for scheduled automatic updates installations = Enabled**. Do not weaken an existing enforced deadline or assume this option cancels every restart policy.

🟩 **VERIFY** — Refresh computer policy, reopen Group Policy Results and check Windows Update for intended management source/schedule. A local registry value can be overridden.

↩️ **UNDO / RECOVERY** — restore the one prior policy choice and schedule. [Windows Server update policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/4-configure-group-policy-settings-for-automatic-updates).


<a id="protection"></a>

## 4 · Antivirus, applications and prohibited content (1:30–1:55)

Use the antivirus provider the README requires. Remove only confirmed prohibited applications/files after needed evidence is preserved. Required web content, service tools, scoring software, and VM integration stay available.


<a id="s027"></a>

### S027 — Confirm the intended antivirus is active

🟦 **CHECK** — Desktop → **Windows Security → Virus & threat protection** if present. Core or no UI:

~~~powershell
Get-Command Get-MpComputerStatus -ErrorAction SilentlyContinue
Get-MpComputerStatus |
    Select-Object AMRunningMode,AMServiceEnabled,AntivirusEnabled,
        RealTimeProtectionEnabled,IsTamperProtected,AntivirusSignatureLastUpdated
Get-Service WinDefend -ErrorAction SilentlyContinue
Get-WindowsFeature '*Defender*'
~~~

**Expected:** the README-approved antivirus provides active protection. For active Defender, AntivirusEnabled and RealTimeProtectionEnabled should be `True`; AMRunningMode should indicate its intended active mode. Approved third-party antivirus can legitimately change Defender's role. A missing property on an older platform is not the same as `False`.

🟨 **FIX** — If Defender is the intended installed provider, correct a disabling policy in its winning GPO (**Windows Components → Microsoft Defender Antivirus**, called **Windows Defender Antivirus** on older templates): **Turn off Microsoft Defender Antivirus = Disabled**. Refresh policy and check status. If a required Defender feature was removed, use **Server Manager → Add Roles and Features → Features → Windows Defender Antivirus** only for the exact required feature/version and trusted source. Record any restart request.

Do not bypass tamper protection, change protected service registry permissions, remove approved competing antivirus or force passive-mode changes to make a status field green. Diagnose the displayed policy/provider instead.

🟩 **VERIFY** — Confirm active protection in the approved product and required server transactions still work.

↩️ **UNDO / RECOVERY** — Restore only the changed policy/feature if it caused a regression. [Defender on Windows Server](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows-server-configure).


<a id="s028"></a>

### S028 — Enable Defender real-time, cloud and unwanted-app protection

🟦 **CHECK** — only when Defender is the intended active provider:

~~~powershell
Get-MpPreference |
    Select-Object DisableRealtimeMonitoring,DisableBehaviorMonitoring,
        MAPSReporting,SubmitSamplesConsent,PUAProtection
~~~

🟨 **FIX** — **Windows Security → Virus & threat protection → Manage settings**: Real-time protection **On**, Cloud-delivered protection **On**, Automatic sample submission **On** when permitted. For locally managed settings:

~~~powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -DisableBehaviorMonitoring $false
Set-MpPreference -MAPSReporting Advanced
Set-MpPreference -SubmitSamplesConsent SendSafeSamples
Set-MpPreference -PUAProtection Enabled
~~~

Cloud/sample settings require the image's allowed connectivity and data policy. If the installed platform lacks a parameter, do not substitute a registry hack. Under a domain GPO, edit matching **Real-time Protection**, **MAPS**, and **Configure detection for potentially unwanted applications** policies instead.

🟩 **VERIFY** — Re-run Get-MpPreference and S027; disabled flags should be `False`, intended protections enabled. An accepted command alone does not overcome policy/tamper restrictions.

↩️ **UNDO / RECOVERY** — restore only the recorded changed preference if a required workload fails, then investigate its exact detection rather than excluding a whole drive. [Set-MpPreference reference](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference).


<a id="s029"></a>

### S029 — Remove an unauthorized Defender exclusion

🟦 **CHECK**

~~~powershell
Get-MpPreference |
    Format-List ExclusionPath,ExclusionProcess,ExclusionExtension,ExclusionIpAddress
~~~

**Look for:** unapproved whole-drive exclusions, user Downloads/Temp folders, an entire script/file extension or unknown executable. Confirm each against the README and required app's documented exclusions; server roles can have automatic exclusions.

🟨 **FIX** — **Windows Security → Manage settings → Exclusions → Add or remove exclusions** → select the **one confirmed unwanted entry** → Remove. Command alternative, choosing only the matching type:

~~~powershell
Remove-MpPreference -ExclusionPath 'EXACT_UNAUTHORIZED_PATH'
~~~

For a process or extension use `-ExclusionProcess` or `-ExclusionExtension` with the exact displayed value instead. If domain policy owns it, remove that one value from the owning GPO. Do not replace all exclusion lists.

🟩 **VERIFY** — The exact entry is gone after policy refresh; the required workload still functions.

↩️ **UNDO / RECOVERY** — `Add-MpPreference` with the original type/value restores a mistakenly removed legitimate exception. [Server exclusions](https://learn.microsoft.com/en-us/defender-endpoint/configure-server-exclusions-microsoft-defender-antivirus).


<a id="s030"></a>

### S030 — Update definitions and finish a quick scan

🟦 **CHECK** — Complete [S027](#s027) to confirm Defender is the intended active provider. Preserve the evidence required by any question before scanning/quarantine, and check the current protection/signature status.

🟨 **FIX** — after preserving evidence:

~~~powershell
Update-MpSignature
Start-MpScan -ScanType QuickScan -AsJob
~~~

Keep working on another low-risk check while the scan runs. A running job is not a finished scan. GUI alternative: **Windows Security → Protection updates → Check for updates**, then **Quick scan**.

🟩 **VERIFY**

~~~powershell
Get-MpComputerStatus |
    Select-Object AntivirusSignatureLastUpdated,QuickScanStartTime,QuickScanEndTime
Get-MpThreatDetection |
    Select-Object InitialDetectionTime,ThreatID,ActionSuccess,Resources
Get-Job
~~~

Check scan end time and **Protection history** / **Microsoft-Windows-Windows Defender/Operational** log. Resolve failed detections through the approved antivirus interface after evidence review. Do not spend the remaining window waiting for an unnecessary full-disk scan.

↩️ **UNDO / RECOVERY** — if a required file was quarantined, validate it with the README/vendor before restoring that exact item; do not turn off protection globally. [Start-MpScan](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan).


<a id="s059"></a>

### S059 — Uninstall a prohibited application

🟦 **CHECK** — Desktop → `appwiz.cpl` → match installed names/publishers to the README. Read-only inventory:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
    Where-Object DisplayName |
    Sort-Object DisplayName |
    Select-Object DisplayName,DisplayVersion,Publisher,UninstallString
~~~

🟨 **FIX** — Select the exact prohibited application → **Uninstall** → follow its publisher's uninstaller. Core: use the documented uninstaller for that exact app and inspect its executable/arguments first; do not execute every string from the registry. Preserve approved antivirus, remote management, role tools, runtimes, scoring and virtual-machine integration.

🟩 **VERIFY** — It is absent from the relevant installed-app list, its prohibited service/task/listener is gone, and required apps still work. Do not use `Win32_Product` for inventory; it can trigger MSI repair.

↩️ **UNDO / RECOVERY** — reinstall only a mistakenly removed legitimate app from its trusted installer and restore its saved configuration. [Microsoft's Win32_Product caution](https://learn.microsoft.com/en-us/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications).


<a id="s060"></a>

### S060 — Remove games/launchers without deleting system components

🟦 **CHECK** — Review **Programs and Features**, Start menu and user Downloads/Desktop for actual game titles or launchers prohibited by the README. Store/Appx support may be absent on Server/Core; that is normal. If available:

~~~powershell
if (Get-Command Get-AppxPackage -ErrorAction SilentlyContinue) {
    Get-AppxPackage -AllUsers | Select-Object Name,PackageFullName
} else {
    Write-Host 'Appx inventory unavailable on this installation; inspect normal installed/portable apps.'
}
~~~

🟨 **FIX** — Use the exact game's normal uninstaller or **Settings → Apps → exact game → Uninstall**. For a portable game, complete S063 and remove only its confirmed folder/files after evidence review. Do not uninstall all Appx packages, all “Xbox” components or every application without a familiar name.

🟩 **VERIFY** — The title/launcher is absent for the affected users and no prohibited startup/service remains. An all-users inventory does not imply a current-user uninstall removed every user's instance.

↩️ **UNDO / RECOVERY** — reinstall only a mistakenly removed required application from its trusted source; do not use blanket package re-registration.


<a id="s061"></a>

### S061 — Find and remove prohibited audio

🟦 **CHECK** — File Explorer → **View → Hidden items** and **File name extensions**. Review each relevant user's **Music, Downloads, Desktop**, plus **C:\Users\Public**. Paste this read-only profile search:

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp3','.wav','.flac','.m4a','.aac','.ogg' |
    Select-Object FullName,Length
~~~

🟨 **FIX** — Check each finding against the README, forensic evidence and required site/app content. Delete only the confirmed prohibited file:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_AUDIO_PATH' -Confirm
~~~

The confirmation is intentional; check the exact path before answering Yes. Preserve required application sounds/training material. Do not wildcard-delete every audio file on the disk.

🟩 **VERIFY** — Repeat the search for the affected folder and review its user's Recycle Bin for that same prohibited item. Search access errors can hide files; “no output” is not proof that unreadable profiles were checked.

↩️ **UNDO / RECOVERY** — recover a mistakenly removed legitimate file from a reviewed backup/Recycle Bin; direct PowerShell deletion does not normally send it to the Recycle Bin.


<a id="s062"></a>

### S062 — Find and remove prohibited video or media archives

🟦 **CHECK** — Review users' **Videos, Downloads, Desktop**, Public and any README-named folders.

~~~powershell
Get-ChildItem -Path 'C:\Users' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.mp4','.avi','.mkv','.mov','.wmv','.webm','.torrent' |
    Select-Object FullName,Length
~~~

🟨 **FIX** — Open only safe, necessary metadata/content to establish what a file is; do not run unknown executables disguised as videos. After preserving evidence, remove the **one confirmed prohibited file** with:

~~~powershell
Remove-Item -LiteralPath 'EXACT_PROHIBITED_VIDEO_OR_ARCHIVE_PATH' -Confirm
~~~

Inspect a named archive's listing through the normal archive viewer if needed; do not execute its contents. Keep required web uploads, training media and role data.

🟩 **VERIFY** — The exact file is absent; required content still loads; its reviewed Recycle Bin copy is handled if present.

↩️ **UNDO / RECOVERY** — use the original backup for a mistaken deletion. Do not empty everyone's Recycle Bin without reviewing its contents.


<a id="s063"></a>

### S063 — Identify prohibited portable tools and archives

🟦 **CHECK** — Start with the affected user's **Downloads/Desktop**, **C:\Users\Public** and the exact README-named location; avoid an unbounded whole-disk search during the first pass.

~~~powershell
$CPSearchFolder = Read-Host 'Full path of the specific folder to review'
Get-ChildItem -LiteralPath $CPSearchFolder -Recurse -Force -File -ErrorAction SilentlyContinue |
    Where-Object Extension -in '.exe','.msi','.ps1','.bat','.cmd','.vbs','.zip','.7z','.rar' |
    Select-Object FullName,Length,LastWriteTime
Get-AuthenticodeSignature -LiteralPath 'EXACT_EXECUTABLE_TO_INSPECT'
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
~~~

**Look for:** a README-banned hacking/remote-access tool, a clearly unauthorized installer or a payload tied to a confirmed bad startup/task/service. An unsigned script or archive alone is not proof of wrongdoing.

🟨 **FIX** — Preserve required evidence, disable its confirmed persistence through S066–S069, and delete only the identified prohibited file/folder. For a folder, inspect its contents first; only then use **Explorer → exact folder → Delete**. Do not delete all scripts, installers or administration tools.

🟩 **VERIFY** — Exact file/folder is absent and its process does not return. Approved role scripts and management tools still work.

↩️ **UNDO / RECOVERY** — restore only a mistakenly removed legitimate item from the recorded backup.


<a id="s064"></a>

### S064 — Remove unauthorized torrent or remote-control software

🟦 **CHECK** — Programs and Features plus service inventory:

~~~powershell
Get-Service |
    Where-Object DisplayName -match 'TeamViewer|AnyDesk|VNC|RustDesk|torrent' |
    Format-Table Name,DisplayName,Status
~~~

These names are review hints, not a verdict. Required remote-management/scoring software may be authorized; other products may not match this filter.

🟨 **FIX** — If prohibited, use its exact uninstaller (S059). For an orphaned confirmed unauthorized service, follow S037/S038; remove its exact unwanted startup/task/firewall rule only after recording it. Keep authorized RDP/WinRM and required support agents.

🟩 **VERIFY** — Product is absent, service is stopped/removed and associated listener is gone; fresh approved remote administration still works.

↩️ **UNDO / RECOVERY** — restore only the mistakenly removed approved product/configuration.


<a id="s065"></a>

### S065 — Fix browser policies, extensions and protection

🟦 **CHECK** — browser installed/used only: Edge → `edge://extensions` and `edge://policy`; record each suspicious extension's **ID**, name and policy owner. Settings → **Privacy, search and services → Security** → inspect **Microsoft Defender SmartScreen** and **Block potentially unwanted apps**, where available.

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\SOFTWARE\Policies\Microsoft\Edge\ExtensionInstallForcelist' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — Remove the **exact confirmed unauthorized extension** in edge://extensions. Enable SmartScreen and unwanted-app blocking when supported/required. For a forced extension, unauthorized proxy or search redirect:

1. Identify its exact policy/value and owning GPO using policy results; do not assume “managed” means malicious.
2. Edit that setting in the owner. For an unapproved locally planted registry value, **Registry Editor → exact parent key → File → Export**, then delete only the corresponding **value**, not the whole browser policy key.
3. Preserve required enterprise extensions, proxy, certificate and management settings. Updating a browser is different from changing the OS release.

🟩 **VERIFY** — edge://policy → **Reload policies**, restart the browser, check the extension/protection state and load required management sites.

↩️ **UNDO / RECOVERY** — restore the one saved setting/value if it was legitimate. [Edge policy reference](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies).


<a id="roles"></a>

## 5 · AD health and installed required roles (1:55–2:40)

First recheck AD health and dependencies. Then use only the role modules this image actually needs. Do not install an optional server role just to make a check run. Certificate/TLS and LDAP/NTLM/Netlogon changes are conditional work for an explicit requirement or confirmed finding; preserve their client-compatibility checks.


| Installed role / finding | Go to these cards |
|---|---|
| Always: DC health and service dependencies | [S052–S053](#s052), [S037–S041](#s037), [S088](#s088) |
| Required IIS / FTP | [S042–S046](#s042) |
| DNS on this DC | [S047–S049](#s047), [S085–S086](#s085) |
| DHCP on this DC | [S050–S051](#s050), [S087](#s087) |
| Required SMB/data shares | [S054–S056](#s054) |
| Specific certificate / TLS requirement | [S089–S090](#s089) |
| Specific LDAP / NTLM / Netlogon finding | [S081–S084](#s081) |


<a id="s052"></a>

### S052 — Recheck AD DS, DNS, SYSVOL, and replication health

Run this once before major policy/network changes and again after them. Use [DC004](#dc004) for the share/client test. A healthy score report does not replace a working domain transaction.

🟦 **CHECK**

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

🟨 **FIX** — Use the specific failed test and this table to choose a narrow correction. Keep the working console and record its original setting before changing anything.

| Finding | First useful action |
|---|---|
| DC/SRV name cannot resolve | Recheck [DC002](#dc002); confirm the required zone/records and DNS service. |
| Authentication errors accompanied by time skew | Recheck [DC005](#dc005); restore the intended source, not an arbitrary clock value. |
| A required service was changed to Disabled | Record its original mode/error and dependencies; undo the specific unauthorized service configuration through [S037–S038](#s037). Start it only after the cause is understood. |
| SYSVOL/NETLOGON missing or replication failing | Use the actual Directory Service/DFSR error; check DNS, time, connectivity, and disk space first. Do not fabricate shares or perform a forced authoritative restore. |
| Failure began just after your change | Restore that one setting, refresh policy if relevant, and repeat the failed client transaction. |

Do not use `Test-ComputerSecureChannel -Repair` on a DC: that cmdlet is for domain members and can produce misleading DC results. Do not seize FSMO roles, demote/promote, delete AD metadata, reset machine passwords, or roll back a replicated DC snapshot as a generic fix. [Microsoft `Test-ComputerSecureChannel` scope](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-computersecurechannel?view=powershell-5.1), [`dcdiag`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag), [`repadmin /replsummary`](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc835092(v=ws.11)).

🟩 **VERIFY** — repeat only the failed test and the affected domain transaction. If the cause needs an AD recovery operation outside the scenario, keep the exact finding in your notes and move on; repeated invasive repair attempts can destroy otherwise working scoring services.

↩️ **UNDO / RECOVERY** — Reverse only the exact recent DNS, time, policy, or service edit shown to have caused the regression. Do not use a broad AD restore, demotion, role seizure, or snapshot rollback as an undo button.


<a id="s053"></a>

### S053 — Confirm time still works after updates and policy refresh

🟦 **CHECK** — This is the verification pass for [DC005](#dc005), **not a second time configuration**.

~~~powershell
w32tm /query /source
w32tm /query /status
w32tm /query /configuration
~~~

🟩 **VERIFY** — Confirm the intended source/type survived the policy refresh or reboot and **Last Successful Sync Time** is recent. Test a fresh approved domain-client login. If you need to compare with the authorized source, substitute its real name at the prompt:

~~~powershell
$TimeCheckHost = Read-Host 'Approved time-source DNS name or IP to compare'
w32tm /stripchart /computer:$TimeCheckHost /samples:5 /dataonly
~~~

A timeout is a connectivity/source failure to investigate, not a measured zero offset. Follow the image's required time tolerance.

🟨 **FIX** — Use [DC005](#dc005) only if the source/type is wrong; otherwise leave it unchanged. For correction/undo, preserve the forest-root PDC versus other-DC distinction. [Microsoft time-tool reference](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

↩️ **UNDO / RECOVERY** — Use the recorded source/type and narrow recovery procedure in [DC005](#dc005). This verification pass should not replace a working time configuration.


<a id="s037"></a>

### S037 — Identify a service before changing it

🟦 **CHECK** — `services.msc` → double-click the service → record **Service name**, executable, Startup type, Log On account and Dependencies. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact service Name to inspect'
Get-CimInstance Win32_Service |
    Where-Object Name -eq $CPServiceName |
    Format-List Name,DisplayName,State,StartMode,StartName,PathName
Get-Service -Name $CPServiceName -RequiredServices
Get-Service -Name $CPServiceName -DependentServices
sc.exe qc $CPServiceName
~~~

🟨 **FIX** — Keep services needed by the README and dependencies. Examples include RPC, EventLog, BFE/MpsSvc, approved antivirus, scoring, DNS/DHCP, LanmanServer, WinRM and AD DS/KDC/Netlogon/DFSR/W32Time where applicable. A stopped trigger-start service is not automatically broken. “Manual” is not automatically insecure.

🟩 **VERIFY** — You know the exact service, why it is required or prohibited, and what stopping it would affect. This check changes nothing. Use S038 for a confirmed unauthorized service or S068 for a binary/permission problem.

↩️ **UNDO / RECOVERY** — This card inventories service state and dependencies. Use [S038](#s038) only for a confirmed unauthorized service; do not restart required AD services merely to complete this check.


<a id="s038"></a>

### S038 — Stop and disable one confirmed unauthorized service

🟦 **CHECK** — Complete S037 and preserve evidence. Record original Startup type, including **Automatic (Delayed Start)** if shown. Do not stop a dependency of a required service.

🟨 **FIX** — GUI: `services.msc` → exact service → **Stop** → confirm **Stopped** → Startup type **Disabled** → Apply. Command alternative:

~~~powershell
$CPServiceName = Read-Host 'Exact confirmed unauthorized service Name'
Get-Service -Name $CPServiceName -ErrorAction Stop
Stop-Service -Name $CPServiceName -ErrorAction Stop
Set-Service -Name $CPServiceName -StartupType Disabled -ErrorAction Stop
~~~

If stopping fails because of dependencies or protection, stop this check and investigate; do not add `-Force` blindly. Removing its owning prohibited application through its uninstaller is preferable to deleting service registry keys.

🟩 **VERIFY** — `Get-Service -Name $CPServiceName` reports Stopped; `sc.exe qc $CPServiceName` reports DISABLED; required transactions still work.

↩️ **UNDO / RECOVERY** — set the exact original Startup type in Services, then Start only if it was previously running. Restore delayed-start behavior when applicable.


<a id="s039"></a>

### S039 — Decide whether printing is needed; protect driver installation

🟦 **CHECK**

~~~powershell
Get-Service Spooler -ErrorAction SilentlyContinue
Get-WindowsFeature '*Print*'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — choose one branch:

| Printing requirement | Exact action |
|---|---|
| No required printing, print-to-PDF or application dependency | Services → **Print Spooler → Stop → Startup type: Disabled**. Core: `Stop-Service Spooler -ErrorAction Stop`, then `Set-Service Spooler -StartupType Disabled`. |
| Printing required | Keep Spooler and required queues; install applicable security updates and apply the driver policies below. |

For required printing, in the winning GPO → **Computer Configuration → Administrative Templates → Printers**:

- **Limits print driver installation to Administrators = Enabled**, where the installed template exposes it.
- **Point and Print Restrictions = Enabled**; **When installing drivers for a new connection** and **When updating drivers for an existing connection** = **Show warning and elevation prompt**. If restricting servers, enter every approved print-server FQDN.

Expected explicit registry values are `RestrictDriverInstallationToAdministrators=1`, `NoWarningNoElevationOnInstall=0`, `UpdatePromptSettings=0`. Missing values on an appropriately patched server can already use secure defaults; do not set them to zero indiscriminately.

🟩 **VERIFY** — Unneeded Spooler is stopped/disabled, or required printing succeeds and a standard user cannot silently install an arbitrary driver.

↩️ **UNDO / RECOVERY** — restore exact previous service/policy values if a required printing dependency was overlooked. [Microsoft driver policy and defaults](https://support.microsoft.com/en-us/servicing/os/windows/2021/08/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481).


<a id="s040"></a>

### S040 — Match installed roles/features to the README

🟦 **CHECK**

~~~powershell
Get-WindowsFeature | Where-Object Installed |
    Format-Table Name,DisplayName,InstallState -AutoSize
~~~

Desktop: **Server Manager → Manage → Remove Roles and Features** lets you inspect the same roles; cancel without removing anything until you have chosen an exact prohibited item.

🟨 **FIX** — Retain required role services, .NET/IIS dependencies, management tools, Hyper-V integration, AD components and scoring dependencies. An installed DNS role is not proof that the server is a DC; an installed RSAT tool is not a running server role. IIS/FTP, DNS, DHCP and SMB checks below apply to their actual workloads.

🟩 **VERIFY** — The required/prohibited list names exact feature IDs. Missing required roles are unresolved; do not label them N/A. Use S041/S088 only for a confirmed removable feature.

↩️ **UNDO / RECOVERY** — No feature is removed by this inventory. If a later removal breaks a role, restore only that identified dependency through [S041](#s041) and its saved configuration.


<a id="s088"></a>

### S088 — Recheck application dependencies before removing a role

🟦 **CHECK** — Required roles can depend on IIS/.NET, certificate services, database connectors, scheduled jobs, service identities and open ports even when they do not appear in the site's name. Use S040 and the actual app configuration to identify those connections.

🟨 **FIX** — For a specifically prohibited role service, follow S041's **WhatIf / removal-summary** procedure. On IIS, record websites, applications, virtual directories, app pools and bindings (S042) before touching the feature. Do not remove a shared runtime merely because one unwanted application used it.

🟩 **VERIFY** — Every required app still completes its client workflow and prohibited role service is absent.

↩️ **UNDO / RECOVERY** — reinstall only the mistaken removed dependency from its trusted source and restore its saved configuration. If you cannot identify a dependency within five minutes and it is not an explicit finding, mark it unresolved and continue.


<a id="s041"></a>

### S041 — Remove only a prohibited feature after a preview

🟦 **CHECK** — Record the installed feature and dependencies, application data, configuration and any required installation source for recovery. Do not use this to remove AD DS/promote/demote a DC.

🟨 **FIX** — preview first:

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

🟩 **VERIFY** — The selected feature is absent, remaining required roles pass their real tests, and any **RestartNeeded** is recorded.

↩️ **UNDO / RECOVERY** — reinstall only the exact removed feature with its trusted source and restore its saved configuration; feature reinstallation alone does not restore lost application data. [Feature removal](https://learn.microsoft.com/en-us/powershell/module/servermanager/uninstall-windowsfeature).


**IIS/FTP module — only if installed and required:** [S042 bindings](#s042), [S043 browsing/WebDAV](#s043), [S044 pool/permissions](#s044), [S045 logs/content](#s045), and [S046 FTP](#s046). Skip absent services; keep the required URL/authentication/transfer working.

<a id="s042"></a>

### S042 — Keep the right website, binding and authentication

🟦 **CHECK**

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

🟨 **FIX** — change only a known wrong value:

1. **Site → Bindings → select the wrong binding → Edit**. Enter the README hostname/IP/port. Preserve an intentional **All Unassigned** binding or host header if required. Match HTTPS certificate to the actual service name; use [S089](#s089).
2. **Site → Authentication**: public content may require **Anonymous Authentication = Enabled**. An internal Windows-authenticated site may require **Windows Authentication = Enabled** and Anonymous **Disabled**. Select the actual required model; do not turn authentication off indiscriminately.
3. For a confirmed unauthorized extra site, **Manage Website → Stop** first. Preserve its configuration/content until evidence review and dependency checks are complete.

🟩 **VERIFY** — From the required client, browse the **actual hostname/URL**, then authenticate and use the required page or app function. A localhost page or HTTP 200 from a default site does not prove the correct binding works. Command alternative for a simple public page:

~~~powershell
Invoke-WebRequest -Uri 'REQUIRED_FULL_URL' -UseBasicParsing |
    Select-Object StatusCode,StatusDescription
~~~

Do not disable certificate validation to pass the test.

↩️ **UNDO / RECOVERY** — restore the changed binding/authentication setting or restart the mistakenly stopped site. Use the AppCmd backup only if narrow recovery fails and you have accounted for all later IIS edits. [AppCmd configuration and backups](https://learn.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe).


<a id="s043"></a>

### S043 — Disable unwanted directory listings and WebDAV

🟦 **CHECK** — Select the exact required site/application → **Directory Browsing**. Expected **Disabled** unless the README explicitly needs listings. **WebDAV Authoring Rules** should be disabled/absent unless WebDAV is required.

🟨 **FIX** — GUI: **Directory Browsing → Disable**. If WebDAV is installed but unneeded for that site: **WebDAV Authoring Rules → Disable WebDAV**. For a required WebDAV workload, retain it and restrict its authoring rules to approved users and required Read/Write access.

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

🟩 **VERIFY** — Test a known directory without a default document: it must not list files. A normal index page still loading does not test listing. Check child applications/directories for explicit overrides and verify required uploads/WebDAV clients if applicable.

↩️ **UNDO / RECOVERY** — restore the one original setting at the same site/application scope. A configuration-lock error means the parent owns the setting; inspect that owner instead of unlocking every section. [Directory browsing](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/directorybrowse) · [WebDAV commands](https://learn.microsoft.com/en-us/iis/publish/using-webdav/how-to-configure-webdav-settings-using-appcmd).


<a id="s044"></a>

### S044 — Set a suitable app-pool identity and folder permissions

🟦 **CHECK** — IIS Manager → **Application Pools → exact pool → Advanced Settings → Process Model → Identity**. Expected a documented service identity, commonly **ApplicationPoolIdentity**; an ordinary web application should not run as a domain administrator. Record existing identity and dependencies first.

🟨 **FIX** — only if the app does not require its existing custom identity:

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

🟩 **VERIFY** — Recycle only the changed pool if needed, then test the actual application, authenticated features and permitted upload. Check the denied user cannot modify code. A site displaying 500/503 is a failure even if its ACL looks “secure.”

↩️ **UNDO / RECOVERY** — restore the exact former identity and changed ACE; do not reset a service password or all folder permissions. [IIS identities and access](https://learn.microsoft.com/en-us/troubleshoot/iis/understanding-identities).


<a id="s045"></a>

### S045 — Enable useful IIS logs and inspect web content

🟦 **CHECK** — IIS Manager → exact site → **Logging**. Record whether logging is enabled, its format, the directory, and selected fields. Check that the directory is protected and outside publicly served content.

🟨 **FIX** — Logging: choose Format **W3C** → choose a protected existing log directory → **Select Fields**. Keep **Date, Time, Client IP, User Name, Method, URI Stem, URI Query, HTTP Status, HTTP Substatus, Win32 Status, User Agent, Time Taken** where available → Apply. Enable logging in the Actions pane if disabled. Do not store logs in a publicly served folder.

🟦 **CHECK** — content: Use the physical paths from S042, including virtual directories and upload folders:

~~~powershell
Get-ChildItem -LiteralPath 'EXACT_PHYSICAL_WEB_FOLDER' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 50 FullName,Length,LastWriteTime
Get-FileHash -LiteralPath 'EXACT_FILE_TO_INSPECT' -Algorithm SHA256
Get-Content -LiteralPath 'EXACT_TEXT_SCRIPT_TO_INSPECT' -TotalCount 100
~~~

**Look for:** a file not belonging to the required site that provides command execution, accepts commands through request parameters, launches shells or downloads another program. ASPX/PHP/JS extensions, recent dates and unsigned code alone do not establish malware.

🟨 **FIX** — After evidence review, stop the exact confirmed unauthorized site's exposure or preserve the **one confirmed malicious file** at a new path in the protected backup/evidence folder, verify its hash and destination ACL, then delete its original web-served copy. Do not execute it. A move on the same NTFS volume can retain the old file ACL, so the destination folder alone does not prove the file is protected. Example for a required evidence copy:

~~~powershell
$CPWebEvidenceSource = Read-Host 'Exact confirmed malicious file path'
$CPWebEvidenceCopy = Join-Path $CPBackup ('web-evidence-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.bin')
Copy-Item -LiteralPath $CPWebEvidenceSource -Destination $CPWebEvidenceCopy -ErrorAction Stop
Get-FileHash -LiteralPath $CPWebEvidenceSource,$CPWebEvidenceCopy -Algorithm SHA256
icacls.exe $CPWebEvidenceCopy
~~~

Confirm matching hashes and no unapproved file access before `Remove-Item -LiteralPath $CPWebEvidenceSource -Confirm`. If the finding requires removal from the image, follow that requirement after recording permitted evidence; retaining a copy may not satisfy removal scoring. Merely renaming it in the web root leaves it exposed. [Copy/move ACL behavior](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/permissions-on-copying-moving-files).

🟩 **VERIFY** — Make a harmless client request and confirm a new matching entry in the site's configured log after its buffer flushes. Required site content works and the malicious URL no longer serves executable content.

↩️ **UNDO / RECOVERY** — restore only a mistakenly moved legitimate file with its original ACL; do not restore confirmed malware. [IIS log fields](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/logfile).


<a id="s046"></a>

### S046 — Secure required FTP and test its data connection

🟦 **CHECK** — IIS Manager → **Sites → exact FTP site**. Record **Bindings**, physical path, FTP Authentication, FTP Authorization Rules, FTP SSL Settings, FTP User Isolation and FTP Firewall Support.

🟨 **FIX** — choose settings to match the actual service:

| Page | Exact setting / decision |
|---|---|
| FTP Authentication | **Anonymous Authentication: Disabled** unless explicitly required; **Basic Authentication: Enabled** only for required authenticated access with the intended transport protection. |
| FTP Authorization Rules | Add **Specified users / roles or user groups** named in README; grant **Read**, plus **Write** only when needed. Remove the exact unauthorized **All Users**, anonymous or extra-user rule after approved access exists. |
| FTP SSL Settings | Select the valid service certificate. If encrypted FTP is required and clients support it, choose **Require SSL** for both control and data. **Allow SSL** still permits unencrypted connections. |
| FTP User Isolation | Preserve the required isolation model and user folder structure. Do not select a new mode without matching its directories. |
| Server-level FTP Firewall Support | Keep/set the approved **Data Channel Port Range**; site-level external address must match the required NAT setup, if any. Scope inbound TCP 21 and that exact passive range to approved clients. |

IIS FTP is **FTP/FTPS**, not SFTP. Do not replace the required protocol with another one. Changing the passive range can require restarting **Microsoft FTP Service**, which interrupts transfers; record settings and schedule that brief interruption.

🟩 **VERIFY** — Use the approved client and actual credentials to connect, list a directory and download a permitted file. If Write is required, upload and delete only your small test file. This tests the passive data channel; a successful TCP-21 connection alone does not. Verify anonymous/unapproved access is rejected and, when required, the client confirms encrypted control **and data**.

↩️ **UNDO / RECOVERY** — restore the changed auth rule, certificate, range or isolation setting and repeat the same transaction. [FTP SSL controls](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/ftpserver/security/ssl) · [passive port range](https://learn.microsoft.com/en-us/iis/configuration/system.ftpserver/firewallsupport).


**DNS module — only if this DC runs DNS:** [S047 records/forwarders](#s047), [S048 transfers](#s048), [S049 dynamic updates](#s049), [S085 recursion/AD requirements](#s085), and [S086 aging](#s086). These are one DNS review, not repeated rounds of the same edits.

<a id="s047"></a>

### S047 — Correct DNS records/forwarders without breaking AD DNS

🟦 **CHECK** — only when the DNS Server role is installed:

~~~powershell
Get-Service DNS
Get-DnsServerZone |
    Format-Table ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Get-DnsServerForwarder
Get-DnsClientServerAddress
~~~

**Expected:** required zones and records exist; approved forwarding servers are correct. This DC's network adapter queries the image's **internal AD DNS**, not a public resolver substituted to fix Internet access. A public authoritative DNS server and an internal AD DNS server have different recursion needs.

🟨 **FIX** — GUI: `dnsmgmt.msc` → server → **Properties → Forwarders → Edit**. Add the approved forwarder before removing an unauthorized entry. If a specific host record is wrong, **Forward Lookup Zones → exact zone → exact record → Properties** and correct the README-provided IP. Preserve SOA, NS, `_msdcs` and required SRV records; do not delete a zone.

**Command alternative for one known forwarder change:**

~~~powershell
Add-DnsServerForwarder -IPAddress 'APPROVED_FORWARDER_IP'
Remove-DnsServerForwarder -IPAddress 'CONFIRMED_UNAUTHORIZED_FORWARDER_IP'
~~~

These are two separate decisions; run only the needed line. Do not add an arbitrary public resolver or disable recursion on a DC/internal resolver that needs it.

🟩 **VERIFY** — from an approved client: replace each name/IP with real values.

~~~powershell
Resolve-DnsName -Name 'REQUIRED_INTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
Resolve-DnsName -Name 'ALLOWED_EXTERNAL_FQDN' -Server 'THIS_DNS_SERVER_IP'
~~~

Compare returned addresses to the expected ones. Also perform [DC002's SRV checks](#dc002) and a fresh authorized domain-client transaction.

↩️ **UNDO / RECOVERY** — restore the exact old record/forwarder if mistaken. [DNS server management](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones).


<a id="s048"></a>

### S048 — Restrict conventional DNS zone transfers

🟦 **CHECK** — `dnsmgmt.msc` → **Forward Lookup Zones / Reverse Lookup Zones → exact primary zone → Properties → Zone Transfers**. Repeat for each applicable primary zone in both branches. Note whether the README names any secondary DNS servers.

🟨 **FIX**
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

🟩 **VERIFY** — The zone transfer setting matches the selected branch; required secondary servers still update their zone and answer required names. Normal Resolve-DnsName success alone does not prove a transfer restriction.

↩️ **UNDO / RECOVERY** — restore prior permitted secondary IPs and transfer mode. [Transfer modes](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone).


<a id="s049"></a>

### S049 — Set the correct dynamic-update mode for this zone type

🟦 **CHECK** — `Get-DnsServerZone` → note **IsDsIntegrated** and **DynamicUpdate**, or DNS Manager → zone Properties → General.

| Zone type / requirement | Correct action |
|---|---|
| AD-integrated zone requiring domain registration | **Dynamic updates: Secure only** |
| Static zone with no required dynamic registration | **None**, when compatible with its documented clients |
| File-backed primary zone, including a workgroup server | **Secure only is unavailable.** Preserve required updates or choose None if clients do not need them. Do not join/promote the server to manufacture this option. |

🟨 **FIX** — for an AD-integrated primary zone only:

~~~powershell
$CPZone = Read-Host 'Exact AD-integrated primary zone name'
Get-DnsServerZone -Name $CPZone |
    Format-List ZoneName,ZoneType,IsDsIntegrated,DynamicUpdate
Set-DnsServerPrimaryZone -Name $CPZone -DynamicUpdate Secure
Get-DnsServerZone -Name $CPZone | Select-Object ZoneName,DynamicUpdate
~~~

🟩 **VERIFY** — An approved domain client can still register its intended record and resolve required names. If DHCP registers records, preserve its authorized DNS-update identity and test a real DHCP client renewal.

↩️ **UNDO / RECOVERY** — restore the original mode only when a required, documented client dependency was missed; investigate DNS registration permissions before weakening an AD zone. [Secure dynamic-update prerequisites](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone) · [dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update).


<a id="s085"></a>

### S085 — Keep AD DNS working while checking forwarders and recursion

**Only if DNS is installed on this DC.** First use [S047 inventory](#s047), [S048 zone transfers](#s048), and [S049 dynamic updates](#s049). These are the same DNS tasks, not another round of changes.

🟦 **CHECK**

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

🟨 **FIX** — forwarders — GUI: **Win+R → `dnsmgmt.msc` → select this server → right-click Properties → Forwarders → Edit**. Record the current entries; remove the confirmed unauthorized IP and add a missing approved one only if required. Click **OK → Apply**. Do not replace the entire list with a public resolver from an internet example.

🟨 **FIX** — recursion only for an explicitly authoritative-only configuration: DNS Manager → server **Properties → Advanced → Disable recursion (also disables forwarders)**. Read that label carefully: enabling this checkbox also prevents using forwarders. If domain clients require recursive resolution, leave recursion available with the intended network access restrictions.

🟩 **VERIFY** — on the actual DNS server:

~~~powershell
$DnsServerToTest = Read-Host 'This DNS server IP or fully qualified name'
Resolve-DnsName -Server $DnsServerToTest -Name ("_ldap._tcp.dc._msdcs." + $Domain.DNSRoot) -Type SRV
Resolve-DnsName -Server $DnsServerToTest -Name $ThisDC.HostName
~~~

Also resolve the README's required external/application hostname from a designated client, if applicable. Expect the intended addresses and working domain login. Do not count a cached application session as a DNS test.

↩️ **UNDO / RECOVERY** — restore the recorded single forwarder/recursion change. Keep TCP **and** UDP DNS working for approved clients; do not replace the DC's role-aware firewall rules with a “DNS only” port list, since AD also needs other protocols. [Microsoft DNS dynamic updates](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update), [DNS forwarding](https://learn.microsoft.com/en-us/windows-server/networking/dns/forwarding).


<a id="s086"></a>

### S086 — Inspect DNS aging without deleting live AD records

**Only if DNS is installed.** Scavenging removes eligible old dynamic records; it is not a safe way to “clean all unfamiliar names.” AD-integrated record deletion replicates to other DNS servers. Do not enable an immediate cleanup just to produce a change.

🟦 **CHECK** — the relevant zone:

~~~powershell
Get-DnsServerScavenging | Format-List *
$ZoneName = Read-Host 'Exact AD DNS zone name shown by Get-DnsServerZone'
Get-DnsServerZoneAging -Name $ZoneName | Format-List *
$RecordName = Read-Host 'One relative record name in that zone to inspect (for example, the actual DC host label)'
Get-DnsServerResourceRecord -ZoneName $ZoneName -Name $RecordName |
    Format-List HostName, RecordType, Timestamp, TimeToLive, RecordData
~~~

**Interpretation:** static records normally have a zero/no aging timestamp and are not eligible for scavenging. Dynamic DC locator/host records can legitimately have timestamps—**do not convert every DC record to static** or delete SRV records just because they are old. A powered-off but authorized client can still have a legitimate record.

🟨 **FIX** — if the README requires aging/scavenging: use its no-refresh interval, refresh interval, server scavenging interval, and authorized scavenging server. Compare them with DHCP leases, normal offline-client periods, and working dynamic updates first. There is no universal “7 days everywhere” value in this guide.

1. DNS Manager → **View → Advanced**.
2. Zone → **Properties → General → Aging**. Record the old state. Set **Scavenge stale resource records** and the exact required **No-refresh interval** / **Refresh interval**.
3. Server → **Properties → Advanced** → configure **Enable automatic scavenging of stale records** and its required interval on the intended scavenging server only.
4. Do not use **Age all records**, `dnscmd /ageallrecords`, or **Scavenge Stale Resource Records** to force immediate deletion. Enabling aging is not a reason to rewrite static records.

**If the task is one planted record instead:** record that exact record's name, type, value, TTL, and evidence; remove/correct only that confirmed record in DNS Manager. Never delete an entire AD zone, `_msdcs`, `_sites`, `_tcp`, or `_udp` folder to remove one false entry.

🟩 **VERIFY** — re-query the zone's aging settings and required DC host/SRV answers, then test a fresh client login. A successful scavenging run is not expected instantly; eligibility includes record age and server scheduling. If you only inspected and existing settings match the scenario, record **checked/no change**.

↩️ **UNDO / RECOVERY** — restore only the aging intervals/enabled state you changed. Turning scavenging off does **not** restore records already deleted; this is why the guide avoids forced cleanup. Restore a single mistakenly edited record only from its recorded authoritative data and repeat name resolution. [Microsoft aging/scavenging behavior](https://learn.microsoft.com/en-us/windows-server/networking/dns/aging-scavenging), [configuration procedure](https://learn.microsoft.com/en-us/windows-server/networking/dns/configure-aging-scavenging).


**DHCP module — only if installed and required:** [S050 scopes/options](#s050), [S051 AD authorization](#s051), and [S087 audit logs](#s087). Test a designated DHCP client; do not release the DC's static address.

<a id="s050"></a>

### S050 — Correct DHCP scope options and preserve reservations

🟦 **CHECK** — only for the installed, required DHCP Server role:

~~~powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue
$CPScope = Read-Host 'Exact ScopeId shown above, not a client address'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
Get-DhcpServerv4Reservation -ScopeId $CPScope
Get-DhcpServerv4ExclusionRange -ScopeId $CPScope
~~~

🟨 **FIX** — GUI: `dhcpmgmt.msc` → server → IPv4 → exact scope. Record address range, exclusions, reservations, leases, policies and options. In **Scope Options → Configure Options**:

| Option | Required value |
|---|---|
| **003 Router** | README gateway for this subnet |
| **006 DNS Servers** | Approved internal DNS IP(s) for domain clients; preserve every required redundant server |
| **015 DNS Domain Name** | Exact required DNS suffix |

🟨 **FIX** — Change only a wrong option at the level that actually supplies it. Server-wide options, scope policies and reservation options can affect/override what a client receives. Do not replace the scope, erase reservations, activate an unapproved second DHCP server or shrink a live range.

**Command alternative — example for scope DNS only:**

~~~powershell
Set-DhcpServerv4OptionValue -ScopeId $CPScope -DnsServer 'APPROVED_DNS_IP_1','APPROVED_DNS_IP_2'
Get-DhcpServerv4OptionValue -ScopeId $CPScope
~~~

Use only the real approved addresses; remove the second argument if there is only one. For the individual gateway/suffix use `-Router` or `-DnsDomain` with its exact README value instead. Save original values before changing.

🟩 **VERIFY** — On a **separate approved test client**, run `ipconfig.exe /renew`, then `ipconfig.exe /all`. Verify DHCP server, subnet, router, DNS servers and suffix, then test name resolution/network access. Do not release the server's address or disconnect your only management client to perform this test.

↩️ **UNDO / RECOVERY** — restore only the changed option at its original scope, then renew that test client again. [DHCP options](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverv4optionvalue) · [effective option levels](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue).


<a id="s051"></a>

### S051 — Check DHCP authorization only in an AD environment

**APPLIES:** Domain-based DHCP deployment. **Workgroup DHCP: mark AD authorization N/A** and use S050/service/client tests; do not try to add it to AD.

🟦 **CHECK**

~~~powershell
Get-DhcpServerInDC | Format-Table DnsName,IPAddress
Get-Service DHCPServer
~~~

Authorization entries can cover the forest; other legitimate DHCP servers need not be this image's server. Match entries against the authorized environment, not just whether you recognize the name.

🟨 **FIX** — DHCP console → right-click the **exact required server → Authorize**, using authorized directory permissions. Command alternative:

~~~powershell
Add-DhcpServerInDC -DnsName 'APPROVED_SERVER_FQDN' -IPAddress 'APPROVED_SERVER_IP'
~~~

To remove an **explicitly confirmed rogue authorization**, first record both its DNS name and IP, then:

~~~powershell
Remove-DhcpServerInDC -DnsName 'CONFIRMED_ROGUE_FQDN' -IPAddress 'CONFIRMED_ROGUE_IP'
~~~

Do not remove all other entries. An authorization removal does not by itself stop every non-Windows/rogue DHCP service.

🟩 **VERIFY** — Refresh authorization and DHCP console status, then obtain a valid lease/options from the approved server using S050. An entry in Get-DhcpServerInDC alone is insufficient.

↩️ **UNDO / RECOVERY** — use Add-DhcpServerInDC with the exact saved pair for a mistakenly removed legitimate authorization. [DHCP installation/authorization](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).


<a id="s087"></a>

### S087 — Enable DHCP audit logging when this DC also runs DHCP

**Skip if DHCP is not installed/required.** Use [S050 scope/options/reservations](#s050) and [S051 authorization](#s051) once. A DHCP server in an AD domain must have its intended AD authorization; do not deauthorize a required server or add a second server because its name looks unfamiliar.

🟦 **CHECK**

~~~powershell
Get-WindowsFeature DHCP
Get-Service DHCPServer
Get-DhcpServerAuditLog | Format-List *
Get-DhcpServerInDC
~~~

If the role is absent, stop this card instead of installing it. If the required role exists but its service is stopped, inspect why through [S037](#s037). Missing permission or an unavailable DHCP management module is an error to resolve, not proof that no authorized server exists.

🟨 **FIX** — GUI: **Win+R → `dhcpmgmt.msc`** → expand this server → right-click **IPv4 → Properties → General → Enable DHCP audit logging** → **Apply**. In **Advanced**, inspect the **Audit log file path**; retain the existing approved writable path unless it is a confirmed finding. IPv6 has separate configuration if the image uses DHCPv6.

**PowerShell alternative for enabling the same audit logging:**

~~~powershell
Set-DhcpServerAuditLog -Enable $true
Get-DhcpServerAuditLog | Format-List *
~~~

🟩 **VERIFY** — `Enable` is **True** and its path exists with sufficient free space. Default IPv4 audit files are usually under `%windir%\System32\dhcp` with names like `DhcpSrvLog-*.log`; use the **actual configured path** rather than assuming it. Inspect recent records after an authorized client obtains/renews a lease. Use that designated **DHCP client**, not `ipconfig /release` or `/renew` on the statically addressed DC. Confirm the client receives the intended address, gateway, and internal DNS options.

Do not clear audit logs, delete the DHCP database/leases, reset the scope, or grant Everyone write access to the log folder. A full disk or logging threshold can prevent new records even when the checkbox is enabled.

↩️ **UNDO / RECOVERY** — restore only the original logging flag/path if your change caused a confirmed problem. Keep a required logging policy enabled and fix its path/space issue rather than hiding the symptom. [Microsoft `Set-DhcpServerAuditLog`](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/set-dhcpserverauditlog?view=windowsserver2022-ps), [AD authorization](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).


**File-service module:** [S054 required shares](#s054), [S055 share permissions](#s055), and [S056 NTFS permissions](#s056). Use [DC004](#dc004) for SYSVOL/NETLOGON health; these ordinary data-share procedures are not an AD recovery recipe. SMB protocol checks follow in category 6.

<a id="s054"></a>

### S054 — Keep required shares and reject unintended guest access

🟦 **CHECK**

~~~powershell
Get-SmbShare | Format-Table Name,Path,Description,Special
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol,EnableSMB2Protocol,RequireSecuritySignature
Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,RequireSecuritySignature
~~~

**Expected:** keep required data shares and system shares **ADMIN$, C$, IPC$**, plus **SYSVOL/NETLOGON** on a DC. A dollar suffix makes a share hidden, not automatically malicious. SMB2/3 stay enabled. Use [S025](#s025) to verify the domain RID-501 Guest account and its domain-root policy. Do not apply standalone local-account sharing settings to this DC.

🟨 **FIX** — unauthorized data share only: `fsmgmt.msc` → **Shares → exact share → Stop Sharing**. This removes access through that share name without deleting its folder. Record path, description and all share permissions first; do not target system/AD shares.

For this server acting as an **SMB client**, reject unintended insecure guest logons:

~~~powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $false -Force
~~~

Domain GPO equivalent: **Administrative Templates → Network → Lanman Workstation → Enable insecure guest logons = Disabled**. This is an **outbound client setting**; it is not a server-side substitute for Guest/account/share permissions. There is no `Set-SmbServerConfiguration -EnableGuestAccess` procedure here.

🟩 **VERIFY** — Required authenticated share access works; unauthorized share is absent; an unapproved account cannot access protected data.

↩️ **UNDO / RECOVERY** — recreate only a mistakenly removed share through **New Share**, using saved path/name and exact previous permissions; do not recreate with Everyone Full Control. [SMB guest behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/enable-insecure-guest-logons-smb2-and-smb3).


<a id="s055"></a>

### S055 — Give each share only its required users and access

🟦 **CHECK**

~~~powershell
$CPShare = Read-Host 'Exact required share Name from Get-SmbShare'
Get-SmbShare -Name $CPShare | Format-List Name,Path,Description
Get-SmbShareAccess -Name $CPShare
~~~

🟨 **FIX** — GUI: `fsmgmt.msc` → Shares → exact data share → **Properties → Share Permissions**. **Add** approved users/groups first, select **Read** for readers or **Change** for users who must write, then remove the exact excessive grant. Retain required administrator/service access. A deliberately broad share ACL may rely on restrictive NTFS permissions; inspect S056 before changing it.

**Command alternative — replace identities using one backslash:**

~~~powershell
Grant-SmbShareAccess -Name $CPShare -AccountName 'DOMAIN\ApprovedReaders' -AccessRight Read -Force
~~~

Use the real approved domain identity, with one backslash. If needed, separately grant a real approved writer **Change**. After approved access is verified, remove one unapproved allow:

~~~powershell
Revoke-SmbShareAccess -Name $CPShare -AccountName 'EXACT_UNAPPROVED_PRINCIPAL' -Force
Get-SmbShareAccess -Name $CPShare
~~~

🟩 **VERIFY** — In a fresh session as an approved ordinary user, read/write only as intended. Test an existing unapproved account without provoking lockout. NTFS and share permissions both apply; broad Deny entries can override legitimate group access.

↩️ **UNDO / RECOVERY** — restore that principal's original Read/Change/Full permission with Grant-SmbShareAccess, or remove only the new grant if it was incorrect. [Grant](https://learn.microsoft.com/en-us/powershell/module/smbshare/grant-smbshareaccess) · [revoke](https://learn.microsoft.com/en-us/powershell/module/smbshare/revoke-smbshareaccess).


<a id="s056"></a>

### S056 — Correct NTFS permissions on the actual share folder

🟦 **CHECK** — Use the share's **Path**, not an assumed drive. Folder **Properties → Security → Advanced → Effective Access → Select a user**: choose an approved reader, writer and relevant unapproved account.

~~~powershell
$CPSharePath = (Get-SmbShare -Name $CPShare -ErrorAction Stop).Path
Get-Acl -LiteralPath $CPSharePath | Format-List Owner,AccessToString
icacls.exe $CPSharePath
~~~

🟨 **FIX** — exact GUI procedure:

1. **Advanced Security → Add → Select a principal** → enter approved group → **Check Names**.
2. Choose **Allow** and required scope, normally **This folder, subfolders and files**. Readers: **Read & execute / List folder contents / Read**. Writers: **Modify**. Keep SYSTEM/Administrators and documented service identities.
3. Apply approved access before removing an unwanted **Write / Modify / Full Control** entry.
4. If the bad permission is inherited, use **Inherited from** to locate its parent. Change that parent only when its scope is authorized. For a specifically isolated data folder, **Disable inheritance → Convert inherited permissions into explicit permissions**, then remove only the bad entry while keeping all required entries.

Do not apply `icacls /reset /T`, change an entire drive/Windows tree, or remove every inherited permission. Keep SYSVOL/NETLOGON ACLs out of this ordinary data-share procedure; diagnose those required shares with [DC004](#dc004) and [S052](#s052).

🟩 **VERIFY** — Fresh real read/write tests through `\\SERVER\SHARE`; the ordinary user cannot write to read-only data. Effective Access is a useful preview but actual access also depends on share ACLs and current logon tokens.

↩️ **UNDO / RECOVERY** — restore the exact changed ACE/inheritance decision from the recorded ACL; preserve other fixes. [NTFS permission command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).


**Certificates/TLS — conditional:** use [S089](#s089)/[S090](#s090) for a required service or specific finding. Do not start an untested TLS migration to fill spare checklist boxes.

<a id="s089"></a>

### S089 — Correct the service certificate and its private-key access

🟦 **CHECK** — `certlm.msc` → **Personal → Certificates**. Inspect subject/SAN hostname, issuer/trust, validity dates, Server Authentication purpose, thumbprint and private-key presence.

~~~powershell
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject,Issuer,Thumbprint,NotAfter,HasPrivateKey,EnhancedKeyUsageList
netsh.exe http show sslcert
~~~

HTTP.sys bindings do not inventory every RDP/LDAPS/application certificate. Use the actual service's binding and the certificate seen by its client.

🟨 **FIX** — Renew/import the approved certificate using its intended CA/enrollment process, then change only the required binding. For IIS: **site → Bindings → https → Edit → SSL certificate**; verify hostname/SNI/port remain correct.

For private-key ACLs: **certificate → All Tasks → Manage Private Keys** → retain SYSTEM, Administrators and the exact required service identity with appropriate access, normally **Read** for the service. Remove only an unapproved ordinary user's grant. If the key is missing, hardware-backed or has no Manage Private Keys option, use its provider/enrollment process rather than editing random files under Crypto.

🟩 **VERIFY** — A new HTTPS/RDP/LDAPS connection from an approved client sees the intended hostname, valid dates/trust chain and successful authentication/transaction. Do not click through a certificate error and count it fixed.

↩️ **UNDO / RECOVERY** — preserve the previously bound certificate until the replacement works; restore its exact binding if needed. Do not delete a trusted root, private key or in-use certificate just because its name is unfamiliar. [Certificate stores](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/certificate-stores) · [IIS SSL configuration](https://learn.microsoft.com/en-us/iis/manage/configuring-security/how-to-set-up-ssl-on-iis).


<a id="s090"></a>

### S090 — Disable a legacy TLS protocol only after client compatibility is known

**APPLIES:** Explicit protocol finding or spare time after required services work. Do not spend the final recovery window on an untested TLS migration.

🟦 **CHECK**

~~~powershell
$CPSchannel = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
Get-ChildItem -LiteralPath $CPSchannel -Recurse -ErrorAction SilentlyContinue |
    ForEach-Object { Get-ItemProperty -LiteralPath $_.PSPath }
~~~

Missing keys mean **OS defaults**, not “disabled.” TLS 1.2 is supported throughout this guide's versions; TLS 1.3 begins with **Server 2022** and cannot be added to Server 2016/2019 through registry values. Inspect required IIS, FTPS, LDAPS, .NET and management clients before disabling their older protocol.

🟨 **FIX** — worked example: disable TLS 1.0 for incoming Schannel connections only:, after proving required clients can use a newer protocol:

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

🟩 **VERIFY** — After restart, every required client completes its real TLS service transaction. When an approved protocol test tool is available, confirm the intended legacy handshake fails and the modern handshake succeeds. Without a protocol-specific test, record “configured; protocol rejection not independently tested.” Applications using their own TLS library may not follow Schannel.

↩️ **UNDO / RECOVERY** — Restore the exact old values, or remove only values you created when they were originally absent, then restart as required. Importing a .reg export does not remove new values that were absent from it. [Schannel registry behavior](https://learn.microsoft.com/en-us/windows-server/security/tls/tls-registry-settings) · [version support](https://learn.microsoft.com/en-us/windows/win32/secauthn/protocols-in-tls-ssl--schannel-ssp-).


**Domain authentication protocols — conditional:** [S081 signing](#s081), [S082 channel binding](#s082), [S083 NTLM](#s083), and [S084 Netlogon](#s084) retain separate version and client-dependency checks. Query first; change only the intended compatible setting.

<a id="s081"></a>

### S081 — Require LDAP signing only with the correct version and client checks

**When to use:** the README requires signing or you have a confirmed weak signing configuration and can test all required LDAP-dependent services. Do not confuse LDAP signing with blocking TCP 389 or forcing every application to LDAPS. Signing is an authentication/session protection requirement; the domain still needs its directory service.

🟦 **CHECK** — current policy, version, and recent events:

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

🟨 **FIX** — after required clients support the intended setting: GPMC → the owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options**. On the legacy policy select **Define this policy setting → Require signing**. On 2025, use **Domain controller: LDAP server signing requirements enforcement → Enabled** for explicit enforcement; when that policy is **Disabled**, the legacy policy determines behavior. Keep an existing effective stronger requirement.

Run `gpupdate /target:computer /force`. Query the resultant GPO again. For the legacy setting, `LDAPServerIntegrity = 2` represents Require signing, but on 2025 also inspect the enforcement policy.

🟩 **VERIFY** — actual behavior: from a required client/application, perform its normal authenticated directory query and dependent transaction; then test a fresh domain login and SYSVOL. An open port, a successful ping, or a logged-in ADUC session alone does not verify the application's bind compatibility. Use the current event messages to identify any newly rejected client.

↩️ **UNDO / RECOVERY** — restore the exact changed signing policy in the same GPO and refresh if your change broke a required client. Do not globally disable signing to hide an unrelated DNS/certificate error. Fixing every client may exceed the remaining round time; retain the documented intended configuration and record an unresolved dependency instead of guessing.


<a id="s082"></a>

### S082 — Inspect LDAP channel binding separately from signing

Channel binding connects TLS authentication to its TLS session for applicable **SASL** authentication (such as Kerberos/NTLM). It does not turn a simple LDAP bind into that protection. A working LDAPS port/certificate is not proof that a required application sends valid channel-binding tokens. [Microsoft channel-binding overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-channel-binding).

🟦 **CHECK**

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

🟨 **FIX** — only for the scenario's intended protection with required-client compatibility checked: back up the owning DC GPO → **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Domain controller: LDAP server channel binding token requirements** → check **Define this policy setting** → choose the required value → **Apply**. **Always** is the enforcing choice; use it only when that required behavior and the required applications are supported. Do not downgrade an already working Always configuration to When supported. If this option is missing on an old/unpatched image, inspect its build and official update guidance; do not invent a registry-only policy workaround.

Run `gpupdate /target:computer /force`. Microsoft documents that this policy does not require a device restart. Test the required application using its actual TLS hostname, trusted certificate chain, and authentication method.

🟩 **VERIFY** — inspect resultant policy and run a new application bind/query. Event **3039** indicates a CBT validation problem; **3040/3041** concern unprotected binds/configuration. Newer **3074/3075** diagnostics depend on update level and diagnostic logging; their absence is not a universal pass. Use the time-limited logging procedure in [S081](#s081) only when needed, then restore its original value.

↩️ **UNDO / RECOVERY** — restore the one changed policy to its recorded state and repeat the same application test. Do not remove the required TLS certificate or disable TLS to work around CBT. [Microsoft policy values/restart behavior](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/domain-controller-ldap-server-channel-binding-token-requirements), [LDAP update/event reference](https://support.microsoft.com/en-us/servicing/os/windows/2020/02/2020-2023-and-2024-ldap-channel-binding-and-ldap-signing-requirements-for-windows-kb4520412).


<a id="s083"></a>

### S083 — Distinguish NTLMv2 settings from a domain-wide NTLM ban

🟦 **CHECK**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' |
    Select-Object LmCompatibilityLevel, NoLMHash
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' |
    Select-Object AuditReceivingNTLMTraffic, RestrictReceivingNTLMTraffic, RestrictSendingNTLMTraffic
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters' |
    Select-Object AuditNTLMInDomain, RestrictNTLMInDomain
~~~

Also read resultant GPO values. Blank properties are “not explicitly present here,” not proof that NTLM is disabled.

🟨 **FIX** — only for a confirmed requirement and compatible required clients:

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

🟩 **VERIFY** — new domain-client logon, required file shares, service startup, and every application whose authentication is affected. A four-hour window with no audit events cannot prove a domain-wide NTLM shutdown is safe. Make a deny-policy change only for an explicit scenario requirement with its allowed exceptions and client tests understood.

↩️ **UNDO / RECOVERY** — restore the exact changed setting/exceptions in the source GPO, refresh, and repeat the failed transaction. Do not drop every authentication option to its weakest value.


<a id="s084"></a>

### S084 — Verify Netlogon secure RPC and remove only confirmed bad exceptions

🟦 **CHECK** — updates and recent Netlogon events:

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, InstalledOn
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='NETLOGON'; Id=5827,5828,5829,5830,5831; StartTime=(Get-Date).AddDays(-1)} -MaxEvents 30 |
    Select-Object TimeCreated, Id, Message
~~~

Follow [S031 updates](#s031) for the approved current security updates. A `Get-HotFix` list alone does not prove every relevant fix is installed; use the correct OS build/update history and cumulative update documentation. Do not copy a fixed 2020 KB number onto every Server release.

In the source DC GPO, open **Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Domain controller: Allow vulnerable Netlogon secure channel connections**. Inspect every listed account/group and any nested membership. This is an **exception list**, not a setting that should be enabled for all computers.

**Version detail:** updates from **February 9, 2021 onward** enforce the CVE-2020-1472 secure-RPC behavior regardless of the old `FullSecureChannelProtection` toggle. Adding that old DWORD is not a replacement for patching. Explicit vulnerable-channel exceptions can still weaken protection. **5827/5828** identify denied vulnerable connections; **5830/5831** identify allowed exceptions. **5829** belongs to the older initial deployment phase, so its absence on current systems is expected. [Microsoft's Netlogon deployment/event reference](https://support.microsoft.com/en-us/servicing/os/windows-server/2020/10/how-to-manage-the-changes-in-netlogon-secure-channel-connections-associated-with-cve-2020-1472).

🟨 **FIX** — after backup, remove only a confirmed unauthorized exception from that policy. If a required legacy device appears, record it and follow the README's approved compatibility requirement; update/fix that client before removing an exception that it still needs. Do not add broad Everyone/Domain Computers exceptions or disable Netlogon to suppress errors.

🟩 **VERIFY** — refresh policy; perform a new required client/domain transaction and review any newly generated events. No event is not a patch-attestation check. Keep Netlogon, KDC, DNS, and AD DS functioning.

↩️ **UNDO / RECOVERY** — restore only the exception you changed if it was required and authorized. Do not set a forest-wide weak exception as a troubleshooting shortcut.


<a id="firewall"></a>

## 6 · Firewall, remote access and compatible SMB (2:40–3:05)

Work from the retained VM console. Preserve AD role rules and required IPv4/IPv6 paths; test a new actual connection from the permitted management/client machine after each relevant change.


<a id="s033"></a>

### S033 — Enable all firewall profiles without losing required traffic

🟦 **CHECK** — from the VM console:

~~~powershell
Get-NetConnectionProfile | Format-Table InterfaceAlias,NetworkCategory
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,AllowInboundRules,AllowLocalFirewallRules
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
    Select-Object Name,DisplayName,Action,Profile
~~~

**Expected:** Domain, Private and Public firewall profiles are **On**. Inbound defaults to **Block** with scoped allows for required services. Keep a working stricter outbound policy; **Allow outbound** is only the usual example when no stricter requirement exists. A domain machine unexpectedly using Public needs its DNS/domain connectivity fixed, not its network forcibly relabeled.

🟨 **FIX** — GUI: `wf.msc` → right-click **Windows Defender Firewall with Advanced Security** → **Properties** → each profile tab → **Firewall state: On**, **Inbound connections: Block (default)**. Do **not** choose **Block all connections**, which also blocks allowed services. Confirm the active profile contains required management/service allows before applying.

**Command alternative for locally owned profiles:**

~~~powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
~~~

If **AllowInboundRules = False**, a “block all” override can still suppress required allows even when DefaultInboundAction is Block. In the actual owner, change the affected profile to **Block (default)** instead of **Block all connections**; for a locally owned profile, use `Set-NetFirewallProfile -Profile 'ACTUAL_PROFILE' -AllowInboundRules True` after confirming its required rules. Replace ACTUAL_PROFILE with Domain, Private or Public from the inventory.

If **AllowLocalFirewallRules = False**, domain policy is excluding local rules. Put the required allow in the authorized owning GPO; do not enable local merging as a shortcut.

If a required allow rule is absent, `wf.msc` → **Inbound Rules → New Rule → Custom** → select exact program/service → exact protocol/port → **Scope: approved client IPs/subnets** → **Allow the connection** → actual required profiles → descriptive name. Select **Predefined** instead when the installed server role provides its own appropriate rules. AD requires multiple service ports; retain its role rules and the [DC004](#dc004)/[S052](#s052) domain tests instead of allowing only DNS/LDAP.

🟩 **VERIFY** — Requery **ActiveStore**. Open new authorized RDP/WinRM sessions and test every required service from its client. An existing connected session can conceal a new-connection failure.

↩️ **UNDO / RECOVERY** — From the console, restore the one profile value or allow rule you just changed. Do not reset the whole firewall or disable every profile. [Firewall configuration](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure) · [profile command](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile).


<a id="s034"></a>

### S034 — Remove one unauthorized firewall exposure

🟦 **CHECK** — In `wf.msc` → **Inbound Rules**, examine enabled **Allow** rules with all programs, all ports, all remote addresses or an unexpected program. “Any” alone is not proof of a bad rule; required domain services may need broad port ranges.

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

🟨 **FIX** — If the entire rule is confirmed unauthorized and locally owned:

~~~powershell
Disable-NetFirewallRule -Name $CPRuleName
~~~

If a required service merely has excessive scope, edit **that rule → Properties → Scope → Remote IP address → These IP addresses** and add all approved IPv4/IPv6 client addresses/subnets before removing **Any**. Do not change `LocalAddress` when you mean client addresses. For a GroupPolicy source, edit that exact rule in the identified winning GPO; a local disabled copy cannot cancel a domain allow.

🟩 **VERIFY** — Repeat the ActiveStore/filter queries; test an allowed client and, if available, a known unapproved source. Required traffic works and the unwanted exposure is gone.

↩️ **UNDO / RECOVERY** — `Enable-NetFirewallRule -Name $CPRuleName` for the locally disabled rule, or restore the original scope in its actual owner. [Rule source/effective policy](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule).


<a id="s035"></a>

### S035 — Set RDP access and require NLA when RDP is needed

🟦 **CHECK**

~~~powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' |
    Select-Object fDenyTSConnections
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
    Select-Object UserAuthentication,SecurityLayer,PortNumber
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services' -ErrorAction SilentlyContinue
~~~

🟨 **FIX** — Desktop: `SystemPropertiesRemote.exe` → **Remote**.

| README requirement | Select |
|---|---|
| RDP required | **Allow remote connections to this computer**, and **Allow connections only from computers running Remote Desktop with Network Level Authentication** |
| RDP explicitly unnecessary/prohibited and console works | **Don't allow remote connections to this computer** |

For required RDP, **Select Users** → remove only unapproved members; add only the exact approved RDP user/group. Administrators can already have access through their rights. Use [S013–S014 privileged groups](#s013) and [S024 user rights](#s024), including **Allow/Deny log on through Remote Desktop Services**; a Deny right wins over Allow. On a DC, do not grant ordinary domain users access merely to test RDP.

**Locally owned Core alternative — required RDP only, after [S026](#s026) confirms no owning domain GPO:**

~~~powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication -Value 1
~~~

If prohibited instead, set only `fDenyTSConnections` to `1` from the console. Domain GPO equivalents are under **Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections / Security**: **Allow users to connect remotely by using Remote Desktop Services** and **Require user authentication for remote connections by using Network Level Authentication**. Preserve required certificates and compatible TLS settings.

🟩 **VERIFY** — Apply policy, inspect the effective settings and [firewall scope](#s034), then use `mstsc.exe` from the approved client for a **new actual login**. Required account succeeds; unauthorized account is denied without repeated bad-password attempts.

↩️ **UNDO / RECOVERY** — restore the single setting/membership/rule from the console. Never change RDP while it is your only working management path. [Remote Desktop access](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access).


<a id="s036"></a>

### S036 — Secure WinRM without breaking required management

🟦 **CHECK** — WinRM is used by PowerShell remoting and server-management tools:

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

🟨 **FIX** — when locally managed and no required exception:

~~~powershell
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $false
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $false
~~~

In a GPO, use **Windows Components → Windows Remote Management (WinRM) → WinRM Service** → **Allow unencrypted traffic = Disabled**, **Allow Basic authentication = Disabled**. Scope the actual WinRM firewall rules to approved management clients using S034. Do not change `TrustedHosts` to `*` or turn off authentication to solve a connection problem. Retain a required HTTPS listener/certificate.

An empty TrustedHosts list is normal for domain Kerberos use. Preserve the approved management client's intended configuration; a DC is not a workgroup server. If WinRM is explicitly prohibited, confirm Server Manager/automation does not require it; then from the console stop **Windows Remote Management** in `services.msc`, set Startup type **Disabled**, and disable only its identified local inbound rules.

🟩 **VERIFY** — domain example from the approved management client, using the actual FQDN:

~~~powershell
$CPSession = New-PSSession -ComputerName 'SERVER_FQDN' -Credential (Get-Credential) -ErrorAction Stop
Invoke-Command -Session $CPSession -ScriptBlock { hostname.exe; whoami.exe }
Remove-PSSession $CPSession
~~~

For a required existing HTTPS endpoint, add `-UseSSL` to New-PSSession and use its certificate-matching hostname. Do not bypass certificate validation. `Test-WSMan` alone only proves a service responds.

↩️ **UNDO / RECOVERY** — restore the precise previous authentication value, service startup mode or firewall rule and repeat the actual session. [WinRM security](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/winrm-security) · [WinRM settings](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management).


<a id="s057"></a>

### S057 — Require SMB signing in the required direction

🟦 **CHECK**

~~~powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
~~~

**Expected:** signing required where the README/security policy calls for it and required peers support it. **Server** controls inbound connections; **Client** controls outbound connections. Defaults vary by version, server role and policy; do not assume a fresh Server 2025 default matches an upgraded image.

🟨 **FIX** — In Security Options, set the relevant **Microsoft network server: Digitally sign communications (always)** and/or **Microsoft network client: Digitally sign communications (always)** to **Enabled**. Locally managed alternatives:

~~~powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
~~~

Run each line only after verifying the corresponding required clients/servers support it. Preserve already-required signing. Do not solve a guest/legacy failure by automatically disabling signing.

🟩 **VERIFY** — Requery both effective settings, establish a **new** connection from each required client, and test its file operation. On a compatible Windows client, `Get-SmbConnection | Format-List *` shows connection details, including Signed where that version exposes it. A previously open connection is insufficient.

↩️ **UNDO / RECOVERY** — restore only the original direction/value if a documented required dependency was missed, then resolve compatibility. [SMB signing directions and version behavior](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing).


<a id="s058"></a>

### S058 — Disable SMB1 while retaining SMB2/3

🟦 **CHECK**

~~~powershell
Get-WindowsFeature -Name FS-SMB1
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSMB2Protocol
~~~

🟨 **FIX** — no required legacy dependency: turn off the SMB1 server component:

~~~powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
~~~

If **FS-SMB1** is installed and unneeded, use S041 to preview/remove that feature. Turning off the server protocol alone does not remove every SMB1 client component. Keep **EnableSMB2Protocol = True**; disabling SMB2 also affects SMB3.

🟩 **VERIFY** — Server setting is False, optional feature removal is complete after any requested restart, and new SMB2/3 connections access all required shares.

↩️ **UNDO / RECOVERY** — restore only a mistakenly removed documented legacy dependency and record why it is still required; do not enable all old protocols. [SMB protocol detection/removal](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3).


<a id="s075"></a>

### S075 — Disable LLMNR after confirming proper DNS works

🟦 **CHECK** — Resolve required server/share names normally first. In the winning GPO → **Administrative Templates → Network → DNS Client → Turn off multicast name resolution**.

🟨 **FIX** — Set that policy to **Enabled**. The wording is inverted: enabling “Turn off…” disables LLMNR.

For a locally owned Core setting only, after [S026](#s026) confirms no domain GPO owns it:

~~~powershell
$CPDNSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient'
New-Item -Path $CPDNSPolicy -Force | Out-Null
New-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast -PropertyType DWord -Value 0 -Force | Out-Null
Get-ItemProperty -Path $CPDNSPolicy -Name EnableMulticast
~~~

🟩 **VERIFY** — Policy results show Enabled / effective value **0**; required FQDN and intended short-name access still work. Fix a missing DNS record/suffix rather than relying on fallback name resolution.

↩️ **UNDO / RECOVERY** — restore the original one policy/value if a documented requirement depends on LLMNR. [DNS Client policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient).


<a id="s076"></a>

### S076 — Disable NetBIOS only on a compatible interface

🟦 **CHECK** — Legacy applications/WINS can require NetBIOS. Inventory:

~~~powershell
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
~~~

Values: **0 = DHCP/default**, **1 = Enabled**, **2 = Disabled**.

🟨 **FIX** — when no required dependency exists: `ncpa.cpl` → correct adapter → **Properties → Internet Protocol Version 4 → Properties → Advanced → WINS → Disable NetBIOS over TCP/IP** → OK.

**Core alternative — one adapter, using the Index just shown:**

~~~powershell
$CPAdapterIndex = [int](Read-Host 'Index of the one adapter to change')
$CPAdapter = Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "Index=$CPAdapterIndex"
$CPAdapter | Select-Object Index,Description,IPAddress,TcpipNetbiosOptions
Invoke-CimMethod -InputObject $CPAdapter -MethodName SetTcpipNetbios -Arguments @{TcpipNetbiosOptions=[uint32]2}
~~~

🟩 **VERIFY** — A method ReturnValue of **0** indicates success, **1** requests a restart; other values require investigation. Requery the adapter and test required DNS/SMB/domain access.

↩️ **UNDO / RECOVERY** — restore that adapter's exact former 0/1/2 setting, not every network interface. [Adapter settings](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration) · [SetTcpipNetbios](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/settcpipnetbios-method-in-class-win32-networkadapterconfiguration).


<a id="s091"></a>

### S091 — Apply the same firewall intent to IPv6

🟦 **CHECK**

~~~powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias,IPAddress,PrefixLength
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess
~~~

An address of `::` means listening on all relevant IPv6 addresses; it is not automatically an unauthorized service. Windows firewall profiles cover IPv4 and IPv6. Rule scopes still need to include the approved clients in each address family.

🟨 **FIX** — Use S034 to inspect each relevant rule with its name/port/application/scope. **Rule → Properties → Scope → Remote IP address → These IP addresses** → add all required approved IPv4 **and** IPv6 addresses/prefixes; remove only the unauthorized broad scope. Do not blanket-disable IPv6 or ICMPv6 on domain machines.

🟩 **VERIFY** — Where IPv6 clients exist, test required access from an approved IPv6 client and denied access from an **authorized test client whose source IP should be blocked**. If none are available, record that live IPv6 access was not tested; do not claim a pass solely because IPv4 works.

↩️ **UNDO / RECOVERY** — restore the exact prior rule scope through its owner. [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).


<a id="extras"></a>

## 7 · Targeted persistence, logs and session controls (3:05–3:30)

Follow a concrete finding and preserve its evidence. An unusual name is a reason to inspect, not proof of a malicious object. Record required restarts now so final verification has enough time.


<a id="s066"></a>

### S066 — Remove one unauthorized startup entry

🟦 **CHECK** — Task Manager → **Startup** where available; File Explorer → `shell:startup` and `shell:common startup`. Read startup registry values:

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

🟨 **FIX** — Task Manager → exact item → **Disable**, or export the exact registry parent key and delete the one confirmed planted **value**:

~~~powershell
Remove-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run' -Name 'EXACT_UNAUTHORIZED_VALUE'
~~~

Use the actual discovered key. Do not delete Run/RunOnce itself. For a Startup folder shortcut, record target/arguments before removing that one shortcut.

🟩 **VERIFY** — Requery and use a fresh affected-user sign-in; the unwanted process does not return and approved agents still start.

↩️ **UNDO / RECOVERY** — re-enable the exact legitimate item or restore its saved value/shortcut.


<a id="s067"></a>

### S067 — Disable a confirmed planted scheduled task

🟦 **CHECK** — `taskschd.msc` → **Task Scheduler Library**, including subfolders. Select a task → **General, Triggers, Actions**. Read exact actions **with their task identity**:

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

🟨 **FIX** — Right-click that task → **Export** to a new protected backup file → **Disable**. Command alternative:

~~~powershell
Export-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath |
    Set-Content -LiteralPath (Join-Path $CPBackup ('task-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.xml')) -Encoding Unicode
Disable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath
~~~

If it is currently executing, inspect its running instance/payload before using **End**; disabling does not terminate an already-running action. Delete only if the README requires removal after evidence preservation.

🟩 **VERIFY** — Exact task is Disabled/absent, its confirmed unauthorized action is no longer running or recurring, and approved update/backup/domain tasks remain functional.

↩️ **UNDO / RECOVERY** — `Enable-ScheduledTask -TaskName $CPTaskName -TaskPath $CPTaskPath` for an incorrectly disabled legitimate task. An XML export does not preserve a stored run-as password.


<a id="s068"></a>

### S068 — Fix an unsafe service binary or replaceable path

🟦 **CHECK** — Complete S037. For the **exact executable**, without its command-line arguments:

~~~powershell
Get-AuthenticodeSignature -LiteralPath 'EXACT_SERVICE_EXE_PATH'
Get-FileHash -LiteralPath 'EXACT_SERVICE_EXE_PATH' -Algorithm SHA256
icacls.exe 'EXACT_SERVICE_EXE_PATH'
icacls.exe 'EXACT_PARENT_FOLDER'
~~~

**Expected:** executable and replaceable parent folders are not writable by ordinary users; the service uses its documented identity. Windows services running as SYSTEM are common and must not all be downgraded.

🟨 **FIX** — select the actual problem:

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

🟩 **VERIFY** — Service still starts through its normal controlled restart, required client operation succeeds, and ordinary users cannot replace the executable/path.

↩️ **UNDO / RECOVERY** — restore exactly the old ImagePath or ACE, then restart only that service as needed.


<a id="s069"></a>

### S069 — Inspect WMI persistence; delete only an exact confirmed binding

🟦 **CHECK** — advanced / finding-driven:

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer | Format-List *
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
    Format-List Filter,Consumer,CreatorSID
~~~

**Look for:** a filter bound to a consumer launching a confirmed unwanted script, download or executable. Legitimate monitoring/security products also use subscriptions. Record the filter's query, consumer command/script and binding; do not execute the payload.

🟨 **FIX** — select the actual object: save the relevant properties to the protected evidence folder first. Number the existing bindings so you can choose an object without retyping a wrapped or escaped WMI reference:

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

🟩 **VERIFY** — That binding is absent, no remaining binding references the malicious consumer, its unwanted behavior stops, and legitimate monitoring still works.

↩️ **UNDO / RECOVERY** — a CIM text/XML export is evidence, not an automatic restoration command. If you cannot establish the exact object or restoration path for a legitimate product, leave the uncertain item unresolved and use the product's supported repair. [WMI bindings](https://learn.microsoft.com/en-us/windows/win32/wmisdk/--filtertoconsumerbinding).


<a id="s070"></a>

### S070 — Remove an unauthorized accessibility debugger redirect

🟦 **CHECK**

~~~powershell
$CPIFEO = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options'
Get-ItemProperty "$CPIFEO\sethc.exe" -Name Debugger -ErrorAction SilentlyContinue
Get-ItemProperty "$CPIFEO\utilman.exe" -Name Debugger -ErrorAction SilentlyContinue
~~~

**Expected:** no unauthorized Debugger redirect from these accessibility tools to a shell or other planted executable. Missing key/value is normal. This check alone does not detect a replaced Windows binary.

🟨 **FIX** — `regedit` → exact affected key → **File → Export** to a new protected filename. Remove **only** the confirmed unauthorized Debugger value:

~~~powershell
Remove-ItemProperty -LiteralPath "$CPIFEO\sethc.exe" -Name Debugger
~~~

Use the utilman.exe path instead if that is the affected key; run both only if both are confirmed. If the binary itself was replaced, preserve evidence and use Windows component repair, not a downloaded copy.

🟩 **VERIFY** — Both queries show no planted redirect; normal accessibility tools still work without exposing a command shell.

↩️ **UNDO / RECOVERY** — restore only a mistakenly removed documented legitimate debugger value, never a confirmed backdoor.


<a id="s071"></a>

### S071 — Remove an unauthorized hosts-file redirect

🟦 **CHECK**

~~~powershell
$CPHosts = Join-Path $env:SystemRoot 'System32\drivers\etc\hosts'
Get-Content -LiteralPath $CPHosts
Copy-Item -LiteralPath $CPHosts -Destination (Join-Path $CPBackup ('hosts-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '.txt'))
notepad.exe $CPHosts
~~~

On Core without Notepad, use an approved editor/management method; do not overwrite the file with an assumed empty template.

🟨 **FIX** — Remove only the confirmed unauthorized hostname/IP line, such as a redirect of an update/scoring site to a wrong address. Preserve comments, legitimate localhost and README-required mappings. Save to the **same filename with no .txt suffix**.

🟩 **VERIFY**

~~~powershell
ipconfig.exe /flushdns
[System.Net.Dns]::GetHostAddresses('REQUIRED_HOSTNAME')
~~~

Compare the application's normal name resolution and actual site access to the expected address. A direct DNS-server query bypassing local hosts behavior is not enough to test this edit.

↩️ **UNDO / RECOVERY** — restore the exact removed legitimate line or reviewed file backup.


<a id="s072"></a>

### S072 — Map an unexpected listener to its real owner

🟦 **CHECK**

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

🟨 **FIX** — Match the actual application/service to the README. For a confirmed prohibited service use S038/S059; for an authorized service exposed to excessive networks use S034. Do not kill an unknown PID, block every high port or treat AD's dynamic RPC ports as automatically malicious.

🟩 **VERIFY** — The unwanted listener/exposure is gone, required listeners remain, and their approved clients still complete transactions.

↩️ **UNDO / RECOVERY** — restore the exact changed service/rule if the dependency was legitimate.


<a id="s073"></a>

### S073 — Enable PowerShell logging and confirm new events

🟦 **CHECK** — Winning local/domain GPO → **Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell**.

🟨 **FIX** — when required or compatible with the image's logging policy:

| Policy | Value |
|---|---|
| Turn on PowerShell Script Block Logging | **Enabled**; leave optional invocation start/stop logging off unless required |
| Turn on Module Logging | **Enabled → Module Names → Show → `*`** for all modules, or the exact required module list |
| Turn on PowerShell Transcription | Only if required; use an approved protected destination, not a public folder |

For a **Core DC whose logging values are not owned by a domain GPO**, after [S026](#s026) and exporting the original exact policy key or recording that it was absent:

~~~powershell
$CPPSPolicy = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell'
New-Item "$CPPSPolicy\ScriptBlockLogging" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ScriptBlockLogging" -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-Item "$CPPSPolicy\ModuleLogging\ModuleNames" -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging" -Name EnableModuleLogging -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty "$CPPSPolicy\ModuleLogging\ModuleNames" -Name '*' -PropertyType String -Value '*' -Force | Out-Null
~~~

🟩 **VERIFY** — Refresh policy, launch a **new** Windows PowerShell process and generate a harmless event:

~~~powershell
powershell.exe -NoProfile -Command "Get-Date"
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'
    Id=4103,4104
    StartTime=(Get-Date).AddMinutes(-5)
} -MaxEvents 10 | Select-Object TimeCreated,Id,Message
~~~

Look for the actual recent command: **4104** = script block, **4103** = module logging. Event Viewer path: **Applications and Services Logs → Microsoft → Windows → PowerShell → Operational**. These are Windows PowerShell 5.1 instructions; PowerShell 7 has a different policy/log arrangement. Command text may contain secrets, so use credential prompts instead of plaintext passwords and protect logs.

↩️ **UNDO / RECOVERY** — restore only the changed logging value/module list through its owner; remove a newly created value only if it was originally absent. [Windows PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1).


<a id="s074"></a>

### S074 — Give event logs useful capacity without stopping new events

🟦 **CHECK** — `eventvwr.msc` → **Windows Logs → Security → Properties**, then System/Application. Record maximum size and full-log behavior.

~~~powershell
wevtutil.exe gl Security
wevtutil.exe gl System
wevtutil.exe gl Application
Get-PSDrive -Name C | Select-Object Name,Used,Free
~~~

🟨 **FIX** — Use README retention rules. If none exist and the current policy is not stronger, a practical example is **Security: 196608 KB (192 MiB)** and **System/Application: 32768 KB (32 MiB)**, with **Overwrite events as needed (oldest events first)**. Keep larger valid limits. If evidence retention requires archiving, select **Archive the log when full, do not overwrite events** and confirm adequate protected disk space.

Do not choose **Do not overwrite events** without an archive/collection plan; a full log can stop accepting new events. Do not clear logs. Preserve needed evidence before changing retention.

**Command alternative — only for the explicitly chosen overwrite example:**

~~~powershell
wevtutil.exe sl Security /ms:201326592 /rt:false /ab:false
wevtutil.exe sl System /ms:33554432 /rt:false /ab:false
wevtutil.exe sl Application /ms:33554432 /rt:false /ab:false
~~~

🟩 **VERIFY** — Repeat `wevtutil gl`; native commands use **bytes**, the GUI uses **KB**. The next authorized test login generates events on the correct host according to your role's audit policy. On a DC, domain authentication events and the client's interactive logon event can be on different machines.

↩️ **UNDO / RECOVERY** — restore prior size/retention through the same owner without clearing existing events. [wevtutil options](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).


<a id="s077"></a>

### S077 — Turn off AutoPlay and automatic AutoRun commands

🟦 **CHECK** — Record the current AutoPlay/AutoRun values in the owning GPO and the README's allowed removable-device workflow before editing.

🟨 **FIX** — Owning domain GPO from [S026](#s026) → **Computer Configuration → Policies → Administrative Templates → Windows Components → AutoPlay Policies**:

| Policy | Exact value |
|---|---|
| Turn off AutoPlay | **Enabled → All drives** |
| Set the default behavior for AutoRun | **Enabled → Do not execute any autorun commands** |
| Disallow AutoPlay for non-volume devices | **Enabled**, if available/required |

These policies suppress automatic actions; they do not prohibit ordinary access to authorized storage. Use S080 only if storage access itself must be restricted.

🟩 **VERIFY** — Refresh policy and inspect Group Policy Results. An approved benign removable device does not automatically launch software, while intended access still works. Do not insert untrusted test media.

↩️ **UNDO / RECOVERY** — restore the exact prior policy if required workflow needs a documented exception. [AutoRun/AutoPlay policy settings](https://learn.microsoft.com/en-us/azure/governance/policy/samples/guest-configuration-baseline-windows).


<a id="s078"></a>

### S078 — Lock an idle interactive session

🟦 **CHECK** — Record the current machine-inactivity and screen-saver policies, installation type, and any pending reboot. Keep a stricter working timeout and use [S026](#s026) to find the policy owner.

🟨 **FIX** — computer policy: **Security Options → Interactive logon: Machine inactivity limit** → README seconds; a compatible example is **900 seconds (15 minutes)**. Keep a stricter working timeout. A value of **0** disables this limit.

For a genuinely locally owned setting, after the [S026](#s026) GPO check:

~~~powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -ErrorAction SilentlyContinue
New-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs -PropertyType DWord -Value 900 -Force | Out-Null
~~~

The machine-inactivity policy requires a **restart** to take effect; record it for S092. On Desktop Experience, ensure a supported screen saver is active as required for the policy: **User Configuration → Administrative Templates → Control Panel → Personalization** → **Enable screen saver = Enabled**, **Password protect the screen saver = Enabled**, **Screen saver timeout = 900**. Use **Screen Saver Settings** to select an existing supported screen saver, rather than assuming “None” will prove the intended timeout. Keep a stronger compatible policy.

🟩 **VERIFY** — Test the **actual session** locks and requires credentials. At the VM console use **Win+L**; inside RDP use **Ctrl+Alt+End → Lock** so you lock the server session rather than your client. Manual lock proves credential protection; after the required restart, leave an appropriate session idle during other work to verify its configured timeout. Do not confuse lock with forced logoff/disconnection, which may terminate required work. Server Core has no desktop screen saver: verify its supported console/remote-session protection and record any idle-lock behavior you could not test; do not install a desktop or label an untested desktop timeout as passed.

↩️ **UNDO / RECOVERY** — restore only the prior timeout/screen-saver setting. [Machine inactivity policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit).


<a id="s079"></a>

### S079 — Enable browser protection appropriate to the version

🟦 **CHECK** — Identify which browser and shell protection features actually exist on this Server build. Record current values and required management sites; use [S065](#s065) for Edge's effective policies.

🟨 **FIX** — For installed Edge, use S065: SmartScreen **On** and required unwanted-app blocking **On**. If Explorer SmartScreen policy is required, in **Windows Components → Windows Defender SmartScreen → Explorer** set **Configure Windows Defender SmartScreen = Enabled**, with **Warn and prevent bypass** when compatible.

On versions with Internet Explorer Enhanced Security Configuration, **Server Manager → Local Server → IE Enhanced Security Configuration → Administrators: On, Users: On**, unless an explicit legacy requirement specifies otherwise. Add only a required trusted site through its approved policy rather than disabling protection globally.

**VERSION:** Windows Server **2025 removes the standalone Internet Explorer application**. Do not install it or hunt for an absent IE ESC switch. Server Core/browser-absent machines mark the absent browser-only item N/A.

🟩 **VERIFY** — Browser effective policy/protection matches the requirement and required management pages load.

↩️ **UNDO / RECOVERY** — restore only an incorrect site/policy change. [Removed Server features](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) · [IE ESC scope](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-ie-esc).


<a id="s080"></a>

### S080 — Restrict only the removable-storage access actually prohibited

**APPLIES:** README explicitly restricts removable media; otherwise this is optional, not a universal server fix.

🟦 **CHECK** — Confirm the exact README restriction and record the current storage-access policy. If removable-media restriction is not required, leave this conditional task unchanged.

🟨 **FIX** — Owning domain GPO from [S026](#s026) → **Computer Configuration → Policies → Administrative Templates → System → Removable Storage Access**:

| Requirement | Set to Enabled |
|---|---|
| Read-only removable disks | **Removable Disks: Deny write access** |
| No execution from removable disks | **Removable Disks: Deny execute access** |
| No removable-storage access at all | **All Removable Storage classes: Deny all access**, only when explicitly required and compatible |

A deny-all setting overrides narrower allowances. Do not apply unrelated **Device Installation Restrictions** that would disable keyboards, VM integration or an approved backup/evidence drive.

🟩 **VERIFY** — Refresh policy; use only approved benign media to test the exact denied operation and required permitted operation. Keyboard/VM input still works.

↩️ **UNDO / RECOVERY** — restore that one policy and retest. [Removable storage policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage).


<a id="finish"></a>

## 8 · Fresh sessions, score review and recovery (3:30–4:00)

Stop optional hardening. Verify the required domain and application transactions, complete a necessary reboot with time left, and use the change log for narrow corrections.


<a id="s092"></a>

### S092 — Final thirty minutes: fresh sessions, actual work and recovery

🟦 **CHECK** — **At 3:30, stop optional changes.** Finish current verification; list pending restarts and unresolved findings. Keep the original approved admin console open until a fresh one succeeds.

🟨 **FIX** — Finish only necessary small corrections or required restarts with enough time to recover. Do not reboot several DCs together, start a large role removal, migrate domain authentication protocols, or force DNS scavenging in this window.

🟩 **VERIFY** — Complete the following sequence and record the actual result of every applicable transaction.

1. **Fresh approved administrator login:** confirm the right approved domain identity and elevation. Keep the existing console session until this succeeds.
2. **Fresh approved ordinary-user test:** test that user's required share/app/domain access. Do not give a normal user interactive DC access just to test credentials.
3. **Effective policy:** refresh the appropriate policies, inspect current results and recheck any setting previously reverting. Close/reopen user sessions after group changes; an old token is not proof.
4. **Required role transactions:** use the table below. A service being Running or a TCP port answering is insufficient.
5. **Restart only if required by completed updates/features/settings:** use **Start → Power → Restart** or `Restart-Computer` from the console after coordinating with teammates and saving work. Do this early enough in the reserve to allow boot and recovery. Do not kill an active update installation to meet the schedule.
6. **After restart:** repeat admin login, required transactions, antivirus/firewall status, update status and Scoring Report. Read any exact remaining penalty, change one relevant item and verify it.

| Role / requirement | Pass evidence |
|---|---|
| DC | [DC004](#dc004) SYSVOL/NETLOGON and [S052](#s052) AD services/replication pass; [S053](#s053) time source and recent sync remain correct |
| DNS / DHCP | Correct answers from the intended DNS server / a real approved client receives correct lease options |
| IIS / FTP | Correct client URL/content/authentication / real list/download/upload using required encryption |
| SMB | New approved read/write operation works; unauthorized access does not |
| RDP / WinRM | New authenticated connection from the permitted management client succeeds |
| Logging / antivirus / updates | Recent expected events, active approved protection, finished update status; pending work explicitly recorded |


**DC-specific pass evidence:**

- Use a fresh approved ordinary-user login on an approved **domain client**, then open its required domain resource. A cached offline login or an existing ticket/session alone is not sufficient.
- Resolve this DC's real hostname and `_ldap._tcp.dc._msdcs.<your-domain>` using the [DC002 commands](#dc002). Open both domain `SYSVOL` and `NETLOGON` UNC paths from the client.
- Re-query the [default domain policy](#s017) and an approved user's [resultant policy](#s018); confirm the intended password/lockout values. Read the new [GPO report](#s026) and verify changed audit/rights/options still win.
- Repeat the actual required IIS page, authenticated FTP transfer, SMB access, DHCP lease, and approved remote-management transaction from the table. A listening port alone does not pass.
- If no approved client/management machine is available, perform the available server checks and record the external transaction as **not tested**. Do not grant ordinary users interactive DC access or invent a new domain join for a test.

↩️ **UNDO / RECOVERY** — record the failed transaction and score change → identify the last relevant edit in your log → restore its exact original setting/object → retry the same client action → refresh score. Do not restore all policy, reset the firewall, unjoin/rejoin the domain, import a standalone security template, roll a replicated DC back to an old snapshot, or repeatedly reboot as a guess. Preserve logs and evidence.

**Finish:** Save required answers/evidence and your change log; note final score, time, tested services and unresolved items. Use the image's official finish/submission procedure if it has one. A checkbox with no working verification remains unresolved.


### Verification scope

The linked Microsoft references document command and policy behavior. Numeric examples and the four-hour allocation are practical guide choices, not a promised scoring rubric. These Markdown procedures were reviewed for technical accuracy, consistency, links, and copy/paste structure; they were **not executed on the competition VM**, and no hidden scoring key is available. The original reviewed commands and version-specific safeguards are retained in this self-contained edition. Apply only the tasks that match the image, and verify the actual required behavior.
