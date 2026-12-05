# Debian 12 — categorized 80-check tracker

Use with the [field guide](../debian.md). Complete each CHECK → FIX → VERIFY sequence. Refresh the Scoring Report after each change. Mark N/A only when absent or not required. Keep credentials and image-specific results private.

**Image/version:** __________ **Starting score/time:** __________

## 01 · Preparation and evidence

- [ ] **D01** — [Read the README and protect evidence](../debian.md#d01) **Δ:** ____
- [ ] **D02** — [Confirm Debian 12, administrator access and one backup](../debian.md#d02) **Δ:** ____

## 02 · Accounts, groups and administrator access

- [ ] **D03** — [Remove unauthorized accounts, including hidden administrators](../debian.md#d03) **Δ:** ____
- [ ] **D04** — [Create missing users and correct required group memberships](../debian.md#d04) **Δ:** ____
- [ ] **D05** — [Remove extra sudo and polkit access](../debian.md#d05) **Δ:** ____

## 03 · Updates and package trust

- [ ] **D06** — [Repair repositories and package-manager overrides](../debian.md#d06) **Δ:** ____
- [ ] **D07** — [Install available updates and needed policy tools](../debian.md#d07) **Δ:** ____
- [ ] **D08** — [Enable automatic security updates](../debian.md#d08) **Δ:** ____

## 04 · Password policy and PAM authentication

- [ ] **D09** — [Check the active PAM path for bypasses](../debian.md#d09) **Δ:** ____
- [ ] **D10** — [Enforce password quality and history](../debian.md#d10) **Δ:** ____
- [ ] **D11** — [Enable failed-password lockout in the actual PAM stack](../debian.md#d11) **Δ:** ____
- [ ] **D12** — [Set strong passwords, aging and root policy](../debian.md#d12) **Δ:** ____
- [ ] **D61** — [su access and PAM group restriction](../debian.md#d61) **Δ:** ____
- [ ] **D64** — [root console and securetty policy](../debian.md#d64) **Δ:** ____
- [ ] **D65** — [default umask and inherited ACLs](../debian.md#d65) **Δ:** ____

## 05 · Prohibited applications, games and media

- [ ] **D13** — [Remove prohibited applications](../debian.md#d13) **Δ:** ____
- [ ] **D14** — [Remove prohibited media and disguised files](../debian.md#d14) **Δ:** ____

## 06 · Desktop security — GNOME together, other desktops separately

- [ ] **D15** — [Disable automatic and guest login](../debian.md#d15) **Δ:** ____
- [ ] **D16** — [Lock the desktop and remove unsafe browser settings](../debian.md#d16) **Δ:** ____
- [ ] **D55** — [Task 55](../debian.md#d55) **Δ:** ____
- [ ] **D56** — [Task 56](../debian.md#d56) **Δ:** ____
- [ ] **D57** — [Task 57](../debian.md#d57) **Δ:** ____
- [ ] **D66** — [home dotfiles, symlinks and permissions](../debian.md#d66) **Δ:** ____
- [ ] **D67** — [X11/Xorg local display exposure](../debian.md#d67) **Δ:** ____
- [ ] **D70** — [USB/udisks authorization and automount rules](../debian.md#d70) **Δ:** ____

## 07 · Required services and network roles

- [ ] **D17** — [Stop unauthorized listeners and services](../debian.md#d17) **Δ:** ____
- [ ] **D18** — [SSH](../debian.md#d18) **Δ:** ____
- [ ] **D19** — [Websites and PHP](../debian.md#d19) **Δ:** ____
- [ ] **D20** — [FTP / FTPS](../debian.md#d20) **Δ:** ____
- [ ] **D21** — [Samba file shares](../debian.md#d21) **Δ:** ____
- [ ] **D22** — [Databases](../debian.md#d22) **Δ:** ____
- [ ] **D23** — [DNS](../debian.md#d23) **Δ:** ____
- [ ] **D24** — [DHCP](../debian.md#d24) **Δ:** ____
- [ ] **D25** — [Mail](../debian.md#d25) **Δ:** ____
- [ ] **D40** — [Task 40](../debian.md#d40) **Δ:** ____
- [ ] **D41** — [Task 41](../debian.md#d41) **Δ:** ____
- [ ] **D42** — [Task 42](../debian.md#d42) **Δ:** ____
- [ ] **D43** — [Task 43](../debian.md#d43) **Δ:** ____
- [ ] **D44** — [Task 44](../debian.md#d44) **Δ:** ____
- [ ] **D45** — [Task 45](../debian.md#d45) **Δ:** ____
- [ ] **D58** — [Task 58](../debian.md#d58) **Δ:** ____
- [ ] **D68** — [D-Bus service policy and activation files](../debian.md#d68) **Δ:** ____
- [ ] **D69** — [NTP/time synchronization configuration](../debian.md#d69) **Δ:** ____
- [ ] **D76** — [NetworkManager autoconnect and stored secrets](../debian.md#d76) **Δ:** ____
- [ ] **D77** — [IPv6 firewall parity and exposed listeners](../debian.md#d77) **Δ:** ____

## 08 · Firewall, permissions and executable integrity

- [ ] **D26** — [Enable the firewall without blocking required services](../debian.md#d26) **Δ:** ____
- [ ] **D27** — [Repair sensitive-file ownership and permissions](../debian.md#d27) **Δ:** ____
- [ ] **D28** — [Protect home folders and files executed by root](../debian.md#d28) **Δ:** ____
- [ ] **D29** — [Remove planted SUID/SGID bits and capabilities](../debian.md#d29) **Δ:** ____
- [ ] **D46** — [Task 46](../debian.md#d46) **Δ:** ____
- [ ] **D47** — [Task 47](../debian.md#d47) **Δ:** ____
- [ ] **D48** — [Task 48](../debian.md#d48) **Δ:** ____
- [ ] **D54** — [Task 54](../debian.md#d54) **Δ:** ____
- [ ] **D59** — [Task 59](../debian.md#d59) **Δ:** ____
- [ ] **D60** — [sudo logging and timestamp policy](../debian.md#d60) **Δ:** ____
- [ ] **D72** — [alternatives and command resolution integrity](../debian.md#d72) **Δ:** ____
- [ ] **D78** — [package ownership of startup/executable files](../debian.md#d78) **Δ:** ____

## 09 · Persistence, logging and boot security

- [ ] **D30** — [Remove unauthorized cron and at jobs](../debian.md#d30) **Δ:** ____
- [ ] **D31** — [Remove malicious systemd units, drop-ins and user timers](../debian.md#d31) **Δ:** ____
- [ ] **D32** — [Remove shell and desktop startup backdoors](../debian.md#d32) **Δ:** ____
- [ ] **D33** — [Repair name-resolution redirects](../debian.md#d33) **Δ:** ____
- [ ] **D34** — [Repair tampered binaries, diversions and preload hooks](../debian.md#d34) **Δ:** ____
- [ ] **D35** — [Restore logging and audit collection](../debian.md#d35) **Δ:** ____
- [ ] **D36** — [Restore AppArmor protection](../debian.md#d36) **Δ:** ____
- [ ] **D37** — [Fix insecure kernel and network settings](../debian.md#d37) **Δ:** ____
- [ ] **D38** — [Apply a required core-dump restriction to the actual mechanism](../debian.md#d38) **Δ:** ____
- [ ] **D49** — [Task 49](../debian.md#d49) **Δ:** ____
- [ ] **D50** — [Task 50](../debian.md#d50) **Δ:** ____
- [ ] **D51** — [Task 51](../debian.md#d51) **Δ:** ____
- [ ] **D52** — [Task 52](../debian.md#d52) **Δ:** ____
- [ ] **D53** — [Task 53](../debian.md#d53) **Δ:** ____
- [ ] **D62** — [cron allow/deny controls](../debian.md#d62) **Δ:** ____
- [ ] **D63** — [at job access controls](../debian.md#d63) **Δ:** ____
- [ ] **D71** — [APT/dpkg maintainer scripts and package hooks](../debian.md#d71) **Δ:** ____
- [ ] **D73** — [kernel Secure Boot and module-signing state](../debian.md#d73) **Δ:** ____
- [ ] **D74** — [auditd rules and watch coverage](../debian.md#d74) **Δ:** ____
- [ ] **D75** — [remote log forwarding and journal retention](../debian.md#d75) **Δ:** ____
- [ ] **D79** — [final fresh-session and reboot persistence test](../debian.md#d79) **Δ:** ____

## 10 · Core-pass and final verification

- [ ] **D39** — [Task 39](../debian.md#d39) **Δ:** ____
- [ ] **D80** — [Final unresolved-only pass](../debian.md#d80) **Δ:** ____

## Unresolved findings

| Task | Exact issue / last change | Next test |
|---|---|---|
| | | |
| | | |

**Final score/time:** __________ **Required client tests:** __________
