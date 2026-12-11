# Linux Mint — complete forensic-question guide

**Read the question, follow its clue, find the evidence, and record only the requested answer.** This is a complete reference for a Mint image; you can stay on this page while investigating. It covers Ubuntu-based Mint and LMDE, with Cinnamon, MATE and Xfce differences identified below. The image README and the actual question decide what applies.

The question families here are representative investigation skills, **not a prediction of a round's questions, a points list, or a requirement to perform every check**. All worked messages and example values are invented practice data. Preserve question evidence before hardening changes that could remove it.

## Quick route within your four-hour image session

| When | Action | Move-on rule |
|---|---|---|
| First few minutes | [MF01: read every question and its answer format](#mf01), [MF02: identify Mint/time/tools](#mf02), [MF03: preserve relevant evidence](#mf03) | Know which accounts, files, processes and logs must survive other work. |
| First investigation pass | Use the question finder below; solve named-file, hash, account, simple decoding and visible-log questions first | Save and verify each answer before starting another. |
| Before a reset, removal, restart or cleanup | Capture any required volatile process/network evidence and the relevant original file/log data | A later restart or deletion may make the question impossible to answer. |
| After about 5–10 minutes without new evidence | Record the exact query, scope, result and missing information; work on another question or independent hardening task | Return with a specific next search, not random decoding or repeated guesses. |
| Final verification window | [MF41: reopen each answer file, verify format and scoring](#mf41) | Keep the hardening guide's final recovery reserve; do not begin a new disk/memory investigation now. |

## Question finder — Ctrl+F the wording from your prompt

| Clue or requested answer | Open this card |
|---|---|
| Where do I type the answer? No points after saving? | [MF01](#mf01), [MF41](#mf41) |
| Mint version, LMDE, desktop, timezone, command missing | [MF02](#mf02) |
| Preserve original, working copy, file changed | [MF03](#mf03) |
| Full path, parent directory, hidden file, MP3, extension, symlink | [MF04](#mf04) |
| First bytes, magic number, ELF class, real file type | [MF05](#mf05) |
| Text inside a binary, strings, unsafe C function, source code | [MF06](#mf06) |
| Created, modified, accessed, ctime, timeline | [MF07](#mf07) |
| UID, GID, orphaned owner, mode, ACL, SUID, capability | [MF08](#mf08) |
| MD5, SHA-1, SHA-256, RIPEMD160, checksum, hash of text | [MF09](#mf09) |
| Base64, layers, encoded message | [MF10](#mf10) |
| Hex, binary, octal, decimal ASCII, URL, HTML, Unicode, JWT | [MF11](#mf11) |
| ROT13, ROT47, Caesar, reverse, Atbash | [MF12](#mf12) |
| Affine coefficients, Vigenère keyword | [MF13](#mf13) |
| XOR, supplied pad, key bytes | [MF14](#mf14) |
| Morse, A1Z26, Bacon, Polybius, Rail Fence, Pigpen, keyboard cipher | [MF15](#mf15) |
| ZIP, tar, 7z, gzip, password-protected archive | [MF16](#mf16) |
| GPG, PGP, AES, OpenSSL, encrypted file | [MF17](#mf17) |
| EXIF, GPS, author, PDF/Office metadata, comment | [MF18](#mf18) |
| QR code, hidden image message, audio spectrogram, steganography | [MF19](#mf19) |
| User, group, duplicate UID, UID 0, account removed | [MF20](#mf20) |
| sudo permission, authorized SSH key, fingerprint | [MF21](#mf21) |
| Successful/failed SSH login, source IP, login method | [MF22](#mf22) |
| Journal, old boot, service event, exact UTC time | [MF23](#mf23) |
| Bash history, command run, audit event, who executed it | [MF24](#mf24) |
| Cron, crontab owner, scheduled command, at job | [MF25](#mf25) |
| systemd service, timer, ExecStart, unit file, drop-in | [MF26](#mf26) |
| Startup Applications, .desktop, Cinnamon extension, shell startup | [MF27](#mf27) |
| PID, PPID, process owner, executable, listening port, connection | [MF28](#mf28) |
| IP, gateway, DNS, hosts redirect, proxy, NetworkManager | [MF29](#mf29) |
| Installed/removed package, package owner, update time, Mint Update Manager | [MF30](#mf30) |
| Flatpak, app ID, remote origin, Snap, Software Manager | [MF31](#mf31) |
| Browser history, downloaded URL/file, Firefox/Chromium SQLite | [MF32](#mf32) |
| Trash, original deleted path, deletion date, recent files | [MF33](#mf33) |
| Apache/nginx, requested URL, web root, FTP or service logs | [MF34](#mf34) |
| Samba/NFS share, export, mount, share path | [MF35](#mf35) |
| PCAP, Wireshark, DNS query, HTTP request, TCP stream, transferred file | [MF36](#mf36) |
| Certificate, issuer, serial, SHA-256 fingerprint, public key | [MF37](#mf37) |
| Supplied disk image, partition offset, inode | [MF38](#mf38) |
| Deleted file, open file descriptor, recovery | [MF39](#mf39) |
| Supplied memory dump, Volatility, process in RAM | [MF40](#mf40) |

## Copy/paste rules and symbols

- **🟦 CHECK** identifies the question and relevant artifact. **🟨 INVESTIGATE** gives the clicks/commands. **🟩 VERIFY** explains how to interpret and corroborate results. **✍️ RECORD ANSWER** tells you which field to submit.
- Open Terminal with **Ctrl+Alt+T** or the application menu; paste with **Ctrl+Shift+V**. Use one block at a time. `sudo` is only for authorized protected evidence; its password prompt displays no characters.
- Replace uppercase placeholders such as `EXACT_USER`, `EXACT_UNIT.service`, and `/absolute/path/from/the/question`. Keep quotes around paths. A `read -r -p` line asks you for the real value; enter it without surrounding quotes. Never type `<` or `>` around a replacement.
- These are **investigation commands**. Do not run `chmod`, `chown`, password resets, package removal, service restarts, cleanup, or log/history clearing to obtain an answer. Do not execute a suspicious file, a decoded command, a `.desktop` launcher or recovered code.
- Live reading can generate shell/sudo logs and update access times. Opening an application can write its own history or cache. Record your collection time/actions; this workflow does not create an untouched forensic disk image.
- Keep evidence and answers private. Use only resources allowed for the exercise. An approved offline [CyberChef](https://github.com/gchq/CyberChef) is useful for decoding; its recipe URLs can contain input, so do not share URLs containing evidence. Do not upload image files, private keys or account data to public analysis services.
- An error, missing tool, missing log, or permission denial is **incomplete evidence**, not a negative finding. Check the tool table before considering a permitted installation. A new installation changes package logs and disk contents; do it only when the question requires that tool and the rules permit it.

## 1 · Read the questions and preserve their evidence

<a id="mf01"></a>
### MF01 — Read, answer and save the actual question file

🟦 **CHECK:** Open every desktop file named **Scored Questions**, **Forensics Questions**, or similar. Read the entire text: named artifact, time range, exact question, answer marker and formatting example. Some questions ask for a directory rather than a file, or a numeric UID rather than a username. Follow the file's actual instructions; `ANSWER:` is a common marker, not a universal assumption. Use the image's actual question files and the current [CyberPatriot rules](https://www.uscyberpatriot.org/rules-book/) for resource permissions; exact file names and submission formats can vary.

🟨 **INVESTIGATE:** Right-click the question → **Open With → Text Editor** (often Xed, Pluma or Mousepad). Keep its exact filename and location. Make a private note for each question:

| Question | Artifact / clue | Requested field and format | Evidence location / command / time | Candidate answer | Saved / verified / blocked |
|---|---|---|---|---|---|
| Q___ | ___ | ___ | ___ | ___ | ___ |

Find the evidence using the matching card. Insert only the requested value at the specified marker or answer line. Preserve the prompt and any required surrounding syntax. Press **Ctrl+S**. In terminal, `nano '/absolute/path/to/question.txt'` is an alternative: **Ctrl+W** searches, **Ctrl+O → Enter** saves, **Ctrl+X** exits. Do not create a second file with `.txt.txt` or save a copy elsewhere as the submission.

🟩 **VERIFY:** Reopen the original question file and confirm the answer persisted. Check the Scoring Report after its normal refresh. An unchanged score can mean a format error, wrong artifact, wrong value, or delayed refresh; it does not tell you which. Do not edit competition software or repeatedly change guesses to force a score.

✍️ **RECORD ANSWER:** Match spelling, case, punctuation, separators, units and timezone exactly as requested. Keep your reasoning in private notes unless the question asks for it. Before another teammate removes a named user/file/service, tell them which evidence must be preserved.

<a id="mf02"></a>
### MF02 — Identify this Mint edition, desktop, time and available tools

🟦 **CHECK:** Determine the actual environment before choosing GUI paths or assuming a log exists. Linux Mint has Cinnamon, MATE and Xfce editions; **LMDE uses a Debian package base**. Mint's [edition guide](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html) and [LMDE description](https://linuxmint.com/download_lmde.php) explain the distinction.

🟨 **INVESTIGATE:**

~~~bash
cat /etc/os-release
cat /etc/linuxmint/info
printf 'Desktop: %s\n' "$XDG_CURRENT_DESKTOP"
date -Is
date -u -Is
timedatectl
id
command -v xdg-user-dir file od strings python3 journalctl sqlite3 tshark exiftool
~~~

If `/etc/linuxmint/info` or a command is absent, retain the working `/etc/os-release` output and use the available alternative. Read the edition's description and base identifiers; do not decide from a single filename such as `/etc/debian_version`, which also exists on Ubuntu-derived systems.

| Detected desktop | Typical file manager | Plain-text editor / investigation approach |
|---|---|---|
| Cinnamon | Nemo | Xed; **Home → Ctrl+L** enters a full path; **Ctrl+H** shows hidden files in a file-manager window |
| MATE | Caja | Pluma; **Home → Ctrl+L / Ctrl+H**, or the terminal methods below |
| Xfce | Thunar | Mousepad; **Go → Open Location / View → Show Hidden Files**, or the terminal methods below |
| LMDE | Check the actual desktop | Use the same investigation cards, but read installed package versions and available logs rather than assuming an Ubuntu base |

Do not run a whole file manager as root. Use a specific `sudo` read when required. A desktop icon view may hide items differently from a normal file-manager window; the terminal `find` inventory is the fallback.

🟩 **VERIFY:** Record the release, desktop, username, local UTC offset and collection time. The **image's timezone**, not the laptop's or this guide's date, controls local log interpretation. Missing `sqlite3` does not prevent Python's SQLite method if its module is available.

✍️ **RECORD ANSWER:** For an OS/version question, submit the exact field requested: distribution release from `PRETTY_NAME`/`VERSION_ID`, kernel from `uname -r`, or desktop from its detected identity. They are different values.

<a id="mf03"></a>
### MF03 — Preserve a named file and make a private working copy

🟦 **CHECK:** Identify the original path before reading or modifying its contents. If the clue is a running process, connection or deleted open file, capture [MF28](#mf28)/[MF39](#mf39) first. For a changing browser database, use [MF32](#mf32), not a plain live-file copy. If browser collection or recovery is your first task, use this card's **private-folder setup** below without performing the regular-file copy.

🟨 **INVESTIGATE — record the original first:**

~~~bash
read -r -p 'Original absolute file path: ' evidence_file
stat -- "$evidence_file"
if [ -L "$evidence_file" ]; then
    readlink -- "$evidence_file"
    realpath -- "$evidence_file"
    printf 'This is a symlink. Record link and target; do not treat a copied link as a content copy.\n'
elif [ -f "$evidence_file" ]; then
    sha256sum -- "$evidence_file"
else
    printf 'Not a readable regular-file path; inspect the error/type before proceeding.\n'
fi
~~~

For a symlink, record its metadata and link text, then set `evidence_file` to the actual intended **regular target path** and repeat the metadata/hash block before copying that target. A copied symlink would still point at the source target. If the protected file is unreadable, repeat the specific metadata/hash read with authorized `sudo`; do not loosen its permissions.

**Private-folder setup — run once in the terminal you will use for this investigation. It also works when there is no regular file to copy yet:**

~~~bash
umask 077
if evidence_dir=$(mktemp -d "$HOME/CP-Forensics.XXXXXX"); then
    printf 'Save this private working directory: %s\n' "$evidence_dir"
    ls -ld -- "$evidence_dir"
else
    unset evidence_dir
    printf 'Private-directory creation failed; stop before any output-writing task.\n'
fi
~~~

**Regular-file copy — requires that saved folder, creates a new subdirectory, and checks both hashes. It deliberately refuses symlinks/devices/directories:**

~~~bash
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && [ -n "${evidence_file:-}" ] && [ -f "$evidence_file" ] && [ ! -L "$evidence_file" ] && copy_dir=$(mktemp -d "$evidence_dir/file.XXXXXX"); then
    evidence_copy="$copy_dir/evidence.copy"
    if cp -a -- "$evidence_file" "$evidence_copy"; then
        printf 'Private working directory: %s\nCopied file: %s\n' "$evidence_dir" "$evidence_copy"
        ls -ld -- "$evidence_dir"
        sha256sum -- "$evidence_file" "$evidence_copy"
    else
        printf 'Copy failed; preserve the error and do not use a partial copy.\n'
    fi
else
    printf 'Need the actual regular-file path and a successful private-directory creation; nothing was copied.\n'
fi
~~~

**Protected-file alternative — use this instead of the previous copy block** if the source or a parent directory requires authorized elevated access. First record its metadata with `sudo stat -- "$evidence_file"` and its original hash with `sudo sha256sum -- "$evidence_file"`. The type checks also need authorized access:

~~~bash
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && [ -n "${evidence_file:-}" ] && sudo test -f "$evidence_file" && ! sudo test -L "$evidence_file" && copy_dir=$(mktemp -d "$evidence_dir/file.XXXXXX"); then
    evidence_copy="$copy_dir/evidence.copy"
    if sudo cp -a -- "$evidence_file" "$evidence_copy"; then
        printf 'Copied protected file: %s\n' "$evidence_copy"
        sudo sha256sum -- "$evidence_file" "$evidence_copy"
    else
        printf 'Copy failed; preserve the error and do not use a partial copy.\n'
    fi
else
    printf 'Need authorized access to a regular non-symlink source and the saved private folder; nothing was copied.\n'
fi
~~~

The protected copy can retain an owner/mode requiring `sudo` to read. Keep the directory path in your notes and same terminal; after reopening a shell, set `evidence_dir` to the existing saved path rather than guessing. If any setup fails, do not run the later output-writing commands until the saved private folder exists.

🟩 **VERIFY:** The destination directory should be private (`drwx------`), and the original/copy regular-file SHA-256 values should agree at collection. If the original is changing, record both times and use the artifact-specific collection method. A copy's creation/ctime may differ; use **original** metadata for original-time questions. Do not claim a normal copy preserves every attribute or deleted data.

✍️ **RECORD ANSWER:** This card preserves evidence; the working directory and collection hash are not automatically the answer. Keep `original path | collection time/offset | metadata | hash | copy path | actions` privately.

## 2 · Files, hidden content, ownership and hashes

<a id="mf04"></a>
### MF04 — Find the file, hidden item, symlink or containing directory

🟦 **CHECK:** Extract the exact filename, fragment, extension, user folder or content clue. Filename extensions can be false. Search the named folder first; `locate` may use an outdated index.

🟨 **INVESTIGATE:** Open **Home** in Nemo/Caja/Thunar, use **Ctrl+L** for the named directory and show hidden files. For a reproducible live search:

~~~bash
read -r -p 'Starting absolute directory, e.g. /home: ' search_root
read -r -p 'Filename pattern, e.g. *clue* or *.mp3: ' name_glob
sudo find "$search_root" -xdev -type f -iname "$name_glob" -print
~~~

For symlinks instead, repeat with `-type l`. For multiple likely media extensions:

~~~bash
sudo find /home -xdev -type f \( -iname '*.mp3' -o -iname '*.wav' -o -iname '*.mp4' -o -iname '*.mkv' \) -print
~~~

If the clue is absent, inspect `findmnt`, then search a relevant `/srv`, `/opt`, `/tmp`, `/var/tmp`, `/dev/shm`, or separate home/data mount. `-xdev` intentionally stays on one filesystem; a search from `/` with it will miss a separately mounted `/home`. Permission errors mean incomplete coverage. Do not update an index, delete files, or assume an empty narrow search covered the machine.

For the chosen match:

~~~bash
read -r -p 'Exact matched absolute file path: ' evidence_file
stat -- "$evidence_file"
dirname -- "$evidence_file"
readlink -- "$evidence_file"
realpath -- "$evidence_file"
~~~

🟩 **VERIFY:** Open only the appropriate safe view of the matched artifact and confirm its content/type fits the clue. `realpath` resolves links; it may differ from the originally named path. A hidden item can be a dotfile or a file-manager-hidden item; do not infer absence from the desktop alone. [GNU find manual](https://manpages.debian.org/bookworm/findutils/find.1.en.html) · [Nemo hidden-file behavior](https://github.com/linuxmint/nemo/blob/master/libnemo-private/org.nemo.gschema.xml).

✍️ **RECORD ANSWER:** If asked for the containing directory, submit `dirname`'s directory. If asked for the full path, include the filename. If asked for the symlink target, submit its target rather than silently substituting it for the link path. Preserve exact letter case.

<a id="mf05"></a>
### MF05 — Identify real file type, magic bytes and ELF class

🟦 **CHECK:** Does the prompt ask for a file type, executable architecture, or **exact first N bytes**? These require different outputs.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Absolute file path: ' evidence_file
file -- "$evidence_file"
od -An -tx1 -N16 -- "$evidence_file"
~~~

For exactly five bytes, use `od -An -tx1 -N5 -- "$evidence_file"`. For ELF details, if `readelf` is available, use `readelf -h -- "$evidence_file"`; this inspects the file and does not run it.

| Prefix | What it suggests; what to confirm |
|---|---|
| `7f 45 4c 46` | ELF; the next byte `01` means 32-bit class, `02` means 64-bit class. Read `Machine` separately for CPU architecture. |
| `50 4b 03 04` | ZIP-family container, possibly Office OOXML; list its members before declaring its document type |
| `25 50 44 46` | PDF (`%PDF`); inspect as a document container, not an executable |
| `89 50 4e 47 0d 0a 1a 0a` | PNG |
| `ff d8 ff` | JPEG-family beginning |
| `1f 8b` | gzip stream |
| `4d 5a` | DOS-style header used by PE executables; this prefix alone is not a full PE validation |

🟩 **VERIFY:** Check the actual bytes against `file` and, for ELF, the header parser. Names/extensions and `file` guesses are evidence to corroborate, not proof of safety. Do not launch the file. The ELF header definition is documented in [elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html).

✍️ **RECORD ANSWER:** For a byte question, transcribe the requested number of two-digit hex bytes in the requested spacing/case. For architecture, return the header's actual requested class or machine, not the host OS architecture.

<a id="mf06"></a>
### MF06 — Read hidden text, strings or an unsafe source-code call

🟦 **CHECK:** Determine whether the clue is ordinary text, binary text, an encoded payload or source code. A keyword match identifies a candidate; it does not prove what ran.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Absolute file path: ' evidence_file
file -- "$evidence_file"
sed -n '1,120l' -- "$evidence_file"
~~~

For a binary, use the installed GNU `strings` rather than dumping arbitrary bytes to Terminal:

~~~bash
strings -a -n 5 -- "$evidence_file" | less
strings -a -e l -n 5 -- "$evidence_file" | less
~~~

The second command searches UTF-16 little-endian strings. In `less`, `/word` searches, **n** advances, **q** exits. For ordinary text/source, show numbered lines with `nl -ba -- "$evidence_file" | less`. To locate potentially relevant C calls:

~~~bash
grep -nE '(^|[^[:alnum:]_])(gets|strcpy|strcat|sprintf|scanf|system|tmpnam|mktemp)[[:space:]]*\(' -- "$evidence_file"
~~~

Read surrounding code, the destination buffer, input bounds and format string. A comment mentioning `strcpy`, a bounded call, and an actual overflow are not equivalent. For script clues, read commands and literal paths; never `source` the file or pipe it into a shell. [`strings` options](https://manpages.debian.org/bookworm/binutils/strings.1.en.html).

🟩 **VERIFY:** Locate the exact string in its artifact and record its line/offset/context. `sed ... l` reveals tabs, carriage returns and trailing whitespace; its printed escapes are a display representation. `strings` can find coincidental bytes and miss compressed/encrypted text. For a vulnerable-call question, explain privately which argument/limit makes that specific call relevant.

✍️ **RECORD ANSWER:** Return the function name, exact string, line number, URL or path actually requested. Do not include terminal line-number prefixes or escaped display syntax unless requested.

<a id="mf07"></a>
### MF07 — Interpret file times and build a small timeline

🟦 **CHECK:** Identify whether the question asks for creation, modification, access, metadata change, deletion, or an event's time. Record the required timezone and precision before converting anything.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Absolute file path: ' evidence_file
stat --printf='Path=%n\nSize=%s\nUID=%u GID=%g\nAccess=%x\nModify=%y\nChange=%z\nBirth=%w\n' -- "$evidence_file"
TZ=UTC stat --printf='ModifyUTC=%y\nChangeUTC=%z\nBirthUTC=%w\n' -- "$evidence_file"
~~~

| Field | Correct interpretation |
|---|---|
| Modify / mtime | File content modification time |
| Change / ctime | Inode status/metadata change; **not creation time** |
| Access / atime | Recorded access time; mount policy/caching and your reads can affect it |
| Birth / btime | Filesystem-reported birth time when available; `-` means unavailable |
| Copy's time | Evidence about the copied object; not automatically the original's history |

To narrow a named directory to a date range, supply actual dates and leave the originals untouched:

~~~bash
read -r -p 'Directory to search: ' search_root
read -r -p 'Start time with zone, e.g. 2026-01-01 00:00:00 UTC: ' start_time
read -r -p 'End time with zone: ' end_time
sudo env TZ=UTC find "$search_root" -xdev -type f -newermt "$start_time" ! -newermt "$end_time" -printf '%TY-%Tm-%Td %TH:%TM:%TS UTC %p\n'
~~~

🟩 **VERIFY:** This `find` block prints UTC and selects modification times **strictly after the start and at or before the end**. Retain boundary records if the prompt uses different inclusive/exclusive limits. It does not prove creation. Correlate with authentication/package/application logs or Trash metadata. File times can be copied or manipulated. [`stat` fields](https://manpages.debian.org/bookworm/coreutils/stat.1.en.html).

✍️ **RECORD ANSWER:** Return the specified time field with the requested zone and format. If birth is unavailable, do not substitute ctime and call it creation. Preserve fractional precision and original offset in notes even if the answer requests whole seconds.

<a id="mf08"></a>
### MF08 — Numeric owner, orphan UID, permissions, ACL, SUID and capabilities

🟦 **CHECK:** Separate username, numeric UID/GID, permission mode, ACL entry and capability. File ownership identifies the current owning identity; it does not prove who created or changed the file.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Absolute file path: ' evidence_file
stat -c 'Path=%n UID=%u GID=%g Owner=%U Group=%G Mode=%a Symbolic=%A' -- "$evidence_file"
ls -ldn -- "$evidence_file"
namei -l -- "$evidence_file"
~~~

For a specified numeric UID:

~~~bash
read -r -p 'Numeric UID from the question: ' target_uid
getent passwd "$target_uid"
sudo find /home -xdev -uid "$target_uid" -ls
~~~

An unmatched UID in the account lookup can still own files. For orphaned owners use `sudo find /home -xdev -nouser -ls`, expanding only to relevant mounts as in MF04. If installed, inspect additional access:

~~~bash
getfacl -p -- "$evidence_file"
getcap -n -- "$evidence_file"
~~~

For SUID/SGID clues, a targeted search is `sudo find /usr /opt -xdev -type f \( -perm -4000 -o -perm -2000 \) -print`. The leading `4` in mode `4755` represents SUID; group/other write permission is a separate issue. ACL `mask` entries can limit effective named-user/group rights. [`getfacl`](https://manpages.debian.org/bookworm/acl/getfacl.1.en.html) · [`getcap`](https://manpages.debian.org/bookworm/libcap2-bin/getcap.8.en.html).

🟩 **VERIFY:** Match the exact numeric owner against `getent`, and record whether it resolved **now**. Missing identity-service access can also affect resolution. For a path access question, inspect parent directories as well as the file. Do not change ownership/mode/capabilities to make a result look normal.

✍️ **RECORD ANSWER:** Return the requested UID, name, full path, octal mode, exact capability or ACL entry. Include special permission bits when requested; `755` and `4755` differ.

<a id="mf09"></a>
### MF09 — Hash a file or exact text with the requested algorithm

🟦 **CHECK:** Identify **file bytes versus a text string**, the algorithm, and whether line endings or decoding are part of the prompt. A digest's length does not uniquely identify the algorithm. Hashes are not encrypted plaintext.

🟨 **INVESTIGATE:** Choose the requested command on the original or a verified unchanged copy:

~~~bash
read -r -p 'Absolute file path: ' evidence_file
sha256sum -- "$evidence_file"
~~~

| Requested algorithm | Command |
|---|---|
| MD5 | `md5sum -- "$evidence_file"` |
| SHA-1 | `sha1sum -- "$evidence_file"` |
| SHA-256 | `sha256sum -- "$evidence_file"` |
| SHA-512 | `sha512sum -- "$evidence_file"` |
| RIPEMD160 | `openssl dgst -ripemd160 "$evidence_file"` when available in the installed provider |

For **synthetic practice text** `Hello`, these hash different inputs:

~~~bash
printf '%s' 'Hello' | sha256sum
printf '%s\n' 'Hello' | sha256sum
~~~

Use `printf '%s'` for text without a newline. Use file hashing when the prompt names a file; do not copy text through an editor and silently change its bytes. If an algorithm is unavailable, check `openssl list -digest-algorithms`; do not replace it with another algorithm.

🟩 **VERIFY:** SHA-256 has 64 hex digits, SHA-512 128, MD5 32, and SHA-1/RIPEMD160 40. Recalculate against the same bytes; investigate any change. A known-hash lookup or malware label is not a substitute for computing the requested digest. [Coreutils hash tools](https://manpages.debian.org/bookworm/coreutils/sha256sum.1.en.html) · [OpenSSL dgst](https://docs.openssl.org/3.0/man1/openssl-dgst/).

✍️ **RECORD ANSWER:** Usually submit only the digest, without filename, `SHA256(...) =`, quotes or spaces; follow the actual question's format and case.

## 3 · Encodings, ciphers, archives and hidden messages

<a id="mf10"></a>
### MF10 — Base64 and layered decoding

🟦 **CHECK:** Base64-like alphabet (`A–Z`, `a–z`, digits, `+`, `/`, sometimes `=`) is a clue, not proof. Look for a named order of operations. Decoded data can be a binary or command; it must remain data.

🟨 **INVESTIGATE — easiest permitted GUI:** In an approved local/offline CyberChef, put the exact text in **Input**, add **From Base64** to **Recipe**, inspect **Output**, then add the next operation only when the clue supports it. Use **Strict mode** and review non-alphabet handling instead of silently discarding evidence. For a text file, a terminal alternative is:

~~~bash
read -r -p 'Absolute path to Base64 text file: ' encoded_file
base64 --decode -- "$encoded_file" | od -An -tx1 -N64
~~~

The hex view prevents an unknown decoded payload from controlling terminal display. For a confirmed short text puzzle, save output to a new private working file (MF03):

~~~bash
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && decoded_file=$(mktemp "$evidence_dir/base64.XXXXXX"); then
    if base64 --decode -- "$encoded_file" > "$decoded_file"; then
        file -- "$decoded_file"
        sed -n '1,80l' -- "$decoded_file"
        printf 'Decoded working copy: %s\n' "$decoded_file"
    else
        printf 'Decode failed; the output may be partial and is not verified.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no decoding output was written.\n'
fi
~~~

If decoding fails, the file may contain partial output; do not treat it as a complete decode. Inspect padding, Base64URL (`-`, `_`), copied quotes and the exact input. Do not use `--ignore-garbage` to make unknown corruption disappear.

🟩 **VERIFY:** Keep each intermediate layer and its operation order. **Synthetic example:** `SGVsbG8=` decodes to `Hello`; another question may require additional ROT13, decompression or XOR after decoding. Match the resulting file header/text to the clue. [CyberChef project](https://github.com/gchq/CyberChef) · [From Base64 options](https://github.com/gchq/CyberChef/blob/master/src/core/operations/FromBase64.mjs).

✍️ **RECORD ANSWER:** Submit the final requested layer, not the intermediate Base64 text or an automatically guessed recipe. Preserve exact case and whitespace; do not run any decoded shell command.

<a id="mf11"></a>
### MF11 — Hex, binary, character codes, URL/HTML/Unicode and JWT

🟦 **CHECK:** Decide what the numbers represent. `48 69` as **hex bytes** gives `Hi`; `72 105` as **decimal character codes** also gives `Hi`. A1Z26 uses 1–26 and is different. This table uses invented examples.

🟨 **INVESTIGATE:** In approved CyberChef select **From Hex**, **From Binary**, **From Decimal**, **URL Decode**, or **HTML Entity Decode** as indicated. For local Python 3 examples:

~~~bash
python3 - <<'PY'
import html, json, urllib.parse
print(bytes.fromhex('48 69').decode('utf-8'))
print(''.join(chr(int(x, 2)) for x in '01001000 01101001'.split()))
print(''.join(chr(int(x, 10)) for x in '72 105'.split()))
print(''.join(chr(int(x, 8)) for x in '110 151'.split()))
print(urllib.parse.unquote('Hello%20World'))
print(html.unescape('Hello&#32;World'))
print(json.loads(r'"\u0048\u0069"'))
PY
~~~

Replace only the quoted practice data with the prompt's data while retaining its representation. `urllib.parse.unquote` preserves a literal plus sign; use `unquote_plus` only for form-style data in which `+` means a space. `json.loads` is for a valid JSON string, not arbitrary text or code; never use `eval`.

A JWT-shaped value has dot-separated parts. Decode only its header/payload as **Base64URL**, not ordinary Base64:

~~~bash
read -r -p 'JWT-shaped practice token from the question: ' supplied_token
python3 - "$supplied_token" <<'PY'
import base64, json, sys
parts = sys.argv[1].split('.')
if len(parts) != 3:
    raise SystemExit('Expected three JWT-shaped parts; inspect the actual format.')
for name, part in zip(('header', 'payload'), parts[:2]):
    raw = base64.urlsafe_b64decode(part + '=' * (-len(part) % 4))
    print(name, json.dumps(json.loads(raw), ensure_ascii=True))
PY
~~~

🟩 **VERIFY:** Check byte base, grouping, character encoding, percent-decoding layer count and escape handling. JWT decoding **does not verify its signature, authenticity or claim truth**. A decoded time claim must be interpreted according to its format. [Python decoding modules](https://docs.python.org/3/library/base64.html) · [URL parsing](https://docs.python.org/3/library/urllib.parse.html) · [JSON](https://docs.python.org/3/library/json.html).

✍️ **RECORD ANSWER:** Return the exact decoded text/claim requested. Do not include JSON quotes or a field label unless asked. A request for raw bytes should be answered as bytes, not forced into readable UTF-8.

<a id="mf12"></a>
### MF12 — ROT13, Caesar shifts, reverse text, Atbash and ROT47

🟦 **CHECK:** Find a shift value, direction, alphabet, or clue such as “backwards.” Character reversal and reversing the order of words differ. ROT13 changes letters; ROT47 changes printable ASCII characters.

🟨 **INVESTIGATE:** **Synthetic practice examples:**

~~~bash
printf '%s' 'Uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
printf '%s' 'olleH' | rev
~~~

Both return `Hello`. For Atbash, use this explicit alphabet mapping (the invented input `Svool` returns `Hello`):

~~~bash
read -r -p 'Cipher text: ' cipher_text
python3 - "$cipher_text" <<'PY'
import string, sys
source = string.ascii_uppercase + string.ascii_lowercase
target = string.ascii_uppercase[::-1] + string.ascii_lowercase[::-1]
print(sys.argv[1].translate(str.maketrans(source, target)))
PY
~~~

For a named Caesar shift, subtract the encryption shift to decrypt; if no shift is supplied, a small 26-shift candidate table is a clue-driven comparison:

~~~bash
read -r -p 'Caesar cipher text: ' cipher_text
python3 - "$cipher_text" <<'PY'
import sys
text = sys.argv[1]
for shift in range(26):
    result = []
    for c in text:
        base = 65 if 'A' <= c <= 'Z' else 97 if 'a' <= c <= 'z' else None
        result.append(chr(base + (ord(c) - base - shift) % 26) if base is not None else c)
    print(f'shift={shift}:', ''.join(result))
PY
~~~

For ROT47 in CyberChef, add **ROT47**; characters outside ASCII 33–126 remain outside its alphabet. For a layered clue, apply one named operation at a time and preserve intermediate results.

🟩 **VERIFY:** Readability is evidence, not proof: confirm the whole message and supplied clue, including preserved punctuation and capitalization. Reverse the chosen transformation to reproduce the original ciphertext when practical.

✍️ **RECORD ANSWER:** Return the complete requested plaintext, or the numeric shift if the question asks for the key. Do not submit the `shift=` label or assume the first readable fragment is the full answer.

<a id="mf13"></a>
### MF13 — Affine and Vigenère with supplied parameters

🟦 **CHECK:** Affine needs `a`, `b` and the alphabet convention; standard Vigenère needs a keyword and its handling of spaces/nonletters. The snippets below use A=0…Z=25, preserve case/nonletters, and apply the standard variants only.

🟨 **INVESTIGATE — affine:**

~~~bash
read -r -p 'Affine ciphertext: ' cipher_text
read -r -p 'Supplied integer a: ' affine_a
read -r -p 'Supplied integer b: ' affine_b
python3 - "$cipher_text" "$affine_a" "$affine_b" <<'PY'
import math, sys
text, a, b = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
if math.gcd(a, 26) != 1:
    raise SystemExit('a has no inverse modulo 26; check the supplied parameters/variant.')
inverse = pow(a, -1, 26)
result = []
for c in text:
    base = 65 if 'A' <= c <= 'Z' else 97 if 'a' <= c <= 'z' else None
    result.append(chr(base + inverse * (ord(c) - base - b) % 26) if base is not None else c)
print(''.join(result))
PY
~~~

For standard repeated-key Vigenère:

~~~bash
read -r -p 'Vigenere ciphertext: ' cipher_text
read -r -p 'Supplied letters-only keyword: ' cipher_key
python3 - "$cipher_text" "$cipher_key" <<'PY'
import sys
text, key = sys.argv[1], sys.argv[2].upper()
if not key or any(c not in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ' for c in key):
    raise SystemExit('Use the actual letters-only key, or investigate the stated variant.')
result, position = [], 0
for c in text:
    base = 65 if 'A' <= c <= 'Z' else 97 if 'a' <= c <= 'z' else None
    if base is None:
        result.append(c)
    else:
        shift = ord(key[position % len(key)]) - 65
        result.append(chr(base + (ord(c) - base - shift) % 26))
        position += 1
print(''.join(result))
PY
~~~

🟩 **VERIFY:** **Synthetic checks:** affine `Khoor` with `a=1`, `b=3` gives `Hello`; Vigenère `Lxfopv ef rnhr` with `LEMON` gives `Attack at dawn`. Nearly readable output can indicate a wrong key, shifted alignment or a different variant. Do not silently delete letters or change the requested message to make a phrase fit.

✍️ **RECORD ANSWER:** Submit the requested plaintext/key exactly. Record the algorithm, parameters and nonletter convention privately so another teammate can reproduce it.

<a id="mf14"></a>
### MF14 — XOR or one-time-pad-style supplied-key puzzle

🟦 **CHECK:** Establish whether ciphertext/key are hex bytes, Base64 bytes or literal text. A repeated-key XOR puzzle and a pad equal to the message length are different schemes.

🟨 **INVESTIGATE:** For a prompt explicitly supplying **equal-length hex ciphertext and hex key**:

~~~bash
read -r -p 'Ciphertext hex: ' cipher_hex
read -r -p 'Supplied key hex: ' key_hex
python3 - "$cipher_hex" "$key_hex" <<'PY'
import sys
cipher = bytes.fromhex(sys.argv[1])
key = bytes.fromhex(sys.argv[2])
if len(cipher) != len(key):
    raise SystemExit('Byte lengths differ; do not truncate or repeat without the prompt saying so.')
plain = bytes(a ^ b for a, b in zip(cipher, key))
print('Hex:', plain.hex(' '))
try:
    print('Text representation:', repr(plain.decode('utf-8')))
except UnicodeDecodeError:
    print('Not UTF-8 text; inspect the hex/file type.')
PY
~~~

For Base64, decode each input before XOR. For a literal key, encode the specified character encoding. In CyberChef choose the key's actual input encoding and standard XOR scheme; disable unrelated differential/null-preserving options unless requested. The [XOR implementation](https://github.com/gchq/CyberChef/blob/master/src/core/operations/XOR.mjs) documents these separate modes.

🟩 **VERIFY:** XOR the result with the same key to recover the ciphertext. If a prompt explicitly says to repeat a key, apply that scheme deliberately; mismatched lengths in a one-time-pad-style question are a clue to revisit the inputs. Binary output need not be readable text.

✍️ **RECORD ANSWER:** Return plaintext or hex as requested. Python `repr` adds display quotes/escapes; do not copy those into a plain-text answer unless they represent requested literal characters.

<a id="mf15"></a>
### MF15 — Morse and less common classical puzzle clues

🟦 **CHECK:** Use this optional card only when the prompt or observed alphabet points to a particular family. Automatic identification proposes candidates; it cannot establish a correct answer by itself.

🟨 **INVESTIGATE:**

| Family | Concrete first procedure |
|---|---|
| Morse | Separate letters at spaces and words at the given delimiter (often `/`). In approved CyberChef add **From Morse Code** and set delimiters to match; keep the original spacing to distinguish letters. |
| A1Z26 | Map each integer `1…26` to `A…Z`; preserve word separators. `8-9` is the invented example `HI`, not decimal ASCII. |
| Bacon / two-symbol encoding | Group into five symbols; determine which symbol means A/0 and B/1. Confirm whether the supplied alphabet merges I/J or U/V before mapping blocks. |
| Polybius / tap code | Use the given square and coordinate order. For an unkeyed 5×5 square that merges I/J, write A–E / F–K (I/J merged) / L–P / Q–U / V–Z; map each row/column pair. Do not assume that square if a key is supplied. |
| Rail Fence / zigzag | Use the supplied rail count. Mark a zigzag path for the message length, count positions per rail, fill each rail from ciphertext in order, then read along the zigzag. Test by re-encoding. |
| Columnar transposition | Find the keyword/grid width and how repeated key letters are ordered. Reconstruct column lengths including any short final row; preserve every character. |
| Pigpen / geometric symbols | Use the prompt's symbol chart. Distinguish orientation and dots; transcribe one symbol at a time. Different charts change the answer. |
| Keyboard shift | Identify the actual keyboard layout and left/right direction. Map each character to the neighboring physical key; punctuation and row boundaries help verify the hypothesis. |

🟩 **VERIFY:** Confirm the whole message, not a guessed word. Count that every original symbol was consumed and apply the inverse operation when available. If no key/variant is supplied and several answers fit, record the ambiguity rather than claiming certainty.

✍️ **RECORD ANSWER:** Submit the requested final phrase or key with the exact case/separators. Keep intermediate grids or letter maps in private notes.

<a id="mf16"></a>
### MF16 — Archive inventory, compressed text and password-protected containers

🟦 **CHECK:** Determine whether the question asks about the **archive itself**, a member's original filename/path, or extracted contents. Hash the original first. Inspect a copy and the member list before extraction.

🟨 **INVESTIGATE:** Run only the tool matching the detected format and installed on this image:

~~~bash
read -r -p 'Absolute archive path: ' archive_file
file -- "$archive_file"
unzip -l "$archive_file"
~~~

Alternatives: `tar -tf "$archive_file"` for a supported tar archive; `7z l "$archive_file"` or `7zz l "$archive_file"` if that exact tool is available; `gzip -l "$archive_file"` for gzip summary. A ZIP may be an Office document; see MF18.

For one known ZIP member, inspect text without writing its pathname into the live filesystem: `unzip -p "$archive_file" 'EXACT_MEMBER_NAME' | sed -n '1,120l'`. List its size first and avoid expanding an unexpectedly huge payload. For extraction, use the GUI Archive Manager on a copy → inspect member names → **Extract** into a **new empty private subdirectory**. Do not extract as root, overwrite existing files, or accept absolute paths/`..` entries or suspicious links. A new output directory alone does not make every malicious archive safe.

If encrypted, use the supplied/authorized passphrase when the tool prompts. Some `unzip` builds cannot handle AES-encrypted ZIPs; that error does not prove the password is wrong. Do not put passwords on command lines or start an unlimited guessing job.

🟩 **VERIFY:** Keep the original archive hash, exact internal member name, extracted file hash and extraction destination distinct. Confirm the extracted file type before opening it; never run an extracted executable. [GNU tar safety](https://www.gnu.org/software/tar/manual/html_node/Security.html) · [unzip manual](https://manpages.debian.org/bookworm/unzip/unzip.1.en.html).

✍️ **RECORD ANSWER:** Return the archive member path, extracted content, supplied password clue or requested hash as specified. Do not substitute your new extraction directory for a path stored inside the archive.

<a id="mf17"></a>
### MF17 — GPG, OpenSSL and genuine encryption

🟦 **CHECK:** Identify the container, cipher/mode, KDF parameters and authorized key/passphrase. A cipher name alone cannot decrypt a file; hash output cannot be decoded into plaintext.

🟨 **INVESTIGATE:** Inspect `file`, header bytes and the nearby clue text. `-----BEGIN PGP MESSAGE-----` suggests an armored OpenPGP message; an OpenSSL-style `Salted__` prefix is only a format clue. If the correct key/passphrase is available and the exercise permits decryption, write a new output in the private working directory from MF03:

~~~bash
read -r -p 'Absolute encrypted file path: ' encrypted_file
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && decrypt_dir=$(mktemp -d "$evidence_dir/decrypt.XXXXXX"); then
    decrypted_file="$decrypt_dir/result.bin"
    if gpg --output "$decrypted_file" --decrypt "$encrypted_file"; then
        file -- "$decrypted_file"
        printf 'Decrypted working copy: %s\n' "$decrypted_file"
    else
        printf 'Decryption failed; any output may be partial. Preserve the diagnostics.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no decryption was attempted.\n'
fi
~~~

GPG can use/create local keyring/agent state, so record the action. Do not import an unknown key into the main keyring merely to inspect it; use `gpg --show-keys '/absolute/path/to/supplied-public-key.asc'` when a supplied key's identity is the question.

For a prompt explicitly specifying **OpenSSL AES-256-CBC, PBKDF2, SHA-256 digest and the default 10,000 iterations**, the example is:

~~~bash
read -r -p 'Absolute OpenSSL encrypted file path: ' encrypted_file
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && decrypt_dir=$(mktemp -d "$evidence_dir/openssl.XXXXXX"); then
    decrypted_file="$decrypt_dir/result.bin"
    if openssl enc -d -aes-256-cbc -pbkdf2 -iter 10000 -md sha256 -in "$encrypted_file" -out "$decrypted_file"; then
        file -- "$decrypted_file"
        printf 'Decrypted working copy: %s\n' "$decrypted_file"
    else
        printf 'Decryption failed; any output may be partial. Preserve the diagnostics.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no decryption was attempted.\n'
fi
~~~

Choose the tool matching the file rather than running both alternatives. Use the actual stated parameters instead of those example defaults. Let the tool prompt for the passphrase. `openssl enc` does not support authenticated modes such as GCM/CCM; use the explicitly supplied format/tool for those, not a guessed CBC command. [GnuPG commands](https://gnupg.org/documentation/manuals/gnupg/GPG-Commands.html) · [OpenSSL enc](https://docs.openssl.org/3.0/man1/openssl-enc/).

🟩 **VERIFY:** Check the exit status and integrity/signature diagnostics, then `file`/hex/text-view the output. A failed decryption can leave partial output. Readable CBC output is not cryptographic authenticity; verify a supplied expected hash/signature when the question provides one. Never execute decrypted content.

✍️ **RECORD ANSWER:** Submit the requested plaintext, metadata, key ID or algorithm. If required key material is missing, record the exact missing input; do not claim an arbitrary “decrypted” result.

<a id="mf18"></a>
### MF18 — EXIF, PDF and Office metadata, comments and embedded text

🟦 **CHECK:** Distinguish an embedded author/date/GPS tag from filesystem owner/timestamps. Metadata is editable and may identify a software account rather than the actual human actor.

🟨 **INVESTIGATE:** Use a preserved working copy and installed tools:

~~~bash
read -r -p 'Absolute working-copy path: ' document_file
file -- "$document_file"
exiftool -a -u -G1 -s "$document_file"
~~~

`exiftool` without assignment options reads metadata. Do **not** add `-TAG=value`, `-all=` or metadata-removal options. Look for the exact requested tag and its group, such as `Artist`, `Author`, `Creator`, `Comment`, `DateTimeOriginal`, `GPSLatitude`/`GPSLongitude`. Duplicate groups may contain different values. [ExifTool's tag guidance](https://exiftool.org/).

For PDF, if Poppler tools exist: `pdfinfo "$document_file"`; `pdftotext -layout "$document_file" - | less`. For `.docx/.xlsx/.pptx`, list the ZIP members with `unzip -l "$document_file"`; read `docProps/core.xml` using `unzip -p "$document_file" 'docProps/core.xml' | sed -n '1,100l'`. Office XML may split visible words across multiple tags. Older binary `.doc` files need a format-aware installed tool; they are not OOXML ZIPs.

GUI alternative: use an approved viewer on the copy → **File → Properties** for document properties. Do not enable macros, JavaScript, external links or active content. For GPS, keep hemisphere and units; decimal degrees and degrees/minutes/seconds are different representations.

🟩 **VERIFY:** Record the actual tag name/group and original value, then compare with another relevant field or document text. An EXIF date with no offset does not establish UTC. Filesystem Modify time does not substitute for `DateTimeOriginal`.

✍️ **RECORD ANSWER:** Return the requested author/tag/text or coordinates in the specified units/precision. Include signs or hemisphere as requested; do not invent missing timezone information.

<a id="mf19"></a>
### MF19 — Visible clues, QR codes, audio spectrograms and steganography

🟦 **CHECK:** Use this optional card when the question actually mentions an image/audio clue, hidden message, metadata, least-significant bits, an embedded file or a password. Start with file type, metadata and strings; many puzzles need no specialist tool.

🟨 **INVESTIGATE:** On a working copy, inspect the ordinary image in an approved viewer. Zoom and rotate the **view**, retaining the original. For a QR clue, if `zbarimg` is installed, use `zbarimg --quiet '/absolute/path/to/copy.png'`; the output commonly includes a type prefix such as `QR-Code:`. Do not automatically open the decoded URL.

For audio, open a copy in an already available Audacity: **File → Open** → track-name/dropdown menu → **Spectrogram**. Look across time for drawn letters or structured tones. Use **Spectrogram Settings** to adjust the visible frequency range; changing the view is enough, so do not export over the original. The official [spectrogram view](https://manual.audacityteam.org/man/spectrogram_view.html) explains this display.

For an explicitly hinted Steghide-compatible JPEG/BMP/WAV/AU container and already installed `steghide`, `steghide info '/absolute/path/to/copy.jpg'` reports format/capacity and may ask whether to inspect embedded data. With the authorized passphrase, extract into a new private subdirectory; let the tool prompt for the passphrase:

~~~bash
read -r -p 'Absolute Steghide-compatible working-copy path: ' stego_file
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && stego_dir=$(mktemp -d "$evidence_dir/stego.XXXXXX"); then
    stego_output="$stego_dir/payload"
    if steghide extract -sf "$stego_file" -xf "$stego_output"; then
        file -- "$stego_output"
        sha256sum -- "$stego_output"
        printf 'Extracted working file: %s\n' "$stego_output"
    else
        printf 'Extraction failed; preserve the error and do not treat partial output as verified.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no extraction was attempted.\n'
fi
~~~

PNG LSB techniques are different; do not assume Steghide supports PNG. If approved and already available, `zsteg '/absolute/path/to/copy.png'` lists candidate PNG/BMP bit-plane interpretations. Record the identifier beside a relevant message (for example the bit count, color-channel order, LSB/MSB choice and traversal order), then corroborate it with the clue. Random printable strings are not proof. [Steghide formats](https://steghide.sourceforge.net/index.php) · [zsteg options](https://github.com/zed-0xff/zsteg).

🟩 **VERIFY:** Validate extracted type, full message and any supplied checksum; confirm the intended channel/bit order/key. A failed passphrase or no result from one tool does not prove no hidden data exists. File-signature scanners can report false embedded objects; extraction may invoke helpers, so use the permitted tool's explicit scan/extraction mode on a copy only.

✍️ **RECORD ANSWER:** Return the hidden phrase, decoded QR text, embedded filename or requested property. Do not include tool prefixes, spectrogram settings or a guessed interpretation unless asked.

## 4 · Accounts, authentication, logs and historical commands

<a id="mf20"></a>
### MF20 — Usernames, UID 0, group membership and deleted-account clues

🟦 **CHECK:** Does the question ask for an account name, numeric identity, privileged membership, home directory, shell or a past change? Current account files describe current state; they do not establish who performed an earlier action.

🟨 **INVESTIGATE:**

~~~bash
getent passwd
getent group sudo
awk -F: '$3==0 {print "Name=" $1, "UID=" $3, "Home=" $6, "Shell=" $7}' /etc/passwd
read -r -p 'Exact account name from the question or inventory: ' target_user
getent passwd "$target_user"
id "$target_user"
~~~

`getent` uses the configured account sources; `/etc/passwd` is the local file. Its colon-separated fields are name, password placeholder, UID, GID, comment, home and shell. A low UID or a service-like name does not by itself prove authorization. `id` shows primary and supplementary groups; a group file's member list alone omits users whose **primary** GID is that group.

For a deletion clue, inspect a relevant earlier account-file backup if it actually exists (for example `/etc/passwd-`) and correlate with MF22–MF24. Treat it as a dated backup, not an authoritative history. Use MF08 for files still owned by an unresolved UID. Do not restore the account to discover its former name.

🟩 **VERIFY:** Match names, numeric IDs, home paths and historical logs. A filename such as `/home/name` is a clue, not proof that the account currently exists or created every file there. [`passwd(5)`](https://manpages.debian.org/bookworm/passwd/passwd.5.en.html) · [`getent`](https://manpages.debian.org/bookworm/libc-bin/getent.1.en.html).

✍️ **RECORD ANSWER:** Submit the exact requested name/UID/GID/group/home/shell. If asked who changed the account, use a corroborated event rather than the account's current owner or display name.

<a id="mf21"></a>
### MF21 — sudo rights, SSH authorized keys and key fingerprints

🟦 **CHECK:** Distinguish sudo-group membership from an explicit sudoers grant, and a public-key fingerprint from a username, password or private key. An authorized key file shows a configured key, not proof that it was used.

🟨 **INVESTIGATE:** For the question's named account:

~~~bash
read -r -p 'Exact account name: ' target_user
id "$target_user"
sudo -l -U "$target_user"
sudo grep -nE '^[[:space:]]*[^#[:space:]]' /etc/sudoers
sudo find /etc/sudoers.d -maxdepth 1 -type f -print
~~~

Read the relevant include file with `sudo sed -n '1,180p' '/exact/sudoers/include'`. Check user/group alias expansion, host/run-as fields, the full command restriction, `NOPASSWD`, and matching include order. Do not edit with `visudo` just to answer.

For SSH, first read the named user's home from `getent passwd "$target_user"`. The standard `.ssh/authorized_keys` is a starting point; `AuthorizedKeysFile`/`AuthorizedKeysCommand` can change the source. Inspect existing `/etc/ssh/sshd_config` and its included configuration files for those directives and applicable `Match` blocks. To fingerprint an actual public-key file:

~~~bash
read -r -p 'Absolute path to the supplied public key or authorized_keys: ' public_key_file
ssh-keygen -lf "$public_key_file" -E sha256
~~~

The line contains key length, fingerprint, comment and key type. The comment is user-editable. Do not print or export unrelated private keys. If a file contains options before the key, inspect its full line and confirm the parser reports the intended key. [`sudo` policy listing](https://manpages.debian.org/bookworm/sudo/sudo.8.en.html) · [`ssh-keygen`](https://manpages.debian.org/bookworm/openssh-client/ssh-keygen.1.en.html).

🟩 **VERIFY:** Correlate a key fingerprint with an actual logged `Accepted publickey` event when asked which key was used; that detail may not have been logged. A current sudo grant proves capability now, not use in the past.

✍️ **RECORD ANSWER:** Return the exact username, command grant, public-key fingerprint or source path asked for. Preserve the `SHA256:` prefix if the required fingerprint format includes it.

<a id="mf22"></a>
### MF22 — SSH success/failure, source IP, user and login method

🟦 **CHECK:** Extract the time window and whether the question asks for a **successful** login, failed attempt, account targeted, source address or authentication method. A failed attempt does not prove account compromise.

🟨 **INVESTIGATE:** Check which logs exist; traditional auth logs are not guaranteed on every Mint/LMDE installation:

~~~bash
sudo find /var/log -maxdepth 1 -type f -name 'auth.log*' -print
sudo journalctl --list-boots --no-pager
~~~

If auth files exist, `zgrep` searches both current/plain and gzip-rotated files, including `.1`:

~~~bash
sudo zgrep -nEH 'Accepted (password|publickey)|Failed password|Invalid user|session opened|session closed' /var/log/auth.log*
~~~

For journal records, include the actual question's date range:

~~~bash
read -r -p 'Start time with timezone: ' start_time
read -r -p 'End time with timezone: ' end_time
sudo journalctl -t sshd --since "$start_time" --until "$end_time" --utc -o short-iso-precise --no-pager
~~~

If `-t sshd` is empty, inspect the installed unit and use `sudo journalctl -u ssh.service ...` with the same time options; do not assume an empty identifier query covered every SSH implementation. Search the retained records for `Accepted password for USER from ADDRESS port PORT` or `Accepted publickey ...`. In that message, the `port` after the address is normally the client's source port, **not** the server's listening port.

🟩 **VERIFY:** Record the full event line, success/failure, user, source address, method and timestamp. Traditional syslog entries can omit the year and timezone; use surrounding context/rotation/other records and do not invent missing precision. NAT/proxies can affect what address the server sees. `who`, `last -Fai` and, if present, `sudo lastb -Fai` are corroboration with their own retention limits. Missing logs do not prove no login occurred. [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).

✍️ **RECORD ANSWER:** Submit the requested account, source IP, method or exact time; do not confuse an invalid guessed username with a successfully authenticated one or copy the ephemeral client port as the service port.

<a id="mf23"></a>
### MF23 — Journal time windows, old boots and precise event fields

🟦 **CHECK:** Decide whether the event belongs to the current boot, a retained earlier boot, a named service, or a supplied `.journal` file. Journal retention and privileges limit the available evidence.

🟨 **INVESTIGATE:**

~~~bash
sudo journalctl --list-boots --no-pager
read -r -p 'Start time, including timezone if known: ' start_time
read -r -p 'End time, including timezone if known: ' end_time
sudo journalctl --since "$start_time" --until "$end_time" --utc -o short-iso-precise --no-pager
~~~

Narrow by a unit once you know its real name: `sudo journalctl -u 'EXACT_UNIT.service' --since "$start_time" --until "$end_time" --utc --no-pager`. For a specific retained boot use `-b BOOT_ID_FROM_LIST`; `-b -1` only works when a previous boot is actually retained. For a supplied journal artifact, use `journalctl --file='/absolute/path/to/copy.journal' --utc --no-pager`.

For detailed fields on a narrow result, add `-o verbose` or `-o json-pretty`. Useful fields may include `_UID`, `_PID`, `_EXE`, `_SYSTEMD_UNIT`, `_BOOT_ID`, `_AUDIT_LOGINUID` and `MESSAGE`. Their presence varies. A logged process UID is not always the same identity as the username mentioned in a message.

🟩 **VERIFY:** Compare the event's message, timestamp, boot and source fields with a second relevant artifact. `--utc` controls display; supply a zone in input times to avoid ambiguity. Runtime-only journals may disappear on reboot. Enabling persistent journaling now cannot recover previous records. [Journal options and field filtering](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).

✍️ **RECORD ANSWER:** Return the exact requested event field or normalized time. Keep the original event/boot/source and conversion in notes. Do not convert “no retained entries” into a claim that an event never happened.

<a id="mf24"></a>
### MF24 — Shell history, sudo command evidence and existing audit records

🟦 **CHECK:** Identify whose shell or session is relevant. `history` in your terminal is **your current shell's** list; it is not a system-wide record of every user's commands.

🟨 **INVESTIGATE:** Find the named user's home via `getent passwd`, then inspect the existing history file without starting a login shell as that user:

~~~bash
read -r -p 'Absolute history-file path: ' history_file
sudo stat -- "$history_file"
sudo nl -ba -- "$history_file" | less
~~~

Bash usually uses `.bash_history`, Zsh commonly `.zsh_history`, and Fish commonly `~/.local/share/fish/fish_history`; configuration can change these paths. A Bash line `#` followed by epoch digits can timestamp a following entry when history timestamps were saved. Convert the recorded value with `date -u -d '@ACTUAL_EPOCH' -Is`. Do not invent timestamps for untimed lines or run `history -w`, `history -c` or `history -a` to “fix” evidence. [Bash history facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html).

Corroborate a sudo command through existing auth/journal records, looking for the invoking user, `USER=`, `PWD=` and `COMMAND=` together. If audit tools/logs already exist, inspect them only for the relevant time/key/executable. For example, `sudo ausearch -m EXECVE -i` reads retained execution records; narrow it with the installed tool's supported time options. Preserve the raw audit record because `-i` resolves identifiers using available lookup information.

🟩 **VERIFY:** A history entry can be edited, disabled, omitted by shell options, or unsaved until exit; it shows a recorded command, not guaranteed successful execution. `COMMAND=` or an `EXECVE` record is stronger execution evidence, but interpret its result and correlate the same audit event's records. Installing/enabling audit now does not produce historical data. [ausearch manual](https://manpages.debian.org/bookworm/auditd/ausearch.8.en.html).

✍️ **RECORD ANSWER:** Return the exact command, user or event time requested. Distinguish the invoking user from the run-as user. Keep command arguments and quoting when the prompt requests the full command.

## 5 · Persistence, processes, networks and software history

<a id="mf25"></a>
### MF25 — Cron, user crontabs and one-time at jobs

🟦 **CHECK:** Determine whether the question asks for the task's owner, schedule, command, source file or execution time. The format of a user's crontab differs from `/etc/crontab` and `/etc/cron.d`.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Exact account name: ' target_user
sudo crontab -u "$target_user" -l
sudo cat /etc/crontab
sudo find /etc/cron.d /etc/cron.daily /etc/cron.hourly /etc/cron.weekly /etc/cron.monthly -maxdepth 1 -type f -print
sudo ls -la /var/spool/cron/crontabs
~~~

Read only the named suspicious file with `sudo nl -ba '/absolute/path/from/inventory'`. System crontab entries have minute, hour, day-of-month, month, day-of-week, **user**, then command; user crontabs omit the user field. Interpret special strings such as `@reboot` according to the installed cron implementation. Do not run a scheduled script just to see its output.

If `atq`/`at` are installed: `sudo atq` lists pending jobs; `sudo at -c ACTUAL_JOB_NUMBER` displays a job's stored body without executing it. Completed jobs may no longer be queued, so use retained logs/history for past execution.

🟩 **VERIFY:** Resolve the command's script path, arguments, environment and owner; follow its content using MF06. Compare a claimed run time with cron/journal records. A matching schedule is a configured intention, not proof it ran. [`crontab(5)`](https://manpages.debian.org/bookworm/cron/crontab.5.en.html) · [`at`](https://manpages.debian.org/bookworm/at/at.1.en.html).

✍️ **RECORD ANSWER:** Return the requested user, literal schedule, full command or exact source pathname. Do not include the system crontab's user field as part of the command, or omit it when the question asks who runs the task.

<a id="mf26"></a>
### MF26 — systemd service/timer source, command and overrides

🟦 **CHECK:** Distinguish unit name, display description, unit-file path, effective execution command, timer schedule and current process. A service can be legitimate even when its name looks unfamiliar.

🟨 **INVESTIGATE:**

~~~bash
systemctl list-timers --all --no-pager
systemctl list-unit-files --type=service --no-pager
read -r -p 'Exact unit name including .service or .timer: ' target_unit
systemctl cat "$target_unit"
systemctl show "$target_unit" -p Id -p FragmentPath -p DropInPaths -p User -p Group -p ExecStart -p MainPID -p ActiveState
~~~

For a timer, also inspect the service it activates and `systemctl show "$target_unit" -p Triggers -p TimersCalendar -p TimersMonotonic -p LastTriggerUSec`. `systemctl cat` shows the main file and drop-ins; an override can replace the original command. User services differ: `systemctl --user list-timers --all` and `systemctl --user cat 'EXACT_UNIT'` inspect **the current logged-in user's** manager. Do not run `sudo systemctl --user` and assume it queried every user's session.

If the prompt names another user's offline unit file, read the relevant `~/.config/systemd/user/` text plus system user-unit directories; do not start their manager to fabricate runtime evidence. [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [systemd unit search paths](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html).

🟩 **VERIFY:** Correlate effective command, source/drop-in file, process ID/start time and retained journal records. `enabled`, `active`, and “ran historically” are separate facts. Starting, enabling or restarting a unit changes evidence and is not part of answering this card.

✍️ **RECORD ANSWER:** Submit the requested unit name, executable path, full arguments, account or schedule. A question asking for the configuration file usually wants `FragmentPath` or the actual overriding drop-in, not the executable.

<a id="mf27"></a>
### MF27 — Desktop autostart, Cinnamon additions and shell startup files

🟦 **CHECK:** Does the clue refer to a graphical login, a Cinnamon applet/extension, a shell command or system boot? Each has different startup paths.

🟨 **INVESTIGATE:** GUI inspection, without toggling entries: Cinnamon **Menu → Startup Applications**; MATE **Control Center → Startup Applications**; Xfce **Settings → Session and Startup → Application Autostart**. Read the displayed command and matching launcher file rather than trusting its friendly name.

~~~bash
find "$HOME/.config/autostart" /etc/xdg/autostart -maxdepth 1 -type f -name '*.desktop' -print
read -r -p 'Absolute .desktop file path from the inventory: ' launcher_file
grep -nE '^(Name|Exec|TryExec|Path|Hidden|OnlyShowIn|NotShowIn|X-GNOME-Autostart-enabled)=' -- "$launcher_file"
~~~

If XDG paths were customized, inspect `printf '%s\n' "$XDG_CONFIG_HOME" "$XDG_CONFIG_DIRS"` and use those paths too. A same-named user launcher can override the system launcher; `Hidden=true` disables that effective entry. `OnlyShowIn`/`NotShowIn` and `TryExec` affect whether it applies. Never double-click an unknown `.desktop` file. [Freedesktop autostart specification](https://specifications.freedesktop.org/autostart/latest/).

For a Cinnamon-specific clue, inventory only the relevant applet/desklet/extension directories:

~~~bash
find "$HOME/.local/share/cinnamon" /usr/share/cinnamon -maxdepth 3 -type f -name metadata.json -print
~~~

Read a candidate's `metadata.json` and code as text; its UUID/directory, display name and enabled state are separate clues. In Cinnamon's settings, inspect the relevant **Applets / Desklets / Extensions** list without installing or enabling anything. For a shell-startup clue, inspect the named account's `.bashrc`, `.profile`, `.bash_profile` and relevant `/etc/profile`, `/etc/bash.bashrc`, `/etc/profile.d/` text. Do not `source` those files.

🟩 **VERIFY:** Match the effective launcher/extension to the actual desktop and user, then correlate process/log evidence if asked whether it ran. Autostart configuration does not prove execution. `Exec` is a desktop-entry command with its own field codes; do not paste it into Terminal to test it.

✍️ **RECORD ANSWER:** Return the exact launcher path, `Exec` command, UUID, display name or user requested. Do not confuse the human-readable `Name` with the executable basename.

<a id="mf28"></a>
### MF28 — Processes, parents, executable paths and local/remote ports

🟦 **CHECK:** Capture this **before killing a process, closing a session, restarting a service or rebooting**. Identify whether the question asks for PID, PPID, process owner, actual executable, local listening port, remote peer or full command.

🟨 **INVESTIGATE:**

~~~bash
date -u -Is
ps -eo pid,ppid,user,lstart,args --sort=pid
sudo ss -lntup
sudo ss -tunp
~~~

For an actual PID from those results:

~~~bash
read -r -p 'Numeric PID from the current results: ' target_pid
ps -p "$target_pid" -o pid,ppid,uid,user,lstart,etime,args
sudo readlink -- "/proc/$target_pid/exe"
sudo readlink -- "/proc/$target_pid/cwd"
sudo cat "/proc/$target_pid/cmdline" | tr '\0' '\n'
sudo sha256sum "/proc/$target_pid/exe"
~~~

Read `/proc/PID/exe` as a link; do not run it. A suffix **`(deleted)`** means the executable's pathname was unlinked. Avoid `readlink -f` here because canonicalizing a deleted pathname can obscure the useful result. The hash reads the backing executable, not every byte of process memory. For an interpreted script, `exe` may identify Python/Bash while `cmdline` identifies the script. [proc executable semantics](https://man7.org/linux/man-pages/man5/proc_pid_exe.5.html).

In `ss`, identify the **Local Address:Port** and **Peer Address:Port** columns separately; `pid=...` is not a port. `0.0.0.0`/`[::]` are wildcard listening addresses. UDP need not show TCP's `LISTEN` state. Missing process details can reflect permissions or a process that ended. [`ss`](https://manpages.debian.org/bookworm/iproute2/ss.8.en.html).

🟩 **VERIFY:** Recheck PID **and start time** because PIDs are reused. Correlate parent, owner, actual backing file, command arguments and socket. A process's displayed name/arguments can be misleading; a listener does not prove an earlier connection occurred. Current `ss` cannot reconstruct a connection that ended before collection.

✍️ **RECORD ANSWER:** Return the requested numeric PID/PPID/port, exact executable or peer address. If asked for a listening port, use the local port; if asked for a source IP in a historical login, use the relevant log/PCAP rather than today's process list.

<a id="mf29"></a>
### MF29 — Addressing, DNS, hosts-file redirects and proxy evidence

🟦 **CHECK:** Determine whether the prompt asks for **current configuration**, a saved connection profile, a domain-name mapping, or a past network action. Those are not interchangeable.

🟨 **INVESTIGATE:**

~~~bash
ip -br address
ip route
ip -6 route
readlink /etc/resolv.conf
cat /etc/resolv.conf
cat /etc/hosts
~~~

If NetworkManager's `nmcli` exists, inspect without `--show-secrets`:

~~~bash
nmcli connection show
nmcli -f GENERAL.CONNECTION,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,IP6.ADDRESS,IP6.GATEWAY,IP6.DNS device show
~~~

If present, `resolvectl status` shows resolver configuration; nameserver `127.0.0.53` in `resolv.conf` may be a local stub, so it is not necessarily the upstream DNS server. For proxy clues, inspect the relevant user's desktop/browser settings and named configuration file. Environment variables from **your current shell** describe only that shell; they do not prove another user/process inherited them.

A GUI network settings page is useful for the active connection, but do not apply a new address, renew a lease, change a DNS server, or visit an unfamiliar URL to test a forensic answer. [NetworkManager nmcli](https://networkmanager.dev/docs/api/latest/nmcli.html).

🟩 **VERIFY:** Compare active interface, saved profile and actual resolver/hosts entries. A hosts entry or configured DNS IP does not establish that a lookup occurred or succeeded. DNS querying itself creates new network activity; use an existing log/capture for historical questions.

✍️ **RECORD ANSWER:** Return the exact requested address, hostname, gateway, profile or config path. Preserve IPv6 addresses and distinguish an upstream DNS server from the local resolver stub.

<a id="mf30"></a>
### MF30 — APT/dpkg, Mint Update Manager and package provenance

🟦 **CHECK:** Separate current package version, installation/removal history, which package owns a file, and the repository configured to supply it. An installed package's current version does not answer when it was first installed.

🟨 **INVESTIGATE:** Read logs before opening a package manager that may refresh its own state:

~~~bash
sudo find /var/log/apt /var/log -maxdepth 1 -type f \( -name 'history.log*' -o -name 'dpkg.log*' \) -print
sudo zgrep -nEH 'Start-Date:|End-Date:|Commandline:|Requested-By:|Install:|Upgrade:|Remove:|Purge:' /var/log/apt/history.log*
sudo zgrep -nEH ' install | upgrade | remove | purge ' /var/log/dpkg.log*
~~~

For an exact package or file:

~~~bash
read -r -p 'Exact package name: ' target_package
dpkg-query -W -f='${binary:Package}\t${Version}\t${db:Status-Status}\n' "$target_package"
apt-cache policy "$target_package"
read -r -p 'Absolute installed file path: ' evidence_file
dpkg-query -S "$evidence_file"
~~~

Mint GUI alternative for update history: **Menu → Update Manager → View → History of Updates**. Read package, old/new version and time without pressing Refresh or Install. The menu is defined in the official [Mint Update Manager source](https://github.com/linuxmint/mintupdate/blob/master/usr/lib/linuxmint/mintUpdate/mintUpdate.py). Broader install/remove history still belongs in APT/dpkg logs.

For repository clues, inspect actual `.list` and `.sources` files under `/etc/apt/sources.list.d/` and `/etc/apt/sources.list`; `.sources` uses deb822 fields such as `URIs`, `Suites` and `Signed-By`. Do not run an update or replace repositories to answer a history question. If package-file integrity is the explicit question, `dpkg -V "$target_package"` can report checked mismatches, but a changed configuration file may be legitimate and not every attribute/file is covered. [`dpkg-query`](https://manpages.debian.org/bookworm/dpkg/dpkg-query.1.en.html) · [`dpkg`](https://manpages.debian.org/bookworm/dpkg/dpkg.1.en.html).

🟩 **VERIFY:** Correlate the full APT transaction with dpkg events and the actual file/version. Include rotated `.1` and `.gz` logs. `Requested-By`/`Commandline` may be absent; package logs do not always prove the human operator. Current repository candidates do not prove the origin of a historical install.

✍️ **RECORD ANSWER:** Return the requested package, complete version including epoch/revision if shown, timestamp, action or file owner package. Do not submit an application's marketing version when a Debian package version is requested.

<a id="mf31"></a>
### MF31 — Flatpak, Software Manager, Snap and application identity

🟦 **CHECK:** Mint applications may be distribution packages or Flatpaks; Snap may be absent. LMDE and different releases can have different installed managers. A display name alone does not identify the installation source.

🟨 **INVESTIGATE:** First use `command -v flatpak snap`. For an existing Flatpak installation:

~~~bash
flatpak list --app --columns=application,name,version,origin,installation
flatpak remotes --show-details
flatpak history
~~~

If a column or `history` option is unsupported, read `flatpak list --help`/`flatpak history --help` for the installed version and use the default listing. Inspect a named app with `flatpak info 'ACTUAL.APP.ID'`, adding `--user` or `--system` to select the observed installation when necessary. Per-user Flatpaks are associated with that user's context; do not assume your user's list covers every home. History depends on retained journal records and access. [Flatpak command reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html).

If Snap is actually present, `snap list` and `snap changes` are inventories; `snap tasks ACTUAL_CHANGE_ID` shows a recorded change's tasks. Do not install Snap just because a guide mentions it. In Mint Software Manager, inspect the installed app's package/Flatpak identity and source without clicking Install, Remove or launching it.

🟩 **VERIFY:** Correlate app ID, installation scope, version, remote origin and dated change record. A configured remote is not proof that a specific app was installed from it at the question's time. An AppImage or manually copied binary may appear in neither package manager; use file/process metadata instead.

✍️ **RECORD ANSWER:** Return the requested app ID/package name, version, installation type, origin or recorded action. Keep the display name separate from identifiers such as `org.example.App` (an invented format example).

## 6 · Browser, desktop and application artifacts

<a id="mf32"></a>
### MF32 — Browser history/downloads and a consistent SQLite snapshot

🟦 **CHECK:** Identify the relevant user, browser, profile and time. A history record is not proof that a human deliberately visited a site; redirects, synchronization, extensions and background actions can contribute. Private/deleted history may not be retained. Do not launch another user's browser, clear history, or close a running browser merely to “unlock” evidence before preservation.

🟨 **INVESTIGATE — locate the actual profile:** Firefox often uses `~/.mozilla/firefox/`; Chromium/Chrome often use `~/.config/chromium/` or `~/.config/google-chrome/`. Flatpak/Snap packaging can move profiles under `~/.var/app/` or `~/snap/`. Search the **named user's** home, not just yours:

~~~bash
read -r -p 'Absolute home directory of the relevant user: ' target_home
sudo find "$target_home" -xdev -type f \( -name places.sqlite -o -name History -o -name profiles.ini \) -print
~~~

Record the selected database path and nearby `-wal`/`-shm` files. **Do not copy only a live database file**: committed records can still be in its WAL. A consistent logical snapshot can be made with SQLite's backup API, using a read-only source connection. This reads the current logical database, may interact with SQLite shared-memory/locking state, and does **not** preserve deleted pages, all WAL history, or every browser-profile artifact. If the question requires those, preserve the supplied profile/database set using the exercise's collection method instead. Do not run a checkpoint, `VACUUM`, `journal_mode` change, or `immutable=1` on the live source. [SQLite WAL](https://www.sqlite.org/wal.html) · [online backup](https://www.sqlite.org/backup.html).

**Snapshot only when permitted; requires Python 3's `sqlite3` module and the private folder created in MF03:**

~~~bash
read -r -p 'Absolute path to the actual browser database: ' browser_db
python3 - "$browser_db" "${evidence_dir:-}" <<'PY'
import os, pathlib, sqlite3, sys, tempfile, time
source = pathlib.Path(sys.argv[1]).resolve()
folder_text = sys.argv[2]
if not source.is_file() or not folder_text or not pathlib.Path(folder_text).is_dir():
    raise SystemExit('Source file or saved MF03 working directory is missing; stop.')
folder = pathlib.Path(folder_text).resolve()
fd, destination = tempfile.mkstemp(prefix='browser-snapshot-', suffix='.sqlite', dir=folder)
os.close(fd)
started = time.monotonic()
def progress(status, remaining, total):
    if time.monotonic() - started > 30:
        raise TimeoutError('Backup exceeded 30 seconds; preserve the error and revisit collection.')
try:
    with sqlite3.connect(source.as_uri() + '?mode=ro', uri=True, timeout=5) as src:
        with sqlite3.connect(destination) as dst:
            src.backup(dst, pages=100, progress=progress, sleep=0.05)
    print('COMPLETED SNAPSHOT:', destination)
except Exception:
    print('INCOMPLETE OUTPUT; DO NOT USE AS A VERIFIED SNAPSHOT:', destination)
    raise
PY
~~~

If access is denied, use only authorized access to that specific profile. Do not change source permissions or keep retrying with ignored errors. The code writes a new snapshot, never intentionally edits the source database. [Python backup API](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup).

**Query only the completed snapshot.** This block checks the schema and asks for a literal URL fragment, UTC start/end, and row limit. Leave a filter blank to omit it. Enter times as `YYYY-MM-DD HH:MM:SS` (optional `.ffffff`); the start is inclusive and end exclusive. Enter `0` for all matching rows, or a number such as `100` for an initial preview.

~~~bash
read -r -p 'Completed snapshot path printed above: ' snapshot_file
read -r -p 'Literal URL fragment, or blank for any URL: ' browser_url_clue
read -r -p 'Start UTC, or blank: ' browser_start
read -r -p 'End UTC, or blank: ' browser_end
read -r -p 'Maximum rows (100 for preview; 0 for all matching): ' browser_limit
python3 - "$snapshot_file" "$browser_url_clue" "$browser_start" "$browser_end" "$browser_limit" <<'PY'
import datetime, pathlib, sqlite3, sys
path = pathlib.Path(sys.argv[1]).resolve()
fragment, start_text, end_text = sys.argv[2:5]
limit = int(sys.argv[5] or '100')
if limit < 0:
    raise SystemExit('Row limit must be zero or positive.')
def utc_microseconds(text):
    if not text:
        return None
    moment = datetime.datetime.fromisoformat(text.replace('Z', '+00:00'))
    if moment.tzinfo is None:
        moment = moment.replace(tzinfo=datetime.timezone.utc)
    delta = moment.astimezone(datetime.timezone.utc) - datetime.datetime(1970,1,1,tzinfo=datetime.timezone.utc)
    return (delta.days * 86400 + delta.seconds) * 1000000 + delta.microseconds
start, end = utc_microseconds(start_text), utc_microseconds(end_text)
if start is not None and end is not None and start >= end:
    raise SystemExit('End must be after start.')
with sqlite3.connect(path.as_uri() + '?mode=ro', uri=True) as db:
    tables = {r[0] for r in db.execute("SELECT name FROM sqlite_master WHERE type='table'")}
    def has_columns(table, needed):
        found = {r[1] for r in db.execute('PRAGMA table_info("' + table + '")')}
        return needed <= found
    if {'moz_places', 'moz_historyvisits'} <= tables and has_columns('moz_places', {'id','url','title'}) and has_columns('moz_historyvisits', {'place_id','visit_date'}):
        raw, url, offset = 'v.visit_date', 'p.url', 0
        query = """SELECT v.visit_date, datetime(v.visit_date/1000000.0,'unixepoch'), p.url, p.title
                   FROM moz_historyvisits v JOIN moz_places p ON p.id=v.place_id"""
        print('Firefox: raw microseconds since 1970 | UTC to seconds | URL | title')
    elif {'urls', 'visits'} <= tables and has_columns('urls', {'id','url','title'}) and has_columns('visits', {'url','visit_time'}):
        raw, url, offset = 'v.visit_time', 'u.url', 11644473600000000
        query = """SELECT v.visit_time, datetime(v.visit_time/1000000.0-11644473600,'unixepoch'), u.url, u.title
                   FROM visits v JOIN urls u ON u.id=v.url"""
        print('Chromium: raw microseconds since 1601 | UTC to seconds | URL | title')
    else:
        raise SystemExit('Unrecognized schema; inspect actual table definitions before querying.')
    conditions, values = [], []
    if fragment:
        conditions.append('instr(' + url + ', ?) > 0')
        values.append(fragment)
    if start is not None:
        conditions.append(raw + ' >= ?')
        values.append(start + offset)
    if end is not None:
        conditions.append(raw + ' < ?')
        values.append(end + offset)
    if conditions:
        query += ' WHERE ' + ' AND '.join(conditions)
    query += ' ORDER BY ' + raw + ' DESC'
    if limit:
        query += ' LIMIT ?'
        values.append(limit)
    count = 0
    for row in db.execute(query, values):
        print(repr(row))
        count += 1
    print('Rows shown:', count, '; limit:', limit or 'all matching')
PY
~~~

A limited preview is **not complete coverage**. To answer an older/time-specific question, rerun that same block with the actual URL/time filters and limit `0`. The URL fragment match is literal and case-sensitive. Keep raw time values when subsecond precision matters; the displayed SQLite `datetime` value does not show fractional seconds. Firefox PRTime uses microseconds since 1970; modern Chromium history uses its 1601 epoch. [Mozilla PRTime](https://firefox-source-docs.mozilla.org/nspr/reference/prtime.html) · [Chromium history source](https://chromium.googlesource.com/chromium/src/+/HEAD/components/history/core/browser/history_database.h) · [SQLite date functions](https://www.sqlite.org/lang_datefunc.html).

**Modern Chromium downloads — exact join after checking column availability.** Run on its completed snapshot. Leave the clue blank to list all retained download-chain rows, or enter a literal piece of the target path/URL. This filter keeps **the entire redirect chain** for each matching download ID:

~~~bash
read -r -p 'Completed Chromium History snapshot path: ' snapshot_file
read -r -p 'Literal downloaded path/URL fragment, or blank for all: ' download_clue
python3 - "$snapshot_file" "$download_clue" <<'PY'
import pathlib, sqlite3, sys
path, clue = pathlib.Path(sys.argv[1]).resolve(), sys.argv[2]
with sqlite3.connect(path.as_uri() + '?mode=ro', uri=True) as db:
    needed = {
        'downloads': {'id','target_path','start_time','state'},
        'downloads_url_chains': {'id','chain_index','url'}
    }
    for table, required in needed.items():
        columns = {r[1] for r in db.execute('PRAGMA table_info("' + table + '")')}
        if not required <= columns:
            raise SystemExit('Missing expected columns in ' + table + '; inspect this version before querying.')
    query = """SELECT d.id, d.target_path, d.start_time,
                      CASE WHEN d.start_time=0 THEN NULL
                           ELSE datetime(d.start_time/1000000.0-11644473600,'unixepoch') END,
                      d.state, c.chain_index, c.url
               FROM downloads d LEFT JOIN downloads_url_chains c ON c.id=d.id
               WHERE ?='' OR instr(d.target_path, ?) > 0
                  OR EXISTS (SELECT 1 FROM downloads_url_chains mc
                             WHERE mc.id=d.id AND instr(mc.url, ?) > 0)
               ORDER BY d.start_time DESC, d.id, c.chain_index"""
    print('ID | target path | raw start time | UTC start | stored state | chain index | URL')
    for row in db.execute(query, (clue, clue, clue)):
        print(repr(row))
PY
~~~

`chain_index=0` is the initial URL; later indices describe redirects. A missing chain is retained by the left join and appears as `None`, rather than disappearing from the results. `target_path` is an intended destination, and a stored state is a database value; neither alone proves the file remains intact now. Match completion/status with the installed browser's retained Downloads view and the actual file when that distinction is asked. The query follows the [Chromium download-table definitions](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/download_database.cc).

**Firefox downloads / easier GUI:** after preservation, if the relevant browser is already open and viewing it is permitted, open its **Downloads** menu (Firefox on Linux commonly **Ctrl+Shift+Y**) and inspect the named entry's source/address, destination and status without launching the file. Use **History → Manage History** for visits. Firefox download schemas vary, so do not apply Chromium's query to `places.sqlite`. [Firefox shortcuts](https://support.mozilla.org/en-US/kb/keyboard-shortcuts-perform-firefox-tasks-quickly). GUI viewing can write browser state; retain the earlier snapshot and record the action.

🟩 **VERIFY:** Match user/profile, exact visit/download row, UTC conversion, full URL and file path. A database file alone may have missed WAL data, while a logical backup omits deleted-record evidence. A download's source URL, redirect URL, intended target path and completed file are different facts. Schema errors require investigation, not fabricated results.

✍️ **RECORD ANSWER:** Return the requested full URL/domain, downloaded filename/path, time or count. Do not strip query strings or submit only a page title when the URL is requested. State private uncertainty if the available artifact cannot establish completion or authorship.

<a id="mf33"></a>
### MF33 — Trash, original paths, deletion dates and recent-file lists

🟦 **CHECK:** Distinguish a file moved to desktop Trash from an unlinked file and from a “recently used” entry. A Trash record can retain an original path even when its present filename differs.

🟨 **INVESTIGATE:** GUI: open **Trash** in the relevant user's file manager and inspect an item's properties/columns; do not restore or empty it. Default home-trash metadata lives beside the stored files:

~~~bash
read -r -p 'Absolute relevant user home directory: ' target_home
sudo find "$target_home/.local/share/Trash/info" -maxdepth 1 -type f -name '*.trashinfo' -print
read -r -p 'Exact .trashinfo metadata path: ' trash_info
sudo sed -n '1,80p' -- "$trash_info"
~~~

Look for `[Trash Info]`, `Path=` and `DeletionDate=`. `Path` can contain URL percent encoding; decode that field once with Python's `urllib.parse.unquote`. Home Trash normally stores absolute original paths; volume Trash can store a path relative to the top of that filesystem. Identify the mount from `findmnt` before interpreting it. The data counterpart is under the matching `Trash/files/` name. Custom `XDG_DATA_HOME`, separate volumes and `.Trash-UID` or `.Trash/UID` locations require checking the actual user/mount. [Freedesktop Trash specification](https://specifications.freedesktop.org/trash/latest/).

For recent-file clues, inspect that user's existing `.local/share/recently-used.xbel` (or their configured XDG data directory) as XML/text. Read its `href`, application and time fields; a `file://` URI is not identical to a raw filesystem path. Avoid clicking an entry and creating another access record.

🟩 **VERIFY:** Match the metadata entry to its data object and original mount. A Trash `DeletionDate` is the recorded move-to-Trash time and normally lacks a timezone offset; do not claim more precision than the record supports. A recent-file entry suggests recorded application access, not guaranteed file existence now or proof of who created it.

✍️ **RECORD ANSWER:** Submit the original path or deletion time requested, not your working-copy/Trash storage path. Preserve the literal metadata value and any decoding/time assumptions in notes.

<a id="mf34"></a>
### MF34 — Web roots, requested URLs, HTTP results and service log artifacts

🟦 **CHECK:** Use only services installed/referenced by the question. Determine whether you need a configured path, request source, URL, status, user, uploaded filename or timestamp. Configuration and historical requests are different evidence.

🟨 **INVESTIGATE:** For Apache, read its main configuration and the actual included/enabled site files; candidate locations are `/etc/apache2/apache2.conf`, `/etc/apache2/sites-enabled/`, and `/var/log/apache2/`. For nginx, begin at `/etc/nginx/nginx.conf` and follow its `include` directives. A targeted text search helps locate values:

~~~bash
sudo grep -RnE '^[[:space:]]*(DocumentRoot|ServerName|ServerAlias|CustomLog|ErrorLog|LogFormat|Include|root |alias |server_name |access_log |error_log |include )' /etc/apache2 /etc/nginx
~~~

Missing directories are expected for an absent server; do not install it. Follow only effective includes/symlinks before declaring an old disabled site's value active. Apache `Alias` and nginx `alias` can map a URL somewhere other than a site's document root.

For an exact clue in existing access/error logs, including plain and gzip rotations:

~~~bash
read -r -p 'Literal request fragment, IP or filename from the question: ' log_clue
sudo zgrep -nHF -- "$log_clue" /var/log/apache2/*log* /var/log/nginx/*log*
~~~

Limit to the existing service's relevant files if the glob is broad. Read the configured log format before assigning columns. In a common combined HTTP log, look for client address, timestamp with offset, request method/path, status, bytes, referrer and user agent. Proxies and configurable real-IP handling can change which client address is recorded. [Apache log format](https://httpd.apache.org/docs/2.4/logs.html) · [nginx access logging](https://nginx.org/en/docs/http/ngx_http_log_module.html).

For FTP/SFTP questions, inspect the actual service config to learn whether/where transfer logging was enabled, then read its existing records. Possible vsftpd paths include `/var/log/vsftpd.log` and `/var/log/xferlog`; format and fields depend on configuration. SFTP operations are not necessarily logged just because SSH authentication was logged. Do not enable detailed logging now and treat new entries as historical proof.

🟩 **VERIFY:** Preserve the whole matching log line and context. A `GET` request or HTTP `200` does not prove a file executed on the server, and a username in a URL is not an authenticated identity. Correlate a suspected web script with the actual root/alias mapping, file metadata and request record; read the script as text.

✍️ **RECORD ANSWER:** Return the requested full URL/path, client address, status code, transfer filename, log field or configured directory. Do not add a hostname to a relative request path unless the question asks and the virtual-host evidence establishes it.

<a id="mf35"></a>
### MF35 — Samba/NFS shares, usershares, exports and mounts

🟦 **CHECK:** Distinguish **share name**, filesystem path, allowed client/user, current mount and file permissions. A configured share does not prove that a remote client accessed it.

🟨 **INVESTIGATE:** For a required existing Samba installation:

~~~bash
command -v testparm
sudo testparm -s
sudo grep -nE '^\[|^[[:space:]]*(path|valid users|guest ok|read only|include)[[:space:]]*=' /etc/samba/smb.conf
~~~

`testparm` shows parsed configuration; follow includes and inspect the effective section. A `[public]` section name would be the share name; its `path = /srv/...` is the local directory. Those are invented format examples, not assumed values. If the clue involves desktop-created Samba usershares, inspect the existing `/var/lib/samba/usershares/` entries and use installed `net usershare info --long` where permitted; do not create a share to make the command return something. [Samba testparm](https://www.samba.org/samba/docs/current/man-html/testparm.1.html).

For NFS and mounted filesystems:

~~~bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
cat /etc/fstab
sudo cat /etc/exports
sudo exportfs -v
~~~

Run `exportfs` only if installed for an existing NFS role. `fstab` records configured mounts; `findmnt` shows currently mounted filesystems; `exports` and `exportfs -v` distinguish configured/active export information. Use MF08 for the actual local directory's owner/mode/ACL.

🟩 **VERIFY:** Confirm the service, exact share/export section and underlying directory. A guest-enabled flag and filesystem access can interact; do not infer historical access or an effective permission solely from one flag. Do not mount, unmount, alter export options or access a share merely to produce evidence.

✍️ **RECORD ANSWER:** Return the exact share name, local path, allowed client/network or requested option. For a UNC-style question, preserve the required server/share syntax; do not substitute the Linux backing path.

## 7 · Network captures, certificates and optional supplied artifacts

<a id="mf36"></a>
### MF36 — PCAP/PCAPNG: IPs, DNS, HTTP, streams and transferred files

🟦 **CHECK:** Identify the supplied capture, requested time/direction/protocol and answer field. Use the existing capture; a new live capture cannot reconstruct older traffic. Hash the original and open a copy with an installed permitted Wireshark.

🟨 **INVESTIGATE — GUI:** **File → Open** the copy. Use the **display-filter** bar (not capture-filter settings):

| Question clue | Display filter / location |
|---|---|
| An IPv4 address | `ip.addr == 192.0.2.10` (replace the invented example) |
| Exact IPv4 source | `ip.src == 192.0.2.10` |
| IPv6 address | `ipv6.addr == 2001:db8::10` (replace the invented example) |
| Service port in either direction | `tcp.port == 22` or the actual requested port |
| DNS queries | `dns.flags.response == 0`; inspect `dns.qry.name` and the matching response |
| HTTP requests | `http.request`; expand method, Host and Request URI |
| HTTP responses | `http.response`; inspect status and matching request/stream |
| One known TCP stream | `tcp.stream == ACTUAL_STREAM_NUMBER` |
| TLS handshake/server-name clue | `tls.handshake`; inspect the actual available fields, without assuming a hostname is always visible |

Select a relevant packet → **Analyze → Follow → TCP Stream** (or the packet's context menu). Check both endpoints and direction. Choose the appropriate text/hex representation; display dots can stand for nonprintable bytes. **Statistics → Endpoints / Conversations** helps with endpoint counts and direction. The displayed Time column may be relative; use **View → Time Display Format** to choose the required absolute/UTC/epoch representation. [Following streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) · [time formats](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkTimeFormatsSection.html).

Terminal option for an installed `tshark`:

~~~bash
read -r -p 'Absolute capture-copy path: ' capture_file
tshark -r "$capture_file" -Y 'dns.flags.response == 0' -T fields -e frame.number -e frame.time_epoch -e ip.src -e ipv6.src -e dns.qry.name
tshark -r "$capture_file" -Y 'http.request' -T fields -e frame.number -e frame.time_epoch -e ip.src -e ipv6.src -e http.request.method -e http.host -e http.request.uri
~~~

`-r` reads a file and `-Y` is a display filter. A blank protocol field can mean the packet does not contain that layer or the dissector lacks evidence; it is not an empty answer. If only `tcpdump` is installed, `tcpdump -nn -r "$capture_file"` gives a simpler offline packet view.

For an explicitly requested transferred file, use **File → Export Objects → the applicable protocol**, select the correct object and save to a new private path. Then identify/hash that exported file. A pasted ASCII stream containing headers and both directions is not necessarily the transferred file's original bytes. TLS/HTTPS payloads require the authorized session secrets and suitable capture; a server private key alone is not a universal decryption method. [Wireshark export](https://www.wireshark.org/docs/wsug_html_chunked/ChIOExportSection.html).

🟩 **VERIFY:** Record packet number, timestamp/zone, endpoints, direction, stream and exact field. A DNS query does not prove successful resolution; a TCP connection does not prove a file transfer; TLS metadata does not reveal encrypted contents. Captures can be truncated, missing packets or missing the beginning of a stream. For counts, distinguish all captured packets from currently displayed packets.

✍️ **RECORD ANSWER:** Return the exact requested IP, port, DNS name, full URL, stream/packet number, plaintext or exported-file digest. Do not confuse the client's ephemeral source port with the server's destination service port.

<a id="mf37"></a>
### MF37 — Certificate identity, validity, fingerprint and public-key evidence

🟦 **CHECK:** Determine whether the question asks for the certificate's subject/issuer, SAN hostname, serial, expiry, certificate fingerprint, public-key fingerprint or the whole file's hash. They are different outputs.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Absolute certificate path: ' certificate_file
openssl x509 -in "$certificate_file" -noout -subject -issuer -serial -dates -fingerprint -sha256
openssl x509 -in "$certificate_file" -noout -ext subjectAltName
~~~

For a DER certificate, add `-inform DER` to each command. On versions lacking `-ext`, use `openssl x509 -in "$certificate_file" -noout -text` and read the SAN section. A PEM bundle can contain multiple certificates; identify the requested one instead of assuming the first is the leaf. For a supplied public SSH key, use MF21's `ssh-keygen -lf` procedure. Do not disclose or extract unrelated private-key material.

If a supplied CA file and certificate chain must be validated, `openssl verify -CAfile '/absolute/path/to/supplied-ca.pem' "$certificate_file"` checks against that stated trust material; it does not establish trust in an arbitrary self-signed CA. [OpenSSL x509](https://docs.openssl.org/3.0/man1/openssl-x509/) · [verify](https://docs.openssl.org/3.0/man1/openssl-verify/).

🟩 **VERIFY:** Preserve the output field and fingerprint algorithm. A certificate fingerprint hashes its DER certificate representation; it need not equal the hash of a text PEM file containing headers and whitespace. An issuer name can be copied; signature/chain validation is a separate operation. Expiry comparison depends on the actual comparison time.

✍️ **RECORD ANSWER:** Return the requested value with the required colon separators, hex case, timezone or hostname. A Subject CN does not substitute for a requested SAN value.

<a id="mf38"></a>
### MF38 — Optional: a supplied disk image, partition offset and inode

🟦 **CHECK:** Use this only when the question supplies a disk/filesystem image and the required permitted tool is already available. Do not image the live VM or mount its active system disk merely because this card exists. Hash and preserve the supplied artifact; perform queries on the copy.

🟨 **INVESTIGATE:** The Sleuth Kit can inspect supported images without mounting them. Use `command -v mmls fls fsstat icat` first. Read the supplied image/acquisition notes for its **logical sector size in bytes**; `512` and `4096` are examples, not values to guess. Some image formats store this value, while raw images may not. The commands below explicitly use the established value consistently; if it is unknown, record that collection-detail blocker before assuming an offset. For a supplied whole-disk image:

~~~bash
read -r -p 'Absolute supplied image-copy path: ' disk_image
read -r -p 'Established logical sector size in bytes: ' sector_size
mmls -b "$sector_size" "$disk_image"
~~~

Read the partition table and its **sector units**. Copy the actual start sector for the relevant filesystem; do not convert to byte offset unless a different tool explicitly asks for bytes.

~~~bash
read -r -p 'Filesystem start sector from mmls: ' start_sector
fsstat -b "$sector_size" -o "$start_sector" "$disk_image"
fls -b "$sector_size" -o "$start_sector" -r -p "$disk_image"
~~~

A standalone filesystem image may begin at sector zero and have no partition table; verify its format rather than inventing a partition. `fls` entries include metadata/inode identifiers and paths. To inspect a named inode's data with `icat`, save it as a **new file in the private MF03 directory**, guarding that the folder exists:

~~~bash
read -r -p 'Exact inode/metadata identifier shown by fls: ' evidence_inode
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && recovered_file=$(mktemp "$evidence_dir/inode.XXXXXX"); then
    if icat -b "$sector_size" -o "$start_sector" "$disk_image" "$evidence_inode" > "$recovered_file"; then
        file -- "$recovered_file"
        sha256sum -- "$recovered_file"
        printf 'Extracted copy: %s\n' "$recovered_file"
    else
        printf 'Extraction failed; the output may be partial. Keep the error; do not use it as verified evidence.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no extraction was performed.\n'
fi
~~~

🟩 **VERIFY:** Match image hash, filesystem/partition, sector size, offset, inode and intended path. Add `-r` to the `icat` command only when attempting recovery of the selected deleted entry. `fls -r` does not recursively traverse deleted directories; a missing path is not proof that no recoverable object exists. Recovery may be incomplete or content already overwritten. [mmls](https://www.sleuthkit.org/sleuthkit/man/mmls.html) · [fsstat](https://www.sleuthkit.org/sleuthkit/man/fsstat.html) · [fls](https://www.sleuthkit.org/sleuthkit/man/fls.html) · [icat](https://www.sleuthkit.org/sleuthkit/man/icat.html).

✍️ **RECORD ANSWER:** Return the requested original path, inode, partition offset or extracted content/hash. Do not report the private extraction filename as the original filename, or confuse sector and byte offsets.

<a id="mf39"></a>
### MF39 — Optional: deleted files and surviving open file descriptors

🟦 **CHECK:** Distinguish Trash (MF33), a deleted pathname still held open by a running process, and recoverable data in a supplied disk image (MF38). **Do not stop/restart the relevant process** before inspecting an open-file clue.

🟨 **INVESTIGATE:** With installed `lsof`:

~~~bash
sudo lsof +L1
~~~

Find the relevant row and record command, PID, user, file-descriptor number, device, inode, link count and pathname. For the **specific** process/file descriptor:

~~~bash
read -r -p 'PID from the relevant lsof row: ' target_pid
read -r -p 'Numeric file descriptor only, without r/w suffix: ' target_fd
ps -p "$target_pid" -o pid,lstart,args
sudo readlink -- "/proc/$target_pid/fd/$target_fd"
sudo stat -L -- "/proc/$target_pid/fd/$target_fd"
~~~

Only if it is a regular file, the question requires content, and collection is permitted, preserve it into a new private file before it closes:

~~~bash
if [ -n "${evidence_dir:-}" ] && [ -d "$evidence_dir" ] && recovered_file=$(mktemp "$evidence_dir/open-file.XXXXXX"); then
    if sudo test -f "/proc/$target_pid/fd/$target_fd" && sudo cat "/proc/$target_pid/fd/$target_fd" > "$recovered_file"; then
        file -- "$recovered_file"
        sha256sum -- "$recovered_file"
        printf 'Collected copy: %s\n' "$recovered_file"
    else
        printf 'Not a readable regular file, or collection failed; do not treat partial output as complete.\n'
    fi
else
    printf 'Set up the private MF03 working directory first; no copy was performed.\n'
fi
~~~

Do not read arbitrary pipes, sockets or devices through file descriptors; that can block or affect data flow. An active regular file can change during copying; record time, size and the process context. A deleted executable is also covered by MF28's `/proc/PID/exe` check. [proc file descriptors](https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html).

🟩 **VERIFY:** Confirm the PID/start time and descriptor still identify the same object. Check content/type against the clue. A new recovery file does not retain every original filesystem attribute. If data is no longer open, do not install recovery tools onto or run `fsck` against the live target filesystem; continued writes can overwrite deleted data. Use an explicitly supplied image/approved recovery workflow instead.

✍️ **RECORD ANSWER:** Return the original recorded pathname, inode, process or recovered content requested. Keep `(deleted)` as an observed state in notes; include it in the submitted path only if the prompt expects the displayed link text.

<a id="mf40"></a>
### MF40 — Optional: a supplied memory dump and Volatility

🟦 **CHECK:** Use this branch only for a supplied memory artifact and an approved existing Volatility installation. Memory analysis is a separate task; installing a kernel acquisition module or taking a live dump is not part of this default guide.

🟨 **INVESTIGATE:** Hash the artifact, record its acquisition context if supplied, and locate the actual trusted `vol.py` or installed `vol` command. For an existing Volatility 3 checkout:

~~~bash
read -r -p 'Absolute approved Volatility 3 vol.py path: ' volatility_tool
read -r -p 'Absolute supplied memory-copy path: ' memory_image
python3 "$volatility_tool" --help
python3 "$volatility_tool" -f "$memory_image" banners
~~~

Use the plugin names listed by that installed release. Its Linux tutorial uses `linux.pslist` for process identity/parents, `linux.pstree` for ancestry and `linux.bash` for possible shell-history artifacts. Once the correct matching Linux symbol table is available, a process query is:

~~~bash
python3 "$volatility_tool" -f "$memory_image" linux.pslist
~~~

If requirements/symbols fail, stop and record the exact missing layer/symbol requirement. Linux analysis needs the dump's matching kernel symbols; `uname -r` on your analysis machine does not identify the dumped kernel. A dump may contain more than one banner string, so a string alone does not establish the correct symbol choice. [Volatility 3 Linux tutorial](https://volatility3.readthedocs.io/en/stable/getting-started-linux-tutorial.html).

🟩 **VERIFY:** Correlate process IDs, parent IDs, names, credentials, command lines and acquisition time using the actual available plugins. A string found somewhere in memory can be stale or unrelated. An empty/failed plugin result is not proof that a process did not exist. Volatility analysis does not provide the acquisition step.

✍️ **RECORD ANSWER:** Submit the specific dump-derived PID, parent, command, user or artifact requested. Keep it distinct from live-process output on the current Mint machine.

## 8 · Verify the answer and return to the image workflow

<a id="mf41"></a>
### MF41 — Final answer check, no-result troubleshooting and handoff

🟦 **CHECK:** Re-read the whole prompt and compare it with the exact evidence. Confirm which object/time it names and whether the answer asks for a path, parent directory, name, numeric ID, bytes, digest, timestamp, port or decoded text.

🟨 **INVESTIGATE:** Use this final correction table before changing a candidate answer:

| Symptom | Concrete check |
|---|---|
| Correct-looking value, no score change | Reopen the original question file; verify marker, spelling/case, spaces, units, exact filename/location and save. Then inspect the normal Scoring Report refresh. |
| Empty search | Confirm directory, user, hidden files, `-xdev` mount boundary and permission errors. Search one justified wider scope. |
| Empty log/history | Check journal versus text logs, `.1` and `.gz` rotations, user/boot/timezone/retention and whether the event type was ever recorded. |
| Wrong-looking date | Distinguish seconds/milliseconds/microseconds, 1970 versus 1601 epoch, local versus UTC, and file ctime versus birth. |
| Decode fails or yields partial text | Preserve input; verify representation, padding, byte encoding, operation order, key and exact variant. Do not discard errors or execute output. |
| Hash mismatch | Confirm original versus extracted file, algorithm, newline/encoding and whether the object changed during collection. |
| Browser rows missing | Verify profile/packaging, retained range, WAL-consistent snapshot and schema; a 100-row preview is not complete coverage. |
| Command not found | Use the equivalent below or record the missing capability. Installing a package does not make an absent historical artifact appear. |
| Multiple plausible candidates | Correlate the named clue/time with a second artifact; do not choose purely because a name looks suspicious. |

🟩 **VERIFY:** Each submitted answer has a reproducible evidence source. Every unanswered item has a concrete blocker or next search. Keep original artifacts until all relevant questions and permitted preservation are finished. Tell the teammate doing hardening which evidence can now be changed and which still needs protection.

✍️ **RECORD ANSWER:** Save only the requested answer in the original question file; keep investigative reasoning and private data in the private worksheet. Reopen it and verify scoring. A general handbook cannot determine hidden scoring values or guarantee that every artifact needed by a question is retained.

## Tool availability — use the installed equivalent first

These are **lookups, not an installation checklist**. Check `command -v TOOL` and `TOOL --help`. Package names/versions can differ between the Ubuntu base and LMDE; inspect `apt-cache policy PACKAGE` and the allowed sources before any permitted installation. Avoid running package changes while another package manager is active.

| Needed capability | Usually available route / optional package | Fallback or limit |
|---|---|---|
| Paths, metadata, hex, hashes | `find`, `stat`, `od`, `sha256sum` (`findutils`, `coreutils`) | Use these before seeking a graphical forensic suite |
| Actual file type | `file` (`file`) | `od` for exact bytes; signatures need interpretation |
| Strings / ELF headers | `strings`, `readelf` (`binutils`) | Plain text/hex inspection; no executable launch |
| JSON/Base64/URL/cipher math | `python3` standard library | Approved offline CyberChef; no paste into a shell |
| Journal | `journalctl` (`systemd`) | Existing text logs; no retroactive logging |
| ACL / capability | `getfacl` (`acl`), `getcap` (`libcap2-bin`) | Ordinary mode does not reveal the missing extended property |
| Open-file/process evidence | `ss`, `ps`, `/proc`; optional `lsof` | Current state only; historical evidence needs logs/captures |
| SQLite | Python 3 `sqlite3`; optional `sqlite3` CLI | Preserve WAL handling; do not use a live DB-only copy |
| Archives | `tar`, `gzip`; optional `unzip`, installed `7z` or `7zz` | Check the format's support and list members before extraction |
| Document/media metadata | `exiftool` (`libimage-exiftool-perl`), Poppler `pdfinfo`/`pdftotext` (`poppler-utils`) | File Properties may expose only some metadata |
| PCAP | Installed Wireshark / `tshark`; optional `tcpdump` | Offline file reading, no new capture unless the task explicitly needs it |
| QR / audio / stego | Optional `zbarimg` (`zbar-tools`), Audacity, Steghide, approved zsteg | Only for a matching clue; tool support is format-specific |
| Existing audit records | Optional `ausearch` (`auditd` package) | No records means no retrospective audit trail |
| Supplied disk image | Approved Sleuth Kit / `sleuthkit` | Do not repair/mount/write the live source to investigate it |
| Supplied memory image | Approved Volatility 3 plus correct symbols | Not preinstalled by assumption; memory acquisition is separate |

## Sources and scope

The procedures are based on vendor/project documentation and distribution manuals. They teach methods rather than reproducing current or past competition answers. Use the installed command's manual/version when it differs from an online manual. The current [CyberPatriot rules](https://www.uscyberpatriot.org/rules-book/) and image instructions govern what resources and tools are permitted.

- **Mint and desktop behavior:** [Mint editions](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html), [LMDE](https://linuxmint.com/download_lmde.php), [Mint Update Manager](https://github.com/linuxmint/mintupdate), [Nemo](https://github.com/linuxmint/nemo), [Autostart specification](https://specifications.freedesktop.org/autostart/latest/), [Trash specification](https://specifications.freedesktop.org/trash/latest/).
- **Files, processes and logs:** [Debian packaged manuals](https://manpages.debian.org/), [Linux man-pages](https://man7.org/linux/man-pages/), [systemd journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html), [Bash history](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html).
- **Decoding and cryptography:** [GCHQ CyberChef](https://github.com/gchq/CyberChef), [Python standard library](https://docs.python.org/3/library/), [GnuPG manual](https://gnupg.org/documentation/manuals/gnupg/), [OpenSSL 3 commands](https://docs.openssl.org/3.0/man1/).
- **Browser evidence:** [SQLite WAL](https://www.sqlite.org/wal.html), [SQLite backup](https://www.sqlite.org/backup.html), [Python backup API](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup), [Mozilla PRTime](https://firefox-source-docs.mozilla.org/nspr/reference/prtime.html), [Chromium history implementation](https://chromium.googlesource.com/chromium/src/+/HEAD/components/history/core/browser/history_database.h).
- **Specialized evidence:** [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), [ExifTool](https://exiftool.org/), [Audacity spectrogram](https://manual.audacityteam.org/man/spectrogram_view.html), [Steghide supported formats](https://steghide.sourceforge.net/index.php), [zsteg](https://github.com/zed-0xff/zsteg), [Sleuth Kit manuals](https://www.sleuthkit.org/sleuthkit/man/), [Volatility Linux tutorial](https://volatility3.readthedocs.io/en/stable/getting-started-linux-tutorial.html).

Once the necessary answers/evidence are preserved, continue the [Mint hardening guide](linux-mint.md) at the current elapsed time. The forensic reference is available whenever another clue appears.
