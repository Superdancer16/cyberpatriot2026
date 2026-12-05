# Linux Mint — State Round guide: fix, verify, score, move on

**For Mint 20/21/22 Cinnamon-family images.** Confirm the actual release, Ubuntu base, desktop (Cinnamon/MATE/Xfce), display manager and installed services first. Mint uses Ubuntu packages, but Mint-specific GUI controls, Update Manager, Flatpak and LightDM behavior matter.

**No guide can promise 100 points.** The image README, scoring report, forensic questions and required services are authoritative. Public practice fixtures show recurring planted issues, but hidden scoring checks vary. Do not blindly apply every hardening setting.

Use the [80-task tracker](Checklists/linux-mint-checklist.md). For each applicable task: **fix one confirmed issue → verify → refresh score → record change → move on**. Mark N/A only when genuinely absent/unrequired. If score or functionality drops, reverse the last change rather than rerunning completed sections.

## Start here

> 🟦 **CHECK** = inspect · 🟨 **FIX** = smallest confirmed change · 🟩 **VERIFY** = test actual behavior · 🟥 **STOP** = protect recovery and evidence.



- Read the README; record exact authorized users/admins, required apps/services/ports, prohibited software/media and protected credentials.
- Answer forensic questions before deleting accounts/files, rotating passwords, upgrading packages or clearing logs. Use [Linux forensics](../forensics.md).
- Open the Scoring Report; record starting score/time. Use a permitted VM snapshot/recovery console if available.
- Open Terminal (Ctrl+Alt+T). Commands are individual commands; replace uppercase placeholders. Do not paste a whole section without reading it.
- Identify release/base, desktop and admin access:

~~~bash
cat /etc/os-release
lsb_release -a 2>/dev/null
inxi -S 2>/dev/null
systemctl status display-manager --no-pager
id
sudo -v
~~~

- Make one protected config backup:

~~~bash
sudo install -d -m 700 /root/cp-backup
sudo cp -an /etc /root/cp-backup/etc
sudo test -d /root/cp-backup/etc
~~~

Keep it private. Database data, home files and credentials need separate backups. Never overwrite the original backup.

## Core pass — D01–D39

> 🟦 CHECK = inspect · 🟨 FIX = repair only confirmed issues · 🟩 VERIFY = test actual behavior · 🟥 STOP = preserve evidence and recovery access.

**Work in category order.** Desktop-only checks apply only to the installed desktop; required-service checks apply only when listed in the image README.

## 01 · Preparation and evidence

<a id="d01"></a>
### D01 — README, forensics and baseline

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Record users, required roles/ports, prohibited items, protected settings, starting score and forensic dependencies. Preserve evidence before remediation.
🟩 **VERIFY — Done:** requirements list and forensic answers are saved; no evidence-dependent deletion remains.

<a id="d02"></a>
### D02 — Identify Mint edition and recovery path

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
cat /etc/os-release
inxi -S 2>/dev/null
systemctl status display-manager --no-pager
id
sudo -v
~~~
Confirm Mint version and Ubuntu base (for example Jammy or Noble), desktop and actual display manager. Keep a root-capable console open. Mint commonly uses LightDM; do not assume GDM.
🟩 **VERIFY — Done:** correct release and admin recovery are known.

## 02 · Accounts, groups and administrator access

<a id="d03"></a>
### D03 — Enumerate every account, including low-UID shells

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
getent passwd
awk -F: '$3==0 {print $1,$3,$6,$7}' /etc/passwd
awk -F: '$3<1000 && $7 !~ /(nologin|false|sync)$/ {print $1,$3,$7}' /etc/passwd
~~~
Normally only root has UID 0. A low UID with interactive shell is a lead, not proof; compare every entry with README and installed services.
🟩 **VERIFY — Done:** unauthorized identities are identified without deleting evidence.

<a id="d04"></a>
### D04 — Reconcile authorized users and missing accounts

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Use **Menu → Administration → Users and Groups** or create a required user with the account-management GUI. Terminal alternative: sudo adduser USER. Contain a confirmed unauthorized human account reversibly with sudo usermod --expiredate 1970-01-02 USER; remove only if explicitly required and evidence is preserved.
🟩 **VERIFY — Done:** exact account list matches README; required accounts can log in.

<a id="d05"></a>
### D05 — Check duplicate UID/GID and shadowed identities

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
awk -F: '{print $3}' /etc/passwd | sort -n | uniq -d
awk -F: '{print $3}' /etc/group | sort -n | uniq -d
getent passwd
getent group
~~~
Investigate duplicate UIDs/GIDs, duplicate names, unexpected home paths and service accounts with login shells. Do not change numeric IDs until file ownership impact is understood.
🟩 **VERIFY — Done:** each duplicate is resolved or documented as intentional.

<a id="d06"></a>
### D06 — Reconcile sudo and administrator group

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
getent group sudo
getent group adm
sudo visudo -c
sudo grep -RnsE 'NOPASSWD|!authenticate|SETENV|ALL=' /etc/sudoers /etc/sudoers.d 2>/dev/null
~~~
Use **Users and Groups → Account type** for GUI admins. Remove only unauthorized sudo/adm membership or rules; keep README admins. adm may read logs.
🟩 **VERIFY — Done:** id USER and sudo -l -U USER show intended rights; visudo -c passes.

