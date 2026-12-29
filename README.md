<div align="center">

# 💻 Coding Projects

**Python security tools, planned one milestone at a time, to understand how recon and password attacks work by building them.**

<img src="https://img.shields.io/badge/Status-Planning-F2A900?style=for-the-badge" alt="Status: planning">
<img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Language: Python">
<img src="https://img.shields.io/badge/Focus-Security_Tooling-C8202F?style=for-the-badge" alt="Focus: security tooling">

</div>

---

> ### 📖 Start here: [**Security Tools Roadmap →**](security-tools/ROADMAP.md)
> Five tools in build order, with the libraries each one uses.
> This repo is at the planning stage: it holds build plans, and no code is committed yet.

## 🎯 What it does

I work in IT operations at an MSP and run a SOC on my home network, with RMM and GRC platforms planned. Projects here start from a real task in that work: something I did by hand, a gap in a tool, or a question I wanted answered from data.

- **Learn the mechanics first.** The port scanner comes before the Nmap automation, so I know what a scan does before I automate one.
- **Build in milestones.** Every tool has five milestones and a "Done when" test, written before the code.
- **Set the limits up front.** Every plan states what the tool may be used against.

The goal: become as fluent in Python as I am in English, and use it to build tools I'd actually run on the job.

## 🗺️ What I'm building, in order

| # | Project | What it will do | Why it matters | Status |
| --- | --- | --- | --- | --- |
| 1 | [port-scanner](security-tools/recon/port-scanner) | Find open TCP ports and read service banners | Shows what a scanner does under the hood | 🎯 First up |
| 2 | [subdomain-enumerator](security-tools/recon/subdomain-enumerator) | Find live subdomains from a wordlist | Attack surface mapping starts with known hostnames | 🔜 Planned |
| 3 | [hash-cracker](security-tools/forensics/hash-cracker) | Recover the input behind a hash from a wordlist | Shows how fast weak password hashing fails | 🔜 Planned |
| 4 | [osint-web-scraper](security-tools/recon/osint-web-scraper) | Collect links, emails and other details from public pages | Automates the page-by-page part of recon | 🔜 Planned |
| 5 | [nmap-automapper](security-tools/recon/nmap-automapper) | Run Nmap across a target list and build one report | Replaces reading raw output host by host | 🔜 Planned |

Two more themes are planned after Security Tools: **Scripting & Automation** (general IT and sysadmin scripts) and **Fundamentals** (exercises that build core Python skills).

## 🏗️ How each project works

Every project has its own folder and a README based on [one template](_templates/project-README.md):

| Stage | Sections |
| --- | --- |
| **Before the code** | Problem, Libraries, Build plan, Done when, Rules |
| **Once it runs** | Usage, How it works, What I learned |

Each tool will run in its own virtual environment with its dependencies pinned in its own `requirements.txt`.

## 🔒 Security notes

- **Authorized use only.** These tools are for systems I own or am authorized to test. Each project README has its own rules.
- **Secrets.** Keys will be read from environment variables, never hardcoded.
- **Sanitization.** Public IPs, domain names, credentials and API keys are removed from sample data, logs and screenshots before publishing. Redacted values appear as `<REDACTED>`.

## 🧰 Tech stack

Planned for the first five tools. The [library map](security-tools/ROADMAP.md#library-map) shows which tool uses what.

| Tool | Purpose |
| --- | --- |
| Python | Language for every project |
| `socket` | TCP connections and DNS resolution |
| `multiprocessing` | Parallel scanning and hash search |
| `hashlib` | Hashing |
| `requests`, `beautifulsoup4`, `scrapy` | Fetching, parsing and crawling web pages |
| `subprocess` and Nmap | Running Nmap from Python |

## 📁 Repository map

| Path | What's inside |
| --- | --- |
| [`security-tools/`](security-tools) | Security tool plans, grouped by domain |
| [`security-tools/ROADMAP.md`](security-tools/ROADMAP.md) | Build order and library map |
| [`_templates/`](_templates) | README template for new projects |

## 🔗 Related work

| Repo | Focus |
| --- | --- |
| [SOC-Homelab](https://github.com/caleb57912/SOC-Homelab) | Detect and respond: a SOC segment defending a real home network |
| [Threat-Triages](https://github.com/caleb57912/Threat-Triages) | Real EDR, email and sign-in alert triages, sanitized, with runbooks |
| [AWS-Migration-Design](https://github.com/caleb57912/AWS-Migration-Design) | Cloud security architecture: a HIPAA-aligned migration in Terraform |
| [AI-Tools](https://github.com/caleb57912/AI-Tools) | Free, offline Windows tools for password hygiene and medical scans |
| RMM-Homelab | Manage and automate: inventory, patching, scripting, remote access (not public yet) |
| GRC-Homelab | Govern: policies, CIS Controls v8 assessment, risk register, compliance reporting (not public yet) |

---

<div align="center">

**Caleb Santora** · Security+ · CySA+ · SecurityX · Associate of ISC2

[GitHub Profile](https://github.com/caleb57912)

</div>
