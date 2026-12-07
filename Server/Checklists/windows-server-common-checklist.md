# Windows Server — shared baseline tracker

Use with the [server identification and shared baseline guide](../windows-server.md). Complete this before the role-specific tracker.

**Image:** __________ **Version:** __________ **DomainRole:** __________ **Starting score/time:** __________

- [ ] **S001** — [Read README and forensic questions](../windows-server.md#s001) **Δ:** ____
- [ ] **S002** — [Identify Server version, installation type and role](../windows-server.md#s002) **Δ:** ____
- [ ] **S003** — [Open elevated PowerShell and preserve admin access](../windows-server.md#s003) **Δ:** ____
- [ ] **S004** — [Create configuration backups](../windows-server.md#s004) **Δ:** ____
- [ ] **S005** — [Inventory roles, services, listeners and scoring](../windows-server.md#s005) **Δ:** ____
- [ ] **S021** — [Enable UAC and secure elevation](../windows-server.md#s021) **Δ:** ____
- [ ] **S027** — [Check Defender provider and service](../windows-server.md#s027) **Δ:** ____
- [ ] **S028** — [Enable Defender real-time and cloud protection](../windows-server.md#s028) **Δ:** ____
- [ ] **S029** — [Remove planted Defender exclusions](../windows-server.md#s029) **Δ:** ____
- [ ] **S030** — [Update Defender signatures and scan](../windows-server.md#s030) **Δ:** ____
- [ ] **S031** — [Install Windows security updates](../windows-server.md#s031) **Δ:** ____
- [ ] **S032** — [Set automatic update policy](../windows-server.md#s032) **Δ:** ____
- [ ] **S033** — [Enable Windows Firewall profiles](../windows-server.md#s033) **Δ:** ____
- [ ] **S034** — [Disable one unauthorized firewall rule](../windows-server.md#s034) **Δ:** ____
- [ ] **S035** — [Secure Remote Desktop and authorized users](../windows-server.md#s035) **Δ:** ____
- [ ] **S036** — [Secure WinRM and PowerShell remoting](../windows-server.md#s036) **Δ:** ____
- [ ] **S037** — [Inventory running services and dependencies](../windows-server.md#s037) **Δ:** ____
- [ ] **S038** — [Disable a confirmed unauthorized service](../windows-server.md#s038) **Δ:** ____
- [ ] **S039** — [Secure Print Spooler and Point-and-Print](../windows-server.md#s039) **Δ:** ____
- [ ] **S040** — [Inspect installed roles and features](../windows-server.md#s040) **Δ:** ____
- [ ] **S041** — [Remove one prohibited Windows feature](../windows-server.md#s041) **Δ:** ____
- [ ] **S042** — [Secure IIS site and bindings](../windows-server.md#s042) **Δ:** ____
- [ ] **S043** — [Disable IIS directory browsing and unused WebDAV](../windows-server.md#s043) **Δ:** ____
- [ ] **S044** — [Correct IIS application-pool identity and folder access](../windows-server.md#s044) **Δ:** ____
- [ ] **S045** — [Enable IIS logs and inspect suspicious web files](../windows-server.md#s045) **Δ:** ____
- [ ] **S046** — [Secure FTP authentication and authorization](../windows-server.md#s046) **Δ:** ____
- [ ] **S047** — [Inspect DNS service, zones and forwarders](../windows-server.md#s047) **Δ:** ____
- [ ] **S048** — [Restrict DNS zone transfers](../windows-server.md#s048) **Δ:** ____
- [ ] **S049** — [Set secure dynamic DNS updates](../windows-server.md#s049) **Δ:** ____
- [ ] **S050** — [Inspect DHCP scope, options and reservations](../windows-server.md#s050) **Δ:** ____
- [ ] **S051** — [Check DHCP server authorization](../windows-server.md#s051) **Δ:** ____
- [ ] **S054** — [Inspect SMB shares and guest access](../windows-server.md#s054) **Δ:** ____
- [ ] **S055** — [Correct share permissions](../windows-server.md#s055) **Δ:** ____
- [ ] **S056** — [Correct NTFS permissions on share folder](../windows-server.md#s056) **Δ:** ____
- [ ] **S057** — [Require SMB signing when compatible](../windows-server.md#s057) **Δ:** ____
- [ ] **S058** — [Disable SMB1 when no required legacy dependency](../windows-server.md#s058) **Δ:** ____
- [ ] **S059** — [Remove prohibited installed applications](../windows-server.md#s059) **Δ:** ____
- [ ] **S060** — [Remove prohibited games](../windows-server.md#s060) **Δ:** ____
- [ ] **S061** — [Remove prohibited music/audio files](../windows-server.md#s061) **Δ:** ____
- [ ] **S062** — [Remove prohibited videos and media archives](../windows-server.md#s062) **Δ:** ____
- [ ] **S063** — [Remove prohibited portable tools and archives](../windows-server.md#s063) **Δ:** ____
- [ ] **S064** — [Remove prohibited torrent and remote-control applications](../windows-server.md#s064) **Δ:** ____
- [ ] **S065** — [Inspect browser policies and extensions](../windows-server.md#s065) **Δ:** ____
- [ ] **S066** — [Inspect startup applications and Run/RunOnce keys](../windows-server.md#s066) **Δ:** ____
- [ ] **S067** — [Disable a planted scheduled task](../windows-server.md#s067) **Δ:** ____
- [ ] **S068** — [Inspect suspicious service binaries and service accounts](../windows-server.md#s068) **Δ:** ____
- [ ] **S069** — [Check WMI permanent event subscriptions](../windows-server.md#s069) **Δ:** ____
- [ ] **S070** — [Check Sticky Keys / Utility Manager debugger backdoor](../windows-server.md#s070) **Δ:** ____
- [ ] **S071** — [Correct hosts file redirects](../windows-server.md#s071) **Δ:** ____
- [ ] **S072** — [Inventory listening ports and owning processes](../windows-server.md#s072) **Δ:** ____
- [ ] **S073** — [Enable required PowerShell logging](../windows-server.md#s073) **Δ:** ____
- [ ] **S074** — [Protect Security/System event log retention](../windows-server.md#s074) **Δ:** ____
- [ ] **S075** — [Disable LLMNR when required](../windows-server.md#s075) **Δ:** ____
- [ ] **S076** — [Disable NetBIOS over TCP/IP only if compatible](../windows-server.md#s076) **Δ:** ____
- [ ] **S077** — [Disable AutoPlay/AutoRun](../windows-server.md#s077) **Δ:** ____
- [ ] **S078** — [Enable password-protected screen lock](../windows-server.md#s078) **Δ:** ____
- [ ] **S079** — [Enable SmartScreen and IE ESC where available](../windows-server.md#s079) **Δ:** ____
- [ ] **S080** — [Restrict removable-media access only when required](../windows-server.md#s080) **Δ:** ____
- [ ] **S088** — [Secure IIS and role-service dependencies before removing roles](../windows-server.md#s088) **Δ:** ____
- [ ] **S089** — [Inspect certificates and private-key permissions](../windows-server.md#s089) **Δ:** ____
- [ ] **S090** — [Disable legacy TLS only after compatibility check](../windows-server.md#s090) **Δ:** ____
- [ ] **S091** — [Apply IPv6 firewall parity](../windows-server.md#s091) **Δ:** ____
- [ ] **S092** — [Verify final fresh login, role transactions and score](../windows-server.md#s092) **Δ:** ____

**Final shared-baseline score:** __________
