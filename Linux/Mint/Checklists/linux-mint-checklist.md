# Linux Mint — categorized 80-check tracker

Use with the [field guide](../linux-mint.md). Complete each CHECK → FIX → VERIFY sequence. Refresh the Scoring Report after each change. Mark N/A only when absent or not required. Keep credentials and image-specific results private.

**Image/version:** __________ **Starting score/time:** __________

## 01 · Preparation and evidence

- [ ] **D01** — [README, forensics and baseline](../linux-mint.md#d01) **Δ:** ____
- [ ] **D02** — [Identify Mint edition and recovery path](../linux-mint.md#d02) **Δ:** ____

## 02 · Accounts, groups and administrator access

- [ ] **D03** — [Enumerate every account, including low-UID shells](../linux-mint.md#d03) **Δ:** ____
- [ ] **D04** — [Reconcile authorized users and missing accounts](../linux-mint.md#d04) **Δ:** ____
- [ ] **D05** — [Check duplicate UID/GID and shadowed identities](../linux-mint.md#d05) **Δ:** ____
- [ ] **D06** — [Reconcile sudo and administrator group](../linux-mint.md#d06) **Δ:** ____
- [ ] **D07** — [Audit powerful groups and polkit](../linux-mint.md#d07) **Δ:** ____
- [ ] **D08** — [Empty, locked and expired password states](../linux-mint.md#d08) **Δ:** ____
- [ ] **D09** — [Root account policy](../linux-mint.md#d09) **Δ:** ____
- [ ] **D60** — [Sudo logging and timestamp policy](../linux-mint.md#d60) **Δ:** ____

## 03 · Password policy and authentication

- [ ] **D10** — [Password aging defaults and existing users](../linux-mint.md#d10) **Δ:** ____
- [ ] **D11** — [Password quality](../linux-mint.md#d11) **Δ:** ____
- [ ] **D12** — [Password history and PAM order](../linux-mint.md#d12) **Δ:** ____
- [ ] **D13** — [Failed-login lockout and empty-password bypass](../linux-mint.md#d13) **Δ:** ____
- [ ] **D61** — [su access and PAM group restriction](../linux-mint.md#d61) **Δ:** ____
- [ ] **D64** — [root console and securetty policy](../linux-mint.md#d64) **Δ:** ____
- [ ] **D65** — [default umask and inherited ACLs](../linux-mint.md#d65) **Δ:** ____

## 04 · Updates, applications, games and media

- [ ] **D14** — [Signed APT sources and repository trust](../linux-mint.md#d14) **Δ:** ____
- [ ] **D15** — [Update packages and held packages](../linux-mint.md#d15) **Δ:** ____
- [ ] **D16** — [Automatic security updates and Update Manager](../linux-mint.md#d16) **Δ:** ____
- [ ] **D17** — [Flatpak, APT and app inventory](../linux-mint.md#d17) **Δ:** ____
- [ ] **D18** — [Prohibited media and disguised files](../linux-mint.md#d18) **Δ:** ____

## 05 · Desktop, login and privacy — Cinnamon first

- [ ] **D19** — [LightDM login window and autologin](../linux-mint.md#d19) **Δ:** ____
- [ ] **D20** — [Cinnamon screen lock and idle timeout](../linux-mint.md#d20) **Δ:** ____
- [ ] **D21** — [Cinnamon desktop sharing and remote access](../linux-mint.md#d21) **Δ:** ____
- [ ] **D22** — [Browser and Firefox security](../linux-mint.md#d22) **Δ:** ____
- [ ] **D37** — [Display manager, removable media and dconf](../linux-mint.md#d37) **Δ:** ____
- [ ] **D55** — [Cinnamon dconf system overrides](../linux-mint.md#d55) **Δ:** ____
- [ ] **D56** — [LightDM legacy sections and layered config](../linux-mint.md#d56) **Δ:** ____
- [ ] **D57** — [Firefox profile user.js/prefs.js and enterprise policy](../linux-mint.md#d57) **Δ:** ____
- [ ] **D66** — [home dotfiles, symlinks and permissions](../linux-mint.md#d66) **Δ:** ____
- [ ] **D67** — [X11/Xorg local display exposure](../linux-mint.md#d67) **Δ:** ____
- [ ] **D70** — [USB/udisks authorization and automount rules](../linux-mint.md#d70) **Δ:** ____

## 06 · Services and network access

- [ ] **D23** — [Listening ports and unauthorized services](../linux-mint.md#d23) **Δ:** ____
- [ ] **D24** — [UFW firewall and required ports](../linux-mint.md#d24) **Δ:** ____
- [ ] **D40** — [SSH authorized keys, forced commands and startup hooks](../linux-mint.md#d40) **Δ:** ____
- [ ] **D41** — [Legacy inetd/xinetd and socket activation](../linux-mint.md#d41) **Δ:** ____
- [ ] **D42** — [NFS exports and RPC](../linux-mint.md#d42) **Δ:** ____
- [ ] **D43** — [CUPS remote administration and browsing](../linux-mint.md#d43) **Δ:** ____
- [ ] **D44** — [Avahi/mDNS, Bluetooth and SSDP discovery](../linux-mint.md#d44) **Δ:** ____
- [ ] **D45** — [Docker/LXD/libvirt sockets and groups](../linux-mint.md#d45) **Δ:** ____
- [ ] **D58** — [NetworkManager profiles and resolver symlink](../linux-mint.md#d58) **Δ:** ____
- [ ] **D68** — [D-Bus service policy and activation files](../linux-mint.md#d68) **Δ:** ____
- [ ] **D69** — [NTP/time synchronization configuration](../linux-mint.md#d69) **Δ:** ____
- [ ] **D76** — [NetworkManager autoconnect and stored secrets](../linux-mint.md#d76) **Δ:** ____
- [ ] **D77** — [IPv6 firewall parity and exposed listeners](../linux-mint.md#d77) **Δ:** ____

## 07 · Permissions and executable integrity

- [ ] **D25** — [Sensitive system-file permissions and ACLs](../linux-mint.md#d25) **Δ:** ____
- [ ] **D26** — [World-writable files and parent directories](../linux-mint.md#d26) **Δ:** ____
- [ ] **D27** — [SUID/SGID and file capabilities](../linux-mint.md#d27) **Δ:** ____
- [ ] **D28** — [Unowned files and package integrity](../linux-mint.md#d28) **Δ:** ____
- [ ] **D29** — [Immutable and append-only file attributes](../linux-mint.md#d29) **Δ:** ____
- [ ] **D46** — [Sudo plugins, environment and writable include paths](../linux-mint.md#d46) **Δ:** ____
- [ ] **D47** — [Dynamic-loader preload and shared-library search path](../linux-mint.md#d47) **Δ:** ____
- [ ] **D48** — [Logrotate root-executed hooks](../linux-mint.md#d48) **Δ:** ____
- [ ] **D72** — [alternatives and command resolution integrity](../linux-mint.md#d72) **Δ:** ____
- [ ] **D78** — [package ownership of startup/executable files](../linux-mint.md#d78) **Δ:** ____

## 08 · Persistence, logging and boot security

- [ ] **D30** — [Cron and at persistence](../linux-mint.md#d30) **Δ:** ____
- [ ] **D31** — [systemd units, timers, sockets and lingering](../linux-mint.md#d31) **Δ:** ____
- [ ] **D32** — [Shell startup, aliases and PATH hijacking](../linux-mint.md#d32) **Δ:** ____
- [ ] **D33** — [Hosts, DNS and NetworkManager overrides](../linux-mint.md#d33) **Δ:** ____
- [ ] **D34** — [Kernel sysctl and network forwarding](../linux-mint.md#d34) **Δ:** ____
- [ ] **D35** — [Logging, rsyslog and audit trail](../linux-mint.md#d35) **Δ:** ____
- [ ] **D36** — [AppArmor and kernel boot arguments](../linux-mint.md#d36) **Δ:** ____
- [ ] **D38** — [Core dumps and Ctrl+Alt+Del behavior](../linux-mint.md#d38) **Δ:** ____
- [ ] **D49** — [systemd generators, tmpfiles and sysusers](../linux-mint.md#d49) **Δ:** ____
- [ ] **D50** — [Initramfs and legacy init scripts](../linux-mint.md#d50) **Δ:** ____
- [ ] **D51** — [GRUB boot arguments and recovery entry exposure](../linux-mint.md#d51) **Δ:** ____
- [ ] **D52** — [Modprobe/module loading overrides](../linux-mint.md#d52) **Δ:** ____
- [ ] **D53** — [Mount options and fstab](../linux-mint.md#d53) **Δ:** ____
- [ ] **D54** — [Temporary directories, sticky bits and payloads](../linux-mint.md#d54) **Δ:** ____
- [ ] **D59** — [Timeshift snapshots and recovery integrity](../linux-mint.md#d59) **Δ:** ____
- [ ] **D62** — [cron allow/deny controls](../linux-mint.md#d62) **Δ:** ____
- [ ] **D63** — [at job access controls](../linux-mint.md#d63) **Δ:** ____
- [ ] **D71** — [APT/dpkg maintainer scripts and package hooks](../linux-mint.md#d71) **Δ:** ____
- [ ] **D73** — [kernel Secure Boot and module-signing state](../linux-mint.md#d73) **Δ:** ____
- [ ] **D74** — [auditd rules and watch coverage](../linux-mint.md#d74) **Δ:** ____
- [ ] **D75** — [remote log forwarding and journal retention](../linux-mint.md#d75) **Δ:** ____
- [ ] **D79** — [final fresh-session and reboot persistence test](../linux-mint.md#d79) **Δ:** ____

## 09 · Final verification

- [ ] **D39** — [Core-pass checkpoint](../linux-mint.md#d39) **Δ:** ____
- [ ] **D80** — [Final unresolved-only pass](../linux-mint.md#d80) **Δ:** ____

## Unresolved findings

| Task | Exact issue / last change | Next test |
|---|---|---|
| | | |
| | | |

**Final score/time:** __________ **Required client tests:** __________
