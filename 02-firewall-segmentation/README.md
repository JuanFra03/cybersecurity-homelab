# Project 2: Network Segmentation with pfSense (LAN / DMZ)

**Status:** Completed
**Date:** December 2026
**Skills demonstrated:** Firewall deployment, network segmentation, rule design (least privilege), DHCP configuration, connectivity testing, VirtualBox virtual networking

---

## Objective

Deploy a pfSense firewall in a virtual lab and use it to separate two network zones:

- **LAN** (trusted): a Windows client that may reach the internet and the DMZ.
- **DMZ** (untrusted/exposed): an Ubuntu host that may **not** reach the internet or the LAN.

This mirrors a common real-world design: if a server in the DMZ is compromised, the firewall prevents it from being used to pivot into the internal network.

## Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Firewall | pfSense CE 2.7.2-RELEASE (amd64), per the pfSense dashboard (evidence 14) |
| LAN client | Windows 11 (VM `WindowsLan`, user `vboxuser`) |
| DMZ host | Ubuntu (VM `UbuntuDMZ`, hostname `UbuntuClient`) |
| pfSense adapters | Adapter 1: Bridged to the host's network (WAN) / Adapter 2: Internal Network `Lan-net` (LAN) / Adapter 3: Internal Network `DMZ` (DMZ). All Intel PRO/1000 MT Desktop |
| Domain | `Delta1.lan` |

### Addressing

| Zone | Device | Address |
|---|---|---|
| WAN | pfSense | 10.168.168.44 |
| LAN | pfSense (gateway) | 192.168.1.1/24 |
| LAN | Windows client | 192.168.1.2/24 |
| DMZ | pfSense (gateway) | 192.168.2.1/24 |
| DMZ | Ubuntu host | 192.168.2.2/24 |

> **Note:** The pfSense dashboard (evidence 14) shows an admin session from 192.168.1.2, the Windows client. Evidence 05 was captured earlier the same day, when the client held a DHCP lease of 192.168.1.102.

![Network diagram](evidence/01-network-diagram-delta1.png)

## Summary of Results

| Test | Source | Destination | Expected | Result |
|---|---|---|---|---|
| Internet access | Windows (LAN) | google.es | Allowed | Passed (4/4 replies, 0% loss) |
| Reach firewall WAN address | Windows (LAN) | 10.168.168.44 | Allowed | Passed (4/4 replies) |
| Reach DMZ host | Windows (LAN) | 192.168.2.2 | Allowed | Passed (4/4 replies, TTL=63) |
| DNS / internet from DMZ | Ubuntu (DMZ) | google.es | Blocked | Passed: name resolution failed |
| DMZ to LAN gateway | Ubuntu (DMZ) | 192.168.1.1 | Blocked | Passed: no replies |
| Ping public IP from DMZ | Ubuntu (DMZ) | 8.8.8.8 | Blocked | Passed: no reply |
| TCP 443 from DMZ | Ubuntu (DMZ) | 8.8.8.8:443 | Blocked | Passed: connection timed out |
| Ping LAN host from DMZ | Ubuntu (DMZ) | 192.168.1.2 | Blocked | Passed: 3 sent, 0 received, 100% loss |
| TCP 445 from DMZ to LAN | Ubuntu (DMZ) | 192.168.1.2:445 | Blocked | Passed: connection timed out |

## Methodology

### 1. Build the virtual machines
Three VMs were created in VirtualBox: the pfSense firewall, a Windows client and an Ubuntu host. pfSense CE was installed from the downloaded installer image into the first VM, with the web interface reached from the clients afterwards.

### 2. Configure the virtual network
The pfSense VM has three adapters. Adapter 1 is bridged to the host network and becomes the WAN (pfSense receives its WAN address by DHCP). Adapters 2 and 3 are attached to **Internal Networks** named `Lan-net` and `DMZ`, one per zone. Each client VM has a single adapter on the matching internal network (Windows on `Lan-net`, Ubuntu on `DMZ`), so the two clients can only communicate through pfSense and their only path out is through the firewall.

![VirtualBox network adapters for the three VMs](evidence/02-virtualbox-network-adapters.png)

### 3. Assign interfaces and addresses
The pfSense interfaces were assigned to WAN, LAN (192.168.1.1/24) and DMZ (192.168.2.1/24) as shown in the diagram.

### 4. Enable DHCP on each internal interface
A DHCP server was enabled on the LAN and the DMZ interfaces so each client receives an address, gateway and DNS server automatically.

![LAN DHCP server](evidence/03-pfsense-dhcp-lan.png)
![DMZ DHCP server](evidence/04-pfsense-dhcp-dmz.png)

### 5. Verify the LAN client received its configuration
The Windows client obtained its address, gateway (192.168.1.1), DNS server (192.168.1.1) and the `Delta1.lan` domain suffix from pfSense.

![Windows ipconfig /all](evidence/05-windows-ipconfig-dhcp-lease.png)

### 6. Review the firewall rules
Rules are evaluated per interface, top to bottom, on inbound traffic. Anything that matches no pass rule is blocked (default deny). Full detail is in [firewall-rules.md](firewall-rules.md).

