# Configure IPv6 Addressing

Cisco Packet Tracer lab implementing static IPv6 Global Unicast (`2001:db8:1::/64`) and Link-Local (`fe80::1`) addressing across two LANs and an ISP WAN link.

## Tasks Completed
* **Router (`R1`):** Enabled IPv6 forwarding (`ipv6 unicast-routing`), configured GUA and static LLA (`fe80::1`) on `G0/0`, `G0/1`, and `S0/0/0`, and saved config to NVRAM.
* **Servers & Clients:** Assigned static `/64` IPv6 addresses and `fe80::1` default gateway on `Accounting`, `CAD`, `Sales`, `Billing`, `Engineering`, and `Design`.
* **Verification:** Confirmed `[up/up]` interfaces via `show ipv6 interface brief`, tested HTTP access to both web servers, and verified end-to-end ICMPv6 reachability to ISP (`2001:db8:1:a001::1`).

## Files
* `Configure-IPv6-Addressing.pka` — Completed Packet Tracer activity
* `R1-config.txt` — `show running-config` and `show ipv6 interface brief` outputs
