# 🔎 Forensics — question finder and guide chooser

**Choose one complete platform guide below.** Each explains how to preserve the clue, find evidence, interpret the result and record the requested answer. Keep the selected guide open; the investigation steps are contained there.

## 1 · Choose your image

| Image | Complete guide | Useful search terms |
|---|---|---|
| **Windows Server / Active Directory** | [Server forensic questions](../Server/forensics.md) | SID, domain user, GPO, event ID, RDP, DNS, DHCP, IIS, FTP, SMB, service, task, registry, ADS |
| **Debian** | [Debian forensic questions](../Linux/Debian/forensics.md) | UID, GID, ELF, file, journal, SSH, sudo, history, cron, systemd, apt, dpkg, PCAP |
| **Linux Mint** | [Mint forensic questions](../Linux/Mint/forensics.md) | Nemo, Caja, Thunar, Cinnamon, LMDE, hidden file, trash, Update Manager, autostart, browser history |
| Windows 10 / Windows 11 | [Windows workstation forensics](../Windows/forensics.md) | Base64, registry, event log, alternate stream, file signature, hash, port |
| Ubuntu | [Linux guide chooser and Debian-family reference](../Linux/forensics.md) | Confirm release, desktop, available tools and log locations before adapting a command |
| FreeBSD | [Native BSD quick reference](#freebsd-quick-reference) | stat, sha256, sockstat, procstat, pw, syslog |

The three complete Server, Debian and Mint guides use the same investigation stages:

- 🟦 **CHECK:** identify the exact question, artifact and answer format.
- 🟨 **INVESTIGATE:** follow the applicable GUI steps or copy/paste commands.
- 🟩 **VERIFY:** interpret the output, check its scope and corroborate the conclusion.
- ✍️ **RECORD ANSWER:** enter only the requested field/value and verify that it saved.

## 2 · Match the clue to an evidence source

This is a coverage map for practice and investigation, not a prediction of an image's questions or hidden point values. Start with the named file/account/service and expand only when that search is incomplete.

| If the question asks… | Investigate… | The answer usually needs this distinction |
|---|---|---|
| “Where is the file?” / “What is its real type?” | Directory search, hidden items, signatures and first bytes | Full path versus basename; file contents versus misleading extension |
| “What is the checksum?” | The named file and explicitly requested hash algorithm | File bytes versus text; digest versus filename; an added newline changes a text hash |
| “Decode this message” | Encoding/cipher clues, supplied key, layers and output type | Encoding versus encryption versus hashing; final plaintext versus an intermediate layer |
| “Who owns or can access it?” | Numeric owner/SID, groups, permissions, ACLs and effective scope | Owner versus creator/actor; local account versus domain account |
| “Who logged in, from where, and when?” | Authentication events, logs and the question's time window | Successful versus failed login; actor versus target; UTC versus local time |
| “What command or program ran?” | Process metadata, execution/audit logs and shell history | Typed command versus successful execution; live state versus a historical event |
| “What keeps starting this program?” | Services, scheduled tasks, cron, timers, startup entries and configuration | Exact trigger and command/arguments; displayed name versus internal service/task name |
| “What is listening or communicating?” | Sockets, PID/executable mapping and a supplied packet capture | Local listening port versus remote endpoint; connection state versus proof of activity |
| “What changed or was installed?” | Package/update logs, account/group events, GPO and service configuration | Current state versus historical change; missing logs versus proof nothing happened |
| “Which website, share, record or lease?” | IIS/FTP/web logs, SMB/Samba, DNS/DHCP and application configuration | Site/share/zone identity, actual path, client address and relevant timestamp |
| “What is hidden in this image/document/archive?” | Metadata, archive listings, strings, file signatures and a hinted steganography method | A suggestive string versus a confirmed payload; supplied password/key versus guessing |
| “What was deleted or existed in memory?” | Trash metadata, still-open deleted files, or a supplied disk/memory artifact | Recoverable evidence versus overwritten/absent data; live inspection versus a supplied forensic image |

NIST's [Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) organizes evidence around files, operating systems, network traffic and applications. The platform guides turn those broad sources into concrete question workflows and add decoding exercises. They are not a claim that every listed technique appears in CyberPatriot.

## 3 · First pass and answer submission

1. **Read every question before related hardening.** Record the exact requested item and format. The desktop file may be labeled “Forensics Questions,” “Scored Questions,” or something the image specifically instructs you to use.
2. **Capture evidence that can disappear first.** A running process, open connection or in-memory state may be lost if you stop a service, close an application or reboot. Follow the selected platform's collection steps before remediation.
3. **Record source and time.** Keep the original path/log name, time zone, relevant event or line number and the exact output supporting the proposed answer. Copies/exports belong in a private working folder specified in the platform guide.
4. **Use one relevant investigation card.** Search the guide by the question's nouns or use its index. Do not run every optional tool or scan the whole drive when the question identifies a particular file.
5. **Enter the answer in the existing question file's designated field.** If it supplies an `ANSWER:` marker, retain that marker and follow its example. Preserve the question text, filename, extension and requested capitalization/separators. Do not add explanatory paragraphs unless requested.
6. **Save with Ctrl+S and reopen the file.** Confirm the answer is in the intended field rather than an unsaved editor tab or a second file with a different extension. Then check the Scoring Report after its normal refresh.
7. **If it does not score, verify before retrying.** Check the exact artifact, algorithm, field, spelling, time zone and requested format. A delayed report or a missing log is not evidence for a guessed answer.

The active image's instructions are authoritative for its answer format. Use the [current Rules Book](https://www.uscyberpatriot.org/rules-book/) and round instructions to determine which tools/resources are allowed. CyberPatriot's [public starter modules](https://www.uscyberpatriot.org/archived-training-modules/) are archived training; that page directs registered coaches and mentors to their dashboards for the newest materials.

### Fit this into the four-hour image plan

Read and classify the questions at the beginning. Answer straightforward ones while the evidence is intact. If a question remains unclear after roughly **5–10 minutes**, record the exact blocker and come back after other independent work; preserve its evidence before making related changes. Forensics uses the same four-hour clock as hardening, and final submission checks must fit inside that time.

### Keep a private question worksheet

| Question / artifact | Requested answer format | Evidence source + time zone | Proposed answer | Saved / report result / blocker |
|---|---|---|---|---|
| ____ | ____ | ____ | ____ | ____ |

A read-only query is intended to inspect the target, but live reads can still create shell history/log entries or update access times. Copying/exporting writes new files. Follow the platform guide's limits; a live working copy is not a complete forensic acquisition. Inspect suspicious content as data and never run a decoded command or untrusted executable just to find its answer.

<a id="freebsd-quick-reference"></a>
## FreeBSD quick reference

Use the [FreeBSD handbook](../Misc/FreeBSD/freebsd.md) for the BSD image. GNU `stat`, Linux `/proc`, `ss`, `systemctl` and `sha256sum` are not interchangeable with native FreeBSD tools. Replace each example path, user and PID with the value from the actual question.

| Question type | Native read-only starting point |
|---|---|
| SHA-256 / SHA-1 / MD5 file hash | `sha256 '/path/to/file'` / `sha1 '/path/to/file'` / `md5 '/path/to/file'` |
| Owner, mode, size and timestamps | `stat -x '/path/to/file'` |
| Accounts and groups | `id username`, `pw usershow username`, `pw groupshow wheel` |
| Listening ports and process | `sockstat -4 -6 -l` |
| Process identity and binary | `ps -p 4242 -o pid,ppid,user,command`, `procstat -b 4242` |
| Logs and events | Read the configured `/var/log/` files; use `praudit` only when the exercise has supplied or enabled a suitable audit trail |
| Scheduled tasks and startup | `crontab -l`, `/etc/crontab`, `/etc/rc.conf` and relevant `/usr/local/etc/rc.d/` files |

Record the collection time and corroborate a current process/account with historical evidence when the question asks about the past. See the official [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/) and [FreeBSD manual pages](https://man.freebsd.org/) for the installed release's command options.

[Repository index](../README.md) · [Read the image README](reading-the-readme.md) · [Round plan](round-game-plan.md)
