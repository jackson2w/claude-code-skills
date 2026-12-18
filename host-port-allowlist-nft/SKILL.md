---
name: host-port-allowlist-nft
description: This skill should be used when restricting which sources may reach a listening port on a Linux host or LXC with nftables (a DNS server's :53, Grafana :3000, Prometheus :9090, an exporter, a hard-coded API port), especially on a host that also runs Docker or Tailscale. Covers discovering every real consumer before cutting any off (code search, the service's own client log, and a watch-only nft dynamic set that records sources without dropping), the separate table + oneshot unit pattern that avoids nftables.service flushing Docker's and Tailscale's rules, Docker-bridge clients a copied allowlist misses, and a positive/negative/control verification using a throwaway network namespace. Trigger phrases include "restrict port to", "source allowlist", "port guard", "only allow from ansible-ctrl", "listens on 0.0.0.0", "bind to all interfaces", "LAN exposure", "copy the pihole allowlist", "nft add @set", "who connects to this port", "drop non-loopback", "nftables.service flush ruleset docker", "netns negative test".
---

# Host port allowlists with nftables, without cutting off a real client

Built from homelab audit items L27 (iMac nebula-sync :8080, 2026-11-17), L20 (iMac DNS 2 :53,
2026-12-17) and L9 (Grafana :3000 / Prometheus :9090, 2026-12-17/18). The rule itself is the easy part.
The work is proving who uses the port.

## 1. Find every consumer, three ways (each misses things the others catch)

1. **Code**: grep every repo for the host's IP, its name with the port, and the port alone
   (`192\.168\.50\.211|grafana:3000|:9090`). Note where each script RUNS (the real ExecStart / the
   playbook's `hosts:`), not where it lives: that is the source address that must stay allowed.
2. **The service's own client log**, when it keeps one. Pi-hole: distinct `client` in
   `pihole-FTL.db` `queries` for 7 days. That found Uptime Kuma (172.18.0.2) and an HP printer on a
   self-assigned 169.254 address, neither visible in code. Run SQL via a file copied into the
   container (`docker cp` + `sqlite3 < file`): inline quoting through ssh + docker exec breaks.
3. **Live, watch-only**: a short tcpdump misses daily/weekly jobs, so record sources in a dynamic
   set for a day, accepting everything:
   ```
   table inet l9_watch {
     set seen4 { type ipv4_addr . inet_service; flags dynamic, timeout; timeout 7d; }
     chain input {
       type filter hook input priority filter - 5; policy accept;
       iifname "lo" accept
       ip saddr 192.168.50.71 accept            # already-known consumer
       tcp dport { 3000, 9090 } ct state new meta nfproto ipv4 add @seen4 { ip saddr . tcp dport } counter
     }
   }
   ```
   Read it with `nft list set inet l9_watch seen4`. Test that it records (curl from a known host),
   and write that test source down so it isn't mistaken for a consumer later.

Classify each source before enforcing. Don't allow a misconfigured client like the 169.254 printer
just because it shows up. Check whether the peer host already drops it.

## 2. Docker and Tailscale change what "the source" is

- A container on a **bridge** network reaching the host's own LAN IP arrives on `br-*` / `docker0`
  with a 172.x source. A straight copy of another host's allowlist (LAN subnets + tailnet) drops it.
  Allow `iifname "br-*"` / `"docker0"` for that port only.
- A `network_mode: host` container is subject to the input hook like a native daemon, so the rule
  applies to it. A *published* port goes through DNAT and FORWARD instead, so an input rule won't
  see it.
- Tailscale Serve and Funnel proxy to `localhost`, and a host connecting to its own LAN or tailnet IP
  arrives on `lo`. So `iifname "lo" accept` keeps Serve, Funnel and self-scrapes working.

## 3. Its own table and its own unit, never nftables.service

`nftables.service` loads `/etc/nftables.conf`, which starts with `flush ruleset` and wipes Docker's
and Tailscale's live rules. Use a dedicated file and a oneshot unit:
```
table inet <name>
delete table inet <name>          # idempotent reload
table inet <name> { chain input { type filter hook input priority filter; policy accept; ... } }
```
Unit: `Type=oneshot`, `RemainAfterExit=yes`, `ExecStart=/usr/sbin/nft -f <file>`,
`ExecStop=/usr/sbin/nft delete table inet <name>`, `After=network-pre.target`. In Ansible:
`validate: 'nft -c -f %s'` on the copy, restart the unit when the file or unit changes
(homelab-ansible `imac-unbound.yml` is the reference). Keep `policy accept` and end with a counted
drop for just the guarded ports: `meta l4proto { tcp, udp } th dport 53 counter drop`.
For :53, render the same shared vars as the primary (`pihole_dns_lan_subnets_v4`, tailnet v4/v6) so
both resolvers stay in step.

## 4. Verify both directions, with a control

- **Positive**: from each consumer class (LAN host, tailnet IP, the container's netns via
  `nsenter -t <pid> -n dig ...`, other VLANs via the service's own log after the change).
- **Negative, without another machine**: a throwaway netns on the host itself with a non-allowlisted
  subnet:
  ```
  ip netns add t; ip link add a type veth peer name b; ip link set b netns t
  ip addr add 10.99.7.1/30 dev a; ip link set a up
  ip netns exec t ip addr add 10.99.7.2/30 dev b; ip netns exec t ip link set b up
  ip netns exec t ping -c1 -W2 10.99.7.1          # control: path works
  ip netns exec t dig +time=2 +tries=1 @10.99.7.1 example.com   # must time out
  ip netns del t; ip link del a
  ```
  Read the drop counter before and after (should step by your test only). Then re-read it after an
  hour: any growth beyond your test means a real client was cut off.
- Note the time the unit actually loaded (`systemctl show -p ActiveEnterTimestamp`) and check clients
  after it, not after the time you think you applied it.
