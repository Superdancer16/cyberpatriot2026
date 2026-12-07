# 🪟 Windows Server — State Round: identify your server first

This is the **starting guide**. Identify the server role, complete the shared baseline, then open the matching role-specific guide. A server may also run optional roles (IIS, DNS, DHCP, File Services, Hyper-V); complete those modules below only when installed and required by the README.

## 1. Identify the server type

Open elevated PowerShell:

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain,DomainRole
~~~

| DomainRole | Server type | Next guide |
|---:|---|---|
| 2 | Standalone Server (workgroup) | [Standalone Server](windows-server-standalone.md) |
| 3 | Domain Member Server (domain joined, not a DC) | [Domain Member Server](windows-server-member.md) |
| 4 or 5 | Domain Controller | [Domain Controller](windows-server-dc.md) |

ProductType should be 2 for Windows Server. DomainRole 0/1 indicates a workstation OS. If the result conflicts with PartOfDomain, investigate before choosing.

## 2. Shared workflow

1. Read the image README and forensic questions. Record approved users/admins, required roles/services/ports, prohibited apps/files and protected passwords.
2. Preserve forensic evidence before deleting accounts, files, applications, tasks or logs. Never clear event logs.
3. Keep VM console access and an elevated PowerShell session open. Verify a second approved admin path before changing accounts, RDP, firewall, WinRM or policy.
4. Back up current policy and firewall:

~~~powershell
New-Item -ItemType Directory C:\CP-Backup -Force
secedit /export /cfg C:\CP-Backup\local-security.inf
netsh advfirewall export C:\CP-Backup\firewall.wfw
gpresult /h C:\CP-Backup\gpresult.html
~~~

5. Complete the shared checks below, then the matching role guide.
6. For every check: CHECK → FIX → VERIFY → refresh Scoring Report → record actual point delta.

**Legend:** 🟦 CHECK = what to find and expected state · 🟨 FIX = exact action · 🟩 VERIFY = proof · ↩️ UNDO = restore original setting if needed. GUI first where shown; PowerShell is an alternative, not a second fix.

## 3. Shared baseline and optional role modules

Complete these on every server unless a check explicitly says a role/feature is absent. IIS/FTP, DNS/DHCP and SMB modules apply only when installed and required.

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

<a id="s021"></a>
### S021 — Enable UAC and secure elevation

- [ ] **🎯 DO THIS — Enable UAC and secure elevation** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

secpol.msc → Local Policies → Security Options → User Account Control entries. PowerShell: Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System.

🟨 **FIX — Do this**

Enable UAC; never set EnableLUA=0. Set admin prompt and secure desktop to README values in secpol.msc or winning GPO. Do not edit registry if GPO owns the value.

🟩 **VERIFY — Prove it**

Re-query registry and test that an admin operation prompts/elevates correctly.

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

## 4. Finish

After the shared baseline, open the matching role guide. Do not run DC-only AD/GPO/LDAP steps on a standalone/member server. Do not use local SAM procedures for domain users on a DC.

Scoring checks are not guaranteed points. The active image README and scoring report decide what earns credit.
