# Project 1: Linux Server Hardening

A hands-on project in which a default Ubuntu installation is audited, hardened, attacked from a second machine, and re-audited. Each control is documented with evidence and a short explanation of why it matters.

**Status:** Complete  
**Date:** December 9, 2026  
**Skills shown:** least privilege, SSH key authentication, SSH hardening, host firewall configuration, brute-force protection, automatic patching, service and port review, log analysis, security auditing (Lynis), network scanning (Nmap)

## Objective

Reduce the attack surface of a default Ubuntu system and measure the result. Success was defined as:

- Administrative access limited to one account.
- SSH accepting key-based logins only, with direct root login disabled.
- A host firewall restricting inbound traffic.
- Repeated failed logins automatically blocked and visible in the logs.
- Security updates applied automatically.
- A measurable change between a baseline and a final audit and scan.

## Environment

| Item | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Target system | Ubuntu 26.04.1 LTS (Desktop edition), kernel 7.0.0-48-generic, `10.0.2.4` |
| Attacker/test system | Kali Linux, `10.0.2.15` |
| Network | Private virtual network, `10.0.2.0/24` |
| Tools | Lynis 3.1.6, Nmap 7.99, OpenSSH 10.2p1, UFW, Fail2ban, unattended-upgrades |

All systems are personal lab machines on an isolated virtual network. No real systems or production data were involved.

## Procedure

The project was based on an 11-step hardening plan. Step 1 (system update) was not performed before the baseline, and the other steps were completed as described in this write-up:

1. **Update the system** with `sudo apt update && sudo apt upgrade -y`. *Not performed before the baseline.*
2. **Take a baseline.** Install Lynis, run `sudo lynis audit system`, record the hardening index, and run `nmap -sV` from Kali against the target.
3. **Apply least privilege.** Create a second user without sudo, confirm `sudo ls` is denied, and review who has sudo with `getent group sudo`.
4. **Set up SSH keys.** Generate an ed25519 key pair, copy the public key to the server, and confirm key login works.
5. **Lock down SSH.** Set `PasswordAuthentication no` and `PermitRootLogin no`, check `/etc/ssh/sshd_config.d/` for overrides, verify with `sshd -T`, then restart SSH while keeping a second session open.
6. **Enable the firewall.** Default deny incoming, default allow outgoing, allow SSH, enable UFW, and check the status.
7. **Add brute-force protection.** Install and enable Fail2ban and check the `sshd` jail.
8. **Turn on automatic security updates** with `unattended-upgrades`.
9. **Remove what is not needed.** List enabled services and open ports, and disable anything unnecessary. In this project the printing units (CUPS) were disabled. The port review also found `avahi-daemon` and a still-running `cupsd`, which were documented but not changed (see Next Steps).
10. **Test the controls.** Make several wrong SSH logins from Kali, confirm Fail2ban bans the address, and find the attempts in the SSH logs.
11. **Re-audit.** Run Lynis again, repeat the same Nmap scan, and compare both against the baseline.

One deliberate change from the plan: in step 6, SSH was allowed only from the Kali test system's address (`10.0.2.15`) rather than from anywhere, which is stricter than the general `allow OpenSSH` rule.

## Summary of Results

| Metric | Before | After |
|---|---|---|
| Lynis hardening index | 58 | 62 |
| Lynis tests performed | 251 | 257 |
| Firewall detected by Lynis | No | Yes |
| Intrusion software detected by Lynis | No | Yes |
| Malware scanner detected by Lynis | No | No |
| Nmap: open ports | 22/tcp (ssh) | 22/tcp (ssh) |
| Nmap: other 999 ports | Closed (host replies with a reset) | Filtered (packets dropped, no response) |
| SSH password authentication | Enabled (default) | Disabled |
| SSH root login | `prohibit-password` (default) | Disabled |
| Accounts with sudo access | Not reviewed | 1 (`lunita`) |
| Host firewall (UFW) | Not installed or active | Active, default deny incoming |
| Brute-force protection | None | Fail2ban `sshd` jail, ban confirmed |
| Automatic security updates | Not verified | Enabled |

