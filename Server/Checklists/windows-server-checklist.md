# Windows Server — choose one complete checklist

Start with [Windows Server — beginning and identification](../windows-server.md). Complete **S001–S002** there, then open **one complete role guide and its matching checklist**. All remaining preparation, hardening, required-service checks and final verification are inside that guide. You do not need a second shared tracker.

| Identification result | Complete guide | Complete checklist |
|---|---|---|
| ProductType **3** · DomainRole **2** · PartOfDomain **False** | [Standalone / workgroup](../windows-server-standalone.md) | [73 reference cards](windows-server-standalone-checklist.md) |
| ProductType **3** · DomainRole **3** · PartOfDomain **True** | [Domain Member](../windows-server-member.md) | [77 reference cards](windows-server-member-checklist.md) |
| ProductType **2** · DomainRole **4 or 5** · PartOfDomain **True** | [Domain Controller](../windows-server-dc.md) | [88 reference cards](windows-server-dc-checklist.md) |

## How to use the chosen checklist

1. Keep the chosen guide and its one checklist open. Follow the guide's timed route from its beginning; **do not restart the four-hour clock** after identification.
2. Follow **🟦 CHECK → 🟨 FIX → 🟩 VERIFY** for each applicable card. Use **↩️ UNDO / RECOVERY** if a change breaks required behavior.
3. Mark **verified**, **N/A + reason**, or **unresolved + reason**. An absent, unneeded service is N/A; a missing or failing required service is unresolved.
4. Record actual score changes and verification evidence. A checklist card is not a guaranteed scoring item, and an unchanged score is not a service test.
5. At **3:30**, stop optional work. Every guide reserves **3:30–4:00** for final verification, a necessary restart, fresh logins, required-service tests and recovery.

The role checklists include all common and role-specific cards after identification, including conditional IIS/FTP/DNS/DHCP/SMB modules and optional checks. Use only the modules that apply inside the same four hours. The active image README decides accounts, services and exact requirements.

**Image:** __________ **Version/build:** __________ **Core/Desktop:** __________

**DomainRole / selected guide:** __________ **Starting score/time:** __________

Keep passwords out of the tracker. Use a private copy for competition details; leave the repository templates blank. The optional [two-card beginning tracker](windows-server-common-checklist.md) is only for S001–S002 and ends at identification.