<a id="d07"></a>
### D07 — Audit powerful groups and polkit

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
for g in root shadow disk sudo adm docker lxd libvirt sambashare; do getent group "$g"; done
sudo find /etc/polkit-1/rules.d /etc/polkit-1/localauthority -type f -ls 2>/dev/null
~~~
Compare membership and local polkit grants with README. Docker/LXD/libvirt groups can grant powerful host control. Remove only unauthorized membership/rule; preserve required VM, container, desktop and share functionality.
🟩 **VERIFY — Done:** privileged access is limited to approved identities.

<a id="d08"></a>
### D08 — Empty, locked and expired password states

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo passwd -Sa
sudo awk -F: '$2=="" {print $1}' /etc/shadow
sudo chage -l USER
~~~
Check NP, empty hashes, expired accounts and locked states. Give required human users strong unique passwords; lock/expire only unauthorized accounts. Password lock does not necessarily block SSH keys or existing sessions.
🟩 **VERIFY — Done:** no prohibited empty-password login remains; required accounts remain usable.

<a id="d09"></a>
### D09 — Root account policy

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo passwd -S root
~~~
Mint commonly locks direct root password login, but verify the image. If README permits and an approved sudo admin works, lock with sudo passwd -l root. Do not lock root if it is the only recovery route or README requires it.
🟩 **VERIFY — Done:** root access matches policy and an authorized admin can still elevate.

## 03 · Password policy and authentication

<a id="d10"></a>
### D10 — Password aging defaults and existing users

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Set README values in /etc/login.defs (PASS_MAX_DAYS, PASS_MIN_DAYS, PASS_WARN_AGE) and apply to each appropriate human account with sudo chage -M MAX -m MIN -W WARN USER. Defaults affect new accounts only; do not age service accounts indiscriminately.
🟩 **VERIFY — Done:** grep of PASS_ settings and sudo chage -l USER agree with policy.

<a id="d11"></a>
### D11 — Password quality

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Install libpam-pwquality only if needed. Inspect /etc/security/pwquality.conf, its drop-ins and active /etc/pam.d/common-password. Typical fields: minlen, ucredit, lcredit, dcredit, ocredit, difok, maxrepeat, usercheck, dictcheck. Set only README-required values; -1 means at least one of that class.
🟩 **VERIFY — Done:** a controlled weak-password test is rejected and an approved strong password change succeeds.

<a id="d12"></a>
### D12 — Password history and PAM order

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-password
sudo grep -RnsE 'pam_pwhistory|pam_unix|pam_pwquality' /etc/pam.d
~~~
Use installed pam_pwhistory and the supported pam-auth-update profile where available. Do not use obsolete pam_unix remember recipes or duplicate modules. Keep quality → history → password storage order and use_authtok semantics.
🟩 **VERIFY — Done:** password history works on an ordinary test account; no PAM parse/login failure.

<a id="d13"></a>
### D13 — Failed-login lockout and empty-password bypass

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth
sudo grep -RnsE 'pam_faillock|pam_tally|nullok|pam_permit' /etc/pam.d
~~~
Inspect the actual PAM stack. Remove nullok when empty passwords are prohibited; pam_permit can be legitimate at the end but an early sufficient/permit bypass is dangerous. Configure supported pam_faillock only with a recovery console and test; faillock.conf alone may not enable it. Do not lock the active administrator.
🟩 **VERIFY — Done:** one controlled failed login is recorded and valid login still works.

## 🔐 Exact password-policy procedure — Linux Mint

Use the values in the competition README. If none are stated, do not assume a universal scoring threshold.

### 1. Change an account password
**GUI:** Menu → Administration → Users and Groups → Unlock → select the exact user → Password → enter the new password twice → confirm.  
**Terminal:** `sudo passwd USER`. Passwords entered at the prompt are hidden; never place them in commands or notes.

**Verify:** `sudo passwd -S USER` shows the intended account state. Test a fresh login if safe.

### 2. Set password aging
1. Open Terminal with **Ctrl+Alt+T**.
2. Run `sudo nano /etc/login.defs`.
3. Press **Ctrl+W** and search `PASS_MAX_DAYS`; set the README value.
4. Repeat for `PASS_MIN_DAYS` and `PASS_WARN_AGE`.
5. Save **Ctrl+O → Enter**, exit **Ctrl+X**.
6. Apply to each existing human account:

~~~bash
sudo chage -M MAX_DAYS -m MIN_DAYS -W WARN_DAYS USER
sudo chage -l USER
~~~

The file sets defaults for new accounts; chage updates existing accounts. Do not age service accounts indiscriminately.

### 3. Configure password quality
1. Open **Menu → Administration → Software Manager**.
2. Search for **libpam-pwquality** and install it, or use `sudo apt install libpam-pwquality`.
3. Run `sudo nano /etc/security/pwquality.conf`.
4. Set the README-required values for minlen, ucredit, lcredit, dcredit, ocredit, difok, maxrepeat, usercheck and dictcheck. A credit of -1 requires at least one character of that class.
5. Check whether PAM already loads it:

~~~bash
grep -n 'pam_pwquality' /etc/pam.d/common-password
~~~

