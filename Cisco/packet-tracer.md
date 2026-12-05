# Cisco Packet Tracer - CyberPatriot dCloud VM Guide

**Updated: December 5, 2026.** Use this guide when your round delivers Packet Tracer through Cisco dCloud. Start with the browser/VM workflow, then use the configuration reference for the tasks in your assigned topology.

**Research basis:** The hosted-desktop procedure below is documented in Cisco/CyberPatriot's public dCloud instructions distributed in November 2025. The current CP-19 rules, technical specifications and round scopes were checked on the date above. A public CP-19 replacement for that illustrated walkthrough was not located; current round emails and on-screen instructions take priority if a control has changed. [Sources](#sources)

**Jump to:** [Launch](#vm-start) | [Working in the VM](#work-in-vm) | [Access problems](#vm-recovery) | [IOS baseline](#baseline) | [Connectivity/VLANs](#connectivity) | [Routing](#routing) | [Services](#services) | [Security](#security) | [Advanced](#advanced) | [Network troubleshooting](#troubleshooting) | [Finish](#finish)

[Printable checklist](Checklists/cisco-packet-tracer-checklist.pdf) | [Editable checklist](Checklists/cisco-packet-tracer-checklist.md) | [Networking quiz study guide](cisco-quiz.md)

## What changed

Packet Tracer runs on a **hosted Windows 11 desktop through dCloud Web RDP**. [2] NetAcad supplies the round's launch link; the assessment launcher controls submission. [1][5]

| Where you are working | Purpose | Where to perform network tasks |
|---|---|---|
| Your physical computer and browser | Reach NetAcad and the remote desktop | Browser navigation and connection checks |
| The Windows desktop inside dCloud | Run the supplied assessment application | Follow its launcher and submission instructions |
| Devices drawn inside Packet Tracer | The network you configure | Router/switch **CLI**; simulated PC **Desktop**; simulated server **Services** |

**Practical consequence:** Type IOS commands into the simulated router/switch CLI. Run client tests from the simulated PC. A command prompt on the hosted Windows desktop tests that workstation's network instead. Treat the supplied desktop as the assessment workstation; apply Windows hardening or software changes only if that task is explicitly assigned.

The CP-19 technical page currently lists **Packet Tracer 9.0.0 or higher**. Use the version supplied in the hosted session; the download listing is useful for separate practice installations, not a reason to update the competition desktop. VMware requirements on that page concern the downloaded competition images. [4]

<a id="vm-start"></a>

## 1. Prepare and launch the hosted activity

### Before competition day

- Read the coach's latest round instructions. Confirm the assigned division, tier, module scope, login details and official support route.
- Confirm that the team's dCloud account is registered and that the team can receive its verification messages. Resolve account holds through the coach and official support before the round; old temporary alternate-email advice is not a standing policy. [1][2]
- Check venue access against the current approved website list. CyberPatriot explicitly includes Cisco/dCloud-related sites; ask the venue's IT contact to resolve blocked access. [4]
- Practise using a released training exercise. Keep the checklist and permitted reference material ready, and avoid placing credentials or activity details in this public repository.

### Know which clock governs your work

Under **CP-19 Rules Book section 3003**, the team's uninterrupted four-hour period starts when its first competition image is powered on. Start Cisco after that image, finish all challenges within that period and the allowed round window, and do not preview the actual challenge beforehand. [3]

The documented dCloud practical also starts its own countdown at **Begin Test**. Remaining time there does not extend the team's deadline. A CP-18 Round 2 exception allowed separate scheduling in November 2025; that announcement explicitly limited the exception to that round. [1][3]

### Launch during your permitted period

1. Sign into **NetAcad** and **dcloud.cisco.com** in the same browser profile. Open the assigned round course and use its custom dCloud URL. [1]
2. In the session, select the workstation/PC icon, then **Remote Access > Web RDP**. Allow initialization, which the published guide says can take five minutes. [2]
3. Open **CyberPatriot-Test.exe**, enter the current team UID from the coach, and record the data center and session ID privately. [2]
4. Read the launcher instructions. When ready, choose **Begin Test** and accept its warning. [2]
5. Read every page of the activity instructions and its addressing table before changing devices. Record each requirement as **device -> interface/setting -> expected value -> verification**. [8]

<a id="work-in-vm"></a>

## 2. Work and save inside the VM

### Keep three different actions straight

| Action | What it preserves or completes |
|---|---|
| IOS `copy running-config startup-config` | Saves that simulated device's configuration for its next boot, when required |
| Packet Tracer **File > Save / Ctrl+S** | Saves progress in the managed activity |
| Assessment launcher **End Test**, followed by a successful upload report | Completes the submission workflow |

**Use Ctrl+S frequently. Avoid Save As in the managed dCloud assessment:** the official troubleshooting notes warn that changing the saved file can cause the wrong file to be graded. Local practice copies use their own file instructions. [5]

Before pressing a shortcut, click within the intended remote window. If the browser handles Ctrl+S, return to Packet Tracer and use its **File > Save** menu. For device configuration, enter a few commands at a time and check the prompt/output before continuing; stop at interactive questions such as RSA key size. If a click appears delayed, wait for the result before repeating it.

### Read the task before selecting a recipe

The configuration sections are independent practice examples using private IPv4 and documentation IPv6 addresses. Replace addresses, interface names, VLAN IDs, usernames and secrets with the exact task values. Configure only assigned features. A successful command is not proof that it satisfies the requested policy.

Use **Check Results / Assessment Items** only if the activity exposes them and permits their use. A completion percentage is activity feedback; verify the required network behavior and follow the submission process. Preserve locked controls and assessment files. Cisco's activity documentation explains that instructions and available feedback depend on the activity. [8]

For this season's assigned modules and challenge points, consult the live [Challenges and Scoring Values](https://www.uscyberpatriot.org/challenges-and-scoring-values/) page and the round instructions. The networking reference below covers a wider set of skills than any one round. [7]

<a id="vm-recovery"></a>

## 3. Fix remote-desktop and assessment problems

First identify whether the problem is in the **browser connection**, **assessment launcher**, or **simulated network**. Use this section for the first two; use [network troubleshooting](#troubleshooting) for the devices in the topology.

| Symptom | Action |
|---|---|
| Activity instructions disappeared | In Packet Tracer, select **Window > PT Activity**. [5] |
| Entire Packet Tracer window minimized; normal Alt+Tab misses it | Press **Ctrl+Alt+Shift**, choose **Text Input**, then use on-screen **Alt**, followed by **Tab**. Release/deselect **Alt** afterward. [5] |
| Remote display cuts off controls | Maximize the browser. Use **Ctrl+Alt+Shift > Display** to adjust the remote scaling/fit controls available in that client. Scroll if needed. [6] |
| Packet Tracer accidentally closed | After roughly 30 seconds, use **Relaunch PT** in the assessment launcher. The timer continues. [5] |
| Browser disconnected | Use **dCloud > My Hub > Sessions > View** for the existing session. Check its data center. Reconnect only within your allowed time. [3][5][6] |
| Device clicks or shortcuts behave strangely | Check remote keyboard focus and release any highlighted modifier key. Return to the correct PT window before typing. |
| Upload reports failure | Keep the report and session details; contact the current round's official support immediately for managed-file recovery. [3][5] |
| Login, account hold or website access still fails | Use the round's support instructions. Avoid creating a new assessment session or changing the team identity as a guessed fix. |

During CP-19 competition, use **CPOC's StartEx WebEx tech-support chat** (preferred) or **877-885-5716** to open a support request. Send supporting information by email only when staff request it. This updates the older dCloud PDF's email advice. [3]

Give support the round, team identification requested by staff, data center, session ID, error text and when it occurred. Keep those details private. A support report does not replace any separate score-correction form the coach is instructed to submit.

---

<a id="baseline"></a>

## 4. Read the topology and establish a baseline

Work inside Packet Tracer's simulated devices. The remote Windows desktop is the application host; its operating-system settings are not Cisco router settings.

### Record the assigned design

| Record | What to write down |
|---|---|
| Device | Display label, required IOS hostname, model and role |
| Link | Both device names and exact interface numbers |
| Address | IPv4/mask or IPv6/prefix, gateway, DNS and DHCP/static choice |
| Switching | Access VLAN, voice VLAN if specified, trunk/native/allowed VLANs |
| Routing | Next hop, protocol, area/AS and required remote networks |
| Security | Exact account, password, ACL policy, permitted management source |
| Verification | Which client must reach which server/service; which flow must fail |

The workspace label and IOS hostname can differ. Change the one the task actually names. A requirement for `GigabitEthernet0/0/0` is not interchangeable with `GigabitEthernet0/0`.

**Examples below are independent teaching recipes.** Private IPv4 ranges such as `192.168.10.0/24` and `10.0.0.0/30` are lab examples; `198.51.100.0/24` and `2001:db8::/32` are documentation ranges. Replace example addresses, VLANs, interfaces, names and secrets with the assigned values. A later recipe may use a different interface role; do not paste all recipes into one device.

### Open the correct interface

| Device/task | Click path |
|---|---|
| Router or switch commands | Device → **CLI** → Enter |
| Assigned console-cable connection | Console-connected PC → **Desktop → Terminal**, using assigned serial settings |
| PC address, mask, gateway, DNS | PC → **Desktop → IP Configuration** |
| PC connectivity tests | PC → **Desktop → Command Prompt** |
| Server address | Server → **Desktop → IP Configuration** |
| Server applications | Server → **Services** → requested service |
| Wi-Fi client | Laptop/PC → **Desktop → PC Wireless**, when supported |
| Physical modules/cables | **Physical** tab/view; alter hardware only when required |

Tabs and commands depend on the device and may be locked by the activity. A disabled feature is not an invitation to unlock or replace the activity. [Packet Tracer PC help](https://tutorials.ptnetacad.net/help/default/config_PCs.htm) and [server help](https://tutorials.ptnetacad.net/help/default/config_servers.htm) explain the normal interface.

### IOS modes and inspection

| Prompt | Mode | How to reach it |
|---|---|---|
| `R1>` | User EXEC | Initial CLI |
| `R1#` | Privileged EXEC | `enable` with authorized credentials |
| `R1(config)#` | Global configuration | `configure terminal` from `#` |
| `R1(config-if)#` | Interface configuration | `interface ...` from global configuration |
| `R1(config-line)#` | Console/VTY configuration | `line console 0` or `line vty ...` |
| `R1(config-router)#` | Routing process | `router ospf ...`, for example |

`exit` moves up one configuration level; `end` returns to privileged EXEC. `?` shows available syntax, and Tab completes an unambiguous command. An error caret can mean a wrong mode, unsupported feature or misspelled argument.

Start with these read-only commands:

```text
enable
show version
show running-config
show startup-config
show ip interface brief
```

On switches, inspect `show vlan brief`, `show interfaces trunk`, `show interfaces status` and `show mac address-table`. On routers/L3 switches, inspect `show ip route`. Use only commands the selected device supports.

**Configuration blocks start at privileged EXEC (`#`) and end there unless a step explicitly continues an interactive command.** Run `end` first if currently in a configuration submode; run `enable` if at `>`. Commands change running state immediately. Record the previous setting, make one required change, test it, then save the managed activity with **Ctrl+S**. Follow the [finish procedure](#finish) for IOS startup configuration and final submission.

To undo a change, restore its recorded previous value or remove that specific new command. `copy startup-config running-config` merges configuration; it is not a clean rollback. Do not use `erase startup-config`, `write erase`, `default interface`, `reload` or **Reset Activity** as general troubleshooting shortcuts.

<a id="connectivity"></a>

## 5. Links, endpoint addresses and VLANs

### 5.1 Bring up the required link

Inspect both cable endpoints and their actual ports. On the router/switch:

```text
show ip interface brief
show interfaces gigabitEthernet 0/0
```

| State | Meaning and next check |
|---|---|
| Administratively down | Configuration disabled the interface; enable only if required |
| Down/down | Check other endpoint, cable, device power and interface state |
| Up/down | Physical link exists; inspect Layer 2/protocol details |
| Up/up | Interface/protocol operational; still verify addressing and applications |

Example: address and enable an assigned router LAN interface:

```text
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
end
```

**Verify:** `show ip interface brief`, then ping that gateway from its LAN client. A Layer 2 switch's ordinary physical port does not take an IP address; use its management SVI instead.

For a serial link, check the DCE end with `show controllers serial ...` where supported. Configure a required clock rate on the DCE interface only; match encapsulation at both ends. Do not add a clock rate to Ethernet interfaces.

**Undo:** Restore the old address and administrative state on that exact interface. Do not enable every unused port.

### 5.2 Configure a PC or server address

Open **Desktop → IP Configuration**. Choose **Static** or **DHCP** as assigned. For static IPv4, fill in the host IP, subnet mask, gateway and DNS server. The gateway must be reachable on the host's subnet; DNS is the resolver's address, which may be on another routed subnet.

On **Desktop → Command Prompt**:

```text
ipconfig
ping 192.168.10.1
```

These are simulated PC commands, not router IOS commands or commands for the hosted Windows desktop. Use `tracert` on a Packet Tracer PC and `traceroute` on IOS when available.

**Check the subnet:** `192.168.10.77/26` has mask `255.255.255.192`, network `.64`, broadcast `.127` and ordinary usable hosts `.65–.126`. Avoid network/broadcast addresses and duplicate addresses. A `/24` mask is `255.255.255.0`; a `/30` mask is `255.255.255.252`.

**Verify in order:** same-LAN peer → own gateway → required remote IP → required application by name. A first ping may lose a packet while ARP resolves; repeat once after the link settles. A ping cannot prove DNS, HTTPS or authentication works.

**Undo:** Restore the recorded address mode and values; do not switch an assigned static server to DHCP as a shortcut.

### 5.3 Create VLANs and assign access ports

Example: VLAN 10 for a single client on `Fa0/5`:

```text
configure terminal
vlan 10
name STUDENTS
exit
interface fastEthernet 0/5
switchport mode access
switchport access vlan 10
no shutdown
end
```

**Verify:** `show vlan brief` and `show interfaces fastEthernet 0/5 switchport`. Check that the intended client is physically connected to `Fa0/5`; a correct VLAN on an unused port does not help it.

### 5.4 Configure the trunk between the correct devices

Inspect `show interfaces trunk` before changing anything. Example: allow VLANs 10 and 20 on an existing intended trunk, preserving its other allowed VLANs:

```text
configure terminal
interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan add 10,20
no shutdown
end
```

`switchport trunk allowed vlan 10,20` without `add` replaces the allowed list. Use replacement only when that exact list is required. If all VLANs are currently allowed, adding 10 and 20 does not restrict the trunk to those two.

Match the native VLAN and permitted VLANs at both ends. Some multilayer switch models require `switchport trunk encapsulation dot1q` before `switchport mode trunk`; fixed-802.1Q models such as the simulated 2960 do not accept that encapsulation command. Use `?` and the actual model.

**Verify:** `show interfaces trunk`, `show vlan brief`, and traffic across the uplink. A trunk port need not appear as an ordinary access port in `show vlan brief`.

**Undo:** Restore the original port mode, native VLAN and allowed list. Preserve required management/voice VLANs.

### 5.5 Give a Layer 2 switch a management address

Example assumes VLAN 99 and gateway `192.168.99.1` already belong to the assigned design:

```text
configure terminal
vlan 99
exit
interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.99.1
end
```

The management SVI needs its VLAN and an active forwarding Layer 2 member or trunk carrying that VLAN. `no shutdown` alone may not bring the SVI up. This address manages the switch; it does not make a Layer 2 switch route user traffic.

**Verify:** `show ip interface brief`, VLAN/trunk checks and ping/SSH from the authorized management host. On a multilayer switch with `ip routing` enabled, use routing-table routes instead of relying on `ip default-gateway`.

<a id="routing"></a>

## 6. Inter-VLAN and remote-network routing

### 6.1 Router-on-a-stick

Use this design only when the assigned router uplink carries multiple VLANs. Its switch port must be a trunk. Example for VLANs 10 and 20:

```text
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
end
```

For this tagged design the parent interface normally has no conflicting LAN IP. Inspect existing addressing before removing anything. A native VLAN subinterface uses the `native` keyword only when required and matched to the switch.

**Verify:** `show ip interface brief`, `show ip route`, both PCs' gateways, trunk VLANs and permitted inter-VLAN traffic. Do not add static routes between networks already directly connected to this router.

**Undo:** Restore the exact subinterface address/encapsulation and parent state. Removing a subinterface also removes its attached settings.

### 6.2 Route on a multilayer switch

This is an alternative gateway design, not an extra copy of the router-on-a-stick gateway:

```text
configure terminal
ip routing
vlan 10
exit
vlan 20
exit
interface vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 192.168.20.1 255.255.255.0
no shutdown
end
```

**Verify:** both SVIs are operational, connected routes exist, access/trunk VLAN membership is correct and clients use the appropriate SVI as gateway. Do not duplicate these gateway addresses on another device unless the activity explicitly uses a supported redundancy protocol.

For an assigned routed physical port on a capable switch, use `no switchport` before its `ip address`; do not convert an existing access/trunk port without checking its dependencies.

### 6.3 Static and default routes

Example: R1 reaches remote LAN `192.168.30.0/24` through directly reachable neighbor `10.0.0.2`:

```text
configure terminal
ip route 192.168.30.0 255.255.255.0 10.0.0.2
end
```

A default route is separate and appropriate only toward the assigned upstream:

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.0.2
end
```

**Verify:** ping the next hop, inspect `show ip route`, test a remote host and inspect the return route on the other router. The most specific matching prefix wins forwarding; administrative distance compares route sources for the same prefix.

**Undo:** from global configuration, remove only the exact inserted route, for example `no ip route 192.168.30.0 255.255.255.0 10.0.0.2`, and restore any previous route.

### 6.4 OSPF

Example: R1 has LAN `192.168.10.0/24` and neighbor link `10.0.0.0/30` on `Gi0/1`, both in area 0:

```text
configure terminal
router ospf 1
passive-interface default
no passive-interface gigabitEthernet 0/1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
end
```

Use the assigned process/area/interface values. This example intentionally forms neighbors only on `Gi0/1`; retain any other required neighbor-facing interfaces in an existing topology. The process ID is local to the router; router IDs must be unique. Set an explicitly required router ID carefully because changing an active process may require a disruptive restart before it takes effect.

**Verify:** `show ip protocols`, `show ip ospf neighbor`, `show ip ospf interface brief` and `show ip route`. Expect FULL for a normal two-router adjacency; some non-DR router pairs on a multiaccess segment legitimately remain 2WAY. Check area, mask, hello/dead timers, authentication and passive state if neighbors fail.

**Undo:** restore the changed network/area/passive settings. Do not delete the whole OSPF process or clear every adjacency to fix one mismatch.

### 6.5 EIGRP and RIPv2, only when assigned

Classic EIGRP example using AS 100:

```text
configure terminal
router eigrp 100
network 192.168.10.0 0.0.0.255
network 10.0.0.0 0.0.0.3
no auto-summary
end
```

Check `show ip eigrp neighbors`, `show ip protocols` and `show ip route eigrp`. Peers need compatible AS and interface settings. Use the assigned passive-interface policy rather than advertising indiscriminately.

RIPv2 is a different example, not an addition to the EIGRP recipe:

```text
configure terminal
router rip
version 2
no auto-summary
network 192.168.10.0
network 10.0.0.0
end
```

RIP's `network` statements select classful major networks; they do not take the OSPF-style wildcard/area syntax. Inspect `show ip protocols` and `show ip route rip`. RIP counts up to 15 hops; 16 is unreachable.

**Undo:** restore the specific process settings that changed. Do not substitute one routing protocol for the required protocol just because it restores ping.

<a id="services"></a>

## 7. DHCP and server applications

### 7.1 Router DHCP pool

First locate the intended DHCP server. Do not create another server merely because a client has no lease. Example router pool reserves `.1–.20` for fixed devices:

```text
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool VLAN10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.10
end
```

**Verify:** `show ip dhcp pool`, `show ip dhcp binding`, then a designated PC's **Desktop → IP Configuration → DHCP**. Check its actual IP, mask, gateway and DNS with `ipconfig`. Protect every assigned static address from the pool, not only the gateway.

### 7.2 Relay to a DHCP server on another subnet

Apply the helper on the routed interface receiving the client's broadcasts:

```text
configure terminal
interface gigabitEthernet 0/0.10
ip helper-address 192.168.20.10
end
```

The remote server needs a pool for the client's subnet, and both sides need routes. A router acting only as relay will not necessarily show the server's leases in its own `show ip dhcp binding`; inspect the actual server and client instead.

**Undo for DHCP:** restore the exact pool option or helper address. Do not clear every lease or delete a working pool to correct one DNS value.

### 7.3 Configure Packet Tracer Server services

Give the server its required fixed address first. In **Services**, enable only assigned services and use the exact records/accounts from the task. [Cisco's server help](https://tutorials.ptnetacad.net/help/default/config_servers.htm) documents these controls.

| Service | Configuration | Functional verification |
|---|---|---|
| DHCP | Pool name, gateway, DNS, starting address, mask, maximum users; **Add/Save** | Client receives every required value |
| DNS | Turn on DNS; add required A/CNAME or other supported records | Client resolves the assigned name |
| HTTP/HTTPS | Enable required protocol; edit content only if requested | PC **Desktop → Web Browser** loads assigned URL |
| Email | SMTP/POP3, domain, accounts; configure client **Desktop → Email** | Send and receive between test accounts |
| FTP | Required user, password and permissions | PC command prompt connects and performs an allowed transfer |
| TFTP | Enable required file service | Requested device transfer succeeds; confirm filename |
| NTP/Syslog | Enable assigned server function | Device synchronizes or messages appear as required |

A working page by IP but not by hostname points toward DNS, provided both tests target the same service. Check the client's DNS field, the server record and UDP/TCP filtering. Do not change the gateway to the DNS server's IP unless the task actually uses one device for both roles.

**Undo:** restore the individual service toggle, record, user permission or pool value. Leave unrelated required applications intact.

<a id="security"></a>

## 8. Device access, switch protections and ACLs

### 8.1 Hostnames, secrets, console and SSH

Inspect `show running-config`, `show line` and `show ip ssh`. Preserve the current console session while testing new access. Replace every uppercase placeholder with the exact assigned value; never enter handbook placeholder passwords literally.

Example for a device whose task requires local-user SSH authentication:

```text
configure terminal
hostname LAB-SW1
enable secret REPLACE_ENABLE_SECRET
username labadmin privilege 15 secret REPLACE_USER_SECRET
ip domain-name lab.example
end
```

Use privilege 15 only for an assigned full administrator. Keep existing AAA if the activity requires it; do not replace it with local authentication without instructions.

If a suitable SSH key does not already exist, generate one using the supported syntax. The following is deliberately split at the interactive prompt:

```text
configure terminal
crypto key generate rsa
```

When asked for the modulus, enter the required supported size; use **2048 bits or stronger** for a practice device that supports it. If the device rejects the command/size, inspect `crypto key generate rsa ?` and its supported options. Do not automatically fall back to a weaker key or replace an existing key just to follow the example. Continue at `(config)#`; if you skipped key generation because a suitable key already exists, enter `configure terminal` first:

```text
ip ssh version 2
line vty 0 4
login local
transport input ssh
exec-timeout 5 0
end
```

This sample covers VTY 0–4. If `show running-config` or `line vty ?` shows additional lines such as 5–15, apply the assigned policy to those as well. When supported, selecting `line vty 0 15` covers that whole range. [Cisco SSH guidance](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html) confirms the hostname/domain, keys, authentication and VTY requirements.

For a task requiring a **console line password**, use:

```text
configure terminal
line console 0
password REPLACE_CONSOLE_PASSWORD
login
exec-timeout 5 0
logging synchronous
end
```

If the task instead requires a **local-user console login**, create the authorized user first and use `login local` on the console. A line `password` and local-user authentication are different mechanisms; follow the required one. `exec-timeout 5 0` means five minutes, zero seconds; use the assigned timeout.

Other exact-task settings may include `banner motd`, `security passwords min-length` and `service password-encryption`. Use a banner delimiter absent from its required text. Password obfuscation is not equivalent to a strong secret hash, and adding a length policy can interfere with task-specified credentials.

**Verify:** inspect all VTY ranges; confirm SSH v2 and a reachable management address. From the authorized simulated PC:

```text
ssh -l labadmin 192.168.99.2
```

Test a **new** session and its required privilege. Confirm Telnet is refused if SSH-only access was requested.

**Undo:** use the preserved console session to restore the exact prior login/transport/account settings. Do not remove all users, keys or VTY access as a shortcut.

### 8.2 Port security

Identify a genuine endpoint access port and the required MAC count. Example for one approved PC:

```text
configure terminal
interface fastEthernet 0/5
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
end
```

Use `switchport port-security mac-address sticky` only when sticky learning is requested; learn the authorized endpoint, not an accidental first sender. A phone plus PC can require more than one MAC. Do not apply this example to a switch uplink.

**Verify:** `show port-security interface fastEthernet 0/5`, `show mac address-table` and approved-client traffic. `restrict` drops violating traffic while counting/reporting it; `shutdown` can error-disable the port. Use the task's violation mode.

**Undo/recover:** restore the original maximum, mode and specific secure/sticky MAC entry. Correct the violation before an authorized interface `shutdown` / `no shutdown` recovery; do not clear all switch security.

### 8.3 STP, PortFast and BPDU Guard

Inspect `show spanning-tree` and identify the intended root and redundant links. A blocking/discarding port can be normal loop prevention.

For a confirmed host-facing port, when required:

```text
configure terminal
interface fastEthernet 0/5
spanning-tree portfast
spanning-tree bpduguard enable
end
```

**Verify:** the host works, the intended spanning tree remains and the port is not unexpectedly error-disabled. BPDU Guard can disable a port receiving BPDUs. Do not apply endpoint settings indiscriminately to inter-switch links, or disable STP to make every link green.

**Undo:** restore the individual original interface settings. Find and remove the unintended switch/loop before recovering a guard-disabled port.

### 8.4 Extended IPv4 ACL: translate the policy first

Write down **source → destination → protocol/port → permit/deny → interface/direction**. `in` and `out` are relative to the router interface. ACL entries use first-match order and have an implicit deny at the end. A wildcard `0.0.0.255` matches a `/24`; it is not its subnet mask.

Example policy: block HTTP from VLAN 10 to one server, permit other IP traffic. On this router, VLAN 10 enters `Gi0/0.10`:

```text
configure terminal
ip access-list extended STUDENT_HTTP
deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 80
permit ip any any
exit
interface gigabitEthernet 0/0.10
ip access-group STUDENT_HTTP in
end
```

This deliberately allows other IP traffic; it is not a generic policy for every task. Port 443 is separate from port 80. Preserve existing required rules and the previous interface binding before changing either.

**Verify:** `show access-lists`, `show ip interface gigabitEthernet 0/0.10`, a prohibited HTTP attempt and a permitted application test. A blocked ping is not proof that HTTP filtering is correct. Counters can be limited in the simulator.

**Targeted undo:** remove this new binding, then restore the old binding if one existed:

```text
configure terminal
interface gigabitEthernet 0/0.10
no ip access-group STUDENT_HTTP in
end
```

Do not delete an ACL still used elsewhere. Ordinary interface ACLs are not automatically stateful; account for required reply traffic and other interfaces' policies.

### 8.5 Standard ACL and VTY management restriction

A standard IPv4 ACL matches source addresses. Example permits management clients from `192.168.99.0/24` on VTY 0–4:

```text
configure terminal
ip access-list standard MGMT_SOURCES
permit 192.168.99.0 0.0.0.255
exit
line vty 0 4
access-class MGMT_SOURCES in
end
```

Apply the required policy to every actual VTY range, keep console access and test fresh allowed/denied SSH sessions. A VTY uses `access-class`; a routed interface uses `ip access-group`. An IPv4 ACL does not filter IPv6 traffic.

**Undo:** remove only the new `access-class MGMT_SOURCES in` binding in the affected VTY ranges, then restore the previous policy.

<a id="advanced"></a>

## 9. Additional features when the activity requires them

### 9.1 EtherChannel / LACP

Confirm intended member ports, matching speed/duplex, trunk/native/allowed VLAN configuration and peer settings. Example for an assigned pair of matching Layer 2 trunk ports:

```text
configure terminal
interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 10,20
end
```

The example sets an exact allowed list; preserve other required VLANs if adapting an existing channel. Configure the peer consistently. LACP can form with active/active or active/passive; passive/passive does not initiate negotiation. [Cisco's EtherChannel guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_2_e/configuration/guide/b_1522e_2960_2960c_2960s_2960sf_2960p_cg/m_1522e_layer2_etherchanl_2960_2960s_cg.html) describes compatibility requirements.

**Verify:** `show etherchannel summary` and `show interfaces trunk`. Read the flag legend; confirm the intended members are bundled, not suspended or operating individually. Test traffic.

**Undo:** restore the recorded member and port-channel configurations together. Removing a channel can change loop prevention and disconnect an uplink.

### 9.2 NAT / PAT

NAT translates addresses; PAT overload shares an outside address using transport identifiers. It does not create missing routes or real Internet connectivity inside Packet Tracer.

Example assumes `Gi0/0` already serves inside `192.168.10.0/24`, and `Gi0/1` already has the assigned outside address and upstream route. First ensure ACL 10 is unused or already the intended NAT selector:

```text
configure terminal
access-list 10 permit 192.168.10.0 0.0.0.255
interface gigabitEthernet 0/0
ip nat inside
exit
interface gigabitEthernet 0/1
ip nat outside
exit
ip nat inside source list 10 interface gigabitEthernet 0/1 overload
end
```

ACL 10 here selects sources for translation; it is not automatically an interface firewall. See [Cisco NAT configuration](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/13772-12.html).

**Verify:** generate allowed client traffic to the configured external test server, then inspect `show ip nat translations` and `show ip nat statistics`. An idle translation table can be empty. Check upstream and return routes before rewriting NAT.

**Undo:** remove the exact new overload mapping and restore interface NAT roles. Preserve any ACL used by another feature.

### 9.3 Wireless

1. Select the assigned AP/wireless router → **Config** or **GUI** as available.
2. Set the exact SSID, supported task-required security mode and passphrase. Configure LAN/WAN/DHCP only for the device's assigned role.
3. On the client, confirm a compatible wireless adapter. If a module change is required, follow the device's physical power-off procedure.
4. Open **Desktop → PC Wireless**, associate with the exact SSID, then check IP/gateway/DNS.

WPA2-Personal/AES is common in simplified labs; use the activity's supported requirement. Do not invent a WPA3 option on a device that lacks it. Enterprise authentication also needs the specified server configuration.

**Verify:** association, correct address, gateway and application access. **Undo:** restore the individual SSID/security/address values and reconnect the test client.

### 9.4 IPv6

Example routed LAN using the documentation prefix:

```text
configure terminal
ipv6 unicast-routing
interface gigabitEthernet 0/0
ipv6 address 2001:DB8:10::1/64
no shutdown
end
```

Example remote-prefix route through an assigned reachable global next hop:

```text
configure terminal
ipv6 route 2001:DB8:20::/64 2001:DB8:12::2
end
```

If using a link-local next hop, the route also needs its outgoing interface, for example `ipv6 route 2001:DB8:20::/64 gigabitEthernet 0/1 FE80::2`. Use the actual neighbor and interface.

**Verify:** `show ipv6 interface brief`, `show ipv6 route`, client IPv6 configuration and an allowed end-to-end IPv6 ping. Neighbor Discovery replaces IPv4 ARP; a link-local address alone does not prove off-link routing. IPv4 success does not verify IPv6.

**Undo:** remove only the specific new address/route and restore prior settings. Do not disable IPv6 globally on a required dual-stack network.

### 9.5 DHCP snooping and Dynamic ARP Inspection

Use these only on a supported device when assigned. Inspect available `show ip dhcp snooping`, `show ip dhcp snooping binding` and `show ip arp inspection` output first.

DHCP snooping trusts the path receiving legitimate server messages; trusting every endpoint defeats that boundary. DAI checks IP/MAC bindings, commonly learned from DHCP snooping. Static-address devices need an appropriate supported allowance such as an ARP ACL. Enabling DAI without usable bindings can break legitimate ARP. [Cisco's DAI troubleshooting guide](https://www.cisco.com/c/en/us/support/docs/switches/lan-switch-software/222274-troubleshoot-dynamic-arp-inspection-dai.html) explains these dependencies.

**Verify:** approved DHCP renewals and ARP/connectivity for both dynamic and static hosts. **Undo:** restore the exact affected VLAN feature/trust policy; do not solve a bad trust boundary by trusting all client ports.

### 9.6 Logging, NTP and neighbor discovery

Inspect `show clock`, `show logging`, `show cdp neighbors`, `show lldp neighbors` and `show users` where supported. Missing CDP/LLDP output can reflect an intentionally disabled protocol.

Example uses assigned lab server `192.168.20.10` for time and logs:

```text
configure terminal
service timestamps log datetime msec
logging buffered 16384 informational
logging 192.168.20.10
ntp server 192.168.20.10
end
```

Configure only required destinations/features. Packet Tracer support varies. **Verify:** routing to the server, enabled services, `show logging`, `show clock` and `show ntp associations` when available. Accurate time alone does not prove a remote syslog message arrived; inspect the server.

**Undo:** remove only the new server/log setting and restore the old one. Avoid clearing logs. Enable SNMP or discovery protocols only if required; use supported task-specific security settings.

<a id="troubleshooting"></a>

## 10. Diagnose the symptom and test the actual requirement

### Find the first broken dependency

| Symptom | First checks | Next checks |
|---|---|---|
| Link down | Correct cable/port, power, `shutdown` state at both ends | Module/media, error-disable or serial clock/encapsulation |
| Same-VLAN peers fail | Unique IP/mask and access VLAN | Trunk carries VLAN, STP, port security |
| Gateway unreachable | Host subnet and connected VLAN | SVI/subinterface, parent link, ACL |
| Remote network fails | Own gateway, route and next-hop reachability | Return route, destination gateway, ACL |
| DHCP fails | Server location, pool, VLAN, available addresses | Client-facing helper, routing, snooping trust |
| Name fails but IP works | Client DNS field and server record/service | DNS filtering and same destination/protocol |
| SSH fails | Management reachability | RSA/SSH status, user, all VTY ranges, transport/access-class |
| Port suddenly disabled | Port-security/BPDU Guard cause | Correct violation before targeted recovery |
| Trunk/channel incomplete | Both ends' mode/native/allowed VLANs | LACP compatibility and member flags |
| IPv4 works, IPv6 fails | IPv6 address/prefix/gateway | IPv6 forwarding, neighbor discovery, routes and IPv6 ACL |
| Commands accepted but task incomplete | Exact device, hostname, interface and task values | Required method, missing dependency, saved activity |

### Use Simulation for one specific flow

Switch from **Realtime** to **Simulation** if available. Filter for the relevant protocols, such as ARP/ICMP for a gateway ping or DHCP for a lease. Generate one test from the actual source client, then use **Capture/Forward** or **Auto Capture/Play** to locate the first failed step. Return to Realtime and retest the application afterward.

A red PDU can be the correct result for intentionally denied traffic. A successful generic ping can miss a wrong service port, DNS record, account or security policy.

### Read activity feedback correctly

Use **Check Results / Assessment Items** only when those controls exist and their use is allowed. They may be hidden or limited. A visible completion percentage is not necessarily the official competition score. Inspect the assigned task and the relevant configuration instead of editing or trying to reveal assessment data.

For each completed task, record **device/interface → changed value → functional test → result**. Test required permitted traffic and required denials, inspect the final running state, and save with **Ctrl+S** inside the managed activity. Then use the [submission procedure](#finish).

<a id="finish"></a>

## 11. Verify, save and submit

### Check the actual requirements

- Match each requested hostname, IP/prefix, VLAN, interface and service to the activity text.
- Test local links/gateways, required remote destinations and the actual application. Test allowed and blocked traffic where filtering is assigned.
- Recheck management access and any settings you changed during troubleshooting.
- Save the verified IOS configuration on each changed device when required. Reach privileged EXEC (`#`) first: use `end` from configuration mode or `enable` from user EXEC (`>`).

```text
copy running-config startup-config
```

At the destination-filename prompt, accept the default when appropriate. This saves IOS state; the activity still needs its own save.

### Complete the assessment

1. Save the activity with **Ctrl+S**.
2. Close Packet Tracer and accept its save prompt if shown.
3. In the assessment launcher, select **End Test**.
4. Wait for the upload result. Privately retain the permitted confirmation/receipt, including submission ID and session information.
5. After confirmed completion, use **Exit Application**. If upload fails, follow [the recovery section](#vm-recovery) immediately. [2]

Reserve several minutes of your permitted period for this process. Treat **End Test** as final submission, not a progress check. Browser closure alone does not confirm a submitted activity.

<a id="sources"></a>

## 12. Sources and maintenance notes

**Competition and delivery sources, checked December 5, 2026:**

1. [CyberPatriot CP-18 Round 2 Download Instructions](https://myemail.constantcontact.com/CP-18-Round-2-Download-Instructions.html?aid=Ux928r7WGlk&soid=1103877561963), November 13-16, 2025 round: official dCloud rollout instructions and the explicitly temporary scheduling exception. Historical context, not the current schedule.
2. [Cisco NetAcad CyberPatriot HelpDocument: dCloud registration and Packet Tracer](https://files.constantcontact.com/b6eda340101/02aca5b0-6f41-4f76-856c-41bff4f84f98.pdf), distributed with that announcement: illustrated launch, completion and session recovery; see PDF pages 6-15.
3. [CP-19 Rules Book](https://www.uscyberpatriot.org/documents/rules-book), signed September 2, 2026: sections 3002-3003 for support and timing, and 4002 for score correction; current rules and round communications control. [Rules landing page](https://www.uscyberpatriot.org/rules-book/).
4. [CyberPatriot Technical Specifications](https://www.uscyberpatriot.org/technical-specifications/): current software requirements and venue website access.
5. [Cisco dCloud Video Guide & Troubleshooting](https://files.constantcontact.com/b6eda340101/1b7e6780-d6e6-4f37-93fb-0ca239195bec.pdf): Save versus Save As, Relaunch PT, window recovery and submission. [Linked walkthrough video](https://youtu.be/2whhIVrXfP8).
6. [Cisco: browser-based dCloud Remote Desktop client](https://content.ciscodcloud.com/content/cisco-dcloud/us/en/home/support/help/using-dcloud/access_demo_wkstn.html): general remote-session navigation and display controls. Follow the CyberPatriot launch link for your assigned assessment.
7. [CyberPatriot Challenges and Scoring Values](https://www.uscyberpatriot.org/challenges-and-scoring-values/): live round/module scope; subject to change.
8. [Cisco Packet Tracer: Running Activity Files](https://tutorials.ptnetacad.net/help/default/activityWizard_run.htm): activity instructions, file behavior and assessment interface. Its general local-file advice does not override the dCloud managed-file workflow.

The guide uses original practice examples and public documentation. It does not contain a competition topology, answer file, team credential, UID or grading modification. Packet Tracer implements a subset of IOS; confirm commands against the selected device's help and assigned course.
