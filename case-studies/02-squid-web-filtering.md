# Squid Web Access Policy Enforcement

## Objective

Apply centralized web access controls to restrict unauthorized destinations, sensitive URL paths, selected HTTP methods and potentially risky downloads, while retaining permitted browsing.

## Environment

- Ubuntu Squid proxy: 192.168.50.1, TCP 3128.
- Lab client: 192.168.50.2.
- Local test HTTP server: 192.168.50.1, TCP 8000.
- Squid access logs used to validate policy decisions.

## Policy implementation

The proxy evaluated deny rules before the permitted-client rules, and denied other clients by default.

| Test | Expected | Observed |
| --- | --- | --- |
| Permitted example website | Allow | HTTP 200; TCP_MISS/200 |
| Facebook, Instagram, TikTok | Deny | HTTP 403; TCP_DENIED/403 |
| /admin, /private, /restricted paths | Deny | HTTP 403; TCP_DENIED/403 |
| GET to local test website | Allow | HTTP 200; TCP_MISS/200 |
| POST and PUT to local test website | Deny | HTTP 403; TCP_DENIED/403 |
| Harmless .txt and .pdf test files | Allow | HTTP 200; TCP_MISS/200 |
| Harmless .exe, .bat and .sh test files | Deny | HTTP 403; TCP_DENIED/403 |

The configuration was checked using Squid's configuration parser and the service was restarted. Request results were cross-checked with the proxy access log.

## Evidence

### HTTP method restrictions
![POST and PUT denied by Squid](../evidence/06-blocked-http-methods.png)

### Allowed downloads
![Text and PDF files permitted](../evidence/07-permitted-downloads.png)

### Blocked downloads
![Executable and batch extension denied](../evidence/08-blocked-downloads.png)

![Shell extension denied](../evidence/09-blocked-shell-file.png)

## Security application

The exercise demonstrates centralized egress policy enforcement, deny-by-default design, and validation of web-security controls using HTTP responses and access logs. URL-path, method and filename checks apply to traffic the proxy can inspect, such as the HTTP test traffic; HTTPS tunneling does not expose those encrypted fields. Extension filtering is a policy control rather than content-based malware detection.

The Squid component was developed by my teammate as part of the collaborative project.

[ACL configuration](../configuration/squid-acls.conf) · [Project overview](../README.md)
