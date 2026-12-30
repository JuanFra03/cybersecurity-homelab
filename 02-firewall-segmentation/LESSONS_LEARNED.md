# Lessons Learned: Project 2 (pfSense LAN / DMZ Segmentation)

## What worked well

- Using **Internal Networks** in VirtualBox gave true isolation: the Windows and Ubuntu VMs can only communicate through pfSense.
- Keeping the rule set small (pfSense's default LAN allow rule and no pass rules on the DMZ) made the behavior easy to predict and test.
- Testing from both sides (allowed from the LAN, blocked from the DMZ) proved the policy in both directions.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| pfSense VM showed `PXE-E06` at boot | No bootable media attached | Extracted the `.iso.gz`, attached the ISO and set the boot order to Optical first |
| The installer's version number (v1.2) looked different from the pfSense release | v1.2 is the installer version, not the pfSense version | Enabled the CE repositories in the installer |
| First boot asked "Should VLANs be set up now?" | pfSense asks before interface assignment | Answered `n`; no VLANs needed for this lab |
| Interfaces appeared as AMD PCnet (`le*`) instead of Intel (`em*`) | The VM adapter type had changed | Set every adapter to Intel PRO/1000 MT Desktop |
| Ubuntu could not resolve `google.es` | With no DMZ pass rules, default deny also blocks DNS to the firewall | Expected result; add a narrow DNS pass rule on the DMZ if it ever needs it |

## Key takeaways

1. **Match the test to the rule.** My first block rule was TCP-only, so a ping test (ICMP) was blocked by default deny, not by the rule. A TCP test (`nc -zv -w 5 8.8.8.8 443`) exercised it, and I then changed the protocol to Any.
2. **Re-test after every rule change, and know the source options.** In pfSense `DMZ address` is the firewall's own interface IP, while `DMZ subnets` is the whole network, so the choice decides which hosts a rule matches.
3. **Default deny is a policy.** An interface with no pass rules blocks everything entering it, so the DMZ was isolated without writing a block rule.
4. **Rule order and direction matter.** Rules apply to inbound traffic on the interface where it enters, and the first match wins.
5. **Stateful filtering.** Return traffic for allowed connections is permitted without extra rules.
6. **Segmentation limits blast radius.** A host in the DMZ cannot be used to reach the LAN.
7. **Blocking everything also blocks DNS.** A name-resolution error is a symptom of the block, not the whole proof; test by IP address as well.
8. **Check the client's adapters.** A leftover NAT adapter on a client would give it a path to the internet that skips the firewall, so each client should have only its zone's internal-network adapter.

## What I would do differently

- Confirm the path with `tracert` so the test shows traffic going through pfSense.
- Start the DMZ DHCP pool above the gateway address (for example 192.168.2.10).
- Capture the firewall log showing the blocked DMZ traffic as evidence.
- Create the DMZ block rule with protocol Any and logging enabled from the start.
- Remove or tighten the WAN rules used for management once setup is done.
- Restrict the LAN rule to specific ports instead of "any".
