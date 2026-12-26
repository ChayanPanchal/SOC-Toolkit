[![Generic badge](https://img.shields.io/badge/Made%20with-Python-blue.svg?style=flat-square)](https://GitHub.com/theresafewconors/sooty)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-green.svg?style=flat-square)](https://GitHub.com/theresafewconors/sooty)
[![GitHub contributors](https://img.shields.io/github/contributors/theresafewconors/sooty.svg?style=flat-square)](https://GitHub.com/theresafewconors/sooty/graphs/contributors/)
[![Generic badge](https://img.shields.io/badge/Built%20For-SOC%20Analyst's-olive.svg?style=flat-square)](https://GitHub.com/theresafewconors/sooty)
[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svgurl=https%3A%2F%2Fgithub.com%2Fgjbae1212%2Fhit-counter&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false)](https://hits.seeyoufarm.com)
![Docker](https://img.shields.io/badge/Docker-Supported-blue)




# Overview

SOC Toolkit is a tool built to help SOC analysts automate parts of their workflow. It aims to handle as many routine checks as possible, freeing analysts to spend more time on in-depth analysis without extending their working time. Many of SOC Toolkit's features are described in more detail below.

SOC Toolkit is based on Sooty, an open-source tool for SOC analysts.



## Contents
 - [Current Features](#sooty-can-currently)
 - [Requirements & Installation](#requirements-and-installation)
 - [Development](#development)
 - [Changelog](#changelog)
 - [Roadmap](#roadmap)
 - [Contributors](#contributors)
 
 
![](readmeimages/repcheck.gif)


## SOC Toolkit can currently:

- Sanitise URLs so they are safe to include in emails
- Perform DNS and reverse DNS lookups
- Run reputation checks using:
  - [VirusTotal](https://www.virustotal.com)
  - [BadIPs](https://www.badips.com/)
  - [AbuseIPDB](https://www.abuseipdb.com/)
- Flag addresses potentially linked to malicious activity, spam or web bots using:
  - [Botvrij.eu](https://botvrij.eu)
  - [myip.ms](https://myip.ms)
  - [FireHOL](https://raw.githubusercontent.com/firehol/blocklist-ipsets/master/nixspam.ipset)
- Check whether an IP address is a Tor exit node
- Decode Proofpoint URLs, UTF-8 encoded URLs, Office SafeLinks, Base64 strings and Cisco Type 7 passwords
- Generate file hashes and check them against VirusTotal (see requirements)
- Perform WHOIS lookups
- Check usernames and email addresses for known breaches with [Have I Been Pwned](https://haveibeenpwned.com) (see requirements)
- Analyse emails to extract URLs, email addresses and header information
- Extract IP addresses from emails
- Expand shortened URLs (limited to 10 requests per hour)
- Retrieve reputation reports from [URLScan.io](https://urlscan.io)
- Check email addresses for known malicious activity and report on domain reputation using [EmailRep.io](https://emailrep.io)
- Create dynamic email templates for phishing triage responses (.msg only; .eml support is planned)
- Enrich phishing analysis with Have I Been Pwned data, showing whether, when and where an address was compromised (API key required)
- Submit URLs to [PhishTank](https://www.phishtank.com/) (see requirements)
- Analyse URLs with the command-line version of [Unfurl](https://github.com/obsidianforensics/unfurl)

See below for the full list and layout of available tools.
  
```
└── Main Menu
   ├── Sanitize URL's for use in emails
   |  └── URL Sanitizing Tool
   ├── Decoders
   |   ├── ProofPoint Decoder
   |   ├── URL Decoder
   |   ├── Office Safelinks Decoder
   |   ├── URL Unshortener
   |   ├── Base 64 Decoder
   |   ├── Cisco Password 7 Decoder
   |   └── Unfurl URL
   ├── Reputation Checker
   |   └── Reputation Checker for IP's, URL's or email addresses
   ├── DNS Tools
   |   ├── Reverse DNS Lookup
   |   ├── DNS Lookup
   |   └── WhoIs Lookup
   ├── Hashing Functions
   |   ├── Hash a File
   |   ├── Hash a Text Input
   |   ├── Check a hash for known malicious activity
   |   └── Hash a file and check for known malicious activity
   ├── Phishing Analysis
   |   ├── Analyze an Email
   |   ├── Analyze an email address for known malicious activity
   |   ├── Generate an email template based on analysis
   |   ├── Analyze a URL with Phishtank
   |   └── HaveIBeenPwned Lookup
   ├── URL Scan
   |   └── URLScan.io lookup
   ├── Extra's
   |   ├── About
   |   ├── Contributors
   |   ├── Version
   |   ├── Wiki
   |   └── Github Repo
   └── Exit
```
![](https://github.com/TheresAFewConors/Sooty/blob/master/readmeimages/unfurl.PNG)

![](readmeimages/email_analysis.gif)

## Requirements and installation

- Install [Python 3.x](https://www.python.org/).
- Install the dependencies:
  ```bash
  pip install -r requirements.txt
  ```
- From the main project directory, launch the tool:
  ```bash
  python Sooty.py
  ```
- API keys are needed for full functionality. SOC Toolkit still runs without them, but the related features won't be available. You can get keys here:
  - [VirusTotal](https://developers.virustotal.com/reference)
  - [URLScan.io](https://urlscan.io/about-api/)
  - [AbuseIPDB](https://www.abuseipdb.com/api)
  - [Have I Been Pwned](https://haveibeenpwned.com/API/Key)
  - [PhishTank](https://www.phishtank.com/api_info.php)
  - [EmailRep](https://emailrep.io/key)
- Add your keys to `example_config.yaml`, then rename the file to `config.yaml`.
- For PhishTank support, also enter a unique app name in `config.yaml`.
 
![](readmeimages/example_config.png)

## Launch with Docker
- docker build -t sooty . && docker run --rm -it sooty 
 
 <!-- - To use the Hash comparison with VirusTotal requires an [API key](https://developers.virustotal.com/reference), replace the key `VT_API_KEY` in the code with your own key. The tool will still function without this key, however this feature will not work.
 - To use the Reputation Checker with AbuseIPDB requires an [API Key](https://www.abuseipdb.com/api), replace the key `AB_API_KEY` in the code with your own key. The tool will still function without this key, however this feature will not work.
 - To use the URLScan.io checker function with URLScan requires an [API Key](https://urlscan.io/about-api/), replace the key `URLSCAN_IO_KEY` in the code with your own key. The tool will still function without this key, however this feature will not work. 
 - Use of the HaveIBeenPwned functionality requires an [API Key](https://haveibeenpwned.com/API/Key), replace the key `HIBP_API_KEY` in the code with your own key. The tool will still function without this key, however this feature will not work. -->
 


 
## Changelog


#### Version 1.3 - The Templating Update
 - Added first iteration of dynamic email templates that generate based on Sooty's analysis, example below:
![](readmeimages/templateGen.PNG)
- Docker Image added
- Unfurl added 

#### Version 1.2 - The Phishing Update
 - Added first iteration of the Phishing tool.
 - Able to analyze an email (outlook / .msg only tested at the moment) and retrieve emails, urls (Proofpoint decode if necessary) and extract info from headers. 
 - Extract IP's from body of email.
 - Reputation check on sender of email, and provide enriched information.

#### Version 1.1 - The Reputation Update
 - Improved Rep Checker
 - Added HaveIBeenPwned Functionality
 - Added DNS Tools and WhoIs Functionality
 - Added Hash and VirusTotal Checkers
 - Added Abuse IPDB, Tor Exit Node, BadIP's to Reputation Checker
 
#### Version 1.0
 - Initial Release
 - URL and Proofpoint Decoder
 - Initial implementation of Reputation Checker
 - Sanitize links to be safe for email



## Roadmap
  This is an outline of what features *will* be coming in future versions.
  
#### Version 1.2 - The Phishing Update
  - Scan email attachments for malicious content, macros, files, scan hashes, etc.

#### Version 1.3 - The Templating Update
 - ~~Add dynamic email templates that generate based on Sooty's analysis.~~ Edit: Added
 - Verify MX Records
 - Perform DKIM Verification

#### Version 1.4 - The PCAP Analysis Update
- Add ability to analyze .pcap files and provide concise, enriched information.

#### Version 1.x - The Case Update
  - Add a 'New Case' Feature, allowing output of the tool to be output to a txt file.



