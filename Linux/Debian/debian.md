# Debian 12 — four-hour beginner guide

**Start with the timed plan below.** It puts accounts, passwords, updates, prohibited content and required services first. Use the [matching checklist](Checklists/debian-checklist.md) to record what you verified. The image README supplies the actual requirements and overrides every example here; a generic guide cannot know the hidden point values.

## Four-hour route

| Elapsed time | What to do | Finish condition |
|---|---|---|
| **0:00–0:10** | [D01–D02: README, recovery terminal, backup](#d01) | Allowed-user/service list, starting score, recovery access |
| **0:10–0:45** | [D06–D07: trust sources and start updates](#d06), then [D03–D05: users/groups/sudo](#d03); finish [D08](#d08) after APT is free | Accounts match README; update errors resolved |
| **0:45–1:30** | [D09–D12: password policy, lockout, passwords](#d09) | Fresh ordinary login and admin sudo work |
| **1:30–1:55** | [D13–D16: software/media and desktop](#d13) | Banned items removed; no guest/autologin; working screen lock |
| **1:55–2:30** | [D17: listeners](#d17), only the [required service cards](#services), then [D26: firewall](#d26) | Required new client connections work; unapproved exposure removed |
| **2:30–3:10** | [D27–D34: permissions, privileges, startup jobs and redirects](#d27) | Specific dangerous permissions/launchers corrected |
| **3:10–3:30** | [D35–D39: logs, AppArmor, applicable system settings](#d35) | Fresh logging works; no required app broken |
| **3:30–4:00** | [D79–D80: fresh sessions, service tests, score and recovery](#d79) | Final verified result; fix regressions while time remains |

For a headless server, use the desktop time for required server roles. If there are several required roles, borrow time from optional system tweaks. **At 3:30, stop adding new hardening changes and start final verification.** An unfamiliar item gets an exact follow-up note after about five minutes; keep moving unless it prevents login, required service operation or scoring. Advanced D40–D78 are lookup cards for an actual symptom or explicit requirement.

## Copy, paste and edit correctly

- **Terminal commands** are in `bash` blocks. On most desktops, paste with **Ctrl+Shift+V**. Read a block first and run it one command at a time. Do not paste the whole guide.
- **Configuration text** is in `text` blocks. First open the stated file with `sudo nano /exact/path`, then paste the settings **inside the editor**. Replace an existing active value; do not add repeated copies. `#` starts a comment in the configuration examples where indicated.
- **Nano:** arrows move; **Ctrl+W** searches; **Ctrl+O**, **Enter** saves; **Ctrl+X** exits. For `visudo`, select nano if offered; if it opens Vim, press **i** to edit, then **Esc**, type **:wq**, **Enter** to save; use **:q!** to abandon an edit. `visudo` checks sudoers syntax before accepting it.
- **Replace placeholders:** `USER`, `ADMIN`, `GROUP`, `PACKAGE`, `UNIT`, `CLIENT_SUBNET`, `SERVER_IP`, `PORT` and `/EXACT/PATH` mean values you just identified. Example: `sudo deluser USER sudo` becomes `sudo deluser alice sudo` only when `alice` is the exact unauthorized member. Do not type angle brackets or literally use `USER`.
- **SQL blocks** belong inside the named MariaDB/PostgreSQL prompt; `exit;` leaves MariaDB and `\q` leaves PostgreSQL. Run `sudo` commands in a normal terminal, not in SQL.
- **A failed command is a stop sign for that step.** No output from a search normally means no match; `command not found` means the check did not run. An absent feature is N/A only if it is not required. Do not install a server merely to satisfy an optional check.
- **Missing helper:** `getfacl`/`setfacl` → package `acl`; `getcap`/`setcap` → `libcap2-bin`; `faillock` → `libpam-modules-bin`; `aa-status` → `apparmor` (`aa-enforce` → `apparmor-utils`). Install only a needed helper with `sudo apt install PACKAGE`, after repository checks and when no other installer is running.
- **After a small related change:** run its verification, test the affected login/service, refresh the Scoring Report and record the actual result. A successful command is not proof that a required service still works or that points were awarded.

## Core workflow

<a id="d01"></a>

### D01 — Read the image README and write your allowed list

Open the README on the VM desktop. Write down these five things before changing anything:

| Item | Copy from the image README |
|---|---|
| Administrators | Exact account names; include the account you are using |
| Ordinary users and groups | Exact names and memberships |
| Protected passwords | Accounts whose passwords must stay unchanged |
| Required services | Service, port, allowed clients, and one way to test it |
| Prohibited content | Software, games, media and other banned files |

Record the starting score and report time. Open any forensic questions before removing accounts/files; preserve their required evidence or finish those questions using the [complete Debian forensics guide](forensics.md). Continue here for hardening. Do not post image passwords or evidence in this repository.

**Done:** you can decide whether each user, service and file is allowed using that list.

<a id="d02"></a>

### D02 — Confirm Debian 12, keep recovery access, save configuration

Open Terminal from the desktop application menu. **Before the first `sudo` command**, check these command names:

```bash
builtin type -a sudo passwd apt ls
```

Expect trusted system executables such as `/usr/bin/sudo`, `/usr/bin/passwd`, `/usr/bin/apt`, and `/usr/bin/ls` (`/bin` equivalents can be legitimate). An unexpected alias/function or first result under `/tmp`/a user-writable directory needs the exact override repair in [D47](#d47) before you use that name. A normal user's `~/.local/bin` existing in PATH is not itself a finding.

Then run:

```bash
cat /etc/os-release
id
sudo -v
```

Expect Debian `VERSION_ID="12"` and `bookworm`. Use this guide for that release; do not upgrade to another release. `sudo` asks for **your current account's password**; nothing appears while typing. If sudo is unavailable but the README provides authorized root access, use `su -` and its root password. In that root shell omit the leading `sudo` from administrative commands; keep a separate ordinary-user session for desktop settings and password/login tests. Do not grant yourself unapproved privileges as a workaround.

Open a **second terminal**, run `sudo -i` (or `su -` again in the authorized root-only case), and leave that root terminal open until final checks. Run the remaining guide in the ordinary terminal. This root terminal is your recovery route if a PAM/sudo change fails.

Save the starting configuration once:

```bash
sudo install -d -m 700 /root/cp-backup
sudo cp -an /etc /root/cp-backup/
sudo test -f /root/cp-backup/etc/passwd && printf 'Configuration backup exists\n'
```

**Expected:** `Configuration backup exists`. This saves configuration, not user files or database content. Do not restore the whole `/etc` directory at once.


<a id="accounts"></a>
<a id="stage-3"></a>

## Accounts and updates

<a id="d03"></a>

### D03 — Remove confirmed unauthorized human accounts

**Check:** read the local human account list, administrator list and UID-0 list:

```bash
awk -F: '$3 >= 1000 && $3 < 65534 {print $1, "UID=" $3, "HOME=" $6, "SHELL=" $7}' /etc/passwd
getent group sudo
awk -F: '$3 == 0 {print $1, "UID=" $3, "HOME=" $6}' /etc/passwd
```

Normally only `root` has UID 0. The UID filter is a starting list: also read `getent passwd` for human-looking accounts deliberately placed below 1000. Keep service accounts such as `www-data`, `messagebus`, `sshd`, `nobody` and database users when their package/service needs them.

**Fix:** for a confirmed unauthorized ordinary human account, replace `USER` with its exact name. Run `id -u USER` and `whoami` first. **Do not use the deletion block if the target UID is `0`, the target is your current account, or it is a required service account.** Also compare the target UID in `getent passwd`: if another account shares it, do not terminate/delete it using this ordinary-account path. Use the separate UID-0 procedure below for an extra root-equivalent entry. After the evidence step:

```bash
sudo passwd -l USER
sudo usermod --expiredate 1970-01-02 USER
sudo deluser USER
getent passwd USER
```

**Expected:** the final command prints nothing. If `deluser` reports the user is still logged in/in use, first recheck that its UID is nonzero and it is not your current account, then run `sudo loginctl terminate-user USER` and retry `sudo deluser USER`. If processes remain, inspect `ps -u USER -f` and remove their identified unauthorized launcher using D17/D30/D31; do not force removal of a UID-0 or required account. `deluser` without `--remove-home` preserves its files for separate review. Locking the password alone does not block every authentication method and may not satisfy an account-removal requirement; the expiration is temporary containment until removal. Review a removed user's leftover home for prohibited files in D14 and launch jobs in D30–D32.

**Extra UID-0 entry:** never run broad deletion against UID 0 or edit the real `root` entry. In the retained root terminal, use `vipw` to remove only the identified extra account line, then `vipw -s` to remove that same name from shadow. Use `vigr`/`vigr -s` only to remove that name from supplementary member lists. Re-run the UID-0 command: only the real root account should remain. If you cannot identify the entry confidently, record it for your team's experienced operator and continue.

<a id="d04"></a>

### D04 — Create required users and repair group memberships

**Check each required name:**

```bash
id USER
getent group GROUP
```

Choose the matching action below; replace capitalized names before pasting.

| Needed result | Command |
|---|---|
| Missing required human user | `sudo adduser USER` — enter a unique strong password; press Enter for optional name/phone fields |
| Missing required group | `sudo addgroup GROUP` |
| User belongs to a required group | `sudo adduser USER GROUP` |
| User must leave a supplementary group | `sudo deluser USER GROUP` |
| Approved administrator gets sudo | `sudo adduser ADMIN sudo` |
| Ordinary user loses sudo | `sudo deluser USER sudo` |
| README requires a different primary group | `sudo usermod -g GROUP USER` |

Also check privileged groups with `getent group sudo adm shadow disk docker lxd incus`. Membership is justified by the README and required tasks; `disk`, `shadow`, `docker` and similar groups are not normal convenience groups. Remove the exact unauthorized membership with the same `deluser USER GROUP` command. Keep required service memberships.

**Verify:** repeat `id USER`; the required groups are present and forbidden groups absent. Group changes take effect in a fresh login. Test another approved administrator before changing your own membership.

<a id="d05"></a>

### D05 — Remove unauthorized sudo and polkit grants

🟦 **CHECK**
~~~bash
sudo visudo -c
sudo grep -RnsE 'NOPASSWD|!authenticate|ALL[[:space:]]*=' /etc/sudoers /etc/sudoers.d
sudo -l -U USER
sudo grep -RnsE 'addRule|polkit.Result.YES|AUTH_ADMIN|return true|Result(Any|Active|Inactive)[[:space:]]*=[[:space:]]*yes' /etc/polkit-1/rules.d /etc/polkit-1/localauthority /var/lib/polkit-1/localauthority 2>/dev/null
~~~

🟨 **FIX**

**Sudo group:** remove the unapproved member with sudo deluser USER sudo.

**Sudoers file — use `visudo`, which rejects broken syntax:**
1. Open the exact file reported by grep: sudo visudo -f /etc/sudoers.d/FILENAME. For the main file, use sudo visudo.
2. Delete the exact unauthorized user/group grant or NOPASSWD rule. Keep the normal %sudo ALL=(ALL:ALL) ALL administrator rule if required.
3. Save and exit; visudo validates syntax.

**Polkit rule:**
1. Open the exact local file returned by grep: sudo nano /etc/polkit-1/rules.d/FILENAME.rules.
2. If it contains an unconditional grant to all users (for example return polkit.Result.YES without a valid identity/action restriction), move the confirmed planted file out of the active directory: sudo mv /etc/polkit-1/rules.d/FILENAME.rules /root/FILENAME.rules.disabled.
3. If the file also contains legitimate rules, delete only the offending rule block.
4. For a legacy `.pkla` file, inspect its `Identity=`, `Action=` and `ResultAny`/`ResultActive`/`ResultInactive` fields. Remove only an unauthorized broad `yes` grant for an ordinary user/group; preserve legitimate device/session policy. Edit the exact file with `sudo nano /EXACT/FILE`.
5. Do not remove packaged rules under /usr/share/polkit-1.

**Verify**
~~~bash
sudo visudo -c
sudo -l -U USER
sudo find /etc/polkit-1/rules.d -type f -print
~~~
The unauthorized grant is gone; approved admin sudo and normal desktop authentication still work.

<a id="d06"></a>

### D06 — Repair repositories and package-manager overrides

Inspect before running package operations:

```bash
sudo grep -RnsE '^(deb |deb-src |Types:|URIs:|Suites:|Components:|Signed-By:|Trusted:|Enabled:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
sudo grep -RnsE '(Pre|Post)-Invoke|Pre-Install-Pkgs|AllowInsecure|AllowWeak|AllowUnauthenticated|AllowDowngradeToInsecure|Verify-Peer|Verify-Host|Check-Valid-Until|Proxy' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
sudo grep -Rns . /etc/apt/preferences /etc/apt/preferences.d 2>/dev/null
apt-mark showhold
```

Open the file named by the first command, for example `sudo nano /etc/apt/sources.list` or `sudo nano /etc/apt/sources.list.d/debian.sources`. Edit that existing file; do not create a second copy of the same repository. Normal Debian 12 entries are:

```text
deb https://deb.debian.org/debian bookworm main non-free-firmware
deb https://deb.debian.org/debian bookworm-updates main non-free-firmware
deb https://security.debian.org/debian-security bookworm-security main non-free-firmware
```

Keep legitimate required `contrib`/`non-free` components or vendor repositories. For `.sources` files, repair the existing `URIs`, `Suites`, `Components` and `Signed-By` fields instead. Use `bookworm`, `bookworm-updates` and `bookworm-security`, not `stable`, `trixie`, Ubuntu suites or an attacker-controlled source.

Use `apt-config dump` to verify effective options and any custom `Dir::Etc` configuration paths. Remove unauthorized trust/signature bypasses (`trusted=yes`, `Trusted: yes`, `AllowUnauthenticated`) and unexplained proxy/pinning settings. Investigate package hooks that execute unexpected programs; ordinary Debian hooks are legitimate. If a hold blocks a required security update, release **that package only** with `sudo apt-mark unhold PACKAGE`.

🟩 **VERIFY — Done:** the intended Debian signing key is used, security updates have an eligible source, and no unexplained override blocks or replaces them. Do not bypass a signature error.

**If your file uses `.sources` format:** its Debian entries should have `Types: deb`, `URIs: https://deb.debian.org/debian`, `Suites: bookworm bookworm-updates`, `Components: main non-free-firmware`, and `Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg`. Use a separate stanza for `URIs: https://security.debian.org/debian-security` and `Suites: bookworm-security`, with the same components/keyring. Keep required `contrib`/`non-free` components. A blank line separates stanzas.

**What to remove:** a locally planted `trusted=yes`/`Trusted: yes`, `AllowUnauthenticated "true"`, or signature-verification bypass. Open the exact file reported above with `sudo nano /exact/file`, remove just that directive, then save. If a package hook launches an unknown file from a user-writable directory, investigate [D71](#d71) before executing APT.

<a id="d07"></a>

### D07 — Install available updates and needed policy tools

```bash
sudo apt update
```

**Stop here if the update reports source, signature or download errors.** Resolve them before upgrading against stale indexes. If another legitimate package operation holds the lock, let it finish; do not delete lock files. After a successful update:

```bash
apt-cache policy
apt -s upgrade
sudo apt upgrade
```

Read the proposed changes. Keep the required release, applications and services. If prompted about a modified configuration file, inspect the diff before choosing; a package maintainer's version can discard required settings.

Check a required application that remains outdated:

```bash
apt-cache policy PACKAGE
sudo apt install --only-upgrade PACKAGE
```

Include installed Firefox ESR and required server packages. Keep the upgrade terminal open while reading/account review continues, but wait for it to finish before another APT command or PAM edit. Do not run two package operations at once. A held-back package needs its dependency/pinning issue resolved; do not use a blind `full-upgrade`. Install the tools used below if missing:

```bash
sudo apt install libpam-pwquality unattended-upgrades acl libcap2-bin
```

🟩 **VERIFY — Done:** updates finish without unresolved signature/dependency errors; `apt list --upgradable` has no unexplained pending required update. Do not restart the VM merely to test this step.

**Package prompts:** read the removal list before entering `Y`. At a configuration-file prompt, choose `D` to see changes. Keep the current version (`N`/`O`) when it contains required service configuration, then repair the relevant setting using its card. Do not accept a replacement blindly. If packages were already interrupted, read `sudo dpkg --audit`; after confirming repositories/hooks are trusted and no installer is running, finish with `sudo dpkg --configure -a`, then review `sudo apt --fix-broken install` before accepting it.

<a id="d08"></a>

### D08 — Enable automatic security updates

Open `sudo nano /etc/apt/apt.conf.d/20auto-upgrades`. Set each key once; replace an existing `"0"` rather than adding duplicates:

```text
APT::Periodic::Enable "1";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Open `sudo nano /etc/apt/apt.conf.d/50unattended-upgrades`. In that file, set `Unattended-Upgrade::Automatic-Reboot "false";` outside the origins block. A missing Bookworm security pattern can be added to the existing `Origins-Pattern` block as:

```text
"origin=Debian,codename=bookworm-security,label=Debian-Security";
```

Remove conflicting unauthorized overrides in later fragments **and `/etc/apt/apt.conf`**, which is read after the fragments. Verify settings and complete the dry run before starting the timers:

```bash
apt-config dump | grep -E 'Periodic|Unattended-Upgrade|Automatic-Reboot'
sudo unattended-upgrade --dry-run --debug
sudo systemctl enable --now apt-daily.timer apt-daily-upgrade.timer
systemctl list-timers --all apt-daily.timer apt-daily-upgrade.timer
```

🟩 **VERIFY — Done:** timers are scheduled and the dry run accepts the expected security origin. The one-shot service can be inactive between runs; its timer should be waiting. A dry run with nothing to update is normal after D07.

<a id="passwords"></a>

## Passwords and authentication

**Example defaults when the README gives none:** 12 characters with upper/lowercase, digit and symbol; history 5; age 90 days maximum, 1 day minimum, 7-day warning; lockout after 5 failed attempts in 900 seconds for 900 seconds. Use a stronger existing compatible setting unless the image specifies otherwise. These are example policies, not known scoring thresholds.

<a id="d09"></a>

### D09 — Check the active PAM path for bypasses

```bash
dpkg-query -W libpam-runtime libpam-modules libpam-pwquality
grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth /etc/pam.d/common-account /etc/pam.d/common-password
sudo grep -RnsE 'pam_(permit|exec|script|succeed_if)|nullok|pam_unix|pam_faillock' /etc/pam.d
```

Open the identified file with `sudo nano /etc/pam.d/FILE`. An added early `auth sufficient pam_permit.so` can allow login without a password; remove that exact injected line. For `pam_exec.so`, read the referenced command and remove it only if it is an unauthorized login hook. A trailing `pam_permit` in a generated Debian stack is normal; do not delete every match. Remove the word `nullok` from active `pam_unix.so` authentication lines when empty passwords are prohibited; D12 also repairs affected accounts.

**D10–D11's exact examples apply to the local Debian Unix stack.** If legitimate `pam_sss`, `pam_winbind`, LDAP, fingerprint or other custom authentication changes its control flow, retain that integration and adapt its supported profile. Do not replace the file with a local-only example.

🟩 **VERIFY — Done:** you know which modules actually authenticate users and have removed only identified bypasses. Keep the D02 root console open through D12.

<a id="d10"></a>

### D10 — Enforce password quality and history

```bash
sudo pam-auth-update
sudo nano /etc/security/pwquality.conf
```

In the `pam-auth-update` screen, use arrow keys and **Space** to keep **Unix authentication** and **Pwquality password strength checking** selected; use **Tab → OK → Enter**. Preserve other required profiles; do not use `--force`. In `pwquality.conf`, set:

```text
minlen = 12
enforcing = 1
dictcheck = 1
usercheck = 1
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
enforce_for_root
```

Inspect existing `pwquality.conf.d` files and PAM-line options for conflicting requirements. On Bookworm, the main quality file is read after its drop-ins; PAM module options can override the file.

Run `sudo nano /etc/pam.d/common-password`. For the local stack from D09, place **one** history rule after quality and before Unix password storage. The relevant sequence is:

```text
password requisite pam_pwquality.so retry=3
password requisite pam_pwhistory.so remember=5 use_authtok enforce_for_root
password [success=1 default=ignore] pam_unix.so obscure use_authtok try_first_pass yescrypt
password requisite pam_deny.so
password required pam_permit.so
```

Preserve legitimate trailing modules and existing secure Unix options. Do not append a second copy of the stack. Bookworm's `pam_pwhistory` uses the module's `remember=` option; do not assume a newer `pwhistory.conf` procedure. Keep `yescrypt` rather than downgrading it to match an old checklist.

🟩 **VERIFY — Done:** quality → history → password storage appear in that order, with the same password token passed through. Test actual password rejection/acceptance while setting final passwords in D12.

**Verify the active lines:**

```bash
grep -nE 'pam_pwquality|pam_pwhistory|pam_unix|pam_deny|pam_permit' /etc/pam.d/common-password
grep -nEv '^[[:space:]]*(#|$)' /etc/security/pwquality.conf
```

Remove a conflicting `enforcing=0`, lower `minlen=`, or permissive credit option on the active PAM line; module options override the configuration file. Do not print `/etc/security/opasswd`: it contains password hashes. History starts collecting as passwords are changed; it cannot recover passwords from before history was enabled.

<a id="d11"></a>

### D11 — Enable failed-password lockout in the actual PAM stack

Run `sudo nano /etc/security/faillock.conf`. Replace active values or add a missing key once:

```text
deny = 5
fail_interval = 900
unlock_time = 900
silent
```

Remove/comment existing `even_deny_root` and `root_unlock_time` unless required; either can enable root lockout. Editing this policy file alone does **not** activate the module.

First run `grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth`. Continue with this example **only if `pam_unix.so` is the sole actual authenticator**, followed by `pam_deny.so`, `pam_permit.so`, and possibly optional modules. If it contains required `pam_sss`, `pam_winbind`, LDAP, fingerprint or other authentication, mark this item **needs specialist review** and continue to D12; do not substitute a local-only stack.

For the verified local stack, run `sudo nano /etc/pam.d/common-auth` and make its authentication block:

```text
auth required pam_faillock.so preauth
auth [success=2 default=bad] pam_unix.so
auth [default=die] pam_faillock.so authfail
auth requisite pam_deny.so
auth required pam_faillock.so authsucc
```

Preserve legitimate Unix options except prohibited `nullok`, plus existing legitimate optional trailing modules such as `pam_cap`. Replace the old authentication `pam_permit` line with `authsucc`; do not add a second complete block. The success jump is **2** because it skips `authfail` and `pam_deny`. Leave `common-account` unchanged for this layout.

**Verify with one ordinary account:** choose an approved ordinary account whose password is known and not protected from this test. In an administrator's **non-root** terminal:

1. Run `sudo faillock --user USER`. If the test account has old failures, clear only its tally with `sudo faillock --user USER --reset`.
2. Run `su - USER`, enter **one wrong password**, then run `sudo faillock --user USER` after returning to the administrator prompt. A failure entry should appear.
3. Run `su - USER` again and enter the correct password. After login, type `exit` to return to the administrator, then run `sudo faillock --user USER`: the failure tally should clear.

If no eligible known-password account exists, set an authorized account's final password in D12 first, then return for this test. Do not deliberately lock out the administrator or use a root terminal for the `su` test. This verifies the password-failure path and reset behavior; it does not disable all SSH-key access.

**Recovery — paste in the root terminal from D02 if new logins fail:**

```bash
cp -a /root/cp-backup/etc/pam.d/common-auth /etc/pam.d/common-auth
faillock --user USER --reset
```

If password changes fail after D10, restore that specific file instead:

```bash
cp -a /root/cp-backup/etc/pam.d/common-password /etc/pam.d/common-password
```

No restart is needed. Test a fresh login/password change before reapplying the correction. Keep current password hashes; do not restore `/etc/shadow` as a PAM fix. Do not rerun `pam-auth-update` after manual changes without reviewing its effect.

<a id="d12"></a>

### D12 — Set strong passwords, aging and root policy

**Test quality and history before setting minimum age:** use one approved ordinary local account whose password may be changed. Keep any temporary passwords private; do not use sample/shared passwords.

1. In the administrator terminal, run `sudo chage -m 0 USER` for this test account so the test can make consecutive changes; the final aging command below restores the intended minimum.
2. Run `su - USER` from the non-root administrator terminal and enter that user's current password. Inside its session, run `passwd`. Try a weak candidate to confirm rejection, then set a unique **strong temporary password A** that satisfies the configured quality rules.
3. Run `passwd` again, enter A as the current password, and set a different **strong final password B**.
4. Run `passwd` once more, enter B as the current password, then try A as the new password. Expect a **previously used password/history rejection**. Cancel with **Ctrl+C** if still prompted; B should remain the current password. A generic complexity rejection does not prove history, which is why A was first accepted as a strong password.
5. Type `exit` to return to the administrator. Confirm a fresh login accepts B, then apply aging below. If reuse was accepted, history is not working: repair D10, set a new final strong password and repeat the history test before marking it done.

Skip these changes on README-protected credentials. If no eligible test account exists, record that behavioral verification is pending; do not create an unauthorized test user.

Set a unique strong password for each **other** authorized human account, including a weak current-user password unless the README protects it. This also covers new accounts created in D04. Use the prompt, not a password embedded in a command:

```bash
sudo passwd USER
sudo passwd -S USER
```

Open `sudo nano /etc/login.defs`. Replace these active defaults once:

```text
PASS_MAX_DAYS 90
PASS_MIN_DAYS 1
PASS_WARN_AGE 7
UMASK 027
```

Apply aging to each appropriate existing human account:

```bash
sudo chage -M 90 -m 1 -W 7 USER
sudo chage -l USER
```

Do not age every service account. Do not force immediate expiration of required automation or a protected account. To find a remaining empty password without printing hashes:

```bash
sudo awk -F: '$2 == "" {print $1}' /etc/shadow
```

If direct root-password login is prohibited, first verify a separate approved administrator can elevate, then run `sudo passwd -l root`. Otherwise preserve the required root recovery account and secure its password. Never delete `root`.

🟩 **VERIFY — Done:** human accounts have usable strong passwords and matching aging; no prohibited empty password remains; a fresh ordinary login and `sudo -k` followed by `sudo -v` work. If `passwd -S` shows `L` for an authorized account, it is locked; `P` means it has a usable password and `NP` means no password. Quality and history rejection were tested before final aging, or a protected-account limitation was recorded. Root's `su - USER` alone does not test that user's password.

<a id="cleanup"></a>

## Software, files and desktop

<a id="d13"></a>

### D13 — Remove prohibited software and games

**Easiest GUI when available:** open **Software → Installed** (GNOME Software), or **Synaptic Package Manager → Status → Installed**. Compare installed programs with the README's ban list. The terminal route below works even without an app store.

```bash
dpkg-query -W -f='${binary:Package}\t${db:Status-Abbrev}\n'
```

`ii` means installed. If present, also run `flatpak list` and `snap list`. Common categories to review are games, peer-to-peer clients and unauthorized remote-access/security tools; a tool name alone does not establish a ban.

For one exact confirmed prohibited APT package:

```bash
apt -s purge PACKAGE
```

Read what would be removed. If required applications remain, run:

```bash
sudo apt purge PACKAGE
dpkg-query -W -f='${db:Status-Abbrev}\n' PACKAGE
```

**Expected:** absent/not-installed, not `ii`. For another manager, use `flatpak uninstall APP_ID` or `sudo snap remove SNAP_NAME` after confirming the ID in its list. Portable programs under `/opt`, `/usr/local` or a home need an exact-file check/removal in D14. Do not use wildcard purges or automatic dependency removal. If removal would take a required application with it, stop and record the dependency conflict.

<a id="d14"></a>

### D14 — Remove prohibited media and disguised files

**GUI:** File Manager → the user’s **Music, Videos, Downloads, Desktop**; press **Ctrl+H** to show hidden folders and inspect Trash. For all accounts, use this search (includes hidden folders and Trash):

```bash
sudo find /home /root /tmp /var/tmp /opt -type f \( -iname '*.mp3' -o -iname '*.mp4' -o -iname '*.wav' -o -iname '*.flac' -o -iname '*.ogg' -o -iname '*.avi' -o -iname '*.mkv' -o -iname '*.mov' -o -iname '*.torrent' \) -print 2>/dev/null
```

Also inspect unusual Downloads/Documents files and filenames mentioned by the README. Verify a suspicious file's **actual** type; an extension can be misleading:

```bash
file -- "/actual/path/FILE"
sudo rm -i -- "/actual/path/FILE"
```

Delete only confirmed prohibited files after the D01 evidence gate. Preserve required business media, application assets and wallpapers. Do not retain another prohibited copy in Trash or a random backup folder after its evidence is no longer needed.

🟩 **VERIFY — Done:** each finding was removed or marked allowed with a reason. Do not expect all audio/video files on the entire operating system to be forbidden.

<a id="d15"></a>

### D15 — Disable automatic and guest login

```bash
systemctl status display-manager --no-pager
```

**GNOME GUI:** Settings → Users → Unlock → select each applicable account → **Automatic Login OFF**. Verify the matching file below as well; guest/timed-login settings may not appear in the GUI.

Use only the branch named by `systemctl status display-manager`; open the exact file with `sudo nano /PATH`:

| Installed manager | Edit once | Required result |
|---|---|---|
| GDM3 | `/etc/gdm3/daemon.conf`, existing `[daemon]` section | `AutomaticLoginEnable=false` and `TimedLoginEnable=false`; no active automatic-login account |
| LightDM | Run `lightdm --show-config`; edit the file supplying the active `[Seat:*]` settings | `allow-guest=false`, empty `autologin-user=`, and `autologin-guest=false` |
| SDDM | Existing `[Autologin]` section in `/etc/sddm.conf` or its active drop-in | Empty `User=`; `Relogin=false` |

Remove a conflicting override instead of adding repeated settings. A headless image has no display-manager task. Do not restart the display manager during your current work; it can close the desktop and unsaved work.

🟩 **VERIFY — Done:** the effective configuration requires an authorized user's login; no guest/automatic session is enabled.

For GDM3 the relevant section should contain:

```text
[daemon]
AutomaticLoginEnable=false
TimedLoginEnable=false
```

Comment out an active `AutomaticLogin=USER` or `TimedLogin=USER` line by putting `#` at its start. Keep the rest of the file. For LightDM use its effective `[Seat:*]` section and put `allow-guest=false`, `autologin-user=` and `autologin-guest=false` on separate lines; `sudo lightdm --show-config` reports the winning files. For SDDM clear `User=` under `[Autologin]` and set `Relogin=false`. Do not add GDM settings to LightDM/SDDM.

<a id="d16"></a>

### D16 — Lock the desktop and remove unsafe browser settings

Use the authorized user's desktop, not the root console:

- **GNOME:** Settings → Privacy → Screen Lock: turn automatic locking on; use the README's timeout, or a 5-minute blank-screen timeout with immediate lock. **KDE:** System Settings → Workspace Behavior → Screen Locking → enable automatic lock after 5 minutes and require password immediately. **Xfce:** Settings → Screensaver → Lock Screen → enable locking; use 5 minutes if not specified. Menu names can vary; search Settings for “lock”.
- **GNOME:** Settings → Sharing → Remote Desktop / Screen Sharing: turn off unapproved sharing. On KDE/Xfce, search the installed desktop settings for its remote-desktop service or identify it with D17; preserve any README-required remote access.
- **Firefox ESR:** Settings → Privacy & Security → Security: enable protection against dangerous/deceptive content and downloads. Remove unauthorized extensions and proxy/search/homepage overrides. Keep required internal proxy settings.
- If a browser setting is locked, inspect `about:policies` and the actual Firefox policy/AutoConfig files (`/etc/firefox-esr`, installation `distribution/policies.json`, `mozilla.cfg`). Remove only the unauthorized policy/override.

🟩 **VERIFY — Done:** a screen lock requires authentication; the expected browser settings remain effective after reopening Firefox; required sites still load.

**GNOME command alternative — run as the logged-in desktop user, without `sudo`:**

```bash
gsettings set org.gnome.desktop.session idle-delay 'uint32 300'
gsettings set org.gnome.desktop.screensaver lock-enabled true
gsettings set org.gnome.desktop.screensaver lock-delay 'uint32 0'
gsettings get org.gnome.desktop.session idle-delay
gsettings get org.gnome.desktop.screensaver lock-enabled
gsettings get org.gnome.desktop.screensaver lock-delay
```

Expect `uint32 300`, `true`, `uint32 0`. If a key is locked/unwritable, use D56; do not run the command as root. Press **Super+L** on GNOME and confirm the known password unlocks it. Finish PAM recovery first if login tests are failing.

**Firefox exact controls:** Settings → Privacy & Security → Security → check **Block dangerous and deceptive content**, **Block dangerous downloads**, and the unwanted/uncommon download warning. Open `about:addons` → Extensions → the exact unauthorized extension’s menu → **Remove**. Settings → General → Network Settings → **Settings**: select **No proxy** only if the README/network does not require one. Do not clear history before forensic work is complete.

<a id="network"></a>

## Services and firewall

After D17, complete only the [required role cards](#services), then return to D26 below. A missing required service is unresolved, not N/A.

<a id="d17"></a>

### D17 — Stop unauthorized listeners and services

```bash
sudo ss -lntup
systemctl --type=service --state=running --no-pager
```

For an unexpected listener, identify it before stopping it:

```bash
ps -fp PID
sudo readlink -f /proc/PID/exe
systemctl status PID --no-pager
systemctl cat UNIT
```

Compare with required roles. Common leads include unauthorized Telnet/rsh, FTP, web/database servers, Samba/NFS, remote desktop/VNC, proxies, and inetd-configured services. Keep an approved service and its dependencies even if it is absent from a generic checklist.

Stop the confirmed unnecessary unit and any socket/timer that reactivates it:

```bash
sudo systemctl disable --now UNIT
```

If it is prohibited software, remove its exact package using D13's already established procedure. For a standalone malicious process, preserve its command/path, remove its identified launch trigger in D30–D32, then use `sudo kill PID`; do not label every Python/Perl listener malicious or begin with `kill -9`.

🟩 **VERIFY — Done:** the unauthorized listener is gone and cannot immediately reactivate. Required service listeners remain; record any unresolved trigger for the persistence stage.

**Reading the listener list:** `127.0.0.1`/`::1` is local-only; `0.0.0.0`/`[::]` listens on all interfaces. A listener on all interfaces is not automatically prohibited; compare the process, port and README. For a confirmed unrequired SSH server, for example, run `sudo systemctl disable --now ssh.service ssh.socket` only for units actually listed by `systemctl list-unit-files 'ssh*'`. A `Unit ... not found` result means that named unit is absent, not that every other command failed.

<a id="d26"></a>

### D26 — Enable the firewall without blocking required services

Keep VM console access. Identify the current rule manager:

```bash
systemctl is-active ufw nftables firewalld netfilter-persistent
sudo nft list ruleset
```

Missing commands/services are possible. **UFW can generate nftables rules**; those are not evidence that you need a second firewall. Use the existing manager. Inspect `sudo iptables-save` / `sudo ip6tables-save` if installed legacy rules or `netfilter-persistent` are in use. If an unexplained nonempty ruleset exists, identify its loader before changing managers. Use the UFW branch when no existing policy needs to be preserved.

#### UFW branch

Install `ufw` if absent. Inspect existing rules before changing them:

```bash
sudo apt install ufw
sudo ufw status numbered
sudo ufw show raw
```

Add only the required inbound ports **before** enabling a deny policy. Examples—use the actual ports and choose only applicable rows:

| Required role | Example allow command |
|---|---|
| SSH on 22 | `sudo ufw allow 22/tcp` |
| HTTP / HTTPS | `sudo ufw allow 80/tcp` / `sudo ufw allow 443/tcp` |
| Samba over direct TCP | `sudo ufw allow from CLIENT_SUBNET to any port 445 proto tcp` |
| DNS | `sudo ufw allow from CLIENT_SUBNET to any port 53` — permits TCP and UDP |
| FTP using the example range | `sudo ufw allow from CLIENT_SUBNET to any port 21 proto tcp` and `sudo ufw allow from CLIENT_SUBNET to any port 40000:40100 proto tcp` |
| IPv4 DHCP server on the assigned LAN | `sudo ufw allow in on LAN_INTERFACE proto udp to any port 67` — replace the interface; do not restrict new clients to an address they do not yet have |
| Mail or database | `sudo ufw allow from CLIENT_SUBNET to any port REQUIRED_PORT proto tcp` — repeat only for its actual assigned ports |

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw logging low
sudo ufw enable
sudo ufw status verbose
```

Delete an unauthorized broad rule with `sudo ufw delete RULE_NUMBER`. Rerun the numbered listing after each deletion; numbers change. Review both IPv4/IPv6 and any exceptions in `/etc/ufw/before*.rules` and `after*.rules`; `status` alone does not show all of them. Keep required IPv6 supported and filtered; do not disable it as a shortcut.

Check `grep '^IPV6=' /etc/default/ufw`. If the image uses IPv6, set `IPV6=yes` with `sudo nano /etc/default/ufw` and run `sudo ufw reload`; recheck the IPv6 allowances. Preserve UFW’s normal before-rules for DHCP and essential ICMP/ICMPv6. The `(v6)` rows should exist for generic dual-stack rules; IPv4 source subnets do not authorize IPv6 clients automatically.

**Recovery:** if a required service stops working immediately after enabling UFW, use the VM console to run `sudo ufw disable`, correct its exact missing rule, then re-enable and retest. This is a temporary diagnostic rollback, not the final setting. Do not use `ufw reset`.

#### Existing native nftables branch

Run `sudo nano /etc/nftables.conf` to edit the existing file and its includes; preserve required NAT/forwarding and existing tables. In the actual input base chain, retain loopback, established/related traffic, required ICMP/ICMPv6 (including IPv6 neighbor/router discovery), DHCP responses where used, and explicit required service allowances **before** setting a default drop policy. Do not replace the entire ruleset with a generic desktop example.

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo nft list ruleset
```

Apply only after the syntax check passes and the file has been reviewed. An existing `flush ruleset` removes other tables too: ensure the file recreates every required table and does not erase another manager's runtime policy. A runtime-only rule is insufficient if it disappears at startup. If another manager such as firewalld owns the policy, change it through that manager instead of loading a separate ruleset.

🟩 **VERIFY — Done:** intended policy is active and persistent; required new client connections succeed; a prohibited new connection is blocked. Outbound scoring/DNS/updates still work. If access breaks, restore the particular rule/config from the retained console.

For a native nftables ruleset, use only the chain/table already present. In an existing `inet` input chain, `iifname "lo" accept` permits loopback, `ct state established,related accept` preserves established replies, and `tcp dport 22 accept` is an example SSH allowance **only if SSH on 22 is required**. These lines alone are not a complete network policy: retain existing needed ICMPv6, DHCP, routing and service rules. If you cannot identify the current chain/loader, record it for your team's experienced operator and continue; do not replace an unfamiliar firewall with a generic block.

<a id="permissions"></a>

## File access and privilege

<a id="d27"></a>

### D27 — Repair sensitive-file ownership and permissions

```bash
sudo stat -c '%a %U:%G %n' /etc/passwd /etc/group /etc/shadow /etc/gshadow /etc/sudoers /etc/sudoers.d /root /tmp /var/tmp
sudo getfacl -p /etc/shadow /etc/gshadow /etc/sudoers
```

Repair only the incorrect entries using this table. Keep a more restrictive mode when it already works; do not widen a secure `600` shadow file just to match `640`.

| Path | Owner:group | Normal secure mode / requirement |
|---|---|---|
| `/etc/passwd`, `/etc/group` | `root:root` | `644`; only root writes |
| `/etc/shadow`, `/etc/gshadow` | `root:shadow` | `640` or a working `600`; no other-user access |
| `/etc/sudoers`, active sudoers include files | `root:root` | `440` |
| `/etc/sudoers.d` | `root:root` | `755`; only root writes |
| `/root` | `root:root` | `700` |
| `/tmp`, `/var/tmp` | `root:root` | `1777`; shared directories need the sticky bit |
| Existing `/etc/passwd-`, `/etc/group-`, `/etc/shadow-`, `/etc/gshadow-` | `root:root` | `600`; these backup copies must not expose credentials |

For an affected entry:

```bash
sudo chown OWNER:GROUP /actual/FILE
sudo chmod MODE /actual/FILE
```

A named ACL can grant unexpected access. Remove the **specific** unauthorized user/group ACL, for example `sudo setfacl -x u:BADUSER /etc/shadow`. Do not clear every ACL recursively.

🟩 **VERIFY — Done:** `stat` and `getfacl` show intended access; `sudo visudo -c` passes after sudoers repairs. Leave legitimate `/etc/passwd` entries and hash contents intact.

**Ready-to-copy repairs — choose only a row that is wrong:**

| Wrong path | Commands (run each separately) |
|---|---|
| `/etc/passwd` or `/etc/group` | `sudo chown root:root /etc/passwd /etc/group` then `sudo chmod 644 /etc/passwd /etc/group` |
| Shadow files exposed | `sudo chown root:shadow /etc/shadow /etc/gshadow` then `sudo chmod 640 /etc/shadow /etc/gshadow`; keep an already-working `600` instead of widening it |
| `/etc/sudoers` | `sudo chown root:root /etc/sudoers` then `sudo chmod 440 /etc/sudoers` |
| `/etc/sudoers.d` directory | `sudo chown root:root /etc/sudoers.d` then `sudo chmod 755 /etc/sudoers.d` |
| `/root` | `sudo chown root:root /root` then `sudo chmod 700 /root` |
| `/tmp` or `/var/tmp` | `sudo chown root:root /tmp /var/tmp` then `sudo chmod 1777 /tmp /var/tmp` |

For a specific include file, use `sudo chown root:root /etc/sudoers.d/FILE` and `sudo chmod 440 /etc/sudoers.d/FILE`. A trailing `+` in `ls -l` means an ACL may grant extra access; use `getfacl` and remove only the unauthorized entry. Do not use recursive `chmod`/`chown` on `/etc`, `/home` or `/usr`.

<a id="d28"></a>

### D28 — Protect home folders and files executed by root

```bash
sudo ls -ld /home/*
sudo find /etc /usr /opt /var/www \( -type f -o -type d \) -perm /0022 -ls 2>/dev/null
```

For a private human home, run `id USER` to find its primary group. If its owner is wrong, use `sudo chown USER:PRIMARY_GROUP /home/USER`. Use `sudo chmod 750 /home/USER` for a private home requiring owner access and primary-group traversal, or `700` if it needs no other access; keep required sharing. Preserve required shared/public-web directories and intentional group access. Do not recursively apply one owner or mode to every home file.

The search includes **group/other-writable files and directories**. Many group-writable application directories are legitimate; identify who receives that access. For a suspicious writable configuration, sudo-permitted script, cron payload or service executable, inspect its parent path too:

```bash
namei -l /actual/FILE
getfacl -p /actual/FILE /actual/PARENT_DIRECTORY
```

**Expected baseline:** package-owned configuration and executable files under `/usr` must not be writable by an ordinary user. Group-writable app data directories can be legitimate; root-run scripts and their parent directories must not be writable by ordinary users.

Run `namei -l /actual/file` and `getfacl -p /actual/file /actual/parent`. Remove an exact unauthorized user ACL with `sudo setfacl -x u:USER /actual/file`, or remove only an unauthorized write bit with `sudo chmod o-w /actual/file` / `sudo chmod g-w /actual/file`. Preserve existing needed read/execute bits and secret-file restrictions. Restore ownership only to the known intended package/service owner; do not make every service file root-owned or mode 644. Repeat for the affected writable parent only when its access is actually unauthorized; never apply this recursively.

🟩 **VERIFY — Done:** every relevant writable-path finding is fixed or justified; required users/apps retain necessary access. A legitimate shared writable file is not automatically a vulnerability.

<a id="d29"></a>

### D29 — Remove planted SUID/SGID bits and capabilities

```bash
sudo find / -xdev -type f -perm /6000 -printf '%m %u:%g %p\n' 2>/dev/null
sudo find / -xdev -type f -exec getcap {} + 2>/dev/null
dpkg-statoverride --list
```

If `/home` or another relevant directory is a separate filesystem, repeat the search with that mount as its starting path. Preserve legitimate privileged programs such as `sudo`, `su` and `passwd`. Investigate unexpected privilege on a shell, interpreter, editor, file-copy tool or a program in a user-writable path.

Identify the owning package with `dpkg-query -S /actual/FILE`. For a **confirmed added** privilege:

```bash
sudo chmod u-s /actual/FILE
```

That removes an unauthorized SUID bit only. Use `sudo chmod g-s /actual/FILE` for an unauthorized SGID bit. If **all** capabilities on the file are confirmed unauthorized, run `sudo setcap -r /actual/FILE`. If it needs some legitimate capabilities, restore only its documented capability set; do not strip required privileges blindly. If an unauthorized `dpkg-statoverride` would restore the bad permission, remove that exact override with `sudo dpkg-statoverride --remove /actual/FILE`, then repair its mode/owner. Removing an override alone does not change current permissions.

🟩 **VERIFY — Done:** the identified privilege is gone in `stat`/`getcap`, its restoration override is resolved, and the required program still works.

<a id="persistence"></a>

## Startup jobs, redirects and file integrity

<a id="d30"></a>

### D30 — Remove unauthorized cron and at jobs

```bash
sudo crontab -l
sudo crontab -u USER -l
sudo cat /etc/crontab
sudo ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly /var/spool/cron/crontabs
sudo atq
```

Inspect each human/service crontab that exists, including a retained orphan from a removed account. Open unexplained system job files and follow the command's actual target. Ordinary backup, package-maintenance and log-rotation jobs are not automatically malicious.

- Edit only the unwanted lines with `sudo crontab -u USER -e`, or edit the exact system cron file. Do not use `crontab -r` to remove an entire legitimate schedule.
- If `at` is installed, inspect a listed job with `sudo at -c JOB_ID`; remove a confirmed unauthorized one with `sudo atrm JOB_ID`.
- Correct unauthorized names in `/etc/cron.allow` or `/etc/at.allow` when scheduling is restricted. Preserve required scheduled users and jobs.

🟩 **VERIFY — Done:** the identified task is absent, its referenced payload is handled after evidence preservation, and required jobs remain. Stopping the payload alone is insufficient if its schedule still exists.

**What needs attention:** an unknown cron command that downloads and executes a file, starts a shell/listener from `/tmp` or a user's Downloads, adds an administrator, or repeatedly restores a setting you fixed. Open that exact file with `sudo nano /etc/cron.d/FILE` or `sudo crontab -u USER -e`; remove just the confirmed unauthorized job line. To inspect its target without running it, use `sudo less /exact/script` and `dpkg-query -S /exact/script`. Expected maintenance jobs such as logrotate and package updates stay.

<a id="d31"></a>

### D31 — Remove malicious systemd units, drop-ins and user timers

```bash
systemd-delta systemd/system
systemctl list-unit-files --type=service --type=timer --type=socket --type=path
systemctl list-timers --all
sudo ls -l /var/lib/systemd/linger
```

For each unexplained entry or unresolved trigger from D17:

```bash
systemctl cat UNIT
systemctl show UNIT -p FragmentPath -p DropInPaths -p ExecStart -p ExecStartPre -p EnvironmentFiles -p User
```

A real service can load an unauthorized drop-in or environment file. Before moving an entire planted unit, disable/stop it while its definition still exists. For an unwanted timer/socket/path trigger and its service:

```bash
sudo systemctl disable --now TRIGGER_UNIT
sudo systemctl disable --now SERVICE_UNIT
sudo systemctl daemon-reload
```

Inspect `/etc/systemd/user`, `/home/USER/.config/systemd/user` and `/root/.config/systemd/user` too. **Inside the affected user's session**, use `systemctl --user list-unit-files`, `systemctl --user list-timers --all` and `systemctl --user cat UNIT`; use that manager's `disable --now` and `daemon-reload` for a bad user unit. Root's user manager does not represent everybody's user services.

Use `sudo loginctl disable-linger USER` only when that user must not retain background user services after logout.

🟩 **VERIFY — Done:** the unwanted trigger and running payload are stopped, the effective unit no longer includes the injected command, and it does not return. Required units/drop-ins remain intact.

For a confirmed planted **local** unit, after stopping/disabling it:

```bash
sudo install -d -m 700 /root/cp-quarantine
sudo mv /etc/systemd/system/EXACT_UNIT.service /root/cp-quarantine/
sudo systemctl daemon-reload
```

For a bad drop-in attached to a required service, back up and edit the exact drop-in with `sudo nano /etc/systemd/system/UNIT.service.d/FILE.conf`; remove only the injected override. When reverting a malicious `ExecStart` replacement to the vendor command, remove both its empty `ExecStart=` reset and the bad replacement line; leaving only the reset can break the service. If the entire local drop-in is planted, move that exact drop-in to `/root/cp-quarantine` instead. Preserve legitimate `ExecStartPre`/environment settings. Run `sudo systemctl daemon-reload`, then validate/restart that required service using its role card. Do not move its entire vendor unit. Look for an unexpected root service launching a script under `/tmp`/a user's home or reading an ordinary-user-writable `EnvironmentFile`; package units under `/lib`/`/usr/lib` with legitimate dependencies are expected.

<a id="d32"></a>

### D32 — Remove shell and desktop startup backdoors

```bash
sudo ls -la /etc/profile.d /etc/xdg/autostart
sudo find /home /root -type f \( -name '.bashrc' -o -name '.profile' -o -name '.bash_profile' -o -name '.pam_environment' -o -path '*/.config/autostart/*.desktop' \) -print 2>/dev/null
```

Read unexplained entries in those files plus `/etc/profile`, `/etc/bash.bashrc`, `/etc/environment` and an existing `/etc/rc.local`. Check `.desktop` `Exec=` commands, suspicious aliases/functions and the exact files they launch.

Remove the confirmed injected line or unauthorized startup entry. Remove `.` or an untrusted writable directory from **root's** command search path. A normal user's owned `~/.local/bin` is not automatically malicious. Do not execute a suspicious program to identify it.

🟩 **VERIFY — Done:** a new terminal/session no longer loads the injected command, and `type -a` resolves affected commands to their intended programs. Preserve required desktop/application startup entries.

**Specific repair:** `sudo nano /home/USER/.bashrc` (or the exact file reported) → remove the confirmed injected command/alias → save. For an entirely planted local `.desktop` file, use `sudo install -d -m 700 /root/cp-quarantine` then `sudo mv /home/USER/.config/autostart/FILE.desktop /root/cp-quarantine/`. Check `Exec=` before moving it; approved desktop app startup entries remain. Quarantined malware is evidence only; remove prohibited copies after evidence is no longer needed.

<a id="d33"></a>

### D33 — Repair name-resolution redirects

```bash
cat /etc/hosts
ls -l /etc/resolv.conf
cat /etc/resolv.conf
getent hosts REQUIRED_HOST
```

Run `sudo nano /etc/hosts` and remove unauthorized redirects, preserving loopback, the real hostname and required internal records. If DNS is wrong, use the active manager:

| Manager | Where to repair the assigned DNS addresses |
|---|---|
| NetworkManager desktop | Settings → Network → active connection's gear → IPv4/IPv6 → DNS. Preserve automatic DNS when DHCP is supposed to supply it; otherwise enter the README's servers and apply. |
| systemd-networkd | `networkctl status INTERFACE` identifies the matching `.network` file. Correct its `[Network]` `DNS=` setting or the intended DHCP DNS source, then use `sudo networkctl reload` and `sudo networkctl reconfigure INTERFACE`. |
| Static resolver file | Only when `/etc/resolv.conf` is genuinely unmanaged: correct its `nameserver` lines to the assigned DNS servers. |

Keep console access during a connection reconfiguration. Do not overwrite a managed `resolv.conf` symlink or replace required internal DNS with a public resolver.

🟩 **VERIFY — Done:** the required hostname resolves to its intended address, internal services still work, and the legitimate package/scoring endpoints are reachable.

<a id="d34"></a>

### D34 — Repair tampered binaries, diversions and preload hooks

Use this task for suspicious files found earlier or unexplained command behavior:

```bash
dpkg-query -S /actual/FILE
sudo dpkg -V PACKAGE
dpkg-divert --list
sudo cat /etc/ld.so.preload
```

A missing `ld.so.preload` is normal. Inspect an unexpected library reference, startup `LD_PRELOAD`/`LD_LIBRARY_PATH`, or local module-load setting in `/etc/modules`, `/etc/modules-load.d` and `/etc/modprobe.d`. Remove only confirmed unauthorized persistence; do not unload essential storage/network modules blindly.

For a confirmed modified **package binary**, after D06's trust checks:

```bash
sudo apt install --reinstall PACKAGE
sudo dpkg -V PACKAGE
```

Modified configuration files can be legitimate, and reinstalling normally preserves them. Repair the actual configuration instead. `dpkg -V` is an integrity lead, not proof that every changed file is malicious or that every permission is correct.

If the binary is diverted, inspect `dpkg-divert --listpackage /actual/FILE` and `dpkg-divert --truename /actual/FILE`. For a confirmed malicious **local** diversion of a package binary, preserve both files, then use the exact recorded paths:

```bash
sudo dpkg-divert --local --divert /RECORDED/DIVERTED_PATH --remove /ORIGINAL/BINARY_PATH
sudo apt install --reinstall PACKAGE
```

The first command removes the diversion record without moving either file; the authenticated reinstall restores the original binary path. Do not use this for a package-owned diversion or a configuration file. Inspect the remaining diverted file separately rather than deleting an unknown path.

🟩 **VERIFY — Done:** the intended trusted executable is restored, the offending hook/diversion is removed, and required command/service behavior works.

<a id="protection"></a>
<a id="stage-5"></a>

## Logging and system protection

<a id="d35"></a>

### D35 — Restore logging and audit collection

```bash
systemctl is-active systemd-journald
systemd-analyze cat-config systemd/journald.conf
sudo journalctl -b -n 30 --no-pager
```

Remove a confirmed disabling override. If persistent storage is not already effective, create the directory before editing a single drop-in:

```bash
sudo install -d /etc/systemd/journald.conf.d
sudo nano /etc/systemd/journald.conf.d/99-cp.conf
```

```text
[Journal]
Storage=persistent
```

Then:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
sudo journalctl --flush
logger -t cp-check 'Logging verification'
sudo journalctl -t cp-check -n 3 --no-pager
```

Keep existing retention/evidence; do not clear or vacuum logs to make a check pass. Debian 12 can log through the journal without `/var/log/auth.log`.

If `rsyslog` is installed/required, validate with `sudo rsyslogd -N1`, then run `sudo systemctl enable --now rsyslog` after fixing errors. If `auditd` is installed/required, run `sudo systemctl enable --now auditd`, inspect `sudo auditctl -s` and its persistent rules, and repair a confirmed disabling rule. For a reviewed `rules.d` setup, load changes with `sudo augenrules --load`, then verify `sudo auditctl -s`, `sudo auditctl -l` and a relevant fresh event. Install a missing required collector by its exact package name. Do not erase audit rules. With immutable auditing (`enabled=2`), a live rules change is blocked; queue its activation for the final reboot instead.

🟩 **VERIFY — Done:** a fresh expected event is actually recorded, and required log/audit services collect events. No missing-log assumption is based solely on one filename.

<a id="d36"></a>

### D36 — Restore AppArmor protection

```bash
sudo aa-status
cat /sys/module/apparmor/parameters/enabled
sudo grep -Rns 'apparmor=0' /etc/default/grub /etc/default/grub.d 2>/dev/null
```

If the installed protection was disabled, use `sudo systemctl enable --now apparmor`. If `aa-status` is missing, install its needed tools with `sudo apt install apparmor apparmor-utils` when the image permits them. For an existing required profile incorrectly placed in complain mode, enforce **that profile** with `sudo aa-enforce /etc/apparmor.d/PROFILE`. Resolve a required application's legitimate access before enforcing a broken custom profile.

Check `/etc/apparmor.d/disable/` for an unexpectedly disabled required profile. For that confirmed disable symlink only, run `sudo rm -i /etc/apparmor.d/disable/PROFILE`, then `sudo aa-enforce /etc/apparmor.d/PROFILE`. If a required daemon started **unconfined**, loading the profile does not retroactively confine it: restart that affected service after its configuration check, retest its function, and inspect `sudo cat /proc/PID/attr/current` for the actual process.

If boot configuration explicitly disables AppArmor, remove the disabling argument from its actual source and run `sudo update-grub`; a reboot may be needed to activate the change. Put that on the single end-of-work reboot decision, not an immediate restart.

🟩 **VERIFY — Done:** AppArmor is enabled and intended profiles enforce; `sudo journalctl -k -g 'apparmor="DENIED"'` shows no new unexplained denial breaking required functions. Do not run a blanket enforce command over every untested profile.

<a id="d37"></a>

### D37 — Fix insecure kernel and network settings

Run `sudo grep -RnsE 'randomize_va_space|kptr_restrict|dmesg_restrict|ptrace_scope|protected_|suid_dumpable|syncookies|ip_forward|redirects|source_route|forwarding|rp_filter' /etc/sysctl.conf /etc/sysctl.d` to find existing assignments before editing. Correct an insecure assignment at its source; open `sudo nano /etc/sysctl.d/99-cp.conf` for missing settings. Paste the applicable **configuration text** below into that file, not into the terminal. Remove conflicting local overrides rather than adding the same key repeatedly.

For an ordinary Debian 12 image, retain these protections unless a required function specifies otherwise:

```text
kernel.randomize_va_space = 2
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
kernel.yama.ptrace_scope = 1
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.suid_dumpable = 0
net.ipv4.tcp_syncookies = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
```

**Only for a host that is not a required router, VPN/container gateway or other forwarding service:**

```text
net.ipv4.ip_forward = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.forwarding = 0
net.ipv6.conf.default.forwarding = 0
```

Use `ip -br link` to identify existing interfaces. For each applicable nonrouter interface, also persist these values with `IFACE` replaced by its actual name:

```text
net.ipv4.conf.IFACE.accept_redirects = 0
net.ipv4.conf.IFACE.secure_redirects = 0
net.ipv4.conf.IFACE.send_redirects = 0
net.ipv4.conf.IFACE.accept_source_route = 0
net.ipv6.conf.IFACE.accept_redirects = 0
```

`default` covers newly created interfaces; it does not repair every existing interface. On a simple single-interface symmetric IPv4 host, set `net.ipv4.conf.all.rp_filter=1`, `net.ipv4.conf.default.rp_filter=1` and the actual interface's `rp_filter=1`. Preserve the appropriate design for multihomed/asymmetric networks; strict filtering can break them. Do not disable IPv6.

**Before applying:** record each changed key's current live value with `sysctl KEY` (replace `KEY` with its full name). Review the whole edited file, then load **only that file**. If you used the suggested file:

```bash
sudo sysctl -p /etc/sysctl.d/99-cp.conf
sysctl kernel.randomize_va_space fs.suid_dumpable net.ipv4.tcp_syncookies net.ipv4.ip_forward
```

If you corrected an existing file instead, replace that pathname with its actual path; repeat only for files you reviewed and changed. Do not load every unrelated existing sysctl fragment as a shortcut.

**Undo:** restore the original assignment in the edited file and restore its live value with `sudo sysctl -w KEY=OLD_VALUE`, using the value you recorded. Restoring a file alone does not undo a live kernel setting. Retest the affected network/application; check effective values again after any planned reboot, because file order can change the boot result.

🟩 **VERIFY — Done:** each changed key's live value—including the actual interface keys—matches its intended policy and required traffic still works. Check any reported unknown key instead of assuming it applied; later files or `/etc/sysctl.conf` can override a drop-in.

<a id="d38"></a>

### D38 — Apply a required core-dump restriction to the actual mechanism

Use this when the image policy requires core dumps disabled. `fs.suid_dumpable=0` from D37 does not disable every ordinary process's core dump.

For PAM login sessions using `pam_limits`, run `sudo nano /etc/security/limits.d/99-cp-core.conf` and paste:

```text
* hard core 0
root hard core 0
```

Remove a conflicting unauthorized per-user core limit. From a **fresh ordinary login**, `ulimit -Hc` should print `0`. Do not use a root `sudo -u USER` result as proof of that user's login policy.

If `systemd-coredump` handles crashes (`sysctl kernel.core_pattern` points to it), run `sudo install -d /etc/systemd/coredump.conf.d`, then `sudo nano /etc/systemd/coredump.conf.d/99-cp.conf` and paste:

```text
[Coredump]
Storage=none
ProcessSizeMax=0
```

Create the containing directory first. Inspect `systemd-analyze cat-config systemd/coredump.conf` for overrides. A service-specific policy may also require `LimitCORE=0` in that service's unit; use its actual unit and test the required service after any restart. Do not alter `kernel.core_pattern` blindly when another handler is installed.

🟩 **VERIFY — Done:** the configured mechanism enforces the required restriction; existing evidence was preserved and required processes still work. Otherwise mark this policy-specific task N/A.

<a id="d39"></a>

### D39 — Finish the core pass and select the next useful item

Refresh the score and record the report timestamp. Check the required-service list from D01: every required role must work even if its hardening did not award points. List unresolved issues with their exact file/service and last change.

If you still have time before the final 30-minute window, pick a lookup card only when a symptom points to it: returning setting → D30/D31/D50; wrong DNS → D33/D58; unexpected sudo access → D05/D46; weak browser setting returns → D57. Do not run every optional card just because it exists.

**Done:** completed checks are verified or N/A for a stated reason; unresolved items have a concrete next action. Go to D79 at the scheduled final-check time.

<a id="finish"></a>
<a id="stage-6"></a>

## Final 30 minutes

<a id="d79"></a>

### D79 — Test fresh logins, services, connectivity and any needed reboot

Open a fresh approved administrator login while keeping your recovery terminal. In the new login:

```bash
sudo -k
sudo -v
systemctl --failed
sudo ss -lntup
getent hosts deb.debian.org
```

**Expected:** the correct password grants sudo; no new required-service failure; only approved listeners; legitimate name resolution works. Also test the actual internal names from the README, not just an external Debian hostname. Verify one ordinary-user login and every required role's real client operation (web page, share file, database query, DNS answer, etc.).

If something fails, return to the last related change and its recovery instructions. Do not pile on unrelated fixes. Complete package operations before considering reboot.

**Reboot only if a required kernel/boot change needs it and the rules permit it:** save work and keep at least 15 minutes for recovery. From the VM console run `sudo reboot`, log back in, repeat the checks above and the required client tests, then reopen the score. Skip a speculative last-minute reboot when it is not needed.

<a id="d80"></a>

### D80 — Final score and unresolved issues

Refresh the Scoring Report and confirm its update time, score and penalties. Give the last change time to appear before assuming it failed. If a change caused a penalty or service failure, undo that specific change and retest.

Mark the current checklist complete only for verified work. Keep a short unresolved list: **exact finding → file/service → next action**. A generic hardening checklist cannot guarantee a maximum score because the image's actual scoring and required services determine it; avoid random changes to settings that already work.

**Done:** fresh authorized login/sudo, required services, DNS/network and scoring all work; no known regression is left unresolved.

<a id="services"></a>
<a id="stage-4"></a>
<a id="16-critical-services-complete-manual-procedures"></a>

## Required service cards — choose only the assigned roles

Use these during the 1:55–2:30 stage. A required role that is missing/stopped is **unresolved**, even if its software is absent. First identify its package, required data, assigned interfaces/ports and allowed clients from the image README. Keep the D02 recovery terminal and original configuration. Do not paste example hostnames/subnets literally.

| Required role | Card | Package → usual service unit |
|---|---|---|
| SSH | [D18](#d18) | `openssh-server` → `ssh` |
| Website/PHP | [D19](#d19) | `apache2` → `apache2`, or `nginx` → `nginx`; keep the assigned implementation |
| FTP/FTPS | [D20](#d20) | `vsftpd` → `vsftpd` |
| Samba | [D21](#d21) | `samba` → `smbd` |
| Database | [D22](#d22) | `mariadb-server` → `mariadb`, or the assigned PostgreSQL cluster |
| DNS | [D23](#d23) | `bind9` → `named` |
| DHCP | [D24](#d24) | `isc-dhcp-server` or `kea-dhcp4-server`; never start a competing server |
| Mail | [D25](#d25) | `postfix`, with assigned Dovecot packages when required |

If a required package is missing, preview `sudo apt -s install PACKAGE`, review dependencies, then install the exact package. Installation may start it automatically: check its assigned configuration immediately. It does not recreate a missing website, database, share or DNS zone. For a configured but stopped required unit, run `sudo systemctl enable --now UNIT` **after its syntax check passes**. Remove a mask only if it is unauthorized.

For every service: **edit → syntax check when available → reload/restart → fresh real client operation → score**. Stop before reload when validation fails. For an edit that breaks a service, restore only its changed configuration file from `/root/cp-backup/etc/...`, rerun validation, then reload/restart. Restore separately saved database grants/data through their own procedure; the `/etc` copy cannot restore SQL changes. Return to [D26](#d26) after the required cards.

<a id="d18"></a>

### D18 — SSH

<details>
<summary>Open the SSH steps</summary>

<a id="svc-ssh"></a>
#### SSH: check the settings the connecting user actually receives

**Check** the unit, includes, and applicable `Match` blocks. Repeat the effective check for an administrator and an ordinary authorized user. [S1](#service-source-1)

```bash
systemctl cat ssh
sudo /usr/sbin/sshd -T -C user=USER,addr=CLIENT_IP,host=CLIENT_NAME,laddr=SERVER_IP,lport=SSH_PORT
sudo grep -RnsE '^[[:space:]]*(Include|Match|AuthorizedKeys|AuthorizedPrincipals|TrustedUserCAKeys|ForceCommand|PermitRootLogin|PermitEmptyPasswords|PasswordAuthentication|KbdInteractiveAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d
```

If stopped SSH reports `Missing privilege separation directory: /run/sshd`, run `sudo install -d -o root -g root -m 0755 /run/sshd`, then repeat the validation. This restores the runtime directory; it does not bypass a configuration error.

| Finding | Specific repair |
|---|---|
| Unauthorized root login or empty passwords | Set effective `PermitRootLogin no` and `PermitEmptyPasswords no` when compatible with required administration. |
| Unauthorized key, certificate authority, or key lookup program | Inspect the effective `AuthorizedKeysFile`, `AuthorizedKeysCommand`, `TrustedUserCAKeys`, and `AuthorizedPrincipalsFile/Command` targets. Remove the exact unauthorized entry or directive; preserve approved keys and CA authentication. |
| A permissive `Match` block or included file defeats the main file | Correct that block/file. Appending the same keyword at the end does not reliably change its effective value. |
| Required password login bypasses the system PAM policy | Set effective `UsePAM yes` when using the local PAM policy from D09–D12; preserve the required authentication methods. |
| Unapproved environment or forwarding features | Set `PermitUserEnvironment no`; disable `X11Forwarding`, `AllowTcpForwarding`, `AllowAgentForwarding` or `PermitTunnel` only when that feature is not required. |
| Excessive password attempts per connection | Use `MaxAuthTries 3` unless the assigned policy specifies another value; this is separate from account lockout. |
| Password authentication is prohibited | Set `PasswordAuthentication no` only after a required user's key login succeeds; evaluate `KbdInteractiveAuthentication` and PAM separately. |

**Where to edit:** `sudo nano /etc/ssh/sshd_config` or the included file shown by the search. SSH commonly uses the first obtained value, and `Match` can alter the connecting user's result; do not append conflicting lines at the end. For required local password login with no approved root/forwarding requirement, these baseline lines belong in the effective global section **before any `Match` block**:

```text
PermitRootLogin no
PermitEmptyPasswords no
UsePAM yes
PermitUserEnvironment no
MaxAuthTries 3
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
PermitTunnel no
```

Keep `PasswordAuthentication yes` when required; do not turn off the required method. Leave forwarding features enabled if the required workflow uses them. Re-run the effective `sshd -T -C ...` check for the actual user/client before reload.

For file-based keys, repair the actual key path's owner and permissions: a private user `.ssh` directory is normally `700`, `authorized_keys` and private keys `600`. Root-owned server private host keys must not be readable by other users; public `.pub` files are different. Preserve approved shared key providers.

**Check and apply:** run the reload only after the syntax check succeeds.

```bash
sudo /usr/sbin/sshd -t
sudo systemctl reload ssh
```

After a successful syntax check and reload, rerun `sshd -T -C ...`. Keep the existing session while opening a second connection from an authorized client: `ssh -p SSH_PORT USER@SERVER_IP`. Verify the required login method succeeds and the prohibited method fails; a running daemon alone does not establish that.

</details>

**Undo if a new authorized connection fails:** in the retained console, restore only the changed SSH file, for example `sudo cp -a /root/cp-backup/etc/ssh/sshd_config /etc/ssh/sshd_config`. If you created a new drop-in, move that new file outside `/etc/ssh/sshd_config.d` instead. Run `sudo /usr/sbin/sshd -t`; reload with `sudo systemctl reload ssh` only after it passes. Keep the original connection until a fresh login succeeds.

<a id="d19"></a>

### D19 — Websites and PHP

<details>
<summary>Open Apache, nginx and PHP steps</summary>

<a id="svc-web"></a>
<a id="svc-apache"></a>
#### Apache: follow the actual virtual host and directory rules

**Check:** [S2](#service-source-2)

```bash
sudo apache2ctl -S
sudo apache2ctl -t -D DUMP_INCLUDES
sudo apache2ctl -M
```

For Apache, open `sudo nano /etc/apache2/conf-available/security.conf` for `ServerTokens`/`ServerSignature`; use the exact active file under `/etc/apache2/sites-enabled` (usually a symlink to `sites-available`) for site settings. Read the listed site's `DocumentRoot`, `Alias`, `ScriptAlias`, proxy rules, `<Directory>`/`<Location>` sections, and permitted `.htaccess` files. Inspect the actual site path with `namei -l /ACTUAL/SITE/PATH` and, if available, `getfacl -p /ACTUAL/SITE/PATH`.

| Finding | Specific repair in the effective site/directory block |
|---|---|
| Unnecessary server-version disclosure | Set `ServerTokens Prod` and `ServerSignature Off` in the enabled Apache security configuration. |
| Unrequired directory browsing | Use `Options -Indexes`; preserve the other options the application needs. |
| Private directory exposed | Restore its required `Require` rules; use `Require all denied` only for a path that must never be served. |
| Unauthorized CGI, proxy, alias, or extra site | Remove that exact mapping or disable only the confirmed unwanted site with `sudo a2dissite SITE.conf`. |
| Writable application code or exposed secrets | Remove the unintended user/ACL write permission; move secrets outside served paths when the application supports it. Preserve dedicated upload/cache/session directories. |

**Check/apply:** `sudo apache2ctl configtest`, then `sudo systemctl reload apache2` only if it passes. A root parent process with unprivileged workers is normal; do not recursively re-own the web tree.

**Client check:** `curl -i -H 'Host: REQUIRED_HOST' http://SERVER_IP/REQUIRED_PATH`. Check actual expected content and the protected path's expected denial. For HTTPS, use the required hostname and trusted certificate, for example `curl --resolve REQUIRED_HOST:443:SERVER_IP https://REQUIRED_HOST/REQUIRED_PATH`.

<a id="svc-nginx"></a>
#### nginx: inspect all included server and location blocks

**Check:** [S3](#service-source-3)

```bash
systemctl cat nginx
sudo nginx -T
```

`-T` tests and prints the combined configuration, including file names. Open the exact listed file with `sudo nano /etc/nginx/PATH`; edit inside its existing `http`, `server` or `location` block as named in the table. Inspect every active `listen`, `server_name`, `root`/`alias`, `location`, `include`, `proxy_pass`, and `fastcgi_pass` that applies to the required site.

| Finding | Specific repair |
|---|---|
| Unnecessary server-version disclosure | Set `server_tokens off;` in the applicable `http`/server context. |
| Unrequired directory listing | Set `autoindex off;` in the effective server/location context. |
| Unauthorized listener, upstream, alias, or default site | Remove only that entry after confirming the required hostname still maps to its correct server block. |
| Authentication/IP restriction bypass in a more specific location | Correct that location's `auth_basic`, `allow`/`deny`, or `satisfy` settings; preserve required public routes. |
| Private configuration files reachable by URL | Deny the exact private location or move the files outside the served tree; preserve required paths such as ACME challenges. |

**Check/apply:** `sudo nginx -t`, then `sudo systemctl reload nginx` after success. Repeat the Apache card's hostname-aware `curl` checks against the required application and protected paths.

<a id="svc-php"></a>
#### PHP: inspect the web runtime and per-directory overrides

**Check** the installed web handler, not just `php --ini` (which reports CLI configuration). Debian 12 commonly uses PHP 8.2; confirm the installed version/unit. [S4](#service-source-4)

```bash
sudo grep -RnsE 'auto_prepend_file|auto_append_file|allow_url_include|display_errors|log_errors|user_ini.filename|php_admin_value|php_value' /etc/php/8.2/apache2 /etc/php/8.2/fpm
sudo find /ACTUAL/DOCUMENT_ROOT -type f \( -name '.user.ini' -o -name '.htaccess' \) -print
sudo php-fpm8.2 -tt
```

Run the FPM command only if FPM is installed. Open the installed web runtime’s `php.ini` with `sudo nano /etc/php/8.2/apache2/php.ini` or `sudo nano /etc/php/8.2/fpm/php.ini`; use the actual version if different. Inspect any custom filename set by `user_ini.filename`. `.user.ini` applies to CGI/FastCGI; Apache module PHP can use `.htaccess`. Check FPM pool directives and included INI files for overrides.

| Finding | Specific repair |
|---|---|
| An unauthorized `auto_prepend_file`/`auto_append_file` | Remove the offending setting and inspect its target file and directory permissions. Preserve legitimate application bootstrap files. |
| Unnecessary PHP-version disclosure | Set effective `expose_php = Off`. |
| Unrequired remote PHP includes | Set effective `allow_url_include = Off`. Do not disable unrelated application URL access automatically. |
| Errors disclose paths/secrets to visitors | Set `display_errors = Off` and `log_errors = On`; verify the application still writes useful logs. |

**Check/apply:** FPM: `sudo php-fpm8.2 -t`, then `sudo systemctl reload php8.2-fpm`. Apache module: `sudo apache2ctl configtest`, then reload `apache2`. Make a real request to the application's PHP page and check its log. Do not create a publicly reachable `phpinfo()` page. Per-directory INI changes may be cached; verify a fresh request after the reload.

</details>

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm it remains available after reload, inspect logs for new errors, and refresh the Scoring Report. A syntax check alone is not completion.

<a id="d20"></a>

### D20 — FTP / FTPS

<details>
<summary>Open the vsftpd steps</summary>

<a id="svc-ftp"></a>
<a id="svc-vsftpd"></a>
#### vsftpd: inspect per-user overrides and list semantics

**Check** the configuration path used by the unit, then inspect that file: [S5](#service-source-5)

```bash
systemctl cat vsftpd
sudo grep -nE '^(anonymous_enable|anon_.*|local_enable|write_enable|userlist_.*|user_config_dir|chroot_.*|local_root|guest_.*|ssl_enable|force_.*ssl|rsa_.*|pasv_.*)=' /etc/vsftpd.conf
```

Run `sudo nano /etc/vsftpd.conf` (or the unit’s actual config file) to edit the applicable settings below. Read every referenced user list and applicable file in `user_config_dir`. The syntax is `option=value`, with no spaces around `=`.

| Finding | Specific repair |
|---|---|
| Anonymous access is prohibited | Set `anonymous_enable=NO`, `anon_upload_enable=NO`, `anon_mkdir_write_enable=NO` and `anon_other_write_enable=NO` when anonymous access is prohibited. |
| Local users must authenticate | Preserve `local_enable=YES` and the required PAM/authentication setup. |
| Required users need read-only access | Set effective `write_enable=NO` only if uploads, changes, and deletions are not required. |
| A permitted user bypasses policy | Correct that user's override. With `userlist_enable=YES`, `userlist_deny=NO` makes the list an allow list; `YES` makes it a deny list. |
| Required chroot has unwanted exceptions | With `chroot_local_user=YES`, entries in an enabled chroot list are **exempt** from chroot. Remove only unauthorized exceptions. Preserve writable subdirectories under a suitable chroot root. |
| Required passive FTP has no defined port range | Preserve the assigned range; if none is specified, configure a limited range such as `pasv_min_port=40000` and `pasv_max_port=40100`. Record it for D26. Preserve any required NAT/advertised-address setting. |
| TLS is required but optional for logins/data | Verify the assigned certificate/key; set `ssl_enable=YES`, `force_local_logins_ssl=YES`, and `force_local_data_ssl=YES`. |

**Apply/verify:** vsftpd has no general `-t` configuration-test option. Review the edit, then `sudo systemctl restart vsftpd` and `sudo journalctl -u vsftpd -n 30 --no-pager`. Test the required account with a real directory listing and file download, including passive data connections. If that account must write, upload and delete a disposable test file in its required writable directory. For explicit FTPS, `curl --ssl-reqd --user FTP_USER ftp://FTP_HOST/REQUIRED_FILE` prompts for the password; supply the assigned CA with `--cacert` if needed. Verify prohibited anonymous/write access fails. Do not expose all ports to repair a passive-port mismatch.

</details>

<a id="d21"></a>

### D21 — Samba file shares

<details>
<summary>Open the Samba steps</summary>

<a id="svc-samba"></a>
#### Samba: inspect share privileges and the backing filesystem

**Check:** [S6](#service-source-6)

```bash
sudo testparm -s
sudo pdbedit -L
sudo namei -l /ACTUAL/SHARE/PATH
sudo getfacl -p /ACTUAL/SHARE/PATH
```

Run `sudo nano /etc/samba/smb.conf`; global settings belong under `[global]`, share settings under the exact `[SHARE]` block. Read `include` files, each required share, `valid users`, `guest ok`/`public`, `read only`, `write list`, `admin users`, `force user`, and `force group`. A share's authentication and the filesystem's permissions both affect access.

| Finding | Specific repair |
|---|---|
| Confirmed unauthorized local Samba account | For a standalone local passdb account, disable it with `sudo smbpasswd -d USER`, or remove it with `sudo smbpasswd -x USER` when removal is required. Test a fresh login for denial. Do not apply this local-account procedure to an AD/directory identity. [Bookworm command reference](https://manpages.debian.org/bookworm/samba-common-bin/smbpasswd.8.en.html) |
| Unauthorized guest access | Set `guest ok = no` in that share. When no guest mapping/sharing is required, also use global `map to guest = Never` and `usershare allow guests = no`. Preserve an explicitly required guest share. |
| Extra users or writable access | Correct `valid users`, `read only`, and `write list` together; retain authorized write access. |
| Unrequired `admin users` | Remove the unauthorized entries: those users perform share file operations as root. |
| `force user = root` or another unauthorized identity | Remove/correct that mapping after checking the intended service account and file ownership. |
| Linux permission or ACL bypass | Remove only the excessive permission/ACL on the affected path; preserve required traversal and group access. |

**Check/apply:** `sudo testparm -s`, then `sudo systemctl reload smbd`. Open a new connection because established connections can retain old settings.

**Client check:** `smbclient //SERVER_IP/SHARE -U AUTHORIZED_USER -c 'ls'`. Download a required file with the same client, and test a disposable upload only when that account should write. Test an unauthorized/guest connection for denial. Merely listing the server's share names does not test file access.

</details>

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm it remains available after reload, inspect logs for new errors, and refresh the Scoring Report. A syntax check alone is not completion.

<a id="d22"></a>

### D22 — Databases

<details>
<summary>Open MariaDB and PostgreSQL steps</summary>

<a id="svc-db"></a>
<a id="svc-mariadb"></a>
#### MariaDB: review each account's host and grants

**Check:** [S7](#service-source-7)

```bash
systemctl cat mariadb
sudo grep -RnsE 'skip-grant-tables|bind-address|local_infile|secure_file_priv|^[[:space:]]*!include' /etc/mysql
sudo mariadb
```

At the MariaDB prompt:

```sql
SELECT User, Host, plugin FROM mysql.user;
SHOW VARIABLES WHERE Variable_name IN ('bind_address','skip_grant_tables','local_infile','secure_file_priv');
SHOW GRANTS FOR 'USER'@'HOST';
```

Before dropping an account or revoking its grants, save its exact `SHOW CREATE USER 'USER'@'HOST';` and `SHOW GRANTS FOR 'USER'@'HOST';` output privately. It contains authentication/authorization details; an `/etc` backup cannot restore these database changes.

| Finding | Specific repair |
|---|---|
| Unauthorized account or remote host pattern | Remove the exact confirmed account with `DROP USER 'USER'@'HOST';`; preserve the application's distinct account/host entries. |
| Unnecessary global `FILE` privilege | Use `REVOKE FILE ON *.* FROM 'USER'@'HOST';` only when that grant is present and unauthorized. Review other excessive grants individually. |
| Unrequired `skip-grant-tables` | Remove it from the actual option file/unit override and restart after confirming authorized administration works. |
| Database is required only locally | Use `bind-address = 127.0.0.1` only when no required remote client exists. Otherwise bind to the assigned server interface and restrict clients. |
| Client-side local file upload is prohibited | Set `local_infile = 0` in the effective server configuration. This affects `LOAD DATA LOCAL INFILE`; server-side file access is a separate `FILE`/`secure_file_priv` issue. |

For MariaDB server options, edit the actual included `[mysqld]` section, commonly `sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf`. Preserve Debian's legitimate `unix_socket` root authentication. SQL grant changes apply directly. Enter `exit;` to return to the normal terminal before running service commands. For changed server options, review the included files and unit; MariaDB has no nginx-style universal configuration-only validation command. Run `sudo systemctl restart mariadb`, then inspect `systemctl status mariadb` and `sudo journalctl -u mariadb -n 30 --no-pager`. Reopen `sudo mariadb` to recheck variables/grants; run the required application database operation using its own account, not root.

<a id="svc-postgresql"></a>
#### PostgreSQL: fix the first matching authentication rule

**Check** `pg_lsclusters` first; target the required cluster's port. [S8](#service-source-8)

```bash
pg_lsclusters
sudo -u postgres psql -p PORT
```

At the `psql` prompt:

```sql
SHOW config_file;
SHOW hba_file;
SHOW listen_addresses;
\du
SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules;
SELECT sourcefile, sourceline, name, setting, error FROM pg_file_settings WHERE error IS NOT NULL;
```

Keep this admin `psql` session open; use a second normal terminal for file edits, `sudo` commands and client checks. Enter `\q` when finished to leave `psql`.

Open the paths printed by `SHOW config_file;` and `SHOW hba_file;` with `sudo nano /EXACT/FILE` in the second normal terminal. Do not paste SQL into Bash or `sudo` commands into `psql`. Edit the reported files. Remove unauthorized broad `trust` rules; preserve required local `peer` authentication and narrow access for application accounts. `pg_hba.conf` uses the **first matching record**, with no fallback after authentication failure. Change to `scram-sha-256` only with compatible clients and a compatible password verifier. At the admin `psql` prompt, revoke an unauthorized role's elevated attribute individually, for example `ALTER ROLE USER_NAME NOSUPERUSER;`; do not remove required app roles blindly.

**Check/apply:** Requery both views for non-null `error` values; correct those before `SELECT pg_reload_conf();`. Its `true` result only confirms the reload signal was sent. Inspect the PostgreSQL log and the effective settings afterward. `listen_addresses` changes need a cluster restart, not just a reload; use the version/name reported by `pg_lsclusters` with `sudo pg_ctlcluster VERSION CLUSTER restart` when necessary.

**Client check:** `psql -h DB_HOST -p PORT -U APP_USER -d APP_DATABASE -c 'SELECT current_user, current_database();'`, then exercise the required application query. Verify unauthorized remote access fails. Keep the existing admin connection until a new authorized connection succeeds.

</details>

<a id="d23"></a>

### D23 — DNS

<details>
<summary>Open the BIND steps</summary>

<a id="svc-dns"></a>
<a id="svc-bind9"></a>
#### BIND 9: check recursion, transfers, and the actual zones

**Check** the daemon's selected configuration and includes: [S9](#service-source-9)

```bash
systemctl cat named
sudo named-checkconf -p -x /etc/bind/named.conf
sudo named-checkconf -z /etc/bind/named.conf
```

Open `sudo nano /etc/bind/named.conf.options` for the existing `options { ... };` block; use the printed include/zone path for zone-specific settings. `-p -x` prints the expanded configuration while masking shared secrets. Inspect `view`/`zone` overrides, forwarders, `allow-query`, `allow-recursion`, `allow-query-cache`, `allow-transfer`, and `allow-update`/`update-policy`.

| Finding | Specific repair in its existing block |
|---|---|
| Recursive resolver accepts unauthorized clients | Restrict `allow-recursion` and `allow-query-cache` to the required client ACLs; include required IPv6 clients. |
| Server is authoritative only | Use `recursion no;` only if clients do not rely on it for recursive resolution. |
| Transfers allowed to everyone | Use `allow-transfer { none; };` only if there are no required secondaries; otherwise permit the approved transfer peers/keys. |
| Unauthorized dynamic updates or forwarder | Remove that unauthorized permission/address; preserve required DHCP/DDNS keys and forwarding. |

**Check/apply:** `sudo named-checkconf -z /etc/bind/named.conf`, then `sudo rndc reload`. For an edited static zone, also run `sudo named-checkzone ZONE_NAME /ACTUAL/ZONE/FILE`; advance its SOA serial when changing records. Do not hand-edit a live dynamic zone's file as if it were static.

**Client check:** `dig @DNS_IP REQUIRED_NAME A` and `dig @DNS_IP REQUIRED_NAME A +tcp` must return the expected record. Test required AAAA/PTR records too. From an unauthorized client, `dig @DNS_IP ZONE_NAME AXFR` must not disclose a prohibited transfer; test recursive resolution from both permitted and denied client networks when relevant.

</details>

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm it remains available after reload, inspect logs for new errors, and refresh the Scoring Report. A syntax check alone is not completion.

<a id="d24"></a>

### D24 — DHCP

<details>
<summary>Open ISC DHCP / Kea steps</summary>

<a id="svc-dhcp"></a>
<a id="svc-isc-dhcp"></a>
#### ISC DHCP: repair scope options without destroying leases

**Check:** [S10](#service-source-10)

```bash
systemctl cat isc-dhcp-server
sudo cat /etc/default/isc-dhcp-server
sudo less /etc/dhcp/dhcpd.conf
sudo dhcpd -4 -t -cf /etc/dhcp/dhcpd.conf
```

Use `sudo nano /etc/default/isc-dhcp-server` for interface names and `sudo nano /etc/dhcp/dhcpd.conf` (or its include) for scope settings. Read included files and the intended interfaces, subnets, pools, reservations, routers, DNS servers, and lease times. Review unexpected `on commit`/`on release`/`on expiry` handlers and `execute` statements as executable configuration.

| Finding | Specific repair |
|---|---|
| Wrong served interface | Correct `INTERFACESv4` in `/etc/default/isc-dhcp-server` to the assigned interface; preserve required IPv6 service separately. |
| Pool crosses a subnet or overlaps static infrastructure | Correct that `range`; keep gateway, server, and fixed-address reservations outside dynamically allocated ranges. |
| Wrong gateway or DNS | Correct `option routers` and `option domain-name-servers` in the applicable subnet/pool; preserve intended DNS rather than substituting a public resolver. |
| Unauthorized reservation or command handler | Remove only that confirmed unwanted declaration/handler. Keep required reservations, failover, and DDNS. |

**Check/apply:** repeat `sudo dhcpd -4 -t -cf /etc/dhcp/dhcpd.conf`; after success run `sudo systemctl restart isc-dhcp-server` and inspect `sudo journalctl -u isc-dhcp-server -n 30 --no-pager`. Syntax success does not prove the selected interface/subnet is correct. Do not delete the lease database or start a competing DHCP server.

**Client check:** renew an authorized test client's lease through its existing network manager, then check its address, prefix, gateway, DNS, and connectivity. Confirm the server log shows an ACK for that client's MAC. On a Windows test client use `ipconfig /renew` followed by `ipconfig /all`; do not launch a second DHCP client on the server's management interface.

**If the installed server is Kea instead:** use its existing `/etc/kea/kea-dhcp4.conf` JSON. Correct `Dhcp4` interface, subnet, pool, reservation and option data; validate with `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`, then restart `kea-dhcp4-server` after success. Run the same real lease test. Do not translate ISC syntax into Kea or migrate servers during the round. [Kea manual](https://manpages.debian.org/bookworm/kea-dhcp4-server/kea-dhcp4.8.en.html).

</details>

<a id="d25"></a>

### D25 — Mail

<details>
<summary>Open Postfix and Dovecot steps</summary>

<a id="svc-mail"></a>
<a id="svc-postfix"></a>
#### Postfix: inspect relay policy and service-specific overrides

**Check:** [S11](#service-source-11)

```bash
sudo postconf -n
sudo postconf -M
sudo postconf -P
sudo postconf mynetworks mydestination relay_domains smtpd_relay_restrictions smtpd_recipient_restrictions
```

Use `sudo nano /etc/postfix/main.cf` for global Postfix parameters and `sudo nano /etc/postfix/master.cf` for the exact service override. `postconf -P` exposes `master.cf` service overrides; a secure `main.cf` value alone is insufficient. Inspect aliases, virtual maps, transport maps, and command delivery targets referenced by the effective configuration.

| Finding | Specific repair |
|---|---|
| `mynetworks` trusts all or unintended networks | Replace with the approved sending networks, retaining required local/IPv6/application senders. |
| Relay policy permits unauthorized destinations | Restore a policy such as `permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination` in `smtpd_relay_restrictions` when it fits the required relay design. Remove any earlier broad permit that defeats it. |
| Unwanted destination, forwarding, pipe, or service override | Remove the exact unauthorized map entry/alias/override. Rebuild only the changed map with its appropriate command (`newaliases` for `/etc/aliases`; `postmap` for an applicable indexed map). |
| Required authenticated submission lacks TLS | Preserve its certificate/auth backend; set the submission service's required TLS/SASL policy. Do not impose mandatory TLS on public inbound port 25 without a requirement. |

**Check/apply:** `sudo postfix check`, then `sudo postfix reload`. The check reports configuration/ownership problems and may create missing directories; it is not a proof that relay policy is safe.

**Client check:** send an approved internal test message through the required authenticated mail client and receive it in the target mailbox. Separately, from outside `mynetworks` without authentication, connect with `nc MAIL_HOST 25`, issue `EHLO test.invalid`, `MAIL FROM:<probe@example.org>`, and `RCPT TO:<probe@example.net>` using a destination this server is not authorized to relay. Require a **relay-policy denial at `RCPT TO`**, then `QUIT` **before DATA**; a DNS, sender-validation, TLS or connection error does not prove relay protection. No test message is sent by this relay check.

<a id="svc-dovecot"></a>
#### Dovecot: inspect authentication, TLS, and mailbox ownership

**Check** Debian 12's Dovecot 2.3 settings: [S12](#service-source-12)

```bash
sudo doveconf -n
sudo doveconf ssl disable_plaintext_auth login_trusted_networks mail_location
sudo doveconf -f remote=CLIENT_IP -f protocol=imap -n
```

Use the `doveconf -n` output to identify included files, commonly `/etc/dovecot/conf.d/10-auth.conf`, `10-ssl.conf` and `10-mail.conf`. Open the specific file with `sudo nano /EXACT/FILE`. Inspect `!include` files, passdb/userdb definitions, service listeners, mailbox paths, and UID/GID mappings. Preserve required virtual users and the Postfix authentication socket. Do not use `doveconf -P` in shared output; it reveals secrets.

| Finding | Specific repair |
|---|---|
| Unrequired cleartext remote authentication | Set `disable_plaintext_auth = yes`; where all remote mailbox access must use TLS, set `ssl = required` with the assigned certificate/key. |
| Overbroad `login_trusted_networks` | Restrict it to required trusted proxies/networks; remote TLS tests must originate outside that list. |
| Unwanted auth backend or privileged mailbox UID | Correct the offending passdb/userdb or mapping; preserve the service's intended virtual-mail user and mailbox ownership. |
| Required mailbox inaccessible | Correct that path's owner/group/ACL and intended `mail_location`; do not recursively apply one mode to all mail files and directories. |

**Check/apply:** `sudo doveconf -n` must parse cleanly, then `sudo systemctl reload dovecot`. Check `sudo journalctl -u dovecot -n 30 --no-pager`.

**Client check:** from another authorized host, `curl --user MAIL_USER imaps://MAIL_HOST/INBOX` prompts for the password and tests an actual mailbox connection when IMAPS is required. Use the assigned CA with `--cacert` if needed. Confirm the intended mailbox contents through the normal client. Localhost/trusted-network connections do not establish that remote TLS enforcement works.

</details>

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm it remains available after reload, inspect logs for new errors, and refresh the Scoring Report. A syntax check alone is not completion.

## Targeted lookup — optional D40–D78

Open a card only for an identified issue or explicit README requirement. These are not 39 more mandatory checks. Reuse completed work from the core; every extra change still needs verification.

<a id="d40"></a>

<details>
<summary>D40 — SSH trust files, forced commands and user startup hooks</summary>

~~~bash
sudo find /root /home -type f \( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -name environment \) -ls 2>/dev/null
sudo grep -RnsE '^(command=|from=|environment=|permitopen=|permitlisten=|no-pty|no-port-forwarding|no-agent-forwarding)' /root/.ssh /home/*/.ssh 2>/dev/null
~~~

Inspect every key and its options. An approved key may intentionally restrict a backup account; an unknown key, forced command, .ssh/rc, or SSH environment file can create hidden access or execute code at login. Remove only confirmed unauthorized entries; preserve authorized keys and their restrictions. Check owner and permissions on .ssh and authorized_keys.

🟩 **VERIFY — Done:** every accepted key maps to an approved identity and intended access; a new authorized login still works.

**Fix an identified key:** open `sudo nano /home/USER/.ssh/authorized_keys`; remove the entire line for the unauthorized key, preserving approved keys and restrictions. Inspect an unexplained `.ssh/rc` with `sudo less /home/USER/.ssh/rc`; remove only its unauthorized command, not every user's SSH configuration. For an approved private key directory whose permissions are wrong, use `sudo chmod 700 /home/USER/.ssh` and `sudo chmod 600 /home/USER/.ssh/authorized_keys`; fix owner to `USER:PRIMARY_GROUP` using `id USER`. A public host-key `.pub` file need not be private. Re-run D18's effective key-path check and a fresh approved login.

</details>

<a id="d41"></a>

<details>
<summary>D41 — Legacy remote-login and inetd socket activation</summary>

~~~bash
sudo ss -lntup
systemctl list-sockets --all
systemctl list-unit-files | grep -Ei 'inetd|xinetd|telnet|rsh|rexec|rlogin'
dpkg-query -W openbsd-inetd xinetd telnetd rsh-server 2>/dev/null
sudo grep -RnsE 'telnet|rlogin|rsh|rexec|in\.telnetd|in\.rshd' /etc/inetd.conf /etc/inetd.d /etc/xinetd.conf /etc/xinetd.d 2>/dev/null
~~~

A listener can be launched by inetd/xinetd or a systemd socket even when its service is not listed as running. Disable/remove only a prohibited legacy service and its exact activation entry. Preserve required network services.

🟩 **VERIFY — Done:** no unauthorized legacy remote-login listener or activation path remains; required remote access still works.

**Fix:** if an unrequired entry is in `/etc/inetd.conf`, open `sudo nano /etc/inetd.conf` and comment only that line with `#`, then restart its actual running inetd unit (find it with `systemctl list-unit-files '*inetd*'`). For xinetd, set `disable = yes` inside the exact unrequired service block under `/etc/xinetd.d/FILE`, then `sudo systemctl restart xinetd`. A native systemd socket must instead be disabled by its exact unit using D17. Repeat `sudo ss -lntup`: the prohibited port should be absent; required listeners stay.

</details>

<a id="d42"></a>

<details>
<summary>D42 — NFS exports, root mapping and RPC exposure</summary>

~~~bash
sudo exportfs -v
sudo cat /etc/exports
sudo find /etc/exports.d -maxdepth 1 -type f -print 2>/dev/null
sudo ss -lntup | grep -E ':(111|2049)\b'
~~~

If NFS is required, restrict each export to the assigned client/network, avoid wildcard clients, retain root_squash unless the scenario explicitly requires otherwise, and avoid unsafe write access. Check included exports and rpcbind exposure. Do not disable NFS or rpcbind when a required share depends on it.

🟩 **VERIFY — Done:** only authorized clients can mount required exports; test a real mount/read/write according to the README and confirm unauthorized clients are denied.

**Exact edit:** `sudo nano /etc/exports` (or the listed `.exports` include). For a required read-only share with no root access, a line has the form:

```text
/ACTUAL/SHARE CLIENT_SUBNET(ro,sync,root_squash,no_subtree_check)
```

Replace both placeholders; use `rw` only for a required writable share. There is **no space** between the client and `(`. Remove an unauthorized `*` client or `no_root_squash`; preserve approved secondary clients and required options. Apply with `sudo exportfs -ra` and verify with `sudo exportfs -v`. Test from an approved client using the required mount/read/write workflow; a server-local listing does not prove client access.

</details>

<a id="d43"></a>

<details>
<summary>D43 — CUPS printer services</summary>

**Use when:** printing is installed/exposed. Run:

```bash
systemctl list-unit-files 'cups*'
sudo ss -lntup | grep ':631'
```

If printing is not required, disable each listed CUPS activation unit, commonly:

```bash
sudo systemctl disable --now cups.service cups.socket cups.path cups-browsed.service
```

Absent units can report not found; verify the actual installed units stopped. If printing is required, retain them. Open `sudo nano /etc/cups/cupsd.conf`. For strictly local printing use `Listen localhost:631` and the existing local Unix socket; remove a competing broad `Port 631`/`Listen 0.0.0.0:631`. Do this only when remote clients are not required. Validate with `sudo cupsd -t`, then restart with `sudo systemctl restart cups` after success. Preserve required authentication/access restrictions on `/admin`.

**Verify:** a required printer still works; `ss` shows only intended listeners. For remote printing, keep the assigned client restrictions and test a real approved print job.

</details>

<a id="d44"></a>

<details>
<summary>D44 — Avahi, Bluetooth and discovery</summary>

**Check:**

```bash
systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'
sudo ss -lntup | grep -E ':(5353|1900)\b'
```

`.local` name discovery may need Avahi; Bluetooth may support required input devices. Disable only a service that the image does not need: `sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket`, `sudo systemctl disable --now bluetooth.service`, or the exact other named unit. Do not stop all discovered services as a batch.

**Verify:** repeat the checks; unrequired listeners are gone and required name discovery/input devices still work. Restore a mistaken disable with `sudo systemctl enable --now EXACT_UNIT` and test it.

</details>

<a id="d45"></a>

<details>
<summary>D45 — Container groups and sockets</summary>

**Check:**

```bash
getent group docker lxd incus podman
sudo ss -lxnp | grep -Ei 'docker|containerd|podman|lxd|incus'
sudo find /run -type s \( -name docker.sock -o -name podman.sock -o -name lxd.socket \) -ls 2>/dev/null
```

`docker`/`lxd` membership can grant root-equivalent control. Remove only an unapproved member with `sudo deluser USER docker` (or the actual group). A system Docker socket should not be world-writable; identify its service/socket owner with `systemctl cat docker.service docker.socket` and correct an injected `SocketMode=0666` to the intended package value, commonly `0660`, in the actual local override. Run `sudo systemctl daemon-reload`; restart only that runtime/socket if required workloads can tolerate it. Do not change a rootless user's private socket to root ownership.

**Verify:** `id USER`, `stat /run/docker.sock` and `sudo ss -lxnp` reflect only approved access; required containers still run. Do not publish a runtime API on all interfaces as a repair.

</details>

<a id="d46"></a>

<details>
<summary>D46 — Sudo environment, plugins and command aliases</summary>

~~~bash
sudo grep -RnsE '^(Defaults|Plugin|Path|SetEnv|env_keep|secure_path|exempt_group|rootpw|targetpw|runaspw)' /etc/sudoers /etc/sudoers.d /etc/sudo.conf 2>/dev/null
sudo find /etc/sudoers.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
sudo visudo -c
~~~

**Expected baseline:** /etc/sudoers and files in /etc/sudoers.d are root:root and mode 440; /etc/sudoers.d itself is root:root 755. The sudoers file should include the packaged @includedir /etc/sudoers.d and use the packaged sudoers.so plugin unless a documented local plugin is required. Defaults secure_path should contain trusted root-owned directories (normally /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin). Avoid SETENV, NOPASSWD and broad env_keep for ordinary users unless explicitly required.

Open the exact file reported by grep using sudo visudo -f /etc/sudoers.d/FILE. Remove the specific unauthorized Defaults !authenticate, NOPASSWD, SETENV or unsafe env_keep entry. Do not edit with nano directly. Check every included file's owner/mode and parent with namei -l; repair only the untrusted object. Keep visudo -c clean.

🟩 **VERIFY — Done:** included policy files are root-controlled, syntax passes, and effective privileges/environment match the approved policy.

</details>

<a id="d47"></a>

<details>
<summary>D47 — System-wide command PATH and environment injection</summary>

~~~bash
sudo grep -RnsE '(^|:)(\.|/tmp|/var/tmp|/dev/shm)|LD_PRELOAD|LD_LIBRARY_PATH|BASH_ENV|ENV=' /etc/environment /etc/profile /etc/profile.d /etc/bash.bashrc /etc/security /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo find /usr/local/bin /usr/local/sbin /opt -type f -perm /0022 -ls 2>/dev/null
~~~

Inspect system-wide and sudo-specific environment sources, not just a user's .bashrc. A PATH entry writable by an unprivileged user can replace a command executed by a privileged script. Remove a confirmed untrusted path/export or repair the exact owner/mode. Preserve legitimate /usr/local administration tools.

🟩 **VERIFY — Done:** privileged command paths resolve only through trusted directories; a fresh login and sudo command behave normally.

**Fix:** open the exact reported startup file with `sudo nano /etc/profile.d/FILE.sh` (or its actual path). Remove a confirmed injected `alias sudo=...`, `LD_PRELOAD=...`, or a root `PATH` entry pointing to `/tmp`, `/var/tmp`, `.` or an untrusted writable directory. For an injected user alias use that user's actual `.bashrc`; open a fresh terminal rather than executing an unknown startup file with `source`. Re-run `builtin type -a sudo apt passwd ls` in the fresh session. The commands should resolve to trusted package executables, not the removed override.

</details>

<a id="d48"></a>

<details>
<summary>D48 — Dynamic-loader configuration and library search paths</summary>

~~~bash
sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d 2>/dev/null
sudo find /etc/ld.so.conf.d /usr/local/lib /usr/local/lib64 -type f -perm /0022 -ls 2>/dev/null
sudo cat /etc/ld.so.preload 2>/dev/null
ldconfig -p | head -30
~~~

**Expected baseline:** /etc/ld.so.preload is normally absent or empty unless a documented security/monitoring product uses it. /etc/ld.so.conf and /etc/ld.so.conf.d entries should point to trusted root-owned library directories; no ordinary user should be able to write the directory or replace a library loaded by a privileged program. Run dpkg-query -S /library, namei -l /library and stat -c '%a %U:%G %n' /library.

If /etc/ld.so.preload contains an unknown library, identify its package/hash first; remove only the confirmed injected line with sudo nano /etc/ld.so.preload. If a local ld.so.conf.d file adds an untrusted path, create `sudo install -d -m 700 /root/cp-quarantine`, then use `sudo mv /etc/ld.so.conf.d/FILE.conf /root/cp-quarantine/` for that exact file. Do not delete vendor libraries. After a confirmed legitimate path change run sudo ldconfig and test sudo, login and required services.

🟩 **VERIFY — Done:** no untrusted library path/preload remains in privileged execution; required applications still launch.

</details>

<a id="d49"></a>

<details>
<summary>D49 — Logrotate scripts and permissions</summary>

~~~bash
sudo grep -RnsE '^[[:space:]]*(include|prerotate|postrotate|firstaction|lastaction|su |create|compress|rotate)' /etc/logrotate.conf /etc/logrotate.d 2>/dev/null
sudo find /etc/logrotate.conf /etc/logrotate.d -type f -perm /0022 -ls 2>/dev/null
sudo logrotate --debug /etc/logrotate.conf
~~~

Review every prerotate, postrotate, firstaction and lastaction command: log rotation can execute scripts as root. Remove confirmed injected commands and repair writable config/script paths. --debug does not rotate logs. Preserve legitimate service rotation and ownership.

🟩 **VERIFY — Done:** root-executed rotation hooks are expected and protected; debug validation reports no syntax errors.

**Fix:** `sudo nano /etc/logrotate.d/FILE` → remove the identified injected command only between its `prerotate`/`postrotate` and `endscript`; retain legitimate service reloads. If the configuration is incorrectly writable, use `sudo chown root:root /etc/logrotate.d/FILE` and `sudo chmod 644 /etc/logrotate.d/FILE`; inspect/repair its executed script with D28. Repeat `sudo logrotate --debug /etc/logrotate.conf`. Do not force a rotation or clear logs to test this repair.

</details>

<a id="d50"></a>

<details>
<summary>D50 — systemd generators, tmpfiles and sysusers overrides</summary>

~~~bash
systemd-delta
sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /usr/local/lib/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null
sudo grep -RnsE '(/tmp/|/dev/shm/|curl|wget|bash -c|sh -c|ExecStart=)' /etc/tmpfiles.d /etc/sysusers.d /etc/systemd/system-generators /usr/local/lib/systemd/system-generators 2>/dev/null
~~~

**Expected baseline:** packaged generators belong under /usr/lib/systemd/system-generators (or /lib/systemd/system-generators); local administrator generators belong under /etc/systemd/system-generators. Packaged tmpfiles rules live under /usr/lib/tmpfiles.d or /lib/tmpfiles.d; local overrides belong under /etc/tmpfiles.d. Sysusers rules follow the same /usr/lib versus /etc split. Package-owned files must be owned by root and not writable by ordinary users. Local rules should have a clear administrator purpose.

For each unexplained file run dpkg-query -S /path, stat -c '%a %U:%G %n' /path, namei -l /path and systemd-analyze cat-config tmpfiles.d/NAME.conf (or sysusers.d/NAME.conf). Look for a sysusers rule creating an unexpected privileged identity, a tmpfiles rule granting an unintended mode such as 0777 or writing an unauthorized file, or an executable generator launching a shell/download. Tmpfiles/sysusers entries are declarative; they do not execute arbitrary shell commands merely because text appears in a field. Create `sudo install -d -m 700 /root/cp-quarantine`, then move only the confirmed local rule with `sudo mv /etc/tmpfiles.d/FILE.conf /root/cp-quarantine/` (use its real path); never remove package files in /usr/lib. Verify effective config with systemd-analyze cat-config and inspect resulting account/path. Do not run systemd-tmpfiles --remove.

🟩 **VERIFY — Done:** no unauthorized boot-time generator or file/account creation rule remains; required runtime directories and service users still exist.

</details>

<a id="d51"></a>

<details>
<summary>D51 — Initramfs hooks and legacy boot scripts</summary>

~~~bash
sudo find /etc/initramfs-tools/hooks /etc/initramfs-tools/scripts /etc/rc*.d /etc/init.d -type f -ls 2>/dev/null
sudo grep -RnsE '(curl|wget|nc |bash -c|sh -c|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null
~~~

**Expected baseline:** package-owned initramfs hooks under /usr/share/initramfs-tools and /usr/lib should be package-owned, root-controlled and correspond to installed packages. Local hooks under /etc/initramfs-tools/hooks or scripts must have a documented purpose. SysV scripts in /etc/init.d should be package-owned or documented local administration; active links under /etc/rc*.d should point to a real required script.

For each suspicious file run dpkg-query -S /path, stat -c '%a %U:%G %n' /path, namei -l /path and inspect the complete script. Search for shell downloads, reverse-shell commands, writes to /etc/cron* or /etc/systemd, and unexpected account creation. Quarantine only a confirmed unauthorized local hook/script. After removing a confirmed malicious initramfs hook, rebuild affected installed initramfs images with `sudo update-initramfs -u -k all`; removing the source hook does not remove a copy already embedded in an initramfs. Read the output and resolve errors before a reboot. A normal SysV service change alone does not require an initramfs rebuild.

🟩 **VERIFY — Done:** no unapproved early-boot script remains; required boot/storage/network setup still succeeds.

</details>

<a id="d52"></a>

<details>
<summary>D52 — GRUB boot arguments and recovery-console exposure</summary>

~~~bash
cat /proc/cmdline
sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_TIMEOUT|GRUB_DISABLE_RECOVERY|GRUB_RECORDFAIL' /etc/default/grub /etc/default/grub.d 2>/dev/null
sudo grep -RnsE '^[[:space:]]*(set superusers|password_pbkdf2|linux|initrd)' /boot/grub/grub.cfg 2>/dev/null
~~~

Investigate unauthorized init=/bin/sh, init=/bin/bash, single, rd.break, debug or altered recovery entries. Confirm whether console/VM access is physically restricted. Do not blindly add a GRUB password or disable recovery: a bootloader password can lock out authorized recovery, and a GRUB password alone does not encrypt the disk. If correcting a confirmed boot argument, edit its source in /etc/default/grub or drop-in, then run sudo update-grub and schedule a controlled reboot.

🟩 **VERIFY — Done:** boot parameters and recovery entries are intentional; authorized recovery remains possible.

</details>

<a id="d53"></a>

<details>
<summary>D53 — Kernel module loading and modprobe overrides</summary>

~~~bash
lsmod
sudo grep -RnsE '^[[:space:]]*(install|blacklist|options|remove)' /etc/modprobe.d /usr/lib/modprobe.d /lib/modprobe.d 2>/dev/null
sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null
~~~

An `install MODULE /bin/false` line is often an intentional module block. Investigate only an unexplained block of a required driver, an unauthorized shell command in an `install`/`remove` directive, or a module from an untrusted path. Compare with required hardware, network, storage and virtualization. Do not blacklist USB, network, filesystem or virtualization modules generically. Open the exact local file with `sudo nano /etc/modprobe.d/FILE.conf` and remove only the confirmed bad directive; preserve intentional blocks. If embedded in an initramfs, run `sudo update-initramfs -u -k all`, check errors and put any required reboot on D79. Do not unload a live essential driver.

🟩 **VERIFY — Done:** module policy is understood, required drivers load, and no untrusted module command executes.

</details>

<a id="d54"></a>

<details>
<summary>D54 — Required mount options</summary>

**Only use for a policy-required mount change, not a default four-hour task.**

```bash
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo cat /etc/fstab
```

For an **existing separate** `/tmp` mount whose policy requires `nodev,nosuid`, open `sudo nano /etc/fstab`, find that mount's row and add those comma-separated options to its existing fourth field. Keep its source, filesystem, other needed options and final fields. Do not add a duplicate row or create a new mount during this check. Add `noexec` only if required and compatible with the workload.

```bash
sudo findmnt --verify --verbose
sudo mount -o remount /tmp
findmnt /tmp
```

Run the remount only after validation passes. Expected: the required flags appear in the live mount and required apps still work. If not, restore that original row and remount again. If `/tmp` is part of `/`, do not apply temporary-directory restrictions to `/`; record the separate design requirement instead.

</details>

<a id="d55"></a>

<details>
<summary>D55 — GNOME removable-media autorun</summary>

Run only in the logged-in **GNOME** user's terminal when the policy prohibits autorun/automatic opening:

```bash
gsettings set org.gnome.desktop.media-handling autorun-never true
gsettings set org.gnome.desktop.media-handling automount-open false
gsettings get org.gnome.desktop.media-handling autorun-never
gsettings get org.gnome.desktop.media-handling automount-open
```

Expected: `true`, `false`. If automatic mounting itself is prohibited, also use `gsettings set org.gnome.desktop.media-handling automount false` and verify it with `gsettings get org.gnome.desktop.media-handling automount`. Leave mounting enabled if a required workflow needs it. If a key is unwritable, use D56. Do not run GNOME commands as root or on another desktop.

</details>

<a id="d56"></a>

<details>
<summary>D56 — A GNOME setting is locked or reverts</summary>

First repeat the affected D16/D55 `gsettings get` command as the desktop user. Identify a system policy with:

```bash
sudo grep -RnsE 'lock-enabled|idle-delay|lock-delay|autorun-never|automount' /etc/dconf 2>/dev/null
sudo cat /etc/dconf/profile/user 2>/dev/null
```

If the active profile names `system-db:local`, text policy files are under `/etc/dconf/db/local.d/`; lock entries are under its `locks/` directory. Use the actual named database if different. Open the exact file with `sudo nano /EXACT/FILE`. Correct its insecure value in the existing section: `[org/gnome/desktop/screensaver]` → `lock-enabled=true`, `lock-delay=uint32 0`; `[org/gnome/desktop/session]` → `idle-delay=uint32 300` unless the README says otherwise. A lock should enforce the intended setting, not an insecure one.

After editing **text** policy files, run `sudo dconf update`. Re-login only after PAM/login verification, then repeat the original `gsettings get` checks. Do not edit compiled databases or assume `sudo dconf dump` reads another user's desktop settings. Unlocked system defaults can be overridden by user preferences; verify the actual user's value.

</details>

<a id="d57"></a>

<details>
<summary>D57 — Firefox protections revert after restart</summary>

**Check:** open `about:policies` and `about:support` in the affected Firefox session; note the active profile directory. Then:

```bash
sudo find /home -type f \( -name user.js -o -name policies.json -o -name extensions.json \) -print 2>/dev/null
sudo grep -RnsE 'safebrowsing\.(malware|phishing)\.enabled|network\.proxy|browser\.startup\.homepage' /etc/firefox-esr /usr/lib/firefox-esr/distribution /home/*/.mozilla 2>/dev/null
```

Close Firefox before changing a profile file. In the exact `user.js`, remove a confirmed unauthorized line setting `browser.safebrowsing.malware.enabled` or `browser.safebrowsing.phishing.enabled` to `false`; do not delete the whole profile. Open the exact policy file reported by `about:policies` or the search and remove only the unauthorized managed proxy/extension/security downgrade, preserving valid JSON and required settings. `user.js` can reapply a value at each startup; `prefs.js` is overwritten by Firefox.

**Verify:** reopen Firefox, reapply the D16 GUI checkboxes if needed, and confirm they persist after another restart. Required sites, proxies and extensions must still work.

</details>

<a id="d58"></a>

<details>
<summary>D58 — systemd-resolved, split DNS and resolver symlink ownership</summary>

~~~bash
readlink -f /etc/resolv.conf
resolvectl status 2>/dev/null
systemctl status systemd-resolved --no-pager
sudo grep -RnsE 'DNS=|Domains=|DNSSEC=|DNSOverTLS=|FallbackDNS=' /etc/systemd/resolved.conf /etc/systemd/resolved.conf.d /etc/systemd/network /etc/NetworkManager 2>/dev/null
~~~

Check the active resolver manager, per-link DNS domains and split-DNS routing. A correct /etc/resolv.conf can still be overridden by a per-interface manager or VPN. Remove unauthorized DNS servers/domains only; preserve the required internal resolver and search domains. Do not replace a managed symlink with a static file. Verify required internal and external names separately with resolvectl query or getent hosts.

🟩 **VERIFY — Done:** the expected DNS server answers the required names on the correct link; no unauthorized resolver or split-DNS override remains.

**Fix an identified resolver override:** use the active connection's DNS fields in D33, or edit the exact `/etc/systemd/resolved.conf.d/FILE.conf` that introduces an unauthorized `DNS=`/`Domains=` value. Preserve assigned split-DNS domains. For a changed resolved drop-in, run `sudo systemctl restart systemd-resolved` only when it is the active manager, then `resolvectl status` and `getent hosts REQUIRED_INTERNAL_NAME`. Do not create systemd-resolved config when another resolver owns the image.

</details>

<a id="d59"></a>

<details>
<summary>D59 — Temporary directories, sticky bits and executable payloads</summary>

~~~bash
stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm
sudo find /tmp /var/tmp /dev/shm -xdev -type f \( -perm /111 -o -name '*.service' -o -name '*.sh' -o -name '*.so' \) -printf '%m %u:%g %p\n' 2>/dev/null
sudo find /tmp /var/tmp /dev/shm -xdev -type d -perm -0002 -printf '%m %u:%g %p\n' 2>/dev/null
~~~

The shared temporary directories normally need the sticky bit (often mode 1777). Investigate unexpected executable scripts/libraries, hashes, timestamps, process references and launch triggers before removal. Do not delete everything in /tmp or /dev/shm; active services use them. Check noexec only when the mount and workload support it.

🟩 **VERIFY — Done:** temp directories have correct shared-directory semantics; confirmed payloads and persistence triggers are handled; required applications remain functional.

If a temporary directory's sticky bit is missing, run `sudo chmod 1777 /tmp /var/tmp /dev/shm` only for the affected shared directory. For a suspect file, read it with `sudo less /EXACT/FILE` and check D17/D30/D31 for a running process/trigger. After confirming it is unauthorized and preserving evidence, use `sudo rm -i -- /EXACT/FILE` and remove its exact launcher; do not execute it or empty the whole directory.

</details>

<a id="d60"></a>

<details>
<summary>D60 — Sudo password prompts and logging</summary>

```bash
sudo grep -RnsE 'timestamp_timeout|!authenticate|NOPASSWD|!syslog|logfile' /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo visudo -c
```

Use `sudo visudo -f /etc/sudoers.d/FILE` for the exact offending include. Remove an unauthorized `!authenticate`, `NOPASSWD`, `!syslog` or unlimited `timestamp_timeout=-1`. If the policy needs a five-minute sudo cache, add or correct `Defaults timestamp_timeout=5` once; use the README value if different. Do not enable input/output recording indiscriminately: it can capture sensitive terminal content.

**Verify:** run `sudo -k`, then `sudo -v` and supply your password. Inspect `sudo journalctl _COMM=sudo -n 10 --no-pager` or the configured auth log for that fresh event. `sudo visudo -c` must pass. If a local rule breaks access, restore only that include from the D02 root terminal and run `visudo -c` again.

</details>

<a id="d61"></a>

<details>
<summary>D61 — Restrict su to root only when required</summary>

Skip this extra restriction unless the image policy requires it. Check `getent group sudo` and `sudo grep -n 'pam_wheel' /etc/pam.d/su`. Debian's administrator group is normally `sudo`, not an assumed `wheel` group.

For a requirement that only sudo-group users may use `su` to root, open `sudo nano /etc/pam.d/su`. Keep `pam_rootok.so` and the existing includes. Put this one line after `pam_rootok` and before the authentication include, replacing a conflicting existing wheel rule:

```text
auth required pam_wheel.so group=sudo root_only
```

Do not add `trust`, which can change password-prompt behavior. This restricts the root target; it does not prohibit switching to ordinary accounts. Keep the recovery root console.

**Verify:** from a fresh approved admin session, test the required root access with the known root password only if root-password login is permitted; from an ordinary session, `su -` must not grant root. A locked root password already denies password-based `su` for everyone. Undo a broken change from the retained root terminal with `cp -a /root/cp-backup/etc/pam.d/su /etc/pam.d/su`.

</details>

<a id="d62"></a>

<details>
<summary>D62 — Cron allow/deny and job-file permissions</summary>

```bash
sudo ls -l /etc/cron.allow /etc/cron.deny /etc/cron.d 2>/dev/null
sudo crontab -l
```

Only impose a scheduling allow list if required. Open `sudo nano /etc/cron.allow` and list **one approved scheduler username per line**. Keep every required service/human scheduler; an existing `cron.allow` takes precedence over `cron.deny`. Use `sudo chown root:root /etc/cron.allow` and `sudo chmod 644 /etc/cron.allow` so Debian's crontab program can read it. Do not use a mode that prevents the crontab group from reading the allow/deny file.

Remove an existing unauthorized job using D30; an allow-list edit alone does not remove old jobs. If a file under `/etc/cron.d` is improperly writable, repair that exact file with `sudo chown root:root /etc/cron.d/FILE` and `sudo chmod 644 /etc/cron.d/FILE`.

**Verify:** run `crontab -l` from the actual approved user's session. “No crontab” means allowed but no saved table; “not allowed” means denied. Test an unapproved ordinary session for denial when required. Required maintenance jobs remain.

</details>

<a id="d63"></a>

<details>
<summary>D63 — At-job access and queued jobs</summary>

Skip when `at` is absent and not required. Otherwise:

```bash
sudo atq
sudo ls -l /etc/at.allow /etc/at.deny 2>/dev/null
```

Inspect one queued job with `sudo at -c JOB_ID`; remove only an unauthorized job using `sudo atrm JOB_ID`. If a restricted scheduling policy is required, open `sudo nano /etc/at.allow` and list approved names one per line. `at.allow` takes precedence; keep required schedulers. Protect it with `sudo chown root:root /etc/at.allow` and `sudo chmod 644 /etc/at.allow`.

**Verify:** `sudo atq` no longer lists the prohibited job. In an approved user's session `atq` should work (empty is normal); an excluded ordinary user should be denied. Removing a name does not remove its existing queued jobs.

</details>

<a id="d64"></a>

<details>
<summary>D64 — Root console policy and securetty</summary>

```bash
sudo grep -Rns 'pam_securetty' /etc/pam.d 2>/dev/null
sudo cat /etc/securetty 2>/dev/null
```

`securetty` affects a PAM service only when that service actually loads `pam_securetty`; it does not set SSH root-login policy. An absent file/module is not a reason to add an old checklist's blanket setting. Use D12 for the root password and D18 for SSH.

If the README explicitly lists allowed root terminals **and the relevant login service already uses `pam_securetty`**, edit `sudo nano /etc/securetty` to contain those terminal names, one per line, while preserving the assigned VM console. Do not erase the whole file or guess which serial/virtual console is required.

**Verify:** the required approved console still works and D18's effective `permitrootlogin` matches the SSH policy. Otherwise mark this optional legacy mechanism N/A.

</details>

<a id="d65"></a>

<details>
<summary>D65 — Default umask and new-file permissions</summary>

```bash
grep -RnsE 'umask|UMASK' /etc/login.defs /etc/profile /etc/profile.d /etc/bash.bashrc 2>/dev/null
umask
```

D12 sets `UMASK 027` for consumers of `login.defs`; shell overrides can differ. If a normal Bash login must use `027`, edit the identified insecure override to `umask 027` or add that line once using `sudo nano /etc/profile.d/99-cp-umask.sh`. Keep required service/shared-workflow exceptions. Do not modify every home file's permissions recursively.

In a **fresh ordinary login**, verify `umask` prints `0027`. A new ordinary file should normally be `640` and directory `750`, subject to the application's requested mode and parent default ACL. For a required shared directory, inspect `getfacl -p /SHARED/PATH`; remove an unauthorized inherited user entry with `sudo setfacl -x d:u:BADUSER /SHARED/PATH`, preserving intended group ACLs. A shell umask does not enforce every daemon's file permissions.

</details>

<a id="d66"></a>

<details>
<summary>D66 — Home startup files, symlinks and SSH permissions</summary>

```bash
sudo find /home -maxdepth 4 \( -type f -o -type l \) \( -name '.profile' -o -name '.bashrc' -o -path '*/.config/autostart/*' -o -path '*/.ssh/*' \) -ls 2>/dev/null
```

Depth 4 reaches `/home/USER/.config/autostart/FILE`. For an unexpected link run `readlink -f /EXACT/PATH` and `namei -l /EXACT/PATH` to identify the real target before editing. Remove only a confirmed injected startup command using D32; fix approved SSH key paths using D40. For an ordinary-user-writable root-run script, use D28 to repair that exact file and parent, not its entire home.

**Verify:** a fresh login/terminal behaves normally, an approved SSH login still works, and no identified unauthorized command remains. Hidden files and symlinks are common legitimate parts of a Linux home.

</details>

<a id="d67"></a>

<details>
<summary>D67 — X11 access control and remote desktop</summary>

Run `echo "$XDG_SESSION_TYPE"`. For a real X11 session, run `xhost` from the logged-in desktop terminal; “access control disabled” allows overly broad display access. Use `xhost -` to enable access control, then remove an unauthorized persistent `xhost +` command from that user's startup file with D32. Preserve specific authorized local-client entries.

Check `sudo ss -lntup` for an X server listening on TCP 6000 or another display port. If a confirmed unauthorized Xorg launch option explicitly enables TCP, edit its exact local startup/display-manager file to remove that override; do not restart the whole display manager mid-work. Use the desktop's Sharing settings to disable unrequired remote desktop/VNC.

**Verify:** `xhost` reports access control enabled and the next planned desktop login works. Do not apply X11 commands as if they control a native Wayland session; mark that branch N/A when appropriate.

</details>

<a id="d68"></a>

<details>
<summary>D68 — D-Bus policy, activation files and systemd service ownership</summary>

Run:

~~~bash
sudo find /etc/dbus-1 /usr/share/dbus-1 /usr/local/share/dbus-1 /run/dbus-1 -type f \( -name '*.conf' -o -name '*.service' \) -printf '%m %u:%g %p\n' 2>/dev/null
sudo grep -RnsE '<(allow|deny)|send_destination|send_interface|own=|<policy|Exec=|User=|SystemdService=' /etc/dbus-1 /usr/share/dbus-1 /usr/local/share/dbus-1 /run/dbus-1 2>/dev/null
systemctl list-unit-files --type=service | grep -Ei 'dbus|polkit|udisks|NetworkManager|accounts'
~~~

For every suspicious file:

~~~bash
dpkg-query -S /exact/file 2>/dev/null
stat -c '%A %a %U:%G %n' /exact/file
namei -l /exact/file
systemctl cat exact-unit.service
~~~

**Expected baseline:**
- Package-supplied system-bus policy normally lives in /usr/share/dbus-1/system.d and is package-owned, normally root:root and not writable by ordinary users.
- /etc/dbus-1/system.d and system-local.conf are administrator override locations. An unowned local file is not automatically malicious; it needs a legitimate admin purpose.
- System activation files can be in /usr/share/dbus-1/system-services, /lib/dbus-1/system-services, /usr/local/share/dbus-1/system-services, /run/dbus-1/system-services or /etc/dbus-1/system-services. /etc and /run can legitimately contain local/temporary activations.
- The system bus defaults to denying arbitrary method calls and ownership of well-known names. A service should receive narrowly scoped allow rules for its own bus name; do not allow every user to own arbitrary names or send to every destination.
- A system-bus D-Bus activation `.service` file needs `Name`, `Exec` and `User` entries. `SystemdService` is an additional optional key; inspect its referenced unit too. Preserve packaged fallback `Exec` values (which may be `/bin/false`) rather than assuming the systemd key replaces every required entry. Referenced executables/units must be trusted.
- Configuration files and parent directories must not be writable by unprivileged users. Typical package files are root-owned and mode 644; directories are root-owned and not group/other-writable. Check the package's actual expected mode before changing it.

🟨 **FIX — Exact repair**

1. If dpkg-query -S reports a package owner, do not delete the file. For a confirmed modified package **binary**, reinstall after repositories are trusted: `sudo apt-get install --reinstall PACKAGE`. Modified `/etc` conffiles are normally preserved by reinstall; repair the exact configuration value or restore a verified original file rather than claiming reinstall reset it.
2. If a file under /etc/dbus-1 is unowned, identify its author/purpose. Open it with sudo nano /exact/file. Read the enclosing `<policy user="...">`/`group`/`context` before changing a wildcard: a root-only grant can be legitimate. Remove only a confirmed unauthorized grant allowing ordinary users to own privileged bus names or invoke an unprotected administrative interface. Some broad message-routing permissions are legitimate when the service performs its own authorization. Preserve service-specific package rules.
3. If an unapproved local activation file is confirmed, preserve it outside the active search path: sudo install -d -m 700 /root/cp-quarantine; sudo mv /exact/local/file /root/cp-quarantine/. Do not move package files from /usr/share or /lib.
4. If the D-Bus activation file points to an unauthorized executable, check dpkg-query -S on that executable and its parent path. Quarantine only the confirmed planted executable and activation file.
5. If a systemd unit/drop-in is the unauthorized trigger, inspect systemctl cat UNIT and systemctl show UNIT -p FragmentPath,DropInPaths,ExecStart,User,EnvironmentFiles. Remove the confirmed bad ExecStart/Environment override from the exact local drop-in; then run sudo systemctl daemon-reload. Do not disable dbus.service, dbus.socket, polkit, udisks2 or NetworkManager as a blanket fix.
6. After changing D-Bus XML, reload the running bus configuration: sudo dbus-send --system --print-reply --type=method_call --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.ReloadConfig. Restart only the affected application service if its activation target changed.

🟩 **VERIFY — Prove the repair**

~~~bash
sudo grep -RnsE 'send_destination="\*"|own="\*"' /etc/dbus-1 /usr/share/dbus-1 2>/dev/null
busctl --system list
systemctl --failed
namei -l /exact/remaining/file
~~~

No unexplained wildcard grant or untrusted writable parent remains. Required desktop login, device mounting, network management and other installed D-Bus clients still work. Refresh the Scoring Report.

</details>

<a id="d69"></a>

<details>
<summary>D69 — NTP/time synchronization configuration</summary>

~~~bash
timedatectl status
timedatectl timesync-status 2>/dev/null
timedatectl show -p NTPSynchronized -p NTP -p Timezone
systemctl is-active systemd-timesyncd chrony chronyd ntp 2>/dev/null
grep -RnsE '^(NTP|FallbackNTP|pool|server|peer)' /etc/systemd/timesyncd.conf /etc/systemd/timesyncd.conf.d /etc/chrony /etc/ntp.conf 2>/dev/null
~~~

**Expected baseline:** System clock synchronized = yes; NTP enabled when network time is required; timezone matches the image/README. Use one active time-sync daemon, not several competing daemons. Configured servers must be README-approved/internal sources or a trusted distribution pool; no unknown IP/domain. Domain-joined systems should use the domain time hierarchy, not an unrelated public NTP source.

🟨 **FIX — Exact steps**

- If systemd-timesyncd is the selected daemon, open sudo nano /etc/systemd/timesyncd.conf. In the existing `[Time]` section set `NTP=APPROVED_SERVER` and remove only the unauthorized server from any drop-in. Then run sudo systemctl restart systemd-timesyncd.
- If chrony is selected, open sudo nano /etc/chrony/chrony.conf. Keep approved pool/server lines and remove only a confirmed unauthorized source. Then run sudo systemctl restart chrony.
- Do not enable chrony and timesyncd together. Do not change timezone arbitrarily; use the README/image timezone.

🟩 **VERIFY — Prove it**

~~~bash
timedatectl status
timedatectl show -p NTPSynchronized -p NTP -p Timezone
chronyc sources -v 2>/dev/null
~~~

The clock reports synchronized, the active daemon uses the approved source, and logs/certificates work. Refresh the Scoring Report.

</details>

<a id="d70"></a>

<details>
<summary>D70 — Udisks/polkit mount permissions</summary>

```bash
systemctl status udisks2 --no-pager
sudo grep -RnsE 'udisks|polkit.Result.YES|MODE="?0?777|RUN\+=' /etc/udev/rules.d /etc/polkit-1/rules.d 2>/dev/null
```

A matching rule is a lead, not proof. Read it with `sudo less /EXACT/FILE`; compare its allowed users/actions and device match with the README. For a confirmed planted **whole local** rule, create `sudo install -d -m 700 /root/cp-quarantine` and move just that file with `sudo mv /EXACT/FILE /root/cp-quarantine/`. For a mixed legitimate rule, edit only the bad action using `sudo nano /EXACT/FILE`. After changing udev rules, use `sudo udevadm control --reload`; avoid triggering every device during the round. Polkit watches its rules directories; do not kill the desktop bus.

**Verify:** an authorized user can still mount required media and unauthorized privilege is removed. Use D55 for autorun; do not disable keyboard/storage hardware or the entire udisks service as a generic fix.

</details>

<a id="d71"></a>

<details>
<summary>D71 — APT hooks and package scripts</summary>

```bash
sudo grep -RnsE 'Pre-Invoke|Post-Invoke|Pre-Install-Pkgs' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
dpkg-divert --list
```

For a hook reported by the search, use `sudo less /EXACT/FILE`, then `dpkg-query -S /EXACT/FILE` and `namei -l /PATH/TO/ITS/PROGRAM`. Expected hooks include package-cache maintenance; an unknown root hook executing a downloaded or ordinary-user-writable script needs investigation before APT runs.

Remove a confirmed injected hook with `sudo nano /EXACT/FILE`, preserving the surrounding APT syntax and legitimate hooks. If an entire unowned local fragment is planted, move just it outside `/etc/apt/apt.conf.d`. Do not delete package scripts under `/var/lib/dpkg/info` or remove an unexplained diversion blindly; use D34 for the exact diversion procedure.

**Verify:** `apt-config dump` parses, the bad hook is absent, and D06/D07's trusted `sudo apt update` succeeds. Source trust must be repaired before reinstalling anything.

</details>

<a id="d72"></a>

<details>
<summary>D72 — Command alternatives and symlink targets</summary>

```bash
builtin type -a sudo apt passwd ls
update-alternatives --get-selections | head -80
```

Investigate a command pointing to an unexpected user-writable program using `readlink -f /EXACT/COMMAND` and `namei -l /EXACT/COMMAND`. If it belongs to an alternatives group, run `update-alternatives --display GROUP`. Restore the approved existing target with `sudo update-alternatives --config GROUP` and choose its listed number; do not guess or add a new target.

A malicious alias/function is repaired in its declaring shell file through D47; a modified package executable through D34. `sudo` and `passwd` are not ordinarily alternatives groups, so do not create one for them.

**Verify:** a new terminal's `type -a` and `readlink -f` show the intended trusted executable; required command behavior works.

</details>

<a id="d73"></a>

<details>
<summary>D73 — Secure Boot is a diagnostic, not a quick toggle</summary>

```bash
mokutil --sb-state 2>/dev/null
cat /sys/kernel/security/lockdown 2>/dev/null
sudo journalctl -k -b | grep -i 'module verification' | tail -20
```

If the VM lacks UEFI/Secure Boot or `mokutil` is absent, do not install it or change virtual firmware just to fill this box. A disabled state is not by itself evidence of a planted vulnerability. If the README explicitly requires Secure Boot, record its firmware/driver requirements for the approved image-specific procedure; changing key enrollment/firmware blindly can prevent boot.

**Done for this four-hour guide:** the requirement/capability is recorded, required drivers remain functional, and no speculative boot change was made. Use D52/D53 for an identified malicious boot argument or module override.

</details>

<a id="d74"></a>

<details>
<summary>D74 — Required audit rules</summary>

```bash
sudo auditctl -s
sudo auditctl -l
sudo ls -l /etc/audit/rules.d
```

Use only if auditd/rule coverage is required. If `enabled` is `2`, live rule changes are locked until reboot; record the pending change for D79. If the image requires a watch on account-file writes, edit `sudo nano /etc/audit/rules.d/50-identity.rules` and add the required exact path, for example:

```text
-w /etc/passwd -p wa -k identity
```

Do not duplicate an existing equivalent rule or erase other watches. Inspect any disabling `-e 0` or broad `never` rule before loading. `sudo augenrules --check` checks whether the merged file differs; it is **not** a syntax validator. Apply reviewed changes with `sudo augenrules --load`, read its errors, then check `sudo auditctl -s` and `sudo auditctl -l`.

**Verify:** the intended rule appears and `sudo ausearch -k identity -ts recent` shows the actual relevant event when one occurs. A no-match before any watched event is normal. Do not modify an authentication file only to generate a test event.

</details>

<a id="d75"></a>

<details>
<summary>D75 — Log forwarding and retention overrides</summary>

```bash
sudo grep -RnsE 'Storage=|ForwardToSyslog|omfwd|@@|@' /etc/systemd/journald.conf* /etc/rsyslog.conf /etc/rsyslog.d 2>/dev/null
```

A line such as `*.* @@SERVER:514` forwards logs over TCP; `@` uses UDP. Compare destinations with the README. Remove only an unauthorized forwarding action in the exact file using `sudo nano /etc/rsyslog.d/FILE.conf`; preserve required local file actions and central logging. Restore a disabling journal storage override through D35.

Validate with `sudo rsyslogd -N1` before `sudo systemctl restart rsyslog` when installed. Run `logger -t cp-check 'Logging verification'`, then check `sudo journalctl -t cp-check -n 3 --no-pager` and the required configured destination. Do not print stored forwarding credentials or clear old logs.

</details>

<a id="d76"></a>

<details>
<summary>D76 — Unwanted NetworkManager profiles</summary>

```bash
nmcli -f NAME,UUID,TYPE,AUTOCONNECT,DEVICE connection show
nmcli connection show --active
```

Keep the active competition network. For a confirmed unwanted **inactive** connection, run `sudo nmcli connection modify uuid CONNECTION_UUID connection.autoconnect no`, then `sudo nmcli connection delete uuid CONNECTION_UUID` if removal is required. Copy the exact UUID from the first command; do not delete the active profile by a vague name. To change approved DNS use D33, keeping console access.

System connection files under `/etc/NetworkManager/system-connections` can contain secrets. Check with `sudo stat -c '%a %U:%G %n' /etc/NetworkManager/system-connections/*`; repair an incorrectly exposed exact file using `sudo chown root:root /EXACT/FILE` and `sudo chmod 600 /EXACT/FILE`. Do not print passwords with `--show-secrets`.

**Verify:** expected profiles remain, the unapproved autoconnect profile is gone, and DNS/network/scoring still work.

</details>

<a id="d77"></a>

<details>
<summary>D77 — IPv6 firewall matches IPv4 intent</summary>

```bash
ip -6 addr
ip -6 route
sudo ss -lntup
sudo ufw status verbose
```

For UFW, verify `/etc/default/ufw` contains `IPV6=yes`; correct it with `sudo nano /etc/default/ufw`, then `sudo ufw reload`. Keep required IPv6 client allowances: an IPv4-only `CLIENT_SUBNET` rule does not cover them. Repeat D26's service test from an approved IPv6-capable client when one is required.

For native nftables, inspect `sudo nft list ruleset`. A table of family `ip` handles IPv4 only; an `inet` input chain can handle both. Correct the existing manager's IPv6 policy, preserving neighbor/router discovery and required DHCPv6. Do not disable IPv6 or delete ICMPv6 rules as a shortcut.

**Verify:** the actual listening IPv6 sockets have intended filtering and required new client connections still work. If IPv6 is unassigned/unused, record that fact instead of assuming an IPv4 test proved IPv6.

</details>

<a id="d78"></a>

<details>
<summary>D78 — Package ownership of a suspicious file</summary>

```bash
dpkg-query -S /EXACT/FILE
stat -c '%a %U:%G %n' /EXACT/FILE
namei -l /EXACT/FILE
sha256sum /EXACT/FILE
```

Use the exact file found in an earlier task. A package owner helps identify the source; no owner alone does not mean malicious. A hash is an identifier, not a verdict. For a package-owned file run `sudo dpkg -V PACKAGE`; changed configuration may be legitimate.

Repair a confirmed modified package **binary** through D34's trusted reinstall/diversion steps. Fix a configuration's specific bad line rather than assuming reinstall overwrites it. Quarantine a confirmed planted local startup file only after disabling its trigger with D30/D31; preserve evidence when needed.

**Verify:** the identified unauthorized behavior is gone, expected package/permission checks pass, and the affected required app still works.

</details>

<a id="field-cards"></a>

## Quick repair index

Sensitive permissions → [D27](#d27) · Firewall → [D26](#d26) · Systemd → [D31](#d31) · Package files → [D34](#d34). Each repair appears once in its card.

<a id="sources"></a>

## Sources — open only when you need a setting reference

<details>
<summary>Verified Debian 12 references and research leads</summary>

The steps use Debian Bookworm or the installed service's documented behavior. The following map keeps reference material out of the work sequence.

| Tasks | Technical references |
|---|---|
| D02–D05, D12 | [passwd](https://manpages.debian.org/bookworm/passwd/passwd.1.en.html), [chage](https://manpages.debian.org/bookworm/passwd/chage.1.en.html), [login.defs](https://manpages.debian.org/bookworm/login/login.defs.5.en.html), [sudoers](https://manpages.debian.org/bookworm/sudo/sudoers.5.en.html), [visudo](https://manpages.debian.org/bookworm/sudo/visudo.8.en.html), [polkit rules](https://polkit.pages.freedesktop.org/polkit/polkit.8.html) |
| D06–D08 | [sources.list](https://manpages.debian.org/bookworm/apt/sources.list.5.en.html), [APT configuration and hooks](https://manpages.debian.org/bookworm/apt/apt.conf.5.en.html), [unattended-upgrade](https://manpages.debian.org/bookworm/unattended-upgrades/unattended-upgrade.8.en.html), [Bookworm periodic update script](https://sources.debian.org/src/apt/2.6.1/debian/apt.systemd.daily/), [Debian security tracker](https://security-tracker.debian.org/tracker/) |
| D09–D12 | [pam-auth-update](https://manpages.debian.org/bookworm/libpam-runtime/pam-auth-update.8.en.html), [pwquality settings](https://manpages.debian.org/bookworm/libpwquality-common/pwquality.conf.5.en.html), [pam_pwquality](https://manpages.debian.org/bookworm/libpam-pwquality/pam_pwquality.8.en.html), [Bookworm pwhistory](https://manpages.debian.org/bookworm/libpam-modules/pam_pwhistory.8.en.html), [faillock](https://manpages.debian.org/bookworm/libpam-modules/pam_faillock.8.en.html), [faillock.conf](https://manpages.debian.org/bookworm/libpam-modules/faillock.conf.5.en.html), [PAM control syntax](https://manpages.debian.org/bookworm/libpam-runtime/pam.d.5.en.html) |
| PAM reference implementation | [Bookworm dispatcher source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/libpam/pam_dispatch.c), [faillock source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/modules/pam_faillock/pam_faillock.c), [password-history source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/modules/pam_pwhistory/pam_pwhistory.c) |
| D15–D16 | [GNOME automatic login](https://help.gnome.org/system-admin-guide/login-automatic.html), [SDDM](https://manpages.debian.org/bookworm/sddm/sddm.conf.5.en.html), [LightDM configuration](https://github.com/canonical/lightdm/blob/main/data/lightdm.conf), [Firefox enterprise policies](https://mozilla.github.io/policy-templates/) |
| D26 | [UFW commands and complete rules](https://manpages.debian.org/bookworm/ufw/ufw.8.en.html), [nftables](https://manpages.debian.org/bookworm/nftables/nft.8.en.html) |
| D27–D34 | [ACL inspection](https://manpages.debian.org/bookworm/acl/getfacl.1.en.html), [ACL changes](https://manpages.debian.org/bookworm/acl/setfacl.1.en.html), [capabilities](https://manpages.debian.org/bookworm/libcap2-bin/getcap.8.en.html), [statoverride](https://manpages.debian.org/bookworm/dpkg/dpkg-statoverride.1.en.html), [diversions](https://manpages.debian.org/bookworm/dpkg/dpkg-divert.1.en.html), [cron](https://manpages.debian.org/bookworm/cron/crontab.5.en.html), [systemd units/overrides](https://manpages.debian.org/bookworm/systemd/systemd.unit.5.en.html), [lingering](https://manpages.debian.org/bookworm/systemd/loginctl.1.en.html) |
| D35–D36 | [journald configuration](https://manpages.debian.org/bookworm/systemd/journald.conf.5.en.html), [audit rules loading](https://manpages.debian.org/bookworm/auditd/augenrules.8.en.html), [auditctl](https://manpages.debian.org/bookworm/auditd/auditctl.8.en.html), [AppArmor](https://manpages.debian.org/bookworm/apparmor/apparmor.7.en.html) |
| D37–D38 | [sysctl loading](https://manpages.debian.org/bookworm/procps/sysctl.8.en.html), [kernel protections](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html), [network sysctl/interface behavior](https://docs.kernel.org/networking/ip-sysctl.html), [PAM limits](https://manpages.debian.org/bookworm/libpam-modules/limits.conf.5.en.html), [systemd-coredump policy](https://manpages.debian.org/bookworm/systemd-coredump/coredump.conf.5.en.html) |

The D11 sequence is an adaptation for the stated local Debian stack. It is not a universal profile; complete the real-login test on the actual image before marking it done.

### Additional targeted references

[NFS exports](https://manpages.debian.org/bookworm/nfs-kernel-server/exports.5.en.html) · [CUPS listeners](https://manpages.debian.org/bookworm/cups-daemon/cupsd.conf.5.en.html) · [NetworkManager commands](https://manpages.debian.org/bookworm/network-manager/nmcli.1.en.html) · [Bookworm su group restriction](https://manpages.debian.org/bookworm/libpam-modules/pam_wheel.8.en.html) · [Bookworm cron access lists](https://manpages.debian.org/bookworm/cron/crontab.1.en.html) · [Bookworm at jobs](https://manpages.debian.org/bookworm/at/at.1.en.html) · [GNOME dconf locks](https://help.gnome.org/system-admin-guide/dconf-lockdown.html) · [D-Bus policy](https://dbus.freedesktop.org/doc/dbus-daemon.1.html) · [D-Bus activation keys](https://dbus.freedesktop.org/doc/dbus-specification.html#message-bus-starting-services) · [nftables IPv6 infrastructure](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation).

### Required-service references

<a id="service-source-1"></a>

1. [Debian Bookworm OpenSSH configuration](https://manpages.debian.org/bookworm/openssh-server/sshd_config.5.en.html) and [sshd test modes](https://manpages.debian.org/bookworm/openssh-server/sshd.8.en.html).
<a id="service-source-2"></a>

2. [Debian apache2ctl](https://manpages.debian.org/bookworm/apache2/apache2ctl.8.en.html), [Apache command options](https://httpd.apache.org/docs/2.4/programs/httpd.html), [directory options](https://httpd.apache.org/docs/2.4/mod/core.html#options), and [Apache source: DUMP_INCLUDES](https://github.com/apache/httpd/blob/trunk/server/main.c).
<a id="service-source-3"></a>

3. [nginx command-line validation and configuration dump](https://nginx.org/en/docs/switches.html), [autoindex](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html), and [access module](https://nginx.org/en/docs/http/ngx_http_access_module.html).
<a id="service-source-4"></a>

4. [PHP per-directory configuration](https://www.php.net/manual/en/configuration.file.per-user.php), [PHP core INI directives](https://www.php.net/manual/en/ini.core.php), and [Debian PHP-FPM checks](https://manpages.debian.org/bookworm/php8.2-fpm/php-fpm8.2.8.en.html).
<a id="service-source-5"></a>

5. [Debian Bookworm vsftpd configuration](https://manpages.debian.org/bookworm/vsftpd/vsftpd.conf.5.en.html) and [startup options](https://manpages.debian.org/bookworm/vsftpd/vsftpd.8.en.html).
<a id="service-source-6"></a>

6. [Debian Bookworm Samba share configuration](https://manpages.debian.org/bookworm/samba-common-bin/smb.conf.5.en.html) and [testparm](https://manpages.debian.org/bookworm/samba-common-bin/testparm.1.en.html).
<a id="service-source-7"></a>

7. [MariaDB system variables](https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables), [LOAD DATA INFILE versus LOCAL](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/inserting-loading-data/load-data-into-tables-or-index/load-data-infile), [SHOW CREATE USER](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/show/show-create-user), [SHOW GRANTS](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/show/show-grants), and [REVOKE](https://mariadb.com/docs/server/reference/sql-statements/account-management-sql-statements/revoke).
<a id="service-source-8"></a>

8. [PostgreSQL 15 authentication order](https://www.postgresql.org/docs/15/auth-pg-hba-conf.html), [HBA error view](https://www.postgresql.org/docs/15/view-pg-hba-file-rules.html), and [configuration error view](https://www.postgresql.org/docs/15/view-pg-file-settings.html).
<a id="service-source-9"></a>

9. [BIND 9.18 configuration reference](https://bind9.readthedocs.io/en/v9.18.43/reference.html) and [validation/query tools](https://bind9.readthedocs.io/en/v9.18.43/manpages.html).
<a id="service-source-10"></a>

10. [Debian Bookworm DHCP configuration](https://manpages.debian.org/bookworm/isc-dhcp-server/dhcpd.conf.5.en.html), [dhcpd test/restart behavior](https://manpages.debian.org/bookworm/isc-dhcp-server/dhcpd.8.en.html), and [conditional statements](https://manpages.debian.org/bookworm/isc-dhcp-common/dhcp-eval.5.en.html).
<a id="service-source-11"></a>

11. [Bookworm postconf inspection](https://manpages.debian.org/bookworm/postfix/postconf.1.en.html), [Postfix policy parameters](https://manpages.debian.org/bookworm/postfix/postconf.5.en.html), and [check/reload commands](https://manpages.debian.org/bookworm/postfix/postfix.1.en.html).
<a id="service-source-12"></a>

12. [Bookworm doveconf](https://manpages.debian.org/bookworm/dovecot-core/doveconf.1.en.html), [Dovecot 2.3 TLS behavior](https://doc.dovecot.org/2.3/configuration_manual/dovecot_ssl_configuration/), and [Dovecot 2.3 core settings](https://doc.dovecot.org/2.3/settings/core/).

</details>

[Repository index](../../README.md) · [Debian forensics](forensics.md) · [Current checklist](Checklists/debian-checklist.md)
