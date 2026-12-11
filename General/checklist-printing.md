# Printable CyberPatriot Checklists

These are **separate task checklists** based on the platform guides. Current trackers and available PDFs are stored under each platform's **Checklists/** directory. For Debian, Mint and Windows Server, use the current Markdown tracker and the four-hour route in its linked guide. After identifying a Windows Server image, choose one complete role guide and its one matching tracker.

The PDFs are black-and-white-friendly, **US Letter (8.5 x 11 in), portrait**. Print at **100% / Actual Size**, then tick one square after each individual inspection, permitted fix or verification. Write **N/A** beside tasks that do not apply to your assigned image or Cisco activity.

| Platform | Printable PDF / guide | Editable Markdown | Individual tasks | PDF pages |
|---|---|---|---:|---:|
| Windows 10 / 11 | [Print Windows checklist](../Windows/Checklists/windows-10-11-checklist.pdf) | [Track Windows completion](../Windows/Checklists/windows-10-11-checklist.md) | 175 | 8 |
| Windows Server — beginning only | [README + identification](../Server/windows-server.md) | [Optional beginning tracker](../Server/Checklists/windows-server-common-checklist.md) | 2; stop at identification | — |
| Windows Server — Standalone | [Complete standalone guide](../Server/windows-server-standalone.md) | [One complete standalone tracker](../Server/Checklists/windows-server-standalone-checklist.md) | 73 reference cards; follow timed route | — |
| Windows Server — Domain Member | [Complete member guide](../Server/windows-server-member.md) | [One complete member tracker](../Server/Checklists/windows-server-member-checklist.md) | 77 reference cards; follow timed route | — |
| Windows Server — Domain Controller | [Complete DC guide](../Server/windows-server-dc.md) | [One complete DC tracker](../Server/Checklists/windows-server-dc-checklist.md) | 88 reference cards; follow timed route | — |
| Debian 12 — State Round | [Legacy 39-task PDF — superseded](../Linux/Debian/Checklists/debian-checklist.pdf) | [Four-hour Debian tracker](../Linux/Debian/Checklists/debian-checklist.md) | 80 reference checks; follow timed route | — |
| Linux Mint | No current PDF | [Four-hour Mint tracker](../Linux/Mint/Checklists/linux-mint-checklist.md) | 80 reference checks; follow timed route | — |
| Cisco Packet Tracer / dCloud VM | [Print Cisco checklist](../Cisco/Checklists/cisco-packet-tracer-checklist.pdf) | [Track Packet Tracer completion](../Cisco/Checklists/cisco-packet-tracer-checklist.md) | 96 | 4 |

**Debian and Mint:** the Markdown trackers are current. Debian's linked PDF is the superseded 39-task edition; it does not match the current guide. Both Linux guides retain 80 reference checks but separate the timed main pass from optional checks. A checklist entry is not a hidden vulnerability or a guaranteed point.

**Windows Server:** the shared starting page ends at identification. Each role guide and its matching tracker contain all remaining common and role-specific cards. Use one complete role tracker for the rest of the session, including only applicable service modules and optional checks. There are no current Server checklist PDFs; print the Markdown tracker from your browser. The final **3:30–4:00** remains reserved for verification and recovery.

## Print and check tasks on paper

1. Open the appropriate current PDF above, select **Download**, and print on **US Letter portrait at Actual Size**. For Debian, Mint and Windows Server, print the current Markdown tracker from the browser instead.
2. Record the round/date and a private image or activity label. Keep completed sheets and competition details private.
3. Follow the tracker's order; for Debian, Mint and Windows Server, use its timed route and skip optional checks unless they apply. **Check off a task only after performing the required inspection or verifying the outcome**; a task does not necessarily require changing the system.
4. Mark tasks **N/A** when the exercise does not call for that service or feature. Record why in the notes area.
5. Always preserve forensic questions and README-required users, roles and services before remediation.
6. Use the original detailed guide when a task needs specific GUI instructions, commands, expected outputs, or rollback.

## Track completion in a private copy

Current PDF/Markdown pairs use the same task IDs and order. **Debian's legacy PDF is an exception; use its current Markdown tracker.** Linux Mint and Windows Server also use Markdown trackers. Copy the blank tracker to a private workspace and replace `- [ ]` with `- [x]` after verifying a task. A checkbox shown on a rendered GitHub Markdown page does not automatically save when clicked.

Keep the public repository's checklists as blank templates. Do not commit team identifiers, credentials, session links, active competition tasks, or results. Coordinate any permitted team tracking in a private copy and follow the current round's collaboration rules.

## Detailed platform guides

- [Windows 10 / 11](../Windows/windows-10-11.md)
- [Windows Server identification](../Server/windows-server.md) → one complete guide: [Standalone](../Server/windows-server-standalone.md) · [Domain Member](../Server/windows-server-member.md) · [Domain Controller](../Server/windows-server-dc.md)
- [Debian](../Linux/Debian/debian.md)
- [Linux Mint](../Linux/Mint/linux-mint.md)
- [Cisco Packet Tracer](../Cisco/packet-tracer.md)

> [!IMPORTANT]
> **The image README or Packet Tracer activity is authoritative.** These are practice checklists and cannot predict individual secret scoring items. Do not blindly apply a change merely to complete a checkbox. All PDFs are provided solely for printing; the Markdown trackers are the editable private progress copies.

---

## Return to the detailed instructions

[Complete file index](../README.md) · [Forensics hub](forensics-workflows.md). The detailed platform guides and all PDF/Markdown checklist pairs remain available in their platform folders.
