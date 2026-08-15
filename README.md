# AgentTesla Phishing Email Analysis

This project analyzes a suspicious procurement-themed email associated with an **AgentTesla phishing campaign**. The analysis focuses on email headers, spoofing indicators, social engineering techniques, and the malicious attachment identified in the message. 

## Table of Contents

* Project Overview
* Network Topology
* Tools and Technologies
* Configuration Steps
* Results and Findings
* Author

## Project Overview

The purpose of this project was to perform a security analysis of a suspicious email titled **"PURCHASE QUOTATION"** and identify indicators associated with phishing, email spoofing, and malware delivery.

The investigation examined:

* **Sender and Reply-To information**
* **Originating IP address**
* **SPF, DKIM, and DMARC results**
* **Mail relay information**
* **Spoofing indicators**
* **Social engineering techniques**
* **Suspicious wording and grammar**
* **Malicious attachments**

The analyzed email originated from `94.141.120.32` and recorded an **SPF softfail**, with **no DKIM signature** and **no DMARC policy**. 

## Network Topology

The source document does not provide a network topology diagram or detailed internal network architecture.

The documented email flow was:

`94.141.120.32` → `Recipient's Email Server`

The analysis identified a **single relay hop from an unrecognized IP address**, which was considered suspicious because it appeared to bypass standard corporate mail infrastructure. 

## Tools and Technologies

* **Email Header Analysis**
* **SPF** — Sender Policy Framework
* **DKIM** — DomainKeys Identified Mail
* **DMARC** — Domain-based Message Authentication, Reporting and Conformance
* **Email Metadata Analysis**
* **Social Engineering Analysis**
* **Malicious Attachment Analysis**
* **Base64/UTF-8 encoded sender information**
* **Email server and relay analysis**
* Malicious attachment: `TECHNICAL SPECIFICATIONS.TAR`

## Configuration Steps

1. Identify and collect the suspicious email titled **"PURCHASE QUOTATION"**.
2. Examine the sender email address: `sertan@acronas.com.tr`.
3. Examine the **Reply-To** and **Return-Path** addresses.
4. Identify the originating IP address: `94.141.120.32`.
5. Analyze the **SPF, DKIM, and DMARC** authentication results.
6. Examine the mail relay chain and identify the route from the originating IP to the recipient's email server.
7. Investigate potential spoofing indicators, including the SPF softfail, missing DKIM signature, and absence of a DMARC policy.
8. Analyze the sender display name encoding and timezone information for additional inconsistencies.
9. Examine the email content for **social engineering techniques**.
10. Identify the use of **supplier/vendor impersonation** as the primary social engineering technique.
11. Review the email wording and grammar for signs of malicious or templated communication.
12. Inspect the email attachment and identify `TECHNICAL SPECIFICATIONS.TAR` as a suspicious file.
13. Assess the attachment's potential role in delivering malware associated with the **AgentTesla** campaign. 

## Results and Findings

The investigation identified several indicators that strongly suggested the email was malicious:

* **SPF softfail:** The originating IP `94.141.120.32` was not authorized to send email on behalf of `acronas.com.tr`.
* **Missing DKIM:** The email lacked cryptographic authentication through DKIM.
* **No DMARC policy:** The domain did not have a DMARC policy protecting against spoofing and impersonation.
* **Suspicious mail routing:** The message contained a single relay hop from an unrecognized IP.
* **Encoded sender display name:** The sender display name was encoded using Base64 UTF-8, which was identified as a potential filtering-evasion technique.
* **Timezone inconsistency:** The email indicated UTC-8, while the organization was identified as operating in UTC+3.
* **Supplier/vendor impersonation:** The attacker used a business procurement scenario to make the email appear legitimate.
* **Poor grammar:** Examples included `"Dea Sir,"`, `"Provide your quotation for attached Equipment,"` and `"We plan the purchase the equipment"`.
* **Generic content:** The email lacked specific project context and appeared to use a templated business inquiry.
* **Malicious attachment:** The email contained `TECHNICAL SPECIFICATIONS.TAR` with Content-Type `application/x-tar`.
* **No malicious link:** The investigation found no malicious URL in the email; the suspected malicious payload was delivered through the attachment.  

Overall, the findings were consistent with a **phishing-based malware delivery attempt involving AgentTesla**, using supplier impersonation and a seemingly legitimate procurement request to encourage the recipient to interact with the malicious attachment.

## Author

**Paul John Oluwasegun**

* **Cohort:** Karatu 2025 Semester
* **Project Date:** 31 May 2026
* **Student ID:** ALT/SOE/025/3639
* **Email:** pjohn4248@gmail.com

