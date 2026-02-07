# Preventing Bot Clicks from Mimecast and Microsoft Defender in KnowBe4


## Overview

This guide provides practical, field-tested guidance for configuring **Mimecast** and **Microsoft Defender for Office 365** alongside **KnowBe4 phishing simulations**, focusing on the prevention of **bot clicks**. These occur when automated email security tools scan phishing simulation messages and follow embedded links, causing the activity to be recorded as user clicks. If left unaddressed, default email security behavior can significantly skew phishing campaign metrics, undermine security awareness training outcomes, and erode trust in reporting. This document outlines a structured approach to preventing bot clicks while preserving accurate user click tracking.


## Table of Contents

- [Overview](#overview)
- [Intended Audience](#intended-audience)
- [How Bot Clicks Happen (At a Glance)](#how-bot-clicks-happen-at-a-glance)
- [Prerequisites](#prerequisites)
- [Review Mimecast Whitelisting for KnowBe4](#1-review-mimecast-whitelisting-for-knowbe4)
- [Review KnowBe4 Phish Link Domains](#2-review-knowbe4-phish-link-domains)
- [Identify and Investigate Bot Clicks](#3-identify-and-investigate-bot-clicks)
- [Configure Ignored IP Ranges for Bot Clicks](#4-configure-ignored-ip-ranges-for-bot-clicks)
- [Configure Defender for Microsoft 365 to Prevent Bot Clicks](#5-configure-defender-for-microsoft-365-to-prevent-bot-clicks)
- [Contributing](#contributing)
- [License](#license)
- [Versioning](#versioning)

## Intended Audience

This guide is intended for:

- Security Engineers  
- Email / Messaging Administrators  
- SOC Analysts reviewing phishing campaign results  
- IT teams responsible for KnowBe4, Mimecast, or Microsoft Defender  

A working knowledge of email security platforms and phishing simulations is assumed.

## How Bot Clicks Happen (At a Glance)

   [Bot Clicks](https://support.knowbe4.com/hc/en-us/articles/360059091413-Identify-and-Address-False-Positives) typically occur when a KnowBe4 phishing simulation email is successfully delivered to a user’s mailbox and is automatically scanned by email security tools. During this process, URL protection services may follow embedded links to evaluate them for malicious content. When these automated services access the unique KnowBe4 tracking URL, the activity is recorded as a “click,” even though no end user interaction occurred. This results in false positives within campaign reports. This guide focuses on breaking that chain without weakening security controls.


## Prerequisites

Before beginning, ensure you have:

- Administrative access to the KnowBe4 console  
- Administrative access to Mimecast 
- Administrative access to Microsoft 365 Defender (if used)  
- At least one completed phishing campaign to analyze  
- Authorization to modify email security policies  

## 1. Review Mimecast Whitelisting for KnowBe4

### Purpose
Ensure KnowBe4 phishing simulation emails are delivered to user inboxes without being blocked, modified, or automatically scanned by Mimecast security controls in a way that can generate bot clicks.


### Review KnowBe4 Whitelist Guidelines
Review the official KnowBe4 documentation to confirm that your existing Mimecast configuration aligns with current recommendations:

- **KnowBe4 Whitelisting Guide**  
  Provides general allowlisting requirements for KnowBe4 services.  
  https://support.knowbe4.com/hc/en-us/articles/203645138-Whitelisting-Guide

- **Whitelist in Mimecast**  
  Provides Mimecast-specific configuration guidance for KnowBe4 phishing simulations.  
  https://support.knowbe4.com/hc/en-us/articles/219932568-Whitelist-in-Mimecast

> ℹ️ **Information**  
> As of this writing, KnowBe4 support has confirmed that the required IP addresses have not changed; however, administrators should still validate all values during this review to ensure they remain accurate for their environment.



## 2. Review KnowBe4 Phish Link Domains

### Purpose
Phish link domains are the domains KnowBe4 uses in URLs embedded within simulated phishing emails. These domains must be permitted in Mimecast to prevent automated link scanning from being recorded as a bot click in the campaign reports.


### Steps

1. **Review the Phish Link Domains Knowledge Base Article**  
   [Manage Phish Link Domains](https://support.knowbe4.com/hc/en-us/articles/360061705153-Manage-Phish-Link-Domains).

2. **Download the Phish Link Domains CSV File**  
   Download the CSV file that contains the current list of KnowBe4 phish link domains.

3. **Add Phish Link Domains to Mimecast URL Protection**  
   Add the domains from the CSV file as permitted URLs in Mimecast by following the instructions in the documentation below:  
   
   [Targeted Threat Protection - URL Protect - Managed URLs](https://mimecastsupport.zendesk.com/hc/en-us/sections/34522267804179-URL-Protect).

   

### Best Practice
Review and validate this domain list on a quarterly basis to ensure you are using the most up-to-date information. When new phish link domains are added, an announcement will be published in the KSAT console [release notes.](https://support.knowbe4.com/hc/en-us/articles/360015497494-In-Platform-Release-Notes) You can also track updates to phish link domains in the [KnowBe4 change log](https://support.knowbe4.com/hc/en-us/articles/115009454228-Security-Awareness-Training-Platform-KMSAT-Change-Log).


## 3. Identify and Investigate Bot Clicks

### Purpose
Distinguish between legitimate user clicks and automated bot clicks generated by security tools that scan phishing simulation emails.

### Understanding Bot Clicks

#### What Qualifies as a Click in KnowBe4?
A click is recorded when the unique tracking URL in a phishing simulation email is accessed. This access can be triggered by:
- A legitimate end user, or
- An automated security tool that scans or follows links in emails

#### What Is a Bot Click?
A bot click occurs when an automated security tool such as an email gateway, URL scanner, or safe links service accesses a phishing simulation link. These clicks originate from security appliance or cloud service IP addresses and result in bot clicks in campaign reporting

### Steps to Identify Bot Clicks

1. **Access Campaign Results**
   - In the KnowBe4 console, navigate to **PHISHING → Campaigns**
   - Select the campaign you want to review

2. **Download the Failures Report**
   - Click **Download Failures** to retrieve the detailed campaign report
   - This report includes all recorded click events

3. **Analyze and Investigate Click IP Addresses**
   - Locate the **IP Address** column in the report
   - Review IPs associated with click events
   - Identify patterns that indicate non-user activity (for example, data center IP ranges)
   - Use tools such as **IPInfo.io** to research unfamiliar IP addresses
   - Pay particular attention to IPs associated with:
     - Microsoft Azure / Microsoft 365 services
     - Cloud-based security platforms
     - Email gateway providers
     - Internal security appliances

### Next Steps
IP addresses confirmed to be sources of automated bot clicks should be documented and used in the ignored IP range configuration described in the following section.


## 4. Configure Ignored IP Ranges for Bot Clicks

### Purpose
Exclude known Mimecast or Defender for Microsoft 365 IP addresses from KnowBe4 click tracking to eliminate bot clicks.

### Steps

1. **Compile a List of Bot Click IP Addresses**
   - Using the analysis completed in Section 3, compile a list of IP addresses or IP ranges responsible for bot clicks
   - Document the source and associated service for each IP range (for example, Mimecast, Microsoft Defender, or other security tools)

2. **Review the KnowBe4 Ignore IP Range Guide**
   - Review the KnowBe4 support documentation:  
     https://support.knowbe4.com/hc/en-us/articles/ignore-ip-range
   - Navigate to the IP ignore configuration section in the KnowBe4 console

3. **Add IP Addresses or Ranges**
   - Enter the identified IP addresses or CIDR ranges
   - Use the broadest range that safely excludes automated security tools without excluding legitimate end-user traffic
   - Common formats include:
     - Single IP: `192.168.1.100`
     - CIDR range: `192.168.1.0/24`
     - IP range: `192.168.1.100-192.168.1.200`

> ⚠️ **Caution**  
> Overly broad IP exclusions can suppress legitimate user clicks and invalidate campaign metrics. Always verify IP ownership and use the narrowest scope necessary to exclude automated scanning activity.


### Best Practice
Review bot click activity on a quarterly basis to identify new automated sources and ensure ignored IP ranges remain accurate and appropriate.


## 5. Configure Defender for Microsoft 365 to Prevent Bot Clicks

### Purpose
Configure Microsoft 365 email security to properly handle KnowBe4 simulations without triggering automated link clicking or blocking legitimate training emails.

### Prerequisites
This section applies only if your organization uses **Microsoft 365** for email with **Microsoft Defender for Office 365** enabled.

### Why This Matters

Microsoft Defender can automatically click links in emails as part of its threat scanning process. When this occurs during a KnowBe4 phishing simulation, the activity can be recorded as a bot click in campaign reporting. Proper configuration ensures that phishing simulations are delivered as intended while preventing automated link scanning from generating bot clicks.


### Steps

1. **Access Advanced Delivery Settings**
   - Log into [Microsoft 365 Defender Portal](https://security.microsoft.com)
   - Navigate to: **Email & Collaboration → Policies & Rules → Threat Policies → Advanced Delivery**

2. **Configure Phishing Simulation Settings**
   - Add KnowBe4 as a trusted phishing simulation platform
   - Follow Microsoft's documentation for [configuring third-party phishing simulations](https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/configure-advanced-delivery)

3. **Add Simulation URLs**
   - Use the domain list gathered in **Step 2**
   - Extract unique values from the **"Root Domain"** column of the CSV file
   - Enter domains in wildcard format: `*.example.com` the wildcard approach provides resilience against future subdomain changes

4. **Configure Sender Domains/Addresses**
   - Add KnowBe4's sending domains and IP addresses (from Step 1)
   - This ensures simulation emails bypass Safe Links and Safe Attachments scanning



## Contributing

Feedback and contributions are welcome. Feel free to open an issue or submit a pull request with suggestions or improvements.


## License

This documentation is licensed under the MIT License and is provided **as-is**, without warranty of any kind, express or implied. The MIT License applies to all written content in this repository.


## Versioning

**Version:** 1.0  
**Last Updated:** 2026-02-07  

This document follows simple versioning to track substantive content changes.
