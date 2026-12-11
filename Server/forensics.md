# Windows Server — complete forensic-question guide

**Use this guide to find and verify answers before changing the evidence.** It covers Windows Server **2016, 2019, 2022 and 2025**, including standalone/workgroup servers, domain members and domain controllers. Desktop Experience has the graphical tools; Server Core uses the command alternatives or an already authorized management console.

This is a **question lookup reference**, not forty tasks to perform on every image. The families below describe representative investigation problems; they do not predict a round's questions, point values or answer key. All sample strings, names and addresses are invented practice examples. The actual question and image README determine the required artifact, scope and answer format.

## Start here — fit forensics into the four-hour image session

| When | Action | Move on when |
|---|---|---|
| First few minutes | Read **all** question files using [SF01](#sf01); identify the server using [SF02](#sf02). | You know which evidence must survive hardening and what each answer must contain. |
| First investigation pass | Preserve a relevant file or volatile result using [SF03](#sf03), then use the finder below. | A short question has a verified answer, or you have a specific missing clue to revisit. |
| After about 8–10 minutes on one unclear question | Write down the exact artifact, search, result and next lead. Continue another applicable task while preserving the unresolved evidence. | You avoid spending the whole image session trying random decoders or scanning an entire disk. |
| Before deletion, account reset, quarantine, update or restart | Recheck unresolved questions that depend on that file, account, process, log, service or configuration. | The evidence and any needed answer are recorded. |
| Final image review | Use [SF40](#sf40) to verify saved answer fields and the Scoring Report. | Each answer is saved in the actual question file, with unresolved items accurately recorded. |

**Symbols:** 🟦 **CHECK** — identify the exact question and evidence · 🟨 **INVESTIGATE** — follow the GUI path or paste the relevant command · 🟩 **VERIFY** — interpret and corroborate the result · ✍️ **RECORD ANSWER** — enter only the requested value in its required form.

“Read-only” here means the command does not intentionally change the target configuration. Live inspection can still create log/history entries, update access times or trigger existing antivirus. A working copy is not a complete forensic disk image. Do not clear logs, run a suspect file, execute decoded text, or remove evidence to answer a question.

## Find your question

| Clue / requested answer | Go directly to |
|---|---|
| question file, answer format, spelling, answer not scoring | [SF01](#sf01), [SF40](#sf40) |
| which server, domain member, DC, Core, missing command | [SF02](#sf02) |
| preserve original, working copy, hash before removal | [SF03](#sf03) |
| hidden file, filename, full path, directory, text inside a file | [SF04](#sf04) |
| owner, ACL, size, creation/modification time, UTC | [SF05](#sf05) |
| first bytes, magic number, renamed file, strings, source-code function | [SF06](#sf06) |
| SHA-256, MD5, RIPEMD160, digest, signature, hash versus password | [SF07](#sf07) |
| alternate data stream, ADS, Zone.Identifier | [SF08](#sf08) |
| Base64, Base64URL, JWT, PowerShell EncodedCommand | [SF09](#sf09) |
| hex, binary, decimal, octal, URL, HTML, Unicode | [SF10](#sf10) |
| ROT13, Caesar, reverse, Atbash, affine, Vigenère, Morse, rare cipher | [SF11](#sf11) |
| XOR, supplied pad/key, repeated key | [SF12](#sf12) |
| CMS, AES, DPAPI, EFS, BitLocker, supplied decryption key | [SF13](#sf13) |
| ZIP, 7z, tar, compressed or password-protected archive | [SF14](#sf14) |
| EXIF, image, PDF author, hidden message, steganography, QR, spectrogram | [SF15](#sf15) |
| EVTX, Event Viewer, event ID, first/last occurrence, named XML fields | [SF16](#sf16) |
| login, failed password, RDP, source IP, Kerberos, NTLM | [SF17](#sf17) |
| who created/deleted/changed an account, group or AD object | [SF18](#sf18) |
| command execution, parent process, 4688, 4104, Sysmon, shell history | [SF19](#sf19) |
| PID, port, listener, connection, current executable/account | [SF20](#sf20) |
| service name, binary, service account, service installation | [SF21](#sf21) |
| scheduled task, action, trigger, principal | [SF22](#sf22) |
| Run key, startup, IFEO, WMI persistence, registry | [SF23](#sf23) |
| local user versus domain user, SID, RID, built-in account | [SF24](#sf24) |
| AD user, OU, nested group, primary group, last logon | [SF25](#sf25) |
| GPO GUID/name, winning policy, password policy, fine-grained policy | [SF26](#sf26) |
| FSMO, PDC, SYSVOL, NETLOGON, replication partner, time source | [SF27](#sf27) |
| DNS alias/CNAME/target, A/AAAA, PTR, SRV, TXT, zone | [SF28](#sf28) |
| DHCP lease, reservation, MAC/client ID, scope, option, audit log | [SF29](#sf29) |
| IIS/FTP website, web root, binding, app pool identity | [SF30](#sf30) |
| web request, client IP, uploaded file, web shell, IIS/FTP log | [SF31](#sf31) |
| SMB share name/path, hidden share, file access, 5140/5145/4663 | [SF32](#sf32) |
| certificate subject/SAN/issuer/serial/thumbprint/EKU | [SF33](#sf33) |
| PCAP, packet, endpoint, IP, MAC, DNS query, TCP stream | [SF34](#sf34) |
| HTTP/FTP payload, transfer, exported object, TLS keys | [SF35](#sf35) |
| browser history, download, URL, SQLite, History, places.sqlite | [SF36](#sf36) |
| installed software, install time, uninstall entry, Defender finding | [SF37](#sf37) |
| deleted file, MFT, USN, Prefetch, Amcache, offline registry, disk image | [SF38](#sf38) |
| memory dump, RAM, Volatility, terminated process | [SF39](#sf39) |

## Copy/paste and tool rules — read once

1. **Desktop Experience:** Start → type **Windows PowerShell** → right-click → **Run as administrator**. Use **64-bit Windows PowerShell 5.1**, not the `(x86)` entry. On Core, type `powershell.exe -NoProfile` in the approved administrator console.
2. Copy **one code block at a time** without the surrounding fence. All shell blocks use PowerShell, even when the program ends in `.exe`. Values requested by `Read-Host` are typed **without surrounding quote marks**.
3. Replace examples such as `'EXACT_USER'`, `'EXACT_ZONE'` and `'C:\path\evidence.evtx'` with the actual question's values. Account names use one backslash (`DOMAIN\user`); UNC paths start with two (`\\server\share`).
4. Commands that use **`$CaseDir`** require the protected workspace in [SF03](#sf03). Event cards using **`$From`, `$To` or `Convert-ForensicEvent`** require [SF16](#sf16) in the same PowerShell session. Other cards define their own input variables. Reopening PowerShell loses variables; repeat the relevant setup and restore the original case path instead of overwriting the first collection.
5. An error, denied path, missing module, disabled log or unsupported format is **incomplete evidence**, not “nothing found.” Keep the error visible and use the card's fallback. Do not install a server role just to make a query work.
6. Use the original question's **actual timestamp range**. A “last seven days” query can miss planted older evidence. Preserve the source timezone and use UTC when comparing systems.
7. Use approved local tools or an approved offline CyberChef copy. Keep private image evidence and credentials out of public uploads and shared recipe URLs. CyberChef operations that call external services are not needed for these offline decoding tasks.

| Tool / capability | Usually available? | If unavailable |
|---|---|---|
| Windows PowerShell 5.1, `Get-WinEvent`, CIM, `Get-FileHash`, `reg.exe`, `wevtutil.exe` | Built-in on these Server versions | Check elevation, 64-bit shell, exact path and `Get-Help COMMAND -Full`. |
| LocalAccounts cmdlets | Standalone/member; not ordinary local-user management on a DC; 64-bit process required | Use Computer Management when available or the DC-specific AD route. |
| `ActiveDirectory`, `GroupPolicy`, `DnsServer`, `DhcpServer`, `WebAdministration` modules | Depend on installed role/management tools | Use the already authorized role host/RSAT console or preserve the supplied config/log file. |
| Wireshark/`tshark`, Sysinternals Strings, 7-Zip, ExifTool, SQLite CLI, Autopsy, artifact parsers, Volatility | Optional | Use only an installed/permitted compatible version; do not spend the main pass installing a toolchain. |
| Sysmon, process command-line auditing, detailed file/AD auditing | May never have been enabled | Inspect existing records; enabling them now cannot reconstruct earlier events. |

~~~powershell
$PSVersionTable.PSVersion
[Environment]::Is64BitProcess
Get-Module -ListAvailable ActiveDirectory,GroupPolicy,DnsServer,DhcpServer,WebAdministration |
    Select-Object Name,Version
Get-Command tshark.exe,strings.exe,7z.exe,exiftool.exe,sqlite3.exe -ErrorAction SilentlyContinue |
    Select-Object Name,Source
~~~

## 1 · Questions, identity and evidence preservation

<a id="sf01"></a>
### SF01 — Read every question and identify the exact answer field

🟦 **CHECK:** Open the image README and every desktop file named **Scored Question**, **Forensics Question**, or similar. Read the full question, its clues, output example and submission instructions. A question may ask for one filename, a complete path, an IP, a person, a digest, a plaintext phrase, or several values in a particular order.

🟨 **INVESTIGATE — GUI:** Open the actual question in Notepad or the approved text editor. Do not rename or move it. If it is a text file and you need to locate it:

~~~powershell
$Desktop = [Environment]::GetFolderPath('Desktop')
$PublicDesktop = [Environment]::GetFolderPath('CommonDesktopDirectory')
Get-ChildItem -LiteralPath $Desktop,$PublicDesktop -Force -File -ErrorAction Continue |
    Where-Object Name -match 'forensic|scored|question' |
    Select-Object FullName,Length,LastWriteTimeUtc
$QuestionFile = Read-Host 'Full path to the actual question text file'
Get-Content -LiteralPath $QuestionFile -Raw
~~~

Use the stated response area, often a line labeled `ANSWER:`; that label is **not universal**. Preserve wording, filename and extension. On Core, use `notepad.exe $QuestionFile` if available, or the existing approved editor/management session. Do not use a bulk `Set-Content` replacement that changes the entire file or its encoding.

🟩 **VERIFY:** Write a private note for each question: `question ID | requested value and format | evidence to preserve | next card`. Opening a file is not answering it. Use the current [CyberPatriot Rules Book](https://www.uscyberpatriot.org/rules-book/) and the actual image/question instructions for permitted resources and submission requirements; spelling and the requested response format matter.

✍️ **RECORD ANSWER:** Enter only the value(s) requested in that question's response area, save with **Ctrl+S**, then reopen the same file. Keep the supporting explanation in your private notes unless the question requests it. Finish with [SF40](#sf40).

<a id="sf02"></a>
### SF02 — Identify the server, installation type and available evidence sources

🟦 **CHECK:** A domain controller's domain users are different from a member's local users. DNS, DHCP, IIS and file-sharing roles can be present on different server types. Read the actual image before choosing a branch.

🟨 **INVESTIGATE — GUI:** **Server Manager → Local Server** shows computer/domain identity. PowerShell works on Core too:

~~~powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber,ProductType
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain,DomainRole
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object InstallationType,CurrentBuild,UBR
Get-WindowsFeature | Where-Object Installed | Select-Object Name,DisplayName
Get-Date -Format o
Get-TimeZone
whoami.exe /user
~~~

| ProductType / DomainRole / PartOfDomain | Use these investigation branches |
|---|---|
| **3 / 2 / False** | Standalone: local accounts/configuration; no AD database on this server. |
| **3 / 3 / True** | Member: local accounts plus domain policy/identity; some authoritative domain events are on a DC. |
| **2 / 4 or 5 / True** | DC: AD users/groups and directory audit; preserve SYSVOL/NETLOGON. Both DomainRole values select the DC branch, not a particular FSMO owner. |

🟩 **VERIFY:** Role, domain membership and installed features agree. Missing GUI snap-ins on Core are expected; some simple GUI utilities may still exist. Do not promote/demote, join/unjoin or upgrade the image to obtain evidence. [Win32_ComputerSystem](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-computersystem) · [Win32_OperatingSystem](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-operatingsystem).

✍️ **RECORD ANSWER:** Use the exact hostname, domain, release, build, role or installed-feature name requested. Keep this identity in your notes for interpreting later log entries.

<a id="sf03"></a>
### SF03 — Preserve a relevant file and create a protected working folder

🟦 **CHECK:** Read the question before any cleanup. Capture a running process/connection before stopping it; record original file metadata before copying it. Only collect the relevant evidence, not entire credential stores or unrelated user data.

🟨 **INVESTIGATE — create once, elevated; this writes a new protected folder:**

~~~powershell
$CaseDir = Join-Path 'C:\' ('CP-Forensics-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
New-Item -ItemType Directory -Path $CaseDir -ErrorAction Stop | Out-Null
icacls.exe $CaseDir /inheritance:r /grant:r '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F'
if ($LASTEXITCODE -ne 0) { throw 'Folder protection failed. Inspect permissions before copying evidence.' }
icacls.exe $CaseDir
$CaseDir
~~~

The grants are **Administrators** and **SYSTEM**. Check the displayed permissions before putting evidence there. This creates a new folder and stops if that timestamped name already exists; do not add `-Force` to overwrite a prior case. Note the printed path.

For one ordinary, static file:

~~~powershell
$EvidenceFile = Read-Host 'Full path to the original evidence file'
Get-Item -LiteralPath $EvidenceFile -Force -ErrorAction Stop |
    Format-List FullName,Length,Attributes,CreationTimeUtc,LastWriteTimeUtc,LastAccessTimeUtc
Get-Acl -LiteralPath $EvidenceFile -ErrorAction Stop | Format-List Owner,AccessToString
$BeforeHash = Get-FileHash -LiteralPath $EvidenceFile -Algorithm SHA256 -ErrorAction Stop
$WorkingCopy = Join-Path $CaseDir ([IO.Path]::GetFileName($EvidenceFile))
if (Test-Path -LiteralPath $WorkingCopy) { throw 'Destination exists; choose a new case subfolder first.' }
Copy-Item -LiteralPath $EvidenceFile -Destination $WorkingCopy -ErrorAction Stop
$CopyHash = Get-FileHash -LiteralPath $WorkingCopy -Algorithm SHA256 -ErrorAction Stop
if ($null -eq $BeforeHash -or $null -eq $CopyHash -or [string]::IsNullOrWhiteSpace($BeforeHash.Hash) -or [string]::IsNullOrWhiteSpace($CopyHash.Hash)) { throw 'A valid source/copy digest was not obtained.' }
$BeforeHash
$CopyHash
$BeforeHash.Hash -eq $CopyHash.Hash
~~~

Use [SF16](#sf16) for event-log exports and [SF36](#sf36) for changing browser databases. A normal copy is not sufficient for every locked database, alternate stream, ACL or disk artifact. Do not bypass an access error by changing the evidence's owner or permissions.

🟩 **VERIFY:** The final value is `True` for a static file; record source, destination, hash and collection time. A mismatch means investigate changes/copy errors, not replace the expected answer. After a new shell, restore `$CaseDir = Read-Host 'Original protected case folder'` and verify that folder exists. [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1) · [icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).

✍️ **RECORD ANSWER:** The source path/hash answers a source-file question. Your new working-copy path is normally only a collection note. File timestamps on the destination do not replace the original timestamps.

## 2 · Files, bytes, metadata and hashes

<a id="sf04"></a>
### SF04 — Find a hidden file, exact path or phrase inside a file

🟦 **CHECK:** Extract a filename fragment, extension, username, parent directory or exact phrase from the question. Start in that named location. Do not assume an extension proves a file's type.

🟨 **INVESTIGATE — GUI:** File Explorer → **View → Hidden items** and **File name extensions**. Browse the named user's Desktop/Documents/Downloads or the actual share/web root. Search the smallest relevant folder. On Server versions with a different Explorer layout, use the View/Show menu labels.

~~~powershell
$SearchRoot = Read-Host 'Full path to the smallest relevant folder'
$NameHint = Read-Host 'Filename wildcard from the clue, for example *letter*'
Get-ChildItem -LiteralPath $SearchRoot -File -Recurse -Force -ErrorAction Continue |
    Where-Object Name -like $NameHint |
    Select-Object FullName,Length,LastWriteTimeUtc
~~~

For a literal phrase in likely text files:

~~~powershell
$SearchRoot = Read-Host 'Folder containing likely text files'
$Phrase = Read-Host 'Exact phrase to search for'
Get-ChildItem -LiteralPath $SearchRoot -File -Recurse -Force -ErrorAction Continue |
    Where-Object { $_.Extension -in '.txt','.log','.csv','.xml','.json','.ini','.conf','.config','.ps1','.bat','.cmd' } |
    Select-String -SimpleMatch -Pattern $Phrase -ErrorAction Continue |
    Select-Object Path,LineNumber,Line
~~~

🟩 **VERIFY:** Open the candidate as data, confirm the clue, and record its **FullName**. Errors mean skipped coverage. The extension filter excludes other types; expand it deliberately if the clue requires one. Avoid following unrelated shares/junctions or scanning `C:\Windows` first. [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-5.1) · [Select-String](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-5.1).

✍️ **RECORD ANSWER:** Give a filename only if asked for one; give the entire absolute path if asked for a location. `report.txt`, `C:\Users\Alex\Documents`, and `C:\Users\Alex\Documents\report.txt` are different answers.

<a id="sf05"></a>
### SF05 — Read owner, permissions, version, size and timestamps

🟦 **CHECK:** Distinguish a file's owner, an allowed user, an application publisher and a logged-in user. Distinguish **creation**, **last content modification** and **last access**. A file timestamp alone does not identify who performed an action.

🟨 **INVESTIGATE — GUI:** Right-click the original → **Properties → General / Details / Security → Advanced**. Inspect; cancel rather than applying changes.

~~~powershell
$EvidenceFile = Read-Host 'Full path to the original file or folder'
Get-Item -LiteralPath $EvidenceFile -Force |
    Format-List FullName,Length,Attributes,CreationTimeUtc,LastWriteTimeUtc,LastAccessTimeUtc
(Get-Item -LiteralPath $EvidenceFile).VersionInfo |
    Format-List FileVersion,ProductVersion,CompanyName,OriginalFilename
Get-Acl -LiteralPath $EvidenceFile | Format-List Owner,AccessToString
Get-Date -Format o
Get-TimeZone
~~~

For a timestamp supplied with a UTC offset, retain that offset when converting:

~~~powershell
$ObservedTime = [DateTimeOffset]::Parse((Read-Host 'Timestamp including offset, for example 2030-01-02T03:04:05Z'))
$ObservedTime.UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ss.fffZ')
$ObservedTime.ToLocalTime().ToString('o')
~~~

🟩 **VERIFY:** A directory has no ordinary file-byte `Length`. Version text is embedded metadata and can be misleading. Copying or later activity can change times; compare the original with logs. Do not add `Z` to local time without converting it. [FileSystemInfo timestamps](https://learn.microsoft.com/en-us/dotnet/api/system.io.filesysteminfo.lastwritetimeutc) · [DateTimeOffset](https://learn.microsoft.com/en-us/dotnet/api/system.datetimeoffset).

✍️ **RECORD ANSWER:** Use the precise property requested, including units or timezone. For permissions, report the named principal and permission/deny status requested; do not confuse an ACL listing with a complete effective-access calculation.

<a id="sf06"></a>
### SF06 — Identify real file type, first bytes, embedded strings or unsafe source code

🟦 **CHECK:** “First five bytes” requests five byte values, not five characters or an entire file hash. A renamed executable/document can keep its original header. A string inside a binary is a lead, not proof that the program executed it.

🟨 **INVESTIGATE — exact prefix without loading the whole file:**

~~~powershell
$EvidenceFile = Read-Host 'Full path to the evidence file'
$ByteCount = [int](Read-Host 'Number of first bytes requested')
if ($ByteCount -lt 1 -or $ByteCount -gt 4096) { throw 'Use a small positive byte count from the question.' }
$Stream = [IO.File]::OpenRead($EvidenceFile)
try {
    $Buffer = New-Object byte[] $ByteCount
    $CountRead = $Stream.Read($Buffer,0,$Buffer.Length)
    if ($CountRead -eq 0) { 'File is empty.' }
    else { [BitConverter]::ToString($Buffer,0,$CountRead).Replace('-',' ') }
} finally { $Stream.Dispose() }
~~~

| Prefix | Investigate as |
|---|---|
| `4D 5A` | DOS/Windows executable-family header; inspect PE structure before making a stronger claim. |
| `50 4B 03 04` | ZIP-family container; may be Office OOXML/JAR rather than an ordinary ZIP document. |
| `25 50 44 46` | PDF header (`%PDF`). |
| `89 50 4E 47 0D 0A 1A 0A` | PNG. |
| `FF D8 FF` | JPEG-family image. |
| `7F 45 4C 46` | ELF executable/object family. |
| `37 7A BC AF 27 1C` | 7-Zip container. |

With an already approved Sysinternals Strings installation, inspect the working copy:

~~~powershell
$EvidenceFile = Read-Host 'Full path to the working copy'
strings.exe -n 6 -o $EvidenceFile | Select-String -Pattern 'https?://','password','flag','cmd.exe','powershell' -Context 1,1
~~~

For source code, open it in a plain text editor and use **Ctrl+F** for the question's function/line. A focused read:

~~~powershell
$SourceFile = Read-Host 'Full path to the source-code text file'
Select-String -LiteralPath $SourceFile -Pattern 'gets\s*\(','strcpy\s*\(','sprintf\s*\(','system\s*\(','eval\s*\(','Invoke-Expression' -Context 3,3
~~~

🟩 **VERIFY:** Review surrounding code: `gets` lacks a size limit; `strcpy`/`sprintf` can exceed a destination if inputs are not bounded; calling a shell with untrusted input needs scrutiny. Do not compile or execute the suspect sample. Confirm the relevant argument/data flow before naming a function. [Sysinternals Strings](https://learn.microsoft.com/en-us/sysinternals/downloads/strings) · [Microsoft C buffer-security guidance](https://learn.microsoft.com/en-us/cpp/c-runtime-library/security-features-in-the-crt).

✍️ **RECORD ANSWER:** Preserve requested byte spacing/case, function name, line number or embedded string. Header recognition identifies a likely format; it does not establish that the file is malicious or safe.

<a id="sf07"></a>
### SF07 — Calculate the exact requested hash and inspect a digital signature

🟦 **CHECK:** Determine the algorithm and exact object: the original file's bytes, the text inside it, a certificate fingerprint, or an existing password hash. These are different. Hash length alone cannot distinguish every algorithm.

🟨 **INVESTIGATE:** Select the algorithm named in the question, then run one hash:

~~~powershell
$EvidenceFile = Read-Host 'Full path to the exact original file'
$Algorithm = Read-Host 'Requested algorithm: MD5, SHA1, SHA256, SHA384 or SHA512'
Get-FileHash -LiteralPath $EvidenceFile -Algorithm $Algorithm | Format-List Algorithm,Hash,Path
~~~

For publisher/signature information:

~~~powershell
Get-AuthenticodeSignature -LiteralPath $EvidenceFile |
    Format-List Status,StatusMessage,Path,SignerCertificate,TimeStamperCertificate
~~~

`RIPEMD160` is not a supported `Get-FileHash` algorithm. If the question specifically requests it and the Windows PowerShell 5.1/.NET Framework provider is available:

~~~powershell
$EvidenceFile = Read-Host 'Full path to the file requiring RIPEMD160'
$Stream = [IO.File]::OpenRead($EvidenceFile)
$AlgorithmObject = $null
try {
    $AlgorithmObject = [Security.Cryptography.RIPEMD160]::Create()
    if ($null -eq $AlgorithmObject) { throw 'RIPEMD160 provider unavailable; use an approved compatible tool.' }
    ([BitConverter]::ToString($AlgorithmObject.ComputeHash($Stream))).Replace('-','').ToLowerInvariant()
} finally {
    if ($null -ne $AlgorithmObject) { $AlgorithmObject.Dispose() }
    $Stream.Dispose()
}
~~~

🟩 **VERIFY:** Recompute with the same bytes and algorithm; a static file should match. A valid signature identifies a signing relationship, not permission to run the file. `NotSigned` does not prove malware, and offline trust checks may be incomplete. An NTLM/MD5/SHA digest is not reversible Base64; use supplied puzzle clues and authorized offline lab material if a question asks about a provided password hash, not a guessed “decryption.” [Get-FileHash algorithms](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1) · [Authenticode](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-authenticodesignature?view=powershell-5.1).

✍️ **RECORD ANSWER:** Copy only the hex digest if requested. Do not include `Hash`, the algorithm label, filename, spaces or hyphens unless the question's example requires them. A SHA-256 file digest has 64 hex characters.

<a id="sf08"></a>
### SF08 — Inspect an NTFS alternate data stream

🟦 **CHECK:** A filename followed by `:streamname` can refer to an alternate data stream. `Zone.Identifier` commonly contains origin/security-zone metadata; it is not automatically a hidden payload.

🟨 **INVESTIGATE:**

~~~powershell
$EvidenceFile = Read-Host 'Full path to the original NTFS file'
Get-Item -LiteralPath $EvidenceFile -Stream * | Format-Table FileName,Stream,Length -AutoSize
$StreamName = Read-Host 'Exact named stream to inspect, for example Zone.Identifier'
Get-Content -LiteralPath $EvidenceFile -Stream $StreamName -Raw
~~~

Use the listed stream name, not `::$DATA` as an assumed hidden answer. View only text streams this way; for binary data use a compatible approved byte viewer on a preserved stream. Do not run `Unblock-File` or remove a stream during investigation.

🟩 **VERIFY:** Confirm the stream belongs to the requested original file and contains the relevant clue. Copying to a filesystem/archive that does not preserve streams can lose it. A whole-file digest normally describes the unnamed data stream, not every ADS. [PowerShell FileSystem provider streams](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_filesystem_provider?view=powershell-5.1).

✍️ **RECORD ANSWER:** Report the stream name, value or complete `path:stream` only as requested. Keep origin URLs private if they include sensitive query strings.

## 3 · Encodings, ciphers, archives and hidden content

<a id="sf09"></a>
### SF09 — Decode Base64, Base64URL, JWT data or a PowerShell encoded command

🟦 **CHECK:** Base64 is an encoding. Standard Base64 often uses letters, digits, `+`, `/` and optional `=` padding. PowerShell `-EncodedCommand` uses UTF-16LE text; an arbitrary Base64 file need not do so.

🟨 **INVESTIGATE — short text, never execute the result:**

~~~powershell
$EncodedText = Read-Host 'Exact Base64 text from the clue'
[byte[]]$DecodedBytes = [Convert]::FromBase64String($EncodedText)
[Text.Encoding]::UTF8.GetString($DecodedBytes)
~~~

For a clue explicitly identified as Windows PowerShell `-EncodedCommand`, use this **instead** for the last line:

~~~powershell
[Text.Encoding]::Unicode.GetString($DecodedBytes)
~~~

For a Base64 text file, first set `$EncodedText = (Get-Content -LiteralPath 'C:\path\encoded.txt' -Raw).Trim()` and run the conversion above. For **Base64URL** (including one JWT header/payload segment):

~~~powershell
$Segment = Read-Host 'One Base64URL segment, not the whole dotted JWT'
$Normalized = $Segment.Replace('-','+').Replace('_','/')
switch ($Normalized.Length % 4) {
    0 { }
    2 { $Normalized += '==' }
    3 { $Normalized += '=' }
    1 { throw 'Invalid Base64URL length; check the original clue.' }
}
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($Normalized))
~~~

🟩 **VERIFY:** An invented practice input `U2FtcGxl` decodes to `Sample`. If decoded bytes are binary, inspect their prefix rather than forcing text. JWT header/payload decoding does **not** verify its signature or claims. Preserve each layer and do not pipe any result to `Invoke-Expression`, `powershell -EncodedCommand`, `cmd`, or a browser address bar. [PowerShell encoded-command format](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1) · [Base64 conversion](https://learn.microsoft.com/en-us/dotnet/api/system.convert.frombase64string).

✍️ **RECORD ANSWER:** Use the final requested text/JSON field, preserving case and spaces. Do not submit the first intermediate layer if the question indicates another transform.

<a id="sf10"></a>
### SF10 — Decode hex, binary, decimal/octal, URL or HTML text

🟦 **CHECK:** Decide whether the question wants raw bytes or text decoded from them. Byte groups `48 69`, binary groups `01001000`, decimal `72`, and octal `110` use different bases.

🟨 **INVESTIGATE — hex to bytes, compatible with PowerShell 5.1:**

~~~powershell
$HexText = (Read-Host 'Hex byte string').Replace(' ','').Replace('-','').Replace(':','')
if ($HexText.Length % 2 -ne 0 -or $HexText -notmatch '^[0-9A-Fa-f]+$') { throw 'Invalid hex; recheck the original separators and text.' }
[byte[]]$Bytes = @([regex]::Matches($HexText,'..') | ForEach-Object { [Convert]::ToByte($_.Value,16) })
[Text.Encoding]::UTF8.GetString($Bytes)
~~~

For spaced byte values in another base:

~~~powershell
$Base = [int](Read-Host 'Base: 2 for binary, 8 for octal, or 10 for decimal')
if ($Base -notin 2,8,10) { throw 'Choose the base specified by the question.' }
$Groups = (Read-Host 'Byte groups separated by spaces') -split '\s+'
[byte[]]$Bytes = @($Groups | ForEach-Object { [Convert]::ToByte($_,$Base) })
[Text.Encoding]::UTF8.GetString($Bytes)
~~~

For URL/HTML text, choose the matching operation:

~~~powershell
[Uri]::UnescapeDataString((Read-Host 'Percent-encoded URL/text'))
[Net.WebUtility]::HtmlDecode((Read-Host 'HTML-entity text'))
~~~

For `\u0041` JSON-style escapes, an approved CyberChef **Unescape Unicode Characters** operation is easier than changing the evidence into executable code. For URL form data, distinguish a literal `+` from a form-encoded space; ordinary percent-decoding does not resolve that context by itself.

🟩 **VERIFY:** Invented practice hex `4E 6F 74 65` decodes to `Note`. Conversion errors mean inspect the base, separators or truncated data. PowerShell 5.1 lacks the newer `[Convert]::FromHexString` convenience method, hence the byte conversion above. [Convert.ToByte](https://learn.microsoft.com/en-us/dotnet/api/system.convert.tobyte) · [Uri decoding](https://learn.microsoft.com/en-us/dotnet/api/system.uri.unescapedatastring).

✍️ **RECORD ANSWER:** Submit decoded text only when asked for plaintext. If asked for hex bytes, keep their byte order and the question's required separator/capitalization.

<a id="sf11"></a>
### SF11 — Solve a clue-led classical cipher or layered message

🟦 **CHECK:** Identify the named cipher, provided shift/keyword/grid, and whether the result must be transformed again. A readable-looking output from an automatic detector is only a candidate.

🟨 **INVESTIGATE — easiest permitted GUI:** Open an approved offline [CyberChef](https://github.com/gchq/CyberChef) copy. Paste the clue into **Input**; search the operation below, drag it into **Recipe**, enter the supplied parameters, then inspect **Output**. Stack operations in the actual decoding order. Use the operation's help to check its alphabet and mode.

| Clue | Exact first operation / method | Parameter to preserve |
|---|---|---|
| Base64 followed by ROT13 | **From Base64 → ROT13** | Alphabet and final capitalization. |
| Backwards letters | **Reverse** | Character reversal versus word-order reversal. |
| ROT13 / Caesar | **ROT13**, or **ROT13 Brute Force** when a shift is not supplied | Actual rotation; verify a candidate against the clue. |
| ROT47, many punctuation characters | **ROT47** | Visible-ASCII alphabet. |
| Vigenère / repeated keyword | **Vigenère Decode** | Exact alphabetic keyword. |
| Affine | **Affine Cipher Decode** | The supplied `a` and `b`; `a` must have an inverse modulo 26. |
| Morse, dots/dashes | **From Morse Code** | Letter/word separators. |
| Baconian, two symbols in groups of five | **Bacon Cipher Decode** | The indicated alphabet/I–J/U–V variant. |
| Atbash | Map A↔Z, B↔Y, C↔X, and so on | Preserve punctuation and case. |
| A1Z26 | Map 1=A through 26=Z | Do not confuse these numbers with ASCII values. |
| Polybius / tap code | Use the supplied row/column square | Row-first versus column-first, keyed square, merged I/J. |
| Rail Fence / columnar transposition | Reconstruct the supplied rail/grid ordering using a permitted cipher tool | Rail count, column key, padding convention. |
| Pigpen / symbols / keyboard shift | Compare the actual supplied symbol chart or keyboard layout | Dot/grid orientation or left/right direction. |

For ROT13 without another tool:

~~~powershell
$CipherText = Read-Host 'ROT13 text'
-join ($CipherText.ToCharArray() | ForEach-Object {
    $Value = [int][char]$_
    if ($Value -ge 65 -and $Value -le 90) { [char](65 + (($Value - 65 + 13) % 26)) }
    elseif ($Value -ge 97 -and $Value -le 122) { [char](97 + (($Value - 97 + 13) % 26)) }
    else { $_ }
})
~~~

To reverse a known text layer:

~~~powershell
$Characters = (Read-Host 'Text layer to reverse').ToCharArray()
[Array]::Reverse($Characters)
-join $Characters
~~~

🟩 **VERIFY:** Record `original → operation/parameters → intermediate → next operation → final`. If the output contains a URL or shell command, read it as evidence instead of opening/running it. A keyless decoder cannot generally recover proper AES ciphertext or reverse a password hash. Official [CyberChef operation catalog](https://github.com/gchq/CyberChef/blob/master/src/core/config/Categories.json) and [Vigenère implementation](https://github.com/gchq/CyberChef/blob/master/src/core/operations/Vigen%C3%A8reDecode.mjs) document the named operations.

✍️ **RECORD ANSWER:** Copy the final phrase/key/value the question asks for, not the recipe, guessed cipher name or a still-encoded intermediate. Rare formats belong in the targeted lookup pass, not a long guessing session.

<a id="sf12"></a>
### SF12 — Decode supplied XOR bytes or a one-time-pad-style puzzle

🟦 **CHECK:** Identify the ciphertext encoding, key encoding and whether the key is equal-length or deliberately repeating. XOR the decoded bytes, not the visible hex digits.

🟨 **INVESTIGATE — equal-length hex ciphertext and key:**

~~~powershell
$CipherHex = (Read-Host 'Ciphertext as hex bytes') -replace '\s',''
$KeyHex = (Read-Host 'Provided key as hex bytes') -replace '\s',''
foreach ($Value in @($CipherHex,$KeyHex)) {
    if ($Value.Length % 2 -ne 0 -or $Value -notmatch '^[0-9A-Fa-f]+$') { throw 'Invalid hex input.' }
}
[byte[]]$CipherBytes = @([regex]::Matches($CipherHex,'..') | ForEach-Object { [Convert]::ToByte($_.Value,16) })
[byte[]]$KeyBytes = @([regex]::Matches($KeyHex,'..') | ForEach-Object { [Convert]::ToByte($_.Value,16) })
if ($CipherBytes.Length -ne $KeyBytes.Length) { throw 'This equal-length method requires one key byte per ciphertext byte.' }
[byte[]]$PlainBytes = for ($Index=0; $Index -lt $CipherBytes.Length; $Index++) {
    $CipherBytes[$Index] -bxor $KeyBytes[$Index]
}
[Text.Encoding]::UTF8.GetString($PlainBytes)
~~~

For Base64 inputs, decode both with `[Convert]::FromBase64String`; for a literal UTF-8 key use `[Text.Encoding]::UTF8.GetBytes`. In CyberChef, decode ciphertext first and use **XOR** with the correct key encoding. Select a repeating-key method only when the question specifies it.

🟩 **VERIFY:** Re-XORing the recovered bytes with the same key should recover the ciphertext bytes. Wrong encoding/key alignment can produce plausible fragments. [CyberChef XOR](https://gchq.github.io/CyberChef/?op=XOR).

✍️ **RECORD ANSWER:** Submit the exact requested plaintext or hex bytes. Do not include padding or change word spacing unless instructed.

<a id="sf13"></a>
### SF13 — Inspect supplied-key encryption, CMS, DPAPI, EFS or BitLocker

🟦 **CHECK:** Record the exact container, algorithm/mode, key or passphrase source, IV/nonce, salt/KDF and authentication tag. “AES” alone is not enough to choose a correct decryption recipe. The question may ask for encryption metadata rather than plaintext.

🟨 **INVESTIGATE:** For a CMS message addressed to an available, authorized recipient certificate:

~~~powershell
Get-ChildItem Cert:\CurrentUser\My |
    Select-Object Subject,Thumbprint,HasPrivateKey
$CmsFile = Read-Host 'Full path to the supplied CMS message'
Get-CmsMessage -Path $CmsFile | Format-List *
Unprotect-CmsMessage -Path $CmsFile
~~~

The last command displays decrypted content and requires the appropriate authorized private key. Do not run it merely to inspect a certificate. For a supplied AES puzzle in approved offline CyberChef: decode the input representation first → **AES Decrypt** → enter the exact key encoding, mode, IV/nonce and other supplied parameters → examine the output. Do not silently change mode/padding until the output looks readable.

For metadata only:

~~~powershell
manage-bde.exe -status
$EvidenceFile = Read-Host 'Full path to a file whose EFS status is requested'
cipher.exe /c $EvidenceFile
~~~

A Windows DPAPI-protected credential/export is often tied to its original user/machine context. A different login or VM can legitimately fail to decrypt it. Do not extract unrelated credential databases or private keys; use the identity/key and file explicitly supplied by the exercise.

🟩 **VERIFY:** A successful decryption must also match the expected type and, when applicable, validate its authentication tag. Preserve the original ciphertext; save any requested output to a new case file. A BitLocker status query does not unlock/decrypt a volume. [CMS commands](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/unprotect-cmsmessage?view=powershell-5.1) · [DPAPI scope](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) · [cipher](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cipher).

✍️ **RECORD ANSWER:** Give the requested plaintext, certificate recipient, algorithm, encryption state or key identifier. Do not substitute a file hash for an encryption key or expose a private key when only its thumbprint is requested.

<a id="sf14"></a>
### SF14 — List an archive and inspect only its relevant contents

🟦 **CHECK:** Note the format, member filename and any supplied password clue. An archive may have another archive or encoded file inside. List before extracting; choose a new case subfolder rather than the source directory.

🟨 **INVESTIGATE — GUI:** Open a **working copy** with the already approved archive manager. Look at the member names, paths, sizes and comments. If the question supplies a password, enter it at the prompt. Do not launch an executable or active document inside it.

For an ordinary ZIP with built-in .NET support:

~~~powershell
$ArchiveFile = Read-Host 'Full path to the ZIP working copy'
Add-Type -AssemblyName System.IO.Compression.FileSystem
$Archive = [IO.Compression.ZipFile]::OpenRead($ArchiveFile)
try { $Archive.Entries | Select-Object FullName,Length,CompressedLength,LastWriteTime }
finally { $Archive.Dispose() }
~~~

If an approved 7-Zip command is available:

~~~powershell
$ArchiveFile = Read-Host 'Full path to the archive working copy'
7z.exe l -slt $ArchiveFile
~~~

To extract a named member, use the archive GUI's **Extract** action into a new empty folder under `$CaseDir`; select only the relevant member and inspect its full path first. Prefer the GUI password prompt over putting a secret in shell arguments/history. Built-in ZIP support is not a general encrypted-ZIP/7z decoder.

🟩 **VERIFY:** Confirm the extracted file belongs to the right archive/member and inspect its real type/hash before opening it as data. Reject unexpected absolute or parent-directory paths, and do not use blanket overwrite options. If a tool reports an unsupported compression/encryption method, record that limitation rather than calling the archive corrupt. [ZipArchive entries](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.ziparchive.entries) · [7-Zip official documentation](https://www.7-zip.org/).

✍️ **RECORD ANSWER:** An archive's name, a member's stored path, the extracted file's local path, its password and its plaintext are distinct answers. Supply the one actually requested.

<a id="sf15"></a>
### SF15 — Inspect image/audio/PDF metadata and clue-led steganography

🟦 **CHECK:** Start with the visible content, original filename and actual file type. “Hidden message” can mean a comment/author tag, attached file, image channel, QR code, audio spectrogram, appended content or real steganography. It does not identify a particular algorithm by itself.

🟨 **INVESTIGATE — metadata first:** On a working copy, right-click → **Properties → Details**. With an already approved ExifTool:

~~~powershell
$EvidenceFile = Read-Host 'Full path to the working copy'
exiftool.exe -a -G1 -s $EvidenceFile
~~~

`-a` includes duplicate tags; `-G1` shows their group; `-s` prints tag names. This invocation reads metadata. Do not add tag-assignment arguments. For PDF, use a permitted viewer's **Properties** and **Attachments** panes without enabling active content. If Poppler is already approved, `pdfinfo.exe 'C:\path\copy.pdf'` reads metadata and `pdftotext.exe -layout 'C:\path\copy.pdf' -` prints extractable text.

| Specific clue | Exact next action on a copy |
|---|---|
| Author, comment, GPS, software tag | Find that named tag in ExifTool output; retain its group because two tags can conflict. |
| QR/barcode | Use the approved viewer/decoder on the supplied image; record the decoded text without opening its URL. |
| Audio/spectrogram | In approved Audacity: **File → Import → Audio** → track menu → **Spectrogram**. Adjust the displayed frequency range only when the clue warrants it; inspect the whole timeline. |
| Image layers/alpha/channel | In approved GIMP: open the copy → **Windows → Dockable Dialogs → Layers / Channels**; inspect existing layers/channels rather than overwriting the file. |
| Tool named as steghide; supplied passphrase | With approved `steghide`, run `steghide info 'C:\path\copy.jpg'`; if an embedded payload is confirmed, use `steghide extract -sf 'C:\path\copy.jpg' -xf 'C:\path\case\recovered.bin'` and enter the provided passphrase at its prompt. |
| LSB/bit-plane clue | Use the approved tool named by the exercise; record channel order, bit plane and traversal. Do not treat any short printable run as proof. |
| Appended archive | Inspect strings/header/trailer and archive listing using [SF06](#sf06)/[SF14](#sf14); extract a recognized payload to a separate case file with an approved parser. |

🟩 **VERIFY:** Confirm output with the clue and original artifact, then hash any recovered file. Tool support differs by format; failure of one stego extractor does not prove no hidden data exists. Metadata can be edited and timestamps may lack a timezone. [ExifTool options](https://exiftool.org/exiftool_pod.html) · [Audacity spectrogram view](https://manual.audacityteam.org/man/spectrogram_view.html) · [steghide manual](https://steghide.sourceforge.net/documentation/manpage.php).

✍️ **RECORD ANSWER:** Record the exact tag value, decoded text, attachment/member name or recovered content requested. Preserve punctuation/case and do not substitute an approximate description of the image.

## 4 · Events, authentication and execution history

<a id="sf16"></a>
### SF16 — Search live or saved event logs and read named fields correctly

🟦 **CHECK:** Identify the correct **computer, channel, event ID and time window**. Security IDs depend on auditing/retention; many role events are elsewhere. A `.evtx` file supplied in the question may contain the evidence even when the live log does not.

🟨 **INVESTIGATE — GUI:** **Win+R → `eventvwr.msc` → Windows Logs → Security/System** or the named **Applications and Services Logs** channel → **Filter Current Log** → set the time/IDs → inspect **General** and **Details → XML View**. For a supplied file, use **Action → Open Saved Log**. Do not use **Clear Log**.

**Run this time-window setup before the event-query cards SF17–SF19, SF21–SF22, SF32 or SF37:**

~~~powershell
$From = [DateTimeOffset]::Parse((Read-Host 'Start timestamp WITH offset, such as 2030-01-02T00:00:00Z'))
$To = [DateTimeOffset]::Parse((Read-Host 'End timestamp WITH offset'))
if ($To -le $From) { throw 'End must be later than start.' }
Get-TimeZone
~~~

**Run this named-field helper in the same window.** It reads the event XML and prefixes data fields with `Data_`, avoiding fragile positional indexes:

~~~powershell
function Convert-ForensicEvent {
    param($EventRecord)
    $EventXml = [xml]$EventRecord.ToXml()
    $Row = [ordered]@{
        TimeUtc = $EventRecord.TimeCreated.ToUniversalTime().ToString('o')
        Computer = $EventRecord.MachineName
        Channel = $EventRecord.LogName
        Provider = $EventRecord.ProviderName
        AuditKeywords = $EventRecord.KeywordsDisplayNames -join ', '
        EventId = $EventRecord.Id
        RecordId = $EventRecord.RecordId
    }
    foreach ($Field in @($EventXml.Event.EventData.Data)) {
        if ($Field -is [System.Xml.XmlElement] -and $Field.HasAttribute('Name')) {
            $Row['Data_' + $Field.GetAttribute('Name')] = $Field.InnerText
        }
    }
    [pscustomobject]$Row
}
~~~

Example live query; replace the ID/channel with the question's:

~~~powershell
$Events = @(Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4624
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue)
$Events.Count
$Events | Sort-Object TimeCreated | Select-Object -First 50 TimeCreated,Id,RecordId,MachineName
$Events | Select-Object -First 1 | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

The first display shows **only 50 results**; it is not a complete answer list. To inspect one exact returned record from that single-host/channel query:

~~~powershell
$SelectedRecordId = [long](Read-Host 'Exact RecordId from the returned events')
$SelectedEvents = @($Events | Where-Object RecordId -eq $SelectedRecordId)
if ($SelectedEvents.Count -eq 0) { throw 'That record was not in this query; check host, channel and time range.' }
$SelectedEvents | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
$SelectedEvents | ForEach-Object { $_.ToXml() }
~~~

Inspect **AuditKeywords** and the event's outcome/status fields when deciding whether an attempt succeeded. Keywords can be localized; XML/system fields retain the source record. For a supplied `.evtx`:

~~~powershell
$EvtxFile = Read-Host 'Full path to the supplied EVTX working copy'
Get-WinEvent -FilterHashtable @{
    Path=$EvtxFile; Id=4624
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

If preserving the current channel is necessary, after [SF03](#sf03):

~~~powershell
$ExportPath = Join-Path $CaseDir 'Security-original.evtx'
if (Test-Path -LiteralPath $ExportPath) { throw 'Original export exists; keep it.' }
wevtutil.exe epl Security $ExportPath
if ($LASTEXITCODE -ne 0) { throw 'Log export failed; inspect the error.' }
Get-FileHash -LiteralPath $ExportPath -Algorithm SHA256
~~~

🟩 **VERIFY:** Event record IDs are meaningful with their computer/channel, not globally unique. Newest-first is the default; sort ascending or use `-Oldest` for a first-occurrence question and do not truncate the candidate set first. Some providers use **UserData** instead of **EventData**; inspect `ToXml()` or XML View when the helper has no named fields. A missing message description on another machine can be a missing provider resource, not an empty record. [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-5.1) · [filter construction](https://learn.microsoft.com/en-us/powershell/scripting/samples/creating-get-winevent-queries-with-filterhashtable) · [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).

✍️ **RECORD ANSWER:** Use the requested field and timezone, with computer/channel/event/record ID in your private proof. “No events matched” is a query result, not proof an action never happened. Do not enable auditing now and mistake a new test event for historical evidence.

<a id="sf17"></a>
### SF17 — Find a successful/failed login, RDP source or authentication host

🟦 **CHECK:** Distinguish **who authenticated**, **who initiated an action**, **where it happened**, and **whether it succeeded**. Security 4624 occurs on the computer where the logon session is created. A DC may separately record Kerberos/NTLM validation. Run the [SF16](#sf16) time window and helper first.

🟨 **INVESTIGATE:**

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4624,4625,4648
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } |
    Select-Object TimeUtc,Computer,EventId,RecordId,Data_TargetDomainName,Data_TargetUserName,Data_LogonType,Data_IpAddress,Data_IpPort,Data_WorkstationName,Data_Status,Data_SubStatus,Data_TargetLogonId |
    Format-List
~~~

| Lead | Interpret it as |
|---|---|
| 4624 / 4625 | Successful logon / failed logon attempt; read **Target** user/domain and status fields. |
| LogonType 2 / 3 / 5 / 10 / 11 | Interactive / network / service / RemoteInteractive (RDP-type) / cached interactive. Type 3 alone is not proof of an interactive desktop session. |
| 4648 | Explicit credentials were used in an attempt; it is not by itself proof that the remote action succeeded. |
| 4768 / 4769 / 4771 | DC-side Kerberos TGT / service ticket / preauthentication failure evidence. |
| 4776 | NTLM credential validation on the authoritative computer; it provides a workstation field, not necessarily a source IP. |
| 4740 | Account lockout; inspect the caller-computer field and correlate the preceding attempts. |

For the corresponding DC/authoritative host, query `Id=4768,4769,4771,4776,4740` in the same way and inspect **all named fields** rather than reusing a 4624 field list.

For RDP, Event Viewer → **Applications and Services Logs → Microsoft → Windows → TerminalServices-RemoteConnectionManager → Operational**, and **TerminalServices-LocalSessionManager → Operational**. Inspect events around the same account/time. Authentication-stage events such as 1149 alone do not prove a completed desktop session; correlate with 4624 type 10 and session events. Channel fields and availability vary by version/configuration.

🟩 **VERIFY:** A blank, `-`, loopback or absent IP must not be replaced by a guessed client address. Source port is not the server's RDP listening port. Correlate account, computer, time, logon/session ID and, when available, source address. Audit context can leave network fields missing. [4624 fields](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) · [4625 fields](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) · [4776](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776).

✍️ **RECORD ANSWER:** Give the exact target account, source address, logon type, success/failure status or timestamp requested. A DC's address is not automatically the remote user's source address.

<a id="sf18"></a>
### SF18 — Determine who changed an account, group, password or AD object

🟦 **CHECK:** The **Subject** typically identifies the actor; **Target** identifies the changed account/group. Group events also identify the member added/removed. Current membership does not establish who changed it or when. Run [SF16](#sf16) first.

🟨 **INVESTIGATE — Security log on the relevant account authority:**

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4720,4722,4723,4724,4725,4726,4738,4728,4729,4732,4733,4756,4757,4740
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

| IDs | Question family |
|---|---|
| 4720, 4722, 4725, 4726 | Account created, enabled, disabled, deleted. |
| 4723 / 4724 | Password change / password reset **attempt**; inspect outcome and context. |
| 4738 | Account properties changed. |
| 4728/4729 | Member added/removed from security-enabled global group. |
| 4732/4733 | Member added/removed from security-enabled local/domain-local group. |
| 4756/4757 | Member added/removed from security-enabled universal group. |
| 4740 | Account locked out. |
| 5136 / 5137 / 5141 | AD object modified / created / deleted, when the required directory auditing existed. |

For a directory change on a DC, query the last three IDs and inspect `SubjectUserName`, `ObjectDN`, `ObjectGUID`, `AttributeLDAPDisplayName`, `AttributeValue`, `OperationType` and correlation fields when present. A change may have paired “value deleted” and “value added” records. Do not assume every attribute was audited.

🟩 **VERIFY:** Match the changed account/group by SID when names are ambiguous or renamed. Check subject versus target and local versus domain authority. A subject may be SYSTEM or a service; that does not identify a human without additional evidence. AD 5136 needs appropriate auditing/SACLs; missing records cannot reconstruct the previous value. [4720](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720) · [4732](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732) · [5136](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5136).

✍️ **RECORD ANSWER:** Supply the actor, affected object, changed attribute, old/new value or time asked for. Do not give the group name when the question asks which user was added.

<a id="sf19"></a>
### SF19 — Reconstruct a command, process parent, script or shell history

🟦 **CHECK:** A current process list cannot show every process that ran earlier. Use existing Security 4688, PowerShell, Sysmon or history evidence. Run [SF16](#sf16) first.

🟨 **INVESTIGATE — process creation:**

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4688
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } |
    Select-Object TimeUtc,Computer,RecordId,Data_SubjectUserName,Data_NewProcessId,Data_NewProcessName,Data_ProcessId,Data_ParentProcessName,Data_CommandLine |
    Format-List
~~~

4688 PIDs are often **hexadecimal**. Convert an actual recorded value before comparing it with decimal Task Manager output:

~~~powershell
$HexPid = Read-Host 'Hex process ID from the event, for example 0x1234'
[Convert]::ToInt64(($HexPid -replace '^0x',''),16)
~~~

For existing PowerShell logs:

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-PowerShell/Operational'; Id=4103,4104
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

A long 4104 script block can be split into messages. Group the same **ScriptBlockId**, then order by **MessageNumber** and check **MessageTotal**; do not treat a fragment as the whole script. Inspect decoded text using [SF09](#sf09), never execute it.

If `Microsoft-Windows-Sysmon/Operational` already exists, query the relevant IDs with the same helper: **1** process creation, **3** network connection, **11** file creation, **22** DNS query. Correlate **ProcessGuid** where available, plus image/user/time. These records depend on the installed version/configuration; do not install Sysmon to invent past activity.

For the **current shell's** PSReadLine history location:

~~~powershell
Get-PSReadLineOption | Select-Object HistorySavePath,HistorySaveStyle
~~~

Read a named user's existing `AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\*_history.txt` only when relevant and authorized. `Get-History` describes this PowerShell session, not every user's saved history. Ordinary history text normally does not timestamp each line or prove that a command succeeded.

🟩 **VERIFY:** 4688 command lines can be empty if command-line auditing was not enabled. A PID can be reused, so match time, image and parent context. Script logs/history can contain sensitive input and may be incomplete or altered. [4688](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) · [PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows?view=powershell-5.1) · [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) · [PSReadLine history](https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline).

✍️ **RECORD ANSWER:** Preserve the exact executable, arguments, parent path, script field or account requested. Do not submit the investigator's newly run command as the historical command.

## 5 · Current processes and persistence evidence

<a id="sf20"></a>
### SF20 — Connect a live port/PID to its executable, account and service

🟦 **CHECK:** Determine whether the prompt asks about **current state** or a historical event. Local and remote ports are different; UDP has no TCP-style LISTEN state. One process can own several ports.

🟨 **INVESTIGATE — GUI:** Task Manager → **Details** → right-click column headings → show **PID / Command line / User name**. Resource Monitor → **Network → Listening Ports**. PowerShell:

~~~powershell
Get-Date -Format o
Get-NetTCPConnection | Sort-Object OwningProcess,LocalPort |
    Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,State,OwningProcess
Get-NetUDPEndpoint | Select-Object LocalAddress,LocalPort,OwningProcess
$TargetProcessId = [uint32](Read-Host 'PID from the relevant row')
$ProcessObject = Get-CimInstance Win32_Process -Filter "ProcessId=$TargetProcessId"
$ProcessObject | Format-List ProcessId,ParentProcessId,CreationDate,ExecutablePath,CommandLine
if ($null -ne $ProcessObject) { Invoke-CimMethod -InputObject $ProcessObject -MethodName GetOwner }
Get-CimInstance Win32_Service | Where-Object ProcessId -eq $TargetProcessId |
    Format-List Name,DisplayName,State,StartName,PathName
~~~

🟩 **VERIFY:** Save the collection time and evidence chain: socket → PID → executable/command line → account → service/task. `0.0.0.0`/`::` is a wildcard local binding, not a remote attacker's address. A protected/exited process can hide its path; do not kill it or weaken protection to force a result. PIDs can be reused. [Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) · [Win32_Process](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process).

✍️ **RECORD ANSWER:** Give the requested **local** listening port, remote IP, PID, account or full executable path. Use [SF19](#sf19)/[SF39](#sf39) for earlier activity instead of assuming this snapshot proves it.

<a id="sf21"></a>
### SF21 — Identify a service's true name, launch command and installation evidence

🟦 **CHECK:** A display name is not necessarily the service name. `PathName` can contain executable plus arguments; the service account is `StartName`. Current configuration may differ from the installation event.

🟨 **INVESTIGATE — GUI:** **Win+R → `services.msc` → exact service → Properties**. Read service name, path, startup type and **Log On** account without applying changes.

~~~powershell
Get-CimInstance Win32_Service |
    Select-Object Name,DisplayName,State,StartMode,StartName,PathName
$ServiceName = Read-Host 'Exact service Name from the inventory'
Get-CimInstance Win32_Service | Where-Object Name -eq $ServiceName |
    Format-List Name,DisplayName,State,StartMode,StartName,ProcessId,PathName
reg.exe query "HKLM\SYSTEM\CurrentControlSet\Services\$ServiceName" /v ImagePath
~~~

For historical installation, after [SF16](#sf16):

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='System'; Id=7045
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

Security **4697**, when audited, can provide service-installation/actor evidence. Preserve the binary's hash and static strings with [SF06](#sf06)/[SF07](#sf07). Do not use `Start-Service`, stop the service or run its path to “see what happens.”

🟩 **VERIFY:** Compare the event's original image path/account with current configuration and file evidence. Legitimate services can also launch interpreters or use unusual paths. Split quoted executable and arguments carefully; a naive first-space split breaks `C:\Program Files\...`. [4697](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4697) · [Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service).

✍️ **RECORD ANSWER:** Match the requested service name, display name, executable path, complete command, account or creator. Preserve arguments if the question asks for the command line.

<a id="sf22"></a>
### SF22 — Inspect a scheduled task's action, trigger, identity and creation history

🟦 **CHECK:** A task's folder/path and name together identify it. A task can have multiple actions or triggers; its name alone does not reveal its behavior.

🟨 **INVESTIGATE — GUI:** **Win+R → `taskschd.msc` → Task Scheduler Library** → relevant subfolder → select task → **General / Triggers / Actions / History**. Inspect without running/disabling it.

~~~powershell
Get-ScheduledTask | Select-Object TaskPath,TaskName,State
$TaskName = Read-Host 'Exact task name'
$TaskPath = Read-Host 'Exact task path including leading/trailing backslash, for example \Example\'
$TaskObject = Get-ScheduledTask -TaskName $TaskName -TaskPath $TaskPath
$TaskObject.Actions | Format-List *
$TaskObject.Triggers | Format-List *
$TaskObject.Principal | Format-List *
Get-ScheduledTaskInfo -TaskName $TaskName -TaskPath $TaskPath | Format-List *
Export-ScheduledTask -TaskName $TaskName -TaskPath $TaskPath
~~~

The last command **prints XML**; it does not change or run the task. Inspect `<Command>`, `<Arguments>`, `<WorkingDirectory>`, principal and triggers. An XML `<Author>` field is editable metadata; it is not proof of the creator.

For historical creator/changes, after [SF16](#sf16), query Security **4698** (created), **4702** (updated), **4699** (deleted), **4700/4701** (enabled/disabled) and inspect subject plus task content. Existing TaskScheduler/Operational events can provide run history; “History disabled” means past data may be absent.

🟩 **VERIFY:** Associate each action with this exact task, not a flattened list from many tasks. Current `LastRunTime`/result is not a complete history or proof that every payload operation succeeded. [Get-ScheduledTask](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtask) · [4698](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4698).

✍️ **RECORD ANSWER:** Include task path when requested or needed to distinguish duplicate names. Report the exact action/arguments, schedule, principal or historical subject specified by the question.

<a id="sf23"></a>
### SF23 — Inspect startup registry values, IFEO redirects and WMI persistence

🟦 **CHECK:** A registry **key path**, **value name**, **type** and **data** are different answer fields. HKCU is the account running the query; it does not automatically represent the user named by the question.

🟨 **INVESTIGATE — GUI:** Run **`regedit`**, navigate to the exact key and read it without editing. For startup items:

~~~powershell
reg.exe query 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
reg.exe query 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
reg.exe query 'HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run'
reg.exe query 'HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
Get-ChildItem -LiteralPath ([Environment]::GetFolderPath('Startup')),([Environment]::GetFolderPath('CommonStartup')) -Force
~~~

For an exact executable named in an Image File Execution Options clue:

~~~powershell
$ExecutableName = Read-Host 'Exact executable filename, for example sethc.exe'
reg.exe query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\$ExecutableName" /s
~~~

For existing permanent WMI subscriptions:

~~~powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter |
    Format-List Name,EventNamespace,QueryLanguage,Query
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer |
    Format-List Name,ExecutablePath,CommandLineTemplate
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer |
    Format-List Name,ScriptingEngine,ScriptText
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding |
    Format-List Filter,Consumer
~~~

🟩 **VERIFY:** Match a binding's referenced **filter and consumer** before attributing an action. Legitimate software uses WMI subscriptions too. Read a target user's loaded hive under `HKEY_USERS\SID` only after mapping the SID; use [SF38](#sf38) for an offline hive rather than importing `.reg` files or loading unknown hives into the live system. Registry/WMI inspection is not authorization to delete the object. [Registry provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_registry_provider?view=powershell-5.1) · [permanent WMI consumers](https://learn.microsoft.com/en-us/windows/win32/wmisdk/receiving-events-at-all-times).

✍️ **RECORD ANSWER:** Copy the exact registry value or WMI object/query/action requested. A command string is evidence to describe, not a command to paste and execute.

## 6 · Accounts, Active Directory and Group Policy

<a id="sf24"></a>
### SF24 — Distinguish local/domain accounts, SIDs and renamed built-ins

🟦 **CHECK:** `SERVER\Alex` and `DOMAIN\Alex` can be different identities. The last component of a SID is its RID; a display name is not a reliable unique identifier. A DC's ordinary domain accounts must be queried through AD, not treated as local SAM accounts.

🟨 **INVESTIGATE — standalone/member GUI:** **Computer Management → Local Users and Groups → Users / Groups**. On a DC use [SF25](#sf25). On a standalone/member in 64-bit Windows PowerShell:

~~~powershell
Get-LocalUser | Select-Object Name,Enabled,SID,LastLogon,PasswordLastSet,Description
Get-LocalGroup | Select-Object Name,SID,Description
$AdministratorsGroup = Get-LocalGroup -SID 'S-1-5-32-544'
Get-LocalGroupMember -Group $AdministratorsGroup.Name |
    Select-Object Name,SID,ObjectClass,PrincipalSource
whoami.exe /user
whoami.exe /groups
~~~

Find renamed built-ins by SID rather than English names:

~~~powershell
Get-LocalUser | Where-Object { $_.SID.Value -match '-(500|501)$' } |
    Select-Object Name,Enabled,SID
~~~

A token from `whoami /groups` describes the current session; it may predate a recent membership change. An unresolved SID can be a deleted account or unavailable domain, not proof it was never authorized.

🟩 **VERIFY:** Match the correct local/domain scope and SID against the question. Do not create a same-named local account, rename a user or change membership to make a query succeed. `Get-LocalGroupMember` can expose domain groups; investigate their membership using [SF25](#sf25). [LocalAccounts module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/?view=powershell-5.1) · [well-known SIDs](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers).

✍️ **RECORD ANSWER:** Return the requested `Name`, SID, RID, qualified account or group. If the question asks which renamed built-in administrator exists, use the account ending in RID 500, not a guessed account named Administrator.

<a id="sf25"></a>
### SF25 — Inspect AD users, OUs, direct/nested groups and last-logon evidence

🟦 **CHECK:** Use the authorized DC and AD module. AD `-Identity` accepts the shown sAMAccountName, SID, GUID or distinguished name; do not paste `DOMAIN\user` as if it were always an AD identity value. Determine whether membership is direct, nested or primary.

🟨 **INVESTIGATE — GUI:** `dsa.msc` → **View → Advanced Features** → actual domain/OU → object **Properties**. **Members** shows a group's direct members; inspect nested group objects separately.

~~~powershell
Import-Module ActiveDirectory
$ADServer = Read-Host 'Authorized DC hostname/FQDN to query'
$UserIdentity = Read-Host 'Exact sAMAccountName, SID or distinguished name'
$AdUser = Get-ADUser -Server $ADServer -Identity $UserIdentity -Properties WhenCreated,WhenChanged,MemberOf,PrimaryGroupID,LastLogon,LastLogonTimestamp,PasswordLastSet
$AdUser | Format-List SamAccountName,UserPrincipalName,Name,SID,Enabled,DistinguishedName,WhenCreated,WhenChanged,MemberOf,PrimaryGroupID,PasswordLastSet,LastLogon,LastLogonTimestamp
$GroupIdentity = Read-Host 'Exact group sAMAccountName, SID or distinguished name'
Get-ADGroup -Server $ADServer -Identity $GroupIdentity | Format-List Name,SamAccountName,SID,GroupScope,GroupCategory,DistinguishedName
Get-ADGroupMember -Server $ADServer -Identity $GroupIdentity |
    Select-Object Name,SamAccountName,ObjectClass,SID
Get-ADGroupMember -Server $ADServer -Identity $GroupIdentity -Recursive |
    Select-Object Name,SamAccountName,ObjectClass,SID
~~~

For the primary group, which ordinary `memberOf` does not fully describe:

~~~powershell
$PrimaryGroupSid = $AdUser.SID.AccountDomainSid.Value + '-' + $AdUser.PrimaryGroupID
Get-ADGroup -Server $ADServer -Identity $PrimaryGroupSid | Select-Object Name,SamAccountName,SID
~~~

If the question asks specifically for a raw AD FILETIME attribute, convert the **observed nonzero** value with `[DateTime]::FromFileTimeUtc([long]$AdUser.LastLogon)`. Zero means no known value for that attribute on that source.

**Only if the question asks for the domain-wide `lastLogon` maximum**, and you are authorized to query every DC in that user's domain, use the same `$ADServer` and `$UserIdentity` from above:

~~~powershell
$DcList = @(Get-ADDomainController -Server $ADServer -Filter * -ErrorAction Stop)
$LogonRows = foreach ($Dc in $DcList) {
    try {
        $DcUser = Get-ADUser -Server $Dc.HostName -Identity $UserIdentity -Properties lastLogon -ErrorAction Stop
        $RawTime = [long]$DcUser.lastLogon
        [pscustomobject]@{DC=$Dc.HostName;Status='Read';RawFileTime=$RawTime;TimeUtc=$(if ($RawTime -gt 0) { [DateTime]::FromFileTimeUtc($RawTime).ToString('o') } else { 'Unknown/zero' })}
    } catch {
        [pscustomobject]@{DC=$Dc.HostName;Status='Unread';RawFileTime=$null;TimeUtc=$_.Exception.Message}
    }
}
$LogonRows | Sort-Object RawFileTime -Descending | Format-Table -Wrap
if (@($LogonRows | Where-Object Status -eq 'Unread').Count -gt 0) {
    Write-Warning 'At least one DC was unreadable: the largest observed value is NOT an authoritative domain-wide maximum.'
}
~~~

Do not use this extra query when the question asks for a particular DC's stored attribute or a specific RDP/interactive logon; use that requested source. If every raw value is zero, the attribute does not establish a known logon time.

🟩 **VERIFY:** `lastLogon` is DC-specific and not replicated; an authoritative domain-wide maximum requires checking every relevant DC, when authorized and reachable. `lastLogonTimestamp` is replicated but updated on a delay, so it is not an exact last-interactive-login timestamp. The `LastLogonDate` convenience property is based on that delayed value. Use logs for a particular historical login. Recursive output flattens membership and may not preserve the intermediate group path; record each direct link if the path is asked for. [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser) · [Get-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember) · [lastLogon](https://learn.microsoft.com/en-us/windows/win32/adschema/a-lastlogon) · [lastLogonTimestamp](https://learn.microsoft.com/en-us/windows/win32/adschema/a-lastlogontimestamp).

✍️ **RECORD ANSWER:** Report the exact username, OU/distinguished name, group, membership path or timestamp requested. `CN=Users` is a container and is not an OU simply because it appears in a distinguished name.

<a id="sf26"></a>
### SF26 — Identify a GPO, its scope and the actually applicable password policy

🟦 **CHECK:** A GPO's display name, GUID, link location, configured setting and resulting setting are different questions. Local password policy on a member concerns local accounts; domain users use domain account policy and possibly a fine-grained policy.

🟨 **INVESTIGATE — GUI:** `gpmc.msc` → **Forest → Domains → actual domain → Group Policy Objects** → selected GPO **Details / Settings / Scope**. For what actually applied to a computer/user, use **Group Policy Results → Group Policy Results Wizard**, select the authorized target and examine **Settings / Winning GPO**. Do not edit or refresh policy to answer what was present before your changes.

With the installed GroupPolicy module:

~~~powershell
Import-Module GroupPolicy
$GpoDomain = Read-Host 'Actual DNS domain name whose policy is requested'
$GpoDc = Read-Host 'Authorized DC hostname/FQDN for that domain'
Get-GPO -All -Domain $GpoDomain -Server $GpoDc | Select-Object DisplayName,Id,CreationTime,ModificationTime,GpoStatus
$TargetDn = Read-Host 'Exact domain or OU distinguished name whose links are requested'
Get-GPInheritance -Target $TargetDn -Domain $GpoDomain -Server $GpoDc | Format-List *
~~~

For the current computer, an HTML report can be written into the protected case folder from [SF03](#sf03):

~~~powershell
gpresult.exe /scope computer /h (Join-Path $CaseDir 'computer-resultant-policy.html')
~~~

This describes the queried computer and collected state; it is not a report for any arbitrary user mentioned in the question. For a domain user's password policy:

~~~powershell
Import-Module ActiveDirectory
$ADServer = Read-Host 'Authorized DC hostname/FQDN'
$UserIdentity = Read-Host 'Exact AD sAMAccountName, SID or distinguished name'
$ResultantPso = Get-ADUserResultantPasswordPolicy -Server $ADServer -Identity $UserIdentity -ErrorAction Stop
if ($null -ne $ResultantPso) { $ResultantPso | Format-List * }
else { Get-ADDefaultDomainPasswordPolicy -Server $ADServer | Format-List * }
~~~

🟩 **VERIFY:** A successful query returning no resultant PSO means inspect the domain default; a query error is not the same as “no PSO.” A GPO named “Default Domain Policy” is not evidence that every requested setting currently wins. Verify links, inheritance, filtering, target and resulting policy. Existing reports may be stale after later changes. [Get-GPO](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/get-gpo) · [gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) · [resultant PSO](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduserresultantpasswordpolicy) · [domain default](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addefaultdomainpasswordpolicy).

✍️ **RECORD ANSWER:** Give the requested name/GUID, exact value, link DN, filtered principal or resultant policy. Preserve braces around a GUID only if the answer format requests them.

<a id="sf27"></a>
### SF27 — Identify FSMO owners, replication partners, SYSVOL paths or time sources

🟦 **CHECK:** These are domain-topology questions, not a reason to repair/rebuild AD during the evidence pass. DomainRole 4/5 does not identify the current PDC emulator FSMO owner. A domain's PDC is not necessarily the forest-root PDC.

🟨 **INVESTIGATE — on an authorized AD management host:**

~~~powershell
Import-Module ActiveDirectory
$ADServer = Read-Host 'Authorized DC hostname/FQDN'
$Domain = Get-ADDomain -Server $ADServer
$Forest = Get-ADForest -Server $ADServer
$Domain | Select-Object DNSRoot,PDCEmulator,RIDMaster,InfrastructureMaster
$Forest | Select-Object RootDomain,SchemaMaster,DomainNamingMaster
Get-ADDomainController -Server $ADServer -Filter * |
    Select-Object HostName,IPv4Address,Site,IsReadOnly,OperationMasterRoles
~~~

On the actual DC under investigation:

~~~powershell
repadmin.exe /showrepl
Get-SmbShare -Name SYSVOL,NETLOGON | Select-Object Name,Path
w32tm.exe /query /status
w32tm.exe /query /source
w32tm.exe /query /configuration
~~~

🟩 **VERIFY:** A replication neighbor, FSMO owner, current time source and configured time peer can be different computers. Read the precise section/property; record errors and whether the source is a VM time provider. No role transfer/seizure, forced replication, share recreation or `w32tm /config` is needed to answer an identification question. [Get-ADDomain](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomain) · [Get-ADForest](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adforest) · [repadmin showrepl](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc742066(v=ws.11)) · [w32tm](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings).

✍️ **RECORD ANSWER:** Use the requested host/FQDN, site, replication partner, actual share path or observed time source. A healthy-looking status is not a substitute for the specific name requested.

## 7 · Server roles, configuration and application logs

<a id="sf28"></a>
### SF28 — Read DNS aliases, targets, records and zone configuration

🟦 **CHECK:** Determine the actual DNS server, zone, record type and requested side of the mapping. A CNAME's **alias** differs from its **target**; a DNS response from a cache is not the same artifact as an authoritative zone record.

🟨 **INVESTIGATE — GUI:** `dnsmgmt.msc` → actual server → **Forward Lookup Zones / Reverse Lookup Zones** → zone → record. Inspect **Zone Properties** when asked about transfers, dynamic updates or integration.

~~~powershell
Import-Module DnsServer
$DnsHost = Read-Host 'Authorized DNS server hostname/FQDN'
Get-DnsServerZone -ComputerName $DnsHost |
    Select-Object ZoneName,ZoneType,IsDsIntegrated,IsReverseLookupZone,DynamicUpdate
$ZoneName = Read-Host 'Exact zone name from the inventory'
Get-DnsServerResourceRecord -ComputerName $DnsHost -ZoneName $ZoneName |
    Select-Object HostName,RecordType,TimeToLive,Timestamp,RecordData
Get-DnsServerResourceRecord -ComputerName $DnsHost -ZoneName $ZoneName -RRType CNAME |
    Select-Object HostName,@{Name='AliasTarget';Expression={$_.RecordData.HostNameAlias}}
~~~

For a specific record, preserve the object and expand its type-specific data:

~~~powershell
$RecordName = Read-Host 'Exact relative record name shown in this zone'
Get-DnsServerResourceRecord -ComputerName $DnsHost -ZoneName $ZoneName -Name $RecordName |
    ForEach-Object { $_ | Format-List HostName,RecordType,TimeToLive; $_.RecordData | Format-List * }
~~~

For zone-transfer/secondary-server or dynamic-update configuration, inspect the complete zone object rather than inferring it from an ordinary DNS answer:

~~~powershell
Get-DnsServerZone -ComputerName $DnsHost -Name $ZoneName | Format-List *
~~~

| Record | Value to distinguish |
|---|---|
| A / AAAA | IPv4 / IPv6 address. |
| CNAME | Alias name versus canonical target. |
| PTR | Reverse-zone record name versus pointed-to hostname. |
| SRV | Service owner, target, port, priority and weight. |
| MX | Mail exchanger target versus preference. |
| NS | Zone owner versus authoritative nameserver. |
| TXT | Actual text strings; an encoded clue may span strings. |

🟩 **VERIFY:** Compare targets consistently with/without a trailing dot but preserve the requested answer form. An `@` owner represents the zone apex. DNS aging timestamps are not a reliable audit trail of who created a record. For historical changes inspect existing DNS/Directory Service logs and [SF18](#sf18). Secure-only dynamic updates require AD-integrated zones; do not change the zone to satisfy a forensic query. [DNS records](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord) · [DNS zones](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzone).

✍️ **RECORD ANSWER:** If asked for aliases, report the alias names, not the target. If asked for the canonical FQDN, report the target. Do not assume a hostname's IPv4 address is the requested record value.

<a id="sf29"></a>
### SF29 — Distinguish DHCP leases, reservations, scope options and historical assignments

🟦 **CHECK:** A current lease is not a reservation or proof of who used an IP earlier. Option values can be configured at server, scope, reservation or policy level. A client identifier is not always just a MAC address.

🟨 **INVESTIGATE — GUI:** `dhcpmgmt.msc` → actual server → **IPv4 → exact scope → Address Leases / Reservations / Scope Options**; inspect **Server Options** separately.

~~~powershell
Import-Module DhcpServer
$DhcpHost = Read-Host 'Authorized DHCP server hostname/FQDN'
Get-DhcpServerv4Scope -ComputerName $DhcpHost |
    Select-Object ScopeId,Name,StartRange,EndRange,SubnetMask,State
$ScopeId = Read-Host 'Exact ScopeId from the inventory'
Get-DhcpServerv4Lease -ComputerName $DhcpHost -ScopeId $ScopeId |
    Select-Object IPAddress,ClientId,HostName,AddressState,LeaseExpiryTime
Get-DhcpServerv4Reservation -ComputerName $DhcpHost -ScopeId $ScopeId |
    Select-Object IPAddress,ClientId,Name,Description
Get-DhcpServerv4OptionValue -ComputerName $DhcpHost
Get-DhcpServerv4OptionValue -ComputerName $DhcpHost -ScopeId $ScopeId
Get-DhcpServerAuditLog -ComputerName $DhcpHost | Format-List *
~~~

Read the **reported audit-log directory on that DHCP server**, not a guessed client path. On that authorized server, or using an already preserved log copy:

~~~powershell
$DhcpLogFolder = Read-Host 'Exact accessible audit-log folder from the configuration'
Get-ChildItem -LiteralPath $DhcpLogFolder -Filter 'DhcpSrvLog-*.log' -File |
    Select-Object FullName,Length,LastWriteTimeUtc
$DhcpLogFile = Read-Host 'Exact log filename covering the requested time'
Get-Content -LiteralPath $DhcpLogFile -TotalCount 35
$DhcpClue = Read-Host 'Literal IP/client ID from the question'
Select-String -LiteralPath $DhcpLogFile -SimpleMatch -Pattern $DhcpClue |
    Select-Object LineNumber,Line
~~~

Read the log's heading/field descriptions and actual date range. If entries omit a UTC offset, record the source server's timezone rather than labeling them UTC. Weekday-based files can have been overwritten. For reservation-specific options, use `Get-DhcpServerv4OptionValue -ComputerName $DhcpHost -ReservedIP 'ACTUAL_RESERVED_IP'`; inspect applicable policies if the prompt asks what a particular client received.

🟩 **VERIFY:** Option **003** is router/gateway; **006** is DNS servers. Preserve the log's date/time convention and correlate historical leases with the question's time; current leases may describe a different client. A hostname/client ID is asserted network metadata, not automatically a human identity. No client/server release or renewal is necessary to read the evidence. [DHCP options](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue) · [DHCP audit configuration](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverauditlog).

✍️ **RECORD ANSWER:** Give the requested scope, IP, identifier, hostname, option value or time. Preserve the question's MAC/client-ID separator format and do not confuse server options with scope overrides.

<a id="sf30"></a>
### SF30 — Identify an IIS/FTP site's real root, binding and application-pool identity

🟦 **CHECK:** A web URL, IIS site name, physical directory, application path, virtual directory and app-pool identity are different. The default `C:\inetpub\wwwroot` may not host the question's site.

🟨 **INVESTIGATE — GUI:** `inetmgr` → **Sites → exact site → Basic Settings / Bindings / Authentication / Logging**. Then **Application Pools → actual pool → Advanced Settings → Identity**. For FTP, inspect the site's physical path, bindings and FTP-specific logging/authentication features without changing them.

~~~powershell
Import-Module WebAdministration
Get-Website | Select-Object Name,Id,State,PhysicalPath,ApplicationPool
$SiteName = Read-Host 'Exact website name from the inventory'
$Site = Get-Website -Name $SiteName
$Site | Format-List Name,Id,PhysicalPath,ApplicationPool
$Site.Bindings.Collection | Format-Table protocol,bindingInformation,sslFlags -AutoSize
Get-WebApplication -Site $SiteName | Select-Object Path,PhysicalPath,ApplicationPool
Get-WebVirtualDirectory -Site $SiteName | Select-Object Path,PhysicalPath
$PoolName = Read-Host 'Exact application-pool name for the relevant application'
(Get-Item -LiteralPath ('IIS:\AppPools\' + $PoolName)).processModel |
    Format-List identityType,userName,loadUserProfile
~~~

If the provider is missing but IIS is installed, the approved existing IIS Manager or the relevant `applicationHost.config`/`web.config` copy can hold the evidence. Treat configuration as text; it may contain secrets. A site's application can override the root pool/path, so inspect the exact requested application.

🟩 **VERIFY:** Expand environment variables in a stored physical path when the question asks for the resolved path. `ApplicationPoolIdentity` denotes the pool's virtual identity (typically `IIS AppPool\PoolName`); a named custom identity is different. Binding data includes IP, port and host header; HTTPS may also use SNI/certificate settings. [Get-Website](https://learn.microsoft.com/en-us/powershell/module/webadministration/get-website) · [application-pool identities](https://learn.microsoft.com/en-us/iis/manage/configuring-security/application-pool-identities).

✍️ **RECORD ANSWER:** Copy the requested configured/resolved path, site/pool name, account, URL binding or port. Do not submit the app-pool name alone when the question asks for its account identity.

<a id="sf31"></a>
### SF31 — Read IIS/FTP requests and investigate a suspected web shell as data

🟦 **CHECK:** Identify the site, its actual logging directory, log format and requested time. W3C log fields are configurable; column positions must come from each file's **`#Fields:`** header.

🟨 **INVESTIGATE — GUI:** IIS Manager → **exact site → Logging** shows format and directory. Use the site's ID to match its `W3SVC<ID>` folder when that configured layout is used. For FTP, inspect **FTP Logging** and its actual log folder. Do not enable/change logging to manufacture past evidence.

~~~powershell
$LogFile = Read-Host 'Full path to the relevant original or copied W3C log'
Get-Content -LiteralPath $LogFile -TotalCount 25
$Needle = Read-Host 'Literal IP, URI, filename or username from the clue'
Select-String -LiteralPath $LogFile -SimpleMatch -Pattern $Needle |
    Select-Object LineNumber,Line
~~~

For a normal W3C file, this reads the header as field names and shows the matched row as labeled data:

~~~powershell
$FieldNames = $null
Get-Content -LiteralPath $LogFile | ForEach-Object {
    $Line = $_
    if ($Line.StartsWith('#Fields: ')) { $FieldNames = $Line.Substring(9) -split '\s+' }
    elseif ($Line -and -not $Line.StartsWith('#') -and $null -ne $FieldNames -and $Line.IndexOf($Needle,[StringComparison]::OrdinalIgnoreCase) -ge 0) {
        $Values = $Line -split '\s+'
        if ($Values.Count -ne $FieldNames.Count) { Write-Warning 'Unexpected field count; inspect this original line manually.' }
        else {
            $Row = [ordered]@{}
            for ($Index=0; $Index -lt $FieldNames.Count; $Index++) { $Row[$FieldNames[$Index]] = $Values[$Index] }
            [pscustomobject]$Row
        }
    }
} | Format-List *
~~~

Read **date/time**, **c-ip**, **cs-username**, **cs-method**, **cs-uri-stem**, **cs-uri-query**, **sc-status**, **sc-substatus** and **sc-win32-status** only if the header includes them. W3C entry times are **UTC** even when filenames roll over using local time. Other formats have other conventions. A proxy's address can occupy `c-ip`; use an actually logged forwarding field only when its meaning is established.

For a suspected server-side file, get its actual root from [SF30](#sf30), preserve it, then inspect text:

~~~powershell
$SuspectFile = Read-Host 'Full path to the suspected web-script working copy'
Get-Content -LiteralPath $SuspectFile -Raw
Select-String -LiteralPath $SuspectFile -Pattern 'Process.Start','cmd.exe','powershell','FromBase64String','eval\s*\(','system\s*\(' -Context 3,3
~~~

🟩 **VERIFY:** Correlate filename/URI, log time/client, file metadata and execution evidence. A request proves a request was logged; it does not necessarily prove upload, successful execution or a human attacker. An `.aspx`/`.php` extension or suspicious string alone is insufficient. Do not browse to/run the suspected shell. [IIS W3C fields and UTC](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/site/logfile) · [FTP logging configuration](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/sitedefaults/ftpserver/logfile/).

✍️ **RECORD ANSWER:** Give the exact requested source IP, URI, script filename/path, method, account or timestamp. Distinguish URL path from filesystem path and URL-encoded text from its decoded interpretation.

<a id="sf32"></a>
### SF32 — Identify an SMB share, its backing folder and access evidence

🟦 **CHECK:** A share name, UNC path, local backing path, share ACL and NTFS ACL are different. Shares ending in `$` are hidden from ordinary browsing; many administrative and DC shares are legitimate.

🟨 **INVESTIGATE — GUI:** `fsmgmt.msc` → **Shared Folders → Shares** → exact share **Properties**. For its folder ACL, inspect **Properties → Security → Advanced** without applying changes.

~~~powershell
Get-SmbShare | Select-Object Name,Path,Description,Special
$ShareName = Read-Host 'Exact share name'
$Share = Get-SmbShare -Name $ShareName
$Share | Format-List Name,Path,Description,Special
Get-SmbShareAccess -Name $ShareName | Format-Table AccountName,AccessControlType,AccessRight -AutoSize
if ($Share.Path) { Get-Acl -LiteralPath $Share.Path | Format-List Owner,AccessToString }
~~~

For existing historical access, after [SF16](#sf16), query Security **5140** (share accessed), **5145** (detailed share access check), and **4663** (object access with suitable auditing/SACL). Inspect subject/logon ID, share/local path, relative target name, address and access fields when present.

🟩 **VERIFY:** Share permissions alone do not establish effective file access; combine them with NTFS permissions and the correct user/group token. 5145 is an access-check record, and 4663 depends on pre-existing auditing; neither should be stretched into unsupported proof that a file was completely copied or read by a particular person. Keep required `SYSVOL`/`NETLOGON` intact. [Get-SmbShare](https://learn.microsoft.com/en-us/powershell/module/smbshare/get-smbshare) · [5145](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5145) · [4663](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4663).

✍️ **RECORD ANSWER:** For “full local path,” use `Path`; for a share name use `Name`; for a UNC path combine the actual server and share. Do not substitute `\\server\share` for `C:\Data\Share` when the latter is requested.

<a id="sf33"></a>
### SF33 — Read certificate identity, thumbprint, SAN and intended usage

🟦 **CHECK:** Determine the certificate store/file, service binding and requested property. Subject, SAN, issuer, serial number, thumbprint and file hash are distinct values.

🟨 **INVESTIGATE — GUI:** `certlm.msc` opens the **local computer** stores; `certmgr.msc` opens the **current user** stores. Navigate to **Personal → Certificates** → exact certificate → **Details**. Use the actual service binding to choose the relevant certificate, rather than taking the first one.

~~~powershell
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject,Issuer,Thumbprint,SerialNumber,NotBefore,NotAfter,HasPrivateKey
$Thumbprint = (Read-Host 'Exact thumbprint to inspect') -replace '\s',''
$Certificate = Get-Item -LiteralPath ('Cert:\LocalMachine\My\' + $Thumbprint)
$Certificate | Format-List Subject,Issuer,SerialNumber,Thumbprint,NotBefore,NotAfter,HasPrivateKey
$Certificate.Extensions | Where-Object { $_.Oid.Value -in '2.5.29.17','2.5.29.37' } |
    ForEach-Object { $_.Oid.Value; $_.Format($false) }
~~~

Use `Cert:\CurrentUser\My` instead if that is the specified store. **Server Authentication EKU** has OID `1.3.6.1.5.5.7.3.1`; compare OIDs when localized friendly names differ. For a supplied public `.cer` file, `certutil.exe -dump 'C:\path\copy.cer'` inspects it without installing it.

If the question specifically asks for the **SHA-256 certificate fingerprint**, hash the certificate's DER bytes rather than assuming the displayed SHA-1 thumbprint is SHA-256:

~~~powershell
$Sha256 = [Security.Cryptography.SHA256]::Create()
try { ([BitConverter]::ToString($Sha256.ComputeHash($Certificate.RawData))).Replace('-','') }
finally { $Sha256.Dispose() }
~~~

🟩 **VERIFY:** Identify the correct store and service binding; a certificate with the right EKU need not be the bound certificate. Hashing a PEM text file differs from hashing its decoded DER certificate. Metadata questions do not require exporting private keys. [Certificate provider](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/about/about_certificate_provider?view=powershell-5.1) · [certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil).

✍️ **RECORD ANSWER:** Supply the exact requested property, preserving serial leading zeros and the required hex separators/case. Do not call an issuer name the subject or a DNS SAN the certificate's thumbprint.

## 8 · Packet captures and browser evidence

<a id="sf34"></a>
### SF34 — Find an IP, MAC, port, DNS query or conversation in a supplied PCAP

🟦 **CHECK:** Confirm the capture file, capture time range and requested direction. Source/destination addresses describe each packet; “client” and “server” require protocol/conversation context. Do not start a new capture to answer a question about an existing `.pcap`/`.pcapng`.

🟨 **INVESTIGATE — GUI:** In approved Wireshark, **File → Open** a working copy. Choose **View → Time Display Format → UTC Date and Time of Day** when comparing with UTC logs. Use **Statistics → Capture File Properties**, **Endpoints** and **Conversations** for scope and peers. Select a packet and expand its protocol fields.

| Display filter | What to inspect |
|---|---|
| `ip.addr == 192.0.2.10` | IPv4 packets to or from the **actual** clue address. Replace this invented example. |
| `ipv6.addr == 2001:db8::10` | IPv6 equivalent. |
| `tcp.port == 445` | Either endpoint's TCP port; use `tcp.srcport`/`tcp.dstport` when direction matters. |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial SYN candidates; retransmissions are not additional distinct connections. |
| `dns` | Query versus response, transaction ID, `dns.qry.name`, answer data. |
| `http.request` | HTTP request method, Host, URI and user-agent when present. |
| `tls.handshake.extensions_server_name` | Visible TLS SNI hostnames when present; not the full URL. |
| `arp` | Local-link address resolution evidence; do not infer a remote host's MAC through a router. |
| `tcp.stream == 0` | One exact stream index; substitute the index found in this capture. |

With approved `tshark` already installed:

~~~powershell
$CaptureFile = Read-Host 'Full path to the PCAP/PCAPNG working copy'
tshark.exe -r $CaptureFile -Y 'dns' -T fields -E header=y -e frame.number -e frame.time_epoch -e ip.src -e ipv6.src -e ip.dst -e ipv6.dst -e dns.flags.response -e dns.qry.name
~~~

🟩 **VERIFY:** Check the full packet fields, not just the summary column. DNS names may occur in replies and repeated queries. NAT, proxies, shared computers, missing packets and clock differences limit attribution. A display filter hides packets without deleting them; clear it to recheck capture scope. [Wireshark display filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) · [TShark manual](https://www.wireshark.org/docs/man-pages/tshark.html) · [TLS fields](https://www.wireshark.org/docs/dfref/t/tls.html).

✍️ **RECORD ANSWER:** Give the requested source/destination/client/server address or port and preserve frame/stream number in your proof. A DNS query or SNI value is evidence of a name, not proof the entire site content was downloaded.

<a id="sf35"></a>
### SF35 — Follow a conversation or recover a transferred object without running it

🟦 **CHECK:** Determine whether the requested answer is a command, filename, plaintext credential in a supplied lab capture, URL, transferred content or encrypted-traffic metadata. A port number alone does not guarantee the protocol.

🟨 **INVESTIGATE — GUI:** Select a relevant packet → **Analyze → Follow → TCP Stream** (or the appropriate supported stream type). Inspect both directions, then select only the requested direction when needed. Read the command/reply and its context. For supported file-transfer protocols, use **File → Export Objects → protocol** → select the exact object → save into the protected case folder from [SF03](#sf03). Hash and inspect the exported file as data.

Useful filters include `http.request`, `ftp`, `ftp-data`, `smtp`, `smb2` and the exact `tcp.stream == N`. An HTTP object name, Content-Disposition filename, URI and saved local filename can differ. For HTTP, confirm Host plus URI rather than inventing a scheme or path from a hostname alone.

For a permitted command-line inspection of one known TCP stream:

~~~powershell
$CaptureFile = Read-Host 'Full path to the PCAP working copy'
$StreamNumber = [int](Read-Host 'Exact TCP stream index from Wireshark')
tshark.exe -r $CaptureFile -q -z "follow,tcp,ascii,$StreamNumber"
~~~

🟩 **VERIFY:** Reassembled streams can be incomplete when packets are missing, and ASCII rendering is not a binary-safe file export. Use the Export Objects/Raw-save facility for bytes; PowerShell 5.1 text redirection can corrupt binary output. TLS/SSH/SMB encryption generally hides payload without appropriate supplied session keys and supported decryption; a server private key alone is not a universal solution. A visible TLS certificate/SNI is not the decrypted application message. [Follow streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) · [Export Objects](https://www.wireshark.org/docs/wsug_html_chunked/ChIOExportSection.html) · [TLS decryption](https://wiki.wireshark.org/TLS).

✍️ **RECORD ANSWER:** Copy the exact requested command/filename/value from the correct direction and frame range. Do not execute an exported payload, open a captured attack URL, or submit a guessed value for encrypted content.

<a id="sf36"></a>
### SF36 — Investigate browser history/downloads using a consistent SQLite snapshot

🟦 **CHECK:** Determine the actual **user and browser profile**. The administrator's current history is not another user's history. Browser files can be changing, locked or split across a main database and `-wal`/`-shm` companions.

🟨 **INVESTIGATE — locate before opening the browser:** Typical Windows paths include:

| Browser | Relevant profile artifact |
|---|---|
| Edge | `C:\Users\USER\AppData\Local\Microsoft\Edge\User Data\PROFILE\History` |
| Chrome | `C:\Users\USER\AppData\Local\Google\Chrome\User Data\PROFILE\History` |
| Firefox | `C:\Users\USER\AppData\Roaming\Mozilla\Firefox\Profiles\PROFILE\places.sqlite`; profile selection can be checked in `profiles.ini` |

`PROFILE` can be `Default`, `Profile 1`, a generated Firefox name or a custom location. Do not launch a different profile to “fill in” missing history. If you have a supplied static evidence set, preserve the database and any sidecars together, then inspect copies. Do not use `immutable=1` to ignore a changing live WAL.

For a live database, use a compatible **already approved SQLite CLI** to make a consistent logical snapshot, with [SF03](#sf03) completed:

~~~powershell
$BrowserDb = Read-Host 'Exact original History or places.sqlite path'
if (-not (Test-Path -LiteralPath $BrowserDb -PathType Leaf)) { throw 'Database file not found.' }
$BrowserSnapshot = Join-Path $CaseDir 'browser-logical-snapshot.sqlite'
if (Test-Path -LiteralPath $BrowserSnapshot) { throw 'Snapshot exists; keep it and choose a new case subfolder.' }
$SnapshotSqlPath = $BrowserSnapshot.Replace('\','/').Replace("'","''")
sqlite3.exe -readonly $BrowserDb ".backup '$SnapshotSqlPath'"
if ($LASTEXITCODE -ne 0) { throw 'SQLite backup failed; record the lock/permission/version error.' }
Get-FileHash -LiteralPath $BrowserSnapshot -Algorithm SHA256 -ErrorAction Stop
sqlite3.exe -readonly $BrowserSnapshot '.tables'
sqlite3.exe -readonly $BrowserSnapshot 'PRAGMA quick_check;'
~~~

**Expected:** `.tables` lists the database's real tables and `PRAGMA quick_check` returns `ok`. An error or another integrity result means stop and preserve the error; do not repair the original. Integrity success does not prove history is complete.

This writes a **logical database snapshot**, not a byte-for-byte copy of every original DB/WAL artifact. Preserve the originals separately if the question depends on deleted/uncommitted records. Read-only WAL access needs compatible SQLite and accessible required sidecars; a failed backup is not a reason to delete them or force a checkpoint. The default snapshot name intentionally prevents overwriting an earlier collection.

Inspect the schema before selecting columns:

~~~powershell
sqlite3.exe -readonly $BrowserSnapshot '.schema visits'
sqlite3.exe -readonly $BrowserSnapshot '.schema urls'
sqlite3.exe -readonly $BrowserSnapshot '.schema downloads'
sqlite3.exe -readonly $BrowserSnapshot '.schema downloads_url_chains'
~~~

For a Chromium-family schema with `visits.url`, `visits.visit_time` and `urls.id/url/title`:

~~~powershell
sqlite3.exe -readonly -header -column $BrowserSnapshot "SELECT urls.url, urls.title, datetime(visits.visit_time / 1000000.0 - 11644473600, 'unixepoch') AS visit_utc FROM visits JOIN urls ON urls.id=visits.url ORDER BY visits.visit_time DESC LIMIT 50;"
~~~

For Firefox, first inspect `.schema moz_historyvisits` and `.schema moz_places`; if the expected columns are present:

~~~powershell
sqlite3.exe -readonly -header -column $BrowserSnapshot "SELECT moz_places.url, moz_places.title, datetime(moz_historyvisits.visit_date / 1000000.0, 'unixepoch') AS visit_utc FROM moz_historyvisits JOIN moz_places ON moz_places.id=moz_historyvisits.place_id ORDER BY moz_historyvisits.visit_date DESC LIMIT 50;"
~~~

The examples display the **latest 50 records**. For either browser's visit question with a particular URL/time window, use this exact narrowing procedure instead. It searches the entire matching window without the preview limit. The displayed UTC window has second resolution; preserve the raw timestamp if the question requires finer precision:

~~~powershell
$BrowserKind = Read-Host 'Schema: firefox or chromium'
$VisitStart = [DateTimeOffset]::Parse((Read-Host 'Start timestamp WITH offset'))
$VisitEnd = [DateTimeOffset]::Parse((Read-Host 'End timestamp WITH offset'))
if ($VisitEnd -le $VisitStart) { throw 'End must be after start.' }
$StartText = $VisitStart.UtcDateTime.ToString('yyyy-MM-dd HH:mm:ss')
$EndText = $VisitEnd.UtcDateTime.ToString('yyyy-MM-dd HH:mm:ss')
$UrlText = (Read-Host 'Literal URL substring from the clue').Replace("'","''")
if ($BrowserKind -eq 'firefox') {
    $VisitSelect = "SELECT moz_places.url, moz_places.title, moz_historyvisits.visit_date AS raw_visit_time, datetime(moz_historyvisits.visit_date / 1000000.0, 'unixepoch') AS visit_utc FROM moz_historyvisits JOIN moz_places ON moz_places.id=moz_historyvisits.place_id"
} elseif ($BrowserKind -eq 'chromium') {
    $VisitSelect = "SELECT urls.url, urls.title, visits.visit_time AS raw_visit_time, datetime(visits.visit_time / 1000000.0 - 11644473600, 'unixepoch') AS visit_utc FROM visits JOIN urls ON urls.id=visits.url"
} else { throw 'Choose firefox or chromium after checking the actual schema.' }
$VisitQuery = @"
WITH history AS (
 $VisitSelect
)
SELECT * FROM history
WHERE visit_utc >= '$StartText' AND visit_utc < '$EndText' AND instr(url, '$UrlText') > 0
ORDER BY raw_visit_time;
"@
sqlite3.exe -readonly -header -column $BrowserSnapshot $VisitQuery
~~~

The URL substring comparison is literal and case-sensitive; copy its actual case from the candidate result. For a modern Chromium schema containing the inspected download/URL-chain columns:

~~~powershell
sqlite3.exe -readonly -header -column $BrowserSnapshot "SELECT d.id, d.target_path, d.start_time AS raw_start_time, datetime(d.start_time / 1000000.0 - 11644473600, 'unixepoch') AS started_utc, d.state, d.received_bytes, d.total_bytes, c.chain_index, c.url FROM downloads AS d LEFT JOIN downloads_url_chains AS c ON c.id=d.id ORDER BY d.start_time DESC, c.chain_index ASC LIMIT 100;"
~~~

`chain_index=0` is the initial URL; the greatest index for the same download ID is its final recorded redirect target. Read **target_path**, stored state and byte counts together; do not treat an attempted/incomplete download as a completed file. State-code meanings must match the browser database version, not a guessed enum. The query's 100-row display limit can truncate older downloads and URL chains. For a download outside that preview, search the entire requested window by a literal URL or destination-path fragment:

~~~powershell
$DownloadStart = [DateTimeOffset]::Parse((Read-Host 'Download window START timestamp WITH offset'))
$DownloadEnd = [DateTimeOffset]::Parse((Read-Host 'Download window END timestamp WITH offset'))
if ($DownloadEnd -le $DownloadStart) { throw 'End must be after start.' }
$DownloadStartText = $DownloadStart.UtcDateTime.ToString('yyyy-MM-dd HH:mm:ss')
$DownloadEndText = $DownloadEnd.UtcDateTime.ToString('yyyy-MM-dd HH:mm:ss')
$DownloadClue = (Read-Host 'Literal URL/path fragment, or Enter for all in the window').Replace("'","''")
$DownloadQuery = @"
WITH candidates AS (
 SELECT d.id, d.target_path, d.start_time AS raw_start_time,
 datetime(d.start_time / 1000000.0 - 11644473600, 'unixepoch') AS started_utc,
 d.state, d.received_bytes, d.total_bytes, c.chain_index, c.url
 FROM downloads AS d LEFT JOIN downloads_url_chains AS c ON c.id=d.id
)
SELECT * FROM candidates
WHERE started_utc >= '$DownloadStartText' AND started_utc < '$DownloadEndText'
AND (instr(COALESCE(target_path,''), '$DownloadClue') > 0 OR instr(COALESCE(url,''), '$DownloadClue') > 0)
ORDER BY raw_start_time, chain_index;
"@
sqlite3.exe -readonly -header -column $BrowserSnapshot $DownloadQuery
~~~

This literal search is case-sensitive. A matching URL row may be only one step of a longer redirect chain. After selecting its actual numeric download ID, get that download's **full chain** with this block:

~~~powershell
$DownloadId = [long](Read-Host 'Exact numeric download ID from the candidate row')
sqlite3.exe -readonly -header -column $BrowserSnapshot "SELECT d.id, d.target_path, d.start_time AS raw_start_time, datetime(d.start_time / 1000000.0 - 11644473600, 'unixepoch') AS started_utc, d.state, d.received_bytes, d.total_bytes, c.chain_index, c.url FROM downloads AS d LEFT JOIN downloads_url_chains AS c ON c.id=d.id WHERE d.id=$DownloadId ORDER BY c.chain_index;"
~~~

[Chromium download schema](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/download_database.cc).

If Firefox's download schema differs, use the actual already-open approved profile's **Ctrl+J → Downloads** list; inspect the named entry's context menu for **Copy Download Link** or the displayed location without opening/running the downloaded file. Preserve the database first when historical evidence matters. Do not launch another profile or clear history to make the view match.

🟩 **VERIFY:** Chromium's database timestamps use microseconds from the Windows epoch; Firefox history visits use microseconds from the Unix epoch. The SQL above produces UTC; other APIs may use different units. Zero/default timestamp fields do not establish a real activity time, and the displayed `datetime` omits fractional seconds; retain raw values when the question needs that precision. Sync/imported history, private browsing, deletion and multiple profiles limit attribution. Confirm profile, source URL and requested time with another relevant artifact when possible. [SQLite WAL](https://www.sqlite.org/wal.html) · [SQLite CLI and backup](https://www.sqlite.org/cli.html) · [backup semantics](https://www.sqlite.org/backup.html) · [Chromium history schema](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/visit_database.cc) · [Firefox Places](https://firefox-source-docs.mozilla.org/browser/places/index.html).

✍️ **RECORD ANSWER:** Supply the exact URL, filename/path, profile/user or timestamp requested. A URL's title is not its address, and a browser record alone does not prove the named human personally performed every action.

## 9 · Additional evidence — use only when the clue calls for it

<a id="sf37"></a>
### SF37 — Read installed-software records and existing Defender detections

🟦 **CHECK:** An installed-product name, publisher, version, installation timestamp, portable executable and antivirus detection are different artifacts. Avoid `Win32_Product` inventory: it can initiate Windows Installer consistency checks and repairs, altering the image.

🟨 **INVESTIGATE — GUI:** **Programs and Features** lists registered software; existing Windows Security/Defender history, where available, shows prior detections. Do not uninstall, scan, quarantine or restore an item merely to answer a question.

~~~powershell
$UninstallRoots = @(
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall'
)
foreach ($Root in $UninstallRoots) {
    if (Test-Path -LiteralPath $Root) {
        Get-ItemProperty -Path ($Root + '\*') |
            Where-Object DisplayName |
            Select-Object DisplayName,DisplayVersion,Publisher,InstallDate,InstallLocation,PSPath
    }
}
~~~

HKCU is only the current user's hive; other user profiles and portable software need their own evidence. After [SF16](#sf16), query existing installer events:

~~~powershell
Get-WinEvent -FilterHashtable @{
    LogName='Application'; ProviderName='MsiInstaller'
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | Select-Object TimeCreated,Id,RecordId,Message | Format-List
~~~

For existing Defender evidence, if the module/channel is present:

~~~powershell
Get-MpThreatDetection | Format-List InitialDetectionTime,LastThreatStatusChangeTime,ThreatID,ActionSuccess,Resources
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Windows Defender/Operational'; Id=1116,1117
    StartTime=$From.UtcDateTime; EndTime=$To.UtcDateTime
} -ErrorAction Continue | ForEach-Object { Convert-ForensicEvent $_ } | Format-List *
~~~

🟩 **VERIFY:** An uninstall `InstallDate` can reflect updates/repairs and may have no time-of-day. A Defender detection name/resource is not necessarily the original filename or proof of execution. `ActionSuccess` describes a response outcome; preserve the recorded path/time before hardening changes it. Missing Defender evidence can reflect a different approved antivirus. [Software inventory and Win32_Product effects](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-software-installations) · [Defender event IDs](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus).

✍️ **RECORD ANSWER:** Use the exact requested product, version, publisher, resource path, threat name or observed event time, distinguishing installation evidence from current file metadata.

<a id="sf38"></a>
### SF38 — Inspect supplied disk images, deleted files, MFT/USN, Prefetch or offline hives

🟦 **CHECK:** This is an optional branch for a **provided evidence image/artifact** or an explicit recovery question. Do not run recovery/carving against the active competition disk as routine hardening, write recovered files back to the source, or claim a current filesystem search proves a deleted file never existed.

🟨 **INVESTIGATE — supplied disk image, approved Autopsy:**

1. Create a new case with its output on a separate permitted analysis destination.
2. **Add Data Source → Disk Image or VM File** → select the supplied working copy; select the correct timezone if the wizard requests it.
3. Choose only the relevant ingest modules for the question/time budget; do not automatically start every large scanner.
4. Browse the data source and **Views/File Views → Deleted Files** or use the file/keyword search for the actual clue.
5. Select a candidate → inspect **File Metadata / Hex / Text** and the original path. If recovery is needed, right-click → **Extract File(s)** → a separate case output folder. Hash the extracted bytes and inspect as data.

For an already supplied `$MFT`, `$J`/USN or related NTFS artifact, an approved compatible **MFTECmd** build can create labeled results:

~~~powershell
$ArtifactFile = Read-Host 'Full path to the supplied NTFS artifact working copy'
$ArtifactOutput = Join-Path $CaseDir 'ntfs-results'
New-Item -ItemType Directory -Path $ArtifactOutput -ErrorAction Stop | Out-Null
MFTECmd.exe -f $ArtifactFile --csv $ArtifactOutput
if ($LASTEXITCODE -ne 0) { throw 'Artifact parser failed; preserve the error and input.' }
Get-ChildItem -LiteralPath $ArtifactOutput -File | Select-Object FullName,Length
~~~

Inspect CSV headers and the matching record in a plain editor or `Import-Csv`; do not execute untrusted formula-like filenames in a spreadsheet. Supply a matching MFT with the tool's documented `-m` option when a USN artifact needs parent-path resolution. Use the installed tool's `--help`; current and older releases have different runtime requirements.

| Artifact clue | Concrete inspection path and limit |
|---|---|
| Recycle Bin original path/deletion time | Autopsy's parsed Recycle Bin results or an approved parser for the supplied `$I`/`$R` pair. `$I` metadata and `$R` content are different files; do not restore them into the live source. |
| Prefetch execution time/count | Open the supplied `.pf` copy with an approved Prefetch parser; with compatible PECmd, `PECmd.exe -f 'C:\path\copy.pf' --csv 'C:\path\new-output'`. Read the reported executable, run count and run-time slots. Prefetch can be disabled/absent, especially on servers. |
| Offline `NTUSER.DAT`, `SOFTWARE`, `SYSTEM`, `Amcache.hve` | In approved Registry Explorer: **File → Load Hive** → working copy; retain associated transaction logs. If recovery/replay is offered, keep it on copies and record it. Browse the exact key/value from the clue. |
| Offline SYSTEM service configuration | Read the hive's `Select\Current` value, then the matching `ControlSet00N\Services`; do not assume a live `CurrentControlSet` alias exists in an offline hive. |
| MFT timestamps / deleted status | Compare labeled `$STANDARD_INFORMATION`/`$FILE_NAME` fields, allocation status, parent record/path and source image. Differences are leads, not automatic proof of timestamp manipulation. |
| USN changes | Read reason flags, filename/parent references and timestamp. A journal event does not retain the complete file content or identify a human by itself. |

🟩 **VERIFY:** Identify the source image, partition/record and artifact version. Deleted entries can remain after content is overwritten; carving can lose original names/paths/timestamps. A parser result is only as complete as the supplied data and supported format. Do not import `.reg` files or mount/replay a suspect database into the live system. [Autopsy user guide](https://sleuthkit.org/autopsy/docs/user-docs/4.23.0/index.html) · [MFTECmd](https://github.com/EricZimmerman/MFTECmd) · [PECmd](https://github.com/EricZimmerman/PECmd) · [Registry Explorer](https://github.com/EricZimmerman/RegistryExplorer).

✍️ **RECORD ANSWER:** Use the original artifact's path/time/value, not the filename your extraction tool invented. Record recovery limitations when only metadata or a partial file survives.

<a id="sf39"></a>
### SF39 — Analyze a supplied Windows memory dump with approved Volatility

🟦 **CHECK:** A RAM dump represents its capture time, which may differ from the live server. Use this branch only for a supplied memory artifact and an already approved compatible Volatility 3/Python setup. A crash dump may not contain all physical memory.

🟨 **INVESTIGATE:** Record the dump hash using [SF07](#sf07). With the approved tool's actual path:

~~~powershell
$VolatilityScript = Read-Host 'Full path to the approved Volatility 3 vol.py'
$MemoryFile = Read-Host 'Full path to the supplied memory-dump working copy'
python.exe $VolatilityScript --offline -f $MemoryFile windows.info
python.exe $VolatilityScript --offline -f $MemoryFile windows.pslist
python.exe $VolatilityScript --offline -f $MemoryFile windows.pstree
python.exe $VolatilityScript --offline -f $MemoryFile windows.cmdline
python.exe $VolatilityScript --offline -f $MemoryFile windows.netscan
~~~

Choose the relevant plugin rather than running every plugin. `windows.pslist` shows the process list; `windows.pstree` shows parent relationships; `windows.cmdline` reads available command lines; `windows.netscan` finds network objects. Check `python.exe $VolatilityScript --help` and the chosen plugin's `--help` for the installed release. The commands above prevent online symbol lookup; compatible symbols must already be available. If the exercise permits required Microsoft symbol retrieval, follow the approved setup rather than guessing a kernel profile.

🟩 **VERIFY:** “Unsatisfied requirement,” a symbol mismatch or unsupported dump is not “no malicious process.” Correlate PID/PPID, image, create/exit times and network objects; a scan can include remnants rather than an active connection at capture time. Do not use a process from the current VM as proof about an older dump. Volatility analyzes memory; these commands do not acquire a new dump or execute the recovered process. [Volatility Windows tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) · [CLI/offline mode](https://volatility3.readthedocs.io/en/latest/vol-cli.html) · [netscan](https://volatility3.readthedocs.io/en/latest/volatility3.plugins.windows.netscan.html).

✍️ **RECORD ANSWER:** Give the requested process name/path, parent, PID, address/port or command from the correct dump, retaining supporting offsets/rows in your notes where available.

## 10 · Verify and submit the answer

<a id="sf40"></a>
### SF40 — Check the exact answer, save it and diagnose a non-scoring response

🟦 **CHECK:** Re-read the original prompt. Is it asking for the source or destination, alias or target, actor or affected account, local path or share name, current setting or historical value, one result or several, UTC or local time?

🟨 **INVESTIGATE — finish each answer:**

1. Identify the one authoritative artifact/record and the specific field supporting your answer. Use a second relevant artifact when attribution or timestamps are uncertain.
2. Return to the **original** question file, not your evidence copy. Put the answer in its actual response field and prescribed order, preserving the rest of the document.
3. Save with **Ctrl+S**, close/reopen the same file and confirm the response remains. Check that the filename did not become `.txt.txt` and that you did not save into a different user's Desktop.
4. Refresh/reopen the Scoring Report after its normal update interval. Confirm the image's scoring/connection status before assuming an unchanged score is an incorrect answer.
5. If it does not score, check formatting and evidence scope before trying another value. Keep your original proof and change one suspected formatting issue at a time; do not brute-force answer guesses.

| Symptom | Specific next check |
|---|---|
| Value looks right but no credit | Actual answer field, spelling/case, separators/order, extra commentary, wrong file/path, saved extension, scoring status. |
| No events/results | Correct host/channel/file/date/timezone, pre-existing audit/retention, access error, archived evidence, output limit. |
| Command missing | Correct 64-bit PowerShell, installed role/module, approved management host; do not add an unneeded role. |
| Different user/group answers | Local versus domain SID, direct versus recursive/primary membership, current versus historical state. |
| Different times | Source timezone/epoch/unit, UTC conversion, event time versus filesystem copy time, clock skew, delayed AD attribute. |
| Different file hashes | Original versus copy, algorithm, text versus bytes, newline/encoding, ADS, file changing during collection. |
| Decoder output is nonsense | Correct input/key encoding, whole clue, byte order, operation order, cipher mode/IV/tag, binary output. |
| Evidence was already removed/changed | Preserved original/export, existing logs, supplied image/snapshot or artifact; record the gap rather than inventing the old value. |

🟩 **VERIFY:** Your answer matches the question's nouns and format, is saved in the correct file, and is supported by evidence. A score change is useful confirmation; it does not replace evidence or justify rewriting unrelated answers. Resume the appropriate hardening guide only after preserving evidence that remaining questions still need.

✍️ **RECORD ANSWER:** Keep this private worksheet outside the public repository:

| Question | Requested value/format | Source path or host/channel/record | Observed value and timezone | Corroboration / limitation | Saved / scoring result |
|---|---|---|---|---|---|
| Actual question ID | Exact requirement | Exact evidence source | Exact value | What verifies it or remains unknown | Status and time |

## Sources and scope

This guide uses representative practice question families and vendor/tool documentation. It does not reproduce competition answer keys, claim that every family occurs in CyberPatriot, or assign hidden point values. The current [CyberPatriot Rules Book](https://www.uscyberpatriot.org/rules-book/) and actual image instructions govern permitted resources and submission details.

The relevant primary reference is linked beside each procedure. Main source families are:

- **Microsoft Learn:** Windows PowerShell 5.1, Security event schemas, AD/Group Policy, DNS/DHCP/IIS/SMB, certificate stores and Sysinternals.
- **GCHQ CyberChef:** official operation catalog and offline tool for inspecting encodings/ciphers.
- **Wireshark:** official display-filter, stream, export and TShark documentation.
- **SQLite, Chromium and Mozilla:** database consistency and browser artifact schemas.
- **ExifTool, Audacity, steghide, Autopsy/The Sleuth Kit, Eric Zimmerman's tools and Volatility:** optional artifact-specific references when the supplied evidence requires them.

Continue with the [Windows Server starting guide](windows-server.md) or the complete hardening guide for your identified role: [Standalone](windows-server-standalone.md), [Domain Member](windows-server-member.md), [Domain Controller](windows-server-dc.md). Other images have separate [Debian](../Linux/Debian/forensics.md) and [Mint](../Linux/Mint/forensics.md) forensic guides.