If absent, run `sudo pam-auth-update`, select the password-quality profile if offered, preserve other enabled profiles, Tab to <OK>, Enter. Recheck the file. Do not add a duplicate module line.

**Verify:** use a disposable ordinary account to test that a weak password is rejected and a strong one succeeds.

### 4. Configure password history
Inspect `/etc/pam.d/common-password`. Use the installed pam_pwhistory module once, after pwquality and before pam_unix, passing the same token with use_authtok. Do not copy obsolete pam_unix remember recipes or duplicate modules. Use pam-auth-update when the installed profile manages the stack.

**Verify:** on a disposable ordinary account, attempt to reuse a prior password and confirm rejection; then confirm a new password succeeds.

### 5. Configure failed-login lockout
Keep a root-capable console open. Inspect `/etc/pam.d/common-auth` and `/etc/security/faillock.conf`; the policy file alone may not activate the module. Use the module/control-flow supported by the installed Mint/Ubuntu base. Do not paste a Debian-specific PAM stack blindly.

**Verify:** make one controlled failed attempt on a disposable ordinary account, inspect the tally, authenticate correctly and confirm recovery. Never deliberately lock the active administrator.

> 🟥 **STOP:** PAM edits can prevent all logins. Keep the recovery console and an existing administrator session open until a second successful login is tested. If authentication fails, restore only the changed PAM file from the backup.

<a id="d61"></a>
### D61 — su access and PAM group restriction

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo grep -Rns 'pam_wheel' /etc/pam.d/su /etc/pam.d 2>/dev/null
getent group sudo
~~~

🟨 **FIX**

Inspect /etc/pam.d/su and pam_wheel.so. Restrict su only if the image policy requires it; test an approved admin and an ordinary user separately.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d64"></a>
### D64 — root console and securetty policy

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo cat /etc/securetty 2>/dev/null
sudo grep -Rns 'pam_securetty' /etc/pam.d 2>/dev/null
~~~

🟨 **FIX**

Inspect /etc/securetty and pam_securetty references. Preserve VM console recovery; this does not control SSH authentication.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d65"></a>
### D65 — default umask and inherited ACLs

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
grep -RnsE 'umask|UMASK' /etc/login.defs /etc/profile /etc/profile.d /etc/bash.bashrc 2>/dev/null
~~~

🟨 **FIX**

Inspect /etc/login.defs, /etc/profile, /etc/profile.d and shell rc files. Set only required default umask; test new file and directory permissions in a fresh session.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

## 04 · Updates, applications, games and media

<a id="d14"></a>
### D14 — Signed APT sources and repository trust

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
apt-cache policy
sudo grep -RnsE '^(deb |Types:|URIs:|Suites:|Components:|Signed-By:|Trusted:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
sudo grep -RnsE 'AllowUnauthenticated|AllowInsecure|Pre-Invoke|Post-Invoke|Proxy' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
~~~
Mint uses Ubuntu base repositories plus Mint's own repository; suites must match installed base. Preserve Mint repositories and required PPAs; remove confirmed untrusted sources/trust bypasses only. Do not replace Mint sources with generic Debian sources.
🟩 **VERIFY — Done:** APT uses intended signed repositories and no unexplained hooks/pins.

<a id="d15"></a>
### D15 — Update packages and held packages

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo apt update
apt-mark showhold
apt -s upgrade
~~~
Resolve signature/network errors first. Review proposed removals; install updates with sudo apt upgrade when safe. Investigate each held package before unholding it. Do not use blind full-upgrade or autoremove.
🟩 **VERIFY — Done:** updates complete and no unexplained required package remains held.

<a id="d16"></a>
### D16 — Automatic security updates and Update Manager

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Use **Menu → Administration → Update Manager → Edit → Preferences → Automation** (labels vary by Mint release) to inspect automation. Verify unattended-upgrades and 20auto-upgrades if that is the chosen mechanism. Mint Update Manager and Ubuntu unattended-upgrades are not interchangeable; do not enable conflicting policies blindly.
🟩 **VERIFY — Done:** required update policy is active and Update Manager still opens.

<a id="d17"></a>
### D17 — Flatpak, APT and app inventory

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemctl status display-manager --no-pager
sudo grep -RnsE 'autologin-user|autologin-guest|allow-guest|SeatDefaults|Seat:\\*' /etc/lightdm /etc/xdg/lightdm 2>/dev/null
lightdm --show-config 2>/dev/null
~~~
Mint Cinnamon commonly uses LightDM. Inspect main config, lightdm.conf.d and /etc/xdg/lightdm; legacy [SeatDefaults] and later drop-ins can override settings. Disable unauthorized autologin/guest access in the effective seat. Do not assume GDM.
🟩 **VERIFY — Done:** fresh login requires an authorized account; no unauthorized guest/autologin path remains.

<a id="d20"></a>
### D20 — Cinnamon screen lock and idle timeout

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Inspect **System Settings → Sharing** and installed remote desktop/VNC services. Use sudo ss -lntup to identify listeners. Disable only unrequired remote desktop/screen sharing; preserve README-required SSH or remote service.
🟩 **VERIFY — Done:** required remote access works; unapproved remote desktop listener is gone.

