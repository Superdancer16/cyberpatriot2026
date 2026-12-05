# Debian 12 — 21 niche checks (D40–D60)

Use this after D38 in the [main Debian guide](debian.md). These are targeted, low-frequency checks—not a mandate to disable every feature. Compare with the image README, installed roles, package ownership and actual clients. Preserve forensic evidence. After each applicable task: fix only a confirmed issue, verify the behavior, refresh the score, and move on.

Research basis: public CyberPatriot practice-image fixtures explicitly plant examples such as a fake sudo alias, unauthorized UID-0 account, SUID find, PAM bypass, cron payload, ld.so.preload, SSH overrides, dconf/LightDM overrides, Firefox safe-browsing downgrades, weak sysctl values and package holds. Historical high-scoring competitor guidance emphasizes treating the image as incident response, not blind hardening. The tasks below expand beyond those known fixtures into Debian service and boot persistence surfaces.

<a id="d40"></a>

## D40 — SSH trust files, forced commands and user startup hooks

~~~bash
sudo find /root /home -type f \\( -path '*/.ssh/authorized_keys' -o -path '*/.ssh/rc' -o -name environment \\) -ls 2>/dev/null
sudo grep -RnsE '^(command=|from=|environment=|permitopen=|permitlisten=|no-pty|no-port-forwarding|no-agent-forwarding)' /root/.ssh /home/*/.ssh 2>/dev/null
~~~

Inspect every key and its options. An approved key may intentionally restrict a backup account; an unknown key, forced command, .ssh/rc, or SSH environment file can create hidden access or execute code at login. Remove only confirmed unauthorized entries; preserve authorized keys and their restrictions. Check owner and permissions on .ssh and authorized_keys.

**Done:** every accepted key maps to an approved identity and intended access; a new authorized login still works.

<a id="d41"></a>

## D41 — Legacy remote-login and inetd socket activation

~~~bash
sudo ss -lntup
systemctl list-sockets --all
systemctl list-unit-files | grep -Ei 'inetd|xinetd|telnet|rsh|rexec|rlogin'
dpkg-query -W openbsd-inetd xinetd telnetd rsh-server 2>/dev/null
sudo grep -RnsE 'telnet|rlogin|rsh|rexec|in\\.telnetd|in\\.rshd' /etc/inetd.conf /etc/inetd.d /etc/xinetd.conf /etc/xinetd.d 2>/dev/null
~~~

A listener can be launched by inetd/xinetd or a systemd socket even when its service is not listed as running. Disable/remove only a prohibited legacy service and its exact activation entry. Preserve required network services.

**Done:** no unauthorized legacy remote-login listener or activation path remains; required remote access still works.

<a id="d42"></a>

## D42 — NFS exports, root mapping and RPC exposure

~~~bash
sudo exportfs -v
sudo cat /etc/exports
sudo find /etc/exports.d -maxdepth 1 -type f -print 2>/dev/null
sudo ss -lntup | grep -E ':(111|2049)\\b'
~~~

If NFS is required, restrict each export to the assigned client/network, avoid wildcard clients, retain root_squash unless the scenario explicitly requires otherwise, and avoid unsafe write access. Check included exports and rpcbind exposure. Do not disable NFS or rpcbind when a required share depends on it.

**Done:** only authorized clients can mount required exports; test a real mount/read/write according to the README and confirm unauthorized clients are denied.

<a id="d43"></a>

## D43 — CUPS and printer discovery exposure

~~~bash
systemctl status cups cups-browsed --no-pager
sudo grep -RnsE '^(Listen|Port|Browsing|BrowseRemoteProtocols|BrowseLocalProtocols|WebInterface|Allow|Deny|Order|DefaultAuthType)' /etc/cups 2>/dev/null
sudo ss -lntup | grep -E ':(631)\\b'
~~~

If printing is not required, disable only the unnecessary CUPS/cups-browsed services. If required, restrict remote administration and printer sharing to authorized clients; inspect CUPS access-control syntax for the installed version before editing. A local-only printer service is not the same as an Internet-facing one.

**Done:** required local/remote printing works, while unapproved remote administration and browsing are unavailable.

<a id="d44"></a>

## D44 — Avahi/mDNS, Bluetooth and discovery daemons

~~~bash
systemctl --type=service --state=running | grep -Ei 'avahi|bluetooth|ModemManager|wsdd|minissdp'
sudo ss -lntup | grep -E ':(5353|1900)\\b'
dpkg-query -W avahi-daemon bluez modemmanager wsdd 2>/dev/null
~~~

Check whether .local name discovery, Bluetooth, modem support, or Windows network discovery is required. If not, disable the specific daemon; if required, scope it to the correct interfaces and preserve needed functionality. Multicast DNS on UDP 5353 and SSDP on UDP 1900 are discovery protocols, not proof of compromise by themselves.

**Done:** only required discovery services remain reachable on intended interfaces.

<a id="d45"></a>

## D45 — Container sockets and privileged container groups

~~~bash
getent group docker lxd incus podman
sudo ss -lxnp | grep -Ei 'docker|containerd|podman|lxd|incus'
sudo find /run /var/run -type s \\( -name docker.sock -o -name podman.sock -o -name lxd.socket \\) -ls 2>/dev/null
~~~

Membership in docker, lxd or similar groups can effectively grant root-equivalent control. Compare every member with the README and required container workloads. Check socket owner/mode and remote API listeners. Remove only unauthorized membership or exposure; do not stop a required container runtime.

**Done:** privileged container access and API sockets are limited to approved operators; required containers still run.

<a id="d46"></a>

## D46 — Sudo environment, plugins and command aliases

~~~bash
sudo grep -RnsE '^(Defaults|Plugin|Path|SetEnv|env_keep|secure_path|exempt_group|rootpw|targetpw|runaspw)' /etc/sudoers /etc/sudoers.d /etc/sudo.conf 2>/dev/null
sudo find /etc/sudoers.d -maxdepth 1 -type f -printf '%m %u:%g %p\\n'
sudo visudo -c
~~~

Inspect env_keep, SETENV, secure_path, sudo.conf plugin paths and writable included files. A user-writable plugin/config path or unsafe environment preservation can undermine sudo policy. Remove only unauthorized overrides; preserve the packaged sudoers plugin and intended environment needed by required commands.

**Done:** included policy files are root-controlled, syntax passes, and effective privileges/environment match the approved policy.

<a id="d47"></a>

## D47 — System-wide command PATH and environment injection

~~~bash
sudo grep -RnsE '(^|:)(\\.|/tmp|/var/tmp|/dev/shm)|LD_PRELOAD|LD_LIBRARY_PATH|BASH_ENV|ENV=' /etc/environment /etc/profile /etc/profile.d /etc/bash.bashrc /etc/security /etc/sudoers /etc/sudoers.d 2>/dev/null
sudo find /usr/local/bin /usr/local/sbin /opt -type f -perm /0022 -ls 2>/dev/null
~~~

Inspect system-wide and sudo-specific environment sources, not just a user's .bashrc. A PATH entry writable by an unprivileged user can replace a command executed by a privileged script. Remove a confirmed untrusted path/export or repair the exact owner/mode. Preserve legitimate /usr/local administration tools.

**Done:** privileged command paths resolve only through trusted directories; a fresh login and sudo command behave normally.

<a id="d48"></a>

## D48 — Dynamic-loader configuration and library search paths

~~~bash
sudo grep -RnsE '^[[:space:]]*(include|/)' /etc/ld.so.conf /etc/ld.so.conf.d 2>/dev/null
sudo find /etc/ld.so.conf.d /usr/local/lib /usr/local/lib64 -type f -perm /0022 -ls 2>/dev/null
sudo cat /etc/ld.so.preload 2>/dev/null
ldconfig -p | head -30
~~~

Inspect unexpected library directories, preload entries and writable shared libraries. A library path under a user-writable directory can affect privileged programs. Identify package ownership and dependencies before changing it. Remove only confirmed unauthorized entries, then run sudo ldconfig after a legitimate configuration change. Do not delete normal vendor libraries.

**Done:** no untrusted library path/preload remains in privileged execution; required applications still launch.

<a id="d49"></a>

## D49 — Logrotate scripts and permissions

~~~bash
sudo grep -RnsE '^[[:space:]]*(include|prerotate|postrotate|firstaction|lastaction|su |create|compress|rotate)' /etc/logrotate.conf /etc/logrotate.d 2>/dev/null
sudo find /etc/logrotate.conf /etc/logrotate.d -type f -perm /0022 -ls 2>/dev/null
sudo logrotate --debug /etc/logrotate.conf
~~~

Review every prerotate, postrotate, firstaction and lastaction command: log rotation can execute scripts as root. Remove confirmed injected commands and repair writable config/script paths. --debug does not rotate logs. Preserve legitimate service rotation and ownership.

**Done:** root-executed rotation hooks are expected and protected; debug validation reports no syntax errors.

<a id="d50"></a>

## D50 — systemd generators, tmpfiles and sysusers overrides

~~~bash
systemd-delta
sudo find /etc/systemd/system-generators /usr/local/lib/systemd/system-generators /etc/tmpfiles.d /usr/local/lib/tmpfiles.d /etc/sysusers.d -type f -ls 2>/dev/null
sudo grep -RnsE '(/tmp/|/dev/shm/|curl|wget|bash -c|sh -c|ExecStart=)' /etc/tmpfiles.d /etc/sysusers.d /etc/systemd/system-generators /usr/local/lib/systemd/system-generators 2>/dev/null
~~~

Generators run during manager startup; tmpfiles rules can create files/directories and permissions; sysusers rules can create accounts. Inspect unusual local files and their package ownership. Remove only confirmed injected rules, then use systemd-analyze cat-config for the relevant config and systemd-tmpfiles --cat-config/systemd-sysusers --cat-config where supported. Do not run systemd-tmpfiles --remove as a cleanup shortcut.

**Done:** no unauthorized boot-time generator or file/account creation rule remains; required runtime directories and service users still exist.

<a id="d51"></a>

## D51 — Initramfs hooks and legacy boot scripts

~~~bash
sudo find /etc/initramfs-tools/hooks /etc/initramfs-tools/scripts /etc/rc*.d /etc/init.d -type f -ls 2>/dev/null
sudo grep -RnsE '(curl|wget|nc |bash -c|sh -c|/tmp/|/dev/shm/)' /etc/initramfs-tools /etc/init.d /etc/rc.local 2>/dev/null
~~~

Trace unexplained hooks to their package/owner and inspect their executable target. An initramfs hook can run before the normal root filesystem is mounted; a SysV init script may still be linked into systemd. Remove only confirmed unauthorized persistence. If a legitimate initramfs change is required, validate the hook and rebuild with sudo update-initramfs -u only after the evidence and configuration checks.

**Done:** no unapproved early-boot script remains; required boot/storage/network setup still succeeds.

<a id="d52"></a>

## D52 — GRUB boot arguments and recovery-console exposure

~~~bash
cat /proc/cmdline
sudo grep -RnsE 'GRUB_CMDLINE_LINUX|GRUB_TIMEOUT|GRUB_DISABLE_RECOVERY|GRUB_RECORDFAIL' /etc/default/grub /etc/default/grub.d 2>/dev/null
sudo grep -RnsE '^[[:space:]]*(set superusers|password_pbkdf2|linux|initrd)' /boot/grub/grub.cfg 2>/dev/null
~~~

Investigate unauthorized init=/bin/sh, init=/bin/bash, single, rd.break, debug or altered recovery entries. Confirm whether console/VM access is physically restricted. Do not blindly add a GRUB password or disable recovery: a bootloader password can lock out authorized recovery, and a GRUB password alone does not encrypt the disk. If correcting a confirmed boot argument, edit its source in /etc/default/grub or drop-in, then run sudo update-grub and schedule a controlled reboot.

**Done:** boot parameters and recovery entries are intentional; authorized recovery remains possible.

<a id="d53"></a>

## D53 — Kernel module loading and modprobe overrides

~~~bash
lsmod
sudo grep -RnsE '^[[:space:]]*(install|blacklist|options|remove)' /etc/modprobe.d /usr/lib/modprobe.d /lib/modprobe.d 2>/dev/null
sudo find /etc/modules-load.d /usr/local/lib/modules-load.d -type f -ls 2>/dev/null
~~~

Look for an unexpected install MODULE /bin/false, shell command in an install/remove directive, or module loaded from an untrusted path. Compare with required hardware, network, storage and virtualization. Do not blacklist USB, network, filesystem or virtualization modules generically. Remove only confirmed malicious overrides; rebuild initramfs if the changed module rule is embedded there.

**Done:** module policy is understood, required drivers load, and no untrusted module command executes.

<a id="d54"></a>

## D54 — Filesystem mount options and fstab overrides

~~~bash
findmnt --verify --verbose
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo grep -vE '^[[:space:]]*(#|$)' /etc/fstab
~~~

Check whether temporary or user-writable filesystems have the required nodev, nosuid, and (where compatible) noexec options. Do not add these to /, /usr, application upload paths, or service directories without testing dependencies. A separate /tmp, /var/tmp, /dev/shm or /home mount may be scored differently from a bind mount. Preserve required mount order and boot availability.

**Done:** suspicious writable mounts are constrained appropriately; findmnt --verify is clean and required apps can still execute/access their data.

<a id="d55"></a>

## D55 — Removable-media automount and autorun policy

~~~bash
gsettings get org.gnome.desktop.media-handling automount 2>/dev/null
gsettings get org.gnome.desktop.media-handling automount-open 2>/dev/null
gsettings get org.gnome.desktop.media-handling autorun-never 2>/dev/null
sudo grep -RnsE 'automount|autorun|media-handling' /etc/dconf/db /etc/udev/rules.d /etc/polkit-1/rules.d 2>/dev/null
~~~

Run GNOME gsettings as the logged-in desktop user, not root. Inspect effective dconf policy and later keyfiles; a local override can re-enable automount after a GUI setting is changed. Disable autorun/automatic opening when the policy requires it, but preserve required removable-media workflows. Check udisks/polkit rules for unauthorized mount privileges.

**Done:** effective policy matches the image requirements after sudo dconf update when system dconf files changed; a test user's session reflects the intended value.

<a id="d56"></a>

## D56 — Login-screen and dconf overrides that defeat desktop settings

~~~bash
sudo grep -RnsE 'automount|autorun-never|lock-enabled|idle-delay|autologin|allow-guest|disable-user-list' /etc/dconf /etc/gdm3 /etc/lightdm /etc/sddm.conf* 2>/dev/null
sudo dconf dump /org/gnome/desktop/ 2>/dev/null
~~~

Check effective display-manager configuration and dconf database order. On GNOME, inspect /etc/dconf/db/local.d/ and /etc/dconf/db/local.d/locks/; system policy may override per-user GUI settings. On LightDM, legacy SeatDefaults sections and later drop-ins may override Seat:* settings. Remove only the unauthorized override, then run sudo dconf update for changed system keyfiles and re-login to test. Do not edit generated grub.cfg or compiled dconf databases directly.

**Done:** effective login/lock/automount values—not just the GUI's displayed value—match policy.

<a id="d57"></a>

## D57 — Firefox profile-level security overrides and managed policies

~~~bash
sudo find /home -type f \\( -name prefs.js -o -name user.js -o -name policies.json -o -name extensions.json \\) -print 2>/dev/null
sudo grep -RnsE 'safebrowsing\\.(malware|phishing)\\.enabled|xpinstall\\.whitelist\\.required|security\\.tls|network\\.proxy|browser\\.startup\\.homepage' /home/*/.mozilla /etc/firefox-esr /usr/lib/firefox-esr/distribution 2>/dev/null
~~~

