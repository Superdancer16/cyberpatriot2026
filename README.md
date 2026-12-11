# 🛡️ CyberPatriot 2026–2027 — Complete Security Handbook

**One README. Four platform areas. One shared General library.** Choose the image you are working on below, then use **Ctrl+F** within its guide. Follow each guide's **Check → Fix → Verify → Undo** steps and its conditions for making a change.

> [!IMPORTANT]
> **The active competition image README and current round rules take priority.** Identify authorized accounts and required services, preserve forensic evidence, retain administrative access, and verify the scoring report after changes. Sample settings are not guaranteed scoring items. Only use external sites or tools when permitted.

## 🚀 Start here — choose your platform

| Image / activity | Complete handbook | Searchable forensics | Printable checklist |
|---|---|---|---|
| 🪟 **Windows 10 / 11** | [Windows workstation](Windows/windows-10-11.md) | [Windows forensics](Windows/forensics.md) | [Checklist PDF](Windows/Checklists/windows-10-11-checklist.pdf) |
| 🖥️ **Windows Server / AD** | [Start here: README + identification only](Server/windows-server.md) → choose a complete guide: [Standalone](Server/windows-server-standalone.md) · [Domain Member](Server/windows-server-member.md) · [Domain Controller](Server/windows-server-dc.md) | [Complete Server forensics](Server/forensics.md) | [Choose one complete server tracker](Server/Checklists/windows-server-checklist.md) |
| 🌐 **Cisco dCloud Packet Tracer / quiz** | [VM launch, configuration and submission guide](Cisco/packet-tracer.md) · [Networking quiz](Cisco/cisco-quiz.md) | Use activity tasks / topology first | [Cisco checklist PDF](Cisco/Checklists/cisco-packet-tracer-checklist.pdf) |
| 🐧 **Debian 12 — State Round** | [Beginner guide with a four-hour route](Linux/Debian/debian.md) | [Complete Debian forensics](Linux/Debian/forensics.md) | [Timed tracker and optional checks](Linux/Debian/Checklists/debian-checklist.md) |
| 🌿 **Linux Mint** | [Beginner guide with a four-hour route](Linux/Mint/linux-mint.md) | [Complete Mint forensics](Linux/Mint/forensics.md) | [Timed tracker and optional checks](Linux/Mint/Checklists/linux-mint-checklist.md) |
| 🟠 **Ubuntu** | [Ubuntu handbook](Linux/Ubuntu/ubuntu.md) | [Linux forensics](Linux/forensics.md) | Manual reference only |
| 🐡 **FreeBSD** | [FreeBSD handbook](Misc/FreeBSD/freebsd.md) | [BSD-specific forensic quick reference](General/forensics-workflows.md#freebsd-quick-reference) | FreeBSD commands differ from Linux |

**For a four-hour Linux session:** open your distribution's guide and follow its timed route. Each guide separates the main pass from checks for specific server roles and advanced findings. Use the matching Markdown tracker; the old Debian checklist PDF is superseded. The image README determines which settings and services apply, and only its Scoring Report confirms points.

**For forensic questions:** open the complete Server, Debian or Mint guide above and use its question finder. Follow **🟦 CHECK → 🟨 INVESTIGATE → 🟩 VERIFY → ✍️ RECORD ANSWER** for the relevant clue. Each guide includes evidence handling, exact commands, output interpretation and answer submission; optional advanced topics are lookups, not a mandatory pass.

## 🗂️ Repository layout

```text
README.md                              ← The only README / master directory
Windows/
  windows-10-11.md
  forensics.md
  Checklists/   windows-10-11-checklist.md · windows-10-11-checklist.pdf
Server/
  windows-server.md                    ← README + server identification only
  windows-server-standalone.md          ← complete standalone guide + four-hour route
  windows-server-member.md              ← complete domain-member guide + four-hour route
  windows-server-dc.md                  ← complete domain-controller guide + four-hour route
  forensics.md
  Checklists/   initial identification + one complete Markdown tracker per server role
Cisco/
  packet-tracer.md · cisco-quiz.md
  Checklists/   cisco-packet-tracer-checklist.md · cisco-packet-tracer-checklist.pdf
Linux/
  forensics.md                         ← choose the complete Debian or Mint forensic guide
  Debian/
    debian.md · forensics.md
    Checklists/ debian-checklist.md · debian-checklist.pdf
  Mint/
    linux-mint.md · forensics.md
    Checklists/ linux-mint-checklist.md
  Ubuntu/       ubuntu.md
General/                             ← Cross-platform study, safety and reference
  what-is-cyberpatriot.md · reading-the-readme.md
  round-game-plan.md · glossary.md · things-that-lose-points.md
  forensics-workflows.md · checklist-printing.md
Misc/
  FreeBSD/      freebsd.md
```

## 📚 General — shared instructions

- **Getting started:** [What is CyberPatriot?](General/what-is-cyberpatriot.md) · [How to read the image README](General/reading-the-readme.md) · [Round game plan](General/round-game-plan.md)
- **Common reference:** [Security glossary](General/glossary.md) · [Things that lose points](General/things-that-lose-points.md)
- **Evidence and questions:** [Forensic question finder](General/forensics-workflows.md) → complete [Server](Server/forensics.md), [Debian](Linux/Debian/forensics.md), or [Mint](Linux/Mint/forensics.md) instructions for preserving evidence, investigating clues and recording exact answers; the hub also retains a FreeBSD quick reference.
- **Printing:** [Printable checklist instructions](General/checklist-printing.md) — how to track progress on paper and in Markdown

## 📝 Editable checklist trackers

The checklist PDFs above are for printing; use the matching Markdown for practice progress. Keep competition-specific notes, credentials, session details and screenshots private and follow the current round's resource rules.

[Windows 10/11](Windows/Checklists/windows-10-11-checklist.md) · [Windows Server](Server/Checklists/windows-server-checklist.md) · [Debian](Linux/Debian/Checklists/debian-checklist.md) · [Linux Mint](Linux/Mint/Checklists/linux-mint-checklist.md) · [Cisco](Cisco/Checklists/cisco-packet-tracer-checklist.md)

## 📜 Reference and reuse notice

Some original documentation was reproduced with permission from [Ripper1004/CyberPatriot-Toolkit](https://github.com/Ripper1004/CyberPatriot-Toolkit/tree/main/docs). That permission should not be presumed to cover unrelated scripts or assets. Earlier source research and removed files remain in this repository's Git history. Official competition rules and vendor documentation, not community checklists, govern current requirements.