The hardening index rose by four points. The most meaningful change is in the Nmap result: before hardening, closed ports answered the scan, and after hardening the firewall silently drops the traffic, so a scanner learns less about the system. SSH remains reachable from the one address that was allowed.

## Methodology

### 1. Baseline assessment

Lynis was installed and run with `sudo lynis audit system` to record a starting point. The baseline hardening index was **58** (251 tests performed, 1 plugin enabled). Lynis reported no firewall, no intrusion software, and no malware scanner.

![Lynis baseline](evidence/01-lynis-baseline.png)

An Nmap service scan from the Kali system (`nmap -sV 10.0.2.4`) showed 999 closed TCP ports and one open port: **22/tcp (SSH, OpenSSH 10.2p1)**. The MAC address was redacted from the screenshot.

![Nmap baseline](evidence/02-nmap-baseline.png)

### 2. Least privilege

A second account, `analystBob`, was created with `adduser` and not added to the `sudo` group. Logging in as that user and running `sudo ls` was refused, confirming the account has no administrative rights.

![sudo denied for analystBob](evidence/03-sudo-denied-analystbob.png)

`getent group sudo` was used to review administrative access. Only `lunita` is a member of the `sudo` group.

![sudo group members](evidence/04-sudo-group-members.png)

**Why it matters:** if a standard account is compromised, the attacker cannot change the system. Administrative rights are held by as few accounts as possible.

### 3. SSH key authentication

An ed25519 key pair was generated on the Kali system. The private key stays on Kali. The public key was installed on the Ubuntu system with `ssh-copy-id`. A login from Kali then succeeded using the key passphrase, not the account password.

![SSH key login from Kali](evidence/07-ssh-key-login-from-kali.png)

**Why it matters:** a key cannot be guessed the way a password can, which removes the main target of brute-force attacks. Key login was confirmed before password login was disabled so that access was never lost.

### 4. SSH hardening

In `/etc/ssh/sshd_config`, two settings were changed:

- `PasswordAuthentication no`: SSH accepts keys only.
- `PermitRootLogin no`: nobody can log in directly as `root` over SSH.

![PasswordAuthentication set to no](evidence/05-sshd-config-passwordauthentication.png)
![PermitRootLogin set to no](evidence/06-sshd-config-permitrootlogin.png)

The effective configuration was verified with `sudo sshd -T`, which prints the values SSH actually uses after combining all configuration files. This guards against a file in `/etc/ssh/sshd_config.d/` silently overriding the change.

![Effective SSH settings](evidence/14-sshd-effective-settings.png)

### 5. Host firewall (UFW)

UFW was configured with a default policy of deny for incoming traffic and allow for outgoing traffic. SSH access was limited to the address of the Kali test system (`10.0.2.15`). A dedicated firewall project later in this portfolio covers firewalling in more depth.

![UFW status](evidence/08-ufw-status-verbose.png)

### 6. Brute-force protection (Fail2ban)

Fail2ban was installed and set to start at boot. Its `sshd` jail watches the SSH log and temporarily bans addresses with repeated failed logins.

![Fail2ban service status](evidence/09-fail2ban-service-status.png)

### 7. Automatic security updates

`unattended-upgrades` was installed and enabled. Both `Update-Package-Lists` and `Unattended-Upgrade` are set to `"1"`.

![Unattended upgrades configuration](evidence/10-unattended-upgrades-config.png)

### 8. Service and port review

Enabled services were listed with `systemctl list-unit-files --state=enabled` and reviewed for anything unnecessary on this system. The printing units (`cups.service` and `cups.path`) were identified as not needed and disabled.

![Enabled services review](evidence/11-enabled-services-review.png)
![CUPS units disabled](evidence/12-cups-services-disabled.png)

Listening ports were then reviewed with `sudo ss -tulpn`:

- **Listening on all interfaces:** SSH (22/tcp, IPv4 and IPv6) and `avahi-daemon` (5353/udp, multicast DNS).
- **Listening on the loopback address only:** `systemd-resolved` (53), `chronyd` (323/udp), and `cupsd` (631/tcp).

![Listening ports](evidence/13-listening-ports-ss.png)

The port check shows that `cupsd` was still running after its units were disabled, although only on the loopback address, so it is not reachable from other machines. `avahi-daemon` was identified as a candidate for removal on a system that does not need network discovery, but it was **not disabled** in this project. Both are recorded under Next Steps.

**Why it matters:** every running service is potential attack surface. The Desktop edition of Ubuntu enables more services than a server install.

## Testing and Validation

### Failed login attempts and automatic ban

From the Kali system, SSH logins were attempted with public key authentication disabled on the client (`-o PubkeyAuthentication=no`) and with several usernames. Each attempt was rejected with `Permission denied (publickey)`, which confirms that password login is no longer accepted. After repeated failures from the same address, the next attempt, even with the valid username, ended with `Connection refused`.

![Failed SSH attempts and refused connection](evidence/15-failed-ssh-attempts-connection-refused.png)

Fail2ban confirmed the cause. The `sshd` jail reported one banned address, the Kali system (`10.0.2.15`).

![Fail2ban banned IP](evidence/16-fail2ban-banned-ip.png)

### Log analysis

The SSH service log (`sudo journalctl -u ssh --since "2 hours ago"`) records the same activity from the server side. Every entry comes from `10.0.2.15`. The log shows attempts for non-existent accounts as `Invalid user` (for example `fakeuser`, `bob`, `mike`, `perez`, and `cat`) and attempts for real accounts as `Connection closed by authenticating user`. The entries are visible with timestamps, source address, and port, which is the information an analyst would use to investigate.

![SSH log entries](evidence/19-journalctl-failed-attempts.png)

### Recovery

The address was removed from the ban list with `fail2ban-client set sshd unbanip`, and the key login worked again.

![Fail2ban unban](evidence/17-fail2ban-unban-ip.png)
![SSH key login after unban](evidence/18-ssh-key-login-after-unban.png)

### Re-audit

Lynis was run again with the same version and command. The hardening index rose from **58 to 62**, with 257 tests performed. Lynis now detects a firewall and intrusion software. It still reports no malware scanner.

![Lynis after hardening](evidence/20-lynis-after-hardening.png)

The same Nmap scan was repeated from the Kali system (`nmap -sV 10.0.2.4 -oN after.txt`). Port 22 is still open, since SSH is allowed from this address. The other 999 ports changed from **closed** to **filtered (no response)**, because the firewall now drops unsolicited traffic instead of letting the system reply.

![Nmap after hardening](evidence/21-nmap-after-hardening.png)

## Observations

- The score improved by four points, even though the hardening changes address several high-impact risks. Lynis weighs many checks this project did not touch, such as kernel parameters, password aging, file system layout, and audit logging.
- Fail2ban bans by IP address, not by username, so a ban blocks all further access from that machine, including valid logins.
- With password authentication disabled, failed SSH logins are rejected during authentication. This test therefore demonstrates the ban threshold and the log trail, but not a password brute-force.
- The Nmap scan was run from the one address the firewall allows. The result for a machine that is not allowed was not tested.

## Next Steps

- Stop the services the port review found still running: `cupsd`, and `avahi-daemon` (identified but not changed in this project). Then repeat `ss -tulpn` to confirm they are gone.
- Apply the pending system updates, then repeat the audit to see whether the score changes.
- Address additional Lynis suggestions, such as a malware scanner and further SSH options.
- Remove redundant firewall entries (SSH is listed twice in the UFW rules).
- Repeat the audit after each change to see which controls move the score.

## Files in This Folder

- [`commands.md`](commands.md): commands used in this project
- [`LESSONS_LEARNED.md`](LESSONS_LEARNED.md): problems encountered and what was learned
- [`evidence/`](evidence/): screenshots supporting each step