Inspect each actual Firefox ESR profile and enterprise policy source. user.js can reapply settings at every start even after a GUI change; prefs.js is profile-specific. Remove only unauthorized security downgrades, proxy/extension policies or homepage redirects. Preserve required proxy and approved extensions. Reopen Firefox and verify the effective policy page/settings.

**Done:** safe-browsing protections and approved browser policy persist across a restart; required internal sites still load.

<a id="d58"></a>

## D58 — systemd-resolved, split DNS and resolver symlink ownership

~~~bash
readlink -f /etc/resolv.conf
resolvectl status 2>/dev/null
systemctl status systemd-resolved --no-pager
sudo grep -RnsE 'DNS=|Domains=|DNSSEC=|DNSOverTLS=|FallbackDNS=' /etc/systemd/resolved.conf /etc/systemd/resolved.conf.d /etc/systemd/network /etc/NetworkManager 2>/dev/null
~~~

Check the active resolver manager, per-link DNS domains and split-DNS routing. A correct /etc/resolv.conf can still be overridden by a per-interface manager or VPN. Remove unauthorized DNS servers/domains only; preserve the required internal resolver and search domains. Do not replace a managed symlink with a static file. Verify required internal and external names separately with resolvectl query or getent hosts.

**Done:** the expected DNS server answers the required names on the correct link; no unauthorized resolver or split-DNS override remains.

<a id="d59"></a>

## D59 — Temporary directories, sticky bits and executable payloads

~~~bash
stat -c '%a %U:%G %n' /tmp /var/tmp /dev/shm
sudo find /tmp /var/tmp /dev/shm -xdev -type f \\( -perm /111 -o -name '*.service' -o -name '*.sh' -o -name '*.so' \\) -printf '%m %u:%g %p\\n' 2>/dev/null
sudo find /tmp /var/tmp /dev/shm -xdev -type d -perm -0002 -printf '%m %u:%g %p\\n' 2>/dev/null
~~~

The shared temporary directories normally need the sticky bit (often mode 1777). Investigate unexpected executable scripts/libraries, hashes, timestamps, process references and launch triggers before removal. Do not delete everything in /tmp or /dev/shm; active services use them. Check noexec only when the mount and workload support it.

**Done:** temp directories have correct shared-directory semantics; confirmed payloads and persistence triggers are handled; required applications remain functional.