<a id="d22"></a>
### D22 — Browser and Firefox security

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Inspect Firefox about:policies, extensions, proxy, homepage and safe-browsing settings. Mint may ship Firefox through APT or another packaging path; locate actual profile prefs.js and user.js plus enterprise policies.json. Remove only unauthorized safe-browsing downgrades, forced proxy/extension or homepage changes; preserve required internal proxy.
🟩 **VERIFY — Done:** safe-browsing protections and required sites work after reopening Firefox.

<a id="d37"></a>
### D37 — Display manager, removable media and dconf

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE 'autologin-user|allow-guest|automount|automount-open|autorun-never|lock-enabled|idle-delay' /etc/lightdm /etc/xdg/lightdm /etc/dconf/db 2>/dev/null
gsettings get org.gnome.desktop.media-handling automount 2>/dev/null
gsettings get org.gnome.desktop.media-handling autorun-never 2>/dev/null
~~~
Cinnamon screensaver and GNOME media schemas differ. Inspect compiled/system dconf keyfiles and LightDM drop-ins; GUI settings may be overridden. After authorized system dconf edits run sudo dconf update and relogin.
🟩 **VERIFY — Done:** effective policy, not just displayed GUI value, matches README.

<a id="d55"></a>
### D55 — Cinnamon dconf system overrides

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE 'lock-enabled|idle-delay|automount|automount-open|autorun-never|clock-show-seconds' /etc/dconf/db /etc/dconf/profile 2>/dev/null
sudo find /etc/dconf/db -type f -ls 2>/dev/null
~~~
A later keyfile can override Cinnamon GUI values. Inspect database order and lock files. After an authorized system keyfile change, run sudo dconf update and re-login.
🟩 **VERIFY — Done:** actual desktop session reflects required locked values.

<a id="d56"></a>
### D56 — LightDM legacy sections and layered config

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE 'autologin-user|allow-guest|SeatDefaults|Seat:\\*' /etc/lightdm /etc/xdg/lightdm 2>/dev/null
lightdm --show-config 2>/dev/null
~~~
Inspect [Seat:*], legacy [SeatDefaults], lightdm.conf.d and XDG drop-ins; later values can override GUI. Correct effective source, not generated output. Restart display manager only when ready to end GUI session.
🟩 **VERIFY — Done:** effective seat config requires authorized login.

<a id="d57"></a>
### D57 — Firefox profile user.js/prefs.js and enterprise policy

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find /home -type f \\( -name prefs.js -o -name user.js -o -name policies.json \\) -print 2>/dev/null
sudo grep -RnsE 'safebrowsing\\.(malware|phishing)\\.enabled|network\\.proxy|xpinstall\\.whitelist|browser\\.startup\\.homepage' /home/*/.mozilla /usr/lib/firefox/distribution /etc/firefox 2>/dev/null
~~~
user.js reapplies preferences at every start. Remove only unauthorized safe-browsing downgrades, proxy, extension or homepage overrides. Preserve approved extensions and internal proxy.
🟩 **VERIFY — Done:** effective safe-browsing and proxy policy persists after browser restart.

<a id="d60"></a>
### D60 — Timeshift snapshot schedule and target

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
command -v timeshift && sudo timeshift --list
systemctl list-timers --all | grep -i timeshift
~~~

🟨 **FIX**

Inspect sudo Defaults and journal/auth logs. Remove only unauthorized logging/timestamp/environment overrides. Verify a test sudo event is logged.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d66"></a>
### D66 — home dotfiles, symlinks and permissions

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo find /home -maxdepth 3 -type f \( -name '.profile' -o -name '.bashrc' -o -path '*/.config/autostart/*' -o -path '*/.ssh/*' \) -ls 2>/dev/null
~~~

🟨 **FIX**

Inspect hidden home files, symlink targets, .ssh, .config/autostart, .profile and .bashrc. Remove only confirmed unauthorized startup commands or writable paths.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d67"></a>
### D67 — X11/Xorg local display exposure

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Listen|TCPListen|X11Forwarding' /etc/X11 /etc/ssh 2>/dev/null
sudo ss -lntup
~~~

🟨 **FIX**

Inspect Xorg listening options, Xauthority ownership and remote desktop services. Disable network display only if not required; test a new local desktop session.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d70"></a>
### D70 — USB/udisks authorization and automount rules

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
systemctl status udisks2 --no-pager
sudo find /etc/udev/rules.d /etc/polkit-1/rules.d -type f -ls 2>/dev/null
~~~

🟨 **FIX**

Inspect udisks2, polkit and udev rules. Disable autorun/automount only when required; do not block keyboard, storage or forensic media.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

## 06 · Services and network access

<a id="d23"></a>
### D23 — Listening ports and unauthorized services

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo ufw status verbose
sudo ufw status numbered
sudo nft list ruleset
~~~
Mint may have UFW installed but inactive. Determine existing firewall owner. Add required inbound allowances before enabling default deny; include correct SSH port, web, DNS TCP+UDP, FTP passive range, SMB, DHCP or database only when README requires. Enable UFW only if it is the chosen manager.
🟩 **VERIFY — Done:** persistent policy active, required clients succeed, prohibited inbound path is blocked.

<a id="d40"></a>
### D40 — SSH authorized keys, forced commands and startup hooks

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find /root /home -type f \\( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -name environment \\) -ls 2>/dev/null
sudo grep -RnsE '^(command=|from=|environment=|permitopen=|permitlisten=)' /root/.ssh /home/*/.ssh 2>/dev/null
~~~
Review every key, option, .ssh/rc, owner and mode. Remove only unauthorized entries; preserve approved key restrictions and service accounts.
🟩 **VERIFY — Done:** only approved SSH keys and commands remain; fresh key login works.

