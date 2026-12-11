# Linux Mint — four-hour tracker

Use the [beginner guide](../linux-mint.md). **CHECK → fix only a mismatch → VERIFY → refresh score.** Tick a check when its result is verified; write N/A for an absent/unrequired feature. A checkbox does not mean a guaranteed point.

**Image / Mint edition:** __________ **Start time / score:** __________

**Approved admins:** __________ **Required users/groups:** __________

**Required services / ports / client networks:** __________

## Timed core route

| Elapsed | Work | Target |
|---|---|---|
| 0:00–0:10 | D01–02 | README, evidence needs, command integrity and recovery |
| 0:10–0:45 | D03–09 plus D14–15 | Accounts/admin rights; start trusted updates |
| 0:45–1:30 | D10–13 | Password policy; test before final minimum age |
| 1:30–1:55 | D16–22 | Apps/media, automatic updates and desktop |
| 1:55–2:30 | D23–24, D40 if needed | Required services, firewall and SSH |
| 2:30–3:10 | D25–32 | Permissions and persistence |
| 3:10–3:35 | D33–39 | DNS, sysctl, logs, AppArmor; only evidenced extras |
| 3:35–4:00 | D79–80 | Fresh login, sudo, client tests and final score |

**Keep a stronger compatible setting unless the README says otherwise.** Worked defaults: at least 12 characters with an uppercase letter, lowercase letter, digit and symbol; remember 5 passwords; maximum age 90 days, minimum age 1 day, warning 7 days. Lockout example: 5 failed attempts within 15 minutes, then a 15-minute lock. Preserve protected passwords and required service behavior.

**Package jobs:** one at a time. While an update runs, do account/file work; do not start another apt/Software Manager task or delete locks.

**Five-minute rule:** if one issue stalls, record the exact error below and continue. **At 3:35, stop adding policies and start final verification.**


### Preparation and accounts

