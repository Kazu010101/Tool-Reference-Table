# SOC Analyst Tools Reference

All tools referenced across the Phishing Analysis, Digital Forensics, and Threat Intelligence modules. Organized by category with download links, OS compatibility, cost, and best use cases.

> Interactive HTML version: [View Tools Reference](./df_ph_tools_reference.html)

---

## Legend

| Cost | Meaning |
|---|---|
| Free | Fully free, no account required |
| Freemium | Free tier available, paid for additional features |
| Paid | Commercial or enterprise license required |
| Built-in | Included with the operating system, no install needed |

**OS abbreviations:** Win = Windows, Lin = Linux, Mac = macOS, Web = browser-based

---

## Table of Contents

- [Phishing Analysis Module](#phishing-analysis-module)
  - [Email and Header Analysis](#email-and-header-analysis)
  - [URL Analysis](#url-analysis)
  - [File and Malware Analysis](#file-and-malware-analysis)
  - [Reputation and Threat Feeds](#reputation-and-threat-feeds)
  - [Domain and IP Intelligence](#domain-and-ip-intelligence)
  - [Phishing Simulation](#phishing-simulation)
- [Digital Forensics Module](#digital-forensics-module)
  - [Disk Imaging and Acquisition](#disk-imaging-and-acquisition)
  - [Memory Forensics](#memory-forensics)
  - [Windows Artifact Analysis](#windows-artifact-analysis)
  - [Disk Image Analysis](#disk-image-analysis)
  - [File Carving and Recovery](#file-carving-and-recovery)
  - [Metadata and Steganography](#metadata-and-steganography)
- [Threat Intelligence Module](#threat-intelligence-module)
  - [Threat Intelligence Platforms](#threat-intelligence-platforms)
  - [Network Reconnaissance and Scanning](#network-reconnaissance-and-scanning)
  - [Built-in Network Diagnostics](#built-in-network-diagnostics)
  - [Active Directory](#active-directory)
  - [Patch Management](#patch-management)
  - [SIEM](#siem)
  - [Vulnerability Scanning](#vulnerability-scanning)
  - [Virtualisation](#virtualisation)
  - [Productivity](#productivity)
- [Shared Utilities](#shared-utilities)
- [Tool Summary by Module](#tool-summary-by-module)
- [Quick Command Reference](#quick-command-reference)

---

## Phishing Analysis Module

### Email and Header Analysis

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Mozilla Thunderbird | Mozilla Foundation (USA) | [thunderbird.net](https://www.thunderbird.net) | Win / Mac / Lin | Free | Opening and inspecting `.eml` files safely in a desktop email client. Renders HTML email, shows headers and attachments. Safer than double-clicking a suspicious file directly on the host OS. |
| Sublime Text | Sublime HQ (Australia) | [sublimetext.com](https://www.sublimetext.com) | Win / Mac / Lin | Freemium | Reading raw `.eml` source to manually extract header fields, HTML anchor tag URLs (`<a href=`), and embedded content. Use `CTRL+F` to search for fields like `From`, `Reply-To`, `X-Sender-IP`, `filename=`. |
| MXToolbox | MxToolbox Inc (USA) | [mxtoolbox.com](https://mxtoolbox.com) | Web | Freemium | Paste full email headers to check SPF, DKIM, and DMARC results simultaneously. Performs reverse DNS (PTR) lookups on sending server IPs and visualizes the hop-by-hop Received header path. Key tool for confirming or ruling out spoofing. |
| PhishTool | PhishTool Ltd (UK) | [phishtool.com](https://www.phishtool.com) | Web | Freemium | Upload a `.eml` file for automated extraction: parses headers, pulls all URLs, extracts attachment hashes, runs VirusTotal lookups, generates WHOIS reports, captures URL screenshots, and displays results in a single dashboard. Fastest all-in-one option for phishing triage. |

---

### URL Analysis

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| WannaBrowser | wannabrowser.net (Independent) | [wannabrowser.net](https://www.wannabrowser.net) | Web | Free | Safely expand shortened URLs and follow redirect chains without clicking them. Simulates a browser GET request and reveals the final destination URL. Tip: append `+` to any Bitly URL (e.g. `bit.ly/xxxxx+`) to see its stats page without visiting it. |
| URL2PNG | URL2PNG (USA) | [url2png.com](https://www.url2png.com) | Web | Freemium | Generate a screenshot of any URL without visiting it. Paste the expanded destination URL to visually identify fake login pages, spoofed brand sites, or malware download pages. Faster and simpler than URLScan for quick visual checks. |
| URLScan.io | urlscan.io (Germany) | [urlscan.io](https://urlscan.io) | Web | Freemium | Submit a URL for deep analysis: renders a screenshot, extracts all linked domains and IPs, identifies web technologies, checks reputation across blocklists, and produces a shareable report. Also shows historical scans of the same domain. More detailed than URL2PNG. |

---

### File and Malware Analysis

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| VirusTotal | Google / Alphabet (USA) | [virustotal.com](https://www.virustotal.com) | Web | Freemium | Submit a file, hash (MD5/SHA256), URL, domain, or IP for reputation checks across 70+ antivirus engines. Hash tab allows checking without uploading the file. Used in both phishing and digital forensics. Note: a clean result does not mean safe -- new and targeted malware will be unknown to all vendors. |
| Hybrid Analysis | CrowdStrike (USA) | [hybrid-analysis.com](https://www.hybrid-analysis.com) | Web | Free | Detonate suspicious files in a sandboxed virtual environment. Produces a full behavioral report: network connections made, C2 domains contacted, files created or modified, processes spawned, and registry changes. Best tool for analyzing Office macros and unknown malware samples. |

---

### Reputation and Threat Feeds

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Talos Intelligence | Cisco (USA) | [talosintelligence.com](https://talosintelligence.com) | Web | Freemium | Submit a SHA256 hash to check its reputation against Cisco's AMP, FirePower, and ClamAV databases. Requires SHA256 (not MD5) for file checks. Also provides IP and domain reputation scoring. |
| PhishTank | Cisco OpenDNS (USA) | [phishtank.com](https://www.phishtank.com) | Web | Free | Community-verified database of phishing URLs. Search a suspected URL to see if it has been previously reported and verified. Provides downloadable threat feeds for automating email gateway and proxy blocklist updates. |
| URLhaus | abuse.ch (Switzerland) | [urlhaus.abuse.ch](https://urlhaus.abuse.ch) | Web | Free | Database of URLs actively distributing malware, reported by security researchers. Check if a URL is known-malicious. Provides downloadable threat feeds in CSV, JSON, and OpenIOC formats. |

---

### Domain and IP Intelligence

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| DomainTools | DomainTools LLC (USA) | [whois.domaintools.com](https://whois.domaintools.com) | Web | Freemium | WHOIS lookup for domain registration info (registrant, registrar, creation date) and reverse DNS to resolve a sending server IP to its hostname. Check registration age -- recently registered domains are a major red flag. Exposes the true identity of the sending mail server vs the spoofed From address. |
| IPVoid | NoVirusThanks (Italy) | [ipvoid.com](https://www.ipvoid.com) | Web | Free | Check an IP address against multiple blacklists simultaneously. Returns geolocation, ASN/owner, and the number of blacklists flagging it. Used for both sending server IPs from email headers and hosting IPs from URL analysis. |

---

### Phishing Simulation

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| GoPhish | Jordan Wright (USA, Open-source) | [getgophish.com](https://getgophish.com) | Win / Mac / Lin | Free | Open-source toolkit for running authorized phishing simulations. Create email templates, fake landing pages, and campaigns. Track who clicks links, who submits credentials, and who correctly reports the email. Core tool for security awareness testing and measuring user vulnerability. |
| SpearPhisher | TrustedSec (USA) | [github.com/kevthehermit/SpearPhisher](https://github.com/kevthehermit/SpearPhisher) | Win | Free | Simple GUI tool for crafting and delivering targeted spear-phishing emails in controlled simulation exercises. Allows custom sender address, reply-to, subject, body, and attachment fields. Best for red team exercises requiring highly customized single-target delivery. |

---

## Digital Forensics Module

### Disk Imaging and Acquisition

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| FTK Imager | Exterro, formerly AccessData (USA) | [exterro.com/ftk-imager](https://www.exterro.com/digital-forensics-software/ftk-imager) | Win | Free | Create forensically-sound disk images (`.img` or `.E01`) and RAM dumps (`.mem`) from live systems. Exports individual files from disk images. Verifies integrity with automatic MD5 and SHA1 hash comparison on completion. Lab: File > Capture Memory for RAM dumps, File > Create Disk Image > Physical Drive for disk images. |
| KAPE (gkape) | Kroll (USA) | [kroll.com/kape](https://www.kroll.com/kape) | Win | Free | Fast forensic artifact triage tool. Targets and collects specific artifact types (browser history, event logs, registry hives, prefetch, jump lists) from live or imaged systems in minutes. Run alongside FTK Imager to get artifact results immediately without waiting for the full disk image to complete. Deployable remotely via PowerShell. |
| ProcDump | Microsoft Sysinternals (USA) | [sysinternals/procdump](https://learn.microsoft.com/en-us/sysinternals/downloads/procdump) | Win | Free | Dumps the full memory of a specific running process to a `.dmp` file. Used when only a specific suspicious process needs to be captured. Find PID with `Get-Process | findstr -I <name>` then run `.\procdump.exe -ma <PID>`. |

---

### Memory Forensics

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Volatility 3 | Volatility Foundation (USA, Open-source) | [github.com/volatilityfoundation/volatility3](https://github.com/volatilityfoundation/volatility3) | Win / Lin | Free | Analyze `.mem` RAM dump files to extract running processes (`windows.pslist`), process tree (`windows.pstree`), network connections (`windows.netscan`), command-line arguments (`windows.cmdline`), and installed services (`windows.svcscan`). No profile flag required. Supersedes Volatility 2, which reached end-of-life in August 2021. |
| Volatility Workbench | OSForensics / PassMark (Australia) | [osforensics.com/volatility-workbench](https://www.osforensics.com/tools/volatility-workbench.html) | Win only | Free | Graphical interface for Volatility 3. No Python installation required. Provides a dropdown list of all plugins with descriptions, process list sidebar for filtering by PID, and saves process list to a `.CFG` file. Outputs are copy/paste and save-to-file ready. Ideal for analysts new to memory forensics or preferring a GUI. |

**Volatility 3 quick plugin reference:**

| Plugin | What It Shows |
|---|---|
| `windows.pslist` | Flat list of all running processes |
| `windows.pstree` | Process tree showing parent-child relationships |
| `windows.netscan` | Active and recently closed network connections |
| `windows.cmdline` | Command-line arguments for each process |
| `windows.svcscan` | Installed Windows services |
| `windows.dumpfiles --pid <PID>` | Dump a process executable from memory |

---

### Windows Artifact Analysis

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Windows File Analyzer (WFA) | Mitec (Czech Republic) | [mitec.cz/wfa.html](https://www.mitec.cz/wfa.html) | Win | Free | Parses Windows LNK shortcut files from `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\`. Displays original file path, creation, modified, and accessed timestamps, file size, and drive volume info. Used to prove a file was accessed even if the file itself has been deleted. Run as Administrator, then File > Analyze Shortcuts. |
| PECmd.exe | Eric Zimmerman (USA, Open-source) | [ericzimmerman.github.io](https://ericzimmerman.github.io) | Win | Free | Parses Windows Prefetch files from `C:\Windows\Prefetch\`. Extracts the executable name, full path, run count, last run time, and up to 7 previous run timestamps. Proves a program was run on the system and when. Single file: `PECmd.exe -f "C:\Windows\Prefetch\MALWARE.EXE-XXXXXXXX.pf"`. Bulk: `PECmd.exe -d "C:\Windows\Prefetch" --csv C:\output`. |
| JumpList Explorer | Eric Zimmerman (USA, Open-source) | [ericzimmerman.github.io](https://ericzimmerman.github.io) | Win | Free | Parses Windows Jump List files from `...\Recent\AutomaticDestinations\` and `CustomDestinations\`. Shows recently accessed files per application with full paths, timestamps, and Application IDs. Launch via PowerShell: `.\JumpListExplorer.exe`. Identifies what documents were opened in specific programs. |
| RBCmd.exe | Eric Zimmerman (USA, Open-source) | [github.com/EricZimmerman/RBCmd](https://github.com/EricZimmerman/RBCmd) | Win | Free | Parses Recycle Bin `$I` metadata files from `C:\$Recycle.Bin\<SID>\`. Extracts the original filename, full path, file size, and deletion timestamp. Single file: `RBCmd.exe -f $I1UOZ51.xlsx`. Bulk export: `RBCmd.exe -d C:\$Recycle.Bin --csv C:\output`. Resolve SID to username with `wmic useraccount get name,SID`. |
| Browser History Viewer (BHV) | Foxton Software (UK) | [foxtonforensics.com/browser-history-viewer](https://www.foxtonforensics.com/browser-history-viewer) | Win | Freemium | Parses Chrome, Firefox, and Edge browser history files into a searchable table: URLs visited, page titles, visit timestamps, visit counts, and cached images. Downloads tab shows all files downloaded through the browser -- filter with `file:///` to find them quickly. Cached Images tab can reveal webmail content viewed in-browser. |

**Windows artifact locations quick reference:**

| Artifact | Path |
|---|---|
| LNK files | `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\` |
| Prefetch files | `C:\Windows\Prefetch\` |
| Jump Lists (auto) | `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations\` |
| Jump Lists (custom) | `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\CustomDestinations\` |
| Recycle Bin | `C:\$Recycle.Bin\<SID>\` -- use `dir /a` to list hidden contents |
| Event Logs | `C:\Windows\System32\winevt\Logs\Security.evtx` |
| Chrome history | `C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\` |
| Firefox history | `C:\Users\<user>\AppData\Roaming\Mozilla\Firefox\Profiles\` |
| Edge history | `C:\Users\<user>\AppData\Local\Microsoft\Edge\User Data\Default\` |

---

### Disk Image Analysis

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Autopsy | Basis Technology (USA, Open-source core) | [sleuthkit.org/autopsy](https://www.sleuthkit.org/autopsy) | Win / Lin | Free | Full-featured forensic disk image analysis tool. Loads `.E01` and `.img` disk images and runs ingest modules to automatically extract: web history, downloaded files, LNK and recent documents, Recycle Bin contents, installed programs, email (MBOX), OS accounts, EXIF data, and the full virtual file system. Supports NTFS, FAT, HFS+, and Ext2/3/4. |

---

### File Carving and Recovery

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Scalpel | Golden G. Richard III (USA, Open-source) | [github.com/sleuthkit/scalpel](https://github.com/sleuthkit/scalpel) or `sudo apt install scalpel` | Lin | Free | Searches raw disk image data for known file signatures (magic bytes) to recover deleted files even when file system directory entries are gone. Configure file types in `/etc/scalpel/scalpel.conf` (uncomment the relevant lines). Run: `scalpel -o /output/dir DiskImage.img`. Output directory must be empty. Produces an `audit.txt` summary and type-named subdirectories with carved files. |

---

### Metadata and Steganography

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| ExifTool | Phil Harvey (Canada, Open-source) | [exiftool.org](https://exiftool.org) | Win / Mac / Lin | Free | Extracts all embedded metadata from files: author, creation date, GPS coordinates, camera model, software version, and embedded comments. Install on Kali: `sudo apt-get install exiftool`. Read metadata: `exiftool filename.jpg`. Embed a comment: `exiftool -Comment="text" filename.jpg`. Used for evidence collection and detecting counter-forensics activity. |
| Steghide | Stefan Hetzl (Germany, Open-source) | [steghide.sourceforge.net](http://steghide.sourceforge.net) | Lin / Win | Free | Hides a file inside a cover image or audio file using steganography, optionally with passphrase protection. Embed: `steghide embed -cf cover.jpg -ef secret.txt`. Extract: `steghide extract -sf cover.jpg`. The carrier file opens and displays normally while containing hidden data. |
| StegCracker | Luke Paris / Paradoxis (Open-source) | [github.com/Paradoxis/StegCracker](https://github.com/Paradoxis/StegCracker) | Lin | Free | Brute-forces the passphrase on Steghide-protected files using a wordlist. Usage: `stegcracker cover.jpg /usr/share/wordlists/rockyou.txt`. Requires Steghide to be installed. |
| LiME | 504ensics Labs (USA, Open-source) | [github.com/504ensics/LiME](https://github.com/504ensics/LiME) | Lin | Free | Linux kernel module used to acquire a forensically sound RAM dump from a live Linux system. Supports dumping to a local file or directly over a network to a remote host. The Linux equivalent of FTK Imager's Capture Memory function. |

---

## Threat Intelligence Module

### Threat Intelligence Platforms

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| MISP | CIRCL -- Computer Incident Response Center Luxembourg | [misp-project.org](https://www.misp-project.org/download/) | Lin (OVA available for VMs) | Free | Storing, correlating, and sharing threat intelligence across teams and organizations. Creating and managing events, IOCs, and feeds. Supports STIX/TAXII import and export, auto-correlation of related indicators, and sharing at configurable privacy levels (organization only, community, or public). Used by 6,000+ organizations globally. |
| AlienVault OTX | AT&T Cybersecurity (USA) | [otx.alienvault.com](https://otx.alienvault.com) | Web | Free | Community-driven threat intelligence platform where researchers share IOC pulses (collections of related indicators). Search IPs, domains, file hashes, and URLs against community-shared intelligence. Supports STIX/TAXII feed subscriptions. |
| SANS Internet Storm Center | SANS Institute (USA) | [isc.sans.edu](https://isc.sans.edu) | Web | Free | Daily threat intelligence diaries covering active vulnerabilities, exploitation campaigns, and IOCs. Also provides a global port activity monitor. Good free source for staying current on active threats targeting common services. |

---

### Network Reconnaissance and Scanning

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Nmap | Gordon Lyon / Fyodor (Open-source) | [nmap.org](https://nmap.org/download.html) | Win / Mac / Lin | Free | Port scanning, service version detection, OS fingerprinting, and network host discovery. In a threat intelligence and SOC context, understanding Nmap helps analysts recognize port scanning activity in firewall logs -- bursts of connection attempts from one source IP across many ports is a known precursor indicator. |
| Wireshark | Wireshark Foundation (Open-source) | [wireshark.org](https://www.wireshark.org/download.html) | Win / Mac / Lin | Free | Capturing and inspecting live network traffic at the packet level. Useful for analyzing suspicious traffic patterns, identifying command-and-control communications, and understanding what protocols are active on a network segment. Display filters narrow traffic to specific IPs, ports, or protocols. |

---

### Built-in Network Diagnostics

> These tools ship with the operating system and require no download or installation.

| Tool | Developer | OS | Cost | Best Used For |
|---|---|---|---|---|
| ipconfig | Microsoft (built-in) | Win | Built-in | Viewing IP address, subnet mask, default gateway, and DNS server settings. `ipconfig /all` shows full adapter details including MAC address. `ipconfig /flushdns` clears the DNS resolver cache. |
| ip / ifconfig | Linux kernel / BSD (built-in) | Lin / Mac | Built-in | Viewing and configuring network interfaces and IP addresses. `ifconfig` is the legacy command; `ip addr` is the modern replacement. Use `ip route` to view the routing table and `ip link` for interface status. |
| tracert | Microsoft (built-in) | Win | Built-in | Tracing the hop-by-hop path packets take from the local host to a destination. Useful for identifying where a connection is dropping or being redirected. Windows equivalent of `traceroute`. |
| traceroute | Built-in | Lin / Mac | Built-in | Same function as `tracert` on Windows. Shows each network hop between source and destination with round-trip latency per hop. |
| nslookup | Built-in | Win / Lin / Mac | Built-in | Basic DNS record lookups. Resolves domain names to IPs and performs reverse DNS lookups. Works on all platforms. For more detailed output on Linux, prefer `dig`. |
| dig | ISC / BIND (built-in on most Linux distros) | Lin / Mac | Built-in | Advanced DNS querying with detailed output. Good for querying specific record types: `dig A domain.com`, `dig MX domain.com`, `dig TXT domain.com`. More reliable than `nslookup` for scripting and automation. |
| netstat | Built-in | Win / Lin / Mac | Built-in | Listing active TCP/UDP connections and listening ports on a host. `netstat -an` shows all connections with numeric addresses. `netstat -b` on Windows (run as admin) shows the executable associated with each connection. Useful for spotting unexpected outbound connections. |
| ping | Built-in (uses ICMP) | Win / Lin / Mac | Built-in | Testing whether a host is reachable over the network and measuring round-trip latency. Quick first step during incident response to confirm if a suspect or target host is online. |

---

### Active Directory

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| PowerShell RSAT AD Module | Microsoft (USA) | Built-in / [RSAT download](https://learn.microsoft.com/en-us/troubleshooting/windows-server/system-management-components/remote-server-administration-tools) | Win | Free | Querying and managing Active Directory objects via cmdlets: `Get-ADUser`, `Get-ADComputer`, `Get-ADGroup`. Scripting bulk changes. Checking account status, group membership, and last logon times during security investigations. |
| Softerra LDAP Browser | Softerra | [ldapadministrator.com](https://www.ldapadministrator.com/softerra-ldap-browser.htm) | Win | Free | Browsing and querying Active Directory and LDAP directories using a GUI. Easier than writing raw LDAP queries manually. Useful for exploring AD structure and verifying object attributes without needing full admin tool access. |
| Active Directory Users and Computers (ADUC) | Microsoft (USA) | Part of RSAT / built into Windows Server | Win | Free | Day-to-day AD management: creating and disabling user accounts, managing groups and OUs, resetting passwords. The standard GUI tool for AD administration. Available via RSAT on workstations and built into Windows Server. |

**Common AD PowerShell commands:**

| Command | What It Does |
|---|---|
| `Get-ADUser -Identity username` | Get details for a specific user account |
| `Get-ADUser -Filter * -Properties LastLogonDate` | List all users with their last logon date |
| `Get-ADGroupMember -Identity "Domain Admins"` | List members of a specific group |
| `Get-ADComputer -Filter * -Properties LastLogonDate` | List all computer objects with last logon |
| `Disable-ADAccount -Identity username` | Disable a user account |
| `Unlock-ADAccount -Identity username` | Unlock a locked-out account |
| `Search-ADAccount -LockedOut` | Find all currently locked-out accounts |

---

### Patch Management

| Tool | Developer | Download | OS Supported | Cost | Best Used For |
|---|---|---|---|---|---|
| WSUS (Windows Server Update Services) | Microsoft (USA) | Built into Windows Server | Windows only | Free | Centralized patch distribution from Microsoft. Endpoints pull patches from an internal WSUS server rather than directly from the internet, reducing external bandwidth. No cost beyond the Windows Server license. Best for Windows-only environments on tight budgets. |
| SCCM (Microsoft Endpoint Configuration Manager) | Microsoft (USA) | [microsoft.com/evalcenter](https://www.microsoft.com/en-us/evalcenter/evaluate-microsoft-endpoint-configuration-manager) | Windows primarily | Paid | Asset inventory combined with patch deployment. Best for large Windows-heavy environments. Goes beyond patching to include OS deployment, software distribution, and compliance reporting. Third-party and non-Windows patching requires additional configuration. |
| ManageEngine Patch Manager Plus | ManageEngine / Zoho Corp (India) | [manageengine.com](https://www.manageengine.com/patch-management/download.html) | Win / Mac / Lin | Freemium | Cross-platform patching including third-party applications such as browsers, Adobe products, and 7-Zip. Better choice than WSUS or SCCM for mixed OS environments. Free tier supports up to 25 computers; paid tiers scale to enterprise. |

---

### SIEM

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Splunk | Splunk Inc. (USA) | [splunk.com](https://www.splunk.com/en_us/download.html) | Win / Lin (server) | Freemium | Centralized log ingestion, searching, dashboards, and alerting. Industry-standard SIEM used widely in enterprise SOCs. Uses SPL (Search Processing Language) for queries. Free tier is limited to 500 MB/day; enterprise licensing is based on daily data volume. |
| Elastic SIEM (ELK Stack) | Elastic (USA) | [elastic.co](https://www.elastic.co/downloads/) | Win / Mac / Lin | Freemium | Open-source log aggregation and SIEM combining Elasticsearch (storage and search), Logstash (log ingestion and parsing), and Kibana (visualization and dashboards). Popular in labs, smaller SOCs, and environments where budget is a constraint. More setup overhead than Splunk. |

---

### Vulnerability Scanning

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Nessus | Tenable (USA) | [tenable.com/downloads/nessus](https://www.tenable.com/downloads/nessus) | Win / Mac / Lin | Freemium | Credentialed and non-credentialed vulnerability scanning against endpoints, servers, and network devices. Produces detailed reports with CVE references and remediation guidance. Nessus Essentials is free for up to 16 IPs; professional and manager editions are paid. |
| OpenVAS | Greenbone Networks (Germany) | [greenbone.net](https://www.greenbone.net/en/openvas/) | Lin | Free | Open-source vulnerability scanner and free alternative to Nessus. Part of the Greenbone Vulnerability Management (GVM) framework. No IP limits. Slightly more complex initial setup but fully free for unlimited targets. |

---

### Virtualisation

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| VirtualBox | Oracle (USA) | [virtualbox.org](https://www.virtualbox.org/wiki/Downloads) | Win / Mac / Lin | Free | Running virtual machines locally for lab environments. Importing OVA and OVF appliances. Used throughout all modules to provide isolated VMs for opening suspicious files, running analysis tools, and keeping malicious content off the host system. |

---

### Productivity

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| Todoist | Doist | [todoist.com](https://todoist.com/downloads) | Win / Mac / Lin / iOS / Android / Web | Freemium | Personal and team task lists. Good for tracking individual steps on long-running investigations or projects. Labels and priority flags help sort by urgency. |
| Trello | Atlassian (Australia) | [trello.com](https://trello.com/platforms) | Win / Mac / iOS / Android / Web | Freemium | Visual kanban-style project and task management. Good for team workflows where visibility of task status across the team matters. Cards can be assigned, labelled, and given due dates. |
| Toggl Track | Toggl | [toggl.com](https://toggl.com/track/toggl-desktop/) | Win / Mac / Lin / iOS / Android / Web | Freemium | Time tracking per task or project. Useful for personal accountability, identifying time sinks, and tracking billable hours across a working day. |
| Microsoft Teams | Microsoft (USA) | [microsoft.com/teams](https://www.microsoft.com/en-us/microsoft-teams/download-app) | Win / Mac / Lin / iOS / Android / Web | Freemium | Team communication, shared calendars, file sharing, and video meetings. Widely used in enterprise SOC environments as the primary collaboration and escalation platform. |
| Microsoft Outlook | Microsoft (USA) | Part of Microsoft 365 | Win / Mac / iOS / Android / Web | Paid | Email and calendar management. Shared calendars help teams coordinate availability. Used in SOC environments for managing security notifications, incident tickets, and stakeholder communications. |

---

## Shared Utilities

Used across Phishing Analysis, Digital Forensics, and Threat Intelligence modules.

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| CyberChef | GCHQ (UK Government) | [gchq.github.io/CyberChef](https://gchq.github.io/CyberChef) | Web / Downloadable | Free | Phishing: Base64-decode email body content, URL-decode obfuscated strings, and defang IOCs before including them in reports. Digital Forensics: decode data representations (hex, binary, octal, Base64) from disk or memory artifacts. Downloadable for offline and air-gapped use. |
| PowerShell -- Get-FileHash | Microsoft (USA) | Built into Windows | Win | Built-in | Generate file hashes from the Windows command line with no installation. SHA256 (default): `Get-FileHash .\file.exe`. MD5: `Get-FileHash -Algorithm MD5 .\file.exe`. SHA1: `Get-FileHash -Algorithm SHA1 .\file.exe`. Used for attachment hash lookup in phishing and evidence integrity verification in forensics. |
| sha256sum / md5sum | GNU Project / Coreutils (Open-source) | Built into Linux | Lin / Mac | Built-in | Terminal commands for generating file hashes on Linux and macOS. SHA256 (preferred): `sha256sum filename`. MD5: `md5sum filename`. SHA1: `sha1sum filename`. Pre-installed on all major Linux distributions including Kali. SHA256 is the current standard for evidence integrity and threat intelligence sharing. |

---

## Tool Summary by Module

### Phishing Analysis Module (14 tools)

| Category | Tools |
|---|---|
| Email and Header Analysis | Thunderbird, Sublime Text, MXToolbox, PhishTool |
| URL Analysis | WannaBrowser, URL2PNG, URLScan.io |
| File and Malware Analysis | VirusTotal, Hybrid Analysis |
| Reputation and Threat Feeds | Talos Intelligence, PhishTank, URLhaus |
| Domain and IP Intelligence | DomainTools, IPVoid |
| Phishing Simulation | GoPhish, SpearPhisher |

### Digital Forensics Module (19 tools)

| Category | Tools |
|---|---|
| Disk Imaging and Acquisition | FTK Imager, KAPE, ProcDump |
| Memory Forensics | Volatility 3, Volatility Workbench |
| Windows Artifact Analysis | Windows File Analyzer, PECmd, JumpList Explorer, RBCmd, Browser History Viewer |
| Disk Image Analysis | Autopsy |
| File Carving and Recovery | Scalpel |
| Metadata and Steganography | ExifTool, Steghide, StegCracker, LiME |

### Threat Intelligence Module (27 tools)

| Category | Tools |
|---|---|
| Threat Intelligence Platforms | MISP, AlienVault OTX, SANS ISC |
| Network Reconnaissance | Nmap, Wireshark |
| Built-in Network Diagnostics | ipconfig, ip / ifconfig, tracert, traceroute, nslookup, dig, netstat, ping |
| Active Directory | PowerShell RSAT, Softerra LDAP Browser, ADUC |
| Patch Management | WSUS, SCCM, ManageEngine Patch Manager Plus |
| SIEM | Splunk, Elastic ELK Stack |
| Vulnerability Scanning | Nessus, OpenVAS |
| Virtualisation | VirtualBox |
| Productivity | Todoist, Trello, Toggl Track, Microsoft Teams, Outlook |

### Shared Utilities (3 tools)

CyberChef, PowerShell Get-FileHash, sha256sum / md5sum

---

## Quick Command Reference

### Windows -- General

```powershell
# File hashing
Get-FileHash .\file.exe                           # SHA256 (default)
Get-FileHash -Algorithm MD5 .\file.exe            # MD5
Get-FileHash -Algorithm SHA1 .\file.exe           # SHA1

# Prefetch analysis (PECmd)
PECmd.exe -f "C:\Windows\Prefetch\MALWARE.EXE-XXXXXXXX.pf"
PECmd.exe -d "C:\Windows\Prefetch" --csv C:\output

# Recycle Bin (RBCmd)
RBCmd.exe -f $I1UOZ51.xlsx                        # single entry
RBCmd.exe -d C:\$Recycle.Bin --csv C:\output      # bulk export
wmic useraccount get name,SID                     # resolve SID to username

# Process discovery for ProcDump
Get-Process | findstr -I calc
.\procdump.exe -ma <PID>
```

### Windows -- Active Directory

```powershell
# User queries
Get-ADUser -Identity username
Get-ADUser -Filter * -Properties LastLogonDate | Select Name, LastLogonDate
Get-ADUser -Filter {Enabled -eq $false}           # disabled accounts only

# Group queries
Get-ADGroupMember -Identity "Domain Admins"
Get-ADGroup -Filter * | Select Name               # list all groups

# Computer queries
Get-ADComputer -Filter * -Properties LastLogonDate | Select Name, LastLogonDate

# Account management
Disable-ADAccount -Identity username
Unlock-ADAccount -Identity username
Search-ADAccount -LockedOut                       # find all locked accounts
```

### Windows -- Network Diagnostics

```cmd
ipconfig /all                        :: full adapter details incl. MAC address
ipconfig /flushdns                   :: clear DNS resolver cache
tracert 8.8.8.8                      :: trace route to a host
nslookup domain.com                  :: basic DNS lookup
netstat -an                          :: all active connections (numeric)
netstat -b                           :: show executable per connection (run as admin)
ping -n 4 hostname                   :: send 4 ICMP pings to a host
```

### Volatility 3

```bash
python3 vol.py -f memdump.mem windows.pslist
python3 vol.py -f memdump.mem windows.pstree
python3 vol.py -f memdump.mem windows.netscan
python3 vol.py -f memdump.mem windows.cmdline
python3 vol.py -f memdump.mem windows.cmdline --pid 2352
python3 vol.py -f memdump.mem windows.dumpfiles --pid 2940
python3 vol.py -f memdump.mem windows.svcscan
```

### Linux -- Investigation

```bash
# File hashing
sha256sum filename
md5sum filename

# Metadata
exiftool filename
sudo apt-get install exiftool         # install if not present

# File carving
scalpel -o /output/directory DiskImage.img

# Steganography
steghide embed -cf cover.jpg -ef secret.txt
steghide extract -sf cover.jpg
stegcracker cover.jpg /usr/share/wordlists/rockyou.txt

# Authentication log analysis
grep "Failed\|Accepted" /var/log/auth.log
grep "sudo" /var/log/auth.log

# User accounts with interactive shells
cat /etc/passwd | grep "/bin/bash"

# Hidden files
ls -a /home/username/
find / -name ".*" -type f 2>/dev/null

# Web server top requesting IPs
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn

# Bash history
cat /home/<user>/.bash_history
```

### Linux -- Network Diagnostics

```bash
ip addr                              # view all network interfaces
ip route                             # view routing table
ifconfig -a                          # legacy -- view all interfaces
traceroute 8.8.8.8                   # trace route to a host
dig A domain.com                     # query A record
dig MX domain.com                    # query mail exchange records
dig TXT domain.com                   # query TXT records (SPF, DKIM, etc.)
nslookup domain.com                  # basic DNS lookup
netstat -an                          # all active connections (numeric)
netstat -tulnp                       # listening ports with process names
ping -c 4 hostname                   # send 4 ICMP pings to a host
```

### Nmap Common Scans

```bash
nmap -sn 192.168.1.0/24              # host discovery (ping sweep, no port scan)
nmap -sV 192.168.1.100               # service and version detection
nmap -O 192.168.1.100                # OS fingerprinting (requires root)
nmap -p 1-1000 192.168.1.100         # scan ports 1 through 1000
nmap -A 192.168.1.100                # aggressive scan (OS, versions, scripts, traceroute)
nmap -sU -p 53,161 192.168.1.100     # UDP scan on specific ports
```

---

*Reference covers all tools from the Phishing Analysis, Digital Forensics, and Threat Intelligence modules. 63 tools across 16 categories. 46 are free or open-source.*
