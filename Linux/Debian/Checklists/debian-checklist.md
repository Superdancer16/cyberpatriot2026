# Debian 12 — four-hour checklist

Use the [timed beginner guide](../debian.md#four-hour-route). Mark a task complete only after its stated check succeeds; record N/A with a reason when it does not apply. Optional cards are lookup tasks, not an additional pass. Required but missing services remain unresolved.

**Image/version:** ______ **Starting score/time:** ______ **Final checks begin at:** ______

## 0:00–0:10 · Preparation

- [ ] **D01** — [Read the image README and write your allowed list](../debian.md#d01) **Result / Δ:** ____
- [ ] **D02** — [Confirm Debian 12, keep recovery access, save configuration](../debian.md#d02) **Result / Δ:** ____

## 0:10–0:45 · Start trusted updates, repair accounts

- [ ] **D06** — [Repair repositories and package-manager overrides](../debian.md#d06) **Result / Δ:** ____
- [ ] **D07** — [Install available updates and needed policy tools](../debian.md#d07) **Result / Δ:** ____
- [ ] **D03** — [Remove confirmed unauthorized human accounts](../debian.md#d03) **Result / Δ:** ____
- [ ] **D04** — [Create required users and repair group memberships](../debian.md#d04) **Result / Δ:** ____
- [ ] **D05** — [Remove unauthorized sudo and polkit grants](../debian.md#d05) **Result / Δ:** ____
- [ ] **D08** — [Enable automatic security updates](../debian.md#d08) **Result / Δ:** ____

## 0:45–1:30 · Passwords and real login tests

- [ ] **D09** — [Check the active PAM path for bypasses](../debian.md#d09) **Result / Δ:** ____
- [ ] **D10** — [Enforce password quality and history](../debian.md#d10) **Result / Δ:** ____
- [ ] **D11** — [Enable failed-password lockout in the actual PAM stack](../debian.md#d11) **Result / Δ:** ____
- [ ] **D12** — [Set strong passwords, aging and root policy](../debian.md#d12) **Result / Δ:** ____

## 1:30–1:55 · Prohibited content and desktop

- [ ] **D13** — [Remove prohibited software and games](../debian.md#d13) **Result / Δ:** ____
- [ ] **D14** — [Remove prohibited media and disguised files](../debian.md#d14) **Result / Δ:** ____
- [ ] **D15** — [Disable automatic and guest login](../debian.md#d15) **Result / Δ:** ____
- [ ] **D16** — [Lock the desktop and remove unsafe browser settings](../debian.md#d16) **Result / Δ:** ____

## 1:55–2:30 · Required services and firewall

- [ ] **D17** — [Stop unauthorized listeners and services](../debian.md#d17) **Result / Δ:** ____
- [ ] **D18** — [SSH](../debian.md#d18) **Result / Δ:** ____
- [ ] **D19** — [Websites and PHP](../debian.md#d19) **Result / Δ:** ____
- [ ] **D20** — [FTP / FTPS](../debian.md#d20) **Result / Δ:** ____
- [ ] **D21** — [Samba file shares](../debian.md#d21) **Result / Δ:** ____
- [ ] **D22** — [Databases](../debian.md#d22) **Result / Δ:** ____
- [ ] **D23** — [DNS](../debian.md#d23) **Result / Δ:** ____
- [ ] **D24** — [DHCP](../debian.md#d24) **Result / Δ:** ____
- [ ] **D25** — [Mail](../debian.md#d25) **Result / Δ:** ____
- [ ] **D26** — [Enable the firewall without blocking required services](../debian.md#d26) **Result / Δ:** ____

## 2:30–3:10 · Permissions and launch paths

- [ ] **D27** — [Repair sensitive-file ownership and permissions](../debian.md#d27) **Result / Δ:** ____
- [ ] **D28** — [Protect home folders and files executed by root](../debian.md#d28) **Result / Δ:** ____
- [ ] **D29** — [Remove planted SUID/SGID bits and capabilities](../debian.md#d29) **Result / Δ:** ____
- [ ] **D30** — [Remove unauthorized cron and at jobs](../debian.md#d30) **Result / Δ:** ____
- [ ] **D31** — [Remove malicious systemd units, drop-ins and user timers](../debian.md#d31) **Result / Δ:** ____
- [ ] **D32** — [Remove shell and desktop startup backdoors](../debian.md#d32) **Result / Δ:** ____
- [ ] **D33** — [Repair name-resolution redirects](../debian.md#d33) **Result / Δ:** ____
- [ ] **D34** — [Repair tampered binaries, diversions and preload hooks](../debian.md#d34) **Result / Δ:** ____

## 3:10–3:30 · Logging and applicable protections

- [ ] **D35** — [Restore logging and audit collection](../debian.md#d35) **Result / Δ:** ____
- [ ] **D36** — [Restore AppArmor protection](../debian.md#d36) **Result / Δ:** ____
- [ ] **D37** — [Fix insecure kernel and network settings](../debian.md#d37) **Result / Δ:** ____
- [ ] **D38** — [Apply a required core-dump restriction to the actual mechanism](../debian.md#d38) **Result / Δ:** ____
- [ ] **D39** — [Finish the core pass and select the next useful item](../debian.md#d39) **Result / Δ:** ____

## 3:30–4:00 · Final verification and recovery

- [ ] **D79** — [Test fresh logins, services, connectivity and any needed reboot](../debian.md#d79) **Result / Δ:** ____
- [ ] **D80** — [Final score and unresolved issues](../debian.md#d80) **Result / Δ:** ____

## Optional lookup index

Use only the cards relevant to a symptom or explicit requirement. An untouched optional card does not mean the core workflow is unfinished.

<details>
<summary>Show targeted checks D40–D78</summary>

- [ ] **D40** — [SSH trust files, forced commands and user startup hooks](../debian.md#d40) **Result / Δ:** ____
- [ ] **D41** — [Legacy remote-login and inetd socket activation](../debian.md#d41) **Result / Δ:** ____
- [ ] **D42** — [NFS exports, root mapping and RPC exposure](../debian.md#d42) **Result / Δ:** ____
- [ ] **D43** — [CUPS printer services](../debian.md#d43) **Result / Δ:** ____
- [ ] **D44** — [Avahi, Bluetooth and discovery](../debian.md#d44) **Result / Δ:** ____
- [ ] **D45** — [Container groups and sockets](../debian.md#d45) **Result / Δ:** ____
- [ ] **D46** — [Sudo environment, plugins and command aliases](../debian.md#d46) **Result / Δ:** ____
- [ ] **D47** — [System-wide command PATH and environment injection](../debian.md#d47) **Result / Δ:** ____
- [ ] **D48** — [Dynamic-loader configuration and library search paths](../debian.md#d48) **Result / Δ:** ____
- [ ] **D49** — [Logrotate scripts and permissions](../debian.md#d49) **Result / Δ:** ____
- [ ] **D50** — [systemd generators, tmpfiles and sysusers overrides](../debian.md#d50) **Result / Δ:** ____
- [ ] **D51** — [Initramfs hooks and legacy boot scripts](../debian.md#d51) **Result / Δ:** ____
- [ ] **D52** — [GRUB boot arguments and recovery-console exposure](../debian.md#d52) **Result / Δ:** ____
- [ ] **D53** — [Kernel module loading and modprobe overrides](../debian.md#d53) **Result / Δ:** ____
- [ ] **D54** — [Required mount options](../debian.md#d54) **Result / Δ:** ____
- [ ] **D55** — [GNOME removable-media autorun](../debian.md#d55) **Result / Δ:** ____
- [ ] **D56** — [A GNOME setting is locked or reverts](../debian.md#d56) **Result / Δ:** ____
- [ ] **D57** — [Firefox protections revert after restart](../debian.md#d57) **Result / Δ:** ____
- [ ] **D58** — [systemd-resolved, split DNS and resolver symlink ownership](../debian.md#d58) **Result / Δ:** ____
- [ ] **D59** — [Temporary directories, sticky bits and executable payloads](../debian.md#d59) **Result / Δ:** ____
- [ ] **D60** — [Sudo password prompts and logging](../debian.md#d60) **Result / Δ:** ____
- [ ] **D61** — [Restrict su to root only when required](../debian.md#d61) **Result / Δ:** ____
- [ ] **D62** — [Cron allow/deny and job-file permissions](../debian.md#d62) **Result / Δ:** ____
- [ ] **D63** — [At-job access and queued jobs](../debian.md#d63) **Result / Δ:** ____
- [ ] **D64** — [Root console policy and securetty](../debian.md#d64) **Result / Δ:** ____
- [ ] **D65** — [Default umask and new-file permissions](../debian.md#d65) **Result / Δ:** ____
- [ ] **D66** — [Home startup files, symlinks and SSH permissions](../debian.md#d66) **Result / Δ:** ____
- [ ] **D67** — [X11 access control and remote desktop](../debian.md#d67) **Result / Δ:** ____
- [ ] **D68** — [D-Bus policy, activation files and systemd service ownership](../debian.md#d68) **Result / Δ:** ____
- [ ] **D69** — [NTP/time synchronization configuration](../debian.md#d69) **Result / Δ:** ____
- [ ] **D70** — [Udisks/polkit mount permissions](../debian.md#d70) **Result / Δ:** ____
- [ ] **D71** — [APT hooks and package scripts](../debian.md#d71) **Result / Δ:** ____
- [ ] **D72** — [Command alternatives and symlink targets](../debian.md#d72) **Result / Δ:** ____
- [ ] **D73** — [Secure Boot is a diagnostic, not a quick toggle](../debian.md#d73) **Result / Δ:** ____
- [ ] **D74** — [Required audit rules](../debian.md#d74) **Result / Δ:** ____
- [ ] **D75** — [Log forwarding and retention overrides](../debian.md#d75) **Result / Δ:** ____
- [ ] **D76** — [Unwanted NetworkManager profiles](../debian.md#d76) **Result / Δ:** ____
- [ ] **D77** — [IPv6 firewall matches IPv4 intent](../debian.md#d77) **Result / Δ:** ____
- [ ] **D78** — [Package ownership of a suspicious file](../debian.md#d78) **Result / Δ:** ____

</details>

## Unresolved findings

| Exact issue / task | File, account or service | Last change / next action |
|---|---|---|
| | | |
| | | |
| | | |

**Final score/time:** ______ **Fresh admin login + sudo:** ______ **Ordinary login:** ______

**Required client tests:** ______ **DNS/network:** ______ **Penalties resolved:** ______

This Markdown checklist is the current four-hour tracker. The older 39-task PDF is superseded and does not match these instructions; print this tracker instead.