<a id="d41"></a>
### D41 — Legacy inetd/xinetd and socket activation

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemctl list-sockets --all
systemctl list-unit-files | grep -Ei 'inetd|xinetd|telnet|rsh|rexec|rlogin'
dpkg-query -W openbsd-inetd xinetd telnetd rsh-server 2>/dev/null
~~~
Inspect inetd/xinetd config and socket units; disable only prohibited remote-login services. A service can be socket-activated while its daemon is idle.
🟩 **VERIFY — Done:** no unauthorized legacy listener or activation path remains.

<a id="d42"></a>
### D42 — NFS exports and RPC

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemctl status cups cups-browsed --no-pager
sudo grep -RnsE '^(Listen|Port|Browsing|WebInterface|Allow|Deny|DefaultAuthType)' /etc/cups 2>/dev/null
sudo ss -lntup | grep ':631'
~~~
Disable only if printing is not required. If required, restrict admin and browse access to authorized clients. Verify actual print queue and client operation.
🟩 **VERIFY — Done:** required printing works; unapproved remote administration is blocked.

<a id="d44"></a>
### D44 — Avahi/mDNS, Bluetooth and SSDP discovery

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'
sudo ss -lntup | grep -E ':(5353|1900)\\b'
~~~
Check .local, Bluetooth, modem and Windows discovery requirements. Disable only unneeded daemon or constrain interfaces. Multicast discovery is not inherently malicious.
🟩 **VERIFY — Done:** only required discovery traffic remains.

<a id="d45"></a>
### D45 — Docker/LXD/libvirt sockets and groups

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
getent group docker lxd incus libvirt kvm
sudo ss -lxnp | grep -Ei 'docker|containerd|podman|lxd|libvirt'
sudo find /run /var/run -type s -ls 2>/dev/null | grep -Ei 'docker|podman|lxd|libvirt'
~~~
These groups/sockets can grant powerful host control. Remove unauthorized membership/exposure, but preserve required VM/container workloads.
🟩 **VERIFY — Done:** only approved operators control privileged sockets.

<a id="d58"></a>
### D58 — NetworkManager profiles and resolver symlink

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
readlink -f /etc/resolv.conf
nmcli connection show --active
nmcli -f NAME,UUID,TYPE,DEVICE connection show
sudo grep -RnsE 'dns=|ignore-auto-dns|ipv4.dns|ipv6.dns|never-default' /etc/NetworkManager /etc/NetworkManager/system-connections 2>/dev/null
~~~
Inspect active profile, per-link DNS, search domains and split-DNS. Preserve managed symlink and internal DNS. Do not publish secrets from connection profiles.
🟩 **VERIFY — Done:** correct DNS server resolves required internal/external names; network remains connected.

<a id="d68"></a>
### D68 — D-Bus service policy and activation files

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo find /etc/dbus-1 /usr/share/dbus-1 -type f -ls 2>/dev/null
systemctl list-unit-files | grep -i dbus
~~~

🟨 **FIX**

Inspect D-Bus service files, policy XML and systemd activation units. Verify package ownership and writable parents; remove only confirmed unauthorized activation or permissive policy.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d69"></a>
### D69 — NTP/time synchronization configuration

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
timedatectl
systemctl status systemd-timesyncd chrony ntp --no-pager 2>/dev/null
~~~

🟨 **FIX**

Inspect timedatectl, timesyncd, chrony/ntp units and configured servers. Remove unauthorized time sources only; preserve time sync needed for certificates and logs.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d76"></a>
### D76 — NetworkManager autoconnect and stored secrets

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
nmcli -f NAME,UUID,TYPE,AUTOCONNECT,DEVICE connection show 2>/dev/null
nmcli connection show --active 2>/dev/null
~~~

🟨 **FIX**

Inspect NetworkManager profiles, autoconnect, DNS routes and secret flags without printing passwords. Remove unauthorized profiles; preserve active competition connectivity.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d77"></a>
### D77 — IPv6 firewall parity and exposed listeners

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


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

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

## 07 · Permissions and executable integrity

<a id="d25"></a>
### D25 — Sensitive system-file permissions and ACLs

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo stat -c '%a %U:%G %n' /etc/passwd /etc/group /etc/shadow /etc/gshadow /etc/sudoers /root /tmp /var/tmp
sudo getfacl -p /etc/shadow /etc/gshadow /etc/sudoers
~~~
Typical secure values: passwd/group 644; shadow/gshadow 640 or stricter; sudoers 440; root home 700; /tmp and /var/tmp 1777. Repair only confirmed bad ownership/mode/ACL; do not clear every ACL.
🟩 **VERIFY — Done:** access matches intended policy and visudo -c passes.