| Interface | Rules | Effect |
|---|---|---|
| LAN | Default "allow LAN to any" (IPv4 and IPv6) plus the anti-lockout rule | LAN may reach the internet and the DMZ |
| DMZ | Block, IPv4 (any protocol), source DMZ subnets, destination any ("block DMZ access to network"). No pass rules | The DMZ cannot reach the internet, the LAN or the firewall |
| WAN | ICMP ping to the firewall, and HTTPS (443) from WAN subnets to the firewall | Lets me ping and manage pfSense from the host network |

![LAN rules](evidence/11-pfsense-lan-rules.png)
![WAN rules](evidence/10-pfsense-wan-rules.png)
![DMZ rules at first test: none defined](evidence/12-pfsense-dmz-rules.png)

The first DMZ tests were run with no DMZ rules. An explicit block rule was added afterwards:

**Block, IPv4 any protocol, source `DMZ subnets`, destination any, "block DMZ access to network"**

![DMZ block rule](evidence/16-pfsense-dmz-block-rule.png)

The rule was first created for TCP only and then changed to any protocol, so it now also matches ICMP (ping) and UDP (including DNS). Its counter showed 0/180 B after the change, meaning the rule has dropped packets. Default deny remains as a backstop because the DMZ has no pass rules.

### 7. Test
**From the LAN (allowed):**

![Windows ping to the internet](evidence/06-windows-ping-internet.png)
![Windows ping to the firewall WAN address](evidence/07-windows-ping-pfsense-wan-address.png)
![Windows ping to the DMZ host](evidence/08-windows-ping-dmz-host.png)

**From the DMZ (blocked):**

With the DMZ rule list still empty (default deny):

![Ubuntu blocked pings](evidence/09-ubuntu-dmz-blocked-ping.png)

After adding the TCP block rule, a ping to a public IP address (no DNS involved) gets no reply, and a TCP connection to port 443 times out:

![Ubuntu ping 8.8.8.8, no reply](evidence/17-ubuntu-ping-8-8-8-8-no-reply.png)
![Ubuntu TCP 443 to 8.8.8.8 times out](evidence/18-ubuntu-tcp-443-timeout.png)

These two tests were captured while the rule was still TCP-only: the ping was dropped by default deny (ICMP), and the `nc` connection by the TCP block rule.

**Repeated after changing the rule to any protocol:**

![Ping 8.8.8.8: 100% loss](evidence/19-ubuntu-ping-8-8-8-8-100-percent-loss.png)
![Ping the LAN host: 100% loss](evidence/20-ubuntu-ping-lan-host-100-percent-loss.png)
![TCP 445 to the LAN host times out](evidence/21-ubuntu-tcp-445-lan-host-timeout.png)

The pfSense DMZ traffic graph shows inbound traffic on the DMZ interface (`opt1 in`) while outbound stays at zero, which fits the Ubuntu host sending packets that receive no replies. The graph cannot show which packets were dropped.

![DMZ traffic graph](evidence/15-pfsense-dmz-traffic-graph.png)

**Dashboard confirming the interface addresses (WAN 10.168.168.44, LAN 192.168.1.1, DMZ 192.168.2.1):**

![pfSense dashboard](evidence/14-pfsense-dashboard.png)

## Observations

- The LAN client reached the internet with 0% packet loss.
- The LAN client reached the DMZ host (192.168.2.2) with 0% loss. The reply TTL of 63 (one less than a typical Linux default of 64) shows the traffic crossed one routed hop, the pfSense firewall.
- The Ubuntu host could not resolve `google.es` and received no replies from `192.168.1.1`, confirming that DMZ traffic is being dropped. The DMZ interface has no rules, so pfSense's default deny does the blocking.
- pfSense is **stateful**: replies to connections that the LAN initiates are allowed back from the DMZ automatically, so the DMZ's default deny only stops connections the DMZ itself starts.
- The DMZ DHCP pool in evidence 04 starts at 192.168.2.1, which is the firewall's own address. A pool should start above the gateway address (for example .10).

## Limitations and Next Steps

- Add a `tracert 8.8.8.8` from Windows (first hop should be 192.168.1.1) to show the internet path explicitly.
- The DMZ tests show DNS failure and no reply from the firewall's LAN address. A direct DMZ-to-Windows ping (`ping 192.168.1.2`) and a ping to a public IP (`ping 8.8.8.8`) would remove any ambiguity.
- Capture the blocked DMZ attempts in **Status > System Logs > Firewall** (enable logging on the DMZ rule). The log entries, not the timeouts alone, show that pfSense is the device dropping the traffic. A host firewall on the Windows machine could also drop pings and port 445.
- Narrow the WAN rules (the HTTPS rule exposes the web interface to the whole host network) once initial setup is done.
- Host a web server in the DMZ (nginx) and restrict LAN access to ports 80/443 only.
- Run an Nmap scan from the LAN against the DMZ to document exposed ports.

## Files in this folder

| File | Description |
|---|---|
| [README.md](README.md) | This overview |
| [firewall-rules.md](firewall-rules.md) | Rule table and rule logic |
| [commands.md](commands.md) | Commands used for testing |
| [LESSONS_LEARNED.md](LESSONS_LEARNED.md) | Problems, fixes and takeaways |
| [evidence/](evidence/) | Diagram and screenshots (see evidence/README.md) |

## Reference

- Video walkthrough used as a guide (Spanish): "PFSENSE 02. LAN & DMZ", https://www.youtube.com/watch?v=G-ZETVfaFb4
