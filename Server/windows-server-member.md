# 🏢 Windows Server — Domain Member Server State Round guide

**Use only when** DomainRole=3 and PartOfDomain=True. Complete the [shared Windows Server baseline](windows-server.md) first.

- [ ] **🎯 DO THIS:** Complete common checks, then local account/policy and domain-member checks.
- **⭐ GUI first:** Computer Management, System Properties, Group Policy Results and network adapter settings; PowerShell is an alternative.
- **↩️ UNDO:** keep a local break-glass admin and VM console access.
- **⚠️ STOP:** A member server is not a DC. Do not edit domain-wide password policy, delete AD users or change DC-only LDAP/replication settings.

## Domain membership and secure channel

<a id="mb001"></a>
### MB001 — Verify domain membership and secure channel

- [ ] **🎯 DO THIS — Confirm the member server has a healthy domain trust.**

🟦 **CHECK**
~~~powershell
Get-CimInstance Win32_ComputerSystem | Select Name,PartOfDomain,Domain,DomainRole
Test-ComputerSecureChannel -Verbose
nltest /sc_query:DOMAIN
~~~
Expected: PartOfDomain=True; DomainRole=3; Test-ComputerSecureChannel=True. The server uses domain DNS and time hierarchy.

🟨 **FIX**
Check DNS and time first. If README permits repair and you have domain credentials: Test-ComputerSecureChannel -Repair -Credential (Get-Credential). Do not unjoin/rejoin first.

🟩 **VERIFY**
Test-ComputerSecureChannel returns True; domain user logon and required domain resources work.

<a id="mb002"></a>
### MB002 — Check domain DNS client settings

- [ ] **🎯 DO THIS — Point the member server to approved internal DNS.**

🟦 **CHECK**
~~~powershell
Get-DnsClientServerAddress -AddressFamily IPv4
ipconfig /all
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.DOMAIN
~~~
Expected: adapter DNS servers are approved internal AD DNS IPs, not public resolvers as the only DNS. The DC locator SRV query resolves.

🟨 **FIX**
GUI: ncpa.cpl → active adapter → Properties → IPv4 → Properties → enter README-approved internal DNS IPs. PowerShell: Set-DnsClientServerAddress -InterfaceAlias 'Ethernet' -ServerAddresses 'INTERNAL_DNS_IP'. Do not guess the DC address.

🟩 **VERIFY**
ipconfig /flushdns; Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.DOMAIN. Domain sign-in and required network services work.

<a id="mb003"></a>
### MB003 — Identify effective domain Group Policy

- [ ] **🎯 DO THIS — Find which domain GPO controls this member server.**

🟦 **CHECK**
~~~powershell
gpresult /scope computer /r
gpresult /h C:\CP-Backup\member-gpo.html
~~~
Expected: intended domain/site/OU GPOs apply. An unfamiliar GPO is not automatically malicious; inspect settings, links and security filtering.

🟨 **FIX**
Use GPMC → server OU → Group Policy Inheritance / Group Policy Results. Correct the exact unauthorized setting in the GPO that owns it, or remove only an unauthorized link. Do not edit local secpol.msc for a domain-overridden setting.

🟩 **VERIFY**
gpupdate /force; regenerate gpresult. Confirm the bad setting is gone and intended policies still apply.

<a id="mb004"></a>
### MB004 — Check local Administrators membership supplied by domain groups

- [ ] **🎯 DO THIS — Confirm only approved domain groups grant local admin rights.**

🟦 **CHECK**
~~~powershell
Get-LocalGroupMember -Group Administrators
~~~
Expected: approved local admins and README-authorized domain groups only. Domain Users/Authenticated Users should not be local admins unless explicitly required.

🟨 **FIX**
GUI: lusrmgr.msc → Groups → Administrators → Properties → select exact unapproved group/user → Remove. PowerShell: Remove-LocalGroupMember -Group Administrators -Member 'DOMAIN\GROUP'. Preserve approved domain admins and recovery admin.

🟩 **VERIFY**
Repeat Get-LocalGroupMember. Test approved domain admin elevation and a normal domain user.

<a id="mb005"></a>
### MB005 — Confirm member-server time follows domain hierarchy

- [ ] **🎯 DO THIS — Verify Kerberos time synchronization.**

🟦 **CHECK**
~~~powershell
w32tm /query /source
w32tm /query /status
Get-Service W32Time
~~~
Expected: W32Time running and source is domain hierarchy (NT5DS), not an unrelated public NTP server.

🟨 **FIX**
If a member has an unauthorized manual peer: w32tm /config /syncfromflags:domhier /update; Restart-Service W32Time; w32tm /resync. Do not change the PDC emulator's upstream source from this guide.

🟩 **VERIFY**
w32tm /query /source reports domain hierarchy; status is synchronized; domain logon/Kerberos works.

## Local account and member policy checks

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

<a id="s016"></a>
### S016 — Check local password policy (standalone/member)

- [ ] **🎯 DO THIS — Check local password policy (standalone/member)** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Win+R → secpol.msc → Account Policies → Password Policy. PowerShell: net accounts.

🟨 **FIX — Do this**

Set README values in secpol.msc by double-clicking each item → enter value → Apply. Terminal alternative for age/length/history: net accounts /minpwlen:VALUE /maxpwage:DAYS /minpwage:DAYS /uniquepw:COUNT. Enable complexity in secpol.msc.

🟩 **VERIFY — Prove it**

net accounts and secpol.msc show requested values; test only a disposable account.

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

<a id="s022"></a>
### S022 — Set local audit policy

- [ ] **🎯 DO THIS — Set local audit policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

Standalone/member: secpol.msc → Local Policies → Audit Policy / Advanced Audit Policy Configuration. PowerShell: auditpol /get /category:*.

🟨 **FIX — Do this**

Enable README-required subcategories in GUI or auditpol /set /subcategory:"Logon" /success:enable /failure:enable. Repeat only for required categories; do not enable all high-volume auditing.

🟩 **VERIFY — Prove it**

auditpol /get /category:* shows requested state; test logon event appears in Event Viewer → Windows Logs → Security.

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

## Optional installed server roles

The shared guide contains IIS/FTP, DNS/DHCP and SMB/file-sharing modules. Complete those only if installed and listed in README: [optional role modules](windows-server.md#s042).

## Finish

Test fresh domain logon, Test-ComputerSecureChannel, gpresult and README-required client transactions. Return to the [shared guide](windows-server.md) for final common checks.
