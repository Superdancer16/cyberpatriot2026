# Linux forensics — choose your complete guide

**Open the guide for your image, then stay in that guide while answering questions.** Each includes its own evidence-preservation steps, question finder, exact commands, expected fields, answer formatting and final verification.

| Image | Complete forensic guide | Platform details covered |
|---|---|---|
| **Debian** | [Debian forensic questions](Debian/forensics.md) | Desktop differences, journal versus text logs, accounts/UIDs, packages, services, files, decoding and network evidence |
| **Linux Mint** | [Mint forensic questions](Mint/forensics.md) | Cinnamon/MATE/Xfce, Ubuntu-based Mint versus LMDE, file managers, Update Manager/package history, desktop artifacts and all core investigation methods |

## Start with the question

1. Read the entire question and its example answer format. Note whether it asks for a **name, full path, hash, account, IP, port, timestamp, decoded text, or configuration value**.
2. Preserve the relevant evidence before deleting files/accounts, changing passwords, restarting services or rebooting. A live process, open connection or unsaved history can disappear.
3. Open the chosen guide's **question finder** or use **Ctrl+F** for the clue. Follow only the relevant card; these references are not a checklist to run from beginning to end.
4. Use **🟦 CHECK → 🟨 INVESTIGATE → 🟩 VERIFY → ✍️ RECORD ANSWER**. Save only the requested answer in the question's designated field, preserving its original filename and instructions.
5. Reopen the question file to confirm the saved value, then check the Scoring Report after its normal refresh. Record a blocker and return later if you cannot establish the answer from evidence.

Forensics fits inside the image's existing four-hour plan. Read all questions early; spend the investigation time on the questions actually present. Preserve evidence for an unresolved question before continuing any related hardening.

## Ubuntu and other systems

For **Ubuntu**, the [Debian guide](Debian/forensics.md) provides Debian-family command methods. Check the actual release, desktop, tool versions and log locations first; it is not a separately validated Ubuntu edition. Use the [Ubuntu handbook](Ubuntu/ubuntu.md) for Ubuntu hardening.

For a Windows image, use [Windows Server forensics](../Server/forensics.md) or [Windows 10/11 forensics](../Windows/forensics.md). For BSD, use the [FreeBSD reference](../General/forensics-workflows.md#freebsd-quick-reference), because Linux commands and paths do not transfer directly.

[All forensic guides](../General/forensics-workflows.md) · [Repository index](../README.md)
