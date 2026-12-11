# Windows Server — start here

**Use this page only for the beginning: read the image README and identify the server. Then open one complete role guide and its matching checklist for the rest of the session.** Each role guide includes its own preparation, exact settings, commands, required-service checks, verification and recovery steps.

Allow about **2–3 minutes** here. The chosen guide continues the **same four-hour clock**; its first ten minutes include this identification step. Every route reserves **3:30–4:00** for final verification and recovery. Follow the image README for exact requirements; the guide cannot guarantee a particular score.

**Symbols used throughout:** 🟦 **CHECK** = inspect what is there · 🟨 **FIX / DO** = make the indicated, applicable change · 🟩 **VERIFY** = confirm the result · ↩️ **UNDO / RECOVERY** = restore the previous working state when needed.

## 1 · Read the requirements

<a id="s001"></a>
### S001 — Read README and preserve needed evidence

🟦 **CHECK:** Open the image README and Scoring Report. Write down approved users and administrators, protected passwords/accounts, required roles/sites/shares, approved client networks, banned applications/media and the starting score/time. Read any forensic questions before changing their evidence; use the [separate server forensics guide](forensics.md) when needed.

🟨 **DO:** Keep a private change log: `time | check ID | exact change | result | score change`. Preserve needed evidence before uninstalling software or deleting users, files or tasks. Keep event logs. Record which approved administrator you will keep and which accounts you must not reset.

🟩 **VERIFY:** You can name the administrator you will keep, the accounts you must preserve and the required services you will test. When the README specifies a value, use it instead of an example value in a guide.

## 2 · Identify the image and choose one guide

<a id="s002"></a>
### S002 — Identify version, installation type and server role

**Open the command window:**

1. **Desktop Experience:** open **Start**, type **Windows PowerShell**, right-click **Windows PowerShell** → **Run as administrator** → **Yes**. Choose the entry without **(x86)**. The window title should begin with **Administrator**.
2. **Server Core:** in the administrator command window, type `powershell.exe -NoProfile` and press **Enter**.
3. Paste only the contents of the following code block into that window, then press **Enter**. These commands only read the image's identity.

🟦 **CHECK — paste:**

~~~powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain,DomainRole
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName,InstallationType,CurrentBuild,UBR
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
~~~

🟨 **DO:** Record the version/build and `InstallationType`. Use the row whose **ProductType, DomainRole and PartOfDomain** match the output:

| Your output | Complete guide for the rest of the session | One matching checklist |
|---|---|---|
| ProductType **3** · DomainRole **2** · PartOfDomain **False** | [Standalone / workgroup](windows-server-standalone.md) | [Standalone checklist](Checklists/windows-server-standalone-checklist.md) |
| ProductType **3** · DomainRole **3** · PartOfDomain **True** | [Domain Member](windows-server-member.md) | [Member checklist](Checklists/windows-server-member-checklist.md) |
| ProductType **2** · DomainRole **4 or 5** · PartOfDomain **True** | [Domain Controller](windows-server-dc.md) | [DC checklist](Checklists/windows-server-dc-checklist.md) |
| ProductType **1** or DomainRole **0/1** | [Windows 10 / 11 guide](../Windows/windows-10-11.md) | [Windows client checklist](../Windows/Checklists/windows-10-11-checklist.md) |

The server guides cover **Windows Server 2016, 2019, 2022 and 2025**, with version-specific notes inside each guide. **Desktop Experience** has the graphical tools; **Server Core** uses the command alternatives. DomainRole **4 and 5 both select the DC guide**; these numbers do not identify the current PDC emulator FSMO owner.

🟩 **VERIFY:** The chosen role, ProductType and domain membership agree. Windows PowerShell reports **5.1**, and the last command prints **True**. If you opened PowerShell 7 or an **(x86)** window, close it and reopen **Windows PowerShell** as described above. If the role results disagree, recheck that you ran the commands inside the assigned image before continuing. Do not join/unjoin a domain, promote/demote a DC or upgrade Windows to make the image match a guide.

**Identification complete → open your selected role guide at its beginning and keep its matching checklist. You can close this page. All remaining instructions and the complete four-hour route are in that role guide.**
