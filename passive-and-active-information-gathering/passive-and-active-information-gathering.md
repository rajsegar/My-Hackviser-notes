[README.md](https://github.com/user-attachments/files/27451010/README.md)

# 🕵️ Passive & Active Information Gathering

> Comprehensive recon notes for ethical hacking and penetration testing — covering tools, techniques, workflows, and command references.

![Recon](https://img.shields.io/badge/Phase-Reconnaissance-blue?style=flat-square)
![License](https://img.shields.io/badge/License-Educational-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

---

## 📌 Table of Contents

- [Overview: Active vs Passive](#-overview-active-vs-passive)
- [Passive Recon Tools](#-passive-recon-tools)
- [WHOIS Queries](#-whois-queries)
- [Website Technology Fingerprinting](#-website-technology-fingerprinting)
- [Wayback Machine](#-wayback-machine)
- [Google Dorks](#-google-dorks)
- [Meta Files](#-meta-files)
- [DNS Enumeration](#-dns-enumeration)
- [Subdomain Enumeration](#-subdomain-enumeration)
- [Directory & File Scanning](#-directory--file-scanning)
- [Full Recon Workflow](#-full-recon-workflow)
- [Quick Reference Checklists](#-quick-reference-checklists)

---

## 🔁 Overview: Active vs Passive

| Property | 🟢 Passive | 🔴 Active |
|---|---|---|
| **Definition** | Collecting info **without** direct target interaction | Directly **querying/requesting** from the target |
| **Detectability** | Undetectable — leaves no traces | Target can log your IP and activity |
| **Risk** | Low | High |
| **Examples** | WHOIS, OSINT, Google Dorks, Shodan | Port scans, banner grabbing, version scans |
| **Requires Permission?** | Not typically | ✅ Always — written permission required |

> **Simple Rule:**  
> `Passive = No direct contact = No footprint 🕵️`  
> `Active = Direct contact = Leaves traces ⚠️`

---

## 🧰 Passive Recon Tools

### 🔍 OSINT & Domain Recon

| Tool | Purpose |
|---|---|
| [WHOIS](https://lookup.icann.org/en) | Domain registration details — owner, IP, dates |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Automated recon framework with modules for DNS, WHOIS, social media |
| [DNSDumpster](https://dnsdumpster.com/) | Full visual DNS map of an organisation |
| [SecurityTrails](https://securitytrails.com/) | Historical DNS data and IP tracking |

### 📧 Email & Subdomain Harvesting

| Tool | Purpose |
|---|---|
| [theHarvester](https://github.com/laramies/theHarvester) | Collects emails, subdomains, IPs from Google, LinkedIn, etc. |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Automates data collection from 100+ sources |

### 🌐 Search Engine & Web Tools

| Tool | Purpose |
|---|---|
| [Google Dorks (GHDB)](https://www.exploit-db.com/google-hacking-database) | Advanced queries to find exposed data |
| [Wayback Machine](https://web.archive.org/) | View cached/archived versions of websites |
| [Shodan](https://www.shodan.io/) | Search engine for internet-connected devices |

### 🗂️ Metadata & Visualisation

| Tool | Purpose |
|---|---|
| [Maltego](https://www.maltego.com/) | Graphical relationship mapping (people, domains, IPs) |
| [FOCA](https://github.com/ElevenPaths/FOCA) | Extracts hidden metadata from PDFs and Office files |
| [ExifTool](https://exiftool.org/) | Reads metadata embedded in images and files |
| [Metagoofil](https://github.com/opsdisk/metagoofil) | Finds and analyses file metadata via Google search |

### 📡 Network & Traffic

| Tool | Purpose |
|---|---|
| [Wireshark](https://www.wireshark.org/) | Captures and analyses network traffic passively |

> **Rule:** All passive tools = no direct target contact = no footprint left 🕵️

---

## 🌐 WHOIS Queries

`whois` is a query and response protocol used to look up domain registration details.

### Popular Web-Based WHOIS Tools

- [ICANN WHOIS](https://lookup.icann.org/en)
- [whois.com](https://www.whois.com/whois/)
- [DomainTools](https://whois.domaintools.com/)

### Interpreting WHOIS Results

| Field | What It Tells You |
|---|---|
| **Owner / Contact** | Who controls the website and how to reach them |
| **Registration Date** | When the domain was first created |
| **Expiration Date** | When the domain expires — expiring soon = potential takeover risk |
| **Nameservers** | Which DNS servers host the domain (reveals hosting provider) |

> 💡 **Pentest Tip:** WHOIS is your **first passive recon step** — no traces, pure intelligence gathering.

---

## 🖥️ Website Technology Fingerprinting

Knowing what tech a site runs helps you spot potential vulnerabilities.

### Tools

| Tool | Type | Use |
|---|---|---|
| [BuiltWith](https://builtwith.com/) | Online | Full tech stack breakdown from a URL |
| [Wappalyzer](https://www.wappalyzer.com/) | Browser Extension | Real-time tech info while browsing |
| `curl --head` | CLI | Fetch HTTP headers for server/CMS hints |

```bash
curl --head https://example.com
```

### Indicator 1 — HTTP Headers

The `Server:` field directly leaks the web server type. Other headers like `X-Powered-By` can reveal the backend language or framework.

### Indicator 2 — Cookies

Frameworks set recognisable cookie names. Check: **DevTools → Application → Cookies**

| Framework | Cookie Name |
|---|---|
| WordPress | `wp-settings` |
| Laravel | `laravel_session` |
| Django CMS | `django` |
| DotNetNuke | `DotNetNukeAnonymous` |
| CakePHP | `cakephp` |
| TYPO3 | `fe_typo_user` |
| Wix | `Domain=.wix.com` |
| Zope | `zope3` |

### Indicator 3 — HTML Source Code

Right-click → **View Page Source**, search for `generator` or `powered by`.

| Application | HTML Keyword |
|---|---|
| WordPress | `<meta name="generator" content="WordPress 3.9.2" />` |
| MediaWiki | `<meta name="generator" content="MediaWiki 1.21.9" />` |
| Joomla | `<meta name="generator" content="Joomla! - Open Source Content Management" />` |
| Drupal | `<meta name="Generator" content="Drupal 7 (http://drupal.org)" />` |
| phpBB | `<body id="phpbb"` |

> 💡 **Quick Tip:** Use `Ctrl+F` in page source and search for `generator`, `powered by`, `built with`, or `running`.

---

## ⏪ Wayback Machine

The [Internet Archive / Wayback Machine](https://web.archive.org/) is a digital time capsule of the internet since **1996**. It stores archived copies of web pages.

### Key Uses

| Use Case | Description |
|---|---|
| **Research** | Gather historical information about a target |
| **Security Analysis** | Examine past states of malicious or phishing websites |
| **Lost Content Recovery** | Retrieve content from sites that were updated or shut down |

---

## 🔎 Google Dorks

Google Dorks is the practice of using **specialised search queries** in Google to find sensitive information, public data, and security vulnerabilities.

### Core Operators

| Operator | Description | Example |
|---|---|---|
| `site:` | Search within a specific site | `site:example.com` |
| `filetype:` | Search for a specific file type | `filetype:pdf` |
| `inurl:` | Find pages with specific text in URL | `inurl:admin` |
| `intext:` | Search for text within web page content | `intext:"index of"` |
| `intitle:` | Search for text within page titles | `intitle:"login"` |

### Google Hacking Database (GHDB)

🔗 [https://www.exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)

A collection of search queries used by hackers and security researchers to find security vulnerabilities and sensitive information.

---

## 📄 Meta Files

Meta files are **publicly accessible files** that reveal the structure, policies, and people behind a website. Always check these early in recon.

### `robots.txt`

Tells bots which pages to crawl or avoid. Disallowed paths = potential hidden areas.

```bash
curl https://target.com/robots.txt
```

| Directive | Purpose |
|---|---|
| `User-agent: *` | Applies rule to all bots |
| `Disallow: /path` | Bots must not access this path |
| `Allow: /path` | Overrides a disallow for specific content |

> 💡 Look for entries like `Disallow: /admin`, `/backup`, `/internal` — devs accidentally expose sensitive paths here.

### `sitemap.xml`

Lists all pages and files of a site — a goldmine for hidden or deep endpoints.

```bash
curl https://target.com/sitemap.xml
```

- Reveals full URL structure of the application
- May expose admin paths, API endpoints, or forgotten pages
- Large sites often have nested sitemaps (e.g., `/sitemap_index.xml`)

> 💡 Feed sitemap URLs into **Burp Suite** or **ffuf** to automate endpoint discovery.

### Meta Tags (HTML `<head>`)

| Tag | What It Tells You |
|---|---|
| `<meta name="robots" content="NOINDEX">` | Page is hidden from search engines — possibly sensitive |
| `<meta name="robots" content="NOFOLLOW">` | Links on page aren't followed |
| `og:title`, `og:description` | Social preview data |
| `twitter:card`, `twitter:creator` | Twitter-specific metadata |

> 💡 `NOINDEX` pages are often login portals, staging environments, or internal tools.

### `security.txt`

Defines the site's security disclosure policy.

```bash
curl https://target.com/.well-known/security.txt
```

| Field | What It Tells You |
|---|---|
| `Contact:` | Where to report vulnerabilities |
| `Policy:` | Bug bounty scope and rules |
| `Hiring:` | Careers page (useful for OSINT) |
| `Acknowledgments:` | Past researchers who found bugs |

> 💡 The `Policy:` link often leads to a HackerOne/Bugcrowd page showing full scope, out-of-scope assets, and rewards.

### `humans.txt`

Credits the people who built the site — useful for **OSINT** and social engineering.

```bash
curl https://target.com/humans.txt
```

- May list team roles, tech used, and departments
- Useful for identifying targets for phishing or social engineering
- Can reveal tech stack and tools used by the dev team

---

## 🌍 DNS Enumeration

DNS translates domain names to IPs. Querying DNS records reveals infrastructure, mail servers, subdomains, and misconfigurations.

### DNS Record Types

| Record | Full Name | What It Reveals |
|---|---|---|
| `A` | Address | IPv4 address of domain |
| `AAAA` | Quad-A | IPv6 address of domain |
| `CNAME` | Canonical Name | Domain alias → points to another domain |
| `MX` | Mail Exchange | Email server for the domain |
| `NS` | Name Server | Which DNS servers host the domain |
| `PTR` | Pointer | Reverse lookup — IP → domain name |
| `SOA` | Start of Authority | Primary DNS server info for the zone |
| `SRV` | Service | Port + IP for specific services |
| `TXT` | Text | SPF, DKIM, domain verification strings |

### Tools

#### `host` — Simple & Fast

```bash
host target.com              # A + AAAA + MX records
host -t mx target.com        # Only MX records
host -t ns target.com        # Only NS records
```

#### `dig` — Advanced & Detailed

```bash
# Basic query
dig target.com

# Specific record types
dig A target.com             # IPv4 address
dig AAAA target.com          # IPv6 address
dig MX target.com            # Mail servers
dig NS target.com            # Name servers
dig SOA target.com           # Zone authority info
dig TXT target.com           # SPF, DKIM, verification
dig CNAME sub.target.com     # Alias records

# Reverse DNS lookup (PTR)
dig -x 172.217.17.110        # IP → domain name
```

#### `nslookup` — Quick Interactive

```bash
nslookup target.com              # Default A record lookup
nslookup -type=mx target.com     # MX records
nslookup -type=ns target.com     # NS records
nslookup -type=txt target.com    # TXT records
```

#### DNSDumpster (Online)

🔗 [dnsdumpster.com](https://dnsdumpster.com/) — Visual DNS maps, subdomains, MX/NS/TXT records in one shot.

### Pentest Value by Record

| Record | Why It Matters |
|---|---|
| `A / AAAA` | Find real IP — may bypass WAF/CDN |
| `MX` | Identify mail provider — phishing/spoofing recon |
| `NS` | Find DNS provider — check for zone transfer vulnerability |
| `TXT` | Reveals 3rd party services; weak SPF = email spoofing possible |
| `CNAME` | Subdomain pointing to unclaimed service = subdomain takeover |
| `PTR` | Reverse lookup reveals internal hostnames |
| `SOA` | Primary nameserver — target for zone transfer attempts |

### Zone Transfer Test

```bash
dig AXFR target.com @ns1.target.com
```

> ⚠️ If successful, dumps **all DNS records** — a critical misconfiguration.

### Quick DNS Recon Workflow

```
1. dig A target.com         → Get main IP
2. dig NS target.com        → Find nameservers
3. dig MX target.com        → Find mail servers
4. dig TXT target.com       → Check SPF/DKIM + 3rd party services
5. dig CNAME sub.target.com → Check for subdomain takeover
6. dig -x <IP>              → Reverse lookup for more hostnames
7. DNSDumpster              → Visual map of full DNS infrastructure
```

---

## 🔀 Subdomain Enumeration

### theHarvester — CLI OSINT

Collects emails, subdomains, IPs, and employee names from public sources.

```bash
# Cast wide net
theharvester -d target.com -b all

# Specific sources
theharvester -d target.com -b google
theharvester -d target.com -b bing
theharvester -d target.com -b linkedin
```

| Flag | Meaning |
|---|---|
| `-d` | Target domain |
| `-b` | Data source (`all`, `google`, `bing`, `linkedin`, etc.) |
| `-l` | Limit number of results |
| `-f` | Save output to file (HTML/XML) |

### Gobuster — DNS Mode vs VHOST Mode

| | DNS Mode | VHOST Mode |
|---|---|---|
| **Finds** | Active subdomains via DNS resolution | Virtual hosts on the same IP/server |
| **Method** | Resolves `wordlist.target.com` via DNS | Fuzzes the HTTP `Host:` header |
| **Best For** | General subdomain discovery | Finding hidden apps on shared servers |

#### DNS Mode

```bash
gobuster dns -d target.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  -t 50
```

| Flag | Purpose |
|---|---|
| `-d` | Target domain |
| `-w` | Wordlist path |
| `-t` | Threads (increase for speed) |
| `-r` | Use custom DNS resolver |
| `--wildcard` | Force scan if wildcard DNS detected |

> 💡 Found `dev.`, `staging.`, `admin.`, `api.` subdomains = high-value targets.

#### VHOST Mode

```bash
gobuster vhost -u https://target.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  --exclude-length 1542 \
  -t 50
```

| Flag | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist path |
| `--exclude-length` | Filter false positives by response size |
| `--append-domain` | Append target domain to each wordlist entry |

### Recommended Wordlists (SecLists)

```bash
# Fast scan
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Thorough scan
/usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt

# Bug bounty focused
/usr/share/seclists/Discovery/DNS/dns-Jhaddix.txt
```

Install: `sudo apt install seclists`

### Online Tools

| Tool | Use |
|---|---|
| [Netcraft](https://sitereport.netcraft.com/) | Tech stack, hosting info, SSL, uptime history |
| [viewdns.info](https://viewdns.info/) | Reverse IP, WHOIS, DNS deep dive |
| [MXToolbox](https://mxtoolbox.com/SuperTool.aspx) | MX, SPF, DKIM, DMARC validation |

> 🐛 **Bug Bounty Tip:** Subdomains pointing to unclaimed services (e.g., CNAME to a deleted S3 bucket) = **Subdomain Takeover** — a common high-severity finding.

---

## 📂 Directory & File Scanning

Directory and file scanning uncovers hidden admin panels, backup files, config files, and sensitive directories.

### Basic Syntax

```bash
gobuster dir -u http://target.com -w /path/to/wordlist.txt
```

### Key Flags

| Flag | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist path |
| `-x` | File extensions to scan (e.g., `php,html,txt`) |
| `-t` | Threads — increase for speed |
| `-v` | Verbose output |
| `-o` | Save output to a file |
| `-s` | Filter by status codes |
| `--exclude-length` | Remove false positives by response size |
| `-k` | Skip SSL certificate verification |
| `-c` | Add cookies (authenticated scanning) |

### Directory Scanning

```bash
gobuster dir -u http://target.com \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -t 50
```

**High-value directories:**

```
/admin     → Admin panel
/backup    → Backup files
/config    → Config files
/uploads   → Uploaded files
/api       → API endpoints
/dev       → Development files
/test      → Testing environment
/old       → Old/forgotten versions
/.git      → Exposed Git repo (critical find)
```

### File / Extension Scanning

```bash
# Scan for multiple extensions
gobuster dir -u http://target.com \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,txt,bak,zip -t 50 -o results.txt
```

**High-value extensions:**

| Extension | Why It Matters |
|---|---|
| `.php` | Backend logic, may reveal endpoints |
| `.bak` / `.old` | Backup files — often contain source code |
| `.zip` / `.tar.gz` | Compressed backups with sensitive data |
| `.txt` | Config notes, credentials |
| `.sql` | Database dumps |
| `.env` | Environment files with API keys/passwords |
| `.log` | Log files with user activity |
| `.xml` / `.json` | Config or API data files |

### HTTP Status Codes

| Code | Meaning | Action |
|---|---|---|
| `200` | Found and accessible | ✅ Investigate immediately |
| `301 / 302` | Redirect | Follow the redirect |
| `403` | Forbidden (exists but blocked) | Try bypass techniques |
| `401` | Requires authentication | Try default credentials |
| `404` | Not found | Skip |
| `500` | Server error | May reveal info in response |

> 💡 **403 responses are not dead ends** — the directory exists but is restricted. Try techniques like `..%2F`, changing request method to `POST`, or adding `X-Original-URL: /admin` header.

---

## 🗺️ Full Recon Workflow

### Phase 1 — Technology Identification

```bash
curl -v http://target.com
curl --head http://target.com
```

Look for:
- `Server:` → Web server type + version
- `X-Anything:` → Custom headers
- `Set-Cookie:` → Cookie name reveals framework

### Phase 2 — Meta Files

```bash
curl http://target.com/robots.txt
curl http://target.com/sitemap.xml
curl http://target.com/.well-known/security.txt
curl http://target.com/humans.txt
```

### Phase 3 — DNS Enumeration

```bash
dig A target.com
dig MX target.com
dig NS target.com
dig TXT target.com
dig -x <IP>
```

### Phase 4 — Subdomain Enumeration

```bash
# Passive
theharvester -d target.com -b all

# Active DNS brute-force
gobuster dns -d target.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  -t 50

# Virtual host scanning
gobuster vhost -u https://target.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  --exclude-length 1542 -t 50
```

### Phase 5 — Directory & File Scanning

```bash
# Directory scan
gobuster dir -u http://target.com \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -t 50

# File scan with extensions
gobuster dir -u http://target.com \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,txt,bak,zip,env -t 50

# Filter only successful results
gobuster dir -u http://target.com \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -t 50 | grep -iE "200|301"
```

---

## ✅ Quick Reference Checklists

### Full Recon Checklist

- [ ] `curl --head` → Headers, cookies, server info
- [ ] `/robots.txt` → Hidden paths
- [ ] `/sitemap.xml` → Full URL structure
- [ ] `/.well-known/security.txt` → Bug bounty scope
- [ ] `dig` / `nslookup` → DNS records
- [ ] `theHarvester` → Emails, subdomains (passive)
- [ ] `gobuster dns` → Subdomains (active brute-force)
- [ ] `gobuster vhost` → Virtual hosts
- [ ] `gobuster dir` → Directories + files
- [ ] Burp Suite → Manual inspection of findings

### High-Value Targets — Always Check

```
/admin          → Admin panel
/backup         → Backup files
/config         → Config files
/.env           → Credentials / API keys
/.git           → Source code exposure
/api            → API endpoints
/dev /test /old → Forgotten environments
/promo          → Sensitive business data
/private        → Restricted content
```

### Tool Selection Guide

| Goal | Best Tool |
|---|---|
| Find subdomains + emails fast | `theHarvester` |
| Identify tech stack + hosting | Netcraft |
| Reverse IP / find co-hosted domains | viewdns.info |
| Check email security (SPF/DKIM) | MXToolbox |
| Visual DNS map | DNSDumpster |
| Directory & file brute-force | Gobuster |
| Historical site data | Wayback Machine |
| Internet-exposed devices | Shodan |

---

## 🔗 Online Tools — Quick Links

| Tool | Link |
|---|---|
| DNSDumpster | [dnsdumpster.com](https://dnsdumpster.com/) |
| Netcraft Site Report | [sitereport.netcraft.com](https://sitereport.netcraft.com/) |
| ViewDNS.info | [viewdns.info](https://viewdns.info/) |
| MXToolbox | [mxtoolbox.com](https://mxtoolbox.com/SuperTool.aspx) |
| BuiltWith | [builtwith.com](https://builtwith.com/) |
| Wappalyzer | [wappalyzer.com](https://www.wappalyzer.com/) |
| ICANN WHOIS | [lookup.icann.org](https://lookup.icann.org/en) |
| Wayback Machine | [web.archive.org](https://web.archive.org/) |
| Google Hacking DB | [exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database) |
| Shodan | [shodan.io](https://www.shodan.io/) |
| HaveIBeenPwned | [haveibeenpwned.com](https://haveibeenpwned.com/) |

---

## ⚖️ Legal & Ethical Reminder

> 🚨 **Always obtain written permission before conducting any active reconnaissance.**  
> Unauthorised scanning is illegal under the Computer Misuse Act (UK) and similar laws worldwide.  
> These notes are intended for **ethical hacking, CTFs, and authorised penetration testing only.**

---

*Part of a personal cybersecurity learning journey — documenting tools, techniques, and workflows.*
