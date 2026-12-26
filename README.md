# Linux Firewall, Web Filtering & Secure Email

A hands-on network security engineering project implementing and validating layered security controls in virtual lab environments. The project focuses on restricting unauthorized network access, enforcing web access policies, and protecting email communications through certificate-based security.

**Tools:** Linux (Ubuntu, Kali), iptables, Squid, Nmap, curl, OpenSSL, Thunderbird, UTM

## Security objectives

- Enforce a default-deny inbound firewall policy while preserving authorized connectivity.
- Limit excessive new web connections, filter suspicious TCP traffic and restrict SSH exposure.
- Apply proxy access policies to websites, HTTP methods and file downloads.
- Establish certificate trust and validate S/MIME digital signatures and encryption.

## Implementation and validation

| Control | Observed lab outcome | Documentation |
| --- | --- | --- |
| Linux firewall | Authorized ICMP passed; unauthorized ICMP was dropped. Rate-limit and TCP-flag rules recorded matching packets. SSH access succeeded after the correct knock sequence. | [Firewall case study](case-studies/01-linux-firewall.md) · [Rules](configuration/iptables-rules.md) |
| Squid web filtering | Permitted requests returned HTTP 200; restricted domains, paths, methods and file extensions returned HTTP 403. | [Web filtering case study](case-studies/02-squid-web-filtering.md) · [ACL configuration](configuration/squid-acls.conf) |
| S/MIME secure email | CA-signed certificates were verified, signed messages were validated, and encrypted messages were successfully decrypted. | [Secure email case study](case-studies/03-smime-email-security.md) · [Certificate workflow](configuration/smime-workflow.md) |

## Selected evidence

**Stateful web rate limiting:** firewall counters show 513 packets matching the HTTP new-connection accept rule and 939 packets matching the new-connection drop rule.

![iptables web rate-limiting counters](evidence/02-http-rate-limit-counters.png)

**Proxy access enforcement:** Squid returned 403 Forbidden for restricted POST and PUT requests.

![Squid denies POST and PUT](evidence/06-blocked-http-methods.png)

[View all original lab screenshots](evidence/README.md).

## Skills demonstrated

Network security engineering · Stateful packet filtering · Access control · Rate limiting · Traffic analysis · Proxy policy enforcement · PKI · Certificate validation · Secure communications · Security testing and documentation

## Project context and contributions

Completed as a collaborative Network Security and Forensics course project at Abu Dhabi University in November 2026. I implemented and tested the Linux firewall controls and collaborated on the S/MIME certificate and email security workflow. The Squid component was implemented by my teammate and is documented here as part of the integrated team project.

Testing was performed in authorized virtual lab environments. Screenshots are selected from the original project evidence; the configuration excerpts document the lab controls, not a production deployment.
