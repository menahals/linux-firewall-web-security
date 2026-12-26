# Linux Firewall Enforcement

## Objective

Reduce network exposure through stateful packet filtering and verify that authorized services remain reachable while prohibited or excessive traffic is dropped.

## Environment

Three UTM virtual machines on a shared lab network:

| Role | System | Lab IPv4 address |
| --- | --- | --- |
| Protected server | Ubuntu | 192.168.64.7 |
| Authorized administrator | Ubuntu | 192.168.64.9 |
| Test client | Kali Linux | 192.168.64.8 |

The firewall used default DROP policies for INPUT and FORWARD, an ACCEPT policy for OUTPUT, and a loopback exception. Established/related traffic was allowed where required. Each control was configured and tested separately.

## Controls and results

| Control | Implementation | Observed result |
| --- | --- | --- |
| Source-based ICMP filtering | Allow administrator echo requests and explicitly drop test-client echo requests. | Administrator received 3/3 replies; test client received 0/3 replies. Counters recorded three accepts and three drops. |
| HTTP/HTTPS new-connection rate limiting | Per-source-IP hash limit of 25/minute, with a burst of 25, applied independently to TCP ports 80 and 443; excess new connections dropped. | Normal HTTP and HTTPS requests returned 200 OK. Repeated HTTP testing produced successes and connection failures; the final counters showed 513 packets accepted on the HTTP new-connection rule and 939 dropped by the excess new-connection rule. |
| TCP SYN rate limiting | Drop SYN packets above 10/second per source IP, burst 10; permit designated service ports 22, 80 and 443. | Normal administrator scan reported all three services open. A high-rate lab scan reported 998 of 1,000 ports filtered; the SYN rate-limit rule recorded 1,969 dropped packets. Default-deny filtering also contributed to the scan result. |
| Unusual TCP flag filtering | Drop NULL packets (no flags) and Xmas packets (FIN, PSH, URG). | Each explicit drop rule recorded 2,000 packets; a normal TCP connection to port 80 succeeded. Scan results were reported as open or filtered by Nmap, not confirmed open. |
| SSH port knocking | Track the first knock by source, require the second within 10 seconds and allow a new SSH connection within 15 seconds of the second knock. | Authorized sequence enabled an SSH login; direct SSH without knocking timed out. Counters recorded both knocks and the allowed SSH packet. |

## Evidence

### ICMP policy
![Source-based ICMP filtering counters](../evidence/01-icmp-policy-counters.png)

### HTTP/HTTPS rate limiting
![Web connection rate limit counters](../evidence/02-http-rate-limit-counters.png)

### TCP SYN rate limiting
![SYN rate limit counters](../evidence/03-syn-rate-limit-counters.png)

### TCP flag filtering
![NULL and Xmas drop counters](../evidence/04-tcp-flag-filter-counters.png)

### SSH exposure control
![Port knocking counters](../evidence/05-ssh-port-knocking-counters.png)

The screenshot counters are packet counts, not counts of unique users, connections or attacks. A curl result of 000 indicates that no HTTP response code was obtained; it is not an HTTP status code.

## Security application

These controls demonstrate baseline host hardening, reduction of exposed services, traffic control, firewall troubleshooting and evidence-based verification of access decisions. Port knocking was used as an additional access gate in the lab; SSH authentication remains necessary.

[Configuration excerpts](../configuration/iptables-rules.md) · [Project overview](../README.md)