- [ ] **D01** — [Read the image README and make the working list](../linux-mint.md#d01) · Result / N/A / Δ: ______
- [ ] **D02** — [Identify the system and prepare recovery](../linux-mint.md#d02) · Result / N/A / Δ: ______
- [ ] **D03** — [Remove unauthorized human accounts](../linux-mint.md#d03) · Result / N/A / Δ: ______
- [ ] **D04** — [Create required users and correct group membership](../linux-mint.md#d04) · Result / N/A / Δ: ______
- [ ] **D05** — [Catch duplicate identities without breaking ownership](../linux-mint.md#d05) · Result / N/A / Δ: ______
- [ ] **D06** — [Correct sudo access and passwordless rules](../linux-mint.md#d06) · Result / N/A / Δ: ______
- [ ] **D07** — [Remove unauthorized powerful-group and polkit access](../linux-mint.md#d07) · Result / N/A / Δ: ______
- [ ] **D08** — [Set allowed passwords and repair empty/expired users](../linux-mint.md#d08) · Result / N/A / Δ: ______
- [ ] **D09** — [Keep root access under the intended policy](../linux-mint.md#d09) · Result / N/A / Δ: ______

### Passwords and authentication

- [ ] **D10** — [Password aging — defaults and each existing human](../linux-mint.md#d10) · Result / N/A / Δ: ______
- [ ] **D11** — [Enforce password length and complexity](../linux-mint.md#d11) · Result / N/A / Δ: ______
- [ ] **D12** — [Prevent password reuse — exact local PAM order](../linux-mint.md#d12) · Result / N/A / Δ: ______
- [ ] **D13** — [Remove empty-password bypass and configure failed-login lockout](../linux-mint.md#d13) · Result / N/A / Δ: ______

### Software and desktop

- [ ] **D14** — [Check signed repositories before installing anything](../linux-mint.md#d14) · Result / N/A / Δ: ______
- [ ] **D15** — [Install updates and resolve held packages](../linux-mint.md#d15) · Result / N/A / Δ: ______
- [ ] **D16** — [Enable the intended automatic-update method](../linux-mint.md#d16) · Result / N/A / Δ: ______
- [ ] **D17** — [Remove prohibited apps, games and attack tools](../linux-mint.md#d17) · Result / N/A / Δ: ______
- [ ] **D18** — [Find and remove prohibited media — valid copy/paste search](../linux-mint.md#d18) · Result / N/A / Δ: ______
- [ ] **D19** — [Disable unauthorized LightDM guest and automatic login](../linux-mint.md#d19) · Result / N/A / Δ: ______
- [ ] **D20** — [Require Cinnamon screen lock after idle](../linux-mint.md#d20) · Result / N/A / Δ: ______
- [ ] **D21** — [Remove unrequired remote desktop access](../linux-mint.md#d21) · Result / N/A / Δ: ______
- [ ] **D22** — [Restore browser security settings and remove forced overrides](../linux-mint.md#d22) · Result / N/A / Δ: ______

### Services and firewall

- [ ] **D23** — [Identify services, then disable only the unrequired ones](../linux-mint.md#d23) · Result / N/A / Δ: ______
- [ ] **D24** — [Enable UFW with the exact required ports](../linux-mint.md#d24) · Result / N/A / Δ: ______
- [ ] **D40** — [SSH server settings, keys and a real login test](../linux-mint.md#d40) · Result / N/A / Δ: ______

### Permissions, persistence and protection

- [ ] **D25** — [Repair sensitive file permissions and unauthorized ACLs](../linux-mint.md#d25) · Result / N/A / Δ: ______
- [ ] **D26** — [Find writable root-run files and unsafe parent folders](../linux-mint.md#d26) · Result / N/A / Δ: ______
- [ ] **D27** — [Remove planted SUID/SGID bits and file capabilities](../linux-mint.md#d27) · Result / N/A / Δ: ______
- [ ] **D28** — [Distinguish missing owners from modified packages](../linux-mint.md#d28) · Result / N/A / Δ: ______
- [ ] **D29** — [Remove an unauthorized immutable flag that blocks a repair](../linux-mint.md#d29) · Result / N/A / Δ: ______
- [ ] **D30** — [Remove malicious cron and at jobs](../linux-mint.md#d30) · Result / N/A / Δ: ______
- [ ] **D31** — [Stop malicious systemd units and activation triggers](../linux-mint.md#d31) · Result / N/A / Δ: ______
- [ ] **D32** — [Remove shell aliases, startup payloads and PATH hijacks](../linux-mint.md#d32) · Result / N/A / Δ: ______
- [ ] **D33** — [Repair hosts/DNS only when the values are wrong](../linux-mint.md#d33) · Result / N/A / Δ: ______
- [ ] **D34** — [Correct sysctl values without applying unreviewed files](../linux-mint.md#d34) · Result / N/A / Δ: ______
- [ ] **D35** — [Keep logs working and test a new event](../linux-mint.md#d35) · Result / N/A / Δ: ______
- [ ] **D36** — [Restore AppArmor without breaking required applications](../linux-mint.md#d36) · Result / N/A / Δ: ______
- [ ] **D37** — [Disable unwanted removable-media autorun](../linux-mint.md#d37) · Result / N/A / Δ: ______
- [ ] **D38** — [Optional explicit policy: core dumps and Ctrl+Alt+Del](../linux-mint.md#d38) · Result / N/A / Δ: ______
- [ ] **D39** — [Core checkpoint — choose only evidenced remaining work](../linux-mint.md#d39) · Result / N/A / Δ: ______

### Final verification

- [ ] **D79** — [Final fresh-session and required-service tests](../linux-mint.md#d79) · Result / N/A / Δ: ______
- [ ] **D80** — [Final unresolved-only pass and handoff](../linux-mint.md#d80) · Result / N/A / Δ: ______

## Optional lookup only — not 38 extra required tasks

Use a card for an explicit README requirement or a concrete unresolved finding. All absent/unrequired cards can be N/A. Do not repeat a core repair here.

- [ ] **D41** — [Legacy inetd/xinetd remote-login services](../linux-mint.md#d41) · Finding / N/A: ______
- [ ] **D42** — [Required NFS exports and RPC access](../linux-mint.md#d42) · Finding / N/A: ______
- [ ] **D43** — [CUPS printing and remote administration](../linux-mint.md#d43) · Finding / N/A: ______
- [ ] **D44** — [Avahi, Bluetooth and other discovery](../linux-mint.md#d44) · Finding / N/A: ______
- [ ] **D45** — [Container/virtualization groups and API sockets](../linux-mint.md#d45) · Finding / N/A: ______
- [ ] **D46** — [Sudo include files, plugins and environment](../linux-mint.md#d46) · Finding / N/A: ______
- [ ] **D47** — [Injected loader preload and library paths](../linux-mint.md#d47) · Finding / N/A: ______
- [ ] **D48** — [Logrotate scripts running as root](../linux-mint.md#d48) · Finding / N/A: ______
- [ ] **D49** — [systemd generators, tmpfiles and sysusers](../linux-mint.md#d49) · Finding / N/A: ______
- [ ] **D50** — [Initramfs and legacy startup hooks](../linux-mint.md#d50) · Finding / N/A: ______
- [ ] **D51** — [GRUB arguments and authorized recovery](../linux-mint.md#d51) · Finding / N/A: ______
- [ ] **D52** — [Module-loading overrides](../linux-mint.md#d52) · Finding / N/A: ______
- [ ] **D53** — [Required mount restrictions and fstab](../linux-mint.md#d53) · Finding / N/A: ______
- [ ] **D54** — [Temporary-directory sticky bits and payloads](../linux-mint.md#d54) · Finding / N/A: ______
- [ ] **D55** — [All-user Cinnamon screen-lock policy and dconf overrides](../linux-mint.md#d55) · Finding / N/A: ______
- [ ] **D56** — [LightDM layered configuration that defeats the GUI](../linux-mint.md#d56) · Finding / N/A: ______
- [ ] **D57** — [Firefox user.js and enterprise policy](../linux-mint.md#d57) · Finding / N/A: ______
- [ ] **D58** — [NetworkManager profile and resolver ownership](../linux-mint.md#d58) · Finding / N/A: ______
- [ ] **D59** — [Timeshift schedules and snapshot integrity](../linux-mint.md#d59) · Finding / N/A: ______
- [ ] **D60** — [Sudo timeout and logging when specifically required](../linux-mint.md#d60) · Finding / N/A: ______
- [ ] **D61** — [Restrict su to approved administrators when requested](../linux-mint.md#d61) · Finding / N/A: ______
- [ ] **D62** — [cron.allow / cron.deny access policy](../linux-mint.md#d62) · Finding / N/A: ______
- [ ] **D63** — [at job policy and exact queued-job removal](../linux-mint.md#d63) · Finding / N/A: ______
- [ ] **D64** — [Root console policy and securetty](../linux-mint.md#d64) · Finding / N/A: ______
- [ ] **D65** — [Default umask and inherited ACLs](../linux-mint.md#d65) · Finding / N/A: ______
- [ ] **D66** — [Home dotfiles, startup files and SSH permissions](../linux-mint.md#d66) · Finding / N/A: ______
- [ ] **D67** — [X11 network listening and access control](../linux-mint.md#d67) · Finding / N/A: ______
- [ ] **D68** — [D-Bus policy and activation files](../linux-mint.md#d68) · Finding / N/A: ______
- [ ] **D69** — [Use one correct time-sync service](../linux-mint.md#d69) · Finding / N/A: ______
- [ ] **D70** — [udev/polkit USB rules and automount](../linux-mint.md#d70) · Finding / N/A: ______
- [ ] **D71** — [APT hooks, diversions and package repairs](../linux-mint.md#d71) · Finding / N/A: ______
- [ ] **D72** — [Command alternatives and symlink targets](../linux-mint.md#d72) · Finding / N/A: ______
- [ ] **D73** — [Secure Boot and module signatures — inspection only](../linux-mint.md#d73) · Finding / N/A: ______
- [ ] **D74** — [Required auditd rules and a real audit event](../linux-mint.md#d74) · Finding / N/A: ______
- [ ] **D75** — [Remote logging and journal retention](../linux-mint.md#d75) · Finding / N/A: ______
- [ ] **D76** — [Unauthorized NetworkManager profiles and secrets](../linux-mint.md#d76) · Finding / N/A: ______
- [ ] **D77** — [IPv6 firewall and listener parity](../linux-mint.md#d77) · Finding / N/A: ______
- [ ] **D78** — [Confirm ownership of an unfamiliar executable](../linux-mint.md#d78) · Finding / N/A: ______

## Unresolved findings / penalties

| Check | Exact error or issue | Last change / backup | Next test |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Final handoff

- [ ] Fresh ordinary-user login works; desktop/required files open.
- [ ] Fresh approved admin login and password-prompted sudo work.
- [ ] Guest/autologin and screen-lock behavior match the README.
- [ ] Every required service passed a real client transaction.
- [ ] Firewall permits required clients and is persistent.
- [ ] Updates/package configuration finished; any required reboot was tested.
- [ ] No unexplained penalty remains; forensic answers/evidence are preserved privately.

**Final time / score:** __________ **Remaining issue / next step:** __________
