# Automated OSINT Evidence Compiler

## The Problem
Digital scams are happening a lot more, and the victim needs to report the malicious actor. However, cybercrime reporting requires obtaining information about the scammer that isn't as easy for just anyone to obtain. The data required to report includes: IP addresses, ASN ownership, passive DNS history, and registrar details.

## The Solution
A localized, automated open-source intelligence collection program that processes the Indicators of Compromise such as a phishing email, burner phone number, or a malicious URL. The program takes this information and does a deep dive on all the available information via OSINT and compiles it into a clean, standardized Markdown file along with a PDF report ready to submit to cyber authorities and service providers.

## Core Features
* **Multi-Vector Ingestion:** Accepts raw email headers, URLs, cryptocurrency wallet addresses, or phone numbers as the data.
* **Automated Intelligence:** Automates passive DNS, WHOIS records, BGP/ASN databases, and public breach registries to obtain scammer's information..
* **Standardized Evidence Generation:** Outputs documents in PDF and Markdown formats, structured to satisfy the requirements of national cybercrime agencies.
* **Abuse Desk Routing:** Identifies the hosting provider or domain registrar and extracts the contact information for reporting.

## Technical Architecture

### 1. Asynchronous OSINT Pipeline
* **Concurrent Scraping:** Utilizes an asynchronous model to simultaneously communicate with multiple public APIs (e.g., Shodan, VirusTotal, crt.sh, WhoisXML) without blocking, returning a complete profile in seconds.
* **Header & Metadata Extraction:** Parses raw `.eml` files or text blocks to extract X-Originating-IPs, Return-Paths, and DKIM/SPF alignment failures to trace the true origin of spoofed communications.

### 2. Local-First Data Processing
* **Victim Privacy:** All processing, parsing, and report generation happens locally on the host machine. The tool never sends the victim's personal data or the context of the scam to a server.
* **API Key Management:** Allows users to input their own free-tier API keys for various OSINT services, keeping the tool free of subscription bottlenecks and rate-limiting.

### 3. Report Rendering Engine
* **Templated Output:** Uses a templating engine (like Jinja2) to dynamically map the JSON data into human-readable Markdown.
* **PDF Compilation:** Converts the Markdown into a cleanly formatted PDF, complete with an evidence summary, infrastructure graphs, and actionable next steps.

## Example Workflow
1. **Input:** User pastes the raw headers of a cryptocurrency investment scam email into the CLI or UI.
2. **Execution:** The engine extracts the originating IP (`198.51.100.43`) and a malicious URL found in the body.
3. **Enrichment:** It runs WHOIS (finding a recently registered domain), reverse DNS (finding other associated scam domains), and BGP data (identifying the hosting provider).
4. **Output:** A PDF is generated titled `Cyber_Incident_Report_20260820_BTC_Scam.pdf`, containing the technical breakdown, the registrar's abuse email, and the text needed to request a domain takedown.