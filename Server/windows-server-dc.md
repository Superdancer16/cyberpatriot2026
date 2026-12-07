# 🏰 Windows Server — Domain Controller State Round guide

**Use only when** DomainRole=4 or 5 and AD DS is installed. Complete the [shared Windows Server baseline](windows-server.md) first.

- [ ] **🎯 DO THIS:** Confirm DC role, then complete AD users/groups, domain policy, GPO and domain-service checks.
- **⭐ GUI first:** AD Users and Computers, Group Policy Management, DNS Manager and Event Viewer; PowerShell is an alternative.
- **↩️ UNDO:** back up GPOs and preserve AD/DNS configuration before edits. Keep console access.
- **⚠️ STOP:** Never treat a DC as standalone. Do not use local-account commands for domain users or disable NTDS/KDC/Netlogon/DFSR/DNS as blanket hardening.

## Domain Controller identity

<a id="dc001"></a>
### DC001 — Confirm AD DS role and DC identity

- [ ] **🎯 DO THIS — Verify this machine is actually a Domain Controller.**

🟦 **CHECK**
~~~powershell
Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain,DomainRole
Get-WindowsFeature AD-Domain-Services,DNS
Get-Service NTDS,KDC,Netlogon,DFSR,DNS
~~~
Expected: DomainRole 4/5; AD-Domain-Services installed; NTDS, KDC and Netlogon running. DNS is common on small DC images but follow README.

🟨 **FIX**
Do not promote/demote a DC during the round. If DomainRole is not 4/5, use member/standalone guide. Investigate a stopped AD service's event/error before changing it.

🟩 **VERIFY**
DomainRole remains 4/5; dcdiag /q has no unexplained errors; domain authentication works.

<a id="dc002"></a>
### DC002 — Verify DNS client points to domain DNS

- [ ] **🎯 DO THIS — Ensure the DC resolves its AD zone correctly.**

🟦 **CHECK**
~~~powershell
Get-DnsClientServerAddress -AddressFamily IPv4
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.DOMAIN
Get-DnsServerZone
~~~
Expected: DC NIC uses intended internal AD DNS (commonly itself or another internal DC), not public DNS as its only resolver. AD domain and _msdcs zones/SRV records exist.

🟨 **FIX**
ncpa.cpl → active NIC → IPv4 Properties → set approved internal DNS IP. Configure external forwarders in DNS Manager → server Properties → Forwarders, not by putting public DNS on the DC NIC.

🟩 **VERIFY**
ipconfig /flushdns; Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.DOMAIN; dcdiag /test:dns. Domain clients locate the DC.

<a id="dc003"></a>
### DC003 — Verify FSMO role holders

- [ ] **🎯 DO THIS — Identify FSMO role ownership before AD changes.**

🟦 **CHECK**
~~~powershell
netdom query fsmo
Get-ADDomain | Select PDCEmulator,RIDMaster,InfrastructureMaster
Get-ADForest | Select SchemaMaster,DomainNamingMaster
~~~
Expected: every FSMO role has a valid reachable holder. In a single-DC image one DC normally holds all five; in multi-DC domains roles may be distributed.

🟨 **FIX**
Do not seize/transfer roles merely because this server does not hold all five. Repair only an evidenced role-holder problem after confirming the existing holder is permanently unavailable.

🟩 **VERIFY**
netdom query fsmo shows intended reachable DCs.

<a id="dc004"></a>
### DC004 — Check SYSVOL and NETLOGON shares

- [ ] **🎯 DO THIS — Verify domain logon scripts and policy shares.**

🟦 **CHECK**
~~~powershell
Get-SmbShare SYSVOL,NETLOGON
dcdiag /test:sysvolcheck /test:advertising
Get-Service DFSR,Netlogon
~~~
Expected: SYSVOL and NETLOGON exist and are shared; DFSR and Netlogon are running.

🟨 **FIX**
Do not delete/recreate shares manually. If absent, inspect DFS Replication and Directory Service logs; in a single-DC lab verify SYSVOL initialization/DFSR state before recovery. Do not run authoritative/non-authoritative SYSVOL restore without evidence and backup.

🟩 **VERIFY**
Open \\DOMAIN\SYSVOL and \\DOMAIN\NETLOGON from a domain client; dcdiag tests pass.

<a id="dc005"></a>
### DC005 — Check PDC time hierarchy

- [ ] **🎯 DO THIS — Configure upstream time only on the PDC emulator.**

🟦 **CHECK**
~~~powershell
netdom query fsmo
w32tm /query /source
w32tm /query /status
Get-Service W32Time
~~~
Expected: PDC emulator uses approved upstream NTP; other DCs/domain members use NT5DS/domain hierarchy.

🟨 **FIX**
Only on PDC if source is wrong: w32tm /config /manualpeerlist:"APPROVED_NTP" /syncfromflags:manual /reliable:yes /update; restart W32Time and resync. Other DCs use domain hierarchy.

🟩 **VERIFY**
PDC source matches approved peer; other members/DCs report domain hierarchy and synchronized clock.

## Domain accounts, privileged groups and domain policy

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

## AD DS health, DNS and domain protocols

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

## Optional installed roles

If this DC also hosts IIS/FTP or SMB/file services, complete matching modules in the [shared guide](windows-server.md#s042). Do not uninstall a role required by the image.

## Finish

Verify domain logon, SYSVOL/NETLOGON, DNS SRV lookup, replication (if multi-DC), PDC time and README-required client transactions. Return to the [shared guide](windows-server.md) for final common checks.
