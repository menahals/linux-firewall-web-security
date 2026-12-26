# Lab evidence

Original screenshots selected from the coursework report. The firewall screenshots show the public GitHub handle used as a lab username and private-range virtual lab addresses. The Squid client screenshots use a generic analyst account. No personal email messages, participant certificate identities, private keys, passwords, student IDs or teammate account names are included.

| Evidence | What it shows |
| --- | --- |
| [ICMP counters](01-icmp-policy-counters.png) | Three accepted administrator packets and three dropped test-client packets |
| [HTTP rate-limit counters](02-http-rate-limit-counters.png) | HTTP new-connection accept and excess-connection drop matches |
| [SYN rate-limit counters](03-syn-rate-limit-counters.png) | Per-source-IP rate-limit drop counter |
| [TCP flag counters](04-tcp-flag-filter-counters.png) | Explicit NULL and Xmas packet drop counters |
| [SSH knocking counters](05-ssh-port-knocking-counters.png) | Two recorded knock rules and the allowed SSH packet |
| [HTTP method restrictions](06-blocked-http-methods.png) | Squid 403 responses to POST and PUT |
| [Permitted downloads](07-permitted-downloads.png) | HTTP 200 for text and PDF test files |
| [Blocked downloads](08-blocked-downloads.png) | HTTP 403 for executable and batch test extensions |
| [Blocked shell file](09-blocked-shell-file.png) | HTTP 403 for shell test extension |
| [CA trust](10-smime-ca-trust.png) | Thunderbird trusts the lab CA to identify mail users |

[Return to project overview](../README.md)
