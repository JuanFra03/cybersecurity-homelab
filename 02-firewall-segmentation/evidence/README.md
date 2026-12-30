# Evidence Index: Project 2

| File | What it shows |
|---|---|
| [01-network-diagram-delta1.png](01-network-diagram-delta1.png) | Network diagram: WAN, LAN and DMZ around the pfSense firewall |
| [02-virtualbox-network-adapters.png](02-virtualbox-network-adapters.png) | Network adapters of the pfSense (Bridged / `Lan-net` / `DMZ`), UbuntuDMZ (`DMZ`) and WindowsLan (`Lan-net`) VMs. Composite of three VirtualBox details panels with VM labels added |
| [03-pfsense-dhcp-lan.png](03-pfsense-dhcp-lan.png) | DHCP server enabled on the LAN interface (192.168.1.0/24) |
| [04-pfsense-dhcp-dmz.png](04-pfsense-dhcp-dmz.png) | DHCP address pool for the DMZ subnet (192.168.2.0/24) |
| [05-windows-ipconfig-dhcp-lease.png](05-windows-ipconfig-dhcp-lease.png) | Windows client lease: gateway and DNS 192.168.1.1, domain `Delta1.lan` |
| [06-windows-ping-internet.png](06-windows-ping-internet.png) | LAN client pinging google.es: 4/4 replies |
| [07-windows-ping-pfsense-wan-address.png](07-windows-ping-pfsense-wan-address.png) | LAN client pinging 10.168.168.44: 4/4 replies |
| [08-windows-ping-dmz-host.png](08-windows-ping-dmz-host.png) | LAN client pinging the DMZ host 192.168.2.2: 4/4 replies, TTL=63 |
| [09-ubuntu-dmz-blocked-ping.png](09-ubuntu-dmz-blocked-ping.png) | DMZ host: name resolution fails, no replies from 192.168.1.1 |
| [10-pfsense-wan-rules.png](10-pfsense-wan-rules.png) | Firewall > Rules > WAN: ICMP ping and HTTPS to the firewall |
| [11-pfsense-lan-rules.png](11-pfsense-lan-rules.png) | Firewall > Rules > LAN: anti-lockout and default allow LAN to any |
| [12-pfsense-dmz-rules.png](12-pfsense-dmz-rules.png) | Firewall > Rules > DMZ: no rules, all incoming connections blocked |
| [14-pfsense-dashboard.png](14-pfsense-dashboard.png) | pfSense dashboard: version, services, interface addresses (device ID and IPv6 addresses redacted) |
| [15-pfsense-dmz-traffic-graph.png](15-pfsense-dmz-traffic-graph.png) | DMZ interface traffic graph: inbound spikes, outbound at zero |
| [16-pfsense-dmz-block-rule.png](16-pfsense-dmz-block-rule.png) | DMZ rule list: Block, IPv4 (any protocol), DMZ subnets to any; counter 0/180 B |
| [17-ubuntu-ping-8-8-8-8-no-reply.png](17-ubuntu-ping-8-8-8-8-no-reply.png) | DMZ host pinging 8.8.8.8: no reply (captured while the rule was TCP-only) |
| [18-ubuntu-tcp-443-timeout.png](18-ubuntu-tcp-443-timeout.png) | DMZ host TCP check to 8.8.8.8:443 times out (captured while the rule was TCP-only) |
| [19-ubuntu-ping-8-8-8-8-100-percent-loss.png](19-ubuntu-ping-8-8-8-8-100-percent-loss.png) | DMZ host ping to 8.8.8.8 after the rule change: 100% loss |
| [20-ubuntu-ping-lan-host-100-percent-loss.png](20-ubuntu-ping-lan-host-100-percent-loss.png) | DMZ host ping to the LAN host 192.168.1.2: 100% loss |
| [21-ubuntu-tcp-445-lan-host-timeout.png](21-ubuntu-tcp-445-lan-host-timeout.png) | DMZ host TCP check to 192.168.1.2:445 times out |

## To add

| File | What it should show |
|---|---|
| 22-pfsense-firewall-log.png | Blocked DMZ traffic in Status > System Logs > Firewall (needs logging enabled on the rule) |

## Redaction note

MAC addresses, the DHCPv6 DUID and the public IPv6 address were blacked out before upload. No configuration exports (`config.xml`) or passwords are included.

## Naming convention

`NN-short-description.png`, numbered in the order the steps appear in the README.
