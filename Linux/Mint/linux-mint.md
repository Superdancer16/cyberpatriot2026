# Linux Mint — beginner four-hour guide

**Start with the timed route below. Make one change, verify it, refresh the Scoring Report, then continue.** This guide prioritizes common account, password, software, firewall and persistence problems. Only the image README and actual Scoring Report determine points; no checklist can promise a maximum score.

Use the [four-hour tracker](Checklists/linux-mint-checklist.md). These instructions target Ubuntu-based Mint 21/22 and Cinnamon. Identify the installed edition in D02; LMDE follows its Debian base, and MATE/Xfce use their own desktop settings. Do not change the OS release during a round.

## Four-hour route

| Elapsed time | Do these checks | Stop / move-on rule |
|---|---|---|
| 0:00–0:10 | [D01–D02: README, account/service list, recovery](#d01) | Save evidence needed before deletions. Keep a working admin session. |
| 0:10–0:45 | [D03–D09: users and privileges](#d03); [D14–D15: trust and updates](#d14) | Start updates once sources are trusted; do account work while downloads run. Use one package manager at a time. |
| 0:45–1:30 | [D10–D13: passwords, aging, history, lockout](#d10) | Finish quality/history tests before setting minimum age to 1 day. Custom PAM stack? Take the explicit skip path. |
| 1:30–1:55 | [D16–D22: prohibited apps/media and desktop](#d16) | Search once; remove exact prohibited items. |
| 1:55–2:30 | [D23–D24: services/firewall](#d23); [D40: SSH if required](#d40) | Open required ports before enabling firewall. Test required services from a client. |
| 2:30–3:10 | [D25–D32: permissions and persistence](#d25) | Fix concrete findings; do not investigate every normal package file. |
| 3:10–3:35 | [D33–D39: DNS, sysctl, logs and AppArmor](#d33) | Use the [optional cards](#optional) only for a README requirement or specific unresolved clue. |
| 3:35–4:00 | [D79–D80: final login/service/score check](#d79) | Stop introducing new policies. Resolve penalties and failed required services. |

**If stuck for five minutes:** write the exact error in the tracker and move to the next applicable check. Return after the core pass. A missing optional package is normally N/A, not a reason to install a new service.

## Copy/paste rules — read once

- Open Terminal with **Ctrl+Alt+T**; paste with **Ctrl+Shift+V**. `sudo` asks for your current administrator password; no characters appear while typing it.
- **Commands** go in Terminal. **Configuration** blocks go into the named file using `sudo nano /path`. In nano: **Ctrl+W** searches; **Ctrl+O → Enter** saves; **Ctrl+X** exits. Do not paste configuration text into Terminal.
- `ACCOUNT`, `GROUP`, `PACKAGE`, `UNIT`, `PID`, `APPROVED_SUBNET`, `CLIENT_IP`, other ALL-CAPS example names and `/exact/path` are placeholders. Replace them with the real name/path from your results before running that line. Never type `<` or `>` around a replacement. Quote paths with spaces.
- If a needed command is missing, install only its package after other package jobs finish: `getfacl/setfacl` → `acl`; `getcap/setcap` → `libcap2-bin`; `aa-status` → `apparmor`; `aa-enforce` → `apparmor-utils`; `faillock` → `libpam-modules-bin`. A missing command is not a passed check. Do not install tools for an inapplicable optional feature.
- A `#` at the start of a configuration line makes it a comment; a required setting must not start with `#`. Edit existing active settings instead of repeatedly appending duplicates.
- Run each **CHECK** first. Run **FIX** only for a mismatch. Run its **VERIFY** before continuing. `grep` with no matches is often normal; a missing file for an absent optional app is N/A.
- Before editing an existing file, preserve it outside the active configuration directory: `sudo cp -an --parents /exact/path /root/cp-backup/`. Restore that one file with `sudo cp -a /root/cp-backup/exact/path /exact/path`, then validate/reload the affected service. `-n` preserves the first copy; do not overwrite it on a later pass.
- Keep credentials, private keys, forensic answers and image-specific results off GitHub. Use only resources allowed by the current round rules. Detailed investigation and answer steps are in [the complete Mint forensics guide](forensics.md).

**Baseline rule:** README values take priority. Keep a stronger existing compatible setting when the README does not require a different value; the worked examples fill missing/weak policy rather than lowering a correct setting.

## 1 · Preparation and accounts

<a id="d01"></a>
### D01 — Read the image README and make the working list

**CHECK / DO**

Open the README and Scoring Report from the desktop. Record the starting score and fill this out privately:

| Required information | What to write |
|---|---|
| Administrators | Exact usernames allowed to use sudo |
| Standard users / groups | Exact names; users to create or remove |
| Required services | Service, port, client subnet and login method; e.g. SSH TCP 22 with passwords |
| Protected items | Accounts/passwords/files/settings the README says not to change |
| Password rules | Minimum length, complexity, history, expiration and lockout values if specified |
| Prohibited software/media | Exact programs and file types/categories |

Read the forensic questions before changing/deleting relevant files. Preserve needed evidence, then continue with hardening. Do not spend the whole first hour on a single forensic problem.

**VERIFY:** you can identify who must retain access and what must stay working without rereading the README after every command.

<a id="d02"></a>
### D02 — Identify the system and prepare recovery

**CHECK — before the first privileged command:**

~~~bash
builtin type -a sudo passwd apt ls
printf '%s\n' "$PATH"
~~~

The first resolution for each command should be a trusted system executable such as `/usr/bin/sudo` (`/bin` may be a normal merged-usr path), not a function/alias or an ordinary user's writable script. If `sudo` is an unexpected alias, run `unalias sudo`; if it is an unexpected function, run `unset -f sudo`. Repeat `builtin type -a sudo` and continue only when it resolves to the intended trusted executable. Use D32 to remove its persistent definition later. If the executable itself is untrusted/modified, do not run it; flag that binary for repair with an experienced teammate. A normal user `~/.local/bin` entry by itself is not proof of compromise.

**Then identify the image — commands**

~~~bash
cat /etc/os-release
printf '%s\n' "$XDG_CURRENT_DESKTOP"
cat /etc/X11/default-display-manager
id
sudo -v
~~~

Ubuntu-based Mint reports an Ubuntu codename such as `jammy` or `noble`. If this is **LMDE**, use the Debian-based instructions for its installed release. `lightdm` is common on Mint; do not edit GDM configuration unless GDM is actually installed/running.

**DO — commands, once**

~~~bash
sudo install -d -m 700 /root/cp-backup /root/cp-quarantine
sudo cp -an /etc /root/cp-backup/
~~~

Before PAM/sudo/firewall edits, open a second terminal, run `sudo -i`, and leave that root shell open for recovery. Perform ordinary steps in the original terminal. Do not close the recovery shell until a fresh ordinary login and fresh sudo prompt work.

**VERIFY:** `sudo -v` succeeds; the recovery terminal shows `root` when you run `whoami`. The original configuration is now under `/root/cp-backup/etc/` (including PAM, account databases and sudoers). Restore individual files only; these are configuration backups, not full-image snapshots.

<a id="d03"></a>
### D03 — Remove unauthorized human accounts

**CHECK — commands**

~~~bash
getent passwd
awk -F: '$3==0 {print $1,$3,$6,$7}' /etc/passwd
awk -F: '$3>=1000 && $3<65534 {print $1,$3,$6,$7}' /etc/passwd
getent group sudo
~~~

Compare every human account with your README list. `root` should be the only UID 0 account unless the image explicitly says otherwise. `daemon`, `www-data`, `nobody` and other package service accounts are not automatically unauthorized; low UID alone does not prove anything. Check extra login shells too, because a planted user may have a low UID.

**Before removal:** run `whoami` and read `getent passwd ACCOUNT`. Do not target your current account, an approved administrator, or a required service account. If the target UID is `0` or shared with another account, **do not use the commands below**; go to D05. Session termination is based on numeric UID and could end legitimate root/admin sessions too.

**FIX — one confirmed unauthorized human with a unique nonzero UID at a time**

~~~bash
sudo passwd -l ACCOUNT
sudo usermod --expiredate 1970-01-02 ACCOUNT
~~~

Locking a password alone does not block keys or terminate sessions. After preserving forensic files, if the task is to **remove** the unauthorized account:

~~~bash
sudo loginctl terminate-user ACCOUNT
sudo deluser ACCOUNT
~~~

Do not remove your current user, an approved administrator, `root`, or a service account. `deluser` without `--remove-home` keeps the files for separate review; leaving the login merely locked may not satisfy a remove-user scoring item.

**VERIFY — commands**

~~~bash
getent passwd ACCOUNT
getent group sudo
~~~

A removed account produces no `getent passwd` result. For an intentionally disabled account, `sudo passwd -S ACCOUNT` shows `L` and `sudo chage -l ACCOUNT` shows the account expired. Required accounts remain.

<a id="d04"></a>
### D04 — Create required users and correct group membership

**CHECK:** `id ACCOUNT` shows primary and supplementary groups; `getent group GROUP` shows the group and supplementary members.

**GUI:** Menu → Administration → **Users and Groups** → unlock. Add only missing README users; choose **Standard** or **Administrator** to match the README. Click the user's groups to change memberships. Use the commands below if the GUI is missing or hides a group.

**FIX — choose only the needed command**

~~~bash
sudo adduser ACCOUNT
sudo addgroup GROUP
sudo adduser ACCOUNT GROUP
sudo deluser ACCOUNT GROUP
~~~

The first command creates a user and prompts for a password. The second creates a group; the third adds membership; the fourth removes membership. To change a primary group only when the README requires it: `sudo usermod -g GROUP ACCOUNT`. Do not use `usermod -G` without `-a`; it can remove every other supplementary group.

**VERIFY:** run `id ACCOUNT` and `getent group GROUP` again. New group permissions take effect at the next login; do not log out your last working admin session yet.

<a id="d05"></a>
### D05 — Catch duplicate identities without breaking ownership

**CHECK — commands**

~~~bash
awk -F: '{print $3}' /etc/passwd | sort -n | uniq -d
awk -F: '{print $3}' /etc/group | sort -n | uniq -d
awk -F: '$3==0 {print $1,$3,$6,$7}' /etc/passwd
~~~

No output from the first two commands means there are no duplicate local numeric IDs. If there is a number, find its entries with `getent passwd` / `getent group`. A second UID 0 name is a priority finding; never change `root` itself.

**FIX — confirmed extra UID 0 name:** keep D02's root recovery shell open and confirm the normal `root` line remains. Do **not** run `loginctl terminate-user`, `pkill -u`, `usermod` or `deluser/userdel` against the alias; they can affect the shared UID's legitimate root sessions/files.

1. Run `sudo env EDITOR=nano vipw`; delete **only the complete line whose username is the confirmed planted alias**. Leave the `root` line and every other account unchanged. Save/exit.
2. Run `sudo env EDITOR=nano vipw -s`; delete only that alias's shadow entry if present. Leave root's shadow line unchanged.
3. If the alias is listed in local supplementary groups, use `sudo env EDITOR=nano vigr` (and `vigr -s` for matching group-shadow entries) to remove only that username from the member list. Preserve commas and the rest of each line.
4. Do not reassign/delete root-owned files or kill all UID 0 processes. Investigate any known malicious running process by its exact PID/service separately.

For nonzero duplicates or two **required** users sharing an ID, mark it for an experienced teammate: changing IDs requires correctly attributing file ownership. Do not assign arbitrary numbers or recursively chown shared files during the core pass. The distinct unwanted alias itself can be removed through a reviewed account-file edit; do not terminate the shared UID blindly.

**VERIFY:** repeat the checks; legitimate users keep their IDs and can open required files.

<a id="d06"></a>
### D06 — Correct sudo access and passwordless rules

**CHECK — commands**

~~~bash
getent group sudo
sudo visudo -c
sudo grep -RnsE 'NOPASSWD|!authenticate|SETENV|ALL[[:space:]]*=' /etc/sudoers /etc/sudoers.d
sudo -l -U ACCOUNT
~~~

Every sudo member/rule must map to an approved administrator. `adm` usually gives log access; it is not the same as sudo. A standard user with an explicit sudoers rule can elevate without belonging to `sudo`.

**FIX — membership, as required**

~~~bash
sudo deluser ACCOUNT sudo
sudo adduser ACCOUNT sudo
~~~

Run only the correct line. For a rule, back up its exact file, then use **visudo**: `sudo visudo` for the main file or `sudo visudo -f /etc/sudoers.d/FILE` for a drop-in. Remove the unauthorized rule. For an approved admin improperly using `NOPASSWD: ALL`, change it to `ALL` (password required), unless the README requires passwordless access. Keep the normal admin rule:

~~~text
%sudo ALL=(ALL:ALL) ALL
~~~

Do not delete the standard `root` rule or whole included directory. If visudo says there is a syntax error, choose to re-edit; do not force-save an error.

**VERIFY:** `sudo visudo -c` reports parsed OK. `sudo -l -U ACCOUNT` shows the intended permissions. From a **fresh approved admin terminal**, run `sudo -k` then `sudo -v`; it should prompt and succeed. From an ordinary account, sudo should be denied.

<a id="d07"></a>
### D07 — Remove unauthorized powerful-group and polkit access

**CHECK — commands**

~~~bash
getent group shadow disk docker lxd incus libvirt kvm adm sudo
sudo grep -RnsE 'polkit.Result.YES|ResultActive=yes|ResultAny=yes|ResultInactive=yes' /etc/polkit-1 2>/dev/null
~~~

`disk` can access raw disks, `shadow` exposes password hashes, and Docker/LXD/Incus operators can often gain host root. `libvirt`, `kvm` and `adm` have narrower purposes but still must match authorized duties. Do not strip package service accounts from their normal groups.

**FIX:** for an unauthorized human membership, run `sudo deluser ACCOUNT GROUP` with the actual pair. For a local polkit file, run `dpkg-query -S /exact/file` and `sudo nano /exact/file`. A broad unconditional `return polkit.Result.YES;`, or a legacy `.pkla` granting `Action=*` to all users, needs a documented purpose. After confirmation, back up and remove only that rule block; if the entire unowned file is planted, move it with `sudo mv -- /exact/file /root/cp-quarantine/`.

**VERIFY:** `id ACCOUNT` no longer shows the offending group; a normal desktop privilege action still asks for an approved admin password. Do not delete package rules under `/usr/share/polkit-1` or disable polkit.

<a id="d08"></a>
### D08 — Set allowed passwords and repair empty/expired users

**CHECK — commands**

~~~bash
sudo passwd -Sa
sudo awk -F: '$2=="" {print $1}' /etc/shadow
sudo chage -l ACCOUNT
~~~

`P` = password present; `L` = locked; `NP` = no password. Package service accounts are normally locked. An approved human with an empty password is a finding. Respect README passwords that must remain unchanged.

**FIX:** set a unique strong password interactively for each affected permitted human:

~~~bash
sudo passwd ACCOUNT
~~~

Use a password meeting D11; do not put it in a command or use one shared password for everyone. If an authorized human was improperly account-expired, set a strong password and run `sudo chage -E -1 ACCOUNT` only if no expiration is required. Do not unlock service accounts. Root password policy is D09.

**VERIFY:** `sudo passwd -S ACCOUNT` shows `P`; `sudo chage -l ACCOUNT` shows the intended expiry; a fresh ordinary login works. Recheck the empty-hash command: no prohibited human account should remain.

<a id="d09"></a>
### D09 — Keep root access under the intended policy

**CHECK:** run `sudo passwd -S root`. Ubuntu-based Mint normally uses a locked root password and approved sudo administrators.

**FIX:** if root password login is not required and your approved admin passes a fresh sudo test:

~~~bash
sudo passwd -l root
~~~

This locks the root password, not all possible root access. D40 separately controls root SSH and keys; D03 removes extra UID 0 accounts. Keep your recovery root shell until testing ends.

**VERIFY:** root reports `L`, and your approved administrator still passes `sudo -k` followed by `sudo -v` in a fresh terminal.

## 2 · Password policy and authentication

<a id="d10"></a>
### D10 — Password aging — defaults and each existing human

**Use the README numbers.** If it specifies none, the worked local-account baseline below is **90-day maximum, 1-day minimum, 7-day warning**. It is a practical example, not a known scoring answer. Do not impose expiration on service accounts or protected credentials.

**CHECK — commands**

~~~bash
grep -E '^[[:space:]]*PASS_(MAX_DAYS|MIN_DAYS|WARN_AGE)[[:space:]]' /etc/login.defs
sudo chage -l ACCOUNT
~~~

**FIX:** open `sudo nano /etc/login.defs`; replace existing active values with the required numbers. **Configuration, not terminal commands:**

~~~text
PASS_MAX_DAYS 90
PASS_MIN_DAYS 1
PASS_WARN_AGE 7
~~~

These defaults affect new users. After completing D11/D12 password tests and resets, apply to **each existing authorized human**:

~~~bash
sudo chage -M 90 -m 1 -W 7 ACCOUNT
sudo chage -l ACCOUNT
~~~

If you must test multiple password changes first, temporarily use `sudo chage -m 0 ACCOUNT` on the agreed test account, record its old value, then restore the required minimum afterward. Do not force expiration with `chage -d 0` or shorten account-expiration dates unless asked.

**VERIFY:** each applicable user's `chage -l` shows 90 / 1 / 7 (or the README values), and the account remains usable.

<a id="d11"></a>
### D11 — Enforce password length and complexity

**Scope:** local Linux accounts. If `pam_sss`, LDAP, Kerberos, winbind or another central identity provider appears, retain its policy/stack and use the README's identity-specific procedure.

**CHECK — commands**

~~~bash
dpkg-query -W libpam-pwquality 2>/dev/null
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-password
sudo grep -RnsE 'minlen|credit|difok|maxrepeat|dictcheck|usercheck|enforcing|enforce_for_root' /etc/security/pwquality.conf /etc/security/pwquality.conf.d 2>/dev/null
~~~

**FIX**

1. After D14 validates APT, install only if absent: `sudo apt install libpam-pwquality`. If prompted, keep the existing legitimate PAM profiles enabled. Do not run another apt job while updates are running.
2. Open `sudo nano /etc/security/pwquality.conf`. Use README values; if none, edit/add one active instance of this worked baseline:

~~~ini
minlen = 12
ucredit = -1
lcredit = -1
dcredit = -1
ocredit = -1
difok = 3
maxrepeat = 3
usercheck = 1
dictcheck = 1
enforcing = 1
enforce_for_root
~~~

`-1` requires one character of that class. Here it means uppercase, lowercase, digit and symbol. The main file is read after `pwquality.conf.d` files; PAM-line options can override both, so remove conflicting weaker options from the existing module line.

3. In `/etc/pam.d/common-password`, the existing quality line should be **before** the password-writing `pam_unix.so` line. For the ordinary local stack it is:

~~~text
password requisite pam_pwquality.so retry=3
~~~

If missing, run `sudo pam-auth-update`, select the installed **Pwquality password strength checking** profile using Space, retain other legitimate selected profiles, then Tab → OK. Do not use `--force` or paste a duplicate module. Read the resulting file again.

**VERIFY:** from an already approved ordinary user's own login, run `passwd`, enter the current password and try a deliberately weak new password. It must be rejected; cancel with Ctrl+C, then set a new compliant password as needed. Do not test on the only admin. With `enforce_for_root`, administrative `sudo passwd ACCOUNT` must also reject weak passwords; old/new similarity cannot be tested when root was not asked for the old password.

**UNDO:** from the kept-open root shell, `cp -a /root/cp-backup/etc/pam.d/common-password /etc/pam.d/common-password` restores the original PAM file. Restore `/etc/security/pwquality.conf` from `/root/cp-backup/etc/security/pwquality.conf` only if that setting caused the issue. Test login again before closing recovery.

<a id="d12"></a>
### D12 — Prevent password reuse — exact local PAM order

**CHECK:** read `sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-password`. Continue only for a local `pam_pwquality` + `pam_unix` stack; preserve external authentication and do not replace the entire file.

**FIX:** open `sudo nano /etc/pam.d/common-password`. Insert **one** history line directly after quality and before `pam_unix`. Example for a README with no history count: remember the last **5** passwords.

~~~text
password requisite pam_pwquality.so retry=3
password requisite pam_pwhistory.so remember=5 use_authtok enforce_for_root
password [success=1 default=ignore] pam_unix.so obscure use_authtok try_first_pass yescrypt
~~~

The first and third lines normally already exist: edit them in place; **add only the missing history line**. Preserve the existing supported hash option (`yescrypt` on recent releases, possibly `sha512` on older ones) and the remaining `pam_deny`, `pam_permit`, GNOME keyring or other legitimate lines. `use_authtok` passes the quality-checked password onward. `requisite` stops a rejected history check before the password writer; `enforce_for_root` prevents root resets from silently bypassing history. Remove an obsolete `remember=` option on `pam_unix` after history is working; do not keep two independent history mechanisms.

**VERIFY:** using one approved ordinary account with temporary minimum age 0, change its password once, then attempt to reuse the previous password; reuse must fail. Cancel without changing its valid password again, and restore D10's minimum age. Confirm its fresh login works. Do not create an unapproved test user or erase `/etc/security/opasswd`.

**UNDO:** restore the original `common-password` from D11's root-shell recovery command. Do not close the working root shell before testing.

<a id="d13"></a>
### D13 — Remove empty-password bypass and configure failed-login lockout

**CHECK — commands**

~~~bash
sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/common-auth
sudo grep -RnsE 'pam_faillock|pam_tally|nullok|pam_sss|pam_ldap|pam_winbind|pam_fprintd|pam_u2f|pam_exec' /etc/pam.d
sudo cat /etc/security/faillock.conf
~~~

First remove the `nullok` or legacy `nullok_secure` **option** from the active `pam_unix.so` auth line when empty passwords are prohibited; keep the module itself. A normal trailing `pam_permit.so` is not automatically a bypass. An unexpected early `auth sufficient pam_permit.so` can bypass passwords; compare with the local stock stack below and remove only the planted early rule.

### Lockout decision

- If faillock is already wired into the stack, update its configuration and verify; do not add a second set of lines.
- If this is the simple local stack below, use the exact transformation.
- If there is fingerprint, SSSD, LDAP, winbind, smart-card/2FA, `pam_tally2`, another `[success=N]` route, or you cannot match the stack, **stop this edit and mark “custom PAM — needs review.”** Do the remaining core checks; do not replace unknown authentication.

**FIX — configuration:** keep D02's root shell open. In `sudo nano /etc/security/faillock.conf`, edit/add the following once, using README values if provided:

~~~ini
deny = 5
fail_interval = 900
unlock_time = 900
silent
~~~

This is five failed attempts in 15 minutes and a 15-minute lock. Comment out existing `even_deny_root`/`root_unlock_time` and remove corresponding PAM-line options unless explicitly required; do not add them. Review any existing `admin_group` exception against the README too. Check existing module-line options for conflicting overrides. Editing this file alone does **not** activate lockout.

**FIX — PAM only when the existing active auth stack is exactly:**

~~~text
auth [success=1 default=ignore] pam_unix.so
auth requisite pam_deny.so
auth required pam_permit.so
auth optional pam_cap.so
~~~

The optional `pam_cap` line may be absent. Comments/spacing do not matter. Having already removed `nullok`, open `sudo nano /etc/pam.d/common-auth` and transform the four lines to:

~~~text
auth required pam_faillock.so preauth
auth [success=2 default=bad] pam_unix.so
auth [default=die] pam_faillock.so authfail
auth requisite pam_deny.so
auth required pam_faillock.so authsucc
auth optional pam_cap.so
~~~

Do not add `pam_cap` if it was absent. Correct password skips the next **two** lines (`authfail` and `pam_deny`), then required `authsucc` clears failures and the legitimate optional tail still runs. Wrong password reaches `authfail` and stops. The old `pam_permit` line is replaced by required `authsucc`; no extra permit line is needed. This control flow is limited to the shown local stack. No `common-account` edit is needed for this auth-phase design. Do not rerun `pam-auth-update --force` afterward.

**VERIFY — controlled, from an ordinary non-root session:** agree on an approved ordinary test account (not the only admin). Run `su - ACCOUNT`, enter one wrong password, then from the admin terminal run `sudo faillock --user ACCOUNT`; a failure should be recorded. Sign in correctly and check that failures clear. If the README requires a full threshold test, enter five failed attempts, confirm even the correct password is temporarily rejected, then unlock from the recovery/admin terminal:

~~~bash
sudo faillock --user ACCOUNT --reset
~~~

A `sudo su` test bypasses the ordinary password challenge and is not a valid lockout test. Finish with a fresh approved admin login and `sudo -k` then `sudo -v`.

**UNDO — from the still-open root shell (no sudo needed):**

~~~bash
cp -a /root/cp-backup/etc/pam.d/common-auth /etc/pam.d/common-auth
cp -a /root/cp-backup/etc/security/faillock.conf /etc/security/faillock.conf
faillock --user ACCOUNT --reset
~~~

If the original `faillock.conf` did not exist, remove only the newly created one instead. Retest login before making another auth change. [PAM reference](https://manpages.ubuntu.com/manpages/jammy/man8/pam_faillock.8.html).

## 3 · Updates, prohibited software and desktop

<a id="d14"></a>
### D14 — Check signed repositories before installing anything

**CHECK — commands**

~~~bash
cat /etc/os-release
apt-cache policy
sudo grep -RnsE '^(deb |Types:|URIs:|Suites:|Components:|Signed-By:|Trusted:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
sudo grep -RnsE 'AllowUnauthenticated|AllowInsecure|Pre-Invoke|Post-Invoke|Proxy' /etc/apt/apt.conf /etc/apt/apt.conf.d 2>/dev/null
~~~

Ubuntu-based Mint needs **both Mint and Ubuntu base** sources. Mint 21.x uses Ubuntu `jammy`; Mint 22.x uses `noble`; its Mint repository suite is the installed Mint codename. Do not replace Mint sources with Debian or another Ubuntu release. Signed local mirrors/PPAs may be approved; unfamiliar names alone are not proof of tampering.

**GUI FIX:** Menu → Administration → **Software Sources** → authenticate. Under **Additional repositories / PPAs**, disable only a confirmed unauthorized entry. Keep the official Mint/base repositories and approved software sources. Refresh the cache.

**Terminal alternative:** back up the exact file. In a `.list`, comment only the unauthorized `deb` line. In a deb822 `.sources` file, put `Enabled: no` inside the unauthorized stanza. If the **whole unowned file** is unauthorized, move it to `/root/cp-quarantine/`. Remove confirmed trust bypasses such as `trusted=yes`, `Trusted: yes`, or `AllowUnauthenticated "true"`; fix the key/source problem instead of disabling signature checking.

APT hooks can legitimately update caches, but a `Pre-Invoke`/`Post-Invoke` launching a downloaded script or command from a user's home is a lead. Read the exact hook file and use [D71](#d71) before running apt if such a hook is present.

**VERIFY:** `sudo apt update` finishes without signature/release errors and uses only intended repositories. If it fails, handle the stated DNS/time/key error; do not use `--allow-unauthenticated`.

<a id="d15"></a>
### D15 — Install updates and resolve held packages

**GUI, easiest:** Menu → Administration → **Update Manager** → Refresh → review listed updates → Install Updates. Keep the installed Mint release. Do not use the upgrade-to-another-release menu.

**Terminal alternative — after D14**

~~~bash
sudo apt update
apt-mark showhold
apt -s upgrade
~~~

Review the simulation, then run:

~~~bash
sudo apt upgrade
~~~

Read the proposed actions before confirming. If a required service or desktop package would be removed, stop and resolve that dependency first. If a required security update is held with no authorized reason, `sudo apt-mark unhold PACKAGE`, then simulate again. Some phased/dependency-held updates are normal; do not remove every hold automatically.

Keep this terminal open while downloading; do accounts/files in another. **Never run two apt/Software Manager jobs at once.** If a lock is held by an active updater, wait; do not delete lock files or kill dpkg. If an interrupted install is reported after no package job remains, use `sudo dpkg --configure -a`, then `sudo apt --fix-broken install`, reviewing the proposed changes. For a configuration-file prompt, view the difference and preserve security edits already made; do not blindly replace all configs.

**VERIFY — commands**

~~~bash
dpkg --audit
apt list --upgradable
systemctl --failed
~~~

`dpkg --audit` should be empty. Explain any remaining held updates. Required apps still open. Save a required reboot for the final verification window; do not run blanket `autoremove` or `full-upgrade`.

<a id="d16"></a>
### D16 — Enable the intended automatic-update method

**After the current update/install job has finished:** open **Update Manager → Edit → Preferences → Automation**. If automatic updates are required, turn on **Apply updates automatically**. Keep automatic removal of old kernels/dependencies off during the round unless the README requests it. Reopen the tab to confirm the switch stayed on.

If the README explicitly requires `unattended-upgrades` instead, retain that mechanism: inspect `/etc/apt/apt.conf.d/20auto-upgrades` and the allowed origins in `/etc/apt/apt.conf.d/50unattended-upgrades`. The periodic configuration is:

~~~text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
~~~

Use `sudo dpkg-reconfigure -plow unattended-upgrades` only when that installed mechanism is required; answer **Yes**. Do not enable two competing automation policies or change Mint allowed origins to Debian origins.

**VERIFY:** the selected GUI setting persists, or `apt-config dump | grep -E 'APT::Periodic'` shows the two intended values for unattended-upgrades. A configured schedule is separate from installing this round's updates in D15.

<a id="d17"></a>
### D17 — Remove prohibited apps, games and attack tools

**CHECK — commands**

~~~bash
dpkg-query -W -f='${binary:Package}\t${db:Status-Abbrev}\n' | sort
flatpak list --app 2>/dev/null
snap list 2>/dev/null
~~~

Use **Menu → Administration → Software Manager → installed applications** and **Menu → Games** too. Compare exact names with the README. Network diagnostics and package libraries are not automatically prohibited.

**FIX — APT package**

~~~bash
apt -s purge PACKAGE
~~~

Read every `Remv` line. If only the prohibited app and unneeded dependencies are proposed, run:

~~~bash
sudo apt purge PACKAGE
~~~

Do not paste a blanket list of every game/network-tool package. For an installed Flatpak use `flatpak uninstall APP_ID`; for a Snap use `sudo snap remove NAME`. Select only the installed prohibited app. Check standalone AppImages/folders in Downloads and `/opt`; deletion requires confirming the exact file and preserving any forensic dependency.

**VERIFY:** the package/app no longer appears in its inventory or launches from the menu. Required browser, desktop, network tools and services still work. Flatpak removal does not necessarily remove saved user data; review any prohibited leftovers in D18.

<a id="d18"></a>
### D18 — Find and remove prohibited media — valid copy/paste search

**CHECK — commands**

~~~bash
sudo find /home /root /tmp /var/tmp /opt -type f \( -iname '*.mp3' -o -iname '*.mp4' -o -iname '*.avi' -o -iname '*.mkv' -o -iname '*.wav' -o -iname '*.flac' -o -iname '*.ogg' -o -iname '*.mov' -o -iname '*.torrent' \) -print 2>/dev/null
~~~

This includes hidden folders and home Trash. Also open each user's Music, Videos, Downloads and Desktop; **Ctrl+H** shows hidden files. Inspect an exact candidate:

~~~bash
sudo file -- '/exact/path/file'
sudo ls -lh -- '/exact/path/file'
~~~

A music/video extension is a lead, not permission to delete wallpapers, required app assets or school files. For disguised files, sort Downloads/hidden folders by size and use `file` on suspicious candidates instead of scanning every file on the disk.

**FIX:** after preserving forensic evidence, permanently delete each confirmed prohibited file with:

~~~bash
sudo rm -i -- '/exact/path/file'
~~~

The prompt asks before that exact deletion. Deleting to desktop Trash only moves it; review Trash for prohibited copies and remove only those. Do not use wildcard deletion or empty another user's whole Trash without review.

**VERIFY:** repeat the search. Explain permitted matches; the prohibited file and its duplicate/Trash copies should be absent. Content deletion is not undone by configuration backups.

<a id="d19"></a>
### D19 — Disable unauthorized LightDM guest and automatic login

**CHECK — commands**

~~~bash
cat /etc/X11/default-display-manager
sudo lightdm --show-config
sudo grep -RnsE 'autologin-user|autologin-guest|allow-guest' /etc/lightdm /etc/xdg/lightdm 2>/dev/null
~~~

If the display manager is not LightDM, use its installed login configuration; do not install/switch display managers.

**GUI, easiest:** search the Mint menu for **Login Window** → **Users** → clear the Automatic Login username / turn automatic login off; disable Guest Session if offered. Menu labels vary slightly by release. Do not enable automatic login to simplify testing.

**Terminal alternative / persistent override:** back up the exact source shown by `--show-config`, then edit `sudo nano /etc/lightdm/lightdm.conf`. In the existing `[Seat:*]` section (create that section only if absent), set:

~~~ini
[Seat:*]
allow-guest=false
greeter-allow-guest=false
autologin-guest=false
autologin-user=
~~~

Do not duplicate the section if it already exists. Remove conflicting unauthorized values in specific `[Seat:seat0]` or legacy `[SeatDefaults]` sections shown by the effective config. `/etc/lightdm/lightdm.conf` can override drop-ins; simply adding `99-*.conf` does not guarantee the effective value.

**VERIFY:** `sudo lightdm --show-config` shows no automatic username and guest disabled for the actual seat. Test at the final fresh login; **do not restart LightDM mid-session** because it closes the desktop and unsaved work. If needed, restore the exact edited file from the recovery terminal.

<a id="d20"></a>
### D20 — Require Cinnamon screen lock after idle

**GUI:** System Settings → **Screensaver** → **Settings**. Enable **Lock the computer after the screensaver starts**, choose the README idle timeout (worked baseline **5 minutes**), and set the lock delay to **Immediately**. Enable lock on suspend if offered/required.

**Terminal alternative — run as the logged-in desktop user, without sudo**

~~~bash
gsettings get org.cinnamon.desktop.screensaver lock-enabled
gsettings get org.cinnamon.desktop.session idle-delay
gsettings get org.cinnamon.desktop.screensaver lock-delay
~~~

Record old values, then for the five-minute example:

~~~bash
gsettings set org.cinnamon.desktop.screensaver lock-enabled true
gsettings set org.cinnamon.desktop.session idle-delay 300
gsettings set org.cinnamon.desktop.screensaver lock-delay 0
~~~

`300` is seconds. These affect **this user's Cinnamon session**, not every user. For all-user enforced policy use [D55](#d55) if required. If schemas are missing, this is another desktop: use its Screensaver/Power lock controls; do not create Cinnamon keys for MATE/Xfce.

**VERIFY:** repeat the three `get` commands; expect `true`, `uint32 300`, `uint32 0` for this example. Press **Ctrl+Alt+L**, confirm a password is required to unlock, and verify the timed idle lock. Keep known-good credentials before testing.

<a id="d21"></a>
### D21 — Remove unrequired remote desktop access

Cinnamon does not provide the same universal Sharing panel as GNOME. Identify the installed program first.

**CHECK — commands**

~~~bash
sudo ss -lntup
systemctl list-unit-files | grep -Ei 'xrdp|vnc|vino|gnome-remote-desktop'
systemctl --user list-unit-files | grep -Ei 'vnc|vino|gnome-remote-desktop'
~~~

Look for TCP 3389 (RDP), 5900–5999 (VNC), or an installed remote-access app's own setting. Required remote access stays enabled and authenticated.

**FIX:** if an exact service is unrequired, use D23's stop/disable steps. Example, only when installed and not required: `sudo systemctl disable --now xrdp.service`. For a user service, run `systemctl --user disable --now UNIT` from that user's session. For a startup app, open **Startup Applications** and disable only the confirmed unapproved remote desktop entry. Do not stop `NetworkManager`, `dbus`, `polkit` or the display manager.

**VERIFY:** repeat `ss`; the unapproved listener is gone and does not return after fresh login. Required SSH and scoring connectivity still work.

<a id="d22"></a>
### D22 — Restore browser security settings and remove forced overrides

**GUI — Firefox**

1. Open `about:addons` → Extensions. Remove only unapproved extensions; retain README tools.
2. Settings → **Privacy & Security → Security**: enable **Block dangerous and deceptive content**, **Block dangerous downloads**, and **Warn you about unwanted and uncommon software**.
3. Settings → **General → Network Settings → Settings**: use the README proxy. If none is required, remove a confirmed planted manual proxy; do not replace a required internal proxy.
4. Settings → Home: restore only an unauthorized homepage/new-tab change. A different homepage alone is not automatically a vulnerability.
5. Open `about:policies` to see active enterprise settings. Open `about:support` → **Profile Directory → Open Directory** to locate the actual profile.

**If settings revert after restart:** close Firefox, back up and edit the profile's `user.js` (if present). Remove only the line forcing an unauthorized setting, such as `browser.safebrowsing.malware.enabled` or `browser.safebrowsing.phishing.enabled` to false. Reopen Firefox and set the GUI value again. Do not edit a live `prefs.js` while Firefox is running. A locked enterprise setting needs its source `policies.json` corrected in [D57](#d57).

**VERIFY:** restart Firefox; protection checkboxes remain enabled, required sites/proxy work, and `about:policies` shows no unexplained forced exception. Review other users' browser profiles only if the task applies to them; this GUI changes one profile.

## 4 · Services and network access

<a id="d23"></a>
### D23 — Identify services, then disable only the unrequired ones

**CHECK — commands**

~~~bash
sudo ss -lntup
systemctl --type=service --state=running --no-pager
systemctl list-sockets --all
systemctl --failed
~~~

`127.0.0.1`/`::1` is local-only; `0.0.0.0`/`*`/`[::]` may listen on network interfaces. Match each listener's process name to the README; do not stop everything listed. To inspect a candidate:

~~~bash
systemctl status UNIT --no-pager
systemctl cat UNIT
~~~

| Common name | Meaning / decision |
|---|---|
| `ssh.service` / `ssh.socket` | Remote administration; keep if required, secure with D40 |
| `apache2`, `nginx`, `vsftpd`, `smbd` | Web / FTP / SMB; keep all README-required functions |
| `xrdp`, VNC service | Remote desktop; disable if unrequired |
| `cups`, `cups.socket`, `cups.path`, `cups-browsed` | Printing; see D43 before removing |
| `avahi-daemon` / its socket | `.local` discovery; may support required name resolution |
| `NetworkManager`, `systemd-resolved`, `dbus`, `polkit`, `cron`, display manager | Keep essential network/desktop/maintenance services |

**FIX — one confirmed unnecessary unit:** note its current enabled/active state, then:

~~~bash
sudo systemctl disable --now UNIT
~~~

If its exact `.socket`, `.timer` or `.path` is still able to activate it, disable that trigger too. `Unit not found` means the unit name is wrong/absent; read the listings, do not invent a new service. A planted local unit needs D31's complete removal; a normal but prohibited app can be purged with D17 after dependency review.

**VERIFY:** the unapproved listener is gone from `sudo ss -lntup`; `systemctl is-active UNIT` shows inactive. Test each required website/share/remote login. To undo a legitimate service change, restore its recorded state: `sudo systemctl start UNIT`, plus `sudo systemctl enable UNIT` only if it was enabled before.

#### Required server quick cards — only the installed README role

If several server roles are assigned, spend the optional-card time here. Preserve existing ports, approved users, document roots, certificates and required uploads. Back up the exact configuration before editing.

**vsftpd FTP:** inspect `sudo grep -nEv '^[[:space:]]*(#|$)' /etc/vsftpd.conf`. In `sudo nano /etc/vsftpd.conf`, set `anonymous_enable=NO` unless anonymous access is explicitly required; keep `local_enable=YES` for required local-user logins. `write_enable=YES` is needed for required uploads/edits; otherwise use `NO`. Do not force chroot/TLS paths without the actual directory/certificate setup. Keep the configured `pasv_min_port`/`pasv_max_port` range allowed in D24. There is no general `vsftpd --config-test` command: after a reviewed edit, `sudo systemctl restart vsftpd`, then `systemctl status vsftpd --no-pager` and `sudo journalctl -u vsftpd -n 30 --no-pager`. If it fails, restore the backup and restart. Verify a fresh authorized login and an actual directory listing/download/upload as required; a TCP 21 connection alone is insufficient. [Options](https://manpages.ubuntu.com/manpages/noble/man5/vsftpd.conf.5.html).

**Samba SMB:** `sudo testparm -s` shows the parsed configuration. In `sudo nano /etc/samba/smb.conf`, edit the **required share's** section, keeping its actual `path`. Set `guest ok = no` unless guest sharing is required; use `valid users = ACCOUNT` or `valid users = @GROUP` with the full approved user/group list, and `read only = yes` only for a read-only share (`no` for required writes). Preserve existing domain/member authentication and filesystem ownership; do not replace the entire global config. Run `sudo testparm -s`; only on a clean result run `sudo systemctl reload smbd`. For a local Samba password database, check `sudo pdbedit -L`; create/reset a Samba password with `sudo smbpasswd -a ACCOUNT` only for a required existing local user, respecting protected credentials. A Linux `passwd` reset does not necessarily reset Samba's separate password. Verify a **new authenticated client connection** can read/write exactly as required and an anonymous connection cannot access a private share. [Share settings](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html).

**Apache web:** identify the active site with `sudo apache2ctl -S`. In its existing `<Directory /ACTUAL/DOCUMENT/ROOT>` block, disable unintended directory listings with `Options -Indexes`; if editing an existing relative-options line, keep every token consistently prefixed with `+` or `-` (do not mix absolute and relative syntax). Retain needed app options, authentication and HTTPS. Run `sudo apache2ctl configtest`; only if it says `Syntax OK`, `sudo systemctl reload apache2`. Verify the **required hostname/URL** from a client, including any required authenticated page/upload; `localhost` can hit a different default site. [Apache validation](https://httpd.apache.org/docs/2.4/configuring.html).

**Nginx web:** inspect the active configuration using `sudo nginx -T`; back up/edit the relevant existing `server`/`location` source. Set `autoindex off;` where unwanted listings were enabled. Preserve required `listen`, `server_name`, root/proxy/TLS settings; do not replace a functioning site with a generic block. Validate with `sudo nginx -t`, then `sudo systemctl reload nginx` only on success. Verify the required URL/application from its real client path. If PHP is involved, find its installed service/version rather than assuming a Debian `php8.2-fpm` path on Mint.

<a id="d24"></a>
### D24 — Enable UFW with the exact required ports

**CHECK — commands**

~~~bash
sudo ufw status verbose
sudo ufw status numbered
systemctl is-active nftables firewalld 2>/dev/null
sudo nft list ruleset
sudo ss -lntup
~~~

UFW uses kernel firewall rules too; a nonempty nftables listing does not by itself mean a second manager exists. If an administrator already maintains a custom nftables/firewalld policy, keep that manager and use its required-service rules; do not flush it or overlay UFW. A custom ruleset is a teammate-review item. IPv6 needs neighbor/router discovery and required ICMPv6 as well as application ports.

**Before changing UFW:** record whether it was active; `sudo cp -an --parents /etc/ufw /root/cp-backup/` (already covered by D02 if present then). Use the VM console. If UFW is absent and the README expects a desktop firewall, install `ufw` after package operations finish.

**GUI, easiest:** Menu → Administration → **Firewall Configuration** (GUFW) → unlock. Set **Incoming: Deny**, **Outgoing: Allow**; add required rules **before** switching Status on. Terminal commands below are clearer when ports/subnets matter.

**FIX — add only rules your README needs**

| Required service | Command example; replace ports/subnets if the README differs |
|---|---|
| SSH TCP 22 | `sudo ufw allow from APPROVED_SUBNET to any port 22 proto tcp` |
| HTTP / HTTPS for required clients | `sudo ufw allow from APPROVED_SUBNET to any port 80 proto tcp` and same with `443` |
| SMB file share | `sudo ufw allow from APPROVED_SUBNET to any port 445 proto tcp` |
| DNS server | `sudo ufw allow from APPROVED_SUBNET to any port 53 proto udp` **and** same with `tcp` |
| FTP | Required control port plus the **server's configured passive range**; do not guess the range |

`APPROVED_SUBNET` means an actual CIDR such as the one supplied in the README. If all clients are explicitly allowed, a rule like `sudo ufw allow 22/tcp` is the broad alternative. Keep required outgoing connections; do not invent incoming allowances for apps that only make outbound requests.

After required rules exist:

~~~bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
sudo ufw status numbered
~~~

Delete an unwanted rule by its displayed number: `sudo ufw delete NUMBER`; confirm it is the correct rule, then list numbers again. Remove multiple rules from highest number downward because numbering changes. `sudo grep '^IPV6=' /etc/default/ufw` should normally show `IPV6=yes`; do not disable IPv6 to hide exposure.

**VERIFY:** status is active with deny incoming/allow outgoing; required clients can still log in/open the site/share over the expected address family. Successful browsing/DNS on this machine confirms outgoing connectivity, **not** incoming service availability.

**UNDO:** from the VM console, if UFW was initially inactive, `sudo ufw disable` restores that state while you repair the missing rule. If it was active, restore only the prior rule/config files from `/root/cp-backup/etc/ufw/`, then `sudo ufw reload`. Retest before continuing.

<a id="d40"></a>
### D40 — SSH server settings, keys and a real login test

**Skip if SSH server is absent and not required.** If installed but prohibited, disable its actual service/socket via D23; do not uninstall the client merely because the server is unrequired.

**If required but missing:** check `dpkg-query -W openssh-server` and `sudo ss -lntup` first. After D14 and any current package job finish, install `sudo apt install openssh-server` only because the README requires the server. Keep the required firewall allowance ready; the package may start the service. If another service owns the required port, identify it before starting SSH.

**CHECK — commands**

~~~bash
systemctl status ssh.service ssh.socket --no-pager
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T | grep -E '^(port|permitrootlogin|permitemptypasswords|usepam|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding) '
sudo grep -RnsE '^[[:space:]]*(Include|Match|PermitRootLogin|PermitEmptyPasswords|UsePAM|PasswordAuthentication|MaxAuthTries|AllowUsers|DenyUsers|AllowGroups|DenyGroups)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d 2>/dev/null
~~~

**FIX:** keep the VM console and current SSH session open; back up `/etc/ssh/sshd_config` and any edited drop-in with the top-of-guide backup method. Use `sudo nano /etc/ssh/sshd_config` to edit the effective **global** values before the first `Match` block:

~~~text
PermitRootLogin no
PermitEmptyPasswords no
UsePAM yes
MaxAuthTries 3
~~~

The README overrides these examples. Keep its port and authentication method. **Do not set `PasswordAuthentication no` unless an authorized key login is already proven and passwords are not required.** Keep required X11/forwarding; disable those features only if specifically unneeded.

OpenSSH usually uses the **first** obtained value. An early `Include` may load a drop-in before the main file; correct the conflicting source rather than adding another bottom-of-file setting. Existing `Match` blocks can apply a different policy to particular users/addresses. Check an actual required user/client combination (replace the account, client hostname/IP, server IP and listening port placeholders):

~~~bash
sudo /usr/sbin/sshd -T -C user=ACCOUNT,host=CLIENT_HOST,addr=CLIENT_IP,laddr=SERVER_IP,lport=SSH_PORT
~~~

Review **effective key/certificate sources** from `sshd -T` and the `-T -C` result before checking files: `authorizedkeysfile`, `authorizedkeyscommand`, `trustedusercakeys`, `authorizedprincipalsfile`/`authorizedprincipalscommand`, `permituserenvironment`, and `forcecommand`. Expand `%h`/`%u` using the actual account home/name. A custom AuthorizedKeysFile path or trusted CA can allow access even when the default home file looks clean. Remove only an unapproved key/CA/principal/command in its actual configured file or source; preserve authorized certificate/service access.

Review default keys/hooks too (and `/etc/ssh/sshrc` if present):

~~~bash
sudo find /root /home -type f \( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -path '*/.ssh/environment' \) -print 2>/dev/null
sudo ssh-keygen -lf /home/ACCOUNT/.ssh/authorized_keys
~~~

Compare fingerprints to the authorized list; comments like an email address are not proof of ownership. Back up and use `sudo nano /home/ACCOUNT/.ssh/authorized_keys` to remove only unauthorized key lines. Read `.ssh/rc`/`environment` for unapproved launch commands. Fix the affected user's key directory/file if insecure: `sudo chown ACCOUNT:GROUP /home/ACCOUNT/.ssh /home/ACCOUNT/.ssh/authorized_keys`, `sudo chmod 700 /home/ACCOUNT/.ssh`, and `sudo chmod 600 /home/ACCOUNT/.ssh/authorized_keys`; use the account's actual primary group. Do not recursively change all home files.

**VALIDATE before reload — run sequentially**

~~~bash
sudo /usr/sbin/sshd -t
~~~

If the only error is `Missing privilege separation directory: /run/sshd` on a stopped daemon, run `sudo install -d -m 0755 -o root -g root /run/sshd`, then rerun the test. Other errors must be fixed at the named file/line before proceeding.

Only after a clean test: for a running service, `sudo systemctl reload ssh.service`. If SSH is required but stopped, start the intended activation method: `sudo systemctl enable --now ssh.service` for the ordinary service, or `sudo systemctl enable --now ssh.socket` if the installed image intentionally uses socket activation. Do not enable both as a new policy. A socket-activated service can be idle while its socket is correctly listening; the next connection starts it. Do not change port/socket binding during this baseline pass.

**VERIFY:** `sshd -T` and `-T -C` show intended effective values, and a **new connection from an authorized client** succeeds using the required method. A local `ssh ACCOUNT@localhost` test is useful but does not test the external firewall. Root SSH should be rejected if disabled. Keep the old working session until the new one succeeds.

**UNDO:** restore only edited SSH config files from `/root/cp-backup/etc/ssh/`, run `sshd -t`, then reload. [Ubuntu OpenSSH reference](https://documentation.ubuntu.com/server/how-to/security/openssh-server/).

## 5 · Permissions, persistence and system protection

<a id="d25"></a>
### D25 — Repair sensitive file permissions and unauthorized ACLs

**CHECK — commands**

~~~bash
sudo stat -c '%a %U:%G %n' /etc/passwd /etc/group /etc/shadow /etc/gshadow /etc/sudoers /etc/sudoers.d /root /tmp /var/tmp /dev/shm
sudo getfacl -p /etc/shadow /etc/gshadow /etc/sudoers
~~~

| Path | Normal owner:group | Expected mode |
|---|---|---|
| `/etc/passwd`, `/etc/group` | `root:root` | `644` |
| `/etc/shadow`, `/etc/gshadow` | `root:shadow` | `640`; `600` is also restrictive |
| `/etc/sudoers`, active sudoers drop-in files | `root:root` | `440` |
| `/etc/sudoers.d` | `root:root` | `755` |
| `/root` | `root:root` | `700` |
| `/tmp`, `/var/tmp`, `/dev/shm` | `root:root` | `1777` (shared, with sticky bit) |

Before changing, record the original `stat` output and ACLs. A named ordinary-user entry such as `user:student:r--` on shadow is a problem even when the numeric mode looks restrictive. Do not erase all ACLs on application data.

**FIX — run only the lines for a wrong object**

~~~bash
sudo chown root:root /etc/passwd /etc/group
sudo chmod 644 /etc/passwd /etc/group
sudo chown root:shadow /etc/shadow /etc/gshadow
sudo chmod 640 /etc/shadow /etc/gshadow
sudo chown root:root /etc/sudoers
sudo chmod 440 /etc/sudoers
sudo chown root:root /etc/sudoers.d
sudo chmod 755 /etc/sudoers.d
sudo chown root:root /root
sudo chmod 700 /root
sudo chown root:root /tmp /var/tmp /dev/shm
sudo chmod 1777 /tmp /var/tmp /dev/shm
~~~

Do not loosen an already-secure `600` shadow file merely to match the table. Remove one unauthorized named ACL with `sudo setfacl -x u:ACCOUNT /exact/file` (group ACL: `g:GROUP`). Fix a bad sudoers drop-in with `sudo chown root:root /etc/sudoers.d/FILE` and `sudo chmod 440 /etc/sudoers.d/FILE`.

**VERIFY:** repeat `stat`/`getfacl`, run `sudo visudo -c`, and test fresh login/sudo. Never use recursive chmod/chown on `/etc`, `/usr` or every home directory. Restore only recorded owner/mode/ACL if a required feature loses access.

<a id="d26"></a>
### D26 — Find writable root-run files and unsafe parent folders

**CHECK — commands**

~~~bash
sudo find /etc /usr /opt /var/www -xdev -type f -perm -0002 -ls 2>/dev/null
sudo find /etc /usr/local /opt -xdev -type d -perm -0002 -ls 2>/dev/null
~~~

For a reported file used by root, inspect both the file and its parents:

~~~bash
namei -l /exact/path
sudo getfacl -p /exact/path
sudo stat -c '%a %U:%G %n' /exact/path
dpkg-query -S /exact/path
~~~

A world-writable root startup script/config, or a parent an ordinary user can replace, is a problem. Group-writable shared app data may be required. The first search finds world write; `namei`/ACLs reveal group/named-user write too.

**FIX:** on the exact confirmed root-run file/parent, remove the wrong write bit: `sudo chmod o-w /exact/path` or `sudo chmod g-w /exact/path`. If ownership was planted, restore its known intended owner with `sudo chown root:root /exact/path`; do not apply root ownership to ordinary user files or web upload data. Remove only the unauthorized ACL as in D25. Preserve executable bits; do not blindly change every file to 644.

**VERIFY:** `namei -l` shows the whole privileged execution path protected from ordinary users; the required script/service still runs.

<a id="d27"></a>
### D27 — Remove planted SUID/SGID bits and file capabilities

**CHECK — commands**

~~~bash
sudo find / -xdev -type f -perm /6000 -ls 2>/dev/null
sudo getcap -r /usr /bin /sbin /opt /home 2>/dev/null
~~~

`/usr/bin/passwd`, `su`, `sudo`, `mount` helpers and other packaged tools can legitimately be privileged. A newly SUID shell, editor, `find`, Python, or a binary under a user-writable home/tmp path is a strong lead, not permission to strip every result. If `/usr` or `/home` is a separate filesystem, also search that mount because `-xdev` stays on one filesystem.

**CHECK one candidate:** `dpkg-query -S /exact/path`, `stat /exact/path`, `getcap /exact/path`. Compare with the owning package's intended function; checksum verification alone does not verify mode bits.

**FIX — only the planted privilege**

~~~bash
sudo chmod u-s /exact/path
~~~

Use `g-s` for an unauthorized SGID bit. `sudo setcap -r /exact/path` removes the **entire** capability set: use it only when none of that file's capabilities is legitimate. If a legitimate capability must remain, restore the documented correct set rather than clearing everything.

**VERIFY:** repeat the search for that exact file; its unauthorized bit/capability is gone. `sudo`, `passwd` and required mount/application operations still work.

<a id="d28"></a>
### D28 — Distinguish missing owners from modified packages

**CHECK — commands**

~~~bash
sudo find /etc /usr /opt -xdev \( -nouser -o -nogroup \) -ls 2>/dev/null
dpkg --audit
sudo dpkg -V
dpkg-divert --list
~~~

These are different checks: `-nouser/-nogroup` means a numeric owner no longer has an account/group; `dpkg-query -S /exact/path` means whether a package owns the path. An administrator's local file may be absent from dpkg while still having a perfectly valid owner. `dpkg -V` reports detectable metadata/content differences; modified configs may be intentional, and no output is not a full malware clearance.

**FIX:** restore an orphan file's owner only when its intended owner is known (`sudo chown ACCOUNT:GROUP /exact/path`). For a confirmed modified packaged **binary**, check `apt-cache policy PACKAGE`, then `sudo apt install --reinstall PACKAGE` after D14. Reinstallation normally **preserves modified `/etc` conffiles**; edit/restore the exact bad config instead of assuming reinstall repaired it. An unexplained `dpkg-divert` can redirect repairs: use [D71](#d71) before replacing that path.

**VERIFY:** `dpkg -V PACKAGE` no longer reports the repaired binary, `dpkg --audit` is empty, and the actual app/service works. Do not delete every unowned or non-packaged file.

<a id="d29"></a>
### D29 — Remove an unauthorized immutable flag that blocks a repair

**Use when an expected root edit says “Operation not permitted.”**

~~~bash
sudo lsattr -d /etc/passwd /etc/shadow /etc/sudoers /etc/hosts
~~~

An `i` flag prevents modification; `a` permits append-only changes. These may be intentional. Record the flags, then, only for a confirmed unauthorized obstruction:

~~~bash
sudo chattr -i /exact/file
~~~

Use `-a` only for an unwanted append-only flag. Make the intended edit, then repeat `lsattr -d /exact/file`. Restore an intentional flag with `chattr +i`/`+a` if it was temporarily removed for maintenance. Do not remove flags recursively or change storage/filesystem permissions to suppress an error.

<a id="d30"></a>
### D30 — Remove malicious cron and at jobs

**CHECK — commands**

~~~bash
sudo cat /etc/crontab
sudo ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
sudo crontab -l
sudo ls -la /var/spool/cron/crontabs
sudo atq 2>/dev/null
~~~

Read each listed user's crontab with `sudo crontab -u ACCOUNT -l`, and each unfamiliar file in `/etc/cron.d`. Legitimate package updates/backups are expected. A job launching a shell/downloader from `/tmp`, a hidden home script, or a user-writable root script needs investigation. Open the referenced script and check `dpkg-query -S /exact/path` / `namei -l /exact/path` before deciding.

**FIX:** preserve the exact job text, then `sudo crontab -u ACCOUNT -e` → choose nano if prompted → delete only the malicious line → save. For `/etc/crontab` or `/etc/cron.d/FILE`, back up and edit that file; keep its required username field and other jobs. Do not use `crontab -r` to wipe every job. For an at job, inspect `sudo at -c JOB_NUMBER`; remove only a confirmed unwanted job with `sudo atrm JOB_NUMBER`.

**VERIFY:** the specific job is absent from `crontab -l`/`atq`; required jobs remain. Removing the schedule does not stop a payload already running: trace its service/process with D23/D31 and stop the identified process as appropriate. Do not kill processes by a broad name match.

<a id="d31"></a>
### D31 — Stop malicious systemd units and activation triggers

**CHECK — commands**

~~~bash
systemd-delta
systemctl list-unit-files --state=enabled
systemctl list-timers --all
systemctl list-sockets --all
sudo ls -la /var/lib/systemd/linger
~~~

For an unknown unit:

~~~bash
systemctl cat UNIT
systemctl show UNIT -p FragmentPath -p DropInPaths -p ExecStart -p ExecStartPre -p User -p EnvironmentFiles
~~~

Package units normally live under `/lib/systemd/system` or `/usr/lib/systemd/system`; authorized local units/drop-ins can live in `/etc/systemd/system`. Red flags: root launches a download, hidden `/home` or `/tmp` script; a local override replaces a known executable; the executable/EnvironmentFile or a parent is writable by ordinary users. Check the exact target with `dpkg-query -S` and `namei -l`. Desktop user services are not inherently malicious.

**FIX — whole confirmed planted unit**

1. Record the unit/trigger names and original files. **Stop and disable its timer/socket/path trigger first**, then `sudo systemctl disable --now UNIT` while the unit still exists. A static unit may not be disable-able; stop it and remove its malicious activation trigger instead.
2. After it is stopped, move only the planted **local** unit/drop-in out of its search path: `sudo mv -- /etc/systemd/system/FILE /root/cp-quarantine/`.
3. Run `sudo systemctl daemon-reload`.
4. If only a drop-in was malicious, restore the legitimate service using its original unit and test it. Do not move the vendor unit.
5. For unauthorized lingering, `sudo loginctl disable-linger ACCOUNT`; preserve lingering when the README requires user services after logout.

**VERIFY:** `systemctl is-active UNIT` is inactive for the removed unit, its activation trigger is disabled/absent, and its listener/process does not return. `systemctl --failed` has no newly broken required unit. Restore the exact saved file, `daemon-reload`, and original enabled/active state if a legitimate service was changed incorrectly.

<a id="d32"></a>
### D32 — Remove shell aliases, startup payloads and PATH hijacks

**CHECK — commands**

~~~bash
sudo grep -RnsE 'alias sudo|LD_PRELOAD|LD_LIBRARY_PATH|PATH=|BASH_ENV|curl.*bash|wget.*sh' /etc/profile /etc/profile.d /etc/bash.bashrc /home/*/.bashrc /home/*/.profile /root/.bashrc 2>/dev/null
builtin type -a sudo apt passwd ls
sudo find /home -maxdepth 4 -type f -path '*/.config/autostart/*' -print 2>/dev/null
~~~

A normal `~/.local/bin` PATH entry is fine. A fake `sudo` function/alias, root PATH including an ordinary user's writable folder, or an autostart `Exec=` launching an unapproved hidden/downloaded payload is a finding. Read a candidate desktop file with `sudo sed -n '1,160p' /exact/file`; do not run it.

**FIX:** back up and edit the exact startup file, deleting only the malicious alias/function/export/command. For a confirmed standalone planted `.desktop` autostart entry, move that file to `/root/cp-quarantine/`; leave normal app launchers alone. If `sudo` was aliased in the current shell, run `unalias sudo`; if it was a shell function, `unset -f sudo`. Run `hash -r` to clear cached paths after correction.

**VERIFY:** open a new terminal and run `builtin type -a sudo apt passwd ls` again; the first resolved executable is the intended trusted system command. A fresh desktop login does not restart the removed payload. Do not source an unreviewed startup file just to test it.

<a id="d33"></a>
### D33 — Repair hosts/DNS only when the values are wrong

**CHECK — commands**

~~~bash
cat /etc/hosts
readlink -f /etc/resolv.conf
nmcli connection show --active
nmcli device show | grep -E 'IP[46].DNS|IP[46].DOMAIN'
getent hosts packages.linuxmint.com
~~~

Keep normal localhost (`127.0.0.1`, `::1`) and machine-hostname entries. A required domain redirected to an unrelated IP or `0.0.0.0` is a lead; compare the README/internal DNS before removing it.

**FIX — hosts:** back up `/etc/hosts`, then `sudo nano /etc/hosts`; remove only the unauthorized name/IP mapping. Keep required lab/internal entries.

**FIX — DNS:** in the network applet → **Network Connections / Edit Connections**, choose the active profile → IPv4/IPv6 Settings. If the README expects DHCP-provided DNS, restore **Automatic (DHCP)** and remove only the planted manual DNS entry. If it specifies static/internal DNS, enter those exact servers instead. Do not replace domain DNS with public DNS. Apply at the VM console; reconnection can interrupt traffic. Do not overwrite `/etc/resolv.conf` if NetworkManager/systemd manages its symlink.

**VERIFY:** `getent hosts REQUIRED_HOST` resolves to the expected address, the required site/share opens, and `getent hosts packages.linuxmint.com` works when Internet DNS is allowed. A lookup alone does not prove an address is correct; compare the expected service. Restore the saved hosts/profile values if service access breaks.

<a id="d34"></a>
### D34 — Correct sysctl values without applying unreviewed files

**CHECK — read-only commands**

~~~bash
sysctl kernel.randomize_va_space net.ipv4.tcp_syncookies net.ipv4.ip_forward
sudo grep -RnsE 'randomize_va_space|tcp_syncookies|ip_forward|accept_redirects|send_redirects|accept_source_route' /etc/sysctl.conf /etc/sysctl.d /usr/lib/sysctl.d 2>/dev/null
~~~

Do **not** run `sysctl --system` as a check: it applies every configuration file, including any planted setting. A normal workstation baseline is ASLR `2`, TCP SYN cookies `1`, and forwarding `0`; a required router/VPN/container gateway may need forwarding `1`.

**FIX:** back up and edit the exact conflicting local file. If a local baseline file is needed, open `sudo nano /etc/sysctl.d/99-cp-workstation.conf` and use:

~~~ini
kernel.randomize_va_space = 2
net.ipv4.tcp_syncookies = 1
~~~

For a machine confirmed to be a workstation with no routing/VPN/container gateway role, also use:

~~~ini
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
~~~

Do not leave the same setting weakened in a later file or `/etc/sysctl.conf`. `default` affects newly created interfaces; for an existing interface, check `ip -br link` and `sysctl net.ipv4.conf.INTERFACE.accept_redirects`/`send_redirects`/`accept_source_route`. Add the corresponding exact interface keys at `0` if the workstation baseline requires them. Keep IPv6 enabled; do not set blanket reverse-path filtering on a multihomed/routed host.

**Apply only the reviewed file:** `sudo sysctl -p /etc/sysctl.d/99-cp-workstation.conf` (or the exact existing file you edited after reviewing all its lines). Record previous runtime values first. This is a **FIX**, not a read-only check.

**VERIFY:** repeat `sysctl` for each changed key and test network/required services. Recheck after any permitted final reboot. To undo, restore the file and each changed runtime value with `sudo sysctl -w KEY=OLD_VALUE`; restoring a file alone does not restore the running kernel setting.

<a id="d35"></a>
### D35 — Keep logs working and test a new event

**CHECK — commands**

~~~bash
systemctl status systemd-journald rsyslog --no-pager
sudo journalctl -b -n 30 --no-pager
sudo grep -RnsE '/dev/null|stop|discard|Storage=' /etc/rsyslog.conf /etc/rsyslog.d /etc/systemd/journald.conf /etc/systemd/journald.conf.d 2>/dev/null
~~~

Journald should run. Rsyslog and `/var/log/auth.log` may be absent on a journal-only image; absence alone is not failure. Do not truncate logs. A rule discarding all authentication logs needs repair, while a narrow intentional filter may be normal.

**FIX:** for installed, README-required rsyslog that was disabled, `sudo systemctl enable --now rsyslog`. Back up and edit only a confirmed discard/unauthorized forwarding line. Validate rsyslog before reload: `sudo rsyslogd -N1`; only if it reports a clean validation, `sudo systemctl restart rsyslog`. For an unauthorized `Storage=none` in journald config, restore `Storage=auto` or the README's persistent setting in the exact effective file, then `sudo systemctl restart systemd-journald`.

**VERIFY — commands**

~~~bash
logger -t cp-check 'logging verification'
sudo journalctl -t cp-check -n 5 --no-pager
~~~

The new event should appear. If a text syslog is required, also check `sudo tail /var/log/syslog`. Retain the score and required log destinations; remote retention details are [D75](#d75).

<a id="d36"></a>
### D36 — Restore AppArmor without breaking required applications

**CHECK — commands**

~~~bash
sudo aa-status
cat /sys/module/apparmor/parameters/enabled
cat /proc/cmdline
sudo grep -RnsE 'apparmor=0|security=none' /etc/default/grub /etc/default/grub.d 2>/dev/null
~~~

AppArmor's kernel flag should normally be `Y`. Some profiles may deliberately be in complain mode; unconfined services do not all have packaged profiles. Install `apparmor-utils` only if you need its commands and package operations have finished.

**FIX:** if installed but disabled, `sudo systemctl enable --now apparmor`. For a specific existing profile required to enforce, use `sudo aa-enforce /etc/apparmor.d/EXACT_PROFILE` and test its service immediately. Do not enforce every profile blindly or generate a new profile mid-round.

If GRUB includes a planted `apparmor=0` / `security=none`, back up and edit the source file with nano; remove only that argument from the quoted `GRUB_CMDLINE_LINUX...` value, preserve all others, then `sudo update-grub`. This boot-argument fix needs a permitted reboot to affect the running kernel; schedule it for D79.

**VERIFY:** `aa-status` shows the intended profile enforced. A daemon already running unconfined may need a controlled restart after loading the profile: validate its own configuration first, then `sudo systemctl restart UNIT` for the exact affected required service. Find its PID with `systemctl show UNIT -p MainPID` and inspect `sudo cat /proc/PID/attr/current`; it should name the intended profile, not `unconfined`. Test its real client operation immediately. If a legitimate action is blocked, inspect `sudo journalctl -k -b | grep -i apparmor`; restore that profile's previous mode/config while resolving the specific denial. Do not disable AppArmor globally.

<a id="d37"></a>
### D37 — Disable unwanted removable-media autorun

**GUI, Cinnamon/Nemo:** open File Manager → **Edit → Preferences → Behavior / Media** (label varies). Disable automatically opening/running inserted media if required by the README; keep mounting required forensic media available.

**Terminal alternative — current desktop user, no sudo**

~~~bash
gsettings list-schemas | grep -E 'org\.(cinnamon|gnome)\.desktop\.media-handling'
~~~

Use the installed schema, for example Cinnamon when it exists:

~~~bash
gsettings get org.cinnamon.desktop.media-handling autorun-never
gsettings set org.cinnamon.desktop.media-handling autorun-never true
~~~

If only `org.gnome.desktop.media-handling` exists, substitute that schema. Run `gsettings list-keys SCHEMA` first if a key is missing. Disabling `automount`/`automount-open` is an additional policy choice, not automatically required to block autorun; set either to `false` only when requested. These are per-user settings; all-user dconf enforcement is D55.

**VERIFY:** `gsettings get` reports the intended value. Required storage still mounts manually. Do not disable udisks/USB drivers to enforce a desktop preference.

<a id="d38"></a>
### D38 — Optional explicit policy: core dumps and Ctrl+Alt+Del

**Skip during the core pass unless the README requires these settings.**

For no core dumps, check `ulimit -Hc` and `grep -Rns core /etc/security/limits.conf /etc/security/limits.d`. In a new `/etc/security/limits.d/99-cp-core.conf`, the user-session policy is:

~~~text
* soft core 0
* hard core 0
root soft core 0
root hard core 0
~~~

This needs the normal `pam_limits.so` session handling; verify from a fresh login. If `systemd-coredump` is actually installed and this policy is required, run `sudo install -d -m 755 /etc/systemd/coredump.conf.d`, then `sudo nano /etc/systemd/coredump.conf.d/99-cp.conf`. Configuration:

~~~ini
[Coredump]
Storage=none
ProcessSizeMax=0
~~~

Do not install systemd-coredump only to disable it. These settings do not retroactively erase old evidence.

For a README rule disabling the console Ctrl+Alt+Del reboot, inspect `systemctl status ctrl-alt-del.target`, then use `sudo systemctl mask ctrl-alt-del.target`. Undo with `sudo systemctl unmask ctrl-alt-del.target`. Desktop keybindings and systemd's rapid-key emergency behavior are separate; do not claim this disables every physical-console reboot route.

**VERIFY:** fresh-session `ulimit -Hc` is `0` if applied; the required target is masked if applied. Do not test emergency reboot shortcuts during active work.

<a id="d39"></a>
### D39 — Core checkpoint — choose only evidenced remaining work

Record score/time and any penalty immediately. Retest the last affected account/service. At about **3:35**, switch to D79/D80 even if optional cards remain.

If core checks are done early, choose an optional card only for a README task or a concrete finding: unknown listener → service card; setting reverts → dconf/LightDM/Firefox card; a root process launches from `/tmp` → systemd/cron card. Do not repeat full-disk searches or apply random boot/mount changes because the score is below 100.

## 6 · Final verification — reserve the last 25 minutes

<a id="d79"></a>
### D79 — Final fresh-session and required-service tests

**At 3:35, stop new broad changes.** Keep the working admin/root console while you test:

1. Log in freshly as an approved ordinary user; desktop and required files/apps open.
2. In a fresh approved admin session, `sudo -k` then `sudo -v`: a password is requested and accepted.
3. Check guest/autologin and screen lock. Confirm a removed account cannot log in.
4. From an approved client, test every README-required website, file share, SSH login, print/FTP transaction or database action; a green service status alone is insufficient.
5. Run these checks:

~~~bash
systemctl --failed
sudo ss -lntup
sudo ufw status verbose
dpkg --audit
getent hosts packages.linuxmint.com
~~~

Use the active firewall's command if not UFW. Missing optional units/tools are N/A; new required-service failures are not. Check internal DNS too if the image uses it.

Reboot only if needed for installed updates/boot fixes, permitted, and enough time remains for recovery. Do not restore a Timeshift/VM snapshot as a routine scoring step. After a reboot, repeat login, firewall, required-service and score tests; confirm sysctl/AppArmor settings persisted.

**VERIFY:** required access/functions work in a **new** session, no unexplained penalty remains, and the final score is recorded. Close recovery only after these pass.

<a id="d80"></a>
### D80 — Final unresolved-only pass and handoff

Refresh the Scoring Report; wait for its normal update rather than stacking multiple edits immediately. Record final score/time, remaining issue, last exact change and the next test in the tracker. Keep forensic answers and credentials private.

If the score dropped, identify and undo the last relevant change using its saved file/value, then retest. If below maximum with no obvious clue, review the README's missed requirements and your unresolved list; do not disable more services or rewrite authentication at the deadline. Only the actual scorer can confirm a point gain.

<a id="optional"></a>
## 7 · Optional lookup cards — use only for a requirement or finding

These cards preserve the extra coverage without adding 38 tasks to the timed core route. A card with no applicable feature or clue is **N/A**. Do not spend the final verification window on new mount, boot or authentication policies.

[Network services](#d41) · [Privileged hooks](#d46) · [Boot/mounts](#d49) · [Desktop overrides](#d55) · [Access controls](#d60) · [D-Bus/time](#d68) · [Auditing](#d74)

<a id="d41"></a>
### D41 — Legacy inetd/xinetd remote-login services

**CHECK:** `systemctl list-sockets --all`; `sudo grep -nEv '^[[:space:]]*(#|$)' /etc/inetd.conf`; `sudo grep -RnsE 'service|disable|server' /etc/xinetd.d 2>/dev/null`. Look for prohibited telnet/rsh/rexec/rlogin listeners, not ordinary SSH.

**FIX:** if the entire legacy server is prohibited, simulate/removal through D17. If other required inetd services share it, back up `/etc/inetd.conf`, comment only the prohibited service line, and restart its **installed** unit (find it with `systemctl list-unit-files | grep inetd`). For xinetd, edit the corresponding service file to `disable = yes`, then `sudo systemctl restart xinetd` only if installed. Disable any separate activation socket shown in the listing too.

**VERIFY:** `sudo ss -lntup` no longer shows the unwanted port; other required inetd services still accept an approved client.

<a id="d42"></a>
### D42 — Required NFS exports and RPC access

**CHECK:** `sudo exportfs -v`; `sudo cat /etc/exports`; `sudo ls /etc/exports.d`; `sudo ss -lntup | grep -E ':(111|2049)\b'`. If NFS is absent/unrequired, do not install it; remove/disable the confirmed unwanted server using D17/D23.

For a required share, `*`/an overbroad client network or `no_root_squash` is a lead. Back up and edit its exact export file. Use the README's actual path and allowed client network. Example **configuration** (replace both placeholders; no space before the opening parenthesis):

~~~text
/EXACT/SHARE APPROVED_SUBNET(ro,sync,root_squash)
~~~

Use `rw` only when authorized clients need writes; keep other legitimate export options. Do not impose read-only on a required upload share. Apply with `sudo exportfs -ra`; read any errors and correct before continuing.

**VERIFY:** `sudo exportfs -v` shows the exact authorized network/options; an approved client can mount and perform its required read/write operation. Restrict RPC/firewall exposure as the actual NFS version requires; do not assume opening 2049 alone covers NFSv3.

<a id="d43"></a>
### D43 — CUPS printing and remote administration

**CHECK:** `systemctl status cups cups.socket cups.path cups-browsed --no-pager`; `sudo cupsctl`; `lpstat -p -d`. If no printing is required, disable each **present** CUPS activation unit plus service using D23; do not remove a required print service.

If only local printing is required, back up `/etc/cups/cupsd.conf`, then:

~~~bash
sudo cupsctl --no-remote-admin --no-remote-any --no-share-printers
sudo cupsd -t
~~~

If network printing is required, keep printer sharing and the approved clients; use `--no-remote-admin` only when remote administration is unrequired, and do not apply `--no-share-printers`. Review the existing `<Location /admin>` authorization and allowed client network in `sudo nano /etc/cups/cupsd.conf`; retain authenticated administrator access, not anonymous `Allow all`. Validate with `sudo cupsd -t` before `sudo systemctl restart cups`.

**VERIFY:** the required printer accepts a test job from an approved client; the remote admin page is not exposed beyond its intended access. Restore the saved config and retest if a required print queue fails.

<a id="d44"></a>
### D44 — Avahi, Bluetooth and other discovery

**CHECK:** `systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'`; `sudo ss -lntup | grep -E ':(5353|1900)\b'`. These support legitimate discovery; `.local` hostnames can depend on Avahi.

**FIX:** only if unrequired, disable the exact service and present socket via D23. For Avahi this may mean `sudo systemctl disable --now avahi-daemon.socket avahi-daemon.service`; for Bluetooth, turn it off in the desktop Bluetooth panel only if no required input device uses it. Do not disable a modem providing the competition connection.

**VERIFY:** required DNS/discovery/printer and input devices still work; the unwanted listener is absent. Undo by restoring only the recorded enabled/active states.

<a id="d45"></a>
### D45 — Container/virtualization groups and API sockets

**CHECK:** `getent group docker lxd incus libvirt kvm`; `sudo ss -lxnp | grep -Ei 'docker|podman|lxd|libvirt'`; `sudo ss -lntup | grep -E ':(2375|2376)\b'`. Ordinary desktop users should not control a rootful container API unless explicitly authorized.

**FIX:** remove the specific unauthorized human group membership using D07. For a Docker TCP listener, inspect `systemctl cat docker` and `/etc/docker/daemon.json`; remove a confirmed unapproved `tcp://...` listener from the **actual** command/config, preserving the legitimate Unix socket and required workloads. Validate JSON with `python3 -m json.tool /etc/docker/daemon.json` if that file exists; restart Docker only after checking disruption to required containers. Do not chmod the socket to 666.

**VERIFY:** only approved operators access the API, the unapproved TCP port is absent, and required VM/container applications still work. This is not a reason to remove container software named in the README.

<a id="d46"></a>
### D46 — Sudo include files, plugins and environment

**CHECK:** `sudo visudo -c`; `sudo grep -RnsE 'Plugin|secure_path|env_keep|exempt_group|SETENV|!authenticate' /etc/sudo.conf /etc/sudoers /etc/sudoers.d`. Use `namei -l /exact/file` on a suspect include/plugin path.

Expected: privileged rules/plugins are root-controlled; `secure_path` contains trusted directories, not `.` or an ordinary user's home. `LD_PRELOAD`, `LD_LIBRARY_PATH` or a user-controlled interpreter path should not be deliberately carried through sudo without a specific need.

**FIX:** use `sudo visudo` / `sudo visudo -f /etc/sudoers.d/FILE` to remove only an unauthorized `SETENV`, `!authenticate` or unsafe `env_keep` entry. Keep standard root/admin rules. Do not replace the normal sudoers plugin with an arbitrary library. Restore wrong owner/mode through D25; a modified packaged plugin binary uses D28.

**VERIFY:** `visudo -c` passes, `sudo -l -U ACCOUNT` matches the README, and fresh admin elevation works.

<a id="d47"></a>
### D47 — Injected loader preload and library paths

**CHECK:** `sudo cat /etc/ld.so.preload 2>/dev/null`; `sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d`. A missing preload file is normal. For an entry, inspect `dpkg-query -S /exact/library`, `namei -l /exact/library`, and its purpose; do not execute it.

A root process loading a library from a writable home/tmp path is a strong lead. **FIX:** back up the config and remove only the confirmed unauthorized preload/search-path line. Quarantine a confirmed planted unowned library after removing its reference; do not delete normal vendor libraries. Run `sudo ldconfig` only after the remaining config is reviewed. An already-running process may keep the old library mapped until restarted; restart only affected required services when safe.

**VERIFY:** the unwanted reference is absent; basic commands and required applications launch. Revisit after a permitted final reboot if loaded-process persistence was involved.

<a id="d48"></a>
### D48 — Logrotate scripts running as root

**CHECK:** `sudo grep -RnsE 'prerotate|postrotate|firstaction|lastaction|su |create' /etc/logrotate.conf /etc/logrotate.d`; `sudo logrotate --debug /etc/logrotate.conf`. Debug mode checks the plan without rotating logs.

Read the full stanza for a suspect hook. A normal daemon reload after rotation is expected; a download, home/tmp script, or user-writable hook running as root is a lead. Check `dpkg-query -S` and `namei -l` on its exact target.

**FIX:** back up/edit the exact config to remove only the planted command, or repair unauthorized write permissions with D26. Preserve rotation settings and legitimate reload commands. Do not force a rotation or delete logs as a test.

**VERIFY:** debug output has no new config error, the malicious command is absent, and required log files continue receiving events (D35).

<a id="d49"></a>
### D49 — systemd generators, tmpfiles and sysusers

**CHECK:** `sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null`; `systemd-delta`.

Generators can produce units; tmpfiles can create/delete files; sysusers can create accounts. Read local files and check their package owner. A rule creating an unauthorized UID 0 user, world-writable privileged path, or a generated root service launching `/tmp` code is a concrete lead. Being under `/etc` is not itself malicious.

**FIX:** back up and remove only the confirmed planted rule/command; quarantine a wholly planted unowned local file. Stop any existing malicious service first using D31. After reviewing generator files, `sudo systemctl daemon-reload` reruns generators; do not run an unknown generator directly.

**VERIFY:** removed account/path/unit is not recreated, required units remain, and `systemctl --failed` has no new failures. Do not run broad tmpfiles cleanup during the round.

<a id="d50"></a>
### D50 — Initramfs and legacy startup hooks

**CHECK:** `sudo grep -RnsE '(curl|wget|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null`; `sudo ls -la /etc/rc*.d`. Package hooks legitimately set up storage/network at boot; generic `sh` usage alone is not a finding.

**FIX:** for a confirmed malicious local `/etc/rc.local` command, back up and remove only that command. For an initramfs hook, verify its package/purpose and obtain experienced review before editing: a mistake can make the VM unbootable. After a verified initramfs source repair, `sudo update-initramfs -u -k all` rebuilds installed kernels; use it only with sufficient final recovery time and read errors. Do not delete vendor hooks or storage drivers to “clean” the image.

**VERIFY:** the malicious source and trigger are gone; any rebuilt boot image completes without errors. Runtime/boot behavior is only verified by a permitted reboot and required-service tests in D79. Skip speculative boot changes near the deadline.

<a id="d51"></a>
### D51 — GRUB arguments and authorized recovery

**CHECK:** `cat /proc/cmdline`; `sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_DISABLE_RECOVERY|GRUB_TIMEOUT' /etc/default/grub /etc/default/grub.d`. Unexpected `init=/bin/sh`/`init=/bin/bash` or security-disabling arguments are leads; a debug/recovery option alone needs context.

**FIX:** back up the exact source file, edit with nano, remove only the confirmed planted argument from its quoted command-line string, then run `sudo update-grub`. Do not directly edit generated `/boot/grub/grub.cfg`, invent a GRUB password or disable needed recovery access.

**VERIFY:** generated config no longer contains the planted argument. Current `/proc/cmdline` changes only after the permitted final reboot; then retest login/network. Restore the saved source and rerun `update-grub` if necessary.

<a id="d52"></a>
### D52 — Module-loading overrides

**CHECK:** `lsmod`; `sudo grep -RnsE '^[[:space:]]*(install|remove|blacklist|options)' /etc/modprobe.d /usr/lib/modprobe.d`; `sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null`.

An `install MODULE /bin/false` rule can be a legitimate way to disable an unused module. A directive executing a home/tmp download is different. Check package ownership and the required storage/network/virtualization role.

**FIX:** back up and edit only the confirmed planted directive or quarantine a wholly malicious unowned local file. Do not unload live network/storage drivers or strip every blacklist. Use `modprobe -n -v MODULE` to inspect the resulting action without loading it.

**VERIFY:** dry-run output no longer invokes the malicious command; required drivers remain loaded. Boot-time driver changes require D79 testing, not blind immediate removal.

<a id="d53"></a>
### D53 — Required mount restrictions and fstab

**CHECK:** `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS`; `findmnt --verify --verbose`; `sudo cat /etc/fstab`. Only add restrictions when the README requires them and the affected filesystem is already identified.

**FIX:** back up `/etc/fstab`; in the existing line, add only required comma-separated options such as `nodev,nosuid` (and `noexec` only where no app/package workflow needs execution). Preserve UUID/source, mount point, filesystem, existing options, dump and fsck fields. Do not invent a new `/tmp` partition or apply `noexec` to all of `/home`.

**VERIFY:** `findmnt --verify --verbose` reports no new error. If an immediate remount is required and supported, use `sudo mount -o remount /EXACT_MOUNT` only for that mount from the console, then check `findmnt /EXACT_MOUNT` and the required app. Do not run a blanket remount of every filesystem. Restore the exact previous options if functionality fails.

<a id="d54"></a>
### D54 — Temporary-directory sticky bits and payloads

**CHECK:** `stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm`; `sudo find /tmp /var/tmp /dev/shm -xdev -type f -perm /111 -ls 2>/dev/null`.

The shared directory baseline is root:root `1777`; repair an incorrect mode/owner with D25. Executable temporary files can be legitimate installers. For a suspicious file, use `file`, `stat`, `sha256sum`, and D30/D31 to find who launches it; do not run it.

**FIX:** stop the confirmed malicious job/service first, preserve needed evidence, then quarantine the exact planted file. Do not empty `/tmp` or delete every executable while programs/updates are running.

**VERIFY:** the malicious file/trigger does not return and required apps still work; temporary directories retain the sticky bit.

<a id="d55"></a>
### D55 — All-user Cinnamon screen-lock policy and dconf overrides

**Use only when an all-user enforced policy is required or D20's settings keep reverting.** D20 alone edits one user's profile.

**CHECK:** `sudo cat /etc/dconf/profile/user`; `sudo grep -RnsE 'lock-enabled|lock-delay|idle-delay' /etc/dconf/db 2>/dev/null`. Preserve existing managed databases and locks. If there is no user profile, the normal user database is implicitly `user-db:user`.

**FIX — existing local database or an ordinary unmanaged workstation:** create needed folders with `sudo install -d -m 755 /etc/dconf/profile /etc/dconf/db/local.d/locks`. In `sudo nano /etc/dconf/profile/user`, keep `user-db:user` first and retain existing system database entries; add `system-db:local` if absent. Do not replace a managed custom profile blindly.

Create/edit `/etc/dconf/db/local.d/00-cp-screenlock` with the README timeout (five-minute example):

~~~ini
[org/cinnamon/desktop/session]
idle-delay=uint32 300

[org/cinnamon/desktop/screensaver]
lock-enabled=true
lock-delay=uint32 0
~~~

To enforce rather than merely default these values, put the following exact paths in `/etc/dconf/db/local.d/locks/cp-screenlock`:

~~~text
/org/cinnamon/desktop/session/idle-delay
/org/cinnamon/desktop/screensaver/lock-enabled
/org/cinnamon/desktop/screensaver/lock-delay
~~~

Make the new policy files readable with `sudo chmod 644 /etc/dconf/profile/user /etc/dconf/db/local.d/00-cp-screenlock /etc/dconf/db/local.d/locks/cp-screenlock` and keep their directories root-owned `755`. Run `sudo dconf update`, then test after a new Cinnamon login. If a different system database already sets these keys, correct that managed source/order instead of adding competing files.

**VERIFY:** D20's `gsettings get` commands show the values for another approved user too; `gsettings writable org.cinnamon.desktop.screensaver lock-enabled` returns `false` when locked. Actual timed lock/unlock works. To undo newly created policy, remove only these new files, restore the prior profile if changed, run `dconf update`, and relogin.

<a id="d56"></a>
### D56 — LightDM layered configuration that defeats the GUI

**CHECK:** `sudo lightdm --show-config` lists the effective setting and source letters/files; `sudo grep -RnsE 'autologin-user|autologin-guest|allow-guest|SeatDefaults|Seat:' /etc/lightdm /etc/xdg/lightdm`.

**FIX:** use D19's values in the actual winning source/seat. A main `/etc/lightdm/lightdm.conf` setting can override a numbered drop-in, and a specific seat section may differ from `[Seat:*]`. Edit the conflicting local setting instead of appending endless `99-` files. Do not remove greeter/session configuration merely because it is unfamiliar.

**VERIFY:** `--show-config` reflects guest disabled and no unauthorized automatic username for the active seat. A new login requires the intended credentials. Leave display-manager restarts for the final window.

<a id="d57"></a>
### D57 — Firefox user.js and enterprise policy

**CHECK:** D22's `about:policies` and `about:support` identify active policy/profile. Locate files with:

~~~bash
sudo find /home /etc/firefox /usr/lib/firefox -type f \( -name user.js -o -name prefs.js -o -name policies.json \) -print 2>/dev/null
~~~

Other package formats use other paths; use the actual browser executable/profile rather than assuming APT. A `user.js` setting reapplies on restart; policy can lock the preference so the GUI cannot change it.

**FIX:** close Firefox, back up the exact file, remove only an unauthorized `user.js` preference or policy rule forcing unsafe browsing, proxy, extension or homepage behavior. Preserve the surrounding JSON and approved policies. For a policy file, validate syntax with `python3 -m json.tool /exact/policies.json` before reopening Firefox; a parse error means repair commas/braces, not delete the whole file.

**VERIFY:** `about:policies` shows no parsing errors, D22 protections stay on after restart, and required proxy/extensions/sites still work. Do not wipe the whole browser profile.

<a id="d58"></a>
### D58 — NetworkManager profile and resolver ownership

**CHECK:** `readlink -f /etc/resolv.conf`; `nmcli connection show --active`; `nmcli -f NAME,UUID,TYPE,DEVICE connection show`; `nmcli device show | grep -E 'IP[46].DNS|IP[46].DOMAIN'`.

Use D33 to edit only the active profile's wrong DNS/search values. A symlink to NetworkManager/systemd's generated resolver is normal; do not replace it with a hardcoded file. If a correct GUI change reverts, inspect the exact connection UUID and whether the profile uses static DNS or DHCP; do not edit an inactive similarly named profile.

**VERIFY:** after applying the profile from the console, internal and permitted external lookups resolve correctly and scoring connectivity remains. Keep profile secrets private; never use `--show-secrets` in notes.

<a id="d59"></a>
### D59 — Timeshift schedules and snapshot integrity

**CHECK:** open Menu → Administration → **Timeshift**; review the configured disk, schedule and retention. `sudo timeshift --list` lists existing snapshots. `sudo find /etc/cron.d /etc/cron.daily -iname '*timeshift*' -ls` locates relevant schedules.

Timeshift is a legitimate Mint recovery utility, not automatically prohibited software. **FIX:** correct only an unauthorized schedule/path or user-write permission on a root-run snapshot hook, using D26/D30. Keep required snapshots. Do not delete snapshots, start a time-consuming new backup or restore the image as a routine scoring action.

**VERIFY:** required snapshots are still listed, the approved schedule remains, and ordinary users cannot alter a privileged hook. A full restore can erase completed fixes and evidence; use file-level recovery for this guide's edits.

<a id="d60"></a>
### D60 — Sudo timeout and logging when specifically required

**CHECK:** `sudo grep -RnsE 'timestamp_timeout|logfile|!syslog|log_input|log_output' /etc/sudoers /etc/sudoers.d`; `sudo journalctl _COMM=sudo -n 10 --no-pager`.

An unlimited `timestamp_timeout=-1` is a lead when repeated password authentication is expected. **FIX:** use `sudo visudo -f /etc/sudoers.d/FILE` on the source file; set the README timeout. Example policy configuration: `Defaults timestamp_timeout=5` (minutes); `0` prompts every time if required. Remove only unauthorized logging-disabling options. Do not turn on full terminal input recording without a requirement; it can capture sensitive input.

**VERIFY:** `sudo visudo -c` passes; run `sudo -k` then `sudo -v` and confirm an authentication log/journal event. Preserve administrator rules and protected log permissions.

<a id="d61"></a>
### D61 — Restrict su to approved administrators when requested

**CHECK:** `sudo grep -nEv '^[[:space:]]*(#|$)' /etc/pam.d/su`; `getent group sudo`. If the README does not ask for a restriction, D06/D09 already cover ordinary admin/root policy.

**FIX:** back up `/etc/pam.d/su`. For a local sudo-admin policy, add/update one line **after the existing `pam_rootok.so` line and before common-auth**:

~~~text
auth required pam_wheel.so use_uid group=sudo root_only
~~~

`root_only` applies the restriction when switching to UID 0. Do not use `trust` (which can allow group members without a password), create an unrequested wheel group or overwrite the whole PAM file.

**VERIFY:** an ordinary nonmember cannot `su` to root; the intended admin path still works. If root's password is locked by design, normal root-password `su` already fails; approved `sudo` remains the admin route. Keep the recovery shell and restore this exact file if required access breaks.

<a id="d62"></a>
### D62 — cron.allow / cron.deny access policy

**CHECK:** `sudo ls -l /etc/cron.allow /etc/cron.deny 2>/dev/null`; read any existing file with `sudo cat`. If `cron.allow` exists, only its listed users may manage crontabs; otherwise `cron.deny` blocks listed users. This does not remove already installed jobs.

**FIX:** only when the README requires an allowlist, back up the existing control file and edit `/etc/cron.allow` to contain `root` and each approved scheduler username, one per line, with no commas. Use `sudo chown root:root /etc/cron.allow` and `sudo chmod 644 /etc/cron.allow`; ordinary users must not be able to edit the list. Preserve required maintenance/service users.

**VERIFY:** `crontab -l` from an approved ordinary user's own session is allowed (even if “no crontab”); a denied user receives an access error. Review existing malicious jobs separately in D30.

<a id="d63"></a>
### D63 — at job policy and exact queued-job removal

**CHECK:** `sudo atq`; `sudo cat /etc/at.allow /etc/at.deny 2>/dev/null`. Inspect a listed job with `sudo at -c JOB_NUMBER`; do not run its body as a test.

**FIX:** delete only a confirmed unwanted queued job with `sudo atrm JOB_NUMBER`. If the README requires an at allowlist, edit `/etc/at.allow` to list root and exact approved scheduler users, one per line; protect it root:root `644`. When an allow file exists it takes priority over the deny file. Do not disable atd if required jobs use it or install at solely to satisfy this optional check.

**VERIFY:** the removed job is absent from `sudo atq`; required jobs remain. Access-list changes do not retroactively remove queued jobs.

<a id="d64"></a>
### D64 — Root console policy and securetty

**CHECK:** `sudo grep -Rns 'pam_securetty' /etc/pam.d`; `sudo cat /etc/securetty 2>/dev/null`. The file matters only when the active PAM login path loads `pam_securetty`; it does not control SSH. Absence alone is not a vulnerability.

**FIX:** if the README explicitly restricts root to named consoles and this PAM module is already used, back up `/etc/securetty` and retain only the permitted terminal names (for example `tty1`, without `/dev/`). Preserve the actual authorized recovery console. Do not add a new module or empty the file speculatively; on Mint, locked root password plus sudo may already be the intended policy.

**VERIFY:** the required approved console/admin route works; D40 separately enforces remote root policy. Do not test by closing the only working recovery session.

<a id="d65"></a>
### D65 — Default umask and inherited ACLs

**CHECK:** `umask`; `grep -RnsE 'umask|UMASK' /etc/login.defs /etc/profile /etc/profile.d /etc/bash.bashrc`; `getfacl -p /home/ACCOUNT`. `027` normally produces new files no broader than `640` and directories `750`, unless an application/default ACL changes them. Shared project directories may deliberately allow group writes.

**FIX:** use the README mask. In the actual source, set `UMASK 027` in `login.defs` where `pam_umask` consumes it, or `umask 027` in the existing shell policy. Do not append multiple conflicting rules. For a named malicious default ACL, remove only that entry with `sudo setfacl -x d:u:ACCOUNT /exact/directory`; preserve legitimate shared-folder ACLs.

**VERIFY:** after a fresh user login, run `umask`; create a new ordinary file/directory in that user's home and inspect with `stat -c '%a %n' /exact/test/file /exact/test/directory`, then remove only those test objects. A changed umask does not repair existing files.

<a id="d66"></a>
### D66 — Home dotfiles, startup files and SSH permissions

**CHECK — reaches autostart files at depth four**

~~~bash
sudo find /home -maxdepth 4 -type f \( -name '.profile' -o -name '.bashrc' -o -path '*/.config/autostart/*' -o -path '*/.ssh/*' \) -ls 2>/dev/null
~~~

Use `namei -l /exact/file` for parent/symlink permissions. The home/.ssh directory should not let unrelated users replace keys/startup scripts; authorized collaboration folders may be shared.

**FIX:** remove the exact planted startup command via D32, the unauthorized key via D40, or the offending write bit/ACL via D26. A user's `.ssh` is normally mode `700` and authorized_keys `600`, owned by that user. Do not recursively assign root ownership or 700 to every home file.

**VERIFY:** a fresh session starts cleanly, required keys/apps work, and unauthorized users cannot replace the changed file.

<a id="d67"></a>
### D67 — X11 network listening and access control

**CHECK:** from the actual desktop user run `xhost`; inspect `sudo ss -lntup | grep -E ':60[0-9][0-9]\b'`. An “access control disabled” display or network X server needs context. SSH X11 forwarding is a separate controlled feature.

**FIX:** when direct network X access is unrequired, re-enable X access control with `xhost -` from the desktop user. Remove only a planted startup `xhost +` command using D32. In LightDM's actual seat source set `xserver-allow-tcp=false` if it was inappropriately enabled; follow D19's final-login timing. Do not delete `.Xauthority` or disable required SSH forwarding to solve direct X listening.

**VERIFY:** `xhost` says access control is enabled, unneeded X TCP listeners are absent after a new session, and local desktop apps still open.

<a id="d68"></a>
### D68 — D-Bus policy and activation files

**CHECK — commands**

~~~bash
sudo find /etc/dbus-1 /usr/share/dbus-1 /usr/local/share/dbus-1 -type f \( -name '*.conf' -o -name '*.service' \) -printf '%m %u:%g %p\n' 2>/dev/null
sudo grep -RnsE 'send_destination|own=|<policy|Exec=|User=|SystemdService=' /etc/dbus-1 /usr/share/dbus-1 /usr/local/share/dbus-1 2>/dev/null
~~~

For a candidate, read the **whole file**, then `dpkg-query -S /exact/file`, `namei -l /exact/file`, and `systemctl cat UNIT` for its activation unit. Expected: trusted root-controlled executable/unit, no ordinary-user-writable parent. Local `/etc` overrides may be legitimate; package policy commonly lives under `/usr/share/dbus-1`.

A wildcard allow is **not automatically malicious**: inspect its enclosing `<policy user="...">`, `group`, or `context`; root rules may legitimately be broad, and an application may authorize a permitted bus request separately through polkit. An ordinary-user/default policy granting ownership of arbitrary names or a planted privileged activation target needs investigation. Do not delete grep matches blindly.

**FIX:** back up and remove only the confirmed unauthorized rule/block. Quarantine a wholly planted **unowned local** activation file and its identified payload after stopping any running malicious unit via D31. Restore a modified packaged binary via D28; reinstallation normally preserves modified `/etc` conffiles, so edit/restore the exact bad conffile separately. Never disable dbus, polkit, udisks2 or NetworkManager as blanket hardening.

After a reviewed XML policy change, ask the running bus to reload and read its reply:

~~~bash
sudo dbus-send --system --print-reply --type=method_call --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.ReloadConfig
~~~

**VERIFY:** no reload error; `busctl --system list` works; network management, desktop authentication and required device mounting still work. `systemctl --failed` shows no new required-service failure. If reload fails, restore the exact file before trying again.

<a id="d69"></a>
### D69 — Use one correct time-sync service

**CHECK:** `timedatectl status`; `systemctl is-active systemd-timesyncd chrony ntp`; `timedatectl timesync-status` for timesyncd, or `chronyc sources -v` for chrony.

**FIX:** keep the installed selected daemon. If ordinary automatic network time was disabled, use `sudo timedatectl set-ntp true` only when that mechanism is the intended one. For timesyncd, edit the effective source in `/etc/systemd/timesyncd.conf` / its drop-ins; put `NTP=APPROVED_SERVER` under `[Time]`, then `sudo systemctl restart systemd-timesyncd`. For chrony, edit the approved `server`/`pool` line in `/etc/chrony/chrony.conf`, then `sudo systemctl restart chrony`. Replace the placeholder with the README server; preserve the distribution pool when no replacement is required.

**VERIFY:** clock reports synchronized after it has time to sync; approved sources are in use and certificates/log timestamps make sense. Keep the image timezone and domain time hierarchy; do not run competing daemons or arbitrarily set the date.

<a id="d70"></a>
### D70 — udev/polkit USB rules and automount

**CHECK:** `sudo grep -RnsE 'RUN\+=|PROGRAM=|MODE="0666"|polkit.Result.YES' /etc/udev/rules.d /etc/polkit-1/rules.d 2>/dev/null`; `systemctl status udisks2 --no-pager`.

Read the complete local rule and its package owner. A rule running an unapproved writable script on USB insertion, or granting all users privileged disk access, is a concrete lead. Device-specific packaged rules and read access can be legitimate.

**FIX:** back up/edit only the confirmed planted rule or quarantine a wholly malicious unowned local file. For a udev rule edit, `sudo udevadm control --reload-rules` loads the corrected rules for future events; do not trigger all hardware blindly. Use D37 for desktop autorun policy instead of disabling udisks/USB.

**VERIFY:** required keyboard, storage and mounting still work; the unauthorized trigger/grant is gone. Do not unplug the only keyboard/storage to test under time pressure.

<a id="d71"></a>
### D71 — APT hooks, diversions and package repairs

**CHECK:** `sudo grep -RnsE 'Pre-Invoke|Post-Invoke|DPkg::' /etc/apt/apt.conf /etc/apt/apt.conf.d`; `dpkg-divert --list`; `apt-cache policy PACKAGE`.

A normal package may refresh icon/man caches. A hook running `/tmp`/home code, downloading a shell, changing passwords or undoing a security setting is a concrete lead. Read the exact file; confirm owner with `dpkg-query -S`. A diversion may be legitimate local customization; inspect both original and replacement paths before reinstalling.

**FIX:** back up and remove only a confirmed malicious hook line/block before the next apt run. If an entire unowned local hook file is planted, quarantine it. For a confirmed malicious **local** diversion, stop using the replacement, preserve both files, and have an experienced teammate plan `dpkg-divert --remove --rename /EXACT/PATH` only after checking which file would be overwritten; do not paste it blindly. Restore the owning binary via D28 after trusted repositories are verified.

**VERIFY:** `dpkg --audit` is clean, the unauthorized hook/diversion is gone, and the repaired package runs. Do not edit vendor maintainer scripts under `/var/lib/dpkg/info` without a specific verified finding.

<a id="d72"></a>
### D72 — Command alternatives and symlink targets

**CHECK:** `builtin type -a sudo apt passwd ls`; `update-alternatives --get-selections`; `readlink -f /exact/command`. A local command wrapper is not automatically wrong, but privileged commands must not resolve first to an ordinary user's writable executable.

**FIX:** remove a malicious alias/function using D32. For a legitimate alternatives-managed group with a wrong target, run `sudo update-alternatives --config NAME`, read the offered paths, and choose the intended trusted installed program; do not invent links manually. Repair a confirmed tampered package binary using D28.

**VERIFY:** a fresh shell resolves the command to its intended executable; its parent path is root-controlled and required applications still open. Do not change alternatives merely because your preferred editor/browser differs.

<a id="d73"></a>
### D73 — Secure Boot and module signatures — inspection only

**CHECK:** `mokutil --sb-state 2>/dev/null`; `cat /sys/kernel/security/lockdown 2>/dev/null`; `sudo journalctl -k -b | grep -i 'module verification'`.

Record whether the VM even supports UEFI/Secure Boot. An unsigned driver or disabled Secure Boot is not automatically a scored flaw. **Do not toggle firmware settings, enroll keys or remove working drivers during the four-hour pass** unless the scenario explicitly provides that task and a tested recovery method. These changes can prevent the VM from booting and cannot be safely reduced to a universal paste block.

**VERIFY:** record N/A or the specific requirement/finding; keep required storage/network/graphics drivers operational. Use D36 for the ordinary AppArmor task rather than treating firmware policy as a substitute.

<a id="d74"></a>
### D74 — Required auditd rules and a real audit event

**Skip if auditd is absent and no audit requirement exists.** If explicitly required but missing, after D14 and other package jobs finish run `sudo apt install auditd`, then `sudo systemctl enable --now auditd`. Use the same enable/start command for an installed required collector that is stopped. CHECK: `sudo auditctl -s`; `sudo auditctl -l`; `sudo ls -l /etc/audit/rules.d`. If `enabled 2`, rules are immutable until reboot; do not fight that setting mid-round.

**FIX:** restore the README's exact required rules. For a specific requirement to audit identity-file changes, open `sudo nano /etc/audit/rules.d/50-cp-identity.rules`. The worked configuration is:

~~~text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/gshadow -p wa -k identity
~~~

Do not duplicate existing watches. `sudo augenrules --check` only tells whether generated rules differ; **it does not validate rule syntax**. Load reviewed rules with `sudo augenrules --load`, read all load errors, then `sudo auditctl -l` to confirm the actual loaded rules. Do not set immutable mode solely for this guide.

**VERIFY:** after the next legitimate account/group change, `sudo ausearch -k identity -ts recent` contains the event. Do not intentionally alter shadow just to produce a test. Required service/user administration must still work.

<a id="d75"></a>
### D75 — Remote logging and journal retention

**CHECK:** `sudo grep -RnsE 'Storage=|SystemMaxUse=|ForwardToSyslog|omfwd|@@|@' /etc/systemd/journald.conf /etc/systemd/journald.conf.d /etc/rsyslog.conf /etc/rsyslog.d 2>/dev/null`. Read complete matching rules; not every `@` is a forwarding target.

**FIX:** preserve README-required central logging; remove only an unauthorized receiver/destination in the exact backed-up file. For an explicit persistent journal requirement, run `sudo install -d -m 755 /etc/systemd/journald.conf.d`, then open `sudo nano /etc/systemd/journald.conf.d/99-cp.conf`. Put these settings in that file:

~~~ini
[Journal]
Storage=persistent
~~~

Save, then run `sudo systemctl restart systemd-journald` and `sudo journalctl --flush`. Use a README disk quota if given; do not invent unlimited retention.

Validate rsyslog using `sudo rsyslogd -N1` before restarting it. **VERIFY:** D35's new logger event appears locally and at the required receiver when you have authorized access. `journalctl --disk-usage` shows storage usage; don't vacuum/clear evidence to gain space without a specific need.

<a id="d76"></a>
### D76 — Unauthorized NetworkManager profiles and secrets

**CHECK:** `nmcli -f NAME,UUID,TYPE,AUTOCONNECT,DEVICE connection show`; `nmcli connection show --active`. Determine the active connection before editing. Never print stored passwords with `--show-secrets`.

**FIX:** for a confirmed unauthorized **inactive** profile, stop it auto-connecting with `sudo nmcli connection modify UUID connection.autoconnect no`; replace UUID with the exact listed identifier. Delete the exact profile using `sudo nmcli connection delete UUID` only if removal is required and any needed settings are saved. Do not delete the active competition network profile to clear “extra” entries.

**VERIFY:** the unwanted profile no longer auto-connects/appears as required, the active profile remains, and DNS/scoring connectivity works. Use D33 for specific DNS corrections.

<a id="d77"></a>
### D77 — IPv6 firewall and listener parity

**CHECK:** `sudo grep '^IPV6=' /etc/default/ufw`; `sudo ufw status verbose`; `sudo ufw status numbered`; `ip -6 addr`; `sudo ss -lntup`.

A listener on `[::]` can remain reachable over IPv6 even if IPv4 is filtered. **FIX:** if UFW is the selected manager and IPv6 was improperly excluded, back up `/etc/default/ufw`, set `IPV6=yes`, then from the console `sudo ufw reload` and inspect both IPv4 and IPv6 rules. Keep the required allowances before applying. For custom nftables, preserve essential ICMPv6 neighbor/router discovery while restricting unneeded application ports; seek ruleset-specific review instead of copying an incomplete drop policy.

**VERIFY:** required IPv6 clients work where the image uses them; unintended inbound services are filtered on both families. Do not disable IPv6 or delete all ICMPv6 as a shortcut.

<a id="d78"></a>
### D78 — Confirm ownership of an unfamiliar executable

**CHECK — replace the exact path**

~~~bash
dpkg-query -S /exact/path
stat /exact/path
sha256sum /exact/path
namei -l /exact/path
~~~

No package result can mean a legitimate locally installed program; a hash by itself does not say whether a file is safe. Correlate its README role, contents/type, launcher and permissions.

**FIX:** confirmed modified packaged binary → D28; planted local startup file → D30/D31/D32; wrong write permission → D26. Stop the actual malicious launch trigger before moving its payload. Do not execute an unknown binary to identify it or upload private image files to a public scanner.

**VERIFY:** the exact confirmed finding is gone, its trigger cannot recreate it, and the required application/service still works.

<a id="field-cards"></a>
## Repair shortcuts

The former duplicate field cards are consolidated into their working steps: [permissions](#d25), [firewall](#d24), [systemd](#d31), [package integrity](#d28). Complete the repair once, then return to the timed route.

## Official references

- [Linux Mint Update Manager](https://linuxmint-user-guide.readthedocs.io/en/latest/mintupdate.html) — installed-release updates and kernel behavior.
- [Ubuntu pwquality.conf](https://manpages.ubuntu.com/manpages/noble/man5/pwquality.conf.5.html) · [pam-auth-update](https://manpages.ubuntu.com/manpages/noble/man8/pam-auth-update.8.html) · [pam_faillock](https://manpages.ubuntu.com/manpages/jammy/man8/pam_faillock.8.html) — policy options and control flow; check the installed release's `man` page.
- [Linux-PAM password history](https://github.com/linux-pam/linux-pam/blob/master/modules/pam_pwhistory/pam_pwhistory.8.xml) — history module order and options.
- [Ubuntu OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [Ubuntu firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/) — effective SSH configuration and firewall behavior.
- [LightDM configuration](https://github.com/ubuntu/lightdm/blob/main/data/lightdm.conf) · [Cinnamon desktop schemas](https://github.com/linuxmint/cinnamon-desktop/tree/master/schemas) — correct desktop/display-manager keys.
- [D-Bus daemon policy](https://dbus.freedesktop.org/doc/dbus-daemon.1.html) · [polkit rules](https://polkit.pages.freedesktop.org/polkit/polkit.8.html) — policy context and authorization.

These references explain settings; they are not CyberPatriot scoring keys. Verify on the actual permitted practice/competition image before relying on runtime behavior.
