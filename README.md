# Cybersecurity Repository

A centralized collection of cybersecurity vulnerability reports, proof-of-concept documentation, reconnaissance notes, assessment artifacts, and domain-specific testing directories.

## Overview

This repository contains practical security research materials, including findings for web application vulnerabilities, authentication weaknesses, injection flaws, misconfigurations, reconnaissance procedures, and supporting HTML proof-of-concept files.

The primary repository language is HTML, while most reports and presentations are stored as PDF, DOCX, PPTX, or text files. Several top-level directories contain domain or project-specific security assessment resources.

> Use all techniques and materials only against systems you own or are explicitly authorized to test.

## Repository Structure

```text
cybersecurity/
├── README.md
│
├── Vulnerability Reports
│   ├── CSRF VULNERABILITY. - Copy.pdf
│   ├── CSRF VULNERABILITY..pdf
│   ├── DOM XSS.pdf
│   ├── Stored Cross-Site Scripting (XSS).pdf
│   ├── POC FOR REFLECTING.pdf
│   ├── SQL INJECTION AUTH.pdf
│   ├── XMLRPC.pdf
│   ├── Parameter Tampering.pdf
│   ├── security misconfiguration.pdf
│   ├── csp missing tg health care.pdf
│   ├── hardcoded key and method tg health care.pdf
│   ├── No Rate limiting_twsearbuds.com_ - Copy.pdf
│   ├── No Rate limiting_twsearbuds.com_.pdf
│   ├── IDOR_movember.com_ - Copy.pdf
│   ├── IDOR_movember.com_.pdf
│   ├── otp_bypass_thedermaco.com.pdf
│   ├── about the cookies..pdf
│   └── clickjacking (1).pdf
│
├── Reconnaissance and Methodology
│   ├── Recon for any domain notes - Copy.pdf
│   ├── Recon for any domain notes.pdf
│   ├── recon.2.pdf
│   ├── recon on the_theordinary.com_ domain (1).docx
│   ├── insipreuplift.com domain.pdf
│   ├── ip.text
│   └── Email_bypass.pdf
│
├── Injection and Email Security
│   ├── Html injection for the domain campusshoes..pdf
│   ├── HOST HEADER EMAIL INJECTION_INSIPREUPLIFT.COM_ - Copy.pdf
│   ├── HOST HEADER EMAIL INJECTION_INSIPREUPLIFT.COM_.pdf
│   └── Email_bypass.pdf
│
├── Assessment Lists and Tasks
│   ├── SodaPDF-converted-Vulnerabilities_list-converted_240924_195912.pdf
│   ├── Task 1.pdf
│   └── task 2.docx
│
├── Presentation Materials
│   ├── The scanner that stolen the keys.pdf
│   └── The scanner that stolen the keys.pptx
│
├── HTML and Images
│   ├── wing.html
│   └── rednek.jpg
│
└── Domain-Specific Assessment Directories
    ├── ampm/
    ├── ayurblends/
    ├── beingpainfree/
    ├── carrierping/
    ├── cherryvend/
    ├── crafttatva.com/
    ├── gioia.in/
    ├── hydstay/
    ├── ijor/
    ├── ikkatdoor.com/
    ├── isharya.com/
    ├── karmoicrafts.com - Copy/
    ├── karmoicrafts.com/
    ├── katansi.com/
    ├── kinkolabs.co/
    ├── ltfoods/
    ├── markety.ai/
    ├── mianzi.in/
    ├── miduty.in/
    ├── muhurth/
    ├── mycarrierai.in/
    ├── mytabi.in/
    ├── ourdve.com/
    ├── papadontpreach/
    ├── perona.com/
    ├── pushbutton/
    ├── quixy.com/
    ├── sanhi/
    ├── shopdrawn/
    ├── sva/
    ├── thebetterhome/
    ├── turnblack.in/
    ├── uddstudio.com/
    └── wingreensworld/
```

## Main Content Categories

| Category | Examples | Purpose |
|---|---|---|
| Cross-Site Request Forgery | CSRF report PDFs | Document request-forgery findings and proof of concept |
| Cross-Site Scripting | DOM XSS and Stored XSS reports | Record script injection findings and affected components |
| SQL and HTML Injection | SQL injection and HTML injection reports | Capture database and HTML injection testing evidence |
| Authentication and Authorization | OTP bypass, IDOR, and parameter tampering reports | Document access-control and authentication weaknesses |
| Reconnaissance | Recon notes and domain reports | Explain discovery and information-gathering workflows |
| Headers and Protocols | Host-header, XML-RPC, and CSP reports | Record server configuration and protocol findings |
| Rate Limiting | TwsEarbuds reports | Demonstrate missing request-rate controls |
| Cookies and Sessions | Cookie notes | Explain session, cookie, and browser behavior |
| Security Assessments | Task documents and vulnerability lists | Organize broader assessments and assignments |
| Presentation Material | PDF and PPTX files | Provide summarized or visual explanations |

## File Types

- **PDF** — Vulnerability reports, proofs of concept, and recon documentation
- **PPTX** — Presentation slides
- **DOCX** — Assessment and recon documents
- **HTML** — Browser-based examples or proof-of-concept content
- **TXT** — Supporting notes and technical information
- **JPG** — Supporting evidence or reference images

## Domain-Specific Organization

The directories represent different target domains or assessment projects. They should contain their own evidence, scripts, screenshots, captured data, or supporting HTML files. Because the directory contents vary by project, preserve the following naming convention when adding new work:

```text
domain-or-project/
├── evidence/
│   ├── screenshots/
│   ├── requests/
│   └── responses/
├── findings/
│   └── vulnerability-report.pdf
├── poc/
│   └── proof-of-concept.html
├── notes/
│   └── assessment-notes.md
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/dineshannem/cybersecurity.git
   ```

2. Change into the project directory:

   ```bash
   cd cybersecurity
   ```

3. Browse PDF, DOCX, PPTX, and text documents with an appropriate local application.

4. Open `wing.html` or any other HTML proof of concept in a browser only in an authorized test environment.

## Contributing

Contributions should include enough context for others to understand and reproduce the finding responsibly.

- Add clear vulnerability names and affected components
- Include an environment or scope description
- Document the impact and relevant security risk
- Add sanitized evidence when applicable
- Remove credentials, tokens, personal data, and client-sensitive information
- Use descriptive file names
- Prefer Markdown for new written notes

## Responsible Use

This repository is intended for authorized security learning and defensive research. Do not use the findings, proofs of concept, or techniques against systems without explicit written permission.

## License

No license has been specified. Review repository owners before reusing or distributing its content.
