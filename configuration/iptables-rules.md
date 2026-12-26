# iptables configuration excerpts

These reference excerpts reproduce the documented lab policy in readable form. Each numbered block represents a separate control experiment, not a single combined firewall to install. The protected host used an inbound/forward default-deny baseline and a loopback allow rule. Review rules from a local VM console before modifying an existing firewall; changing the INPUT policy can interrupt remote access.

## 1. ICMP source filtering

```bash
iptables -A INPUT -p icmp --icmp-type echo-request -s 192.168.64.9 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -s 192.168.64.8 -j DROP
```

## 2. Stateful HTTP/HTTPS rate limiting

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -m hashlimit \
  --hashlimit-name http_limit --hashlimit-mode srcip \
  --hashlimit-upto 25/minute --hashlimit-burst 25 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -m hashlimit \
  --hashlimit-name https_limit --hashlimit-mode srcip \
  --hashlimit-upto 25/minute --hashlimit-burst 25 -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j DROP
```

## 3. TCP SYN rate limiting

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --syn -m hashlimit --hashlimit-name scan_limit \
  --hashlimit-mode srcip --hashlimit-above 10/second --hashlimit-burst 10 -j DROP
iptables -A INPUT -p tcp -m multiport --dports 22,80,443 -j ACCEPT
```

## 4. TCP flag filtering

```bash
iptables -A INPUT -p tcp --tcp-flags ALL NONE -j DROP
iptables -A INPUT -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
```

## 5. SSH port knocking

The following describes the lab rules captured by the final counter listing. The source address was recorded in a recent-list entry for the first knock. A second knock was required within 10 seconds; a new SSH SYN was accepted within 15 seconds from that source. Established/related traffic was accepted.

| Match | Action |
| --- | --- |
| TCP SYN, port 7317 | Set KNOCK1 for source and drop knock packet |
| TCP SYN, port 8429; KNOCK1 within 10 seconds | Set KNOCK2 for source and drop knock packet |
| TCP SYN, port 22; KNOCK2 within 15 seconds | Accept |
| Other unmatched inbound traffic | Default DROP |

## Verification

The counter listings were collected with `sudo iptables -L -v -n`. Ping, curl, Nmap, netcat and SSH were used to exercise authorized and denied traffic in the lab.

[Case study and screenshots](../case-studies/01-linux-firewall.md)
