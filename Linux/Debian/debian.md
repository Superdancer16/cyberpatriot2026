# Debian 12 — State Round runbook

**Run the checks in order.** For each issue: open the named setting → make the listed change → run the verification command → refresh the Scoring Report → move on.

Use the [80-check tracker](Checklists/debian-checklist.md). Complete GNOME checks only on GNOME; KDE/Xfce checks only on those desktops. Service checks apply only to roles named in the image README.

🟦 CHECK = find it · 🟨 FIX = exact change · 🟩 VERIFY = prove it · 🟥 STOP = do not make a change that locks out the administrator or breaks a required service.

<a id="d01"></a>

### D01 — Read the README and protect evidence

- [ ] **🎯 DO THIS — Read the README and protect evidence** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


- [ ] Record authorized **administrators**, **ordinary users**, required groups, protected passwords, required services/ports and prohibited software/media. Record the starting score and report timestamp.
- [ ] Open the forensic questions **before** deleting files, users, packages, history or logs. Answer them or preserve the exact evidence they need. Use the separate [Linux forensic guide](../forensics.md) if necessary; return here afterward.
- [ ] Open each required website/share/service once and note how to test it. Keep that test available for the corresponding service card.

🟩 **VERIFY — Done:** you have a short requirements list, an initial score and no unresolved evidence-dependent deletion.

<a id="d02"></a>

### D02 — Confirm Debian 12, administrator access and one backup

- [ ] **🎯 DO THIS — Confirm Debian 12, administrator access and one backup** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Before privileged commands, check command resolution:

```bash
builtin type -a sudo passwd apt ls
printf '%s\n' "$PATH"
```

If a command unexpectedly resolves to an injected alias/function or user-writable replacement, use its verified system path and remove the confirmed override from its declaring startup file before proceeding. A normal user's legitimate private command directory is not by itself malicious.

```bash
cat /etc/os-release
id
sudo -v
sudo -i
```

Expect `VERSION_ID="12"` / `bookworm`. Leave the resulting root console open; use another terminal for the remaining `sudo` commands. If sudo is unavailable, use `su -` with the README's root password and omit `sudo` while operating as root. Do not grant yourself unapproved privileges.

Run once:

```bash
sudo install -d -m 700 /root/cp-backup
sudo cp -an /etc /root/cp-backup/
sudo test -f /root/cp-backup/etc/passwd
```

🟩 **VERIFY — Done:** the last command succeeds, and a fresh authorized administrator login can elevate. Stay on Debian 12; `stable` can refer to a different release. A non-12 practice image needs its own version-specific instructions.

<a id="stage-3"></a>
<a id="accounts"></a>

