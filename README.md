# SOC Toolkit

[![Made with Python](https://img.shields.io/badge/Made%20with-Python-blue.svg?style=flat-square)](https://www.python.org/)
[![Built for SOC Analysts](https://img.shields.io/badge/Built%20for-SOC%20Analysts-olive.svg?style=flat-square)](https://github.com/ChayanPanchal/SOC-Toolkit)

## Overview

SOC Toolkit helps SOC analysts automate routine parts of their workflow. By handling common checks, it leaves more time for in-depth analysis.

SOC Toolkit is based on [Sooty](https://github.com/TheresAFewConors/Sooty), an open-source tool for SOC analysts.

## Contents

- [Features](#features)
- [Menu layout](#menu-layout)
- [Requirements and installation](#requirements-and-installation)
- [Running with Docker](#running-with-docker)
- [Changelog](#changelog)
- [Roadmap](#roadmap)
- [Credits](#credits)

![Reputation checker demo](readmeimages/repcheck.gif)

## Features

### URLs and decoding

- Sanitise URLs so they are safe to include in emails
- Decode Proofpoint URLs, UTF-8 encoded URLs, Office SafeLinks, Base64 strings and Cisco Type 7 passwords
- Expand shortened URLs (limited to 10 requests per hour)
- Analyse URLs with the command-line version of [Unfurl](https://github.com/obsidianforensics/unfurl)

### Reputation and threat intelligence

- Run reputation checks with [VirusTotal](https://www.virustotal.com), [BadIPs](https://www.badips.com/) and [AbuseIPDB](https://www.abuseipdb.com/)
- Flag addresses potentially linked to malicious activity, spam or web bots using [Botvrij.eu](https://botvrij.eu), [myip.ms](https://myip.ms) and [FireHOL](https://raw.githubusercontent.com/firehol/blocklist-ipsets/master/nixspam.ipset)
- Check whether an IP address is a Tor exit node
- Retrieve reputation reports from [URLScan.io](https://urlscan.io)
- Submit URLs to [PhishTank](https://www.phishtank.com/)

### DNS and file analysis

- Perform DNS, reverse DNS and WHOIS lookups
- Hash files and text, and check hashes against VirusTotal

### Phishing analysis

- Extract URLs, email addresses, IP addresses and header information from emails
- Check email addresses for malicious activity and domain reputation with [EmailRep.io](https://emailrep.io)
- Check whether, when and where an address was exposed in a breach with [Have I Been Pwned](https://haveibeenpwned.com)
- Generate email templates for phishing triage responses (`.msg` only; `.eml` support is planned)

Some features require [API keys](#requirements-and-installation).

## Menu layout

```text
Main Menu
├── Sanitise URLs for use in emails
│   └── URL Sanitising Tool
├── Decoders
│   ├── Proofpoint Decoder
│   ├── URL Decoder
│   ├── Office SafeLinks Decoder
│   ├── URL Unshortener
│   ├── Base64 Decoder
│   ├── Cisco Password 7 Decoder
│   └── Unfurl URL
├── Reputation Checker
│   └── Check IPs, URLs or email addresses
├── DNS Tools
│   ├── Reverse DNS Lookup
│   ├── DNS Lookup
│   └── WHOIS Lookup
├── Hashing Functions
│   ├── Hash a File
│   ├── Hash a Text Input
│   ├── Check a Hash for Malicious Activity
│   └── Hash a File and Check It
├── Phishing Analysis
│   ├── Analyse an Email
│   ├── Analyse an Email Address
│   ├── Generate an Email Template
│   ├── Analyse a URL with PhishTank
│   └── Have I Been Pwned Lookup
├── URL Scan
│   └── URLScan.io Lookup
├── Extras
│   ├── About
│   ├── Contributors
│   ├── Version
│   ├── Wiki
│   └── GitHub Repo
└── Exit
```

![Unfurl output](readmeimages/unfurl.PNG)

![Email analysis demo](readmeimages/email_analysis.gif)

## Requirements and installation

1. Install [Python 3.x](https://www.python.org/).
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Add your API keys to `example_config.yaml`, then rename it to `config.yaml`. For PhishTank, also enter a unique app name.

   ![Example configuration](readmeimages/example_config.png)

4. From the main project directory, launch the tool:

   ```bash
   python Sooty.py
   ```

The tool runs without API keys, but the related features won't be available.

| Service | Get a key |
|---|---|
| VirusTotal | [API reference](https://developers.virustotal.com/reference) |
| URLScan.io | [API information](https://urlscan.io/about-api/) |
| AbuseIPDB | [API page](https://www.abuseipdb.com/api) |
| Have I Been Pwned | [API key](https://haveibeenpwned.com/API/Key) |
| PhishTank | [API information](https://www.phishtank.com/api_info.php) |
| EmailRep | [Request a key](https://emailrep.io/key) |

## Running with Docker

```bash
docker build -t soc-toolkit .
docker run --rm -it soc-toolkit
```

## Changelog

Versions up to 1.3 are inherited from Sooty.

### 1.3: Templating update

- Added dynamic email templates based on the tool's analysis
- Added a Docker image
- Added Unfurl

![Email template generation](readmeimages/templateGen.PNG)

### 1.2: Phishing update

- Added the first version of the phishing tool
- Added analysis of Outlook `.msg` emails, including URL, address and header extraction
- Added IP extraction from email bodies
- Added reputation checks and enrichment for email senders

### 1.1: Reputation update

- Improved the reputation checker
- Added Have I Been Pwned, DNS, WHOIS, hashing and VirusTotal features
- Added AbuseIPDB, Tor exit node and BadIPs checks

### 1.0: Initial release

- URL and Proofpoint decoders
- First version of the reputation checker
- URL sanitising for email

## Roadmap

Planned features:

- [ ] Scan email attachments for malicious files and macros, including hash checks
- [ ] Verify MX records
- [ ] Perform DKIM verification
- [ ] Analyse `.pcap` files and summarise the findings
- [ ] Add a "New Case" feature that saves output to a text file

## Credits

SOC Toolkit is built on [Sooty](https://github.com/TheresAFewConors/Sooty) by TheresAFewConors and its contributors.

Maintained by [Chayan Panchal](https://github.com/ChayanPanchal).