<a id="d26"></a>
### D26 — World-writable files and parent directories

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find /etc /usr /usr/local /opt /var/www -xdev -type f -perm -0002 -ls 2>/dev/null
sudo find /etc /usr/local /opt -xdev -type d -perm -0002 -ls 2>/dev/null
~~~
Inspect ownership, package, ACL and parent path with namei -l. Remove only unauthorized write permission; some shared service directories are intentionally writable.
🟩 **VERIFY — Done:** no untrusted user can replace a root-executed config/script.

<a id="d27"></a>
### D27 — SUID/SGID and file capabilities

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find / -xdev -type f -perm /6000 -ls 2>/dev/null
sudo find / -xdev -type f -exec getcap {} + 2>/dev/null
~~~
Compare against package ownership and known-good expectations. SUID find or shell is high risk; do not strip legitimate passwd/sudo helpers. Remove only confirmed planted bits/capabilities.
🟩 **VERIFY — Done:** unauthorized privilege bits/caps removed; required programs work.

<a id="d28"></a>
### D28 — Unowned files and package integrity

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find /etc /usr /usr/local /opt -xdev \\( -nouser -o -nogroup \\) -ls 2>/dev/null
dpkg -V 2>/dev/null | head -100
dpkg-divert --list
~~~
Unowned local files can be legitimate. Verify owner/hash/package; reinstall only a confirmed modified package after APT trust is fixed. Inspect diversions before restoring binaries.
🟩 **VERIFY — Done:** confirmed tampering is repaired; required local apps/config remain intact.

<a id="d29"></a>
### D29 — Immutable and append-only file attributes

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo lsattr -a /etc/passwd /etc/shadow /etc/sudoers /etc/hosts 2>/dev/null
sudo find /etc /usr/local /opt -xdev -type f -exec lsattr -d {} + 2>/dev/null | grep -E '(^| )[-a-zA-Z]*[ia]'
~~~
Investigate unexpected i/a attributes that prevent legitimate repair or conceal persistence. Do not remove attributes globally; record and change only confirmed unauthorized flags.
🟩 **VERIFY — Done:** protected files can be maintained by authorized admins; intentional immutable settings remain.

<a id="d46"></a>
### D46 — Sudo plugins, environment and writable include paths

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE '^(Defaults|Plugin|Path|SetEnv|env_keep|secure_path|exempt_group)' /etc/sudoers /etc/sudoers.d /etc/sudo.conf 2>/dev/null
sudo find /etc/sudoers.d -type f -printf '%m %u:%g %p\\n'
sudo visudo -c
~~~
Inspect env_keep, SETENV, plugin paths, secure_path and parent directories. Repair only untrusted writable paths or unauthorized overrides.
🟩 **VERIFY — Done:** sudo policy and plugin paths are root-controlled; syntax and admin access pass.

<a id="d47"></a>
### D47 — Dynamic-loader preload and shared-library search path

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo cat /etc/ld.so.preload 2>/dev/null
sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d 2>/dev/null
sudo find /etc/ld.so.conf.d /usr/local/lib /usr/local/lib64 -type f -perm /0022 -ls 2>/dev/null
~~~
Trace preload libraries and writable paths to package ownership. Remove confirmed injected entries, then sudo ldconfig. Do not delete normal vendor libraries.
🟩 **VERIFY — Done:** privileged processes no longer load an untrusted library; apps still launch.

<a id="d48"></a>
### D48 — Logrotate root-executed hooks

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE 'prerotate|postrotate|firstaction|lastaction|su |create' /etc/logrotate.conf /etc/logrotate.d 2>/dev/null
sudo find /etc/logrotate.conf /etc/logrotate.d -type f -perm /0022 -ls 2>/dev/null
sudo logrotate --debug /etc/logrotate.conf
~~~
Inspect root-executed hooks and referenced scripts; repair untrusted ownership/writes. Debug mode does not rotate logs.
🟩 **VERIFY — Done:** hooks are expected and protected; syntax validates.

<a id="d72"></a>
### D72 — alternatives and command resolution integrity

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
update-alternatives --get-selections | head -80
builtin type -a sudo apt passwd ls
~~~

🟨 **FIX**

Inspect update-alternatives selections, critical command paths and symlink targets. Investigate unexpected alternatives or user-writable target directories.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d78"></a>
### D78 — package ownership of startup/executable files

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
dpkg -S /path/to/suspicious-file 2>/dev/null
stat /path/to/suspicious-file
sha256sum /path/to/suspicious-file
~~~

🟨 **FIX**

For suspicious files, check dpkg -S, stat, sha256sum and parent permissions. Reinstall a confirmed modified packaged file only after repository trust is fixed.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

## 08 · Persistence, logging and boot security

<a id="d30"></a>
### D30 — Cron and at persistence

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemd-delta
systemctl list-unit-files --type=service --type=timer --type=socket --state=enabled
systemctl list-timers --all
sudo ls -l /var/lib/systemd/linger
~~~
Inspect systemctl cat UNIT, drop-ins, ExecStart, environment files and user units. Check user managers for relevant accounts. Disable only confirmed malicious triggers; retain required units.
🟩 **VERIFY — Done:** persistence trigger and payload are removed; no required service lost.

