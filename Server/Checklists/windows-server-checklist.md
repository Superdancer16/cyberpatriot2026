# Windows Server — choose one four-hour route

Start with [Windows Server identification and the shared guide](../windows-server.md). Complete preparation **S001–S005**, identify the actual role, then follow **one** role guide's timed route. Keep its tracker and the [shared tracker](windows-server-common-checklist.md) open together.

| Result | Detailed guide | Role tracker |
|---|---|---|
| ProductType 3; DomainRole 2; PartOfDomain False | [Standalone / workgroup](../windows-server-standalone.md) | [12 role cards](windows-server-standalone-checklist.md) |
| ProductType 3; DomainRole 3; PartOfDomain True | [Domain Member](../windows-server-member.md) | [16 role cards](windows-server-member-checklist.md) |
| ProductType 2; DomainRole 4 or 5 | [Domain Controller](../windows-server-dc.md) | [27 role cards](windows-server-dc-checklist.md) |

The shared **63 cards** include conditional IIS/FTP/DNS/DHCP/SMB and advanced checks. Use the applicable ones **inside the same four hours**; do not finish all shared cards and then start another full role pass. All three routes reserve **3:30–4:00** for final verification, necessary restart and recovery.

Check **verified / N/A with reason / unresolved with reason**, and record actual score changes. A missing required service is unresolved. Keep passwords out of the tracker. The active image README decides accounts, services and exact requirements.

**Image:** __________ **Version/build:** __________ **Core/Desktop:** __________
**DomainRole / chosen route:** __________ **Starting score/time:** __________
