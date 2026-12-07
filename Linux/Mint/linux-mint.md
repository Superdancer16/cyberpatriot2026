# Linux Mint — State Round runbook

**Run the checks in order.** For each issue: open the named setting → make the listed change → run the verification command → refresh the Scoring Report → move on.

Use the [80-check tracker](Checklists/linux-mint-checklist.md). Follow the Cinnamon steps on Mint Cinnamon; follow GNOME/KDE/Xfce steps only if that desktop is installed. Service checks apply only to roles named in the image README.

🟦 CHECK = find it · 🟨 FIX = exact change · 🟩 VERIFY = prove it · 🟥 STOP = do not make a change that locks out the administrator or breaks a required service.

<a id="d01"></a>
### D01 — README, forensics and baseline

- [ ] **🎯 DO THIS — README, forensics and baseline** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Record users, required roles/ports, prohibited items, protected settings, starting score and forensic dependencies. Preserve evidence before remediation.
🟩 **VERIFY — Done:** requirements list and forensic answers are saved; no evidence-dependent deletion remains.

<a id="d02"></a>
### D02 — Identify Mint edition and recovery path

- [ ] **🎯 DO THIS — Identify Mint edition and recovery path** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
cat /etc/os-release
inxi -S 2>/dev/null
systemctl status display-manager --no-pager
id
sudo -v
~~~
Confirm Mint version and Ubuntu base (for example Jammy or Noble), desktop and actual display manager. Keep a root-capable console open. Mint commonly uses LightDM; do not assume GDM.
🟩 **VERIFY — Done:** correct release and admin recovery are known.

