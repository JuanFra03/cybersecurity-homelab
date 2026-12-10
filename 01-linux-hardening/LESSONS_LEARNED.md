# Lessons Learned

## What worked well

- **Testing before locking down.** Confirming the key login worked before disabling passwords meant SSH access was never at risk.
- **Verifying effective settings.** `sudo sshd -T` shows what SSH will really use, which is more reliable than reading the config file.
- **Checking the result with a second tool.** The Lynis score, the Nmap scan, the Fail2ban status, and the SSH log each confirmed a different part of the same story.
- **Evidence as I went.** Capturing screenshots at each step made the final write-up straightforward.

## Problems and how I solved them

| Problem | Cause | Fix |
|---|---|---|
| `Bad escape character 'ygen'` | The key generation command was typed as `ssh -keygen`. It is one word, `ssh-keygen`. | Re-ran the command correctly. |
| `ssh-copy-id: ERROR: No identities found` | The command was run on the Ubuntu system, but the key pair had been created on Kali. | Ran `ssh-copy-id` from Kali, where the key exists. |
| A key login test that did not test the key | The first "login" connected Ubuntu to itself, so the key was never used. | Repeated the test from Kali and confirmed it asked for the key passphrase and not the account password. |
| `sshd: no hostkeys available -- exiting` | `sshd -T` was run without `sudo`, so it could not read the host keys. | Ran `sudo sshd -T`. See [the screenshot](evidence/troubleshooting-sshd-T-without-sudo.png). |
| `Connection refused` for a valid user | Fail2ban had banned the Kali IP after repeated failed logins. Bans apply to the address, not the username. | Confirmed the ban with `fail2ban-client status sshd` and removed it with `unbanip`. |
| Failed-login tests always ended in `Permission denied (publickey)` | The test used `-o PubkeyAuthentication=no`, and password login was disabled, so no method was left. | Understood this as the intended result and logged in normally, without that option, for real access. |
| `cupsd` still listening after its units were disabled | The `cups.service` and `cups.path` units were disabled, but `cupsd` was still running in the later port check. The exact cause was not investigated. | Recorded it as a follow-up. Checking with `ss -tulpn` after the change is what exposed it. |

## Key takeaways

- **The score is not the whole story.** The Lynis index rose from 58 to 62. Some of the most important controls, such as key-only SSH, are not weighted heavily by the audit. A score is useful for comparing before and after, but it should be read alongside direct tests.
- **Closed and filtered mean different things in Nmap.** Before the firewall, the 999 other ports were reported as closed because the system replied that nothing was listening. After the firewall, they were reported as filtered because packets are dropped without any reply. The second result tells a scanner far less.
- **Know which layer is responding.** `Permission denied` came from SSH, and `Connection refused` came from Fail2ban's ban. Working out which control produced each message was necessary to interpret the test.
- **Verify a change after making it.** Disabling a service and confirming it is no longer running are separate steps. The port review caught a service that was still active.
- **Logs tell the other side of the story.** The SSH log separates attempts for accounts that do not exist (`Invalid user`) from attempts for real accounts (`authenticating user`), which is useful when deciding whether an attacker already knows valid usernames.
- **Keep an alternative way in.** Console access to the virtual machine, plus a second open session, prevents a typo in the SSH configuration from causing a lockout.
- **Defaults differ by edition.** The Desktop edition enables more services than a server install, so there was more to review.
- **Keep tool versions constant.** The same Lynis version was used for both audits so the results are comparable, even though Lynis reported it was more than six months old.

## What I would do differently

- Update the system first, as the plan says. The baseline was taken without that step, so the starting point included pending updates.
- Save the baseline Lynis report and Nmap output as files as well as screenshots, so the before and after can be compared with `diff`.
- Check the firewall rules after creating them. SSH currently appears twice in the UFW rule list, and the duplicate should be removed.
- Run the post-hardening Nmap scan from a second machine that the firewall does not allow, as well as from Kali.
- Investigate why `cupsd` was still running and review `avahi-daemon`, which was identified but not disabled, then re-run the port review.
