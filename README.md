# 🛡️ Ethical Hacking Internship — Penetration Testing

### EdVyro | Task 4 — Vidyanta Notice Board

<p align="center">
  <strong>Learn • Practise • Analyse • Secure</strong>
</p>

A practical cybersecurity project focused on identifying web application vulnerabilities, evaluating security risks, implementing selected remediations, and performing security retesting in an isolated local laboratory.

---

## 📌 Project Overview

This repository contains my work for **Task 4 — Penetration Testing**, as part of the EdVyro Ethical Hacking Internship.

The project uses the fictional **Vidyanta Notice Board**, a deliberately vulnerable Node.js and Express web application designed for cybersecurity education and practical security assessment.

The assessment follows a structured penetration testing workflow:

1. Understand the target application and authorized testing scope.
2. Review the application's attack surface.
3. Identify and document security vulnerabilities.
4. Evaluate findings and their potential impact.
5. Implement selected security remediations.
6. Perform regression testing and vulnerability retesting.
7. Prepare technical documentation and supporting evidence.

The purpose of this project is to demonstrate practical learning, responsible security testing, and a documented approach to improving application security.

## 🎯 Project Objectives

- Conduct a structured web application security assessment.
- Identify authentication and authorization weaknesses.
- Examine session management and access control.
- Investigate input validation and file handling issues.
- Document vulnerabilities with supporting evidence.
- Apply selected security fixes.
- Verify remediation through retesting.
- Maintain professional penetration testing documentation.

## 🧪 Testing Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Target Application | Vidyanta Notice Board |
| Application Framework | Node.js / Express |
| Target Host | `127.0.0.1` |
| Target Port | `4871` |
| Testing Environment | Isolated Local Lab |
| Version Control | Git / GitHub |

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Local service identification |
| Burp Suite Community | Web application security testing |
| Firefox | Browser-based assessment |
| curl | HTTP request inspection |
| Node.js | Application runtime |
| npm | Dependency and test management |
| Python | Evidence processing and documentation |
| Git | Version control |
| GitHub | Project documentation and submission |

## 🔍 Vulnerability Assessment Summary

The assessment documented **16 security findings**.

| Severity | Number of Findings |
|---|---:|
| 🔴 High | 3 |
| 🟠 Medium | 13 |
| Critical | 0 |
| Low | 0 |
| **Total** | **16** |

The assessment covered multiple web application security areas, including:

- Authentication and session management
- Broken access control
- Mass assignment and privilege escalation
- Input validation and output encoding
- Path traversal
- Open redirects
- Security misconfiguration
- Cross-origin resource sharing (CORS)
- Sensitive information exposure

Detailed finding descriptions, risk assessments, and supporting evidence are available in the final report and workbook.

## 🔧 Remediation & Retesting

Selected vulnerabilities were addressed during Task 4.

| Finding | Description | Status |
|---|---|---|
| F-04 | Session Cookie Security | Partially Remediated |
| F-05 | Client-Controlled Session Identity | Remediated |
| F-11 | Path Traversal | Remediated |
| F-07 | Mass Assignment / Privilege Escalation | Unresolved |
| F-16 | Debug Configuration Exposure | Unresolved |

### Verification Results

- F-05: Supplied regression tests passed.
- F-11: Supplied path traversal retest passed.
- F-04: Cookie security improved; HTTPS Secure behavior was not independently verified.
- Final smoke and regression tests: **14/14 passed**.
- F-07 and F-16 remain unresolved.
- Other original findings were not retested during Task 4.

These results apply to the documented test cases and local practice environment. They do not represent a complete security certification.

## 📂 Repository Structure

```text
edvyro-ethical-hacking-project-4/
│
├── src/
│   ├── app.js
│   ├── data.js
│   └── views.js
│
├── public/
├── uploads/
├── vendor/
│
├── test/
│   ├── smoke.test.js
│   └── retest.example.test.js
│
├── submission/
│   ├── pentest-report-final.pdf
│   ├── pentest-report-final.docx
│   ├── report-workbook.xlsx
│   ├── README.md
│   └── evidence/
│       ├── Task 4 evidence
│       └── task-3/
│           └── F-01.txt to F-16.txt
│
├── package.json
├── package-lock.json
└── README.md
```

## 📑 Project Deliverables

The `submission/` directory contains:

| Deliverable | Format |
|---|---|
| Final Penetration Testing Report | PDF |
| Editable Penetration Testing Report | DOCX |
| Findings & Remediation Workbook | XLSX |
| Task 4 Testing Evidence | TXT |
| Task 3 Supporting Evidence | TXT |

## 📈 Learning Outcomes

Through this project, I developed practical experience in:

- Web application penetration testing
- Vulnerability identification and analysis
- Authentication and session security
- Access control assessment
- Secure coding and remediation
- Regression testing and retesting
- Technical evidence collection
- Professional security reporting
- Responsible and authorized cybersecurity practice

## 🔐 Scope & Ethical Disclaimer

This project was conducted exclusively against an authorized, fictional practice application running in an isolated local environment.

**Authorized target:** `127.0.0.1:4871`

- No external systems were targeted.
- No public networks were scanned.
- No production applications were tested.
- No real user accounts or personal records were involved.

The practice application is intentionally vulnerable and must not be deployed publicly or exposed to external networks.

All testing activities must be performed only on systems for which explicit authorization has been obtained.

---

## 👨‍💻 Project Information

**Program:** EdVyro Ethical Hacking Internship  
**Task:** Task 4 — Penetration Testing  
**Project:** Vidyanta Notice Board  
**Domain:** Cybersecurity / Web Application Security

---

<p align="center">
  <strong>LEARN BY DOING.</strong><br>
  Ethical Hacking • Practical Security • Continuous Learning
</p>
