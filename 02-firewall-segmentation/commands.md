# Commands Used

Configuration was done through the pfSense web interface and the VirtualBox settings. The commands below were used to verify the result.

## Windows client (LAN)

```
ipconfig /all
```
Shows the DHCP lease, gateway, DNS server and domain suffix received from pfSense (evidence 05).

```
ping google.es
```
Confirms internet access through the firewall (evidence 06).

```
ping 10.168.168.44
```
Confirms the client can reach the firewall's WAN-side address (evidence 07).

```
ping 192.168.2.2
```
Confirms the LAN client can reach the DMZ host (evidence 08).

## Ubuntu host (DMZ)

```
ping google.es
ping 192.168.1.1
```
Both fail by design: the first with "Temporary failure in name resolution", the second with no replies (evidence 09).

```
ping 8.8.8.8
nc -zv -w 5 8.8.8.8 443
```
The ping gets no reply (default deny, ICMP). The TCP check reports `connect ... timed out`, confirming the DMZ TCP block (evidence 17 and 18). If `nc` is missing: `sudo apt install netcat-openbsd`.

```
ping -c 3 8.8.8.8
ping -c 3 192.168.1.2
nc -zv -w 5 192.168.1.2 445
```
Run after the DMZ rule was changed to any protocol. Each fails: 100% packet loss for the pings and a timeout for the TCP check (evidence 19 to 21).

## Suggested additional checks (not yet run)

```
# Windows (LAN)
tracert 8.8.8.8          # first hop should be 192.168.1.1
```