> **🧭 Jump to a stage:** [Start](#d01) · [Accounts](#d03) · [Password policy](#d08) · [Software and media](#d14) · [Desktop security](#d19) · [Services and network](#d23) · [Permissions](#d25) · [Persistence](#d30) · [Logging and boot](#d35) · [Advanced checks](#d68) · [Final verification](#d80) · [Hands-on field cards](#field-cards)

## How to use this guide

- [ ] **🎯 DO THIS:** Read the image README and answer/preserve forensic questions before removing anything.
- [ ] **🎯 DO THIS:** Complete each applicable check in order: CHECK → FIX → VERIFY → refresh the Scoring Report.
- **⭐ EASIEST WAY — GUI:** Use the Mint menu/System Settings path when one is listed. Mint Cinnamon, GNOME, KDE and Xfce do not share every setting.
- **🔁 ALTERNATE — Terminal:** Use the listed command method when no suitable GUI path exists or it is faster. Do not apply the same fix twice.
- **↩️ UNDO:** Record the original file/value before editing. Restore only that file/value if verification fails; keep the root/VM console open for PAM, sudo, firewall and boot changes.
- **⚠️ STOP:** Do not copy Debian PAM instructions into Mint, disable a required service, or change network/DNS settings without checking the image role.
- **Point tracking:** Refresh the report after each completed fix. Only the image's actual scoring report confirms whether it earned points.

## 02 · Accounts, groups and administrator access

<a id="d03"></a>
### D03 — Find unauthorized accounts

- [ ] **🎯 DO THIS — Find unauthorized accounts** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
getent passwd
awk -F: '$3==0 {print $1,$3,$6,$7}' /etc/passwd
getent group sudo
~~~
Compare names with the README. An unexpected UID 0 account or sudo member is an administrator. A low UID is not automatically malicious; check whether it belongs to an installed service.

🟨 **FIX**
For a confirmed unauthorized human account named USER:
~~~bash
sudo passwd -l USER
sudo usermod --expiredate 1970-01-02 USER
~~~
This blocks password login and expires the account while preserving its home. If the README explicitly requires removal, preserve forensic files, then run sudo deluser USER (do not use --remove-home). Do not delete root or package service accounts.

🟩 **VERIFY**
~~~bash
getent passwd USER
sudo passwd -S USER
~~~
The unauthorized account is locked/expired or absent; required accounts remain.

<a id="d04"></a>
### D04 — Create required users and set group memberships

- [ ] **🎯 DO THIS — Create required users and set group memberships** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
getent passwd
getent group
id USER
~~~
Use only exact names and groups listed in the README.

🟨 **FIX**
- Create a missing user: sudo adduser USER.
- Create a missing group: sudo addgroup GROUP.
- Add a user to a required group: sudo adduser USER GROUP.
- Remove a user from an unapproved group: sudo deluser USER GROUP.
- Change a wrong primary group: sudo usermod -g GROUP USER.

Do not remove memberships for system/service accounts unless the README specifically identifies them as unauthorized.

🟩 **VERIFY**
~~~bash
id USER
getent group GROUP
~~~
The account's primary and supplementary groups match the README. Log out and back in for group changes to affect the session.

<a id="d05"></a>
### D05 — Resolve duplicate UID/GID entries

- [ ] **🎯 DO THIS — Resolve duplicate UID/GID entries** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
awk -F: '{print $3}' /etc/passwd | sort -n | uniq -d
awk -F: '{print $3}' /etc/group | sort -n | uniq -d
getent passwd
getent group
~~~
For each duplicate ID, identify the accounts sharing it and check file ownership:
~~~bash
sudo find /home /var /opt -xdev -uid UID -ls 2>/dev/null
~~~

🟨 **FIX**
Do not change an ID merely because it is duplicated. If the README/scoring report identifies an extra account as planted, first identify the legitimate account. For a normal account, change its UID with sudo usermod -u NEW_UID USER after checking owned files. Reassign only files belonging to that account. For a duplicate group, use sudo groupmod -g NEW_GID GROUP only after checking group-owned files. For an extra UID-0 entry, use sudo vipw and sudo vipw -s only after identifying the planted entry; never alter root.

🟩 **VERIFY**
Repeat both duplicate-ID commands. Confirm each required user's ID and file access still work.

<a id="d06"></a>
### D06 — Remove unauthorized sudo and administrator access

- [ ] **🎯 DO THIS — Remove unauthorized sudo and administrator access** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
getent group sudo
getent group adm
sudo visudo -c
sudo grep -RnsE 'NOPASSWD|!authenticate|SETENV|ALL=' /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo -l -U USER
~~~

🟨 **FIX**

**Remove an unapproved user from sudo or adm:**
~~~bash
sudo deluser USER sudo
sudo deluser USER adm
~~~
Run only the line for the actual offending group.

**Remove an unauthorized sudoers rule:**
1. Open the exact file reported by grep with sudo visudo -f /etc/sudoers.d/FILENAME. For the main file, use sudo visudo.
2. Delete the exact line granting the unauthorized user/group unrestricted access or NOPASSWD.
3. Save and exit; visudo validates the syntax.
4. Keep the normal %sudo ALL=(ALL:ALL) ALL rule if administrators are supposed to use sudo.

🟩 **VERIFY**
~~~bash
sudo visudo -c
sudo -l -U USER
~~~
The unauthorized user no longer has sudo; each approved administrator can still elevate.

<a id="d07"></a>
### D07 — Remove unauthorized powerful-group membership and polkit rules

- [ ] **🎯 DO THIS — Remove unauthorized powerful-group membership and polkit rules** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK**
~~~bash
for g in shadow disk docker lxd libvirt adm sudo; do getent group "$g"; done
sudo find /etc/polkit-1/rules.d /etc/polkit-1/localauthority -type f -print 2>/dev/null
sudo grep -RnsE 'addRule|polkit.Result.YES|AUTH_ADMIN|return true' /etc/polkit-1/rules.d /etc/polkit-1/localauthority 2>/dev/null
~~~

🟨 **FIX**

**Remove an unapproved user from a powerful group** (run only the line matching the actual unauthorized membership):
~~~bash
sudo deluser USER docker
sudo deluser USER lxd
sudo deluser USER libvirt
sudo deluser USER disk
~~~

**Remove a confirmed unauthorized polkit rule:**
1. Open the exact local file returned by grep: sudo nano /etc/polkit-1/rules.d/FILENAME.rules.
2. If the file is a planted local rule granting all users/admin rights (for example an unconditional return polkit.Result.YES), move that file out of the active rules directory:
   sudo mv /etc/polkit-1/rules.d/FILENAME.rules /root/FILENAME.rules.disabled
3. If the file also contains legitimate rules, delete only the offending rule block.
4. Do not remove packaged rules under /usr/share/polkit-1.

🟩 **VERIFY**
~~~bash
id USER
sudo find /etc/polkit-1/rules.d -type f -print
~~~
The unauthorized group membership/rule is gone; required desktop authentication, mounting, VM and container actions still work.

<a id="d08"></a>
### D08 — Empty, locked and expired password states

- [ ] **🎯 DO THIS — Empty, locked and expired password states** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo passwd -Sa
sudo awk -F: '$2=="" {print $1}' /etc/shadow
sudo chage -l USER
~~~
Check NP, empty hashes, expired accounts and locked states. Give required human users strong unique passwords; lock/expire only unauthorized accounts. Password lock does not necessarily block SSH keys or existing sessions.
🟩 **VERIFY — Done:** no prohibited empty-password login remains; required accounts remain usable.

<a id="d09"></a>
### D09 — Root account policy

- [ ] **🎯 DO THIS — Root account policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo passwd -S root
~~~
Mint commonly locks direct root password login, but verify the image. If README permits and an approved sudo admin works, lock with sudo passwd -l root. Do not lock root if it is the only recovery route or README requires it.
🟩 **VERIFY — Done:** root access matches policy and an authorized admin can still elevate.

## 03 · Password policy and authentication

<a id="d10"></a>
### D10 — Password aging defaults and existing users

- [ ] **🎯 DO THIS — Password aging defaults and existing users** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
grep -E '^PASS_(MAX|MIN|WARN)_DAYS' /etc/login.defs
sudo chage -l USER
~~~

🟨 **FIX — Exact steps**

1. Open Terminal with Ctrl+Alt+T.
2. Run sudo nano /etc/login.defs.
3. Press Ctrl+W and search PASS_MAX_DAYS; set the README value.
4. Repeat for PASS_MIN_DAYS and PASS_WARN_AGE.
5. Save Ctrl+O → Enter; exit Ctrl+X.
6. For each existing human account run:

~~~bash
sudo chage -M MAX_DAYS -m MIN_DAYS -W WARN_DAYS USER
sudo chage -l USER
~~~

login.defs sets defaults for new users; chage updates existing users. Do not age service accounts.

🟩 **VERIFY — Done**

The grep output and chage -l for each applicable account show the required values. A required user can still sign in.

<a id="d11"></a>
### D11 — Password quality

- [ ] **🎯 DO THIS — Password quality** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
dpkg-query -W libpam-pwquality 2>/dev/null
sudo grep -n 'pam_pwquality' /etc/pam.d/common-password
sudo cat /etc/security/pwquality.conf
sudo ls -la /etc/security/pwquality.conf.d 2>/dev/null
~~~

🟨 **FIX — Exact steps**

1. If missing, open Menu → Administration → Software Manager, search libpam-pwquality and install. Terminal alternative: sudo apt install libpam-pwquality.
2. Run sudo nano /etc/security/pwquality.conf.
3. Set only README-required minlen, ucredit, lcredit, dcredit, ocredit, difok, maxrepeat, usercheck and dictcheck. A value of -1 requires at least one character of that class.
4. Save Ctrl+O → Enter; exit Ctrl+X.
5. Check whether PAM already loads the module. If absent, run sudo pam-auth-update, select password-quality profile if offered, preserve other enabled profiles, Tab to OK and Enter.
6. Do not add a duplicate pam_pwquality line.

🟩 **VERIFY — Done**

Use a disposable ordinary account to test a deliberately weak password; it must be rejected. Set a strong test password and confirm it succeeds. Do not test on the only administrator account.

<a id="d12"></a>
### D12 — Password history and PAM order

- [ ] **🎯 DO THIS — Password history and PAM order** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-password
sudo grep -RnsE 'pam_pwhistory|pam_unix|pam_pwquality' /etc/pam.d
dpkg-query -W libpam-modules
~~~

🟨 **FIX — Exact steps**

1. Keep a root-capable VM console and working administrator session open.
2. Back up the file: sudo cp -a /etc/pam.d/common-password /etc/pam.d/common-password.cp-before.
3. Open sudo nano /etc/pam.d/common-password.
4. Keep one pam_pwquality.so line first, one pam_pwhistory.so line after it, and pam_unix.so after history.
5. Use use_authtok on history so it receives the password already checked by quality. Set the README-required remember count.
6. Do not copy obsolete pam_unix remember recipes or duplicate a module already enabled by pam-auth-update.

🟩 **VERIFY — Done**

On a disposable ordinary account, attempt to reuse an earlier password and confirm rejection; then set a new password and verify login. If authentication fails, restore the exact backup from the still-open root console.

<a id="d13"></a>
### D13 — Failed-login lockout and empty-password bypass

- [ ] **🎯 DO THIS — Failed-login lockout and empty-password bypass** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth
sudo grep -RnsE 'pam_faillock|nullok|pam_permit|pam_exec' /etc/pam.d
sudo cat /etc/security/faillock.conf 2>/dev/null
~~~

🟨 **FIX — Exact steps**

1. Keep the VM console and a working administrator session open. Back up /etc/pam.d/common-auth.
2. Remove nullok from active password-authentication lines if empty passwords are prohibited.
3. Inspect the actual Mint/Ubuntu PAM stack before enabling lockout. Set README-required deny, fail interval and unlock time in /etc/security/faillock.conf; this file alone does not activate the module.
4. Use the installed release's supported pam_faillock profile/control flow. Do not paste a Debian-specific PAM block or add duplicate module lines.
5. Remove only a confirmed early authentication bypass. A trailing pam_permit can be normal; do not delete it blindly.
6. Never configure root lockout unless README explicitly requires it and recovery is proven.

🟩 **VERIFY — Done**

Use one controlled failed attempt on a disposable ordinary account. Confirm it is counted, then authenticate correctly and verify sudo still works in a fresh session. Restore the backup immediately if login behavior changes unexpectedly.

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

## 04 · Updates, applications, games and media

<a id="d14"></a>
### D14 — Signed APT sources and repository trust

- [ ] **🎯 DO THIS — Signed APT sources and repository trust** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
apt-cache policy
sudo grep -RnsE '^(deb |Types:|URIs:|Suites:|Components:|Signed-By:|Trusted:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
sudo grep -RnsE 'AllowUnauthenticated|AllowInsecure|Pre-Invoke|Post-Invoke|Proxy' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
~~~
Mint uses Ubuntu base repositories plus Mint's own repository; suites must match installed base. Preserve Mint repositories and required PPAs; remove confirmed untrusted sources/trust bypasses only. Do not replace Mint sources with generic Debian sources.
🟩 **VERIFY — Done:** APT uses intended signed repositories and no unexplained hooks/pins.

<a id="d15"></a>
### D15 — Update packages and held packages

- [ ] **🎯 DO THIS — Update packages and held packages** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo apt update
apt-mark showhold
apt -s upgrade
~~~
Resolve signature/network errors first. Review proposed removals; install updates with sudo apt upgrade when safe. Investigate each held package before unholding it. Do not use blind full-upgrade or autoremove.
🟩 **VERIFY — Done:** updates complete and no unexplained required package remains held.

<a id="d16"></a>
### D16 — Automatic security updates and Update Manager

- [ ] **🎯 DO THIS — Automatic security updates and Update Manager** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Use **Menu → Administration → Update Manager → Edit → Preferences → Automation** (labels vary by Mint release) to inspect automation. Verify unattended-upgrades and 20auto-upgrades if that is the chosen mechanism. Mint Update Manager and Ubuntu unattended-upgrades are not interchangeable; do not enable conflicting policies blindly.
🟩 **VERIFY — Done:** required update policy is active and Update Manager still opens.

<a id="d17"></a>
### D17 — Flatpak, APT and app inventory

- [ ] **🎯 DO THIS — Flatpak, APT and app inventory** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
dpkg-query -W
flatpak list --app 2>/dev/null
snap list 2>/dev/null
~~~
Check installed apps against README. Mint often uses Flatpak; APT-only checks miss it. Remove a prohibited app only after apt -s purge PACKAGE or the correct Flatpak uninstall preview and dependency review. Preserve required tools and browser.
🟩 **VERIFY — Done:** prohibited applications are removed and required apps launch.

### 🎮 Exact game-removal steps

1. Open **Menu → Administration → Software Manager** and search for each game named in the README.
2. Inspect **Menu → Games**, installed Flatpak apps and APT packages.
3. For APT, simulate with `apt -s purge PACKAGE`, review dependencies, then run `sudo apt purge PACKAGE` only if safe.
4. For Flatpak, remove the exact ID with `flatpak uninstall APP_ID`; for Snap use `sudo snap remove NAME`.
5. Remove standalone game folders only after confirming their exact paths. Do not remove educational apps or shared libraries by keyword alone.

**VERIFY:** the prohibited game and launcher no longer appear in menus or installed-app inventory; required applications still launch.

<a id="d18"></a>
### D18 — Prohibited media and disguised files

- [ ] **🎯 DO THIS — Prohibited media and disguised files** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /home /root /tmp /var/tmp -type f \\( -iname '*.mp3' -o -iname '*.mp4' -o -iname '*.avi' -o -iname '*.mkv' -o -iname '*.torrent' \\) -print 2>/dev/null
file /actual/path/FILE
~~~
Inspect hidden directories, Trash and actual file type. Preserve forensic evidence before deleting a confirmed prohibited file. Do not delete all media or archives by extension.
🟩 **VERIFY — Done:** each finding is removed or documented as permitted.

## 05 · Desktop, login and privacy — Cinnamon first

### 🎵 Exact music, video and media-removal steps

1. Open **File Manager → each user's Home → Music / Videos / Downloads / Desktop**. Press **Ctrl+H** to show hidden folders.
2. Search each user home, /root, /tmp, /var/tmp, /opt and Trash using the commands above.
3. Check the actual type with `file -- '/exact/path/file'`; do not trust the extension alone.
4. Preserve forensic evidence first. Delete only files explicitly prohibited by the README using File Manager → Delete or `rm -i -- '/exact/path/file'`.
5. Keep wallpapers, application assets, school files and allowed media. Empty Trash only after checking it contains no required/evidence files.

**VERIFY:** repeat the searches; no prohibited audio/video remains in user folders, hidden folders or Trash.

<a id="d19"></a>
### D19 — LightDM login window and autologin

- [ ] **🎯 DO THIS — LightDM login window and autologin** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemctl status display-manager --no-pager
sudo grep -RnsE 'autologin-user|autologin-guest|allow-guest|SeatDefaults|Seat:\\*' /etc/lightdm /etc/xdg/lightdm 2>/dev/null
lightdm --show-config 2>/dev/null
~~~
Mint Cinnamon commonly uses LightDM. Inspect main config, lightdm.conf.d and /etc/xdg/lightdm; legacy [SeatDefaults] and later drop-ins can override settings. Disable unauthorized autologin/guest access in the effective seat. Do not assume GDM.
🟩 **VERIFY — Done:** fresh login requires an authorized account; no unauthorized guest/autologin path remains.

<a id="d20"></a>
### D20 — Cinnamon screen lock and idle timeout

- [ ] **🎯 DO THIS — Cinnamon screen lock and idle timeout** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Run as the logged-in desktop user, not via sudo:
~~~bash
gsettings get org.cinnamon.desktop.screensaver lock-enabled
gsettings get org.cinnamon.desktop.session idle-delay
gsettings get org.cinnamon.desktop.screensaver lock-delay
~~~
Use **System Settings → Screensaver** to require password and set the README timeout. Inspect system dconf overrides if GUI values won't persist. Verify by locking and unlocking a real session.
🟩 **VERIFY — Done:** lock policy applies to desktop user and survives relogin.

<a id="d21"></a>
### D21 — Cinnamon desktop sharing and remote access

- [ ] **🎯 DO THIS — Cinnamon desktop sharing and remote access** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Inspect **System Settings → Sharing** and installed remote desktop/VNC services. Use sudo ss -lntup to identify listeners. Disable only unrequired remote desktop/screen sharing; preserve README-required SSH or remote service.
🟩 **VERIFY — Done:** required remote access works; unapproved remote desktop listener is gone.

<a id="d22"></a>
### D22 — Browser and Firefox security

- [ ] **🎯 DO THIS — Browser and Firefox security** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Inspect Firefox about:policies, extensions, proxy, homepage and safe-browsing settings. Mint may ship Firefox through APT or another packaging path; locate actual profile prefs.js and user.js plus enterprise policies.json. Remove only unauthorized safe-browsing downgrades, forced proxy/extension or homepage changes; preserve required internal proxy.
🟩 **VERIFY — Done:** safe-browsing protections and required sites work after reopening Firefox.

<a id="d37"></a>
### D37 — Display manager, removable media and dconf

- [ ] **🎯 DO THIS — Display manager, removable media and dconf** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE 'autologin-user|allow-guest|automount|automount-open|autorun-never|lock-enabled|idle-delay' /etc/lightdm /etc/xdg/lightdm /etc/dconf/db 2>/dev/null
gsettings get org.gnome.desktop.media-handling automount 2>/dev/null
gsettings get org.gnome.desktop.media-handling autorun-never 2>/dev/null
~~~
Cinnamon screensaver and GNOME media schemas differ. Inspect compiled/system dconf keyfiles and LightDM drop-ins; GUI settings may be overridden. After authorized system dconf edits run sudo dconf update and relogin.
🟩 **VERIFY — Done:** effective policy, not just displayed GUI value, matches README.

<a id="d55"></a>
### D55 — Cinnamon dconf system overrides

- [ ] **🎯 DO THIS — Cinnamon dconf system overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE 'lock-enabled|idle-delay|automount|automount-open|autorun-never|clock-show-seconds' /etc/dconf/db /etc/dconf/profile 2>/dev/null
sudo find /etc/dconf/db -type f -ls 2>/dev/null
~~~
A later keyfile can override Cinnamon GUI values. Inspect database order and lock files. After an authorized system keyfile change, run sudo dconf update and re-login.
🟩 **VERIFY — Done:** actual desktop session reflects required locked values.

<a id="d56"></a>
### D56 — LightDM legacy sections and layered config

- [ ] **🎯 DO THIS — LightDM legacy sections and layered config** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE 'autologin-user|allow-guest|SeatDefaults|Seat:\\*' /etc/lightdm /etc/xdg/lightdm 2>/dev/null
lightdm --show-config 2>/dev/null
~~~
Inspect [Seat:*], legacy [SeatDefaults], lightdm.conf.d and XDG drop-ins; later values can override GUI. Correct effective source, not generated output. Restart display manager only when ready to end GUI session.
🟩 **VERIFY — Done:** effective seat config requires authorized login.

<a id="d57"></a>
### D57 — Firefox profile user.js/prefs.js and enterprise policy

- [ ] **🎯 DO THIS — Firefox profile user.js/prefs.js and enterprise policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /home -type f \\( -name prefs.js -o -name user.js -o -name policies.json \\) -print 2>/dev/null
sudo grep -RnsE 'safebrowsing\\.(malware|phishing)\\.enabled|network\\.proxy|xpinstall\\.whitelist|browser\\.startup\\.homepage' /home/*/.mozilla /usr/lib/firefox/distribution /etc/firefox 2>/dev/null
~~~
user.js reapplies preferences at every start. Remove only unauthorized safe-browsing downgrades, proxy, extension or homepage overrides. Preserve approved extensions and internal proxy.
🟩 **VERIFY — Done:** effective safe-browsing and proxy policy persists after browser restart.

<a id="d60"></a>
### D60 — Sudo logging and timestamp policy

- [ ] **🎯 DO THIS — Sudo logging and timestamp policy** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
sudo grep -RnsE 'log_input|log_output|timestamp_timeout|!logfile|!syslog' /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo visudo -c
sudo journalctl _COMM=sudo -n 20 --no-pager
~~~

🟨 **FIX — Exact steps**

1. Open the file containing the relevant Defaults line using sudo visudo or sudo visudo -f /etc/sudoers.d/FILE.
2. Remove only unauthorized logging-disabling options or insecure timestamp overrides.
3. If README requires sudo command logging, use the required logfile/syslog setting and protect its directory and file as root-owned.
4. Preserve normal admin rules and sudoers syntax. Never edit sudoers with a plain text editor.

🟩 **VERIFY — Done**

Run one harmless sudo command, confirm the event appears in the configured log/journal, run sudo visudo -c and test a fresh admin elevation.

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

## 06 · Services and network access

<a id="d23"></a>
### D23 — Listening ports and unauthorized services

- [ ] **🎯 DO THIS — Listening ports and unauthorized services** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo ss -lntup
systemctl --type=service --state=running --no-pager
systemctl list-sockets --all
systemctl --failed
~~~
Identify process, executable, unit and socket activation for each unexpected listener. Disable only prohibited services and their exact socket/timer triggers. Do not assume a running service is unnecessary.
🟩 **VERIFY — Done:** every listener is required or resolved; critical services still work.

<a id="d24"></a>
### D24 — UFW firewall and required ports

- [ ] **🎯 DO THIS — UFW firewall and required ports** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo ufw status verbose
sudo ufw status numbered
sudo nft list ruleset
~~~
Mint may have UFW installed but inactive. Determine existing firewall owner. Add required inbound allowances before enabling default deny; include correct SSH port, web, DNS TCP+UDP, FTP passive range, SMB, DHCP or database only when README requires. Enable UFW only if it is the chosen manager.
🟩 **VERIFY — Done:** persistent policy active, required clients succeed, prohibited inbound path is blocked.

<a id="d40"></a>
### D40 — SSH authorized keys, forced commands and startup hooks

- [ ] **🎯 DO THIS — SSH authorized keys, forced commands and startup hooks** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /root /home -type f \\( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -name environment \\) -ls 2>/dev/null
sudo grep -RnsE '^(command=|from=|environment=|permitopen=|permitlisten=)' /root/.ssh /home/*/.ssh 2>/dev/null
~~~
Review every key, option, .ssh/rc, owner and mode. Remove only unauthorized entries; preserve approved key restrictions and service accounts.
🟩 **VERIFY — Done:** only approved SSH keys and commands remain; fresh key login works.

<a id="d41"></a>
### D41 — Legacy inetd/xinetd and socket activation

- [ ] **🎯 DO THIS — Legacy inetd/xinetd and socket activation** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemctl list-sockets --all
systemctl list-unit-files | grep -Ei 'inetd|xinetd|telnet|rsh|rexec|rlogin'
dpkg-query -W openbsd-inetd xinetd telnetd rsh-server 2>/dev/null
~~~
Inspect inetd/xinetd config and socket units; disable only prohibited remote-login services. A service can be socket-activated while its daemon is idle.
🟩 **VERIFY — Done:** no unauthorized legacy listener or activation path remains.

<a id="d42"></a>
### D42 — NFS exports and RPC

- [ ] **🎯 DO THIS — NFS exports and RPC** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo exportfs -v
sudo cat /etc/exports
sudo find /etc/exports.d -maxdepth 1 -type f -print 2>/dev/null
sudo ss -lntup | grep -E ':(111|2049)\\b'
~~~
If required, restrict export clients, preserve root_squash, and check rpcbind exposure. Do not disable a required share.
🟩 **VERIFY — Done:** authorized clients can mount; unauthorized clients cannot.

<a id="d43"></a>
### D43 — CUPS remote administration and browsing

- [ ] **🎯 DO THIS — CUPS remote administration and browsing** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemctl status cups cups-browsed --no-pager
sudo grep -RnsE '^(Listen|Port|Browsing|WebInterface|Allow|Deny|DefaultAuthType)' /etc/cups 2>/dev/null
sudo ss -lntup | grep ':631'
~~~
Disable only if printing is not required. If required, restrict admin and browse access to authorized clients. Verify actual print queue and client operation.
🟩 **VERIFY — Done:** required printing works; unapproved remote administration is blocked.

<a id="d44"></a>
### D44 — Avahi/mDNS, Bluetooth and SSDP discovery

- [ ] **🎯 DO THIS — Avahi/mDNS, Bluetooth and SSDP discovery** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'
sudo ss -lntup | grep -E ':(5353|1900)\\b'
~~~
Check .local, Bluetooth, modem and Windows discovery requirements. Disable only unneeded daemon or constrain interfaces. Multicast discovery is not inherently malicious.
🟩 **VERIFY — Done:** only required discovery traffic remains.

<a id="d45"></a>
### D45 — Docker/LXD/libvirt sockets and groups

- [ ] **🎯 DO THIS — Docker/LXD/libvirt sockets and groups** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
getent group docker lxd incus libvirt kvm
sudo ss -lxnp | grep -Ei 'docker|containerd|podman|lxd|libvirt'
sudo find /run /var/run -type s -ls 2>/dev/null | grep -Ei 'docker|podman|lxd|libvirt'
~~~
These groups/sockets can grant powerful host control. Remove unauthorized membership/exposure, but preserve required VM/container workloads.
🟩 **VERIFY — Done:** only approved operators control privileged sockets.

<a id="d58"></a>
### D58 — NetworkManager profiles and resolver symlink

- [ ] **🎯 DO THIS — NetworkManager profiles and resolver symlink** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
readlink -f /etc/resolv.conf
nmcli connection show --active
nmcli -f NAME,UUID,TYPE,DEVICE connection show
sudo grep -RnsE 'dns=|ignore-auto-dns|ipv4.dns|ipv6.dns|never-default' /etc/NetworkManager /etc/NetworkManager/system-connections 2>/dev/null
~~~
Inspect active profile, per-link DNS, search domains and split-DNS. Preserve managed symlink and internal DNS. Do not publish secrets from connection profiles.
🟩 **VERIFY — Done:** correct DNS server resolves required internal/external names; network remains connected.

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

## 07 · Permissions and executable integrity

<a id="d25"></a>
### D25 — Sensitive system-file permissions and ACLs

- [ ] **🎯 DO THIS — Sensitive system-file permissions and ACLs** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo stat -c '%a %U:%G %n' /etc/passwd /etc/group /etc/shadow /etc/gshadow /etc/sudoers /root /tmp /var/tmp
sudo getfacl -p /etc/shadow /etc/gshadow /etc/sudoers
~~~
Typical secure values: passwd/group 644; shadow/gshadow 640 or stricter; sudoers 440; root home 700; /tmp and /var/tmp 1777. Repair only confirmed bad ownership/mode/ACL; do not clear every ACL.
🟩 **VERIFY — Done:** access matches intended policy and visudo -c passes.

<a id="d26"></a>
### D26 — World-writable files and parent directories

- [ ] **🎯 DO THIS — World-writable files and parent directories** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /etc /usr /usr/local /opt /var/www -xdev -type f -perm -0002 -ls 2>/dev/null
sudo find /etc /usr/local /opt -xdev -type d -perm -0002 -ls 2>/dev/null
~~~
**Expected baseline:** /etc/passwd and /etc/group are root:root 644; /etc/shadow and /etc/gshadow are root:shadow 640 (600 is also restrictive); /etc/sudoers is root:root 440; /etc/sudoers.d is root:root 755; /root is root:root 700; /tmp and /var/tmp are root:root 1777 with sticky bit. Package-owned config and executable files under /usr are not writable by group/other. Group-writable app data directories can be legitimate; root-run scripts and their parent directories must not be writable by ordinary users.

Run namei -l /actual/file and getfacl -p /actual/file /actual/parent. If an ordinary user has write access to a root-executed file or can replace a parent directory, remove that exact ACL with sudo setfacl -x u:USER /actual/file, or correct owner/mode with sudo chown root:root /actual/file and sudo chmod 644 /actual/file (use 755 only for intended executable files/directories). Do not apply these modes recursively.
🟩 **VERIFY — Done:** no untrusted user can replace a root-executed config/script.

<a id="d27"></a>
### D27 — SUID/SGID and file capabilities

- [ ] **🎯 DO THIS — SUID/SGID and file capabilities** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find / -xdev -type f -perm /6000 -ls 2>/dev/null
sudo find / -xdev -type f -exec getcap {} + 2>/dev/null
~~~
**Expected baseline:** every SUID/SGID executable and file capability should be explained by its owning package and function. Common legitimate examples include /usr/bin/passwd, /usr/bin/su, /usr/bin/sudo and mount helpers; do not remove their bits. A SUID shell, interpreter, editor, file-copy utility or binary in a user-writable directory is high risk.

For each suspicious path run dpkg-query -S /path, stat /path and getcap /path. If it is a confirmed planted SUID/SGID bit, remove only that bit: sudo chmod u-s /path or sudo chmod g-s /path. If a confirmed unauthorized capability is present, remove only it: sudo setcap -r /path. Re-run find and getcap; required sudo/passwd/mount operations must still work.
🟩 **VERIFY — Done:** unauthorized privilege bits/caps removed; required programs work.

<a id="d28"></a>
### D28 — Unowned files and package integrity

- [ ] **🎯 DO THIS — Unowned files and package integrity** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /etc /usr /usr/local /opt -xdev \\( -nouser -o -nogroup \\) -ls 2>/dev/null
dpkg -V 2>/dev/null | head -100
dpkg-divert --list
~~~
Unowned local files can be legitimate. Verify owner/hash/package; reinstall only a confirmed modified package after APT trust is fixed. Inspect diversions before restoring binaries.
🟩 **VERIFY — Done:** confirmed tampering is repaired; required local apps/config remain intact.

<a id="d29"></a>
### D29 — Immutable and append-only file attributes

- [ ] **🎯 DO THIS — Immutable and append-only file attributes** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo lsattr -a /etc/passwd /etc/shadow /etc/sudoers /etc/hosts 2>/dev/null
sudo find /etc /usr/local /opt -xdev -type f -exec lsattr -d {} + 2>/dev/null | grep -E '(^| )[-a-zA-Z]*[ia]'
~~~
Investigate unexpected i/a attributes that prevent legitimate repair or conceal persistence. Do not remove attributes globally; record and change only confirmed unauthorized flags.
🟩 **VERIFY — Done:** protected files can be maintained by authorized admins; intentional immutable settings remain.

<a id="d46"></a>
### D46 — Sudo plugins, environment and writable include paths

- [ ] **🎯 DO THIS — Sudo plugins, environment and writable include paths** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE '^(Defaults|Plugin|Path|SetEnv|env_keep|secure_path|exempt_group)' /etc/sudoers /etc/sudoers.d /etc/sudo.conf 2>/dev/null
sudo find /etc/sudoers.d -type f -printf '%m %u:%g %p\\n'
sudo visudo -c
~~~
**Expected baseline:** /etc/sudoers and files in /etc/sudoers.d are root:root and mode 440; /etc/sudoers.d itself is root:root 755. The sudoers file should include the packaged @includedir /etc/sudoers.d and use the packaged sudoers.so plugin unless a documented local plugin is required. Defaults secure_path should contain trusted root-owned directories (normally /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin). Avoid SETENV, NOPASSWD and broad env_keep for ordinary users unless explicitly required.

Open the exact file reported by grep using sudo visudo -f /etc/sudoers.d/FILE. Remove the specific unauthorized Defaults !authenticate, NOPASSWD, SETENV or unsafe env_keep entry. Do not edit with nano directly. Check every included file's owner/mode and parent with namei -l; repair only the untrusted object. Keep visudo -c clean.
🟩 **VERIFY — Done:** sudo policy and plugin paths are root-controlled; syntax and admin access pass.

<a id="d47"></a>
### D47 — Dynamic-loader preload and shared-library search path

- [ ] **🎯 DO THIS — Dynamic-loader preload and shared-library search path** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo cat /etc/ld.so.preload 2>/dev/null
sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d 2>/dev/null
sudo find /etc/ld.so.conf.d /usr/local/lib /usr/local/lib64 -type f -perm /0022 -ls 2>/dev/null
~~~
Trace preload libraries and writable paths to package ownership. Remove confirmed injected entries, then sudo ldconfig. Do not delete normal vendor libraries.
🟩 **VERIFY — Done:** privileged processes no longer load an untrusted library; apps still launch.

<a id="d48"></a>
### D48 — Logrotate root-executed hooks

- [ ] **🎯 DO THIS — Logrotate root-executed hooks** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE 'prerotate|postrotate|firstaction|lastaction|su |create' /etc/logrotate.conf /etc/logrotate.d 2>/dev/null
sudo find /etc/logrotate.conf /etc/logrotate.d -type f -perm /0022 -ls 2>/dev/null
sudo logrotate --debug /etc/logrotate.conf
~~~
Inspect root-executed hooks and referenced scripts; repair untrusted ownership/writes. Debug mode does not rotate logs.
🟩 **VERIFY — Done:** hooks are expected and protected; syntax validates.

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

## 08 · Persistence, logging and boot security

<a id="d30"></a>
### D30 — Cron and at persistence

- [ ] **🎯 DO THIS — Cron and at persistence** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo cat /etc/crontab
sudo ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
sudo crontab -l
sudo atq
~~~
Inspect every user crontab with sudo crontab -u USER -l and each at job. Preserve legitimate updates/backups. Remove exact confirmed malicious lines/jobs after preserving evidence.
🟩 **VERIFY — Done:** no unauthorized scheduled payload remains; required jobs continue.

<a id="d31"></a>
### D31 — systemd units, timers, sockets and lingering

- [ ] **🎯 DO THIS — systemd units, timers, sockets and lingering** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemd-delta
systemctl list-unit-files --type=service --type=timer --type=socket --state=enabled
systemctl list-timers --all
sudo ls -l /var/lib/systemd/linger
~~~
**Expected baseline:** enabled system services should have a vendor unit under /lib/systemd/system or /usr/lib/systemd/system, or a documented local administrator unit under /etc/systemd/system. Package-owned unit files should be root-owned and not writable by ordinary users. Enabled timers/sockets/paths must correspond to an installed package or README-required job. A user unit under ~/.config/systemd/user is normal for desktop apps; inspect it in that user's manager.

For a suspicious unit run systemctl cat UNIT; systemctl show UNIT -p FragmentPath,DropInPaths,ExecStart,ExecStartPre,EnvironmentFiles,User; dpkg-query -S /reported/unit /reported/executable; namei -l /reported/executable. A root service must not execute a script or load an environment file writable by an ordinary user. If a confirmed malicious local drop-in is found, move that exact drop-in to /root/cp-quarantine, then sudo systemctl daemon-reload. Disable only the confirmed malicious trigger with sudo systemctl disable --now UNIT.
🟩 **VERIFY — Done:** persistence trigger and payload are removed; no required service lost.

<a id="d32"></a>
### D32 — Shell startup, aliases and PATH hijacking

- [ ] **🎯 DO THIS — Shell startup, aliases and PATH hijacking** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo grep -RnsE 'alias sudo|LD_PRELOAD|LD_LIBRARY_PATH|PATH=|BASH_ENV|curl.*bash|wget.*sh' /etc/profile /etc/profile.d /etc/bash.bashrc /home/*/.bashrc /home/*/.profile /root/.bashrc 2>/dev/null
builtin type -a sudo apt passwd ls
~~~
Inspect user/system startup files and privileged command paths. Remove confirmed malicious aliases/functions/exports; normal ~/.local/bin is not inherently malicious. Check PATH directories for user-writable parents.
🟩 **VERIFY — Done:** fresh terminal resolves commands to trusted binaries and no unauthorized startup command runs.

<a id="d33"></a>
### D33 — Hosts, DNS and NetworkManager overrides

- [ ] **🎯 DO THIS — Hosts, DNS and NetworkManager overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
cat /etc/hosts
readlink -f /etc/resolv.conf
nmcli connection show --active 2>/dev/null
nmcli dev show 2>/dev/null | grep -E 'IP[46].DNS|IP[46].DOMAIN'
~~~
Inspect malicious hosts redirects and active NetworkManager DNS/search domains. Correct the actual connection profile; do not overwrite a managed resolver symlink or replace internal DNS with public DNS.
🟩 **VERIFY — Done:** required internal/external names resolve to expected addresses.

<a id="d34"></a>
### D34 — Kernel sysctl and network forwarding

- [ ] **🎯 DO THIS — Kernel sysctl and network forwarding** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo sysctl --system
sysctl kernel.randomize_va_space net.ipv4.tcp_syncookies net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.conf.all.send_redirects
sudo grep -RnsE 'randomize_va_space|tcp_syncookies|ip_forward|accept_redirects|send_redirects|accept_source_route' /etc/sysctl.conf /etc/sysctl.d /usr/lib/sysctl.d 2>/dev/null
~~~
Inspect later overrides and actual interface values. ASLR normally 2, TCP syncookies 1. Disable forwarding/redirects only if this Mint host is not a required router/VPN/container gateway. Keep IPv6 functional.
🟩 **VERIFY — Done:** effective values match role and connectivity.

<a id="d35"></a>
### D35 — Logging, rsyslog and audit trail

- [ ] **🎯 DO THIS — Logging, rsyslog and audit trail** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemctl status systemd-journald rsyslog auditd --no-pager
sudo journalctl -b -n 50 --no-pager
sudo grep -RnsE '/dev/null|stop|discard|rotate|size' /etc/rsyslog.conf /etc/rsyslog.d /etc/systemd/journald.conf* 2>/dev/null
~~~
Mint may use journald plus rsyslog; do not assume auth.log exists. Inspect log forwarding, discard rules, retention and logrotate. Preserve evidence; test a fresh event with logger and read it back.
🟩 **VERIFY — Done:** fresh authentication/system event is retained; required logs/audit still work.

<a id="d36"></a>
### D36 — AppArmor and kernel boot arguments

- [ ] **🎯 DO THIS — AppArmor and kernel boot arguments** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo aa-status 2>/dev/null
cat /sys/module/apparmor/parameters/enabled 2>/dev/null
cat /proc/cmdline
sudo grep -RnsE 'apparmor=0|security=none' /etc/default/grub /etc/default/grub.d 2>/dev/null
~~~
Re-enable/enforce only required profiles; inspect unconfined required services and test them. Remove confirmed boot-time disabling args at source and run sudo update-grub; reboot only at finish.
🟩 **VERIFY — Done:** AppArmor and boot policy match role; required applications work.

<a id="d38"></a>
### D38 — Core dumps and Ctrl+Alt+Del behavior

- [ ] **🎯 DO THIS — Core dumps and Ctrl+Alt+Del behavior** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
ulimit -Hc
sudo grep -Rns 'core' /etc/security/limits.conf /etc/security/limits.d /etc/systemd/coredump.conf* 2>/dev/null
systemctl status ctrl-alt-del.target --no-pager
~~~
If required, set core limits through PAM limits and systemd-coredump's actual config; test a fresh login. Inspect Ctrl+Alt+Del target/desktop keybinding before changing; do not disable expected reboot/recovery behavior without policy.
🟩 **VERIFY — Done:** required core-dump and emergency-key behavior is understood and verified.

<a id="d49"></a>
### D49 — systemd generators, tmpfiles and sysusers

- [ ] **🎯 DO THIS — systemd generators, tmpfiles and sysusers** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
systemd-delta
sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null
~~~
Inspect local generators/rules that create services, files, directories or accounts. Verify package ownership and effective config; remove only confirmed unauthorized rules.
🟩 **VERIFY — Done:** no unexpected boot-time creation/persistence remains.

<a id="d50"></a>
### D50 — Initramfs and legacy init scripts

- [ ] **🎯 DO THIS — Initramfs and legacy init scripts** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
sudo find /etc/initramfs-tools/hooks /etc/initramfs-tools/scripts /etc/init.d /etc/rc*.d -type f -ls 2>/dev/null
sudo grep -RnsE '(curl|wget|nc |bash -c|sh -c|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null
~~~
Trace unusual hooks to package and target; initramfs code can run before root filesystem. Remove only confirmed malicious persistence. Rebuild initramfs only after a legitimate verified change.
🟩 **VERIFY — Done:** early-boot hooks are trusted; storage/network boot still works.

<a id="d51"></a>
### D51 — GRUB boot arguments and recovery entry exposure

- [ ] **🎯 DO THIS — GRUB boot arguments and recovery entry exposure** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
cat /proc/cmdline
sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_TIMEOUT|GRUB_DISABLE_RECOVERY' /etc/default/grub /etc/default/grub.d 2>/dev/null
~~~
Investigate unauthorized init=/bin/sh, single, debug and recovery changes. Preserve authorized recovery; a GRUB password is not disk encryption. Edit source config then sudo update-grub only for a confirmed issue.
🟩 **VERIFY — Done:** boot arguments and recovery paths are intentional.

<a id="d52"></a>
### D52 — Modprobe/module loading overrides

- [ ] **🎯 DO THIS — Modprobe/module loading overrides** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
lsmod
sudo grep -RnsE '^[[:space:]]*(install|blacklist|options|remove)' /etc/modprobe.d /usr/lib/modprobe.d 2>/dev/null
sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null
~~~
Inspect shell commands in module install/remove directives, unexpected blacklists and untrusted module paths. Preserve storage/network/virtualization drivers.
🟩 **VERIFY — Done:** required modules load; no unauthorized module hook remains.

<a id="d53"></a>
### D53 — Mount options and fstab

- [ ] **🎯 DO THIS — Mount options and fstab** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo grep -vE '^[[:space:]]*(#|$)' /etc/fstab
~~~
Review /tmp, /var/tmp, /dev/shm and /home for nodev, nosuid and compatible noexec. Do not impose noexec on app upload or execution paths without testing. Preserve boot mount order.
🟩 **VERIFY — Done:** writable mounts are appropriately constrained; apps and boot still work.

<a id="d54"></a>
### D54 — Temporary directories, sticky bits and payloads

- [ ] **🎯 DO THIS — Temporary directories, sticky bits and payloads** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

~~~bash
stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm
sudo find /tmp /var/tmp /dev/shm -xdev -type f -perm /111 -ls 2>/dev/null
~~~
Shared temp dirs commonly require 1777. Investigate executable payloads, timestamps, hashes and launch triggers; do not empty active temporary directories.
🟩 **VERIFY — Done:** sticky bits correct; confirmed payload and persistence handled.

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

<a id="d59"></a>
### D59 — Timeshift snapshots and recovery integrity

- [ ] **🎯 DO THIS — Timeshift snapshots and recovery integrity** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

🟦 **CHECK — Find it**

~~~bash
command -v timeshift
sudo timeshift --list 2>/dev/null
systemctl list-timers --all | grep -i timeshift
sudo find /etc/timeshift /etc/cron.d /etc/cron.daily -iname '*timeshift*' -ls 2>/dev/null
~~~

🟨 **FIX — Exact steps**

1. Open **Menu → Administration → Timeshift** if installed.
2. Inspect snapshot schedule, snapshot target disk, retention and user access.
3. Keep Timeshift if it is the legitimate Mint recovery tool. Do not delete snapshots or restore one during the round without authorization.
4. Investigate only an unauthorized schedule, writable hook or target path. Correct its owner/mode or remove the exact unauthorized job after preserving evidence.

🟩 **VERIFY — Done**

Timeshift opens, required recovery snapshots remain available, and no unauthorized user can alter the snapshot target or schedule.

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

## 09 · Final verification

<a id="d39"></a>
### D39 — Core-pass checkpoint

- [ ] **🎯 DO THIS — Core-pass checkpoint** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.

Refresh score and list only unresolved D01–D38 issues. Retest required services and admin login. Do not repeat completed sweeps.
🟩 **VERIFY — Done:** score/time recorded; remaining findings have a specific next check.

## Niche Mint checks — D40–D59

<a id="d80"></a>
### D80 — Final unresolved-only pass

- [ ] **🎯 DO THIS — Final unresolved-only pass** Complete this check when it applies to the image README. Use the easiest method shown; a command alternative is optional, not a second fix.


Refresh the report; revisit only unresolved findings; test fresh authorized login, sudo, DNS/network, every README-required service and its real client transaction. Check systemctl --failed and unexpected listeners. Reboot only if required and permitted, then retest affected controls. Save forensic answers and keep credentials private.

🟩 **VERIFY — Done:** no unexplained penalty or required-service failure remains. A score below 100 means investigate remaining evidence, not random hardening.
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


## Research sources

- [Public CyberPatriot Linux practice-image fixture](https://github.com/Ripper1004/CyberPatriot-Toolkit/blob/main/tests/linux/plant-vulns.sh) — explicitly plants a second UID-0 account, unauthorized sudo, SUID find, readable shadow, hosts redirect, cron persistence, sudo alias, SSH key, ld.so.preload, early PAM permit, sysctl overrides, LightDM/dconf, core dump and Firefox profile changes.
- [Ripper1004 Linux test runner](https://github.com/Ripper1004/CyberPatriot-Toolkit/tree/main/tests/linux) — test matrix includes Debian 12, Ubuntu and Mint containers; containers cannot validate systemd/firewall/kernel runtime behavior.
- [Minagera CyberPatriot Linux checklist](https://github.com/Minagera/CyberPatriot/tree/main/CyberPatriot/Checklists/Linux) and [chessischess Finals checklist](https://github.com/chessischess/cyberpatriot-checklist/blob/master/Linux_Checklist.md) — community topic inventories; not official scoring keys.
- [Linux Mint documentation](https://linuxmint-user-guide.readthedocs.io/) · [Linux Mint documentation downloads](https://linuxmint.com/documentation.php) · [Ubuntu security documentation](https://documentation.ubuntu.com/security/).

Niche checks are inspection leads, not confirmed flaws in every Mint image. No per-fix score values or guaranteed 100-point outcome are claimed.

