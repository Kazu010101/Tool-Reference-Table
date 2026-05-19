# SOC Analyst Tools Reference

All tools referenced across the Phishing Analysis and Digital Forensics modules. Organized by category with download links, OS compatibility, cost, and best use cases.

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
- [Shared Utilities](#shared-utilities)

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
| Browser History Viewer (BHV) | Foxton Software (UK) | [foxtonforensics.com/browser-history-viewer](https://www.foxtonforensics.com/browser-history-viewer) | Win | Freemium | Parses Chrome, Firefox, and Edge browser history files into a searchable table: URLs visited, page titles, visit timestamps, visit counts, and cached images. The Downloads tab shows files downloaded through the browser. Use `file:///` as a keyword filter to find downloads quickly. Cached Images tab can reveal webmail content viewed in-browser. |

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
| Scalpel | Golden G. Richard III (USA, Open-source) | [github.com/sleuthkit/scalpel](https://github.com/sleuthkit/scalpel) or `sudo apt install scalpel` | Lin | Free | Searches raw disk image data for known file signatures (magic bytes) to recover deleted files even when the file system directory entries are gone. Configure file types in `/etc/scalpel/scalpel.conf` (uncomment the relevant lines). Run: `scalpel -o /output/dir DiskImage.img`. Output directory must be empty. Produces an `audit.txt` summary and type-named subdirectories with carved files. |

---

### Metadata and Steganography

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| ExifTool | Phil Harvey (Canada, Open-source) | [exiftool.org](https://exiftool.org) | Win / Mac / Lin | Free | Extracts all embedded metadata from files: author, creation date, GPS coordinates, camera model, software version, and embedded comments. Install on Kali: `sudo apt-get install exiftool`. Read metadata: `exiftool filename.jpg`. Embed a comment: `exiftool -Comment="text" filename.jpg`. Used for both evidence collection and detecting counter-forensics (stripped or altered metadata). |
| Steghide | Stefan Hetzl (Germany, Open-source) | [steghide.sourceforge.net](http://steghide.sourceforge.net) | Lin / Win | Free | Hides a file inside a cover image or audio file using steganography, optionally with passphrase protection. Embed: `steghide embed -cf cover.jpg -ef secret.txt`. Extract: `steghide extract -sf cover.jpg`. The carrier file opens and displays normally while containing hidden data inside it. |
| StegCracker | Luke Paris / Paradoxis (Open-source) | [github.com/Paradoxis/StegCracker](https://github.com/Paradoxis/StegCracker) | Lin | Free | Brute-forces the passphrase on Steghide-protected files using a wordlist. When hidden Steghide data is suspected but password-protected, StegCracker automates credential guessing. Usage: `stegcracker cover.jpg /usr/share/wordlists/rockyou.txt`. Requires Steghide to be installed. |
| LiME | 504ensics Labs (USA, Open-source) | [github.com/504ensics/LiME](https://github.com/504ensics/LiME) | Lin | Free | Linux kernel module used to acquire a forensically sound RAM dump from a live Linux system. Supports dumping to a local file or directly over a network connection to a remote host. The Linux equivalent of FTK Imager's Capture Memory function. Used when collecting volatile evidence from Linux machines before power-off. |

---

## Shared Utilities

Used across both Phishing Analysis and Digital Forensics modules.

| Tool | Developer | Download | OS | Cost | Best Used For |
|---|---|---|---|---|---|
| CyberChef | GCHQ (UK Government) | [gchq.github.io/CyberChef](https://gchq.github.io/CyberChef) | Web / Downloadable | Free | Phishing: Base64-decode email body content, URL-decode obfuscated strings, and defang IOCs (Defang URL / Defang IP Addresses recipes) before including them in reports. Digital Forensics: decode data representations (hex, binary, octal, Base64) from disk or memory artifacts. Downloadable for offline use. |
| PowerShell -- Get-FileHash | Microsoft (USA) | Built into Windows | Win | Built-in | Generate file hashes from the Windows command line with no installation. SHA256 (default): `Get-FileHash .\file.exe`. MD5: `Get-FileHash -Algorithm MD5 .\file.exe`. SHA1: `Get-FileHash -Algorithm SHA1 .\file.exe`. Used in both modules for attachment hash lookup (phishing) and evidence integrity verification (forensics). |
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

### Shared Utilities (3 tools)

CyberChef, PowerShell Get-FileHash, sha256sum / md5sum

---

## Quick Command Reference

### Windows

```powershell
# File hashing
Get-FileHash .\file.exe                          # SHA256 (default)
Get-FileHash -Algorithm MD5 .\file.exe           # MD5
Get-FileHash -Algorithm SHA1 .\file.exe          # SHA1

# Prefetch analysis (PECmd)
PECmd.exe -f "C:\Windows\Prefetch\MALWARE.EXE-XXXXXXXX.pf"
PECmd.exe -d "C:\Windows\Prefetch" --csv C:\output

# Recycle Bin (RBCmd)
RBCmd.exe -f $I1UOZ51.xlsx                       # single entry
RBCmd.exe -d C:\$Recycle.Bin --csv C:\output     # bulk export
wmic useraccount get name,SID                    # resolve SID to username

# Process discovery for ProcDump
Get-Process | findstr -I calc
.\procdump.exe -ma <PID>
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

### Linux Investigation

```bash
# File hashing
sha256sum filename
md5sum filename

# Metadata
exiftool filename
sudo apt-get install exiftool          # install if not present

# File carving
scalpel -o /output/directory DiskImage.img

# Steganography
steghide embed -cf cover.jpg -ef secret.txt
steghide extract -sf cover.jpg
stegcracker cover.jpg /usr/share/wordlists/rockyou.txt

# Authentication log analysis
grep "Failed\|Accepted" /var/log/auth.log
grep "sudo" /var/log/auth.log

# User accounts
cat /etc/passwd | grep "/bin/bash"

# Hidden files
ls -a /home/username/
find / -name ".*" -type f 2>/dev/null

# Web server top IPs
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn

# Bash history
cat /home/<user>/.bash_history
```

---

*Reference covers all tools from the Phishing Analysis and Digital Forensics modules. 36 tools across 13 categories. 27 are free or open-source.*
