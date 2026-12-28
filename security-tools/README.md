# Security Tools

Python tools for security work, each starting from a task I'd otherwise do by hand in the SOC, RMM or GRC labs, or on the job.

[← Coding Projects](../README.md) · [Roadmap](ROADMAP.md)

**Status:** Planning. Five tools have build plans; no code is committed yet.

## Projects, in build order

| # | Project | Domain | What it will do | Status |
| --- | --- | --- | --- | --- |
| 1 | [port-scanner](recon/port-scanner) | recon | Find open TCP ports using Python's `socket` module | 🎯 First up |
| 2 | [subdomain-enumerator](recon/subdomain-enumerator) | recon | Find live subdomains from a wordlist | 🔜 Planned |
| 3 | [hash-cracker](forensics/hash-cracker) | forensics | Recover the input behind a hash from a wordlist | 🔜 Planned |
| 4 | [osint-web-scraper](recon/osint-web-scraper) | recon | Collect OSINT from public pages | 🔜 Planned |
| 5 | [nmap-automapper](recon/nmap-automapper) | recon | Run Nmap across a target list and report results | 🔜 Planned |

## Domains

| Folder | Focus | Examples of what belongs here |
| --- | --- | --- |
| [`recon/`](recon) | Discovery and enumeration | Port scanners, subdomain enumeration, Nmap automation, OSINT gathering |
| [`forensics/`](forensics) | Triage and evidence handling | File hashing, hash cracking, metadata extraction, timeline building |
| [`log-analysis/`](log-analysis) | Parsing and finding signal in logs | Auth log parsers, Sysmon event summaries, Pi-hole query analysis |
| [`automation/`](automation) | Removing repeated manual work | API clients for Splunk, TheHive or Wazuh, report generators |
| [`threat-intel/`](threat-intel) | Working with IoCs and reputation data | IoC extractors, VirusTotal and AbuseIPDB lookups, MISP queries |

## Rules

- Run only against systems I own or am authorized to test.
- API keys come from environment variables, never from the code.
- Sample data in the repo is sanitized; redacted values appear as `<REDACTED>`.
