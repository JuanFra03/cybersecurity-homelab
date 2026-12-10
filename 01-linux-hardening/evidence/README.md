# Evidence

Screenshots supporting the Project 1 write-up, numbered in the order they appear in the [project README](../README.md).

**Redaction note:** the MAC address was removed from both Nmap screenshots. All IP addresses are private addresses on an isolated virtual network. No passwords, private keys, or personal data are shown.

| File | What it shows | Step |
|---|---|---|
| `01-lynis-baseline.png` | Lynis baseline: hardening index 58, 251 tests, no firewall/intrusion software/malware scanner | Baseline |
| `02-nmap-baseline.png` | Nmap scan: 999 closed ports, 22/tcp open (OpenSSH) | Baseline |
| `03-sudo-denied-analystbob.png` | `sudo ls` refused for the standard user `analystBob` | Least privilege |
| `04-sudo-group-members.png` | `getent group sudo`: only `lunita` has sudo access | Least privilege |
| `05-sshd-config-passwordauthentication.png` | `PasswordAuthentication no` in `sshd_config` | SSH hardening |
| `06-sshd-config-permitrootlogin.png` | `PermitRootLogin no` in `sshd_config` | SSH hardening |
| `07-ssh-key-login-from-kali.png` | Successful SSH login from Kali using the key passphrase | SSH keys |
| `08-ufw-status-verbose.png` | UFW active, default deny incoming, SSH allowed from the Kali IP | Firewall |
| `09-fail2ban-service-status.png` | Fail2ban service enabled and running | Brute-force protection |
| `10-unattended-upgrades-config.png` | Automatic updates enabled (`20auto-upgrades`) | Automatic updates |
| `11-enabled-services-review.png` | List of enabled systemd units | Service review |
| `12-cups-services-disabled.png` | CUPS units shown as disabled | Service review |
| `13-listening-ports-ss.png` | `sudo ss -tulpn`: SSH and avahi on all interfaces, other services on loopback only | Port review |
| `14-sshd-effective-settings.png` | `sudo sshd -T` showing password auth, root login, and keyboard-interactive auth all `no` | Verification |
| `15-failed-ssh-attempts-connection-refused.png` | Rejected logins, then `Connection refused` after the ban | Testing |
| `16-fail2ban-banned-ip.png` | `fail2ban-client status sshd` with the Kali IP banned | Testing |
| `17-fail2ban-unban-ip.png` | Ban status and the `unbanip` command | Recovery |
| `18-ssh-key-login-after-unban.png` | Successful key login after the ban was removed | Recovery |
| `19-journalctl-failed-attempts.png` | SSH log entries for the failed attempts from the Kali address | Log analysis |
| `20-lynis-after-hardening.png` | Lynis after hardening: hardening index 62, 257 tests, firewall and intrusion software detected | Re-audit |
| `21-nmap-after-hardening.png` | Nmap after hardening: 22/tcp open, 999 ports filtered | Re-audit |
| `troubleshooting-sshd-T-without-sudo.png` | `sshd -T` failing without `sudo` (see Lessons Learned) | Troubleshooting |

## Naming convention

`NN-short-description.png`, numbered in the order the evidence appears in the write-up. Lowercase with hyphens.
