# Cisco Packet Tracer - dCloud VM Checklist

**96 tasks | 4 printable pages | Updated 2026-12-05**

Use the [complete Packet Tracer guide](../packet-tracer.md) for launch, recovery, commands, and sources. Print the matching [PDF](cisco-packet-tracer-checklist.pdf) on US Letter at Actual Size. Check a task after verifying it; write **N/A** when it is not assigned. Current round instructions take priority.

**Keep completed copies private.** Do not commit team identifiers, credentials, session links, live task details, or results to this public repository. The Markdown and PDF use the same task IDs and order. For private digital tracking, replace `[ ]` with `[x]` in your own copy.

**Round/date:** ____________________ **Private activity label:** ____________________

## 01. Launch the assigned dCloud session

*Guide: [VM start](../packet-tracer.md#vm-start)*

- [ ] **C001** - Confirm current round instructions and the team's competition deadline.
- [ ] **C002** - Verify permitted references and account access before competing.
- [ ] **C003** - Open the assigned dCloud link in the authenticated browser.
- [ ] **C004** - Confirm the intended team/session; keep identifiers private.
- [ ] **C005** - Open the assigned Windows workstation through Web RDP.
- [ ] **C006** - Follow the guide's test-launcher and UID procedure.
- [ ] **C007** - Locate the test controls before beginning.
- [ ] **C008** - Begin the test when ready; record the permitted deadline.

## 02. Read tasks and inspect the baseline

*Guide: [Work in the VM](../packet-tracer.md#work-in-vm) / [Baseline](../packet-tracer.md#baseline)*

- [ ] **C009** - Distinguish hosted Windows, Packet Tracer PCs, and device IOS terminals.
- [ ] **C010** - Read every activity requirement, including settings that must remain.
- [ ] **C011** - Map device names, models, actual ports, and cable endpoints.
- [ ] **C012** - Record the assigned IP plan, VLANs, gateways, and services privately.
- [ ] **C013** - Inspect current device configuration and save original values privately.
- [ ] **C014** - Check interface state, VLANs, trunks, routes, and existing ACLs.
- [ ] **C015** - Confirm CLI mode and supported syntax with `?` before changes.
- [ ] **C016** - Save progress with `Ctrl+S`; do not use Save As.

## 03. Check links and endpoint addressing

*Guide: [Connectivity](../packet-tracer.md#connectivity)*

- [ ] **C017** - Verify cable/media compatibility and the actual interface at each end.
- [ ] **C018** - Distinguish administratively down, down/down, and up/up states.
- [ ] **C019** - Enable only required ports; preserve intentionally disabled interfaces.
- [ ] **C020** - Check each PC/server's static or DHCP selection.
- [ ] **C021** - Verify unique host addresses, masks, and ordinary subnet host ranges.
- [ ] **C022** - Confirm each endpoint's own-subnet gateway and assigned DNS server.
- [ ] **C023** - Use the simulated PC's `ipconfig` and test its local gateway.
- [ ] **C024** - Verify required same-VLAN traffic before investigating remote routing.

## 04. Configure VLANs and trunks

*Guide: [Connectivity](../packet-tracer.md#connectivity)*

- [ ] **C025** - Verify exact assigned VLAN IDs and names with `show vlan brief`.
- [ ] **C026** - Create only missing required VLANs.
- [ ] **C027** - Match each endpoint port's access mode and access VLAN.
- [ ] **C028** - Identify switch uplinks and router-on-a-stick links before trunking.
- [ ] **C029** - Verify operational trunk mode and supported encapsulation at both ends.
- [ ] **C030** - Match native VLANs and required allowed VLANs across each trunk.
- [ ] **C031** - Preserve required management/voice VLANs when editing allowed lists.
- [ ] **C032** - Verify trunk output and required client traffic after changes.

## 05. Verify gateways and inter-VLAN routing

*Guide: [Routing](../packet-tracer.md#routing)*

- [ ] **C033** - Identify whether the design uses router subinterfaces or Layer 3 SVIs.
- [ ] **C034** - Verify the router's physical trunk-facing interface is enabled.
- [ ] **C035** - Match each subinterface's 802.1Q VLAN ID and assigned address.
- [ ] **C036** - Verify each required SVI's VLAN exists and has an active member path.
- [ ] **C037** - Enable `ip routing` only on a capable device when required.
- [ ] **C038** - Use the assigned management SVI/gateway on Layer 2 switches.
- [ ] **C039** - Match clients' gateways to their own VLAN's routed interface.
- [ ] **C040** - Test each gateway and permitted inter-VLAN traffic.

## 06. Check static and dynamic routing

*Guide: [Routing](../packet-tracer.md#routing)*

- [ ] **C041** - Inspect `show ip route` for connected and required remote networks.
- [ ] **C042** - Verify static route prefixes and reachable next-hop addresses.
- [ ] **C043** - Check the default route only where the design requires one.
- [ ] **C044** - Confirm return routes, including the destination host's gateway.
- [ ] **C045** - Match the assigned dynamic protocol, networks, areas, or AS numbers.
- [ ] **C046** - Verify expected neighbors and learned routes on both ends.
- [ ] **C047** - Use OSPF FULL/2WAY expectations appropriate to the actual topology.
- [ ] **C048** - Test an approved remote host; trace an unexpected failure.

## 07. Verify DHCP and DNS

*Guide: [Services](../packet-tracer.md#services)*

- [ ] **C049** - Identify the actual DHCP server and its client networks.
- [ ] **C050** - Verify pool subnet, mask, gateway, DNS, and available addresses.
- [ ] **C051** - Exclude required static addresses from dynamic allocation.
- [ ] **C052** - Check the client-facing relay/helper when DHCP is remote.
- [ ] **C053** - Check snooping trust on the legitimate server path if configured.
- [ ] **C054** - Test a permitted client's lease and all received IP settings.
- [ ] **C055** - Verify the assigned DNS service, exact records, and client DNS address.
- [ ] **C056** - Resolve or open the required hostname from a simulated client.

## 08. Test applications and wireless

*Guide: [Services](../packet-tracer.md#services) / [Advanced features](../packet-tracer.md#advanced)*

- [ ] **C057** - Verify server IP settings before changing application services.
- [ ] **C058** - Test required HTTP/HTTPS pages by assigned IP and hostname.
- [ ] **C059** - Verify FTP accounts/permissions and required FTP/TFTP filenames and transfers.
- [ ] **C060** - Test mail domains/accounts and send/receive only when required.
- [ ] **C061** - Verify assigned NTP/syslog destinations without enabling unrelated services.
- [ ] **C062** - Match the exact wireless SSID, security mode, and passphrase.
- [ ] **C063** - Confirm the client adapter, association, and DHCP/static settings.
- [ ] **C064** - Test the wireless client's gateway and required application.

## 09. Verify device management and SSH

*Guide: [Security](../packet-tracer.md#security)*

- [ ] **C065** - Match required hostnames, domains, accounts, and secrets exactly.
- [ ] **C066** - Verify console login requirements while retaining recovery access.
- [ ] **C067** - Check existing SSH keys and supported key-generation syntax.
- [ ] **C068** - Verify SSH version and required local authentication.
- [ ] **C069** - Apply required transport/login settings to every actual VTY range.
- [ ] **C070** - Check management IP, gateway/routes, and any VTY access restrictions.
- [ ] **C071** - Test a new authorized SSH login; verify SSH-only policy if assigned.
- [ ] **C072** - Check assigned banners/timeouts without inventing extra security tasks.

## 10. Verify ACLs and switch protections

*Guide: [Security](../packet-tracer.md#security)*

- [ ] **C073** - List permitted and prohibited source/destination/protocol/port combinations.
- [ ] **C074** - Verify ACL wildcard masks, entry order, and implicit-deny effects.
- [ ] **C075** - Confirm the correct interface or VTY binding and direction.
- [ ] **C076** - Test both permitted and prohibited flows; preserve required management.
- [ ] **C077** - Match port-security MAC limits, sticky entries, and violation mode.
- [ ] **C078** - Apply PortFast/BPDU Guard only to the appropriate endpoint ports.
- [ ] **C079** - Check expected STP forwarding/blocking and any err-disabled ports.
- [ ] **C080** - Fix the violation cause before restoring an affected port.

## 11. Inspect advanced features and failures

*Guide: [Advanced features](../packet-tracer.md#advanced) / [Troubleshooting](../packet-tracer.md#troubleshooting)*

- [ ] **C081** - Match EtherChannel members, negotiation, and trunk/VLAN settings.
- [ ] **C082** - Verify the bundle with `show etherchannel summary` when supported.
- [ ] **C083** - Check required NAT inside/outside interfaces, selection ACL, and mapping.
- [ ] **C084** - Generate permitted traffic and inspect NAT translations.
- [ ] **C085** - Verify assigned IPv6 prefixes, addresses, gateways, and routing.
- [ ] **C086** - Test authorized IPv6 reachability separately from IPv4.
- [ ] **C087** - Diagnose link, VLAN, address, route, ACL, then application dependencies.
- [ ] **C088** - Use permitted Simulation filters to locate a failing exchange if needed.

## 12. Verify, save, and finish

*Guide: [Finish](../packet-tracer.md#finish) / [Recovery](../packet-tracer.md#vm-recovery)*

- [ ] **C089** - Recheck activity requirements; remove no required working configuration.
- [ ] **C090** - Retest required applications and allowed/denied flows after final edits.
- [ ] **C091** - Save verified IOS settings to startup-config where required.
- [ ] **C092** - Return to Realtime and record permitted feedback privately.
- [ ] **C093** - Use the guide's recovery steps for disconnections; avoid resets.
- [ ] **C094** - Confirm no example addresses, credentials, or unfinished changes remain.
- [ ] **C095** - Save final Packet Tracer progress with `Ctrl+S`, without Save As.
- [ ] **C096** - Complete End Test, confirm successful upload, and keep the receipt private.

---

### Private completion notes

**N/A task IDs/reasons:** _______________________________________________________________

**Required tests passed:** _____________________________________________________________

**Unresolved items:** __________________________________________________________________

**Final completion confirmed / reviewer / time:** _______________________________________