<a id="d32"></a>
### D32 — Shell startup, aliases and PATH hijacking

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo grep -RnsE 'alias sudo|LD_PRELOAD|LD_LIBRARY_PATH|PATH=|BASH_ENV|curl.*bash|wget.*sh' /etc/profile /etc/profile.d /etc/bash.bashrc /home/*/.bashrc /home/*/.profile /root/.bashrc 2>/dev/null
builtin type -a sudo apt passwd ls
~~~
Inspect user/system startup files and privileged command paths. Remove confirmed malicious aliases/functions/exports; normal ~/.local/bin is not inherently malicious. Check PATH directories for user-writable parents.
🟩 **VERIFY — Done:** fresh terminal resolves commands to trusted binaries and no unauthorized startup command runs.

<a id="d33"></a>
### D33 — Hosts, DNS and NetworkManager overrides

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo sysctl --system
sysctl kernel.randomize_va_space net.ipv4.tcp_syncookies net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.conf.all.send_redirects
sudo grep -RnsE 'randomize_va_space|tcp_syncookies|ip_forward|accept_redirects|send_redirects|accept_source_route' /etc/sysctl.conf /etc/sysctl.d /usr/lib/sysctl.d 2>/dev/null
~~~
Inspect later overrides and actual interface values. ASLR normally 2, TCP syncookies 1. Disable forwarding/redirects only if this Mint host is not a required router/VPN/container gateway. Keep IPv6 functional.
🟩 **VERIFY — Done:** effective values match role and connectivity.

<a id="d35"></a>
### D35 — Logging, rsyslog and audit trail

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemctl status systemd-journald rsyslog auditd --no-pager
sudo journalctl -b -n 50 --no-pager
sudo grep -RnsE '/dev/null|stop|discard|rotate|size' /etc/rsyslog.conf /etc/rsyslog.d /etc/systemd/journald.conf* 2>/dev/null
~~~
Mint may use journald plus rsyslog; do not assume auth.log exists. Inspect log forwarding, discard rules, retention and logrotate. Preserve evidence; test a fresh event with logger and read it back.
🟩 **VERIFY — Done:** fresh authentication/system event is retained; required logs/audit still work.

<a id="d36"></a>
### D36 — AppArmor and kernel boot arguments

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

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

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
ulimit -Hc
sudo grep -Rns 'core' /etc/security/limits.conf /etc/security/limits.d /etc/systemd/coredump.conf* 2>/dev/null
systemctl status ctrl-alt-del.target --no-pager
~~~
If required, set core limits through PAM limits and systemd-coredump's actual config; test a fresh login. Inspect Ctrl+Alt+Del target/desktop keybinding before changing; do not disable expected reboot/recovery behavior without policy.
🟩 **VERIFY — Done:** required core-dump and emergency-key behavior is understood and verified.

<a id="d49"></a>
### D49 — systemd generators, tmpfiles and sysusers

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
systemd-delta
sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null
~~~
Inspect local generators/rules that create services, files, directories or accounts. Verify package ownership and effective config; remove only confirmed unauthorized rules.
🟩 **VERIFY — Done:** no unexpected boot-time creation/persistence remains.

<a id="d50"></a>
### D50 — Initramfs and legacy init scripts

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
sudo find /etc/initramfs-tools/hooks /etc/initramfs-tools/scripts /etc/init.d /etc/rc*.d -type f -ls 2>/dev/null
sudo grep -RnsE '(curl|wget|nc |bash -c|sh -c|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null
~~~
Trace unusual hooks to package and target; initramfs code can run before root filesystem. Remove only confirmed malicious persistence. Rebuild initramfs only after a legitimate verified change.
🟩 **VERIFY — Done:** early-boot hooks are trusted; storage/network boot still works.

<a id="d51"></a>
### D51 — GRUB boot arguments and recovery entry exposure

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
cat /proc/cmdline
sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_TIMEOUT|GRUB_DISABLE_RECOVERY' /etc/default/grub /etc/default/grub.d 2>/dev/null
~~~
Investigate unauthorized init=/bin/sh, single, debug and recovery changes. Preserve authorized recovery; a GRUB password is not disk encryption. Edit source config then sudo update-grub only for a confirmed issue.
🟩 **VERIFY — Done:** boot arguments and recovery paths are intentional.

<a id="d52"></a>
### D52 — Modprobe/module loading overrides

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
lsmod
sudo grep -RnsE '^[[:space:]]*(install|blacklist|options|remove)' /etc/modprobe.d /usr/lib/modprobe.d 2>/dev/null
sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null
~~~
Inspect shell commands in module install/remove directives, unexpected blacklists and untrusted module paths. Preserve storage/network/virtualization drivers.
🟩 **VERIFY — Done:** required modules load; no unauthorized module hook remains.

<a id="d53"></a>
### D53 — Mount options and fstab

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo grep -vE '^[[:space:]]*(#|$)' /etc/fstab
~~~
Review /tmp, /var/tmp, /dev/shm and /home for nodev, nosuid and compatible noexec. Do not impose noexec on app upload or execution paths without testing. Preserve boot mount order.
🟩 **VERIFY — Done:** writable mounts are appropriately constrained; apps and boot still work.

<a id="d54"></a>
### D54 — Temporary directories, sticky bits and payloads

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

~~~bash
stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm
sudo find /tmp /var/tmp /dev/shm -xdev -type f -perm /111 -ls 2>/dev/null
~~~
Shared temp dirs commonly require 1777. Investigate executable payloads, timestamps, hashes and launch triggers; do not empty active temporary directories.
🟩 **VERIFY — Done:** sticky bits correct; confirmed payload and persistence handled.

