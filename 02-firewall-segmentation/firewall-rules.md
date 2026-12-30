# Firewall Rules

pfSense evaluates rules **per interface, on inbound traffic, from top to bottom**. The first matching rule wins. Traffic that matches no pass rule is blocked (default deny).

## Rules as configured

### LAN interface

| # | Action | Protocol | Source | Destination | Description |
|---|---|---|---|---|---|
| 1 | Pass | any | any | LAN address, ports 443/80 | Anti-lockout rule (built in) |
| 2 | Pass | IPv4 * | LAN subnets | any | Default allow LAN to any rule |
| 3 | Pass | IPv6 * | LAN subnets | any | Default allow LAN IPv6 to any rule |

![LAN rules](evidence/11-pfsense-lan-rules.png)

### DMZ interface

**First tests:** no rules were defined, so default deny applied.

![DMZ rules, none defined](evidence/12-pfsense-dmz-rules.png)

**Current rule:**

| # | Action | Protocol | Source | Destination | Description |
|---|---|---|---|---|---|
| 1 | Block | IPv4 (any) | DMZ subnets | any | block DMZ access to network |

![DMZ block rule](evidence/16-pfsense-dmz-block-rule.png)

The rule was first created for TCP only and then changed to any protocol, so it covers TCP, UDP and ICMP. Its counter read 0/180 B after the change. Default deny remains as a backstop.

### WAN interface

| # | Action | Protocol | Source | Destination | Description |
|---|---|---|---|---|---|
| 1 | Pass | IPv4 ICMP (any) | any | This Firewall (self) | Ping from anywhere |
| 2 | Pass | IPv4 TCP | WAN subnets | This Firewall (self), port 443 | HTTPS access (web interface) |

![WAN rules](evidence/10-pfsense-wan-rules.png)

## Logic

- **LAN to internet/DMZ:** allowed by the default LAN rule. Because pfSense tracks connection state, DMZ replies to LAN-initiated traffic are permitted automatically.
- **DMZ to anything:** blocked by the DMZ block rule, with default deny as a backstop since the DMZ has no pass rules. This covers the internet, the LAN and the firewall's own interfaces.
- **WAN:** two management rules let the host network ping the firewall and open its web interface on port 443.
- **Why this matters:** a compromised DMZ host cannot start connections toward the internal network.

## Design notes

- With no DMZ pass rules, DNS to pfSense (192.168.2.1) is also blocked. That is why name resolution failed from the Ubuntu host. If the DMZ needs DNS or updates, add specific pass rules (for example, DMZ to the firewall on UDP 53).
- Enable **Log packets that are handled by this rule** on the DMZ rule to see every blocked attempt in **Status > System Logs > Firewall**.
- A tighter least-privilege design would limit the LAN rule to required ports (for example 80/443 to the DMZ).
- The WAN HTTPS rule exposes the web interface to the whole host network. It is a lab convenience and should be removed or narrowed outside a lab.
