# Debian — complete forensic-question guide

**Read the question, find its evidence, verify the exact value, and save the requested answer.** This guide contains the full workflow for a Debian image; keep it open beside the question files and Scoring Report. Use **Ctrl+F** or the question finder below. The commands target **Debian 12 (bookworm)** and common GNU tools; check the installed version and tool availability before using an optional feature on another release.

These are representative investigation methods, **not a list of hidden questions, predicted points, or answers from a competition image**. All worked ciphertexts, names, addresses and dates are synthetic practice examples. The actual question and current round rules decide what applies. Return to the [Debian hardening guide](debian.md) after preserving or answering the relevant evidence.

## How to fit forensics into the four-hour image session

| When | Do this | Move-on rule |
|---|---|---|
| First few minutes | Read **every** question and its required answer format; identify files, users, processes and logs that hardening could change. | Preserve the named evidence before deletion, password resets, package updates or a restart. |
| Before changing a live process/service | Capture its PID, executable, command, sockets and collection time using [DF29–DF30](#df29). | A process can disappear; a reboot cannot recreate its old live state. |
| First investigation pass | Solve direct file/path/hash/configuration questions, then use the clue index for logs or decoding. | Spend about 5–10 minutes on a question before recording the blocker and moving to another useful task. |
| During the rest of the session | Return to unresolved questions with a narrower clue. | Do only the relevant cards; this is a lookup reference, not a mandatory 44-card pass. |
| Final verification window | Reopen each answered file, check the exact text and save location, and inspect the Scoring Report. | Preserve the hardening guide's final **3:30–4:00** verification/recovery time. There is no second four-hour timer. |

**Symbols:** 🟦 **CHECK** = identify the requested fact · 🟨 **INVESTIGATE** = collect the specific evidence · 🟩 **VERIFY** = interpret and corroborate it · ✍️ **RECORD ANSWER** = enter only the requested value in the question's actual format.

## Question finder

| Words in the question | Start here |
|---|---|
| How do I answer/save? No points? | [DF01 submission](#df01), [DF44 final troubleshooting](#df44) |
| Exact file, hidden file, directory, parent, extension, symlink | [DF04 search](#df04), [DF05 links and unusual names](#df05), [DF08 real file type](#df08) |
| UID/GID, deleted user, owner, permission, SUID, ACL, capability | [DF06 ownership](#df06), [DF07 permissions](#df07), [DF23 identities](#df23) |
| First bytes, ELF, magic, architecture, strings, insecure C function | [DF08 bytes](#df08), [DF09 static inspection](#df09) |
| Created, modified, accessed, timestamp, epoch, time zone, timeline | [DF10 file time](#df10), [DF25 journal](#df25), [DF43 correlate events](#df43) |
| MD5, SHA-1, SHA-256, RIPEMD160, hash, checksum | [DF11 file/text hashes](#df11), [DF42 supplied password-hash exercise](#df42) |
| Base64, Base64URL, layers, ROT13, backwards, Caesar, Atbash | [DF12 choose a transform](#df12), [DF13 Base64](#df13), [DF15 substitution/reversal](#df15) |
| Hex, binary, decimal, octal, URL, HTML, Unicode | [DF14 text encodings](#df14) |
| Affine, Vigenère, keyword, XOR, pad, ROT47, Morse, JWT | [DF16 keyed ciphers](#df16), [DF17 XOR](#df17), [DF18 other puzzle families](#df18) |
| ZIP, 7z, tar, gzip, archive password, GPG, AES, OpenSSL | [DF19 archives](#df19), [DF20 encryption](#df20) |
| EXIF, author, PDF, Office, hidden image/audio, spectrogram, LSB | [DF21 metadata/documents](#df21), [DF22 media/steganography](#df22) |
| User, sudo, UID 0, authorized_keys, SSH fingerprint | [DF23 accounts and keys](#df23) |
| SSH login, source IP, failed/successful, sudo, rotated logs | [DF24 authentication](#df24), [DF25 journal](#df25), [DF26 history/audit](#df26) |
| Cron, timer, service, startup, `.desktop`, persistence | [DF27 cron](#df27), [DF28 systemd/desktop startup](#df28) |
| PID, PPID, command line, process path, deleted executable | [DF29 process](#df29), [DF39 deleted but open](#df39) |
| Port, listener, netcat, source/destination address, route, DNS | [DF30 connections](#df30), [DF31 network configuration](#df31) |
| Package version, installed by, APT, dpkg, repository, Flatpak | [DF32 package history](#df32) |
| Apache, Nginx, web root, request, status, FTP, DNS/DHCP config | [DF33 service evidence](#df33) |
| Samba, share name, NFS, mount, allowed user | [DF34 shares](#df34) |
| Browser, URL, download, Firefox, Chromium, SQLite | [DF35 browser databases](#df35) |
| PCAP, Wireshark, packet, stream, HTTP, DNS, transferred file | [DF36 packet fields](#df36), [DF37 streams/objects](#df37) |
| Certificate, subject, issuer, serial, public key, fingerprint | [DF38 certificates](#df38) |
| Trash, deleted file, disk image, inode, partition, memory dump | [DF39 live deleted files](#df39), [DF40 disk images](#df40), [DF41 memory](#df41) |

## Copy/paste rules — read once

- Open **Terminal** from the application menu. **Ctrl+Shift+V** pastes in most terminals. GNOME, Xfce and other Debian desktops differ; the terminal methods work without a particular file manager.
- Run **one code block at a time**, after reading its condition. `bash` blocks go into the terminal. Python blocks inside a `python3 ... <<'PY'` command are part of that complete terminal block; do not paste only the middle.
- `read -r -p` asks for an actual value. Paste the full path **without surrounding quote marks** at that prompt. Paths inside commands are quoted so spaces are preserved. Replace uppercase placeholders in any literal example before running it.
- A command that says **Permission denied**, **command not found**, **no such file**, or **invalid input** did not establish that evidence is absent. Record the error and use the listed fallback. Do not hide all errors with `2>/dev/null` during your first search.
- `sudo` is for authorized access to protected evidence. It asks for your current password and displays no characters as you type. If the image provides root access instead, use that authorized path and omit the leading `sudo`; do not grant yourself a new privilege to investigate.
- Inspect original metadata before reading/copying. Live reads can update access times; `sudo`, tools and applications can add logs or state. A working copy is useful, but these steps are **not a write-blocked forensic disk acquisition**.
- Do not run a suspicious executable, source an unknown shell file, paste decoded text as a command, enable macros, or open a suspicious link. Prefer text/hex inspection and an already approved viewer on a working copy.
- The only routine writes below are **private notes, new working copies, decoded outputs, and the requested answer file**. Do not delete evidence, stop services, clear logs, reset accounts, or reboot to solve an investigation question.

## 1 · Start, preserve, and submit

<a id="df01"></a>
### DF01 — Read the actual question and save the answer correctly

🟦 **CHECK:** Open every desktop file labeled **Scored Questions**, **Forensics Questions**, or similar. Read the whole prompt, including examples of the required format. Record whether it asks for a basename, full path, directory, username, UID, timestamp, source IP, port, plaintext or hash. These are different answers. Follow the current [CyberPatriot rules](https://www.uscyberpatriot.org/rules-book/) for permitted resources; the actual question file determines the answer location and spelling/format requirements.

🟨 **INVESTIGATE:** Double-click a question to open its text editor. If there is no desktop icon, open Home → Desktop, or locate the configured desktop directory:

~~~bash
command -v xdg-user-dir
xdg-user-dir DESKTOP
~~~

Use the displayed path in the next prompt; if `xdg-user-dir` is missing, use the actual directory shown in the file manager.

~~~bash
read -r -p 'Desktop or question folder: ' question_dir
find "$question_dir" -maxdepth 2 -type f \( -iname '*forensic*' -o -iname '*scored*' -o -iname '*question*' \) -print
read -r -p 'Full path to the actual question file: ' question_file
sed -n '1,160l' -- "$question_file"
~~~

The last command shows text and otherwise hidden line endings. For editing, open that **same file** in the supplied text editor, or run `nano "$question_file"` when nano is installed. Find the actual answer marker; many questions use `ANSWER:`, but keep whatever structure this file specifies. Add the answer only in its requested place. **Ctrl+O → Enter → Ctrl+X** saves/exits nano; a graphical editor usually saves with **Ctrl+S**. Preserve the filename and extension.

🟩 **VERIFY:** Reopen the question file and inspect the answer. Check letter case, punctuation, spaces, slash direction, units and leading zeros. Refresh the Scoring Report using its normal interface; do not inspect or alter scoring-engine internals. The report may update after a delay, and absence of a point change alone does not identify the error.

✍️ **RECORD ANSWER:** Submit the actual requested value, not your notes or a command. **Synthetic example:** a request for the directory containing `/home/example/Music/tone.wav` needs `/home/example/Music`, not `tone.wav`. Keep supporting evidence privately:

| Question/file | Requested fact/format | Source path or log record | Exact command/filter | Evidence + time zone | Submitted value | Verified/saved/status |
|---|---|---|---|---|---|---|
| Fill locally | Fill locally | Fill locally | Fill locally | Fill locally | Fill locally | Fill locally |

<a id="df02"></a>
### DF02 — Identify Debian, find tools, and create private working space

🟦 **CHECK:** Identify the installed release and desktop. A missing optional utility is a tooling limitation, not a forensic answer. Do this setup before a card writes to `$case_dir`.

🟨 **INVESTIGATE:**

~~~bash
cat /etc/os-release
printf 'Desktop: %s\n' "$XDG_CURRENT_DESKTOP"
id
date --iso-8601=seconds
date -u --iso-8601=seconds
builtin type -a sudo find stat sha256sum python3
umask 077
if case_dir=$(mktemp -d "$HOME/forensics-notes.XXXXXX"); then
    printf 'Private working folder: %s\n' "$case_dir"
else
    unset case_dir
    printf 'Working-folder creation failed. Stop output-writing steps until this is resolved.\n'
fi
~~~

Keep this terminal open and record the folder path. If you reopen it, run `read -r -p 'Existing private working folder: ' case_dir` and `test -d "$case_dir"` before continuing. Do not assume variables survive a new shell. If a command name resolves first to an unexplained alias/function or an executable in an unexpected writable directory, investigate that override before trusting its output.

| Need | Check availability | Package/reference when a permitted install is actually necessary |
|---|---|---|
| Core search/hash/bytes | `command -v find stat sha256sum od base64` | `findutils`, `coreutils`; normally already present |
| File signature / readable strings / ELF | `command -v file strings readelf` | `file`, `binutils` |
| ACLs / capabilities / open files | `command -v getfacl getcap lsof` | `acl`, `libcap2-bin`, `lsof` |
| Decode / SQLite backup | `command -v python3 sqlite3` | `python3`, `sqlite3`; Python's SQLite module may already suffice |
| Archive listing | `command -v unzip tar 7z 7zz` | `unzip`, `tar`; 7-Zip package/executable varies by release |
| Metadata / PDF | `command -v exiftool pdfinfo pdftotext` | `libimage-exiftool-perl`, `poppler-utils` |
| Capture analysis | `command -v wireshark tshark tcpdump` | `wireshark`, `tshark`, `tcpdump` |
| Supplied disk/memory exercise | `command -v mmls fls icat` | `sleuthkit`; Volatility requires a separately approved installation/symbols |

Do not paste a bulk install command. First preserve any package-history evidence; use an already installed alternative where possible. Only if permitted and needed, install the **one verified package** through the trusted configured Debian repositories when no package manager is already working. That installation changes logs and disk state.

🟩 **VERIFY:** The release matches the guide's assumed commands, the tools you need resolve to trusted installed executables, and `$case_dir` names a new private directory. For a protected file, lack of privilege is a blocker; do not call it “not found.”

✍️ **RECORD ANSWER:** Setup normally produces no scored answer. Record release, collection time/time zone, tool/version if relevant, and the notes-folder path so later evidence remains attributable.

<a id="df03"></a>
### DF03 — Preserve a named regular file before examining its contents

🟦 **CHECK:** Decide whether the question asks about the **original file's metadata**, its bytes, or live activity. Inspect metadata first. Use [DF05](#df05) for symlinks and [DF35](#df35) for a live SQLite database; a simple copy is not a consistent database snapshot.

🟨 **INVESTIGATE:** Set the exact path from the prompt. This procedure is for one existing **regular file**; do not use it on `/proc`, a device, FIFO, socket, directory or changing database.

~~~bash
read -r -p 'Full path to the named regular file: ' evidence_file
sudo stat --printf='path=%N\ntype=%F\nsize=%s\nUID=%u GID=%g\nmode=%a inode=%i\nmtime=%y\nctime=%z\natime=%x\nbirth=%w\n' -- "$evidence_file"
sudo file -- "$evidence_file"
~~~

Record that output. If it is the intended ordinary file, create a uniquely named working directory and a byte copy. `sudo cat` reads the source; the ordinary shell writes the private copy. The copy deliberately does not claim to preserve original ownership or birth time.

~~~bash
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && work_dir=$(mktemp -d "$case_dir/file.XXXXXX"); then
sudo sha256sum -- "$evidence_file" | tee "$work_dir/source-before.sha256"
sudo cat -- "$evidence_file" > "$work_dir/evidence-copy"
sudo sha256sum -- "$evidence_file" | tee "$work_dir/source-after.sha256"
sha256sum -- "$work_dir/evidence-copy"
printf 'Working copy: %s\n' "$work_dir/evidence-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

🟩 **VERIFY:** The three **digest values** must match; their filenames differ. If the source changed or copying failed, preserve the error and do not label the copy consistent. A matching hash establishes identical copied bytes at those reads; it does not prove authenticity or preserve all filesystem metadata. Keep the recorded original path and metadata. [GNU checksum tools](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html).

✍️ **RECORD ANSWER:** Use the original file's requested value. The new `evidence-copy` path, new owner and copy creation time are not answers about the original artifact.

## 2 · Files, ownership, bytes and time

<a id="df04"></a>
### DF04 — Find a file and return the correct file or parent path

🟦 **CHECK:** Extract the clue: exact name, partial name, extension, directory, size or content. A media file can have a misleading extension; use [DF08](#df08) when a filename search fails.

🟨 **INVESTIGATE:** In GNOME Files or Thunar, open the named folder, use search, and press **Ctrl+H** to show dotfiles. Terminal search starts narrowly and includes hidden files automatically:

~~~bash
read -r -p 'Folder to search first: ' search_root
read -r -p 'Filename pattern, for example *.mp3 or *clue*: ' name_pattern
sudo find "$search_root" -type f -iname "$name_pattern" -print
~~~

If the initial folder is exhausted, search only the next plausible roots (`/home`, `/srv`, `/opt`, `/tmp`, `/var/tmp`) that exist. Check `findmnt` before a full filesystem search. `-xdev` limits crossing filesystem boundaries and can therefore miss a separately mounted `/home`; investigate that mount separately. Avoid relying on a stale `locate` index or rebuilding it merely for this question.

For a confirmed candidate:

~~~bash
read -r -p 'Full path to the matching file: ' evidence_file
ls -ld -- "$evidence_file"
dirname -- "$evidence_file"
basename -- "$evidence_file"
~~~

🟩 **VERIFY:** Inspect the candidate's actual type/content and compare the entire clue. Several matching extensions do not establish which one is relevant. Keep case exactly as stored. A relative path depends on your current directory; prefer the question's requested absolute path.

✍️ **RECORD ANSWER:** Copy **one** requested item: full file path, basename, or parent directory. Do not submit all three. [GNU find manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html).

<a id="df05"></a>
### DF05 — Distinguish a symlink, its target, and an unusual filename

🟦 **CHECK:** Does the question ask where a link points, which file is linked, or the literal filename? Spaces, a leading `-`, and embedded newlines can make a displayed name ambiguous.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Full path to the suspicious entry: ' evidence_file
ls -ld -- "$evidence_file"
stat --printf='%N\ntype=%F inode=%i\n' -- "$evidence_file"
readlink -- "$evidence_file"
readlink -e -- "$evidence_file"
namei -l -- "$evidence_file"
~~~

`readlink` prints the link's stored target, which can be relative. `readlink -e` resolves a path only when all components exist; no output/error can mean a broken link. `stat` without `-L` describes the link, while `stat -L` describes the followed target. For a strange directory listing, `ls -lb -- '/EXACT/DIRECTORY'` exposes escaped characters; for a NUL-safe machine-readable name list use `find '/EXACT/DIRECTORY' -maxdepth 1 -print0` with a tool that understands NUL separators.

🟩 **VERIFY:** Check the requested object rather than silently replacing a link path with its canonical target. A hard link shares a filesystem/device and inode with another name; a symlink has its own inode. `ls -i` numbers alone are not comparable across filesystems. [GNU readlink](https://www.gnu.org/software/coreutils/manual/html_node/readlink-invocation.html).

✍️ **RECORD ANSWER:** Return the stored target, resolved path or literal name as requested. If the question's format cannot express a newline-containing name, retain the exact bytes in private notes and recheck its stated answer convention.

<a id="df06"></a>
### DF06 — Identify numeric UID/GID and an orphaned owner

🟦 **CHECK:** Distinguish **file owner**, **username**, **UID**, **group**, and the **person who performed an action**. File ownership alone does not identify an attacker or prove who created the file.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Full path to the file: ' evidence_file
sudo stat -c 'path=%n UID=%u owner=%U GID=%g group=%G' -- "$evidence_file"
ls -ln -- "$evidence_file"
read -r -p 'Numeric UID from the question or stat: ' target_uid
getent passwd "$target_uid"
~~~

For “find the file owned by UID N,” search the named location:

~~~bash
read -r -p 'Search root named by the question: ' search_root
sudo find "$search_root" -uid "$target_uid" -printf '%u %U %g %G %p\n'
~~~

For the specific clue “owned by a nonexistent user,” use `sudo find "$search_root" -nouser -ls`. A missing name-service lookup is evidence of no currently resolved name; directory-service/network failures can also affect resolution. `/etc/passwd` is the local database, whereas `getent passwd` uses the configured name services.

🟩 **VERIFY:** Read the candidate's numeric UID back and check the current account lookup. An account deleted earlier may leave its numeric ownership behind. Do not `chown` or recreate an account before answering. [Debian getent](https://manpages.debian.org/bookworm/manpages/getent.1.en.html).

✍️ **RECORD ANSWER:** Submit the numeric UID if asked for a UID, the exact username if resolved and requested, or the full original file path if asked which file has that owner.

<a id="df07"></a>
### DF07 — Read permission mode, ACL, SUID/SGID and capabilities

🟦 **CHECK:** Identify which property the prompt names: ordinary mode (`640`), special bits (`4755`), effective ACL, owner, or capability such as `cap_net_bind_service`. They are separate mechanisms.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Full path to the file or directory: ' evidence_file
stat -c 'path=%n symbolic=%A octal=%a UID=%u GID=%g' -- "$evidence_file"
namei -l -- "$evidence_file"
getfacl -p -- "$evidence_file"
getcap -v "$evidence_file"
~~~

Run the optional last two commands only if installed. In an ACL, a `mask::` entry limits named-user and group-class permissions; an `#effective:` comment can expose that restriction. Uppercase `S`/`T` in symbolic mode means the special bit exists without the corresponding execute bit. To locate special-bit files within the requested root:

~~~bash
read -r -p 'Search root from the question: ' search_root
sudo find "$search_root" -xdev -type f -perm /6000 -printf '%m %u %p\n'
~~~

🟩 **VERIFY:** Confirm the exact candidate and the needed parent-directory traversal rights. SUID being present is not automatically malicious; required packaged programs may use it. Do not run the executable to test privilege and do not change permissions during evidence collection. [Debian getfacl](https://manpages.debian.org/bookworm/acl/getfacl.1.en.html) · [getcap](https://manpages.debian.org/bookworm/libcap2-bin/getcap.8.en.html).

✍️ **RECORD ANSWER:** Return the requested numeric mode, capability string, ACL entry or path, including special bits when the question asks for the full mode.

<a id="df08"></a>
### DF08 — Identify the real file type, first bytes and ELF architecture

🟦 **CHECK:** “First five bytes” means bytes at offsets **0–4**, not a five-letter name or the first five printable characters. The extension is only a clue.

🟨 **INVESTIGATE:** Use a preserved working copy where appropriate:

~~~bash
read -r -p 'Full path to the file/copy: ' evidence_file
file -- "$evidence_file"
od -An -v -tx1 -N16 -- "$evidence_file"
od -An -v -tx1 -N5 -- "$evidence_file"
~~~

| Opening bytes | Possible interpretation to verify |
|---|---|
| `7f 45 4c 46` | ELF; fifth byte `01` means 32-bit class, `02` means 64-bit class |
| `50 4b 03 04` | ZIP-family container, possibly OOXML/JAR; inspect members |
| `25 50 44 46` | `%PDF` document |
| `89 50 4e 47 0d 0a 1a 0a` | PNG |
| `ff d8 ff` | JPEG |
| `4d 5a` | DOS/PE-family header clue; not proof of a valid Windows executable |
| `37 7a bc af 27 1c` | 7-Zip container |

For ELF, if `readelf` is installed, run `readelf -h -- "$evidence_file"` and read **Class**, **Data**, **Type**, and **Machine**. ELF64 describes class; `Machine` distinguishes x86-64, AArch64 and other architectures. [Debian readelf](https://manpages.debian.org/bookworm/binutils-common/readelf.1.en.html).

🟩 **VERIFY:** Match the requested byte count and offset. If `file` and the extension disagree, preserve both observations. A matching prefix is a format clue, not a complete integrity or malware verdict.

✍️ **RECORD ANSWER:** For a hex-byte request, copy the exact bytes in its required case/separator style. For an architecture request, use the **Machine** field rather than the host computer's architecture.

<a id="df09"></a>
### DF09 — Find text, URLs and unsafe functions without running the file

🟦 **CHECK:** Is the artifact source code, plain text, or a compiled binary? A string resembling a URL, password or function can be unused data; context matters.

🟨 **INVESTIGATE:** For a named text/source file, open a plain text editor or use:

~~~bash
read -r -p 'Full path to the source/text file: ' evidence_file
sed -n '1,160l' -- "$evidence_file"
read -r -p 'Exact text clue to search for: ' text_clue
grep -nF -- "$text_clue" "$evidence_file"
grep -nE '(^|[^[:alnum:]_])(gets|strcpy|strcat|sprintf|scanf|system|tmpnam)[[:space:]]*\(' -- "$evidence_file"
~~~

A line containing `gets` is a strong unsafe-input clue; a `strcpy`/`scanf` occurrence needs its arguments, bounds and surrounding control flow checked. Comments and function names alone are not proof of a vulnerable call.

For binary text extraction, use the **whole-file** strings mode and include offsets:

~~~bash
strings -a -n 5 -t x -- "$evidence_file" | less
strings -a -e l -n 5 -t x -- "$evidence_file" | less
~~~

The second form looks for little-endian 16-bit text. Press **/** to search in `less`, **n** for the next hit and **q** to exit. `strings -a` avoids the section-loading mode; it still only identifies printable runs. For direct ELF dependencies, use `readelf -d -- "$evidence_file"` and find `NEEDED`. **Do not use `ldd` on an untrusted executable**; its manual warns that some cases can execute code. [strings](https://manpages.debian.org/bookworm/binutils-common/strings.1.en.html) · [ldd security warning](https://manpages.debian.org/bookworm/manpages/ldd.1.en.html).

🟩 **VERIFY:** Relate the exact string/line to the question. A binary's current pathname, embedded build path and download URL are different facts. Stripped or compressed binaries may not expose useful names; absence of a string is not proof of absence of behavior.

✍️ **RECORD ANSWER:** Return the specific function name, string, URL or path requested. Keep line number/hex offset and context in notes, unless the question explicitly asks for them.

<a id="df10"></a>
### DF10 — Interpret file timestamps and convert an epoch correctly

🟦 **CHECK:** Write down which time is requested and which time zone the answer must use. Linux `ctime` is **inode/status change time**, not creation time. Birth time may be unavailable. Copying can create a new birth time on the copy.

🟨 **INVESTIGATE:** Read the original metadata, then show an explicit UTC view:

~~~bash
read -r -p 'Original file path: ' evidence_file
stat --printf='mtime=%y\nctime=%z\natime=%x\nbirth=%w\n' -- "$evidence_file"
TZ=UTC stat --printf='mtime=%y\nctime=%z\natime=%x\nbirth=%w\n' -- "$evidence_file"
date --iso-8601=seconds
timedatectl status
~~~

For an **epoch in seconds**, use `date -u -d '@1700000000' --iso-8601=seconds` (synthetic example). Milliseconds must first be divided by 1,000; microseconds by 1,000,000. Do not assume the unit from its length alone.

🟩 **VERIFY:** A `-` birth value means unavailable, not midnight or `ctime`. Compare with a relevant log or package record before attributing an action. Access-time updates may be delayed/suppressed by mount policy. [Debian stat field definitions](https://manpages.debian.org/bookworm/coreutils/stat.1.en.html).

✍️ **RECORD ANSWER:** Enter the requested timestamp with its required precision and time zone. Retain the original offset and conversion in notes; do not silently submit local time as UTC.

<a id="df11"></a>
### DF11 — Calculate a file hash or an exact text hash

🟦 **CHECK:** Identify **algorithm**, **original file versus extracted member**, and **file bytes versus text**. A 40-character hexadecimal string could be SHA-1 or RIPEMD160; length alone does not identify the algorithm.

🟨 **INVESTIGATE:** Use only the algorithm named in the prompt:

~~~bash
read -r -p 'Exact file to hash: ' evidence_file
sha256sum -- "$evidence_file"
~~~

For another requested algorithm, replace `sha256sum` with `md5sum`, `sha1sum`, or `sha512sum`. For RIPEMD160 when supported, use `openssl dgst -ripemd160 "$evidence_file"`; an unsupported-provider error is not a digest. Do not substitute another algorithm.

For an exact **text** hash, `printf '%s'` avoids an added newline:

~~~bash
printf '%s' 'practice text' | sha256sum
printf '%s\n' 'practice text' | sha256sum
~~~

The two synthetic examples produce different values. File line endings (`LF`/`CRLF`), a UTF-8 BOM, case and a final newline all change bytes. Do not normalize a file before hashing unless the prompt explicitly requests that transformation. [GNU SHA-2 utilities](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html) · [OpenSSL dgst](https://docs.openssl.org/3.0/man1/openssl-dgst/).

🟩 **VERIFY:** Confirm the exact source path and recheck that it did not change during investigation. Typical hex lengths are MD5 32, SHA-1 40, SHA-256 64, SHA-512 128. These are sanity checks, not algorithm detection or proof of authenticity.

✍️ **RECORD ANSWER:** Usually submit the digest alone, without the filename, leading label or command. Follow the requested uppercase/lowercase convention. A hash is not decrypted plaintext; use [DF42](#df42) only for an explicitly supplied password-hash exercise.

## 3 · Encodings, ciphers, archives and hidden content

<a id="df12"></a>
### DF12 — Choose the right decoding operation and keep the layers

🟦 **CHECK:** Separate **encoding** (a representation), **classical cipher** (a reversible letter/byte transformation), **encryption** (requires its key and format), and **hashing** (a digest). A string's alphabet suggests possibilities; it does not prove its type.

🟨 **INVESTIGATE:** If an approved local/offline [CyberChef](https://github.com/gchq/CyberChef) is available, open it, place a **copy** of the clue in **Input**, search the named operation, drag it into **Recipe**, and inspect **Output**. Add one operation at a time. Use the hosted version only when the rules permit it and the material is suitable; do not share a recipe URL that embeds private input.

| Evidence/clue | First operation or card |
|---|---|
| Base64 alphabet, possibly `=` padding | **From Base64**, then [DF13](#df13) |
| Even groups of hexadecimal digits | **From Hex**, then [DF14](#df14) |
| Eight-bit `0`/`1` groups | **From Binary**, then [DF14](#df14) |
| Percent escapes such as `%20` | **URL Decode** once; retain intermediate text |
| Letters look shifted/backwards | [DF15](#df15); use the stated shift/order |
| Keyword, affine coefficients, or byte key provided | [DF16](#df16) / [DF17](#df17) |
| Output begins with ZIP/PNG/ELF bytes | Save as a new binary file; inspect its format rather than forcing UTF-8 |
| PGP header, real AES mode, or encrypted archive | [DF19](#df19) / [DF20](#df20) |
| Hash algorithm named | [DF11](#df11); decoding is not hash inversion |

Record each intermediate result and its operation. **Magic** can suggest a recipe, but a plausible-looking output needs verification. Only add another layer when the output or prompt gives a reason. Two arbitrary operations generally cannot be swapped without changing the result.

🟩 **VERIFY:** Confirm every operation uses the correct direction, alphabet, key representation and byte/text mode. A readable word alone is weak evidence; the complete message should fit the clue and requested format. [CyberChef's interface and operation help](https://gchq.github.io/CyberChef/).

✍️ **RECORD ANSWER:** Submit the final requested text or artifact property. Keep the recipe and intermediate outputs in notes; do not replace the answer with an intermediate encoded layer.

<a id="df13"></a>
### DF13 — Decode Base64/Base64URL and a hinted second layer

🟦 **CHECK:** Ordinary Base64 uses `+` and `/`; Base64URL uses `-` and `_`. Padding can be omitted in Base64URL contexts. Quotation marks or copied labels are not part of the encoded bytes unless the question says so.

🟨 **INVESTIGATE:** Synthetic practice example:

~~~bash
printf '%s' 'SGVsbG8=' | base64 --decode
~~~

This yields `Hello`. For an actual encoded **file**, preserve binary output in a new directory:

~~~bash
read -r -p 'File containing only the Base64 data: ' encoded_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && decode_dir=$(mktemp -d "$case_dir/base64.XXXXXX"); then
if base64 --decode -- "$encoded_file" > "$decode_dir/decoded.bin"; then
    file -- "$decode_dir/decoded.bin"
    od -An -tx1 -N32 -- "$decode_dir/decoded.bin"
else
    printf 'Decode failed; any partial output is not a verified result.\n'
fi
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

If it is text, inspect with `sed -n '1,120l' -- "$decode_dir/decoded.bin"`. If the clue names **ROT13 after Base64**, use `tr 'A-Za-z' 'N-ZA-Mn-za-m' < "$decode_dir/decoded.bin"` on that decoded text, not the original Base64 characters.

For explicitly identified **Base64URL**, this strict Python alternative accepts URL-safe alphabet and restores omitted padding after removing layout whitespace:

~~~bash
read -r -p 'File containing Base64URL data: ' encoded_file
python3 - "$encoded_file" <<'PY'
import base64, pathlib, sys
text = ''.join(pathlib.Path(sys.argv[1]).read_text(encoding='ascii').split())
text += '=' * ((-len(text)) % 4)
data = base64.b64decode(text, altchars=b'-_', validate=True)
print(data.decode('utf-8'))
PY
~~~

🟩 **VERIFY:** Invalid-input or UTF-8 errors may mean the wrong alphabet, a truncated clue, extra text, or binary output. Do not discard arbitrary characters merely to force a result. [GNU base64](https://www.gnu.org/software/coreutils/manual/html_node/base64-invocation.html) · [Python Base64 API](https://docs.python.org/3/library/base64.html).

✍️ **RECORD ANSWER:** Keep the final case, punctuation and spaces. If the question requests a hash/type of decoded bytes, hash/inspect the new binary output instead of hashing the Base64 text.

<a id="df14"></a>
### DF14 — Decode hex, binary, decimal, octal, URL and escaped text

🟦 **CHECK:** Identify the number base and separators. `65` is decimal `A` but hexadecimal `e`; a file's raw bytes are not the same as a text file containing hex digits.

🟨 **INVESTIGATE:** These **synthetic examples** show the exact transformations; run these unchanged to see the expected outputs; use the file-based method below for actual clue text:

~~~bash
python3 - <<'PY'
import html, json, urllib.parse
print(bytes.fromhex('48 65 6c 6c 6f').decode('utf-8'))
print(bytes(int(x, 2) for x in '01001000 01101001'.split()).decode('ascii'))
print(bytes(int(x, 10) for x in '72 105'.split()).decode('ascii'))
print(bytes(int(x, 8) for x in '110 151'.split()).decode('ascii'))
print(urllib.parse.unquote('Hello%20World'))
print(html.unescape('Hello&#32;World'))
print(json.loads(r'"\u0048\u0069"'))
PY
~~~

The output is `Hello`, then `Hi`, `Hi`, `Hi`, `Hello World`, `Hello World`, `Hi`. For an actual file containing only hex byte pairs/whitespace, decode strictly into a new file:

~~~bash
read -r -p 'File containing hex byte pairs only: ' hex_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && hex_dir=$(mktemp -d "$case_dir/hex.XXXXXX"); then
python3 - "$hex_file" "$hex_dir/decoded.bin" <<'PY'
import pathlib, sys
raw = bytes.fromhex(pathlib.Path(sys.argv[1]).read_text(encoding='ascii'))
with open(sys.argv[2], 'xb') as output:
    output.write(raw)
print('Decoded bytes:', len(raw))
PY
else
    printf 'Complete DF02 or resolve the working-folder error before writing output.\n'
fi
~~~

If decoding succeeds, inspect that new file with `file`/`od`. A hex dump with addresses and an ASCII column needs those structural fields interpreted, not blindly treated as payload.

For actual clue text, save or identify its text file, then choose the stated format. This passes evidence as data instead of inserting it into Python source:

~~~bash
read -r -p 'Clue text-file path: ' encoded_file
read -r -p 'Format: hex, binary, decimal, octal, url, form, html, or json: ' encoding_kind
python3 - "$encoded_file" "$encoding_kind" <<'PY'
import html, json, pathlib, sys, urllib.parse
text = pathlib.Path(sys.argv[1]).read_text(encoding='utf-8')
kind = sys.argv[2]
if kind == 'hex': result = bytes.fromhex(text).decode('utf-8')
elif kind in {'binary','decimal','octal'}:
    base = {'binary':2,'decimal':10,'octal':8}[kind]
    result = bytes(int(value,base) for value in text.split()).decode('utf-8')
elif kind == 'url': result = urllib.parse.unquote(text)
elif kind == 'form': result = urllib.parse.unquote_plus(text)
elif kind == 'html': result = html.unescape(text)
elif kind == 'json': result = json.loads(text)
else: raise ValueError('Unknown format; use one listed in the prompt')
print(result)
PY
~~~

For `json`, the file must contain valid JSON such as a quoted escaped string. Printed display adds a final newline; hash the original/decoded bytes using the proper binary-output procedure if a digest is requested. **URL detail:** `unquote` preserves literal `+`. Use `unquote_plus` only for form/query data where `+` represents a space. **Unicode detail:** the JSON example expects a valid JSON-quoted string; `eval` is never needed. [Python urllib.parse](https://docs.python.org/3/library/urllib.parse.html) · [html](https://docs.python.org/3/library/html.html) · [json](https://docs.python.org/3/library/json.html).

🟩 **VERIFY:** Check byte ranges, full output, expected encoding and whether only one layer was requested. A replacement character `�` means decoding was lossy; do not submit guessed characters. Keep bytes in hex if their text encoding is not known.

✍️ **RECORD ANSWER:** Return text only when text is requested. For a byte answer, preserve hex pairs, leading zeros and the exact requested separators.

<a id="df15"></a>
### DF15 — Decode ROT13, reversal, Caesar and Atbash

🟦 **CHECK:** A **letter shift** changes symbols; reversal changes their order. Reversing characters is different from reversing words. Use the specified transformation before trying alternatives.

🟨 **INVESTIGATE:** Synthetic quick examples:

~~~bash
printf '%s' 'Uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
printf '%s' 'olleH' | rev
printf '%s' 'Svool' | tr 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz' 'ZYXWVUTSRQPONMLKJIHGFEDCBAzyxwvutsrqponmlkjihgfedcba'
~~~

Each outputs `Hello`. For a Caesar clue, place the original ciphertext in a text file and show the 26 possible reverse shifts without executing any output:

~~~bash
read -r -p 'Ciphertext text-file path: ' cipher_file
python3 - "$cipher_file" <<'PY'
import pathlib, sys
text = pathlib.Path(sys.argv[1]).read_text()
for shift in range(26):
    out = []
    for c in text:
        if 'A' <= c <= 'Z': out.append(chr(65 + (ord(c)-65-shift) % 26))
        elif 'a' <= c <= 'z': out.append(chr(97 + (ord(c)-97-shift) % 26))
        else: out.append(c)
    print(f'shift={shift}: {"".join(out)!r}')
PY
~~~

If encryption used a positive shift of 3, the usual decryption subtracts 3. The printed `repr` notation exposes embedded newlines; its surrounding quote marks are display notation, not part of the plaintext. For layered clues, keep the output of each stage. [CyberChef project](https://github.com/gchq/CyberChef) provides corresponding visual operations.

🟩 **VERIFY:** The complete sentence and the clue must agree. Check whether punctuation, case and spaces were preserved. Do not choose a shift because one short substring happens to be a word.

✍️ **RECORD ANSWER:** Enter the decoded text in the original question's requested form, omitting diagnostic `shift=` and Python display quotes.

<a id="df16"></a>
### DF16 — Use the supplied affine or Vigenère key

🟦 **CHECK:** An affine cipher needs `a` and `b`; standard Vigenère needs a keyword and alphabet convention. These are not interchangeable with ROT13. In the standard 26-letter affine system, `a` must have an inverse modulo 26.

🟨 **INVESTIGATE:** The following **synthetic affine example** uses A=0, B=1, …, Z=25, `a=5`, `b=8`. Replace the parameters only with those specified by the exercise:

~~~bash
python3 - <<'PY'
from math import gcd
cipher, a, b = 'Ihhwvc swfrcp', 5, 8
if gcd(a, 26) != 1: raise ValueError('a has no inverse modulo 26')
inverse = pow(a, -1, 26)
out = []
for c in cipher:
    if 'A' <= c <= 'Z' or 'a' <= c <= 'z':
        start = 65 if c.isupper() else 97
        out.append(chr(start + inverse * (ord(c)-start-b) % 26))
    else: out.append(c)
print(''.join(out))
PY
~~~

It decodes to `Affine cipher`. For standard Vigenère, this **synthetic example** advances the key only on ASCII letters:

~~~bash
python3 - <<'PY'
cipher, key = 'Lxfopv ef rnhr', 'LEMON'
key = ''.join(c for c in key.upper() if 'A' <= c <= 'Z')
if not key: raise ValueError('Missing keyword')
out, i = [], 0
for c in cipher:
    if 'A' <= c <= 'Z' or 'a' <= c <= 'z':
        start = 65 if c.isupper() else 97
        out.append(chr(start + (ord(c)-start-(ord(key[i % len(key)])-65)) % 26))
        i += 1
    else: out.append(c)
print(''.join(out))
PY
~~~

It decodes to `Attack at dawn`. A supplied alphabet, autokey variant or key-advancement rule overrides these standard examples. For text containing quotes, prefer CyberChef's input box or read a ciphertext file through `pathlib` as in DF15 rather than constructing a shell command from the text.

🟩 **VERIFY:** Re-encrypt the result with the specified rule or compare against a known example supplied by the prompt. A nearly readable result suggests a wrong key, direction, alphabet or nonletter convention; do not “fix” letters by guessing.

✍️ **RECORD ANSWER:** Submit the verified plaintext. Keep the actual coefficients/keyword and convention in private notes, not in an answer asking only for the message.

<a id="df17"></a>
### DF17 — XOR the actual bytes with the supplied key

🟦 **CHECK:** Is the key literal text, hex, Base64, a full-length pad, or a repeating key? XORing characters such as `4` and `8` differs from XORing byte `0x48`.

🟨 **INVESTIGATE:** This **synthetic full-length-pad example** validates equal lengths:

~~~bash
python3 - <<'PY'
cipher = bytes.fromhex('08070f0f0c')
key = bytes.fromhex('4062636363')
if len(cipher) != len(key): raise ValueError('Full-length pad must match ciphertext length')
plain = bytes(a ^ b for a, b in zip(cipher, key))
print(plain.decode('utf-8'))
PY
~~~

The output is `Hello`. If the clue supplies Base64, decode it into bytes first. If it supplies a literal UTF-8 key, use `key_text.encode('utf-8')`. For an **explicitly repeating** key, the operation is `bytes(c ^ key[i % len(key)] for i, c in enumerate(cipher))` after checking the key is nonempty. Do not repeat a full-length-pad key merely to conceal a length mismatch.

In CyberChef, decode the ciphertext representation first, add **XOR**, then set the key representation and repetition/mode as the clue requires. Save binary output as a new file and use DF08 if it is not text.

🟩 **VERIFY:** XOR the plaintext bytes with the same key rule; it should reconstruct the original ciphertext bytes exactly. This consistency check does not prove a guessed key is correct; the prompt and complete output must also fit.

✍️ **RECORD ANSWER:** Enter the requested plaintext or extracted-file property. Preserve whitespace and do not include Python byte-literal prefixes such as `b'...'`.

<a id="df18"></a>
### DF18 — Recognize less common cipher families and JWT data

🟦 **CHECK:** Use the clue's alphabet, grid, rail count, keyword or visual layout. The families below are optional lookups; do not try each one blindly on an unknown hash or encrypted file.

🟨 **INVESTIGATE:**

| Clue/family | Exact first method | What to verify |
|---|---|---|
| ROT47; visible ASCII punctuation | CyberChef → search **ROT47**, apply once to the copied text | Operates on printable ASCII `!` through `~`; full message should fit |
| Morse dots/dashes | CyberChef → **From Morse Code**; preserve spaces and `/` word breaks | Distinguish letter separators from word separators |
| A1Z26; integers 1–26 | Map each integer through `ABCDEFGHIJKLMNOPQRSTUVWXYZ`; preserve word delimiters | `1=A`, not ASCII code 1 |
| Baconian; two symbols/styles | Convert each visible style to A/B, group into five, use the provided alphabet/table | Some variants merge I/J and U/V; never silently choose a variant |
| Polybius/tap code; pairs 1–5 | Locate row then column in the supplied 5×5 square | Row/column order, keyed square and I/J conventions |
| Pigpen; geometric symbols | Match each shape/dot to the provided grid key | Rotation and dots change the symbol; plain text transcription can lose the clue |
| Rail fence; zigzag, rail count | Draw the given rail pattern, count positions on each rail, fill ciphertext rail by rail, then read along the zigzag | Starting rail/direction/offset and whether spaces were retained |
| Columnar transposition | Draw the stated rows/columns, order columns by the given key, fill/read in the stated direction | Duplicate keyword letters and incomplete final rows need the specified convention |
| Keyboard-neighbor clue | Compare each symbol with the named keyboard layout and shift direction | QWERTY versus another layout and shifted punctuation |
| JWT `header.payload.signature` | Decode the first two Base64URL components using DF13 | Readable JSON is **not signature verification** and does not prove trust |

For a JWT exercise, use an approved offline decoder and inspect the exact requested claim (`sub`, `iss`, `exp`, etc.). A numeric `exp` is normally an epoch in seconds; identify the token format and convert with DF10. Do not reuse or send the token to a service. [JWT specification](https://www.rfc-editor.org/rfc/rfc7519) · [CyberChef](https://gchq.github.io/CyberChef/).

🟩 **VERIFY:** Reconstruct the original transformation where possible. Preserve diagrams/styles if they carry the encoding. A generic identifier's suggestion is a lead, not evidence that its answer is correct.

✍️ **RECORD ANSWER:** Return the final text or named claim only. For a claim asking for expiry, include the requested time zone; for an encoded field, do not substitute a different field because it looks more interesting.

<a id="df19"></a>
### DF19 — List archives and extract only the needed member

🟦 **CHECK:** Does the question ask about the **archive**, a **member inside it**, its **password**, or **compressed content**? Hashing the ZIP differs from hashing an extracted member. Preserve the original first.

🟨 **INVESTIGATE:** In an already installed Archive Manager, open a copy, inspect its member list, and read **Name / Path / Size / Modified**. Do not double-click an executable member. Terminal alternatives, chosen by the actual format:

~~~bash
read -r -p 'Archive copy path: ' archive_file
file -- "$archive_file"
unzip -l "$archive_file"
~~~

Use `tar -tvf "$archive_file"` for tar formats, or `7z l "$archive_file"` / `7zz l "$archive_file"` for a supported 7-Zip installation. A gzip stream may contain one compressed file rather than a directory of archive members.

When one ordinary file is needed, prefer extraction to a **new explicit output path**. For ZIP:

~~~bash
read -r -p 'Exact ordinary member path from the ZIP listing: ' archive_member
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && extract_dir=$(mktemp -d "$case_dir/archive.XXXXXX"); then
unzip -p "$archive_file" "$archive_member" > "$extract_dir/member-copy"
file -- "$extract_dir/member-copy"
sha256sum -- "$extract_dir/member-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

Inspect the exit status/error before trusting the output. ZIP member matching can treat wildcard characters as patterns; if a member name contains them or multiple entries match, use the GUI to extract the exact selected member into a new folder and verify what was produced. For password protection, enter the **supplied/authorized passphrase at the tool's prompt**; do not put it in a `-pPASSWORD` command argument. Check a missing-member/unsupported-AES error before deciding a password is wrong. For an actual gzip stream, this separate alternative keeps the source:

~~~bash
read -r -p 'Gzip copy path: ' archive_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && extract_dir=$(mktemp -d "$case_dir/gzip.XXXXXX"); then
    if gzip -dc -- "$archive_file" > "$extract_dir/member-copy"; then
        file -- "$extract_dir/member-copy"
    else
        printf 'Decompression failed; partial output is not a verified result.\n'
    fi
else
    printf 'Complete DF02 or resolve the working-folder error before writing output.\n'
fi
~~~

🟩 **VERIFY:** Match member name, size and format; distinguish archive listing times from the original filesystem's times. Avoid extracting unknown absolute paths, `..` paths or links over existing files. An archive password clue does not justify executing its contents. [Debian unzip](https://manpages.debian.org/bookworm/unzip/unzip.1.en.html) · [GNU tar security](https://www.gnu.org/software/tar/manual/html_node/Security.html).

✍️ **RECORD ANSWER:** Submit the archive filename, internal member path, extracted-content hash or plaintext as requested. Keep these four names/values separate in your notes.

<a id="df20"></a>
### DF20 — Decrypt a supplied GPG/OpenSSL exercise with its correct parameters

🟦 **CHECK:** Genuine encryption needs the key/passphrase and full format. Identify cipher, mode, key derivation, salt/IV/nonce, tag and any encoding wrapper from the prompt. “AES” alone is insufficient.

🟨 **INVESTIGATE:** Inspect the copy's `file` output and opening bytes. For a GPG exercise, metadata can be inspected with `gpg --list-packets "$evidence_file"`; GPG may create local keyring/agent state or ask about encrypted content, so this is not a promise of a state-free read. Use an existing authorized key only if the question permits it. When the provided passphrase/key is available:

~~~bash
read -r -p 'Encrypted file path: ' encrypted_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && decrypt_dir=$(mktemp -d "$case_dir/decrypt.XXXXXX"); then
gpg --output "$decrypt_dir/plain-copy" --decrypt "$encrypted_file"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

Enter a passphrase only in the tool's protected prompt. A supplied key import, when specifically needed, belongs in a new private exercise keyring rather than an unrelated user's keyring; record that setup and follow the provided key's instructions.

**OpenSSL alternative only when the prompt states AES-256-CBC, PBKDF2, SHA-256 and the iteration count:** replace the synthetic `10000` with that actual count. Do not add these options as guesses for another format.

~~~bash
read -r -p 'Encrypted OpenSSL file path: ' encrypted_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && decrypt_dir=$(mktemp -d "$case_dir/openssl.XXXXXX"); then
openssl enc -d -aes-256-cbc -pbkdf2 -iter 10000 -md sha256 -in "$encrypted_file" -out "$decrypt_dir/plain-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

🟩 **VERIFY:** Check the command's success, the resulting file's magic and the full expected content; a partial output from failed decryption is not verified plaintext. A successful CBC padding check alone does not authenticate data. `openssl enc` does not provide a general AES-GCM decryption interface; do not discard a required authentication tag or guess unsupported modes. [OpenSSL enc](https://docs.openssl.org/3.0/man1/openssl-enc/) · [GnuPG manual](https://www.gnupg.org/documentation/manuals/gnupg24/gpg.1.html).

✍️ **RECORD ANSWER:** Enter the requested plaintext or decrypted-file property, keeping the encrypted original intact. If the necessary key/format is absent, record the missing item and investigate its clue instead of inventing a decryption.

<a id="df21"></a>
### DF21 — Read image/document metadata, embedded text and email headers

🟦 **CHECK:** Identify whether “author,” “created,” “comment,” “GPS,” “title,” or “sender” means **embedded metadata** or **filesystem/log evidence**. Embedded claims can be edited and are not automatically proof of authorship.

🟨 **INVESTIGATE:** On a working copy, use an installed tool:

~~~bash
read -r -p 'Working-copy image/document path: ' evidence_file
exiftool -a -G1 -s "$evidence_file"
~~~

`-a` keeps duplicate tags, `-G1` shows their groups, and `-s` prints tag names. Distinguish EXIF `DateTimeOriginal`, metadata modification dates, and filesystem fields. If the artifact is a PDF, `pdfinfo "$evidence_file"` lists document properties, while `pdftotext -layout "$evidence_file" -` extracts text. Neither command executes document JavaScript or macros as a viewer would; malformed documents still require trusted, patched tools.

For DOCX/XLSX/PPTX, list members with DF19 and inspect `docProps/core.xml` / `docProps/app.xml`. For example, `unzip -p "$evidence_file" docProps/core.xml` displays XML metadata. Use an already approved plain-text/XML viewer; keep the original archive and do not save the document through an office editor just to inspect it. A macro-enabled file may contain `vbaProject.bin`; do not enable its macros.

For an `.eml` question, inspect plain text with `sed -n '1,160l' -- "$evidence_file"`. Compare `From`, `Reply-To`, `Return-Path`, `Message-ID`, `Date`, authentication results and the `Received` chain. Read the path through trusted receiving systems; sender-supplied header text can be forged. Decode MIME/Base64 attachments with the matching content-transfer rules rather than running them. [Debian ExifTool](https://manpages.debian.org/bookworm/libimage-exiftool-perl/exiftool.1p.en.html) · [PDF info](https://manpages.debian.org/bookworm/poppler-utils/pdfinfo.1.en.html) · [Internet message format](https://www.rfc-editor.org/rfc/rfc5322).

🟩 **VERIFY:** Keep the tag/header name, group and value together. If a file has no relevant metadata, do not replace it with its owner or current modification time. Corroborate an asserted sender or author if the question asks who actually performed an action.

✍️ **RECORD ANSWER:** Return the exact requested tag or header value. For coordinates, timestamps, message IDs and addresses, preserve the specified format rather than adding a guess about their meaning.

<a id="df22"></a>
### DF22 — Investigate visible clues, steganography and audio spectrograms

🟦 **CHECK:** Follow a specific clue such as **EXIF comment**, **QR**, **LSB**, **spectrogram**, **appended archive**, or **steghide passphrase**. A large image does not prove hidden data exists.

🟨 **INVESTIGATE:** First inspect DF08/DF09/DF21: actual format, opening bytes, strings, metadata and visible content. In a trusted image viewer, open a copy, zoom and rotate the view without saving over it. For QR, an installed `zbarimg` can read supported images: `zbarimg --quiet --raw "$evidence_file"`. Treat its output as text; do not open a decoded URL automatically.

For a supplied audio clue, use an already approved Audacity installation: **File → Import → Audio** → choose the copy → open the track's menu → **Spectrogram**. Inspect the time/frequency regions named by the question; zoom in and use **Spectrogram Settings** if available to adjust the displayed frequency range. Do not overwrite the original audio with a project/export. A spectral drawing, spoken phrase and file metadata are different artifacts.

If the clue explicitly identifies **steghide**, and it is already installed, supported cover formats include JPEG/BMP/WAV/AU. PNG is not one of its standard cover formats. With the supplied passphrase:

~~~bash
read -r -p 'Cover-file copy path: ' cover_file
steghide info "$cover_file"
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && stego_dir=$(mktemp -d "$case_dir/stego.XXXXXX"); then
steghide extract -sf "$cover_file" -xf "$stego_dir/extracted-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

Let the program prompt for the passphrase; do not put it in command history. For an LSB-specific PNG/BMP clue with an already approved **zsteg** installation, run `zsteg "$cover_file"` on the copy and inspect the labeled candidates. Use the clue and recognizable complete content to choose a bit/channel/order label, then extract that exact candidate:

~~~bash
read -r -p 'PNG/BMP copy path: ' cover_file
read -r -p 'Exact zsteg extraction label from its output: ' stego_label
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && lsb_dir=$(mktemp -d "$case_dir/lsb.XXXXXX"); then
    zsteg -E "$stego_label" "$cover_file" > "$lsb_dir/extracted-copy"
    file -- "$lsb_dir/extracted-copy"
else
    printf 'Complete DF02 or resolve the working-folder error before writing output.\n'
fi
~~~

A label encodes bit count, channels, bit order and pixel traversal. The [zsteg project](https://github.com/zed-0xff/zsteg) documents those parameters. Check extraction success before interpreting the output. Do not treat a failed steghide attempt as proof that a PNG contains no hidden message. An appended archive should be inspected as bytes and extracted only to a new destination; avoid automatic recursive extraction of unknown content. [Debian steghide formats/options](https://manpages.debian.org/bookworm/steghide/steghide.1.en.html) · [Audacity spectrogram view](https://manual.audacityteam.org/man/spectrogram_view.html).

🟩 **VERIFY:** Inspect the extracted output's type/hash/content and match the complete clue. Random LSB output and scattered dictionary words can be false positives; a valid file structure or coherent full message gives stronger support.

✍️ **RECORD ANSWER:** Submit the hidden message, requested metadata, extracted member name or hash—not merely the tool name or an unverified “data found” message.

## 4 · Accounts, logs and persistence

<a id="df23"></a>
### DF23 — Identify users, groups, sudo grants and SSH keys

🟦 **CHECK:** Determine whether the question asks for a local account, numeric UID, supplementary group, actual sudo permission, SSH key fingerprint or authorized login identity. Membership and past activity are different evidence.

🟨 **INVESTIGATE:**

~~~bash
getent passwd
getent group sudo
awk -F: '$3 == 0 {print $1, "UID=" $3, "home=" $6, "shell=" $7}' /etc/passwd
read -r -p 'Exact account name from the question: ' target_user
getent passwd "$target_user"
id "$target_user"
sudo -l -U "$target_user"
~~~

An authorized administrator may inspect another user's effective sudo listing. A denied query is not proof that user has no privileges. Read the listed command rules and their **RunAs** identities; `NOPASSWD` is a condition, not a username. Local sudoers may include files from `/etc/sudoers.d`; inspect the relevant file and include directives without editing them.

For a key question, obtain the actual home directory from `getent passwd`, then inspect the named `.ssh/authorized_keys` or public-key file. An OpenSSH public-key fingerprint can be read with `ssh-keygen -lf '/EXACT/PUBLIC_KEY_FILE' -E sha256`. In `authorized_keys`, compare key type, fingerprint, restrictions before the key, and the optional comment. A comment is editable text, not proof of the key owner's identity. `AuthorizedKeysFile` and `Match` directives can change the relevant path; inspect the existing SSH configuration/includes if the default path does not fit. [sudo manual](https://manpages.debian.org/bookworm/sudo/sudo.8.en.html) · [ssh-keygen](https://manpages.debian.org/bookworm/openssh-client/ssh-keygen.1.en.html) · [sshd_config](https://manpages.debian.org/bookworm/openssh-server/sshd_config.5.en.html).

🟩 **VERIFY:** Use logs to establish who authenticated with a key or performed an action. UID 0 is root-equivalent; a human-looking name below UID 1000 can still be relevant. Conversely, a service account is not unauthorized merely because it is unfamiliar.

✍️ **RECORD ANSWER:** Return the exact requested account, UID, group, command grant or key fingerprint. Do not paste a private key or entire unrelated credential file into the answer or notes.

<a id="df24"></a>
### DF24 — Find successful/failed SSH logins and sudo actions

🟦 **CHECK:** Identify the time window, service, success/failure condition and requested field. **Debian 12 does not install rsyslog by default**, so `/var/log/auth.log` may legitimately be absent; use the journal when needed. [Debian bookworm logging changes](https://www.debian.org/releases/bookworm/amd64/release-notes/ch-information.en.html).

🟨 **INVESTIGATE:** First list available text-log generations:

~~~bash
sudo find /var/log -maxdepth 1 -type f -name 'auth.log*' -printf '%f\n'
~~~

Inspect the current file, `.1`, and relevant `.gz` rotations—not just the latest log. Select an existing file from that list:

~~~bash
read -r -p 'Existing auth log path, including .1 or .gz if relevant: ' log_file
case "$log_file" in
  *.gz) sudo gzip -cd -- "$log_file" | grep -nE 'Accepted |Failed |Invalid user|sudo:|COMMAND=|session opened' ;;
  *) sudo grep -nE 'Accepted |Failed |Invalid user|sudo:|COMMAND=|session opened' -- "$log_file" ;;
esac
~~~

If auth text logs are absent or incomplete, use:

~~~bash
sudo journalctl -t sshd --no-pager -o short-iso-precise
sudo journalctl -t sudo --no-pager -o short-iso-precise
~~~

Narrow by time using DF25. Interpret a line such as **synthetic** `Accepted publickey for example from 192.0.2.10 port 55555 ssh2` as account `example`, source IP `192.0.2.10`, remote client port `55555`, successful public-key authentication. That remote port is not the server's SSH listening port. `Failed password` records failure, not a successful intrusion. A sudo record's invoking username and `USER=root` (target identity) are different fields.

🟩 **VERIFY:** Correlate the same account/session/process/time with another relevant record. A PAM “session opened” line alone may not contain the remote address. Traditional syslog timestamps can omit the **year and time zone**; do not invent them from the current clock. Check adjacent retained records, journal or another explicit timestamp, and document any remaining uncertainty.

✍️ **RECORD ANSWER:** Copy the requested source IP, account, method, command or time. Retain filename/generation and line number or journal details privately; do not submit an entire log line when only one field is requested.

<a id="df25"></a>
### DF25 — Search the journal by time, unit and boot

🟦 **CHECK:** Use the actual event period, including its time zone. By default, a journal query can span all accessible retained boots; adding `-b` restricts it to a specific boot. Logs may be volatile, rotated away or unavailable to your account.

🟨 **INVESTIGATE:**

~~~bash
sudo journalctl --list-boots
systemctl list-unit-files --type=service --no-pager
read -r -p 'Start time with zone, e.g. 2020-01-02 00:00:00 UTC: ' since_time
read -r -p 'End time with zone: ' until_time
sudo journalctl --since "$since_time" --until "$until_time" --utc -o short-iso-precise --no-pager
~~~

For a known service, add `-u 'EXACT.service'` using its installed name. For SSH, Debian usually uses `ssh.service`; `-t sshd` is another useful identifier filter. To inspect structured fields around a hit, repeat the same narrowed query with `-o verbose` and record `_PID`, `_UID`, `_COMM`, `_EXE`, `_SYSTEMD_UNIT`, `_BOOT_ID` and the message where present. Fields can be missing; do not fill them from another event. For a supplied offline journal file use `sudo journalctl --file='/EXACT/COPY.journal' --utc -o short-iso-precise --no-pager` instead of searching the running host's journal.

🟩 **VERIFY:** Confirm the requested window, boot and unit match the evidence. No retained event does not prove the event never happened. Enabling logging now cannot recreate past records. Do not run journal vacuum/rotation commands, clear logs, or restart a service merely to investigate. [Debian journalctl](https://manpages.debian.org/bookworm/systemd/journalctl.1.en.html).

✍️ **RECORD ANSWER:** Return the named field from the matching event. Keep an explicit UTC timestamp/boot identifier in notes when correlating the same PID across boots.

<a id="df26"></a>
### DF26 — Use shell history and existing audit records carefully

🟦 **CHECK:** Is the question asking which command was typed, which user invoked it, or whether it actually executed successfully? History alone usually cannot establish all three.

🟨 **INVESTIGATE:** Locate the relevant user's configured shell/home using `getent passwd`. For Bash history files:

~~~bash
sudo find /home /root -maxdepth 4 -type f \( -name '.bash_history' -o -name '.zsh_history' -o -name 'fish_history' \) -print
read -r -p 'Exact history-file path: ' history_file
sudo sed -n '1,200l' -- "$history_file"
~~~

Search a specific clue with `sudo grep -nF -- 'EXACT_TEXT' "$history_file"`. `history` inside your terminal shows **your shell's current history**, not automatically another user's. Bash may save entries only when the shell exits; a leading `#` followed by an epoch can encode a stored timestamp, but ordinary comment-like text is not automatically a timestamp. Do not use `history -c`, `history -w`, or alter a user's shell just to make history appear. [Debian Bash history behavior](https://manpages.debian.org/bookworm/bash/bash.1.en.html).

If Linux audit was already configured and `ausearch` is installed, inspect existing records for a named path:

~~~bash
read -r -p 'Exact original path named in the audit question: ' audited_path
sudo ausearch -f "$audited_path" -i
~~~

Related audit records share an `audit(timestamp:serial)` event identifier. Check `auid` (login identity), `uid`/`euid` (execution identities), `exe`, `proctitle`, `success` and associated `PATH` records where present. An unset login UID is not a named human. [Debian ausearch](https://manpages.debian.org/bookworm/auditd/ausearch.8.en.html).

🟩 **VERIFY:** Cross-check a history command with a sudo/audit/service log, resulting file or package record. A history line may be modified, omitted, copied or never executed successfully. Missing audit rules/retention limit what you can infer; enabling audit now does not reconstruct earlier actions.

✍️ **RECORD ANSWER:** Use the exact command or evidenced identity requested. If attribution is unsupported, record the missing evidence instead of substituting the file owner or current logged-in user.

<a id="df27"></a>
### DF27 — Identify cron, anacron and queued at jobs

🟦 **CHECK:** Distinguish the schedule, executable/command, owner, and configuration file. A cron line may call a script whose contents hold the actual clue.

🟨 **INVESTIGATE:**

~~~bash
sudo cat /etc/crontab
sudo ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
read -r -p 'Exact user whose crontab is relevant: ' target_user
sudo crontab -u "$target_user" -l
~~~

Read a specifically identified `/etc/cron.d/FILE` or script with `sudo sed -n '1,180l' -- '/EXACT/PATH'`; do not run it. In `/etc/crontab` and `/etc/cron.d`, the field after the five time fields names the **execution user**. A per-user `crontab -l` entry has no extra username field. Check environment lines such as `PATH`, and expand an `@reboot` entry according to its meaning, not as five time fields.

If installed/relevant, inspect `sudo cat /etc/anacrontab`; its period and delay fields differ from ordinary cron. For at jobs, `sudo atq` lists queued jobs, and `sudo at -c JOB_NUMBER` displays the chosen job without executing it. An empty queue does not list previously completed jobs. [Debian crontab format](https://manpages.debian.org/bookworm/cron/crontab.5.en.html) · [at](https://manpages.debian.org/bookworm/at/at.1.en.html).

🟩 **VERIFY:** Follow the configured command to its actual path and inspect its content, owner and timestamps. A scheduled command proves a configured action, not that it ran; use journal/syslog or output artifacts to establish execution. Preserve the schedule before removing anything during later hardening.

✍️ **RECORD ANSWER:** Return the exact task file, command, user, interval or startup mechanism requested. Keep quoted arguments and special cron syntax when the question asks for the full command.

<a id="df28"></a>
### DF28 — Read systemd services/timers and desktop startup entries

🟦 **CHECK:** Determine whether the clue concerns a **system unit**, a **user unit**, or a desktop autostart entry. A unit file may be overridden by a drop-in; its display description is not its service name.

🟨 **INVESTIGATE:**

~~~bash
systemctl list-timers --all --no-pager
systemctl list-unit-files --type=service --no-pager
read -r -p 'Exact unit name, including .service or .timer: ' unit_name
systemctl cat "$unit_name"
systemctl show "$unit_name" -p Id -p FragmentPath -p DropInPaths -p User -p Group -p ExecStart -p ExecStartPre -p EnvironmentFiles -p UnitFileState -p ActiveState
~~~

For a timer, inspect its `Unit=` target and then that service; note `OnCalendar`, monotonic trigger options and persistence settings. `list-timers` is a current schedule view, not a complete record of past execution. For the currently logged-in user's units, use the same commands with `systemctl --user`; running `sudo systemctl --user` does not magically select another user's active bus.

For desktop/session clues, list the target user's `.config/autostart` and the system `/etc/xdg/autostart`, then inspect the exact `.desktop` file as text. Record `Exec=`, `TryExec=`, `Hidden=`, `OnlyShowIn=` and desktop-specific enablement fields. Also inspect a specifically implicated shell startup file such as `.profile` or `.bashrc` **as text**, never with `source` or `.`. [systemctl](https://manpages.debian.org/bookworm/systemd/systemctl.1.en.html) · [systemd.timer](https://manpages.debian.org/bookworm/systemd/systemd.timer.5.en.html) · [desktop autostart specification](https://specifications.freedesktop.org/autostart-spec/latest/).

🟩 **VERIFY:** Combine the base file, drop-ins and actual user/session scope. A disabled service can still be started manually or by another unit; “enabled” does not establish that the suspicious command ran. Check its relevant journal interval.

✍️ **RECORD ANSWER:** Return the requested unit name, on-disk file path, execution identity, target command or timer schedule. Do not substitute its human-readable description for the unit identifier.

## 5 · Live processes, network and installed services

<a id="df29"></a>
### DF29 — Correlate a live PID with its parent, user and executable

🟦 **CHECK:** Capture this before stopping processes or rebooting. A PID identifies a current process instance; it can be reused later. The visible process name can differ from the executable path.

🟨 **INVESTIGATE:**

~~~bash
date -u --iso-8601=seconds
ps -eo pid,ppid,uid,user,lstart,etime,args --ww --sort=pid
read -r -p 'Numeric PID to inspect: ' evidence_pid
ps -p "$evidence_pid" -o pid,ppid,uid,user,lstart,etime,args --ww
sudo readlink -- "/proc/$evidence_pid/exe"
sudo readlink -- "/proc/$evidence_pid/cwd"
sudo cat "/proc/$evidence_pid/cmdline" | tr '\0' '\n'
sudo cat "/proc/$evidence_pid/status"
~~~

The NUL-separated command-line output prints one argument per line; a script interpreter may be the executable while its script path is an argument. Inspect the script as text. `status` includes UID/GID fields, while `/proc/PID/exe` describes the executable object; a `(deleted)` suffix is a reason to preserve evidence with DF39. Do not remove that suffix and assume the pathname still refers to the same bytes.

For an actual executable-hash question while the process still exists, `sudo sha256sum "/proc/$evidence_pid/exe"` reads the executable object rather than a potentially replaced path. The process may exit between commands; record that error rather than switching to a new PID without verifying identity. [Debian ps](https://manpages.debian.org/bookworm/procps/ps.1.en.html) · [proc PID executable link](https://manpages.debian.org/bookworm/manpages/proc.5.en.html).

🟩 **VERIFY:** Correlate PID **plus start time**, parent PID, executable path/hash, UID and sockets. Current process state does not prove what ran at an earlier time; use logs or a supplied memory image for that question. A command line is useful evidence but is not guaranteed to be an immutable truthful label.

✍️ **RECORD ANSWER:** Return the requested PID, PPID, executable path, username, full command or digest. Keep collection time and the process start time in notes so the answer can be checked before the process changes.

<a id="df30"></a>
### DF30 — Map a listening port or connection to the correct process

🟦 **CHECK:** Distinguish TCP/UDP, IPv4/IPv6, a listener versus an established connection, and **local** versus **peer** address/port. A port number is not a PID.

🟨 **INVESTIGATE:**

~~~bash
date -u --iso-8601=seconds
sudo ss -lntup
sudo ss -tunap
~~~

Read **Local Address:Port**, **Peer Address:Port**, state and `users:(...,pid=...,fd=...)`. `-n` prevents service-name resolution; `-p` needs sufficient privilege to show process ownership. A TCP LISTEN row often has a wildcard peer, which is not the attacker's address. UDP sockets do not use TCP's established/listen state model in the same way.

For a port explicitly given by the question, a synthetic filter example is `sudo ss -lntp 'sport = :4444'`; replace `4444` with the actual local port. Then use DF29 on the returned PID. If `lsof` is already available, `sudo lsof -nP -iTCP -sTCP:LISTEN` offers another current listener view. Do not connect to a suspicious listener just to “see what happens.” [Debian ss](https://manpages.debian.org/bookworm/iproute2/ss.8.en.html).

🟩 **VERIFY:** Confirm protocol, address family, socket role and executable. One process can own multiple sockets, and a wrapper can launch another process. A current connection table does not reconstruct closed connections from earlier; use the supplied capture or logs for those.

✍️ **RECORD ANSWER:** Copy only the requested local/remote IP, port or process identity. Include the protocol or IPv6 formatting only if the answer format requests it.

<a id="df31"></a>
### DF31 — Read network configuration, DNS and firewall evidence

🟦 **CHECK:** Does the prompt ask for this host's address, default gateway, DNS server, a hosts-file mapping, or a configured firewall rule? A gateway is not normally the same thing as the external public IP.

🟨 **INVESTIGATE:**

~~~bash
ip -br address
ip route
ip -6 route
cat /etc/resolv.conf
sed -n '1,160l' /etc/hosts
findmnt
~~~

If `resolvectl` is installed and systemd-resolved is actually in use, `resolvectl status` shows per-link resolvers. A `127.0.0.53` entry in `resolv.conf` can be a local stub; check the real upstream configuration rather than calling it the remote DNS server. On a NetworkManager-managed desktop, `nmcli device show` can provide the active connection's IP/gateway/DNS values if installed. Do not change these settings or generate new external traffic unless that is part of the permitted question.

For a firewall-rule question, use the installed backend's **read** command: `sudo nft list ruleset` for nftables, `sudo iptables-save` for an iptables view, or `sudo ufw status numbered` when UFW owns the policy. These views can overlap; identify the actual backend and do not delete a rule to test your theory. [Debian ip](https://manpages.debian.org/bookworm/iproute2/ip.8.en.html) · [nft](https://manpages.debian.org/bookworm/nftables/nft.8.en.html).

🟩 **VERIFY:** Match the active interface, routing table, protocol family and configured manager. An address in a text file may be stale; an active value may differ from a historical value the question asks about. Preserve that distinction.

✍️ **RECORD ANSWER:** Return the requested address, prefix, route, mapping or rule field in its specified form. Keep interface and source-command context in notes.

<a id="df32"></a>
### DF32 — Identify package versions, installation history and repositories

🟦 **CHECK:** Differentiate the version **currently installed**, the version **available**, and what an earlier package transaction installed or removed. A package's maintainer is not the user who installed it.

🟨 **INVESTIGATE:**

~~~bash
read -r -p 'Exact package name: ' package_name
dpkg-query -W -f='${binary:Package}\t${Version}\t${Status}\n' "$package_name"
apt-cache policy "$package_name"
sudo find /var/log/apt /var/log -maxdepth 1 -type f \( -name 'history.log*' -o -name 'term.log*' -o -name 'dpkg.log*' \) -print
~~~

Open the matching existing log generation; use `gzip -cd` for `.gz` as in DF24. In APT history, correlate **Start-Date / Commandline / Requested-By (when recorded) / Install / Upgrade / Remove / End-Date** within the same transaction. In dpkg logs, read action, package and old/new versions. An installation request does not guarantee successful completion; check the terminal log and installed status. These logs may omit a time-zone offset, so do not assign one without supporting evidence.

For “which package owns this file,” use `dpkg-query -S '/EXACT/PATH'`. No ownership match can mean an unpackaged/custom file, a path alias, or incomplete local metadata; it does not by itself prove malware. Inspect `/etc/apt/sources.list` and both `.list` and `.sources` files under `/etc/apt/sources.list.d` for repository-source questions; never run `apt update`, install or purge merely to answer history.

If already used on this image, `flatpak list` and `flatpak history` inspect Flatpak state/history; `snap list` and `snap changes` inspect Snap. These are optional and are not guaranteed installed on Debian. [dpkg-query](https://manpages.debian.org/bookworm/dpkg/dpkg-query.1.en.html) · [APT sources format](https://manpages.debian.org/bookworm/apt/sources.list.5.en.html).

🟩 **VERIFY:** Keep architecture suffixes, Debian revision and epoch when the question asks for the full package version. An application's `--version` output and its Debian package version can differ. Package records can be changed; corroborate any claimed actor with sudo/auth/audit evidence.

✍️ **RECORD ANSWER:** Return the requested package, exact installed/version-at-time value, repository URI, transaction command or supported invoking user. Do not substitute the latest candidate version for the installed one.

<a id="df33"></a>
### DF33 — Read web, FTP, DNS and DHCP service evidence

🟦 **CHECK:** Identify the required service, site/zone/scope and requested fact. A configuration value describes intended behavior; a request/lease log describes an observed event. Do not install a missing server to make a forensic command work.

🟨 **INVESTIGATE:** Confirm the actual process/unit with DF28–DF30, then use the relevant installed-service row:

| Artifact | Inspect these specific locations/fields | Interpretation |
|---|---|---|
| Apache website/root | `/etc/apache2/sites-enabled/` links and their referenced files; `ServerName`, `ServerAlias`, `DocumentRoot`, `Alias`, `CustomLog`, `ErrorLog` | Match the requested hostname/port/vhost. An `Alias` can serve content outside DocumentRoot. |
| Nginx website/root | `/etc/nginx/nginx.conf` and included site files; `server_name`, `listen`, `root`, `alias`, `access_log`, `log_format` | A `location` block can override a server's root/alias behavior. |
| Web access/error log | Actual configured paths, often `/var/log/apache2/` or `/var/log/nginx/`, including rotations | Read the configured field format: client, timestamp/offset, method/URI, status, bytes, referrer/user agent. |
| FTP | Installed server's config (for example `/etc/vsftpd.conf`), its enabled log path, transfer log or service journal | Distinguish authentication, upload/download, pathname and transfer result. Logging may not have been enabled. |
| BIND DNS | `/etc/bind/named.conf` and included config/zone files | Read zone name, record owner/type/RDATA, `$ORIGIN`, and SOA serial. A serial is not necessarily a timestamp. |
| ISC DHCP, when installed | `/etc/dhcp/dhcpd.conf`, included config, `/var/lib/dhcp/dhcpd.leases` and service journal | Match subnet, lease/client identifier/MAC, IP, binding state and lease time. A current lease is not a complete historical activity log. |
| A different DNS/DHCP implementation | Unit command/config path from DF28 and its matching journal | Do not assume BIND/ISC paths apply to dnsmasq or Kea. |

A targeted text search is easier than opening every file. **Only for an installed Apache configuration:**

~~~bash
sudo grep -RInE '^[[:space:]]*(ServerName|ServerAlias|DocumentRoot|Alias|CustomLog|ErrorLog)' /etc/apache2/sites-enabled
~~~

For a named address or URI in an existing **plain** log:

~~~bash
read -r -p 'Exact plain log path: ' log_file
read -r -p 'Exact IP, URI or account clue: ' text_clue
sudo grep -nF -- "$text_clue" "$log_file"
~~~

Use DF24's decompression approach for `.gz` rotations. Decode a URL path with DF14 only as an interpretation step; retain the original logged string. Read a suspected webshell as source with DF09 and do not request its URL or execute it. [Apache log fields](https://httpd.apache.org/docs/2.4/logs.html) · [Nginx log format](https://nginx.org/en/docs/http/ngx_http_log_module.html) · [BIND documentation](https://bind9.readthedocs.io/en/latest/).

🟩 **VERIFY:** Map the log to the right site and time zone. A spoofable forwarded-IP header is not automatically the real client; check the configured trusted proxy interpretation. A successful HTTP response does not prove a payload executed. Correlate content, service/process/audit events and timestamps before making that claim.

✍️ **RECORD ANSWER:** Return the exact website root, requested URI, client IP, record value, MAC, lease address or service identity. Keep the configuration/log filename and relevant line together in notes.

<a id="df34"></a>
### DF34 — Distinguish an SMB share, NFS export and filesystem path

🟦 **CHECK:** A share name is not its local directory, and share permission is not the full effective filesystem permission. The question may ask about configuration or current exports.

🟨 **INVESTIGATE:** For an already installed Samba service:

~~~bash
command -v testparm
testparm -s
~~~

Inspect the matching `[share]` section's `path`, `valid users`, `read only`, `write list` and guest settings. `testparm` reads the configuration; it does not establish that an ordinary client can access everything in that path. Check referenced include files and filesystem ownership/ACLs with DF06–DF07.

For installed NFS tools, `sudo exportfs -v` shows current exports. Inspect `/etc/exports` and `/etc/exports.d` for the intended client/network and options. `findmnt` and `/etc/fstab` show mount information; a mounted client path is different from the server's exported original path. Never use `exportfs -ra`, unmount, or remove the share while answering a question about its state. [Samba testparm](https://www.samba.org/samba/docs/current/man-html/testparm.1.html) · [Debian exportfs](https://manpages.debian.org/bookworm/nfs-kernel-server/exportfs.8.en.html).

🟩 **VERIFY:** Match exact share/export name, path, client scope and role. Configuration-only evidence cannot prove a historical access; use the relevant service logs, packet capture or existing audit records for that.

✍️ **RECORD ANSWER:** Submit the requested **share name**, **local path**, **export client**, or permission field. Do not substitute a UNC-like network path when asked for the directory on Debian.

## 6 · Browser, packet and certificate evidence

<a id="df35"></a>
### DF35 — Read browser history/downloads from a consistent SQLite snapshot

🟦 **CHECK:** Identify the actual user/profile, browser, artifact and time range. Browser UI history is useful for a quick clue but can change state when opened. A browser database can be live and use `-wal`/`-shm`; copying only its main file may omit committed records or yield an inconsistent copy. Do not delete sidecars or use `immutable=1` to bypass WAL handling. [SQLite WAL](https://sqlite.org/wal.html).

🟨 **INVESTIGATE:** Locate the target user's profile directory from their actual home. Common paths include Firefox `.mozilla/firefox/PROFILE/places.sqlite`, Chromium `.config/chromium/PROFILE/History`, and Chrome `.config/google-chrome/PROFILE/History`; Flatpak/Snap or custom profiles can live elsewhere. For a named user home:

~~~bash
read -r -p 'Actual target home directory: ' target_home
sudo find "$target_home" -maxdepth 8 -type f \( -name 'places.sqlite' -o -name 'History' \) -print
~~~

For **current visible records**, a SQLite online backup gives a consistent logical snapshot. Run this as the authorized account that can read the source. If authorized access requires `sudo` for another user's database, replace the block's `python3 -` invocation with `sudo python3 -` for this explicit source; then follow the root-owned snapshot instructions below for its reads. Do not use this method as a substitute for preserving raw database/WAL/deleted-page evidence when the question requires those artifacts.

~~~bash
read -r -p 'Original browser database path: ' browser_db
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && snapshot_dir=$(mktemp -d "$case_dir/browser.XXXXXX"); then
python3 - "$browser_db" "$snapshot_dir/history-snapshot.sqlite" <<'PY'
import pathlib, sqlite3, sys, time
src = pathlib.Path(sys.argv[1]).resolve(strict=True)
dst = pathlib.Path(sys.argv[2])
if dst.exists(): raise FileExistsError('Refusing to replace an existing snapshot')
started = time.monotonic()
def progress(status, remaining, total):
    if time.monotonic() - started > 30:
        raise TimeoutError('Backup exceeded 30 seconds; partial output is not verified')
source = sqlite3.connect(src.as_uri() + '?mode=ro', uri=True, timeout=5)
target = sqlite3.connect(dst)
try:
    source.backup(target, pages=256, progress=progress, sleep=0.05)
    result = target.execute('PRAGMA quick_check').fetchone()[0]
    if result != 'ok': raise RuntimeError(result)
    print('Snapshot verified:', dst)
finally:
    target.close()
    source.close()
PY
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

This reads through SQLite's transaction handling; the source is opened read-only, but live access can still involve shared-memory/locking state. The snapshot represents a consistent database view, **not a byte-for-byte image of every original database/WAL artifact**. If it fails or times out, do not query its partial output as verified evidence. [SQLite backup API](https://sqlite.org/backup.html) · [Python SQLite backup](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup).

If the backup succeeded and `sqlite3` is installed, inspect the **snapshot only**:

**Root-owned snapshot:** If you used `sudo python3` above, prepend `sudo` to every `sqlite3` command below; for example, use `sudo sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.tables'`. In the time-window query block, use `sudo python3 - "$snapshot_file" "$browser_kind" "$start_iso" "$end_iso" "$url_clue" <<'PY'` as its Python invocation, keeping the same body and closing `PY`. Leave the `read` prompts unchanged. This gives the authorized reads the needed access without changing the source profile or snapshot permissions.

~~~bash
sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.tables'
sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.schema moz_historyvisits'
sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.schema visits'
~~~

Use the query that matches the existing tables; a missing table means choose the correct schema/profile, not “no browsing.” Firefox history example:

~~~bash
sqlite3 -readonly -header -column "$snapshot_dir/history-snapshot.sqlite" "SELECT v.id, datetime(v.visit_date/1000000.0,'unixepoch') AS utc, p.url, p.title FROM moz_historyvisits AS v JOIN moz_places AS p ON p.id=v.place_id ORDER BY v.visit_date DESC LIMIT 100;"
~~~

Chromium/Chrome history example:

~~~bash
sqlite3 -readonly -header -column "$snapshot_dir/history-snapshot.sqlite" "SELECT v.id, datetime(v.visit_time/1000000.0-11644473600,'unixepoch') AS utc, u.url, u.title FROM visits AS v JOIN urls AS u ON u.id=v.url ORDER BY v.visit_time DESC LIMIT 100;"
~~~

These first 100 results are a starting page, not a complete search. To search the **whole matching time window** with an optional literal URL clue, run this parameterized query against the verified snapshot. Times must contain an explicit offset; the example format is synthetic. It displays up to 500 matching rows and explicitly reports when you need to narrow further.

~~~bash
read -r -p 'Verified snapshot database path: ' snapshot_file
read -r -p 'Schema (firefox or chromium): ' browser_kind
read -r -p 'Start ISO time, e.g. 2020-01-02T00:00:00+00:00: ' start_iso
read -r -p 'End ISO time with offset: ' end_iso
read -r -p 'Literal URL substring, or Enter for all in window: ' url_clue
python3 - "$snapshot_file" "$browser_kind" "$start_iso" "$end_iso" "$url_clue" <<'PY'
import csv, datetime, pathlib, sqlite3, sys
path, kind, start, end, clue = sys.argv[1:]
def seconds(value):
    parsed = datetime.datetime.fromisoformat(value)
    if parsed.tzinfo is None: raise ValueError('An explicit time-zone offset is required')
    return parsed.timestamp()
lo, hi = seconds(start), seconds(end)
if hi <= lo: raise ValueError('End must be after start')
if kind == 'firefox':
    query = """SELECT v.id, datetime(v.visit_date/1000000.0,'unixepoch'), p.url, p.title
               FROM moz_historyvisits v JOIN moz_places p ON p.id=v.place_id
               WHERE v.visit_date >= ? AND v.visit_date < ? AND instr(lower(p.url),lower(?)) > 0
               ORDER BY v.visit_date LIMIT 501"""
    parameters = (int(lo*1000000), int(hi*1000000), clue)
elif kind == 'chromium':
    query = """SELECT v.id, datetime(v.visit_time/1000000.0-11644473600,'unixepoch'), u.url, u.title
               FROM visits v JOIN urls u ON u.id=v.url
               WHERE v.visit_time >= ? AND v.visit_time < ? AND instr(lower(u.url),lower(?)) > 0
               ORDER BY v.visit_time LIMIT 501"""
    parameters = (int((lo+11644473600)*1000000), int((hi+11644473600)*1000000), clue)
else: raise ValueError('Use firefox or chromium')
connection = sqlite3.connect(pathlib.Path(path).resolve(strict=True).as_uri()+'?mode=ro', uri=True)
try:
    rows = connection.execute(query, parameters).fetchall()
    writer = csv.writer(sys.stdout)
    writer.writerow(['record_id','utc','url','title'])
    writer.writerows(rows[:500])
    if len(rows) > 500: print('MORE MATCHES: narrow the time window or URL clue; this is not the complete result.')
    elif not rows: print('No matching retained rows in this snapshot/window.')
finally: connection.close()
PY
~~~

For **Chromium downloads**, first check the schema. The following query applies when `downloads` has `id`, `target_path`, `start_time`, `state`, and `downloads_url_chains` has `id`, `chain_index`, `url`:

~~~bash
sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.schema downloads'
sqlite3 -readonly "$snapshot_dir/history-snapshot.sqlite" '.schema downloads_url_chains'
sqlite3 -readonly -header -column "$snapshot_dir/history-snapshot.sqlite" "SELECT d.id, d.target_path, datetime(d.start_time/1000000.0-11644473600,'unixepoch') AS start_utc, d.state, c.chain_index, c.url FROM downloads AS d LEFT JOIN downloads_url_chains AS c ON c.id=d.id ORDER BY d.start_time, c.chain_index;"
~~~

`target_path` is the local destination; `url` is a transfer/redirect URL. Multiple rows with one download ID can represent its ordered URL chain. Interpret `state` using that browser version's [stored state definitions](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/download_database.cc); do not treat every record as a completed download. Match the actual file and transfer information when completion matters. If an older schema lacks a named field/table, preserve its schema and use the compatible artifact rather than adding columns.

For **Firefox download annotations**, if the verified snapshot actually contains `moz_annos`, `moz_anno_attributes` and `moz_places` with these fields, inspect them with this read-only query:

~~~bash
sqlite3 -readonly -header -column "$snapshot_dir/history-snapshot.sqlite" "SELECT p.url, a.name, n.content FROM moz_annos AS n JOIN moz_anno_attributes AS a ON a.id=n.anno_attribute_id JOIN moz_places AS p ON p.id=n.place_id WHERE a.name LIKE 'downloads/%' ORDER BY p.id, a.name;"
~~~

Look for the exact destination-file URI or metadata entry requested. Decode a `file://` URI's percent escapes only when needed and keep the original URI. Firefox download storage varies by version; no rows in this particular annotation query do not prove there were no downloads. The history queries above and the actual schema remain separate sources of evidence. [Firefox Places](https://firefox-source-docs.mozilla.org/browser/places/architecture-overview.html) · [Mozilla time units](https://firefox-source-docs.mozilla.org/nspr/reference/prtime.html) · [Chromium history implementation](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/visit_database.cc).

🟩 **VERIFY:** Match user/profile, URL, timestamp unit/epoch and row identity. Firefox PRTime uses microseconds from 1970; Chromium's time representation uses microseconds from 1601 for these history fields. A private session, sync/import, deleted history or unsupported schema can limit attribution. Do not open a suspicious recovered URL to verify it.

✍️ **RECORD ANSWER:** Return the requested URL, title, destination path or UTC/local timestamp in the question's format. Keep the profile path, snapshot time, query and record ID privately.

<a id="df36"></a>
### DF36 — Filter a supplied packet capture and read exact fields

🟦 **CHECK:** Is the question about a packet, connection, DNS name, address, port, protocol or time? Open the **supplied capture copy**; do not start an unrelated live capture or scan.

🟨 **INVESTIGATE:** In installed Wireshark: **File → Open** → select the capture copy. Set **View → Time Display Format** to the absolute/UTC format requested. Enter a display filter in the top filter bar and press **Enter**:

| Need | Display filter example; replace synthetic values |
|---|---|
| Either endpoint IPv4 address | `ip.addr == 192.0.2.10` |
| Sender IPv4 address | `ip.src == 192.0.2.10` |
| IPv6 endpoint | `ipv6.addr == 2001:db8::10` |
| A TCP port in either direction | `tcp.port == 4444` |
| A UDP port in either direction | `udp.port == 53` |
| DNS questions | `dns.flags.response == 0` |
| HTTP requests | `http.request` |
| Initial TCP SYN packets | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| One identified TCP stream | `tcp.stream == 0` (use the actual stream number) |

Select a packet and expand **Internet Protocol / Transmission Control Protocol / DNS / HTTP** in Packet Details. Right-click the exact field → **Copy → Value** where available. A display filter hides other packets; it does not remove them from the capture. [Wireshark display filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html).

If `tshark` is installed:

~~~bash
read -r -p 'Capture copy path: ' capture_file
tshark -n -r "$capture_file" -Y 'dns.flags.response == 0' -T fields -E header=y -e frame.number -e frame.time_epoch -e ip.src -e ipv6.src -e dns.qry.name
~~~

`-n` avoids name resolution; `-r` reads the saved file; `-Y` is a **display** filter. For local packet listings without tshark, an installed `tcpdump -nn -r "$capture_file"` can expose basic endpoints/protocols, but its filtering syntax differs.

🟩 **VERIFY:** Confirm source versus destination and whether NAT/proxying affects what the capture can establish. Use **Statistics → Endpoints / Conversations** for totals and inspect whether “Limit to display filter” is enabled. One packet's destination is not automatically the attacker; interpret the exchange and clue.

✍️ **RECORD ANSWER:** Return the exact field, packet/frame number, count, protocol or time requested. Keep the display filter and frame number so the result can be reproduced.

<a id="df37"></a>
### DF37 — Follow a stream, inspect HTTP/FTP and export a transferred object

🟦 **CHECK:** A request/response or transferred file can span many packets. TCP retransmissions and segmentation make “copy the largest packet” unreliable. TLS/SSH contents remain encrypted without the appropriate authorized session keys.

🟨 **INVESTIGATE:** In Wireshark, select a relevant packet → **Analyze → Follow → TCP Stream** (or the supported protocol stream). Inspect **both directions**, then switch direction if the question asks only for the client's request or server's response. Use the actual stream selector; stream 0 is not universally the interesting connection. Search for the specific username, command, URI or marker requested.

For HTTP, read `Host`, request method/path, response status and object metadata. For FTP, distinguish control-channel commands/replies from its separate data transfer. For DNS, match query and response rather than treating every response record as a user-typed name. HTTP Basic credentials, if the supplied exercise asks for them, are Base64-encoded `username:password`; decode only that supplied header privately and preserve the colon semantics. Do not use recovered credentials to log into another system.

If the needed object is supported: **File → Export Objects → HTTP** → select the matching object by hostname/content type/size → **Save** into a new private directory. Then use DF08/DF11 to identify/hash the exported bytes. Do not execute it. An installed tshark can export into a new folder:

~~~bash
read -r -p 'Capture copy path: ' capture_file
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && objects_dir=$(mktemp -d "$case_dir/http-objects.XXXXXX"); then
tshark -n -r "$capture_file" --export-objects "http,$objects_dir"
find "$objects_dir" -maxdepth 1 -type f -print
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

🟩 **VERIFY:** Confirm the object belongs to the requested stream/transaction and was completely captured. Missing segments or capture truncation can prevent reconstruction. HTTPS may reveal IPs, ports, and some handshake metadata while hiding application content; a TLS server private key alone is not a universal decryption key for modern sessions. [Wireshark stream following](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) · [tshark export options](https://www.wireshark.org/docs/man-pages/tshark.html) · [TLS decryption requirements](https://wiki.wireshark.org/TLS).

✍️ **RECORD ANSWER:** Submit the requested URI, message, transferred filename or **exported object's** hash. Do not hash the entire PCAP when the question asks for the downloaded file.

<a id="df38"></a>
### DF38 — Read certificate identities, validity and public-key fingerprints

🟦 **CHECK:** Distinguish a certificate's **subject**, **issuer**, **serial**, **SAN**, **certificate fingerprint**, a **public-key fingerprint**, and a **file checksum**. They are not interchangeable.

🟨 **INVESTIGATE:** For a PEM public certificate:

~~~bash
read -r -p 'Certificate copy path: ' certificate_file
openssl x509 -in "$certificate_file" -noout -subject -issuer -dates -serial -fingerprint -sha256
openssl x509 -in "$certificate_file" -noout -ext subjectAltName
~~~

For an actual DER certificate, add `-inform DER`. If you need all decoded certificate fields, use `openssl x509 -in "$certificate_file" -noout -text` and inspect the requested extension/algorithm. A file beginning `BEGIN PRIVATE KEY` is a different secret artifact; do not expose its body while looking for a public certificate.

For an SSH public key, use DF23's `ssh-keygen -lf ... -E sha256`. For a certificate's public key, `openssl x509 -in "$certificate_file" -pubkey -noout` prints the public key, but it is not the same value as `-fingerprint`. Use exactly the hash/key encoding the question specifies. [OpenSSL x509](https://docs.openssl.org/3.0/man1/openssl-x509/).

🟩 **VERIFY:** Match the correct certificate within a chain and the requested algorithm. The issuer field is a claim in the certificate; listing it does not validate the chain. A certificate fingerprint hashes the certificate representation, not necessarily the original PEM file's bytes; use DF11 only for a file-hash question.

✍️ **RECORD ANSWER:** Copy the requested subject/SAN/serial/fingerprint/date with the specified separators and case. Preserve UTC/GMT semantics of validity dates.

## 7 · Optional supplied-artifact and recovery questions

These cards are for a clue that actually requires them. They are not instructions to acquire a whole live disk or install a large forensic toolchain during every image session.

<a id="df39"></a>
### DF39 — Inspect Trash and preserve a deleted file that is still open

🟦 **CHECK:** Was a file moved to a desktop Trash directory, unlinked while a process still holds it, or deleted from a disk image? These are different recovery paths. Do not restore/delete the original location before preserving evidence.

🟨 **INVESTIGATE:** For the current user's desktop Trash, inspect `~/.local/share/Trash/files` and corresponding `~/.local/share/Trash/info/*.trashinfo`. The info file records an original path and deletion time; a percent-encoded path needs URL decoding using DF14. Retain a deletion timestamp without an explicit offset as recorded until its time zone can be justified. Other mounted volumes may use their own `.Trash`/`.Trash-UID` directories, and another user's Trash has a different home/UID. [FreeDesktop Trash specification](https://specifications.freedesktop.org/trash-spec/latest/).

For an already installed `lsof`, list open unlinked files:

~~~bash
sudo lsof -nP +L1
~~~

Select the exact PID and **numeric file descriptor**, then inspect without stopping the process:

~~~bash
read -r -p 'Exact PID from lsof: ' evidence_pid
read -r -p 'Numeric file descriptor only, without r/w suffix: ' evidence_fd
sudo readlink -- "/proc/$evidence_pid/fd/$evidence_fd"
sudo stat -L --printf='type=%F size=%s inode=%i\n' "/proc/$evidence_pid/fd/$evidence_fd"
~~~

Only when it is the intended **regular file**, copy its currently accessible bytes to a new output:

~~~bash
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && recovery_dir=$(mktemp -d "$case_dir/open-deleted.XXXXXX"); then
sudo cat "/proc/$evidence_pid/fd/$evidence_fd" > "$recovery_dir/recovered-copy"
sha256sum -- "$recovery_dir/recovered-copy"
file -- "$recovery_dir/recovered-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

Do not read arbitrary sockets, pipes or devices through this method. A running writer may still change the file, and the descriptor can close or be reused; record PID/start time/descriptor/path and source metadata before and after. Use `/proc/PID/exe` for a deleted executable as in DF29 rather than assuming it has an ordinary open FD. [Debian proc filesystem](https://manpages.debian.org/bookworm/manpages/proc.5.en.html).

🟩 **VERIFY:** Check the recovered copy's content and whether a concurrent change or descriptor reuse invalidates the association. Recovery is not guaranteed. Closing the last process handle can remove this opportunity, so preserve it before remediation.

✍️ **RECORD ANSWER:** Return the original path, deletion metadata, recovered content or hash requested. The new recovery-directory name is not the original filename.

<a id="df40"></a>
### DF40 — Inspect a supplied disk image without mounting it writable

🟦 **CHECK:** Use this only when the exercise supplies a disk/partition image and the installed tools support its format. Do not run `fsck`, repair, partitioning or writable mounting against the original. A sector offset is not a byte offset.

🟨 **INVESTIGATE:** With already approved Sleuth Kit tools, read the supplied image/acquisition notes for the **logical sector size in bytes** before interpreting its partition table. `512` and `4096` are examples, not values to guess; a raw image may not store this detail. If it is unknown, record that blocker before assuming an offset. Use the established value consistently while recording the image hash and partition table:

~~~bash
read -r -p 'Supplied disk-image copy path: ' disk_image
read -r -p 'Established logical sector size in bytes: ' sector_size
sha256sum -- "$disk_image"
mmls -b "$sector_size" "$disk_image"
~~~

For a partitioned disk, take the **Start** sector of the actual filesystem partition from `mmls`. For a filesystem-only image, the offset is normally 0; confirm its supplied format. Keep `-o` as a count of sectors of the established size; do not multiply the start sector into bytes. Every command below passes the same logical sector size with `-b`.

~~~bash
read -r -p 'Filesystem start sector from the image layout: ' fs_offset
fsstat -b "$sector_size" -o "$fs_offset" "$disk_image"
fls -r -p -b "$sector_size" -o "$fs_offset" "$disk_image"
fls -r -d -p -b "$sector_size" -o "$fs_offset" "$disk_image"
~~~

Read names/inodes from the relevant directory; recursive `fls` cannot traverse every deleted-directory structure. To extract a specific inode's file bytes:

~~~bash
read -r -p 'Exact inode/metadata identifier from fls: ' file_inode
if [ -n "${case_dir:-}" ] && [ -d "$case_dir" ] && image_dir=$(mktemp -d "$case_dir/disk-file.XXXXXX"); then
icat -b "$sector_size" -o "$fs_offset" "$disk_image" "$file_inode" > "$image_dir/recovered-copy"
file -- "$image_dir/recovered-copy"
sha256sum -- "$image_dir/recovered-copy"
else
    printf 'No output was created: complete DF02 or resolve the working-folder error first.\n'
fi
~~~

Use only the exact supported image/sector-size parameters established above. Add `-r` to the `icat` command only when attempting recovery of the selected deleted entry. An error or zero-byte output is not successful recovery. [mmls](https://manpages.debian.org/bookworm/sleuthkit/mmls.1.en.html) · [fls](https://manpages.debian.org/bookworm/sleuthkit/fls.1.en.html) · [icat](https://manpages.debian.org/bookworm/sleuthkit/icat.1.en.html).

🟩 **VERIFY:** Confirm the correct partition, inode/name association, expected file type and completeness. Overwritten blocks, deleted metadata, encryption and unsupported filesystems can prevent recovery; do not claim that a matching filename proves recovered bytes are intact.

✍️ **RECORD ANSWER:** Return the requested original path, inode, partition start, recovered string or hash. Include units only as requested, and keep recovery parameters in notes.

<a id="df41"></a>
### DF41 — Inspect a supplied memory image with matching Linux symbols

🟦 **CHECK:** This is an optional supplied-memory exercise, not a reason to load acquisition modules or reboot the live image. Determine the dump format, captured OS/kernel and installed Volatility version. Linux analysis needs matching symbol information; `uname -r` on your analysis computer does not identify a different captured kernel.

🟨 **INVESTIGATE:** In an approved Volatility 3 installation, inspect its available plugins first:

~~~bash
read -r -p 'Full path to the approved Volatility3 vol.py: ' volatility_cli
read -r -p 'Supplied memory-image copy path: ' memory_image
python3 "$volatility_cli" --help
~~~

Use the exact plugin name shown by that installation. Typical Volatility 3 forms include:

~~~bash
python3 "$volatility_cli" -f "$memory_image" banners.Banners
python3 "$volatility_cli" -f "$memory_image" linux.pslist.PsList
~~~

The banner helps identify the captured kernel. Follow the installed tool's documented symbol-directory procedure with the exercise's matching symbols; do not select a roughly similar kernel just to remove an error. Depending on version, the available Linux plugins may also cover process trees, Bash history, loaded modules and mapped ELF files. Read `--help` for the chosen plugin before adding options. [Volatility 3 Linux tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) · [Linux symbol tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html).

🟩 **VERIFY:** Resolve unsatisfied symbol/layer requirements before trusting rows. Correlate the process name, PID/PPID and the captured state; strings alone can be stale memory fragments. Tool limitations and a missing plugin are not evidence that the process did not exist.

✍️ **RECORD ANSWER:** Return the requested PID, process, recovered command or module from the supported analysis. Keep dump hash, tool version, kernel/symbol identity and plugin invocation privately.

<a id="df42"></a>
### DF42 — Handle an explicitly supplied password-hash exercise

🟦 **CHECK:** Only use this branch when the prompt supplies an offline hash challenge and permits recovering its password. A file checksum, salted password hash, encrypted file and account lock marker are different things. A `$6$` crypt string is not a plain file SHA-512 digest; `$y$` is a yescrypt format marker. Do not infer the full algorithm solely from a hexadecimal string's length.

🟨 **INVESTIGATE:** Preserve the supplied hash file and read its documented format, salt and username fields. Start with any supplied wordlist/key clue. With an already approved John the Ripper installation that supports that format:

~~~bash
read -r -p 'Supplied exercise hash-file path: ' hash_file
read -r -p 'Supplied or explicitly permitted wordlist path: ' wordlist_file
john --wordlist="$wordlist_file" "$hash_file"
john --show "$hash_file"
~~~

Read all format/autodetection warnings. If the installed version needs `--format=...`, use only the exact supported format established by the clue and its help; do not force a raw hash mode for a salted crypt record. The tool writes recovery/session state (including recovered secrets), so keep its output private. Stop with **Ctrl+C** after the deliberately bounded wordlist attempt if it is not yielding useful progress; do not start an unbounded incremental search within the four-hour route. Do not test recovered values against live accounts or unrelated systems. [John usage examples](https://www.openwall.com/john/doc/EXAMPLES.shtml).

🟩 **VERIFY:** `--show` must associate the recovered value with the specific supplied record. Verify the format/record, not an old unrelated pot-file entry or a similarly named account. Unsupported formats and no wordlist match mean unresolved, not an empty password. A recovered password is sensitive evidence.

✍️ **RECORD ANSWER:** Enter only the particular password or identity requested, exactly as recovered, in its private answer file. Do not publish it in this repository or copy unrelated account hashes.

## 8 · Correlate and finish

<a id="df43"></a>
### DF43 — Build a small evidence timeline without overclaiming attribution

🟦 **CHECK:** For “who did what, when, and from where,” identify the required links: account/session → process/action → target artifact. No single file owner, timestamp, current connection or username string automatically proves the entire chain.

🟨 **INVESTIGATE:** Build a private table for only the relevant records:

| Time + explicit zone/uncertainty | Source file/event/row | Account or UID | PID + boot/start time if relevant | Action and target | What this proves |
|---|---|---|---|---|---|
| Fill from evidence | Preserve exact locator | Preserve the actual field | Distinguish reused PIDs | Record success/failure | Keep observation separate from inference |

Use DF24–DF26 for authentication/sudo/audit, DF29 for live process identity, DF32 for package transactions, DF33 for web/service logs and DF35–DF37 for browser/network records. Preserve the original event order and timestamp precision. Normalize to UTC only when the original offset or a justified conversion is known. Compare hostname, boot ID, session identifier, audit serial, source IP and file hash where available.

🟩 **VERIFY:** Look for an independent supporting record. **Synthetic reasoning example:** “UID 1001 owns the script” supports ownership; “an audit event for the same script records login UID 1001 and successful execution at a particular time” supports a stronger action claim. A proxy address, shared account, forged log field or missing retention may limit who can be identified. Do not hide contradictory records.

✍️ **RECORD ANSWER:** Submit only the requested fact that the collected evidence supports. Keep the reasoning chain and uncertainties in notes; never fill an unknown year, user or IP with a plausible guess.

<a id="df44"></a>
### DF44 — Resolve an unanswered question or an answer that did not score

🟦 **CHECK:** Re-read the exact wording and answer format before doing a wider search. Confirm you edited the actual question file, not a backup, renamed copy or another user's Desktop.

🟨 **INVESTIGATE:** Check the specific failure mode:

| Symptom | Exact next check |
|---|---|
| Search finds nothing | Confirm path/case/hidden entries, permissions and mounted filesystems; expand one relevant root at a time with DF04. |
| Missing command/module | Use DF02's installed equivalent; record blocked tool/version rather than calling the evidence absent. |
| No auth text log | Search available rotations and journal/boot/time scope using DF24–DF25. |
| No matching old event | Check retention, permissions, UTC/local conversion and whether that event was ever logged. Do not enable new logging and call it historical evidence. |
| Unreadable decoded output | Recheck Base64 versus hex, byte/text encoding, transform order and supplied key. Inspect magic bytes before forcing text. |
| Wrong hash | Confirm algorithm, original versus decoded/extracted file, and text newline/BOM/line-ending differences. |
| Wrong time | Distinguish birth/mtime/ctime, epoch units, historical year and time-zone offset. |
| Wrong path/identity | Distinguish parent directory/basename/full path, symlink/target, UID/username, process owner/actor, local/peer port. |
| Browser query fails | Check actual profile/schema, WAL-consistent snapshot status and table/field names. Do not edit the original database to fit the query. |
| Answer saved but no score movement | Reopen exact file, inspect marker, spelling/case/spacing, save encoding/extension and the normal Scoring Report connection/update status. Do not alter scoring files or invent an answer. |

Inspect the saved answer without editing it:

~~~bash
read -r -p 'Full path to the actual answered question file: ' question_file
sed -n '1,180l' -- "$question_file"
~~~

`sed -n l` makes trailing spaces, tabs and `\r` visible. If the answer field is after line 180, run `sed -n 'l' -- "$question_file"` to inspect the entire file. Preserve the question's original format; do not rewrite the entire file simply because a score did not change.

🟩 **VERIFY:** Confirm evidence, requested field, exact saved answer and report status separately. Mark a question **verified**, **unresolved with exact reason**, or **blocked by unavailable evidence/tool** in your private worksheet. An unclear item should not consume the final recovery window or lead to destructive “tests.”

✍️ **RECORD ANSWER:** Keep one supported answer in the requested location. Record the unresolved next step privately if evidence is insufficient, then continue the timed image workflow.

## Primary references and scope

The cards link directly to relevant vendor/project documentation. The question families are a practical taxonomy inferred from these artifact types and the repository's prior methods; they are not a published scoring syllabus or a claim that every topic appears in CyberPatriot.

- [CyberPatriot current rules](https://www.uscyberpatriot.org/rules-book/) and [public archived training modules](https://www.uscyberpatriot.org/archived-training-modules/); the actual image's instructions control its answer format and permitted resources.
- [Debian bookworm release notes](https://www.debian.org/releases/bookworm/amd64/release-notes/ch-information.en.html), [Debian manpages](https://manpages.debian.org/bookworm/index.html), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html) and [Findutils](https://www.gnu.org/software/findutils/manual/html_mono/find.html).
- [GCHQ CyberChef](https://github.com/gchq/CyberChef), [Python standard library](https://docs.python.org/3/library/), [OpenSSL 3 documentation](https://docs.openssl.org/3.0/), and [GnuPG documentation](https://www.gnupg.org/documentation/).
- [SQLite backup](https://sqlite.org/backup.html) and [WAL behavior](https://sqlite.org/wal.html), [Firefox Places](https://firefox-source-docs.mozilla.org/browser/places/index.html), and [Chromium history source](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/history/core/browser/).
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) and [tshark manual](https://www.wireshark.org/docs/man-pages/tshark.html).
- [Sleuth Kit tool documentation](https://www.sleuthkit.org/sleuthkit/docs.php), [Volatility 3 Linux tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html), and [John usage examples](https://www.openwall.com/john/doc/EXAMPLES.shtml) for the explicitly optional supplied-artifact branches.

**Finish:** return to the [Debian hardening route](debian.md) after answering or preserving the relevant question evidence. Keep question contents, recovered secrets and image-specific notes private; leave this repository as a reusable methods guide.
