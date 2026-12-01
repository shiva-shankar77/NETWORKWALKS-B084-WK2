# Week 2 – Project Module 1: Footprinting & Reconnaissance Attacks Using Kali Linux

## 📌 Project Overview

This project focuses on understanding and performing **Footprinting and Reconnaissance** using multiple Kali Linux tools.

Footprinting and reconnaissance are important initial phases of penetration testing. They help security professionals collect publicly available information about a target domain, identify its technologies, discover DNS records, and analyze its web infrastructure.

This module was completed as part of **Week 2 of my Cybersecurity Internship at Networkwalks (Batch B082)**.

## 🎯 Objectives

- Understand the fundamentals of footprinting and reconnaissance.
- Collect domain registration information using WHOIS.
- Identify website technologies using WhatWeb.
- Resolve domain names into IP addresses.
- Analyze HTTP response headers.
- Detect Web Application Firewalls (WAF).
- Enumerate DNS records using DNSRecon.

## 🛠️ Tools Used

| Tool       | Purpose                            |
| ---------- | ---------------------------------- |
| Kali Linux | Penetration testing environment    |
| WHOIS      | Domain registration information    |
| WhatWeb    | Web technology fingerprinting      |
| Nslookup   | DNS lookup and IP resolution       |
| cURL       | HTTP response header analysis      |
| Wafw00f    | Web Application Firewall detection |
| DNSRecon   | DNS record enumeration             |

## 🔍 Tasks Performed

### Task 1: WHOIS – Domain Registration Information

**Purpose:** Retrieve publicly available domain registration information.

**Command:**

```bash
whois example.com
```

**Information collected:**

- Domain registrar
- Registration and expiration dates
- Domain status
- Name servers
- Registrar information

### Task 2: WhatWeb – Website Technology Fingerprinting

**Purpose:** Identify technologies and services used by a website.

**Command:**

```bash
whatweb https://example.com
```

**Information identified:**

- Web server technologies
- CMS and frameworks
- JavaScript libraries
- HTTP-related technologies
- Server-side technologies (when detectable)

### Task 3: Nslookup – DNS Resolution

**Purpose:** Resolve a domain name into its associated IP address.

**Command:**

```bash
nslookup example.com
```

**Information collected:**

- Domain IP address
- DNS server used
- DNS resolution details

### Task 4: cURL – HTTP Response Header Analysis

**Purpose:** Retrieve HTTP response headers without downloading the complete webpage.

**Command:**

```bash
curl -I https://example.com
```

**Information analyzed:**

- HTTP status code
- Server information (if disclosed)
- Content-Type
- Cache-Control
- Security-related HTTP headers
- Redirect information

### Task 5: Wafw00f – Web Application Firewall Detection

**Purpose:** Identify whether a website is protected by a Web Application Firewall.

**Command:**

```bash
wafw00f https://example.com
```

**Information collected:**

- WAF detection status
- Identified WAF provider (if detectable)
- Additional detection information

**Note:** Failure to detect a WAF does not necessarily mean that a website has no firewall protection.

### Task 6: DNSRecon – DNS Enumeration

**Purpose:** Enumerate DNS records associated with a target domain.

**Command:**

```bash
dnsrecon -d example.com
```

**DNS records investigated:**

- A – IPv4 address
- AAAA – IPv6 address
- MX – Mail exchange records
- NS – Name server records
- TXT – Text records
- SOA – Start of Authority records
- CNAME – Canonical name records

## 📊 Results and Observations

The following information was investigated during the practical exercise:

| Task     | Expected Outcome               |
| -------- | ------------------------------ |
| WHOIS    | Domain registration details    |
| WhatWeb  | Website technology information |
| Nslookup | Domain-to-IP resolution        |
| cURL     | HTTP response headers          |
| Wafw00f  | WAF detection results          |
| DNSRecon | Available DNS records          |

*Actual findings and command outputs should be documented using screenshots from the practical lab.*

## 💡 Key Learnings

- Gained practical experience with reconnaissance techniques.
- Learned how to collect publicly available domain information.
- Understood DNS resolution and DNS record types.
- Explored website technology fingerprinting.
- Learned to analyze HTTP response headers.
- Understood the role of WAFs in web application security.
- Practiced using multiple reconnaissance tools in Kali Linux.

## 🏁 Conclusion

This project provided hands-on experience with different footprinting and reconnaissance tools available in Kali Linux.

I learned how security professionals gather information about a target's publicly exposed infrastructure before performing further security assessments.

These techniques form an essential foundation for ethical hacking, vulnerability assessment, and penetration testing.

## ⚠️ Disclaimer

This project was performed for educational purposes as part of cybersecurity training.

All reconnaissance activities should be conducted only against systems and domains for which explicit authorization has been obtained. Do not perform intrusive testing or unauthorized enumeration.

## 👨‍💻 Internship Information

- **Organization:** Networkwalks
- **Program:** Cybersecurity Internship
- **Batch:** B084
- **Week:** 2
- **Module:** Project Module 1
- **Topic:** Footprinting & Reconnaissance Attacks Using Multiple Kali Linux Tools

---

**Learning by Doing | Building Practical Cybersecurity Skills 🚀**
# NETWORKWALKS-B084-WK2