<a id="d62"></a>
### D62 — cron allow/deny controls

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo ls -la /etc/cron.allow /etc/cron.deny /etc/cron.d 2>/dev/null
sudo crontab -l
~~~

🟨 **FIX**

Inspect /etc/cron.allow, /etc/cron.deny, every user crontab and cron file permissions. Remove unauthorized jobs; preserve required maintenance.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d63"></a>
### D63 — at job access controls

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo ls -la /etc/at.allow /etc/at.deny 2>/dev/null
sudo atq
~~~

🟨 **FIX**

Inspect /etc/at.allow, /etc/at.deny and atq. Remove unauthorized queued jobs and verify approved scheduling remains possible.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d71"></a>
### D71 — APT/dpkg maintainer scripts and package hooks

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Pre-Invoke|Post-Invoke|DPkg::|APT::' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
dpkg-divert --list
~~~

🟨 **FIX**

Inspect APT hooks and locally added dpkg triggers. Correlate with package ownership and logs; do not edit vendor maintainer scripts without evidence.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d73"></a>
### D73 — kernel Secure Boot and module-signing state

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
mokutil --sb-state 2>/dev/null
cat /sys/kernel/security/lockdown 2>/dev/null
journalctl -k -b | grep -i 'module verification' | tail -20
~~~

🟨 **FIX**

Inspect Secure Boot state, kernel logs and module signature enforcement. Record VM/firmware capability; do not toggle Secure Boot or remove drivers during the round.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d74"></a>
### D74 — auditd rules and watch coverage

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo auditctl -s 2>/dev/null
sudo auditctl -l 2>/dev/null
sudo ls -la /etc/audit/rules.d 2>/dev/null
~~~

🟨 **FIX**

Inspect auditctl status/rules and /etc/audit/rules.d. Restore only required rules, validate with augenrules --check, load and verify a test event.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d75"></a>
### D75 — remote log forwarding and journal retention

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


🟦 **CHECK**

~~~bash
sudo grep -RnsE 'Storage=|ForwardToSyslog|omfwd|@@|@' /etc/systemd/journald.conf* /etc/rsyslog.conf /etc/rsyslog.d 2>/dev/null
~~~

🟨 **FIX**

Inspect journald storage/forwarding and rsyslog destinations. Remove unauthorized forwarding destinations but preserve required central logging; verify fresh events remain.

🟩 **VERIFY**

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

<a id="d79"></a>
### D79 — final fresh-session and reboot persistence test

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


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

Test the relevant fresh login, scheduled task, service, client or policy. Refresh the Scoring Report and record the score delta. Preserve required functionality; mark N/A only when the feature is genuinely absent or not required.

## 09 · Final verification

<a id="d39"></a>
### D39 — Core-pass checkpoint

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.

Refresh score and list only unresolved D01–D38 issues. Retest required services and admin login. Do not repeat completed sweeps.
🟩 **VERIFY — Done:** score/time recorded; remaining findings have a specific next check.

## Niche Mint checks — D40–D59

<a id="d80"></a>
### D80 — Final unresolved-only pass

🟦 **CHECK — Find it:** Run the inspection commands and open the exact configuration paths in this task. Compare the effective setting with the README and required service role.

🟨 **FIX — Do this:** Apply only the repair that matches a confirmed finding. Back up the exact file first; do not apply example settings blindly.


Refresh the report; revisit only unresolved findings; test fresh authorized login, sudo, DNS/network, every README-required service and its real client transaction. Check systemctl --failed and unexpected listeners. Reboot only if required and permitted, then retest affected controls. Save forensic answers and keep credentials private.

🟩 **VERIFY — Done:** no unexplained penalty or required-service failure remains. A score below 100 means investigate remaining evidence, not random hardening.
## Research sources

- [Public CyberPatriot Linux practice-image fixture](https://github.com/Ripper1004/CyberPatriot-Toolkit/blob/main/tests/linux/plant-vulns.sh) — explicitly plants a second UID-0 account, unauthorized sudo, SUID find, readable shadow, hosts redirect, cron persistence, sudo alias, SSH key, ld.so.preload, early PAM permit, sysctl overrides, LightDM/dconf, core dump and Firefox profile changes.
- [Ripper1004 Linux test runner](https://github.com/Ripper1004/CyberPatriot-Toolkit/tree/main/tests/linux) — test matrix includes Debian 12, Ubuntu and Mint containers; containers cannot validate systemd/firewall/kernel runtime behavior.
- [Minagera CyberPatriot Linux checklist](https://github.com/Minagera/CyberPatriot/tree/main/CyberPatriot/Checklists/Linux) and [chessischess Finals checklist](https://github.com/chessischess/cyberpatriot-checklist/blob/master/Linux_Checklist.md) — community topic inventories; not official scoring keys.
- [Linux Mint documentation](https://linuxmint-user-guide.readthedocs.io/) · [Linux Mint documentation downloads](https://linuxmint.com/documentation.php) · [Ubuntu security documentation](https://documentation.ubuntu.com/security/).

Niche checks are inspection leads, not confirmed flaws in every Mint image. No per-fix score values or guaranteed 100-point outcome are claimed.

