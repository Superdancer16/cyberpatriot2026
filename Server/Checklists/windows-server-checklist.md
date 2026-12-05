# 🪟 Windows Server — State Round 92-check tracker

Use with the [categorized execution guide](../windows-server.md). Complete each CHECK → FIX → VERIFY sequence. Refresh the Scoring Report after each change. Mark N/A only when the role/feature is absent. Keep image-specific notes and credentials private.

**Image version:** __________ **Server role:** __________ **Starting score/time:** __________

## 01 · Preparation and image identification

- [ ] **S001** — [Read README and forensic questions](../windows-server.md#s001) **Δ:** ____
- [ ] **S002** — [Identify Server version, installation type and role](../windows-server.md#s002) **Δ:** ____
- [ ] **S003** — [Open elevated PowerShell and preserve admin access](../windows-server.md#s003) **Δ:** ____
- [ ] **S004** — [Create configuration backups](../windows-server.md#s004) **Δ:** ____
- [ ] **S005** — [Inventory roles, services, listeners and scoring](../windows-server.md#s005) **Δ:** ____

## 02 · Accounts, groups and administrator access

- [ ] **S006** — [List local users (standalone/member only)](../windows-server.md#s006) **Δ:** ____
- [ ] **S007** — [Disable an unauthorized local user](../windows-server.md#s007) **Δ:** ____
- [ ] **S008** — [Correct local Administrators membership](../windows-server.md#s008) **Δ:** ____
- [ ] **S009** — [Correct local Remote Desktop Users and Backup Operators](../windows-server.md#s009) **Δ:** ____
- [ ] **S010** — [Disable Guest and check built-in Administrator](../windows-server.md#s010) **Δ:** ____
- [ ] **S011** — [Inventory domain users on a DC](../windows-server.md#s011) **Δ:** ____
- [ ] **S012** — [Disable an unauthorized domain user](../windows-server.md#s012) **Δ:** ____
- [ ] **S013** — [Remove unauthorized Domain Admins / Enterprise Admins members](../windows-server.md#s013) **Δ:** ____
- [ ] **S014** — [Remove unauthorized members from other privileged AD groups](../windows-server.md#s014) **Δ:** ____
- [ ] **S015** — [Inspect nested groups and service identities](../windows-server.md#s015) **Δ:** ____

## 03 · Password policy and authentication

- [ ] **S016** — [Check local password policy (standalone/member)](../windows-server.md#s016) **Δ:** ____
- [ ] **S017** — [Check domain password policy on a DC](../windows-server.md#s017) **Δ:** ____
- [ ] **S018** — [Inspect fine-grained password policies](../windows-server.md#s018) **Δ:** ____
- [ ] **S019** — [Set account lockout policy](../windows-server.md#s019) **Δ:** ____
- [ ] **S020** — [Reset required user password safely](../windows-server.md#s020) **Δ:** ____

## 04 · Local security policy, Group Policy and auditing

- [ ] **S021** — [Enable UAC and secure elevation](../windows-server.md#s021) **Δ:** ____
- [ ] **S022** — [Set local audit policy](../windows-server.md#s022) **Δ:** ____
- [ ] **S023** — [Set DC audit policy in Domain Controllers GPO](../windows-server.md#s023) **Δ:** ____
- [ ] **S024** — [Correct User Rights Assignment](../windows-server.md#s024) **Δ:** ____
- [ ] **S025** — [Correct security options and winning GPO](../windows-server.md#s025) **Δ:** ____
- [ ] **S026** — [Find and remove a planted Group Policy](../windows-server.md#s026) **Δ:** ____

## 05 · Defender and Windows updates

- [ ] **S027** — [Check Defender provider and service](../windows-server.md#s027) **Δ:** ____
- [ ] **S028** — [Enable Defender real-time and cloud protection](../windows-server.md#s028) **Δ:** ____
- [ ] **S029** — [Remove planted Defender exclusions](../windows-server.md#s029) **Δ:** ____
- [ ] **S030** — [Update Defender signatures and scan](../windows-server.md#s030) **Δ:** ____
- [ ] **S031** — [Install Windows security updates](../windows-server.md#s031) **Δ:** ____

## 06 · Firewall, RDP and remote management

- [ ] **S032** — [Set automatic update policy](../windows-server.md#s032) **Δ:** ____
- [ ] **S033** — [Enable Windows Firewall profiles](../windows-server.md#s033) **Δ:** ____
- [ ] **S034** — [Disable one unauthorized firewall rule](../windows-server.md#s034) **Δ:** ____
- [ ] **S035** — [Secure Remote Desktop and authorized users](../windows-server.md#s035) **Δ:** ____
- [ ] **S036** — [Secure WinRM and PowerShell remoting](../windows-server.md#s036) **Δ:** ____

## 07 · Services, roles and required applications

- [ ] **S037** — [Inventory running services and dependencies](../windows-server.md#s037) **Δ:** ____
- [ ] **S038** — [Disable a confirmed unauthorized service](../windows-server.md#s038) **Δ:** ____
- [ ] **S039** — [Secure Print Spooler and Point-and-Print](../windows-server.md#s039) **Δ:** ____
- [ ] **S040** — [Inspect installed roles and features](../windows-server.md#s040) **Δ:** ____
- [ ] **S041** — [Remove one prohibited Windows feature](../windows-server.md#s041) **Δ:** ____
- [ ] **S042** — [Secure IIS site and bindings](../windows-server.md#s042) **Δ:** ____
- [ ] **S043** — [Disable IIS directory browsing and unused WebDAV](../windows-server.md#s043) **Δ:** ____
- [ ] **S044** — [Correct IIS application-pool identity and folder access](../windows-server.md#s044) **Δ:** ____
- [ ] **S045** — [Enable IIS logs and inspect suspicious web files](../windows-server.md#s045) **Δ:** ____

## 08 · AD, DNS, DHCP and domain health

- [ ] **S046** — [Secure FTP authentication and authorization](../windows-server.md#s046) **Δ:** ____
- [ ] **S047** — [Inspect DNS service, zones and forwarders](../windows-server.md#s047) **Δ:** ____
- [ ] **S048** — [Restrict DNS zone transfers](../windows-server.md#s048) **Δ:** ____
- [ ] **S049** — [Set secure dynamic DNS updates](../windows-server.md#s049) **Δ:** ____
- [ ] **S050** — [Inspect DHCP scope, options and reservations](../windows-server.md#s050) **Δ:** ____
- [ ] **S051** — [Check DHCP server authorization](../windows-server.md#s051) **Δ:** ____
- [ ] **S052** — [Check AD DS, SYSVOL and replication health](../windows-server.md#s052) **Δ:** ____
- [ ] **S053** — [Check domain time synchronization](../windows-server.md#s053) **Δ:** ____
- [ ] **S054** — [Inspect SMB shares and guest access](../windows-server.md#s054) **Δ:** ____

## 09 · Shares, SMB and file permissions

- [ ] **S055** — [Correct share permissions](../windows-server.md#s055) **Δ:** ____
- [ ] **S056** — [Correct NTFS permissions on share folder](../windows-server.md#s056) **Δ:** ____
- [ ] **S057** — [Require SMB signing when compatible](../windows-server.md#s057) **Δ:** ____
- [ ] **S058** — [Disable SMB1 when no required legacy dependency](../windows-server.md#s058) **Δ:** ____
- [ ] **S059** — [Remove prohibited installed applications](../windows-server.md#s059) **Δ:** ____
- [ ] **S060** — [Remove prohibited games](../windows-server.md#s060) **Δ:** ____

## 10 · Prohibited software, games and media

- [ ] **S061** — [Remove prohibited music/audio files](../windows-server.md#s061) **Δ:** ____
- [ ] **S062** — [Remove prohibited videos and media archives](../windows-server.md#s062) **Δ:** ____
- [ ] **S063** — [Remove prohibited portable tools and archives](../windows-server.md#s063) **Δ:** ____
- [ ] **S064** — [Remove prohibited torrent and remote-control applications](../windows-server.md#s064) **Δ:** ____
- [ ] **S065** — [Inspect browser policies and extensions](../windows-server.md#s065) **Δ:** ____
- [ ] **S066** — [Inspect startup applications and Run/RunOnce keys](../windows-server.md#s066) **Δ:** ____
- [ ] **S067** — [Disable a planted scheduled task](../windows-server.md#s067) **Δ:** ____

## 11 · Startup, persistence and endpoint controls

- [ ] **S068** — [Inspect suspicious service binaries](../windows-server.md#s068) **Δ:** ____
- [ ] **S069** — [Check WMI permanent event subscriptions](../windows-server.md#s069) **Δ:** ____
- [ ] **S070** — [Check Sticky Keys / Utility Manager debugger backdoor](../windows-server.md#s070) **Δ:** ____
- [ ] **S071** — [Correct hosts file redirects](../windows-server.md#s071) **Δ:** ____
- [ ] **S072** — [Inventory listening ports and owning processes](../windows-server.md#s072) **Δ:** ____
- [ ] **S073** — [Enable required PowerShell logging](../windows-server.md#s073) **Δ:** ____
- [ ] **S074** — [Protect Security/System event log retention](../windows-server.md#s074) **Δ:** ____
- [ ] **S075** — [Disable LLMNR when required](../windows-server.md#s075) **Δ:** ____
- [ ] **S076** — [Disable NetBIOS over TCP/IP only if compatible](../windows-server.md#s076) **Δ:** ____

## 12 · Directory, protocol and niche server checks

- [ ] **S077** — [Disable AutoPlay/AutoRun](../windows-server.md#s077) **Δ:** ____
- [ ] **S078** — [Enable password-protected screen lock](../windows-server.md#s078) **Δ:** ____
- [ ] **S079** — [Enable SmartScreen and IE ESC where available](../windows-server.md#s079) **Δ:** ____
- [ ] **S080** — [Restrict removable-media access only when required](../windows-server.md#s080) **Δ:** ____
- [ ] **S081** — [Check LDAP signing on Domain Controllers](../windows-server.md#s081) **Δ:** ____
- [ ] **S082** — [Check LDAP channel binding on Domain Controllers](../windows-server.md#s082) **Δ:** ____
- [ ] **S083** — [Check NTLM and LAN Manager restrictions](../windows-server.md#s083) **Δ:** ____
- [ ] **S084** — [Check Netlogon secure RPC / Zerologon protection](../windows-server.md#s084) **Δ:** ____
- [ ] **S085** — [Restrict DNS forwarders and recursion](../windows-server.md#s085) **Δ:** ____
- [ ] **S086** — [Check DNS scavenging and stale records](../windows-server.md#s086) **Δ:** ____
- [ ] **S087** — [Enable DHCP audit logging](../windows-server.md#s087) **Δ:** ____
- [ ] **S088** — [Secure IIS and role-service dependencies before removing roles](../windows-server.md#s088) **Δ:** ____

## 13 · Certificates, TLS, IPv6 and final verification

- [ ] **S089** — [Inspect certificates and private-key permissions](../windows-server.md#s089) **Δ:** ____
- [ ] **S090** — [Disable legacy TLS only after compatibility check](../windows-server.md#s090) **Δ:** ____
- [ ] **S091** — [Apply IPv6 firewall parity](../windows-server.md#s091) **Δ:** ____
- [ ] **S092** — [Verify final fresh login, role transactions and score](../windows-server.md#s092) **Δ:** ____

## Unresolved findings

| Check | Exact finding / last change | Next action |
|---|---|---|
| | | |
| | | |

**Final score/time:** __________ **Required client tests passed:** __________
