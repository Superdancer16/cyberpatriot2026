# Debian 12 State Round — progress tracker

**Use with the [ordered Debian guide](../debian.md) and [printable PDF](debian-checklist.pdf).** Same 60 task IDs, same order.

After each task: verify its stated result, refresh the scoring report, record the change, then continue. Mark N/A for an unneeded service/policy. Use ? for an unresolved finding. A completed inspection without a required fix is not a scored vulnerability.

**Round/date:** __________  **Private image label:** __________  **Starting score/time:** __________

Keep completed copies private. Do not publish credentials, image-specific evidence or results.

## 01. Start, accounts, updates and authentication

- [ ] **D01** — [Record README requirements, score and evidence dependencies.](../debian.md#d01) **Δ:** ____
- [ ] **D02** — [Verify command paths, Debian 12, administrator access and private backup.](../debian.md#d02) **Δ:** ____
- [ ] **D03** — [Remove/disable unauthorized accounts; resolve unexpected UID 0 identities.](../debian.md#d03) **Δ:** ____
- [ ] **D04** — [Create required users/groups; correct all required memberships.](../debian.md#d04) **Δ:** ____
- [ ] **D05** — [Remove unauthorized sudo/polkit grants; verify effective privileges.](../debian.md#d05) **Δ:** ____
- [ ] **D06** — [Repair sources, trust, hooks, pinning and unexplained package holds.](../debian.md#d06) **Δ:** ____
- [ ] **D07** — [Finish authenticated updates and install needed policy tools.](../debian.md#d07) **Δ:** ____
- [ ] **D08** — [Enable security-update policy; verify dry run and scheduled timers.](../debian.md#d08) **Δ:** ____
- [ ] **D09** — [Inspect active PAM paths and remove confirmed authentication bypasses.](../debian.md#d09) **Δ:** ____
- [ ] **D10** — [Configure password quality and history in the actual password stack.](../debian.md#d10) **Δ:** ____
- [ ] **D11** — [Configure/test failed-password lockout without losing recovery access.](../debian.md#d11) **Δ:** ____
- [ ] **D12** — [Test quality; set final passwords and consistent aging; secure root access.](../debian.md#d12) **Δ:** ____

## 02. Cleanup, required services and firewall

- [ ] **D13** — [Remove confirmed prohibited applications after previewing dependencies.](../debian.md#d13) **Δ:** ____
- [ ] **D14** — [Remove prohibited media/disguised files after the evidence check.](../debian.md#d14) **Δ:** ____
- [ ] **D15** — [Disable guest/automatic login in the installed display manager.](../debian.md#d15) **Δ:** ____
- [ ] **D16** — [Enable screen locking; remove unsafe browser/sharing overrides.](../debian.md#d16) **Δ:** ____
- [ ] **D17** — [Identify/stop unauthorized listeners and their reactivation paths.](../debian.md#d17) **Δ:** ____
- [ ] **D18** — [Required SSH: effective Match/key rules, safe authentication, fresh login.](../debian.md#d18) **Δ:** ____
- [ ] **D19** — [Required web/PHP: effective site/runtime rules and real page access.](../debian.md#d19) **Δ:** ____
- [ ] **D20** — [Required FTP: anonymous/write/chroot/TLS policy and real data transfer.](../debian.md#d20) **Δ:** ____
- [ ] **D21** — [Required Samba: share privileges, backing access and client operation.](../debian.md#d21) **Δ:** ____
- [ ] **D22** — [Required database: accounts/grants, listener/auth rules, application query.](../debian.md#d22) **Δ:** ____
- [ ] **D23** — [Required DNS: records, recursion/transfers and real UDP/TCP queries.](../debian.md#d23) **Δ:** ____
- [ ] **D24** — [Required DHCP: correct scope/options and a real client lease.](../debian.md#d24) **Δ:** ____
- [ ] **D25** — [Required mail: relay/auth/TLS rules and actual permitted mailbox access.](../debian.md#d25) **Δ:** ____
- [ ] **D26** — [Apply persistent firewall policy after recording required service ports.](../debian.md#d26) **Δ:** ____

## 03. Permissions, persistence and finish

- [ ] **D27** — [Repair sensitive-file ownership, permissions and unauthorized ACLs.](../debian.md#d27) **Δ:** ____
- [ ] **D28** — [Protect homes and root-run files plus their parent directories.](../debian.md#d28) **Δ:** ____
- [ ] **D29** — [Remove confirmed planted SUID/SGID/capabilities and bad statoverrides.](../debian.md#d29) **Δ:** ____
- [ ] **D30** — [Remove malicious cron/at entries while preserving required jobs.](../debian.md#d30) **Δ:** ____
- [ ] **D31** — [Remove malicious system/user units, drop-ins, timers and lingering.](../debian.md#d31) **Δ:** ____
- [ ] **D32** — [Remove confirmed shell/desktop startup commands and payload triggers.](../debian.md#d32) **Δ:** ____
- [ ] **D33** — [Repair unauthorized hosts/DNS redirects through the active manager.](../debian.md#d33) **Δ:** ____
- [ ] **D34** — [Restore tampered package binaries; resolve bad diversions/preload hooks.](../debian.md#d34) **Δ:** ____
- [ ] **D35** — [Restore effective logging/audit collection and verify a fresh event.](../debian.md#d35) **Δ:** ____
- [ ] **D36** — [Restore required AppArmor profiles and verify affected process confinement.](../debian.md#d36) **Δ:** ____
- [ ] **D37** — [Apply/verify intended kernel and actual interface protections.](../debian.md#d37) **Δ:** ____
- [ ] **D38** — [If required, enforce the core-dump policy in the mechanism actually used.](../debian.md#d38) **Δ:** ____

## 04. Core-pass checkpoint

- [ ] **D39** — [Record the core-pass score and unresolved findings before niche checks.](../debian.md#d39) **Δ:** ____

## 05. Niche Debian 12 checks

- [ ] **D40** — [SSH trust files, forced commands and user startup hooks](../debian.md#d40) **Δ:** ____
- [ ] **D41** — [Legacy remote-login and inetd/systemd socket activation](../debian.md#d41) **Δ:** ____
- [ ] **D42** — [NFS exports, root mapping and RPC exposure](../debian.md#d42) **Δ:** ____
- [ ] **D43** — [CUPS and printer discovery exposure](../debian.md#d43) **Δ:** ____
- [ ] **D44** — [Avahi/mDNS, Bluetooth and discovery daemons](../debian.md#d44) **Δ:** ____
- [ ] **D45** — [Container sockets and privileged container groups](../debian.md#d45) **Δ:** ____
- [ ] **D46** — [Sudo environment, plugins and command aliases](../debian.md#d46) **Δ:** ____
- [ ] **D47** — [System-wide command PATH and environment injection](../debian.md#d47) **Δ:** ____
- [ ] **D48** — [Dynamic-loader configuration and library search paths](../debian.md#d48) **Δ:** ____
- [ ] **D49** — [Logrotate scripts and permissions](../debian.md#d49) **Δ:** ____
- [ ] **D50** — [systemd generators, tmpfiles and sysusers overrides](../debian.md#d50) **Δ:** ____
- [ ] **D51** — [Initramfs hooks and legacy boot scripts](../debian.md#d51) **Δ:** ____
- [ ] **D52** — [GRUB boot arguments and recovery-console exposure](../debian.md#d52) **Δ:** ____
- [ ] **D53** — [Kernel module loading and modprobe overrides](../debian.md#d53) **Δ:** ____
- [ ] **D54** — [Filesystem mount options and fstab overrides](../debian.md#d54) **Δ:** ____
- [ ] **D55** — [Removable-media automount and autorun policy](../debian.md#d55) **Δ:** ____
- [ ] **D56** — [Login-screen and dconf overrides](../debian.md#d56) **Δ:** ____
- [ ] **D57** — [Firefox profile-level security overrides](../debian.md#d57) **Δ:** ____
- [ ] **D58** — [systemd-resolved, split DNS and resolver symlink ownership](../debian.md#d58) **Δ:** ____
- [ ] **D59** — [Temporary directories, sticky bits and executable payloads](../debian.md#d59) **Δ:** ____

- [ ] **D60** — [Resolve remaining findings only; verify final functionality and score.](../debian.md#d60) **Δ:** ____

## Unresolved findings only

| Task ID | Exact remaining issue / last change | Next targeted check |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

**Final score / report time:** ____________________

**Required client tests passed:** ____________________

**Reboot needed / completed:** ____________________