> **🧭 Jump to a stage:** [Start](#d01) · [Accounts](#d03) · [Password/PAM](#d09) · [Software and media](#d13) · [Desktop](#d15) · [Required services](#d17) · [Network roles](#d23) · [Firewall](#d26) · [Permissions](#d27) · [Persistence](#d30) · [Logging and protection](#d35) · [Advanced checks](#d68) · [Final verification](#d80) · [Hands-on field cards](#field-cards)

## How to use this guide

- [ ] **🎯 DO THIS:** Read the image README and answer/preserve forensic questions before removing anything.
- [ ] **🎯 DO THIS:** Complete each applicable check in order: CHECK → FIX → VERIFY → refresh the Scoring Report.
- **⭐ EASIEST WAY — GUI:** Use GNOME/desktop settings when available; use the service-specific console or terminal for server roles.
- **🔁 ALTERNATE — Terminal:** Commands are the primary route for many Debian server tasks. If a GUI route and command alternative are both shown, choose one method, not both.
- **↩️ UNDO:** Save the original config file or value before editing. Keep the D02 root console open during PAM, sudo, firewall, SSH, boot and systemd changes.
- **⚠️ STOP:** Do not assume the desktop is GNOME, replace Debian 12 repositories with another release, or remove a service/role required by the README.
- **Point tracking:** Refresh the Scoring Report after each completed fix and record the actual delta; a checklist item is not a guaranteed scoring item.

## Accounts and privileges

## 02 · Accounts, groups and administrator access

<a id="d03"></a>

### D03 — Remove unauthorized accounts

- [ ] **🎯 DO THIS — Remove unauthorized accounts** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
getent passwd
getent passwd | awk -F: '$3==0 {print $1,$3,$6,$7}'
getent group sudo
sudo passwd -Sa
~~~
Compare every account with the README. Normally only root has UID 0. Check low-UID accounts against installed services before treating them as suspicious.

🟨 **FIX**

For a confirmed unauthorized human account named USER, preserve forensic evidence first, then disable it:
~~~bash
sudo passwd -l USER
sudo usermod --expiredate 1970-01-02 USER
~~~
If the README explicitly requires removal, run sudo deluser USER after preserving its home; do not add --remove-home. Do not delete root or service accounts. For an extra UID-0 entry, use sudo vipw and sudo vipw -s only after identifying the planted entry; never edit the real root entry.

🟩 **VERIFY**
~~~bash
getent passwd USER
sudo passwd -S USER
~~~
The unauthorized account is locked/expired or absent; approved users still work.

<a id="d04"></a>

### D04 — Create required users and correct group memberships

- [ ] **🎯 DO THIS — Create required users and correct group memberships** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
getent passwd
getent group
id USER
~~~

🟨 **FIX**

Use only the names/groups in the README:
- Create a missing user: sudo adduser --disabled-password USER.
- Create a missing group: sudo addgroup GROUP.
- Add membership: sudo adduser USER GROUP.
- Remove an unapproved membership: sudo deluser USER GROUP.
- Correct a primary group: sudo usermod -g GROUP USER.

For sudo, add an approved administrator with sudo adduser ADMIN sudo; remove an unapproved member with sudo deluser USER sudo. Do not remove service-account groups needed by installed services.

🟩 **VERIFY**
~~~bash
id USER
getent group GROUP
~~~
The required membership is shown. Log out/in to refresh the user's group list.

<a id="d05"></a>

### D05 — Remove unauthorized sudo and polkit grants

- [ ] **🎯 DO THIS — Remove unauthorized sudo and polkit grants** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
sudo visudo -c
sudo grep -RnsE 'NOPASSWD|!authenticate|ALL=' /etc/sudoers /etc/sudoers.d
sudo -l -U USER
sudo grep -RnsE 'addRule|polkit.Result.YES|AUTH_ADMIN|return true' /etc/polkit-1/rules.d /etc/polkit-1/localauthority 2>/dev/null
~~~

🟨 **FIX**

**Sudo group:** remove the unapproved member with sudo deluser USER sudo.

**Sudoers file:**
1. Open the exact file reported by grep: sudo visudo -f /etc/sudoers.d/FILENAME. For the main file, use sudo visudo.
2. Delete the exact unauthorized user/group grant or NOPASSWD rule. Keep the normal %sudo ALL=(ALL:ALL) ALL administrator rule if required.
3. Save and exit; visudo validates syntax.

**Polkit rule:**
1. Open the exact local file returned by grep: sudo nano /etc/polkit-1/rules.d/FILENAME.rules.
2. If it contains an unconditional grant to all users (for example return polkit.Result.YES without a valid identity/action restriction), move the confirmed planted file out of the active directory: sudo mv /etc/polkit-1/rules.d/FILENAME.rules /root/FILENAME.rules.disabled.
3. If the file also contains legitimate rules, delete only the offending rule block.
4. Do not remove packaged rules under /usr/share/polkit-1.

🟩 **VERIFY**
~~~bash
sudo visudo -c
sudo -l -U USER
sudo find /etc/polkit-1/rules.d -type f -print
~~~
The unauthorized grant is gone; approved admin sudo and normal desktop authentication still work.

<a id="d06"></a>

### D06 — Repair repositories and package-manager overrides

- [ ] **🎯 DO THIS — Repair repositories and package-manager overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Inspect before running package operations:

```bash
sudo grep -RnsE '^(deb |deb-src |Types:|URIs:|Suites:|Components:|Signed-By:|Trusted:|Enabled:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
sudo grep -RnsE '(Pre|Post)-Invoke|Pre-Install-Pkgs|AllowInsecure|AllowWeak|AllowUnauthenticated|AllowDowngradeToInsecure|Verify-Peer|Verify-Host|Check-Valid-Until|Proxy' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
sudo grep -Rns . /etc/apt/preferences /etc/apt/preferences.d 2>/dev/null
apt-mark showhold
```

Edit the existing source file; do not create a second copy of the same repository. Normal Debian 12 entries are:

```text
deb https://deb.debian.org/debian bookworm main non-free-firmware
deb https://deb.debian.org/debian bookworm-updates main non-free-firmware
deb https://security.debian.org/debian-security bookworm-security main non-free-firmware
```

Keep legitimate required `contrib`/`non-free` components or vendor repositories. For `.sources` files, repair the existing `URIs`, `Suites`, `Components` and `Signed-By` fields instead. Use `bookworm`, `bookworm-updates` and `bookworm-security`, not `stable`, `trixie`, Ubuntu suites or an attacker-controlled source.

Use `apt-config dump` to verify effective options and any custom `Dir::Etc` configuration paths. Remove unauthorized trust/signature bypasses (`trusted=yes`, `Trusted: yes`, `AllowUnauthenticated`) and unexplained proxy/pinning settings. Investigate package hooks that execute unexpected programs; ordinary Debian hooks are legitimate. If a hold blocks a required security update, release **that package only** with `sudo apt-mark unhold PACKAGE`.

🟩 **VERIFY — Done:** the intended Debian signing key is used, security updates have an eligible source, and no unexplained override blocks or replaces them. Do not bypass a signature error.

<a id="d07"></a>

### D07 — Install available updates and needed policy tools

- [ ] **🎯 DO THIS — Install available updates and needed policy tools** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Include installed Firefox ESR and required server packages. A held-back package needs its dependency/pinning issue resolved; do not use a blind `full-upgrade`. Install the tools used below if missing:

```bash
sudo apt install libpam-pwquality unattended-upgrades acl libcap2-bin
```

🟩 **VERIFY — Done:** updates finish without unresolved signature/dependency errors; `apt list --upgradable` has no unexplained pending required update. Do not restart the VM merely to test this step.

<a id="d08"></a>

### D08 — Enable automatic security updates

- [ ] **🎯 DO THIS — Enable automatic security updates** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Edit `/etc/apt/apt.conf.d/20auto-upgrades`:

```text
APT::Periodic::Enable "1";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

In `/etc/apt/apt.conf.d/50unattended-upgrades`, set `Unattended-Upgrade::Automatic-Reboot "false";` outside the origins block. A missing Bookworm security pattern can be added to the existing `Origins-Pattern` block as:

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

## Authentication and password policy

Use README-specified numbers. When none are given, this guide uses **12 characters with all four character classes, history 5, maximum age 90 days, minimum age 1 day, warning 7 days; 5 failed password attempts within 900 seconds, unlocked after 900 seconds**. These are working policy defaults, not a claim about secret scoring thresholds.

## 04 · Password policy and PAM authentication

<a id="d09"></a>

### D09 — Check the active PAM path for bypasses

- [ ] **🎯 DO THIS — Check the active PAM path for bypasses** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
dpkg-query -W libpam-runtime libpam-modules libpam-pwquality
grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth /etc/pam.d/common-account /etc/pam.d/common-password
sudo grep -RnsE 'pam_(permit|exec|script|succeed_if)|nullok|pam_unix|pam_faillock' /etc/pam.d
```

Remove a **confirmed injected** early authentication bypass or unapproved program hook from the actual affected file. A trailing `pam_permit` in a generated Debian stack is normal; do not delete every match. Remove `nullok` from active password-authentication rules when empty passwords are prohibited; D12 also repairs affected accounts.

**D10–D11's exact examples apply to the local Debian Unix stack.** If legitimate `pam_sss`, `pam_winbind`, LDAP, fingerprint or other custom authentication changes its control flow, retain that integration and adapt its supported profile. Do not replace the file with a local-only example.

🟩 **VERIFY — Done:** you know which modules actually authenticate users and have removed only identified bypasses. Keep the D02 root console open through D12.

<a id="d10"></a>

### D10 — Enforce password quality and history

- [ ] **🎯 DO THIS — Enforce password quality and history** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
sudo pam-auth-update
sudo nano /etc/security/pwquality.conf
```

Keep **Unix authentication** enabled and select the supplied password-quality profile if needed. Preserve other required profiles; do not use `--force`. In `pwquality.conf`, set:

```text
minlen = 12
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
enforce_for_root
```

Inspect existing `pwquality.conf.d` files and PAM-line options for conflicting requirements. On Bookworm, the main quality file is read after its drop-ins; PAM module options can override the file.

Edit `/etc/pam.d/common-password`. For the local stack from D09, place **one** history rule after quality and before Unix password storage. The relevant sequence is:

```text
password requisite pam_pwquality.so retry=3
password requisite pam_pwhistory.so remember=5 use_authtok enforce_for_root
password [success=1 default=ignore] pam_unix.so obscure use_authtok try_first_pass yescrypt
password requisite pam_deny.so
password required pam_permit.so
```

Preserve legitimate trailing modules and existing secure Unix options. Do not append a second copy of the stack. Bookworm's `pam_pwhistory` uses the module's `remember=` option; do not assume a newer `pwhistory.conf` procedure. Keep `yescrypt` rather than downgrading it to match an old checklist.

🟩 **VERIFY — Done:** quality → history → password storage appear in that order, with the same password token passed through. Test actual password rejection/acceptance while setting final passwords in D12.

<a id="d11"></a>

### D11 — Enable failed-password lockout in the actual PAM stack

- [ ] **🎯 DO THIS — Enable failed-password lockout in the actual PAM stack** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Edit `/etc/security/faillock.conf`:

```text
deny = 5
fail_interval = 900
unlock_time = 900
silent
```

Remove/comment existing `even_deny_root` and `root_unlock_time` unless required; either can enable root lockout. Editing this policy file alone does **not** activate the module.

For the verified local `pam_unix → pam_deny → pam_permit` authentication path, edit `/etc/pam.d/common-auth` so that its relevant block becomes:

```text
auth required pam_faillock.so preauth
auth [success=2 default=bad] pam_unix.so
auth [default=die] pam_faillock.so authfail
auth requisite pam_deny.so
auth required pam_faillock.so authsucc
```

Preserve legitimate Unix options except prohibited `nullok`, plus existing legitimate optional trailing modules such as `pam_cap`. Replace the old authentication `pam_permit` line with `authsucc`; do not add a second complete block. The success jump is **2** because it skips `authfail` and `pam_deny`. Leave `common-account` unchanged for this layout.

🟩 **VERIFY — Done:** choose an approved ordinary account whose current password is known and whose tally is clear. Inspect `sudo faillock --user USER`; reset only that test account if necessary. From a separate **non-root** terminal, use `su - USER`: one controlled wrong-password attempt should appear in the tally; a subsequent correct login should clear it. Keep that ordinary-user session for D12. If no eligible known-password account exists, set an authorized account's final password in D12 first, then complete this login test. Do not deliberately lock out the active administrator. This is password-authentication lockout, not a universal SSH-key ban.

If authentication breaks, use the retained root console to restore the changed `common-auth` file from `/root/cp-backup/etc/pam.d/`, then run `faillock --user USER --reset`. No daemon restart is needed for the restored PAM file. Do not blindly regenerate the stack after these local edits.

<a id="d12"></a>

### D12 — Set strong passwords, aging and root policy

- [ ] **🎯 DO THIS — Set strong passwords, aging and root policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


**Test before setting minimum age:** in the eligible ordinary user's session from D11, run `passwd`. Try one weak candidate to confirm rejection, then set that account's intended final strong password. If its old minimum-age setting blocks the test, temporarily run `sudo chage -m 0 USER` for this account from the administrator terminal; the final aging command below restores the policy. Skip this test on a README-protected password.

Set a unique strong password for each **other** authorized human account, including a weak current-user password unless the README protects it. This also finishes accounts created in D04. Use the prompt, not a password embedded in a command:

```bash
sudo passwd USER
sudo passwd -S USER
```

For defaults, edit `/etc/login.defs` once:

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

🟩 **VERIFY — Done:** human accounts have usable strong passwords and matching aging; no prohibited empty password remains; a fresh ordinary login and `sudo -k` followed by `sudo -v` work. The weak-password rejection was tested before final aging. Root's `su - USER` alone does not test that user's password.

<a id="cleanup"></a>

## Prohibited content and desktop

<a id="d61"></a>
### D61 — su access and PAM group restriction

- [ ] **🎯 DO THIS — su access and PAM group restriction** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo grep -Rns 'pam_wheel' /etc/pam.d/su /etc/pam.d 2>/dev/null
getent group sudo
~~~

🟨 **FIX**

Inspect /etc/pam.d/su and pam_wheel.so. Restrict su only if the image policy requires it; test an approved admin and an ordinary user separately.

🟩 **VERIFY**



<a id="d64"></a>
### D64 — root console and securetty policy

- [ ] **🎯 DO THIS — root console and securetty policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo cat /etc/securetty 2>/dev/null
sudo grep -Rns 'pam_securetty' /etc/pam.d 2>/dev/null
~~~

🟨 **FIX**

Inspect /etc/securetty and pam_securetty references. Preserve VM console recovery; this does not control SSH authentication.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d65"></a>
### D65 — default umask and inherited ACLs

- [ ] **🎯 DO THIS — default umask and inherited ACLs** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
grep -RnsE 'umask|UMASK' /etc/login.defs /etc/profile /etc/profile.d /etc/bash.bashrc 2>/dev/null
~~~

🟨 **FIX**

Inspect /etc/login.defs, /etc/profile, /etc/profile.d and shell rc files. Set only required default umask; test new file and directory permissions in a fresh session.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

## 05 · Prohibited applications, games and media

<a id="d13"></a>

### D13 — Remove prohibited applications

- [ ] **🎯 DO THIS — Remove prohibited applications** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
dpkg-query -W -f='${binary:Package}\t${db:Status-Abbrev}\n'
```

Use the README's ban list. Look for games, peer-to-peer clients, unauthorized remote access and prohibited attack tools; a name such as `nmap`, `wireshark` or `netcat` is not by itself permission to remove it. Check **installed** Snap/Flatpak inventories too if those managers exist (`snap list`, `flatpak list`).

For each confirmed prohibited package:

```bash
apt -s purge PACKAGE
sudo apt purge PACKAGE
dpkg-query -W -f='${db:Status-Abbrev}\n' PACKAGE
```

Proceed only if the removal list preserves required applications and their dependencies. Do not run blanket `autoremove` or wildcard purges. Remove a prohibited Snap/Flatpak using its actual package ID and manager. Portable applications under `/opt`, `/usr/local` or a home directory need their own exact-file removal.

🟩 **VERIFY — Done:** the prohibited application is no longer installed/running, and a required dependency was not removed.

### 🎮 GUI path for games

Open **Menu → Administration → Software Manager** (or the installed app manager), search the exact README-banned game and choose Remove. Also inspect Flatpak/Snap inventories and Menu → Games. For APT, simulate with `apt -s purge PACKAGE`, review removals, then purge the exact package. For Flatpak/Snap, remove by exact app ID/name. Do not remove shared dependencies or educational apps merely because their names contain “game”.

<a id="d14"></a>

### D14 — Remove prohibited media and disguised files

- [ ] **🎯 DO THIS — Remove prohibited media and disguised files** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Search once, including hidden folders and Trash:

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

## 06 · Desktop security — GNOME together, other desktops separately

### 🎵 GUI path for music and media

Open **File Manager → each user's Home → Music / Videos / Downloads / Desktop**; press **Ctrl+H** for hidden folders and inspect Trash. Search /home, /root, /tmp, /var/tmp and /opt. Run `file -- '/exact/path/file'` before deletion. Preserve forensic evidence; remove only exact files prohibited by README with File Manager → Delete or `rm -i -- '/exact/path/file'`. Keep required business media, wallpapers, application assets and allowed school files.

<a id="d15"></a>

### D15 — Disable automatic and guest login

- [ ] **🎯 DO THIS — Disable automatic and guest login** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
systemctl status display-manager --no-pager
```

Use the branch for the installed display manager:

| Installed manager | Edit once | Required result |
|---|---|---|
| GDM3 | `/etc/gdm3/daemon.conf`, existing `[daemon]` section | `AutomaticLoginEnable=false` and `TimedLoginEnable=false`; no active automatic-login account |
| LightDM | Run `lightdm --show-config`; edit the file supplying the active `[Seat:*]` settings | `allow-guest=false`, empty `autologin-user=`, and `autologin-guest=false` |
| SDDM | Existing `[Autologin]` section in `/etc/sddm.conf` or its active drop-in | Empty `User=`; `Relogin=false` |

Remove a conflicting override instead of adding repeated settings. A headless image has no display-manager task. Do not restart the display manager during your current work; it can close the desktop and unsaved work.

🟩 **VERIFY — Done:** the effective configuration requires an authorized user's login; no guest/automatic session is enabled.

<a id="d16"></a>

### D16 — Lock the desktop and remove unsafe browser settings

- [ ] **🎯 DO THIS — Lock the desktop and remove unsafe browser settings** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Use the authorized user's desktop, not the root console:

- **GNOME:** Settings → Privacy → Screen Lock: turn automatic locking on; use the README's timeout, or a 5-minute blank-screen timeout with immediate lock. Other desktops: use the equivalent screen-lock/security settings and test the lock shortcut.
- Settings → Sharing: disable unapproved screen sharing/remote desktop. Preserve a README-required remote service.
- **Firefox ESR:** Settings → Privacy & Security → Security: enable protection against dangerous/deceptive content and downloads. Remove unauthorized extensions and proxy/search/homepage overrides. Keep required internal proxy settings.
- If a browser setting is locked, inspect `about:policies` and the actual Firefox policy/AutoConfig files (`/etc/firefox-esr`, installation `distribution/policies.json`, `mozilla.cfg`). Remove only the unauthorized policy/override.

🟩 **VERIFY — Done:** a screen lock requires authentication; the expected browser settings remain effective after reopening Firefox; required sites still load.

<a id="network"></a>

## Network exposure

<a id="d55"></a>

## D55 — Removable-media automount and autorun policy

- [ ] **🎯 DO THIS — Removable-media automount and autorun policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
gsettings get org.gnome.desktop.media-handling automount 2>/dev/null
gsettings get org.gnome.desktop.media-handling automount-open 2>/dev/null
gsettings get org.gnome.desktop.media-handling autorun-never 2>/dev/null
sudo grep -RnsE 'automount|autorun|media-handling' /etc/dconf/db /etc/udev/rules.d /etc/polkit-1/rules.d 2>/dev/null
~~~

Run GNOME gsettings as the logged-in desktop user, not root. Inspect effective dconf policy and later keyfiles; a local override can re-enable automount after a GUI setting is changed. Disable autorun/automatic opening when the policy requires it, but preserve required removable-media workflows. Check udisks/polkit rules for unauthorized mount privileges.

🟩 **VERIFY — Done:** effective policy matches the image requirements after sudo dconf update when system dconf files changed; a test user's session reflects the intended value.

<a id="d56"></a>

## D56 — Login-screen and dconf overrides that defeat desktop settings

- [ ] **🎯 DO THIS — Login-screen and dconf overrides that defeat desktop settings** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo grep -RnsE 'automount|autorun-never|lock-enabled|idle-delay|autologin|allow-guest|disable-user-list' /etc/dconf /etc/gdm3 /etc/lightdm /etc/sddm.conf* 2>/dev/null
sudo dconf dump /org/gnome/desktop/ 2>/dev/null
~~~

Check effective display-manager configuration and dconf database order. On GNOME, inspect /etc/dconf/db/local.d/ and /etc/dconf/db/local.d/locks/; system policy may override per-user GUI settings. On LightDM, legacy SeatDefaults sections and later drop-ins may override Seat:* settings. Remove only the unauthorized override, then run sudo dconf update for changed system keyfiles and re-login to test. Do not edit generated grub.cfg or compiled dconf databases directly.

🟩 **VERIFY — Done:** effective login/lock/automount values—not just the GUI's displayed value—match policy.

<a id="d57"></a>

## D57 — Firefox profile-level security overrides and managed policies

- [ ] **🎯 DO THIS — Firefox profile-level security overrides and managed policies** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo find /home -type f \\( -name prefs.js -o -name user.js -o -name policies.json -o -name extensions.json \\) -print 2>/dev/null
sudo grep -RnsE 'safebrowsing\\.(malware|phishing)\\.enabled|xpinstall\\.whitelist\\.required|security\\.tls|network\\.proxy|browser\\.startup\\.homepage' /home/*/.mozilla /etc/firefox-esr /usr/lib/firefox-esr/distribution 2>/dev/null
~~~

Inspect each actual Firefox ESR profile and enterprise policy source. user.js can reapply settings at every start even after a GUI change; prefs.js is profile-specific. Remove only unauthorized security downgrades, proxy/extension policies or homepage redirects. Preserve required proxy and approved extensions. Reopen Firefox and verify the effective policy page/settings.

🟩 **VERIFY — Done:** safe-browsing protections and approved browser policy persist across a restart; required internal sites still load.

<a id="d66"></a>
### D66 — home dotfiles, symlinks and permissions

- [ ] **🎯 DO THIS — home dotfiles, symlinks and permissions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo find /home -maxdepth 3 -type f \( -name '.profile' -o -name '.bashrc' -o -path '*/.config/autostart/*' -o -path '*/.ssh/*' \) -ls 2>/dev/null
~~~

🟨 **FIX**

Inspect hidden home files, symlink targets, .ssh, .config/autostart, .profile and .bashrc. Remove only confirmed unauthorized startup commands or writable paths.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d67"></a>
### D67 — X11/Xorg local display exposure

- [ ] **🎯 DO THIS — X11/Xorg local display exposure** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Listen|TCPListen|X11Forwarding' /etc/X11 /etc/ssh 2>/dev/null
sudo ss -lntup
~~~

🟨 **FIX**

Inspect Xorg listening options, Xauthority ownership and remote desktop services. Disable network display only if not required; test a new local desktop session.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d70"></a>
### D70 — USB/udisks authorization and automount rules

- [ ] **🎯 DO THIS — USB/udisks authorization and automount rules** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
systemctl status udisks2 --no-pager
sudo find /etc/udev/rules.d /etc/polkit-1/rules.d -type f -ls 2>/dev/null
~~~

🟨 **FIX**

Inspect udisks2, polkit and udev rules. Disable autorun/automount only when required; do not block keyboard, storage or forensic media.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

## 07 · Required services and network roles

<a id="d17"></a>

### D17 — Stop unauthorized listeners and services

- [ ] **🎯 DO THIS — Stop unauthorized listeners and services** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

<a id="stage-4"></a>
<a id="services"></a>
<a id="16-critical-services-complete-manual-procedures"></a>

## Required services — complete every role the README requires

Do each required card once; skip only unrequired roles. A required role that is missing or stopped is **unresolved**, not N/A. Use the original `/etc` backup from D02; preserve any application data separately before touching it. A syntax error means **stop before reload**. A running service alone does not prove its required function works.

**If a required service is missing:** identify the README's exact package and check for a competing server/listener, especially DHCP. Confirm its assigned network/interfaces before installing. Preview `sudo apt-get -s install PACKAGE`, then run `sudo apt-get install PACKAGE` only if the preview preserves required software. Common package → unit pairs are `openssh-server` → `ssh`, `apache2` → `apache2`, `nginx` → `nginx`, `vsftpd` → `vsftpd`, `samba` → `smbd`, `mariadb-server` → `mariadb`, and `bind9` → `named`; use the assigned implementation for other roles. Installation may start the daemon, so inspect its actual configuration immediately. Restore its required configuration/data and finish the card's syntax check. For a required but stopped service, run `sudo systemctl enable --now UNIT` after validation instead of its reload command. Remove a mask only if it is unauthorized. Confirm the required client operation before marking the task done; installing a package alone does not restore a missing site, database, zone or share.

<a id="d18"></a>

### D18 — SSH

- [ ] **🎯 DO THIS — SSH** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

For file-based keys, repair the actual key path's owner and permissions: a private user `.ssh` directory is normally `700`, `authorized_keys` and private keys `600`. Root-owned server private host keys must not be readable by other users; public `.pub` files are different. Preserve approved shared key providers.

**Check and apply:** run the reload only after the syntax check succeeds.

```bash
sudo /usr/sbin/sshd -t
sudo systemctl reload ssh
```

After a successful syntax check and reload, rerun `sshd -T -C ...`. Keep the existing session while opening a second connection from an authorized client: `ssh -p SSH_PORT USER@SERVER_IP`. Verify the required login method succeeds and the prohibited method fails; a running daemon alone does not establish that.

</details>

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm the service remains available after the configuration reload, check its logs for new errors, and refresh the Scoring Report. Do not mark this task complete based on a syntax check alone.

<a id="d19"></a>

### D19 — Websites and PHP

- [ ] **🎯 DO THIS — Websites and PHP** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Read the listed site's `DocumentRoot`, `Alias`, `ScriptAlias`, proxy rules, `<Directory>`/`<Location>` sections, and permitted `.htaccess` files. Inspect the actual site path with `namei -l /ACTUAL/SITE/PATH` and, if available, `getfacl -p /ACTUAL/SITE/PATH`.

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

`-T` tests and prints the combined configuration, including file names. Inspect every active `listen`, `server_name`, `root`/`alias`, `location`, `include`, `proxy_pass`, and `fastcgi_pass` that applies to the required site.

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

Run the FPM command only if FPM is installed. Inspect any custom filename set by `user_ini.filename`. `.user.ini` applies to CGI/FastCGI; Apache module PHP can use `.htaccess`. Check FPM pool directives and included INI files for overrides.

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

- [ ] **🎯 DO THIS — FTP / FTPS** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Read every referenced user list and applicable file in `user_config_dir`. The syntax is `option=value`, with no spaces around `=`.

| Finding | Specific repair |
|---|---|
| Anonymous access is prohibited | Set `anonymous_enable=NO`, `anon_upload_enable=NO`, `anon_mkdir_write_enable=NO` and `anon_other_write_enable=NO` when anonymous access is prohibited. |
| Local users must authenticate | Preserve `local_enable=YES` and the required PAM/authentication setup. |
| Required users need read-only access | Set effective `write_enable=NO` only if uploads, changes, and deletions are not required. |
| A permitted user bypasses policy | Correct that user's override. With `userlist_enable=YES`, `userlist_deny=NO` makes the list an allow list; `YES` makes it a deny list. |
| Required chroot has unwanted exceptions | With `chroot_local_user=YES`, entries in an enabled chroot list are **exempt** from chroot. Remove only unauthorized exceptions. Preserve writable subdirectories under a suitable chroot root. |
| Required passive FTP has no defined port range | Preserve the assigned range; if none is specified, configure a limited range such as `pasv_min_port=40000` and `pasv_max_port=40100`. Record it for D26. Preserve any required NAT/advertised-address setting. |
| TLS is required but optional for logins/data | Verify the assigned certificate/key; set `ssl_enable=YES`, `force_local_logins_ssl=YES`, and `force_local_data_ssl=YES`. |

**Apply/verify:** vsftpd has no general `-t` configuration-test option. Review the edit, then `sudo systemctl restart vsftpd` and `sudo journalctl -u vsftpd -n 30 --no-pager`. Test the required account with a real directory listing and file download, including passive data connections. If

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm the service remains available after the configuration reload, check its logs for new errors, and refresh the Scoring Report. Do not mark this task complete based on a syntax check alone.

that account must write, upload and delete a disposable test file in its required writable directory. For explicit FTPS, `curl --ssl-reqd --user FTP_USER ftp://FTP_HOST/REQUIRED_FILE` prompts for the password; supply the assigned CA with `--cacert` if needed. Verify prohibited anonymous/write access fails. Do not expose all ports to repair a passive-port mismatch.

</details>

<a id="d21"></a>

### D21 — Samba file shares

- [ ] **🎯 DO THIS — Samba file shares** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Read `include` files, each required share, `valid users`, `guest ok`/`public`, `read only`, `write list`, `admin users`, `force user`, and `force group`. A share's authentication and the filesystem's permissions both affect access.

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

- [ ] **🎯 DO THIS — Databases** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Preserve Debian's legitimate `unix_socket` root authentication. SQL grant changes apply directly. Enter `exit;` to return to the normal terminal before running service commands. For changed server options, review the included files and unit; MariaDB has no nginx-style universal configuration-only validation command. Run `sudo systemctl restart mariadb`, then inspect `systemctl status mariadb` and `sudo journalctl -u mariadb -n 30 --no-pager`. Reopen `sudo mariadb` to recheck variables/grants; run the required application database operation using its own account, not root.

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

Edit the reported files. Remove unauthorized broad `trust` rules; preserve required local `peer` authentication and narrow access for application accounts. `pg_hba.conf` uses the **first matching record**, with no fallback after authentication failure. Change to `scram-sha-256` only with compatible clients and a compatible password verifier. At the admin `psql` prompt, revoke an unauthorized role's elevated attribute individually, for example `ALTER ROLE USER_NAME NOSUPERUSER;`; do no

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm the service remains available after the configuration reload, check its logs for new errors, and refresh the Scoring Report. Do not mark this task complete based on a syntax check alone.

t remove required app roles blindly.

**Check/apply:** Requery both views for non-null `error` values; correct those before `SELECT pg_reload_conf();`. Its `true` result only confirms the reload signal was sent. Inspect the PostgreSQL log and the effective settings afterward. `listen_addresses` changes need a cluster restart, not just a reload; use the version/name reported by `pg_lsclusters` with `sudo pg_ctlcluster VERSION CLUSTER restart` when necessary.

**Client check:** `psql -h DB_HOST -p PORT -U APP_USER -d APP_DATABASE -c 'SELECT current_user, current_database();'`, then exercise the required application query. Verify unauthorized remote access fails. Keep the existing admin connection until a new authorized connection succeeds.

</details>

<a id="d23"></a>

### D23 — DNS

- [ ] **🎯 DO THIS — DNS** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

`-p -x` prints the expanded configuration while masking shared secrets. Inspect `view`/`zone` overrides, forwarders, `allow-query`, `allow-recursion`, `allow-query-cache`, `allow-transfer`, and `allow-update`/`update-policy`.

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

- [ ] **🎯 DO THIS — DHCP** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

Read included files and the intended interfaces, subnets, pools, reservations, routers, DNS servers, and lease times. Review unexpected `on commit`/`on release`/`on expiry` handlers and `execute` statements as executable configuration.

| Finding | Specific repair |
|---|---|
| Wrong served interface | Correct `INTERFACESv4` in `/etc/default/isc-dhcp-server` to the assigned interface; preserve required IPv6 service separately. |
| Pool crosses a subnet or overlaps static infrastructure | Correct that `range`; keep gateway, server, and fixed-address reservations outside dynamically allocated ranges. |
| Wrong gateway or DNS | Correct `option routers` and `option domain-name-servers` in the applicable subnet/pool; preserve intended DNS rather than substituting a public resolver. |
| Unauthorized reservation or command handler | Remove only that confirmed unwanted declaration/handler. Keep required reservations, failover, and DDNS. |

**Check/apply:** repeat `sudo dhcpd -

🟩 **VERIFY — Client test**

From an approved client, complete the real README-required transaction for this service (connect/authenticate, then read/write/query/resolve as required). Confirm the service remains available after the configuration reload, check its logs for new errors, and refresh the Scoring Report. Do not mark this task complete based on a syntax check alone.

4 -t -cf /etc/dhcp/dhcpd.conf`; after success run `sudo systemctl restart isc-dhcp-server` and inspect `sudo journalctl -u isc-dhcp-server -n 30 --no-pager`. Syntax success does not prove the selected interface/subnet is correct. Do not delete the lease database or start a competing DHCP server.

**Client check:** renew an authorized test client's lease through its existing network manager, then check its address, prefix, gateway, DNS, and connectivity. Confirm the server log shows an ACK for that client's MAC. On a Windows test client use `ipconfig /renew` followed by `ipconfig /all`; do not launch a second DHCP client on the server's management interface.


**If the installed server is Kea instead:** use its existing `/etc/kea/kea-dhcp4.conf` JSON. Correct `Dhcp4` interface, subnet, pool, reservation and option data; validate with `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`, then restart `kea-dhcp4-server` after success. Run the same real lease test. Do not translate ISC syntax into Kea or migrate servers during the round. [Kea manual](https://manpages.debian.org/bookworm/kea-dhcp4-server/kea-dhcp4.8.en.html).

</details>

<a id="d25"></a>

### D25 — Mail

- [ ] **🎯 DO THIS — Mail** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

`postconf -P` exposes `master.cf` service overrides; a secure `main.cf` value alone is insufficient. Inspect aliases, virtual maps, transport maps, and command delivery targets referenced by the effective configuration.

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

Inspect `!include` files, passdb/userdb definitions, service listeners, mailbox paths, and UID/GID mappings. Preserve required virtual users and the Postfix authentication socket. Do not use `doveconf -P` in shared output; it reveals secrets.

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
<a id="d40"></a>

## D40 — SSH trust files, forced commands and user startup hooks

- [ ] **🎯 DO THIS — SSH trust files, forced commands and user startup hooks** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo find /root /home -type f \\( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -name environment \\) -ls 2>/dev/null
sudo grep -RnsE '^(command=|from=|environment=|permitopen=|permitlisten=|no-pty|no-port-forwarding|no-agent-forwarding)' /root/.ssh /home/*/.ssh 2>/dev/null
~~~

Inspect every key and its options. An approved key may intentionally restrict a backup account; an unknown key, forced command, .ssh/rc, or SSH environment file can create hidden access or execute code at login. Remove only confirmed unauthorized entries; preserve authorized keys and their restrictions. Check owner and permissions on .ssh and authorized_keys.

🟩 **VERIFY — Done:** every accepted key maps to an approved identity and intended access; a new authorized login still works.

<a id="d41"></a>

## D41 — Legacy remote-login and inetd socket activation

- [ ] **🎯 DO THIS — Legacy remote-login and inetd socket activation** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo ss -lntup
systemctl list-sockets --all
systemctl list-unit-files | grep -Ei 'inetd|xinetd|telnet|rsh|rexec|rlogin'
dpkg-query -W openbsd-inetd xinetd telnetd rsh-server 2>/dev/null
sudo grep -RnsE 'telnet|rlogin|rsh|rexec|in\\.telnetd|in\\.rshd' /etc/inetd.conf /etc/inetd.d /etc/xinetd.conf /etc/xinetd.d 2>/dev/null
~~~

A listener can be launched by inetd/xinetd or a systemd socket even when its service is not listed as running. Disable/remove only a prohibited legacy service and its exact activation entry. Preserve required network services.

🟩 **VERIFY — Done:** no unauthorized legacy remote-login listener or activation path remains; required remote access still works.

<a id="d42"></a>

## D42 — NFS exports, root mapping and RPC exposure

- [ ] **🎯 DO THIS — NFS exports, root mapping and RPC exposure** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo exportfs -v
sudo cat /etc/exports
sudo find /etc/exports.d -maxdepth 1 -type f -print 2>/dev/null
sudo ss -lntup | grep -E ':(111|2049)\\b'
~~~

If NFS is required, restrict each export to the assigned client/network, avoid wildcard clients, retain root_squash unless the scenario explicitly requires otherwise, and avoid unsafe write access. Check included exports and rpcbind exposure. Do not disable NFS or rpcbind when a required share depends on it.

🟩 **VERIFY — Done:** only authorized clients can mount required exports; test a real mount/read/write according to the README and confirm unauthorized clients are denied.

<a id="d43"></a>

## D43 — CUPS and printer discovery exposure

- [ ] **🎯 DO THIS — CUPS and printer discovery exposure** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
systemctl status cups cups-browsed --no-pager
sudo grep -RnsE '^(Listen|Port|Browsing|BrowseRemoteProtocols|BrowseLocalProtocols|WebInterface|Allow|Deny|Order|DefaultAuthType)' /etc/cups 2>/dev/null
sudo ss -lntup | grep -E ':(631)\\b'
~~~

If printing is not required, disable only the unnecessary CUPS/cups-browsed services. If required, restrict remote administration and printer sharing to authorized clients; inspect CUPS access-control syntax for the installed version before editing. A local-only printer service is not the same as an Internet-facing one.

🟩 **VERIFY — Done:** required local/remote printing works, while unapproved remote administration and browsing are unavailable.

<a id="d44"></a>

## D44 — Avahi/mDNS, Bluetooth and discovery daemons

- [ ] **🎯 DO THIS — Avahi/mDNS, Bluetooth and discovery daemons** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'
sudo ss -lntup | grep -E ':(5353|1900)\\b'
dpkg-query -W avahi-daemon bluez modemmanager wsdd 2>/dev/null
~~~

Check whether .local name discovery, Bluetooth, modem support, or Windows network discovery is required. If not, disable the specific daemon; if required, scope it to the correct interfaces and preserve needed functionality. Multicast DNS on UDP 5353 and SSDP on UDP 1900 are discovery protocols, not proof of compromise by themselves.

🟩 **VERIFY — Done:** only required discovery services remain reachable on intended interfaces.

<a id="d45"></a>

## D45 — Container sockets and privileged container groups

- [ ] **🎯 DO THIS — Container sockets and privileged container groups** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
getent group docker lxd incus podman
sudo ss -lxnp | grep -Ei 'docker|containerd|podman|lxd|incus'
sudo find /run /var/run -type s \\( -name docker.sock -o -name podman.sock -o -name lxd.socket \\) -ls 2>/dev/null
~~~

Membership in docker, lxd or similar groups can effectively grant root-equivalent control. Compare every member with the README and required container workloads. Check socket owner/mode and remote API listeners. Remove only unauthorized membership or exposure; do not stop a required container runtime.

🟩 **VERIFY — Done:** privileged container access and API sockets are limited to approved operators; required containers still run.

<a id="d58"></a>

## D58 — systemd-resolved, split DNS and resolver symlink ownership

- [ ] **🎯 DO THIS — systemd-resolved, split DNS and resolver symlink ownership** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
readlink -f /etc/resolv.conf
resolvectl status 2>/dev/null
systemctl status systemd-resolved --no-pager
sudo grep -RnsE 'DNS=|Domains=|DNSSEC=|DNSOverTLS=|FallbackDNS=' /etc/systemd/resolved.conf /etc/systemd/resolved.conf.d /etc/systemd/network /etc/NetworkManager 2>/dev/null
~~~

Check the active resolver manager, per-link DNS domains and split-DNS routing. A correct /etc/resolv.conf can still be overridden by a per-interface manager or VPN. Remove unauthorized DNS servers/domains only; preserve the required internal resolver and search domains. Do not replace a managed symlink with a static file. Verify required internal and external names separately with resolvectl query or getent hosts.

🟩 **VERIFY — Done:** the expected DNS server answers the required names on the correct link; no unauthorized resolver or split-DNS override remains.

<a id="d68"></a>
### D68 — D-Bus policy, activation files and systemd service ownership

- [ ] **🎯 DO THIS — D-Bus policy, activation files and systemd service ownership** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find the exact files and expected baseline**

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
- A system D-Bus .service file should name one bus service and an absolute Exec path, or a SystemdService unit. The referenced executable/unit must exist and be trusted.
- Configuration files and parent directories must not be writable by unprivileged users. Typical package files are root-owned and mode 644; directories are root-owned and not group/other-writable. Check the package's actual expected mode before changing it.

🟨 **FIX — Exact repair**

1. If dpkg-query -S reports a package owner, do not delete the file. If dpkg -V PACKAGE reports a changed packaged file, restore it only after APT repositories are trusted: sudo apt-get install --reinstall PACKAGE.
2. If a file under /etc/dbus-1 is unowned, identify its author/purpose. Open it with sudo nano /exact/file. Remove only a confirmed broad grant such as `<allow send_destination="*">`, `<allow own="*">`, or a rule granting a normal user access to a privileged bus interface. Preserve service-specific allow rules required by installed packages.
3. If an unapproved local activation file is confirmed, preserve it outside the active search path: sudo install -d -m 700 /root/cp-quarantine; sudo mv /exact/local/file /root/cp-quarantine/. Do not move package files from /usr/share or /lib.
4. If the D-Bus activation file points to an unauthorized executable, check dpkg-query -S on that executable and its parent path. Quarantine only the confirmed planted executable and activation file.
5. If a systemd unit/drop-in is the unauthorized trigger, inspect systemctl cat UNIT and systemctl show UNIT -p FragmentPath,DropInPaths,ExecStart,User,EnvironmentFiles. Remove the confirmed bad ExecStart/Environment override from the exact local drop-in; then run sudo systemctl daemon-reload. Do not disable dbus.service, dbus.socket, polkit, udisks2 or NetworkManager as a blanket fix.
6. After changing D-Bus XML, reload the running bus configuration: sudo dbus-send --system --type=method_call --dest=org.freedesktop.DBus / org.freedesktop.DBus.ReloadConfig. Restart only the affected application service if its activation target changed.

🟩 **VERIFY — Prove the repair**

~~~bash
sudo grep -RnsE 'send_destination="\*"|own="\*"' /etc/dbus-1 /usr/share/dbus-1 2>/dev/null
busctl --system list
systemctl --failed
namei -l /exact/remaining/file
~~~

No unexplained wildcard grant or untrusted writable parent remains. Required desktop login, device mounting, network management and other installed D-Bus clients still work. Refresh the Scoring Report.

<a id="d69"></a>
### D69 — NTP/time synchronization configuration

- [ ] **🎯 DO THIS — NTP/time synchronization configuration** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find the active daemon and time source**

~~~bash
timedatectl status
timedatectl timesync-status 2>/dev/null
timedatectl show -p NTPSynchronized -p NTP -p Timezone
systemctl is-active systemd-timesyncd chrony chronyd ntp 2>/dev/null
grep -RnsE '^(NTP|FallbackNTP|pool|server|peer)' /etc/systemd/timesyncd.conf /etc/systemd/timesyncd.conf.d /etc/chrony /etc/ntp.conf 2>/dev/null
~~~

**Expected baseline:** System clock synchronized = yes; NTP enabled when network time is required; timezone matches the image/README. Use one active time-sync daemon, not several competing daemons. Configured servers must be README-approved/internal sources or a trusted distribution pool; no unknown IP/domain. Domain-joined systems should use the domain time hierarchy, not an unrelated public NTP source.

🟨 **FIX — Exact steps**

- If systemd-timesyncd is the selected daemon, open sudo nano /etc/systemd/timesyncd.conf. Set NTP=APPROVED_SERVER and remove only the unauthorized server from any drop-in. Then run sudo systemctl restart systemd-timesyncd.
- If chrony is selected, open sudo nano /etc/chrony/chrony.conf. Keep approved pool/server lines and remove only a confirmed unauthorized source. Then run sudo systemctl restart chrony.
- Do not enable chrony and timesyncd together. Do not change timezone arbitrarily; use the README/image timezone.

🟩 **VERIFY — Prove it**

~~~bash
timedatectl status
timedatectl show -p NTPSynchronized -p NTP -p Timezone
chronyc sources -v 2>/dev/null
~~~

The clock reports synchronized, the active daemon uses the approved source, and logs/certificates work. Refresh the Scoring Report.

<a id="d76"></a>
### D76 — NetworkManager autoconnect and stored secrets

- [ ] **🎯 DO THIS — NetworkManager autoconnect and stored secrets** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
nmcli -f NAME,UUID,TYPE,AUTOCONNECT,DEVICE connection show 2>/dev/null
nmcli connection show --active 2>/dev/null
~~~

🟨 **FIX**

Inspect NetworkManager profiles, autoconnect, DNS routes and secret flags without printing passwords. Remove unauthorized profiles; preserve active competition connectivity.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d77"></a>
### D77 — IPv6 firewall parity and exposed listeners

- [ ] **🎯 DO THIS — IPv6 firewall parity and exposed listeners** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo ufw status verbose
sudo nft list ruleset
ip -6 addr
ip -6 route
sudo ss -lntup
~~~

🟨 **FIX**

Inspect UFW/nftables IPv6 rules, addresses, routes and IPv6 listeners. Confirm IPv6 is filtered consistently; do not disable IPv6 as a shortcut.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

## 08 · Firewall, permissions and executable integrity

<a id="d26"></a>

### D26 — Enable the firewall without blocking required services

- [ ] **🎯 DO THIS — Enable the firewall without blocking required services** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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
| DNS | Allow the authorized client subnet to port 53, **UDP and TCP** |
| FTP | Allow its control port and the configured passive-data range from the FTP card |
| DHCP, mail, databases, legacy SMB | Match the actual required listeners, client networks and protocol; do not open an entire example port list |

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Delete an unauthorized broad rule with `sudo ufw delete RULE_NUMBER`. Rerun the numbered listing after each deletion; numbers change. Review both IPv4/IPv6 and any exceptions in `/etc/ufw/before*.rules` and `after*.rules`; `status` alone does not show all of them. Keep required IPv6 supported and filtered; do not disable it as a shortcut.

#### Existing native nftables branch

Edit the existing `/etc/nftables.conf` and its includes; preserve required NAT/forwarding and existing tables. In the actual input base chain, retain loopback, established/related traffic, required ICMP/ICMPv6 and explicit required service allowances **before** setting a default drop policy. Do not replace the entire ruleset with a generic desktop example.

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo nft list ruleset
```

Apply only after the syntax check passes and the file has been reviewed. An existing `flush ruleset` removes other tables too: ensure the file recreates every required table and does not erase another manager's runtime policy. A runtime-only rule is insufficient if it disappears at startup. If another manager such as firewalld owns the policy, change it through that manager instead of loading a separate ruleset.

🟩 **VERIFY — Done:** intended policy is active and persistent; required new client connections succeed; a prohibited new connection is blocked. Outbound scoring/DNS/updates still work. If access breaks, restore the particular rule/config from the retained console.



<a id="permissions"></a>

## File access and privilege

<a id="d27"></a>

### D27 — Repair sensitive-file ownership and permissions

- [ ] **🎯 DO THIS — Repair sensitive-file ownership and permissions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

<a id="d28"></a>

### D28 — Protect home folders and files executed by root

- [ ] **🎯 DO THIS — Protect home folders and files executed by root** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
sudo ls -ld /home/*
sudo find /etc /usr /opt /var/www \( -type f -o -type d \) -perm /0022 -ls 2>/dev/null
```

For a private human home, correct the directory owner/primary group and remove unapproved access; `750` is a common suitable mode. Preserve required shared/public-web directories and intentional group access. Do not recursively apply one owner or mode to every home file.

The search includes **group/other-writable files and directories**. Many group-writable application directories are legitimate; identify who receives that access. For a suspicious writable configuration, sudo-permitted script, cron payload or service executable, inspect its parent path too:

```bash
namei -l /actual/FILE
getfacl -p /actual/FILE /actual/PARENT_DIRECTORY
```

**Expected baseline:** /etc/passwd and /etc/group are root:root 644; /etc/shadow and /etc/gshadow are root:shadow 640 (600 is also restrictive); /etc/sudoers is root:root 440; /etc/sudoers.d is root:root 755; /root is root:root 700; /tmp and /var/tmp are root:root 1777 with sticky bit. Package-owned config and executable files under /usr are not writable by group/other. Group-writable app data directories can be legitimate; root-run scripts and their parent directories must not be writable by ordinary users.

Run namei -l /actual/file and getfacl -p /actual/file /actual/parent. If an ordinary user has write access to a root-executed file or can replace a parent directory, remove that exact ACL with sudo setfacl -x u:USER /actual/file, or correct owner/mode with sudo chown root:root /actual/file and sudo chmod 644 /actual/file (use 755 only for intended executable files/directories). Do not apply these modes recursively.

🟩 **VERIFY — Done:** every relevant writable-path finding is fixed or justified; required users/apps retain necessary access. A legitimate shared writable file is not automatically a vulnerability.

<a id="d29"></a>

### D29 — Remove planted SUID/SGID bits and capabilities

- [ ] **🎯 DO THIS — Remove planted SUID/SGID bits and capabilities** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
sudo find / -xdev -type f -perm /6000 -printf '%m %u:%g %p\n' 2>/dev/null
sudo find / -xdev -type f -exec getcap {} + 2>/dev/null
dpkg-statoverride --list
```

If `/home` or another relevant directory is a separate filesystem, repeat the search with that mount as its starting path. Preserve legitimate privileged programs such as `sudo`, `su` and `passwd`. Investigate unexpected privilege on a shell, interpreter, editor, file-copy tool or a program in a user-writable path.

Identify the owning package with `dpkg-query -S /actual/FILE`. For a **confirmed added** privilege:

```bash
sudo chmod u-s,g-s /actual/FILE
sudo setcap -r /actual/FILE
```

Use only the applicable command; do not remove a legitimate capability needed by a required service. If an unauthorized `dpkg-statoverride` would restore the bad permission, remove that exact override with `sudo dpkg-statoverride --remove /actual/FILE`, then repair its mode/owner. Removing an override alone does not change current permissions.

🟩 **VERIFY — Done:** the identified privilege is gone in `stat`/`getcap`, its restoration override is resolved, and the required program still works.

<a id="persistence"></a>

## Persistence — resolve the remaining launch paths once

<a id="d46"></a>

## D46 — Sudo environment, plugins and command aliases

- [ ] **🎯 DO THIS — Sudo environment, plugins and command aliases** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo grep -RnsE '^(Defaults|Plugin|Path|SetEnv|env_keep|secure_path|exempt_group|rootpw|targetpw|runaspw)' /etc/sudoers /etc/sudoers.d /etc/sudo.conf 2>/dev/null
sudo find /etc/sudoers.d -maxdepth 1 -type f -printf '%m %u:%g %p\\n'
sudo visudo -c
~~~

**Expected baseline:** /etc/sudoers and files in /etc/sudoers.d are root:root and mode 440; /etc/sudoers.d itself is root:root 755. The sudoers file should include the packaged @includedir /etc/sudoers.d and use the packaged sudoers.so plugin unless a documented local plugin is required. Defaults secure_path should contain trusted root-owned directories (normally /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin). Avoid SETENV, NOPASSWD and broad env_keep for ordinary users unless explicitly required.

Open the exact file reported by grep using sudo visudo -f /etc/sudoers.d/FILE. Remove the specific unauthorized Defaults !authenticate, NOPASSWD, SETENV or unsafe env_keep entry. Do not edit with nano directly. Check every included file's owner/mode and parent with namei -l; repair only the untrusted object. Keep visudo -c clean.

🟩 **VERIFY — Done:** included policy files are root-controlled, syntax passes, and effective privileges/environment match the approved policy.

<a id="d47"></a>

## D47 — System-wide command PATH and environment injection

- [ ] **🎯 DO THIS — System-wide command PATH and environment injection** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo grep -RnsE '(^|:)(\\.|/tmp|/var/tmp|/dev/shm)|LD_PRELOAD|LD_LIBRARY_PATH|BASH_ENV|ENV=' /etc/environment /etc/profile /etc/profile.d /etc/bash.bashrc /etc/security /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo find /usr/local/bin /usr/local/sbin /opt -type f -perm /0022 -ls 2>/dev/null
~~~

Inspect system-wide and sudo-specific environment sources, not just a user's .bashrc. A PATH entry writable by an unprivileged user can replace a command executed by a privileged script. Remove a confirmed untrusted path/export or repair the exact owner/mode. Preserve legitimate /usr/local administration tools.

🟩 **VERIFY — Done:** privileged command paths resolve only through trusted directories; a fresh login and sudo command behave normally.

<a id="d48"></a>

## D48 — Dynamic-loader configuration and library search paths

- [ ] **🎯 DO THIS — Dynamic-loader configuration and library search paths** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d 2>/dev/null
sudo find /etc/ld.so.conf.d /usr/local/lib /usr/local/lib64 -type f -perm /0022 -ls 2>/dev/null
sudo cat /etc/ld.so.preload 2>/dev/null
ldconfig -p | head -30
~~~

**Expected baseline:** /etc/ld.so.preload is normally absent or empty unless a documented security/monitoring product uses it. /etc/ld.so.conf and /etc/ld.so.conf.d entries should point to trusted root-owned library directories; no ordinary user should be able to write the directory or replace a library loaded by a privileged program. Run dpkg-query -S /library, namei -l /library and stat -c '%a %U:%G %n' /library.

If /etc/ld.so.preload contains an unknown library, identify its package/hash first; remove only the confirmed injected line with sudo nano /etc/ld.so.preload. If a local ld.so.conf.d file adds an untrusted path, move that exact local file to /root/cp-quarantine. Do not delete vendor libraries. After a confirmed legitimate path change run sudo ldconfig and test sudo, login and required services.

🟩 **VERIFY — Done:** no untrusted library path/preload remains in privileged execution; required applications still launch.

<a id="d54"></a>

## D54 — Filesystem mount options and fstab overrides

- [ ] **🎯 DO THIS — Filesystem mount options and fstab overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo grep -vE '^[[:space:]]*(#|$)' /etc/fstab
~~~

Check whether temporary or user-writable filesystems have the required nodev, nosuid, and (where compatible) noexec options. Do not add these to /, /usr, application upload paths, or service directories without testing dependencies. A separate /tmp, /var/tmp, /dev/shm or /home mount may be scored differently from a bind mount. Preserve required mount order and boot availability.

🟩 **VERIFY — Done:** suspicious writable mounts are constrained appropriately; findmnt --verify is clean and required apps can still execute/access their data.

<a id="d59"></a>

## D59 — Temporary directories, sticky bits and executable payloads

- [ ] **🎯 DO THIS — Temporary directories, sticky bits and executable payloads** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm
sudo find /tmp /var/tmp /dev/shm -xdev -type f \\( -perm /111 -o -name '*.service' -o -name '*.sh' -o -name '*.so' \\) -printf '%m %u:%g %p\\n' 2>/dev/null
sudo find /tmp /var/tmp /dev/shm -xdev -type d -perm -0002 -printf '%m %u:%g %p\\n' 2>/dev/null
~~~

The shared temporary directories normally need the sticky bit (often mode 1777). Investigate unexpected executable scripts/libraries, hashes, timestamps, process references and launch triggers before removal. Do not delete everything in /tmp or /dev/shm; active services use them. Check noexec only when the mount and workload support it.

🟩 **VERIFY — Done:** temp directories have correct shared-directory semantics; confirmed payloads and persistence triggers are handled; required applications remain functional.


## Finish — unresolved items only

<a id="d60"></a>
### D60 — sudo logging and timestamp policy

- [ ] **🎯 DO THIS — sudo logging and timestamp policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'log_input|log_output|timestamp_timeout|!logfile|!syslog' /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo visudo -c
~~~

🟨 **FIX**

Inspect sudo Defaults and journal/auth logs. Remove only unauthorized logging/timestamp/environment overrides. Verify a test sudo event is logged.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d72"></a>
### D72 — alternatives and command resolution integrity

- [ ] **🎯 DO THIS — alternatives and command resolution integrity** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
update-alternatives --get-selections | head -80
builtin type -a sudo apt passwd ls
~~~

🟨 **FIX**

Inspect update-alternatives selections, critical command paths and symlink targets. Investigate unexpected alternatives or user-writable target directories.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d78"></a>
### D78 — package ownership of startup/executable files

- [ ] **🎯 DO THIS — package ownership of startup/executable files** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
dpkg -S /path/to/suspicious-file 2>/dev/null
stat /path/to/suspicious-file
sha256sum /path/to/suspicious-file
~~~

🟨 **FIX**

For suspicious files, check dpkg -S, stat, sha256sum and parent permissions. Reinstall a confirmed modified packaged file only after repository trust is fixed.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

## 09 · Persistence, logging and boot security

<a id="d30"></a>

### D30 — Remove unauthorized cron and at jobs

- [ ] **🎯 DO THIS — Remove unauthorized cron and at jobs** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

<a id="d31"></a>

### D31 — Remove malicious systemd units, drop-ins and user timers

- [ ] **🎯 DO THIS — Remove malicious systemd units, drop-ins and user timers** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

A real service can load an unauthorized drop-in or environment file. Remove only the malicious entry/file after preserving it. Disable the exact unwanted timer/socket/path unit and stop its already-running service:

```bash
sudo systemctl disable --now TRIGGER_UNIT
sudo systemctl stop SERVICE_UNIT
sudo systemctl daemon-reload
```

Inspect `/etc/systemd/user`, `/home/USER/.config/systemd/user` and `/root/.config/systemd/user` too. **Inside the affected user's session**, use `systemctl --user list-unit-files`, `systemctl --user list-timers --all` and `systemctl --user cat UNIT`; use that manager's `disable --now` and `daemon-reload` for a bad user unit. Root's user manager does not represent everybody's user services.

Use `sudo loginctl disable-linger USER` only when that user must not retain background user services after logout.

🟩 **VERIFY — Done:** the unwanted trigger and running payload are stopped, the effective unit no longer includes the injected command, and it does not return. Required units/drop-ins remain intact.

<a id="d32"></a>

### D32 — Remove shell and desktop startup backdoors

- [ ] **🎯 DO THIS — Remove shell and desktop startup backdoors** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
sudo ls -la /etc/profile.d /etc/xdg/autostart
sudo find /home /root -type f \( -name '.bashrc' -o -name '.profile' -o -name '.bash_profile' -o -name '.pam_environment' -o -path '*/.config/autostart/*.desktop' \) -print 2>/dev/null
```

Read unexplained entries in those files plus `/etc/profile`, `/etc/bash.bashrc`, `/etc/environment` and an existing `/etc/rc.local`. Check `.desktop` `Exec=` commands, suspicious aliases/functions and the exact files they launch.

Remove the confirmed injected line or unauthorized startup entry. Remove `.` or an untrusted writable directory from **root's** command search path. A normal user's owned `~/.local/bin` is not automatically malicious. Do not execute a suspicious program to identify it.

🟩 **VERIFY — Done:** a new terminal/session no longer loads the injected command, and `type -a` resolves affected commands to their intended programs. Preserve required desktop/application startup entries.

<a id="d33"></a>

### D33 — Repair name-resolution redirects

- [ ] **🎯 DO THIS — Repair name-resolution redirects** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
cat /etc/hosts
ls -l /etc/resolv.conf
cat /etc/resolv.conf
getent hosts REQUIRED_HOST
```

Remove unauthorized redirects from `/etc/hosts`, preserving loopback, the real hostname and required internal records. If DNS is wrong, use the active manager:

| Manager | Where to repair the assigned DNS addresses |
|---|---|
| NetworkManager desktop | Settings → Network → active connection's gear → IPv4/IPv6 → DNS. Preserve automatic DNS when DHCP is supposed to supply it; otherwise enter the README's servers and apply. |
| systemd-networkd | `networkctl status INTERFACE` identifies the matching `.network` file. Correct its `[Network]` `DNS=` setting or the intended DHCP DNS source, then use `sudo networkctl reload` and `sudo networkctl reconfigure INTERFACE`. |
| Static resolver file | Only when `/etc/resolv.conf` is genuinely unmanaged: correct its `nameserver` lines to the assigned DNS servers. |

Keep console access during a connection reconfiguration. Do not overwrite a managed `resolv.conf` symlink or replace required internal DNS with a public resolver.

🟩 **VERIFY — Done:** the required hostname resolves to its intended address, internal services still work, and the legitimate package/scoring endpoints are reachable.

<a id="d34"></a>

### D34 — Repair tampered binaries, diversions and preload hooks

- [ ] **🎯 DO THIS — Repair tampered binaries, diversions and preload hooks** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

<a id="stage-5"></a>
<a id="protection"></a>

## Logging and system protection

<a id="d35"></a>

### D35 — Restore logging and audit collection

- [ ] **🎯 DO THIS — Restore logging and audit collection** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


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

If `rsyslog` is installed/required, validate with `sudo rsyslogd -N1`, then enable/start `rsyslog` after fixing errors. If `auditd` is installed/required, enable/start it, inspect `sudo auditctl -s` and its persistent rules, and repair a confirmed disabling rule. For a reviewed `rules.d` setup, load changes with `sudo augenrules --load`, then verify `sudo auditctl -s`, `sudo auditctl -l` and a relevant fresh event. Install a missing required collector by its exact package name. Do not erase audit rules. With immutable auditing (`enabled=2`), a live rules change is blocked; queue its activation for the final reboot instead.

🟩 **VERIFY — Done:** a fresh expected event is actually recorded, and required log/audit services collect events. No missing-log assumption is based solely on one filename.

<a id="d36"></a>

### D36 — Restore AppArmor protection

- [ ] **🎯 DO THIS — Restore AppArmor protection** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


```bash
sudo aa-status
cat /sys/module/apparmor/parameters/enabled
sudo grep -Rns 'apparmor=0' /etc/default/grub /etc/default/grub.d 2>/dev/null
```

If the installed protection was disabled, use `sudo systemctl enable --now apparmor`. Install `apparmor`/`apparmor-utils` if the protection or its administration tools are missing and the image permits them. For an existing required profile incorrectly placed in complain mode, enforce **that profile** with `sudo aa-enforce /etc/apparmor.d/PROFILE`. Resolve a required application's legitimate access before enforcing a broken custom profile.

Check `/etc/apparmor.d/disable/` for an unexpectedly disabled required profile. Remove only its confirmed disable symlink, then enforce that profile. If a required daemon started **unconfined**, loading the profile does not retroactively confine it: restart that affected service after its configuration check, retest its function, and inspect `sudo cat /proc/PID/attr/current` for the actual process.

If boot configuration explicitly disables AppArmor, remove the disabling argument from its actual source and run `sudo update-grub`; a reboot may be needed to activate the change. Put that on the single end-of-work reboot decision, not an immediate restart.

🟩 **VERIFY — Done:** AppArmor is enabled and intended profiles enforce; `sudo journalctl -k -g 'apparmor="DENIED"'` shows no new unexplained denial breaking required functions. Do not run a blanket enforce command over every untested profile.

<a id="d37"></a>

### D37 — Fix insecure kernel and network settings

- [ ] **🎯 DO THIS — Fix insecure kernel and network settings** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Inspect existing assignments in `/etc/sysctl.conf` and `/etc/sysctl.d` before editing. Correct an insecure assignment at its source; use a single `/etc/sysctl.d/99-cp.conf` for missing settings. Remove conflicting local overrides rather than adding the same key repeatedly.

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

After reviewing the loaded files:

```bash
sudo sysctl --system
sysctl kernel.randomize_va_space fs.suid_dumpable net.ipv4.tcp_syncookies net.ipv4.ip_forward
```

🟩 **VERIFY — Done:** each changed key's live value—including the actual interface keys—matches its intended policy and required traffic still works. Check any reported unknown key instead of assuming it applied; later files or `/etc/sysctl.conf` can override a drop-in.

<a id="d38"></a>

### D38 — Apply a required core-dump restriction to the actual mechanism

- [ ] **🎯 DO THIS — Apply a required core-dump restriction to the actual mechanism** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Use this when the image policy requires core dumps disabled. `fs.suid_dumpable=0` from D37 does not disable every ordinary process's core dump.

For PAM login sessions using `pam_limits`, create `/etc/security/limits.d/99-cp-core.conf`:

```text
* hard core 0
root hard core 0
```

Remove a conflicting unauthorized per-user core limit. From a **fresh ordinary login**, `ulimit -Hc` should print `0`. Do not use a root `sudo -u USER` result as proof of that user's login policy.

If `systemd-coredump` handles crashes, create `/etc/systemd/coredump.conf.d/99-cp.conf` with:

```text
[Coredump]
Storage=none
ProcessSizeMax=0
```

Create the containing directory first. Inspect `systemd-analyze cat-config systemd/coredump.conf` for overrides. A service-specific policy may also require `LimitCORE=0` in that service's unit; use its actual unit and test the required service after any restart. Do not alter `kernel.core_pattern` blindly when another handler is installed.

🟩 **VERIFY — Done:** the configured mechanism enforces the required restriction; existing evidence was preserved and required processes still work. Otherwise mark this policy-specific task N/A.

<a id="stage-6"></a>
<a id="finish"></a>

<a id="d49"></a>

## D49 — Logrotate scripts and permissions

- [ ] **🎯 DO THIS — Logrotate scripts and permissions** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo grep -RnsE '^[[:space:]]*(include|prerotate|postrotate|firstaction|lastaction|su |create|compress|rotate)' /etc/logrotate.conf /etc/logrotate.d 2>/dev/null
sudo find /etc/logrotate.conf /etc/logrotate.d -type f -perm /0022 -ls 2>/dev/null
sudo logrotate --debug /etc/logrotate.conf
~~~

Review every prerotate, postrotate, firstaction and lastaction command: log rotation can execute scripts as root. Remove confirmed injected commands and repair writable config/script paths. --debug does not rotate logs. Preserve legitimate service rotation and ownership.

🟩 **VERIFY — Done:** root-executed rotation hooks are expected and protected; debug validation reports no syntax errors.

<a id="d50"></a>

## D50 — systemd generators, tmpfiles and sysusers overrides

- [ ] **🎯 DO THIS — systemd generators, tmpfiles and sysusers overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
systemd-delta
sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /usr/local/lib/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null
sudo grep -RnsE '(/tmp/|/dev/shm/|curl|wget|bash -c|sh -c|ExecStart=)' /etc/tmpfiles.d /etc/sysusers.d /etc/systemd/system-generators /usr/local/lib/systemd/system-generators 2>/dev/null
~~~

**Expected baseline:** packaged generators belong under /usr/lib/systemd/system-generators (or /lib/systemd/system-generators); local administrator generators belong under /etc/systemd/system-generators. Packaged tmpfiles rules live under /usr/lib/tmpfiles.d or /lib/tmpfiles.d; local overrides belong under /etc/tmpfiles.d. Sysusers rules follow the same /usr/lib versus /etc split. Package-owned files must be owned by root and not writable by ordinary users. Local rules should have a clear administrator purpose.

For each unexplained file run dpkg-query -S /path, stat -c '%a %U:%G %n' /path, namei -l /path and systemd-analyze cat-config tmpfiles.d/NAME.conf (or sysusers.d/NAME.conf). Look for a rule creating an unexpected privileged user, granting a directory mode 0777, creating a root-owned executable in /tmp or launching a shell/curl/wget command. Move a confirmed malicious local rule from /etc to /root/cp-quarantine; never remove package files in /usr/lib. Verify effective config with systemd-analyze cat-config and inspect resulting account/path. Do not run systemd-tmpfiles --remove.

🟩 **VERIFY — Done:** no unauthorized boot-time generator or file/account creation rule remains; required runtime directories and service users still exist.

<a id="d51"></a>

## D51 — Initramfs hooks and legacy boot scripts

- [ ] **🎯 DO THIS — Initramfs hooks and legacy boot scripts** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
sudo find /etc/initramfs-tools/hooks /etc/initramfs-tools/scripts /etc/rc*.d /etc/init.d -type f -ls 2>/dev/null
sudo grep -RnsE '(curl|wget|nc |bash -c|sh -c|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null
~~~

**Expected baseline:** package-owned initramfs hooks under /usr/share/initramfs-tools and /usr/lib should be package-owned, root-controlled and correspond to installed packages. Local hooks under /etc/initramfs-tools/hooks or scripts must have a documented purpose. SysV scripts in /etc/init.d should be package-owned or documented local administration; active links under /etc/rc*.d should point to a real required script.

For each suspicious file run dpkg-query -S /path, stat -c '%a %U:%G %n' /path, namei -l /path and inspect the complete script. Search for shell downloads, reverse-shell commands, writes to /etc/cron* or /etc/systemd, and unexpected account creation. Quarantine only a confirmed unauthorized local hook/script. If you changed a legitimate hook, run sudo update-initramfs -u after checking the output; do not rebuild just to remove an unproven file.

🟩 **VERIFY — Done:** no unapproved early-boot script remains; required boot/storage/network setup still succeeds.

<a id="d52"></a>

## D52 — GRUB boot arguments and recovery-console exposure

- [ ] **🎯 DO THIS — GRUB boot arguments and recovery-console exposure** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
cat /proc/cmdline
sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_TIMEOUT|GRUB_DISABLE_RECOVERY|GRUB_RECORDFAIL' /etc/default/grub /etc/default/grub.d 2>/dev/null
sudo grep -RnsE '^[[:space:]]*(set superusers|password_pbkdf2|linux|initrd)' /boot/grub/grub.cfg 2>/dev/null
~~~

Investigate unauthorized init=/bin/sh, init=/bin/bash, single, rd.break, debug or altered recovery entries. Confirm whether console/VM access is physically restricted. Do not blindly add a GRUB password or disable recovery: a bootloader password can lock out authorized recovery, and a GRUB password alone does not encrypt the disk. If correcting a confirmed boot argument, edit its source in /etc/default/grub or drop-in, then run sudo update-grub and schedule a controlled reboot.

🟩 **VERIFY — Done:** boot parameters and recovery entries are intentional; authorized recovery remains possible.

<a id="d53"></a>

## D53 — Kernel module loading and modprobe overrides

- [ ] **🎯 DO THIS — Kernel module loading and modprobe overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


~~~bash
lsmod
sudo grep -RnsE '^[[:space:]]*(install|blacklist|options|remove)' /etc/modprobe.d /usr/lib/modprobe.d /lib/modprobe.d 2>/dev/null
sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null
~~~

Look for an unexpected install MODULE /bin/false, shell command in an install/remove directive, or module loaded from an untrusted path. Compare with required hardware, network, storage and virtualization. Do not blacklist USB, network, filesystem or virtualization modules generically. Remove only confirmed malicious overrides; rebuild initramfs if the changed module rule is embedded there.

🟩 **VERIFY — Done:** module policy is understood, required drivers load, and no untrusted module command executes.

<a id="d62"></a>
### D62 — cron allow/deny controls

- [ ] **🎯 DO THIS — cron allow/deny controls** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo ls -la /etc/cron.allow /etc/cron.deny /etc/cron.d 2>/dev/null
sudo crontab -l
~~~

🟨 **FIX**

Inspect /etc/cron.allow, /etc/cron.deny, every user crontab and cron file permissions. Remove unauthorized jobs; preserve required maintenance.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d63"></a>
### D63 — at job access controls

- [ ] **🎯 DO THIS — at job access controls** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo ls -la /etc/at.allow /etc/at.deny 2>/dev/null
sudo atq
~~~

🟨 **FIX**

Inspect /etc/at.allow, /etc/at.deny and atq. Remove unauthorized queued jobs and verify approved scheduling remains possible.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d71"></a>
### D71 — APT/dpkg maintainer scripts and package hooks

- [ ] **🎯 DO THIS — APT/dpkg maintainer scripts and package hooks** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Pre-Invoke|Post-Invoke|DPkg::|APT::' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
dpkg-divert --list
~~~

🟨 **FIX**

Inspect APT hooks and locally added dpkg triggers. Correlate with package ownership and logs; do not edit vendor maintainer scripts without evidence.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d73"></a>
### D73 — kernel Secure Boot and module-signing state

- [ ] **🎯 DO THIS — kernel Secure Boot and module-signing state** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
mokutil --sb-state 2>/dev/null
cat /sys/kernel/security/lockdown 2>/dev/null
journalctl -k -b | grep -i 'module verification' | tail -20
~~~

🟨 **FIX**

Inspect Secure Boot state, kernel logs and module signature enforcement. Record VM/firmware capability; do not toggle Secure Boot or remove drivers during the round.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d74"></a>
### D74 — auditd rules and watch coverage

- [ ] **🎯 DO THIS — auditd rules and watch coverage** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo auditctl -s 2>/dev/null
sudo auditctl -l 2>/dev/null
sudo ls -la /etc/audit/rules.d 2>/dev/null
~~~

🟨 **FIX**

Inspect auditctl status/rules and /etc/audit/rules.d. Restore only required rules, validate with augenrules --check, load and verify a test event.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d75"></a>
### D75 — remote log forwarding and journal retention

- [ ] **🎯 DO THIS — remote log forwarding and journal retention** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Storage=|ForwardToSyslog|omfwd|@@|@' /etc/systemd/journald.conf* /etc/rsyslog.conf /etc/rsyslog.d 2>/dev/null
~~~

🟨 **FIX**

Inspect journald storage/forwarding and rsyslog destinations. Remove unauthorized forwarding destinations but preserve required central logging; verify fresh events remain.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

<a id="d79"></a>
### D79 — final fresh-session and reboot persistence test

- [ ] **🎯 DO THIS — final fresh-session and reboot persistence test** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


🟦 **CHECK**

~~~bash
systemctl --failed
sudo ss -lntup
getent hosts deb.debian.org 2>/dev/null
sudo -v
~~~

🟨 **FIX**

Open a fresh admin session; test sudo, DNS, required client transactions, systemctl --failed, listeners and score. Reboot only if required and permitted.

🟩 **VERIFY**

Refresh the Scoring Report and record the point change.

## 10 · Core-pass and final verification

<a id="d39"></a>

## D39 — Close the core pass and isolate remaining findings

- [ ] **🎯 DO THIS — Close the core pass and isolate remaining findings** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Refresh the scoring report and list only findings unresolved after D01–D38. Record the last change associated with each regression. Do not repeat completed checks or make speculative changes to a setting that already passes.

🟩 **VERIFY — Done:** core tasks D01–D38 are verified or have a specific unresolved note; the current score and timestamp are recorded. Continue to D40 only after required services still work.

# Debian 12 — 21 niche checks (D40–D59)

Use this after D39 in the main Debian guide. These are targeted, low-frequency checks—not a mandate to disable every feature. Compare with the image README, installed roles, package ownership and actual clients. Preserve forensic evidence. After each applicable task: fix only a confirmed issue, verify the behavior, refresh the score, and move on.

Research basis: public CyberPatriot practice-image fixtures explicitly plant examples such as a fake sudo alias, unauthorized UID-0 account, SUID find, PAM bypass, cron payload, ld.so.preload, SSH overrides, dconf/LightDM overrides, Firefox safe-browsing downgrades, weak sysctl values and package holds. Historical high-scoring competitor guidance emphasizes treating the image as incident response, not blind hardening. The tasks below expand beyond those known fixtures into Debian service and boot persistence surfaces.

<a id="d80"></a>
### D80 — Final unresolved-only pass

- [ ] **🎯 DO THIS — Final unresolved-only pass** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Refresh the report and confirm timestamp, score and penalties. Work only unresolved items. Test fresh authorized login, sudo, required client transactions, DNS/network, systemctl --failed and listeners. Reboot only if necessary, permitted and enough time remains; retest affected services and scoring after reboot. Keep credentials and evidence private.

🟩 **VERIFY — Done:** no unexplained penalty or required-service failure remains. A score below 100 is a reason to investigate, not to apply random changes.
<a id="sources"></a>

<a id="field-cards"></a>
## 🧰 Hands-on field cards — exact baselines and repairs

Use these cards when the numbered checks identify a finding. Do not repeat a repair already completed.

### FC1 — Sensitive permissions and writable parent directories

- [ ] **🎯 DO THIS — Compare the critical paths with the expected values.**

🟦 **CHECK**
~~~bash
sudo stat -c '%a %U:%G %n' /etc/passwd /etc/group /etc/shadow /etc/gshadow /etc/sudoers /etc/sudoers.d /root /tmp /var/tmp /dev/shm
sudo getfacl -p /etc/shadow /etc/gshadow /etc/sudoers
~~~

| Path | Expected owner:group | Mode |
|---|---|---:|
| /etc/passwd, /etc/group | root:root | 644 |
| /etc/shadow, /etc/gshadow | root:shadow | 640 (600 also safe) |
| /etc/sudoers | root:root | 440 |
| /etc/sudoers.d | root:root | 755 |
| /root | root:root | 700 |
| /tmp, /var/tmp, /dev/shm | root:root | 1777 |

For every other suspicious file, run namei -l /PATH, getfacl -p /PATH and dpkg-query -S /PATH. A root-run script and every parent directory must not be writable by ordinary users. Group-writable application data may be legitimate.

🟨 **FIX**

Run only the command for the path whose mode/owner is actually wrong:
~~~bash
sudo chown root:root /etc/passwd /etc/group && sudo chmod 644 /etc/passwd /etc/group
sudo chown root:shadow /etc/shadow /etc/gshadow && sudo chmod 640 /etc/shadow /etc/gshadow
sudo chown root:root /etc/sudoers && sudo chmod 440 /etc/sudoers
sudo chown root:root /etc/sudoers.d && sudo chmod 755 /etc/sudoers.d
sudo chown root:root /root && sudo chmod 700 /root
sudo chown root:root /tmp /var/tmp /dev/shm && sudo chmod 1777 /tmp /var/tmp /dev/shm
~~~
For one unauthorized named ACL: sudo setfacl -x u:BADUSER /PATH. For a root-owned file with an unauthorized write bit: sudo chmod o-w /PATH or sudo chmod g-w /PATH. Never use chmod -R on system directories.

🟩 **VERIFY**

Repeat stat/getfacl/namei; run sudo visudo -c; test login, sudo and the affected service.

**↩️ UNDO:** restore the exact saved owner, mode and ACL if a legitimate service loses access.

### FC2 — Firewall: choose the active manager and secure the default

- [ ] **🎯 DO THIS — Identify the firewall manager before changing rules.**

🟦 **CHECK**
~~~bash
systemctl is-active nftables ufw firewalld 2>/dev/null
sudo nft list ruleset
sudo ufw status verbose
sudo iptables -S
sudo ss -lntup
~~~

**Expected baseline:** one intended firewall manager controls filtering. A normal desktop denies unsolicited inbound traffic and allows outbound traffic. A server permits only README-required ports from required client networks. Preserve loopback and established/related traffic. Do not enable UFW on top of a custom nftables ruleset or flush active rules.

⭐ **EASIEST WAY — Mint GUI:** Menu → Administration → Firewall Configuration (GUFW) → Unlock → Status ON → Incoming: Deny → Outgoing: Allow. Keep only README-required services in Rules.

🟨 **FIX — UFW terminal alternative**

Use only if UFW is already the selected manager. Add required management access before enabling:
~~~bash
sudo ufw allow from APPROVED_SUBNET to any port 22 proto tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status numbered
~~~
Run the SSH rule only when SSH is required. Add exact rules for other required services.

If nftables is active, edit the existing /etc/nftables.conf. Keep loopback and established/related traffic; set input policy drop; allow only required ports from approved sources; allow outbound unless README says otherwise. Validate first with sudo nft -c -f /etc/nftables.conf, then apply with sudo nft -f /etc/nftables.conf. Do not start a second manager.

🟩 **VERIFY**

Run sudo ufw status verbose or sudo nft list ruleset. Test every required service from an approved client and confirm unrelated inbound ports are blocked. Confirm DNS and package updates still work.

**↩️ UNDO:** use the VM console and restore the saved firewall config if a required connection fails.

### FC3 — systemd units, timers, sockets and lingering

- [ ] **🎯 DO THIS — Check every enabled activation path and its executable.**

🟦 **CHECK**
~~~bash
systemd-delta
systemctl list-unit-files --state=enabled
systemctl list-timers --all
systemctl list-sockets --all
loginctl list-users
sudo ls -la /var/lib/systemd/linger
~~~

For an unknown unit:
~~~bash
systemctl cat UNIT
systemctl show UNIT -p FragmentPath,DropInPaths,ExecStart,ExecStartPre,User,EnvironmentFiles
dpkg-query -S /PATH/TO/UNIT /PATH/TO/EXECUTABLE 2>/dev/null
namei -l /PATH/TO/EXECUTABLE
~~~

**Expected baseline:** vendor units are package-owned under /lib/systemd/system or /usr/lib/systemd/system. Local units/drop-ins under /etc/systemd/system need a documented purpose. A root service must not execute a user-writable script or read a user-writable EnvironmentFile. User units under ~/.config/systemd/user are normal for desktop apps. Lingering is needed only for accounts whose user services must survive logout.

Red flags: root ExecStart launches a shell/download from /tmp or /home; executable or parent is user-writable; unexplained local drop-in replaces vendor ExecStart; ordinary account has lingering without a required user service.

🟨 **FIX**

1. Save the unit text and hash the executable.
2. Move only a confirmed malicious local drop-in to /root/cp-quarantine; run sudo systemctl daemon-reload.
3. If the whole local unit is planted, move it out of /etc/systemd/system; run daemon-reload and sudo systemctl disable --now UNIT.
4. For unauthorized lingering: sudo loginctl disable-linger USER.
5. Never disable dbus, polkit, NetworkManager, systemd-logind, cron or package timers as blanket hardening.

🟩 **VERIFY**

Run systemctl cat UNIT, systemctl status UNIT, systemctl --failed and systemctl list-timers --all. Confirm required desktop, network, update and README services still work.

**↩️ UNDO:** restore the saved unit/drop-in, run daemon-reload and re-enable only the previously enabled legitimate unit.

### FC4 — Package integrity, APT hooks and diversions

- [ ] **🎯 DO THIS — Verify package ownership and repository trust before repair.**

🟦 **CHECK**
~~~bash
dpkg --audit
dpkg -V
dpkg-divert --list
apt-cache policy PACKAGE
dpkg-query -S /EXACT/FILE 2>/dev/null
stat /EXACT/FILE
sha256sum /EXACT/FILE
sudo grep -RnsE 'Pre-Invoke|Post-Invoke|DPkg::|APT::' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
~~~

**Expected baseline:** package files match dpkg metadata; repositories are signed and belong to the installed Mint/Ubuntu base or Debian 12 Bookworm/security. No unexplained APT hook or local package diversion. dpkg -V prints detected differences; no output means no differences detected by available package metadata, not proof that every file is safe. Locally created files under /etc, /usr/local and /opt may be legitimate.

🟨 **FIX**

1. Identify the owner with dpkg-query -S /EXACT/FILE.
2. Confirm apt-cache policy PACKAGE points to the intended trusted signed repository. Never bypass signature errors or install an unknown .deb.
3. Preserve the changed file, then reinstall only its owning package: sudo apt-get install --reinstall PACKAGE.
4. If dpkg-divert lists the file, inspect the diversion before reinstalling; it may be a legitimate local replacement.
5. Back up and edit only a confirmed unauthorized local APT hook in /etc/apt/apt.conf.d. Do not edit vendor maintainer scripts under /var/lib/dpkg/info without specific evidence.
6. If an unowned file is confirmed planted, preserve its hash/evidence and move only that file to /root/cp-quarantine.

🟩 **VERIFY**

Run dpkg -V PACKAGE, dpkg --audit and apt-cache policy PACKAGE. Run apt update; it must complete without signature errors. Test the affected application/service.

**↩️ UNDO:** restore saved local configuration if package reinstall replaced an intentional local edit; do not roll back unrelated packages.


## Sources — open only when you need a setting reference

<details>
<summary>Verified Debian 12 references and research leads</summary>

The steps use Debian Bookworm or the installed service's documented behavior. The following map keeps reference material out of the work sequence.

| Tasks | Technical references |
|---|---|
| D02–D05, D12 | [passwd](https://manpages.debian.org/bookworm/passwd/passwd.1.en.html), [chage](https://manpages.debian.org/bookworm/passwd/chage.1.en.html), [login.defs](https://manpages.debian.org/bookworm/login/login.defs.5.en.html), [sudoers](https://manpages.debian.org/bookworm/sudo/sudoers.5.en.html), [visudo](https://manpages.debian.org/bookworm/sudo/visudo.8.en.html), [polkit rules](https://polkit.pages.freedesktop.org/polkit/polkit.8.html) |
| D06–D08 | [sources.list](https://manpages.debian.org/bookworm/apt/sources.list.5.en.html), [APT configuration and hooks](https://manpages.debian.org/bookworm/apt/apt.conf.5.en.html), [unattended-upgrade](https://manpages.debian.org/bookworm/unattended-upgrades/unattended-upgrade.8.en.html), [Bookworm periodic update script](https://sources.debian.org/src/apt/2.6.1/debian/apt.systemd.daily/), [Debian security tracker](https://security-tracker.debian.org/tracker/) |
| D09–D12 | [pam-auth-update](https://manpages.debian.org/bookworm/libpam-runtime/pam-auth-update.8.en.html), [pwquality settings](https://manpages.debian.org/bookworm/libpwquality-common/pwquality.conf.5.en.html), [pam_pwquality](https://manpages.debian.org/bookworm/libpam-pwquality/pam_pwquality.8.en.html), [Bookworm pwhistory](https://manpages.debian.org/bookworm/libpam-modules/pam_pwhistory.8.en.html), [faillock](https://manpages.debian.org/bookworm/libpam-modules/pam_faillock.8.en.html), [faillock.conf](https://manpages.debian.org/bookworm/libpam-modules/faillock.conf.5.en.html), [PAM control syntax](https://manpages.debian.org/bookworm/libpam-runtime/pam.d.5.en.html) |
| PAM control-flow verification | [Bookworm dispatcher source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/libpam/pam_dispatch.c), [faillock source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/modules/pam_faillock/pam_faillock.c), [password-history source](https://sources.debian.org/src/pam/1.5.2-6%2Bdeb12u2/modules/pam_pwhistory/pam_pwhistory.c) |
| D15–D16 | [GNOME automatic login](https://help.gnome.org/system-admin-guide/login-automatic.html), [SDDM](https://manpages.debian.org/bookworm/sddm/sddm.conf.5.en.html), [LightDM configuration](https://github.com/canonical/lightdm/blob/main/data/lightdm.conf), [Firefox enterprise policies](https://mozilla.github.io/policy-templates/) |
| D26 | [UFW commands and complete rules](https://manpages.debian.org/bookworm/ufw/ufw.8.en.html), [nftables](https://manpages.debian.org/bookworm/nftables/nft.8.en.html) |
| D27–D34 | [ACL inspection](https://manpages.debian.org/bookworm/acl/getfacl.1.en.html), [ACL changes](https://manpages.debian.org/bookworm/acl/setfacl.1.en.html), [capabilities](https://manpages.debian.org/bookworm/libcap2-bin/getcap.8.en.html), [statoverride](https://manpages.debian.org/bookworm/dpkg/dpkg-statoverride.1.en.html), [diversions](https://manpages.debian.org/bookworm/dpkg/dpkg-divert.1.en.html), [cron](https://manpages.debian.org/bookworm/cron/crontab.5.en.html), [systemd units/overrides](https://manpages.debian.org/bookworm/systemd/systemd.unit.5.en.html), [lingering](https://manpages.debian.org/bookworm/systemd/loginctl.1.en.html) |
| D35–D36 | [journald configuration](https://manpages.debian.org/bookworm/systemd/journald.conf.5.en.html), [audit rules loading](https://manpages.debian.org/bookworm/auditd/augenrules.8.en.html), [auditctl](https://manpages.debian.org/bookworm/auditd/auditctl.8.en.html), [AppArmor](https://manpages.debian.org/bookworm/apparmor/apparmor.7.en.html) |
| D37–D38 | [sysctl loading](https://manpages.debian.org/bookworm/procps/sysctl.8.en.html), [kernel protections](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html), [network sysctl/interface behavior](https://docs.kernel.org/networking/ip-sysctl.html), [PAM limits](https://manpages.debian.org/bookworm/libpam-modules/limits.conf.5.en.html), [systemd-coredump policy](https://manpages.debian.org/bookworm/systemd-coredump/coredump.conf.5.en.html) |

The D11 sequence is an adaptation for the stated local Debian stack, not a vendor-supplied universal profile. It was reviewed against Bookworm source and checked in an isolated PAM control-flow harness; the actual image still needs the stated real-login test.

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

### Community research leads

[Historical competitor checklist](https://github.com/03npan/cyberpatriot-linux-scripts/blob/main/CyberPatriot%20Ubuntu%20Checklist.txt), [Minagera Linux checklist](https://github.com/Minagera/CyberPatriot/blob/main/Linux/README.md), and [general Linux hardening discussion on Reddit](https://www.reddit.com/r/linux/comments/1dh1nus/whats_your_favourite_guide_to_harden_a_new_linux/) helped identify areas to investigate. Community settings were checked against the primary references above. They establish neither current State Round answers nor per-fix point values.

</details>

[Repository index](../../README.md) · [Linux forensics](../forensics.md) · [Printable tracker](Checklists/debian-checklist.pdf)

