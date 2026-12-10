# Commands

Commands used in Project 1, grouped by step. `UBUNTU-IP` is `10.0.2.4` and `KALI-IP` is `10.0.2.15` in this lab.

## 1. Update the system (Ubuntu)

This step is part of the hardening plan but was not performed before the baseline in this project.

```bash
sudo apt update && sudo apt upgrade -y
```
Refreshes the package lists and installs available updates.

## 2. Baseline

**Ubuntu**
```bash
sudo apt install lynis -y
sudo lynis audit system
```
Installs Lynis and runs a full system audit. The hardening index is shown in the summary.

**Kali**
```bash
nmap -sV UBUNTU-IP
```
Scans the target and detects the version of each open service.

## 3. Least privilege (Ubuntu)

```bash
sudo adduser analystBob
su - analystBob
sudo ls
exit
getent group sudo
```
Creates a standard user, switches to it, confirms `sudo` is refused, then lists the members of the `sudo` group.

## 4. SSH keys

**Kali**
```bash
ssh-keygen -t ed25519
ssh-copy-id lunita@UBUNTU-IP
ssh lunita@UBUNTU-IP
```
Creates a key pair, installs the public key on Ubuntu, and tests the key login.

## 5. SSH hardening (Ubuntu)

```bash
sudo nano /etc/ssh/sshd_config
ls /etc/ssh/sshd_config.d/
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|kbdinteractiveauthentication'
sudo systemctl restart ssh
```
Settings changed in `sshd_config`:
```
PasswordAuthentication no
PermitRootLogin no
```
`sshd -t` checks the syntax. `sshd -T` shows the effective settings and needs `sudo`.

## 6. Firewall (Ubuntu)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from KALI-IP to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```
Blocks inbound traffic by default, allows SSH only from the test system, and shows the result. The general plan uses `sudo ufw allow OpenSSH`; the resulting rules (see `evidence/08-ufw-status-verbose.png`) are stricter.

## 7. Fail2ban (Ubuntu)

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban
sudo fail2ban-client status sshd
```
Installs Fail2ban, starts it now and at boot, and shows the state of the `sshd` jail.

## 8. Automatic updates (Ubuntu)

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

## 9. Service and port review (Ubuntu)

```bash
systemctl list-unit-files --state=enabled
sudo ss -tulpn
sudo systemctl disable --now cups.service cups.path
```
Lists services that start at boot, lists listening ports with the program behind each (`-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numeric), and disables the printing units (shown as disabled in `evidence/12-cups-services-disabled.png`). `avahi-daemon` was identified in the port review but not disabled.

## 10. Testing

**Kali**
```bash
ssh -o PubkeyAuthentication=no USERNAME@UBUNTU-IP
```
Repeated with several usernames to trigger the Fail2ban ban.

**Ubuntu**
```bash
sudo fail2ban-client status sshd
sudo journalctl -u ssh --since "2 hours ago"
sudo fail2ban-client set sshd unbanip KALI-IP
```
Shows the banned address, reads the SSH log entries from the last two hours, then removes the ban.

## 11. Re-audit

**Ubuntu**
```bash
sudo lynis audit system
```

**Kali**
```bash
nmap -sV UBUNTU-IP -oN after.txt
```
Repeats the baseline scan and saves the output to a file for comparison.
