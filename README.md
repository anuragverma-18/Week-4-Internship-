# 🏥 Mediroza Hospital — Web Application Penetration Test

> Final-week internship project — **Networkwalks Academy**
> A full black-box penetration test against a simulated hospital web application, chaining a single input-validation flaw into a complete breach of patient, staff, and corporate data.

![Status](https://img.shields.io/badge/engagement-completed-success)
![Scope](https://img.shields.io/badge/scope-black--box-blue)
![Risk](https://img.shields.io/badge/overall%20risk-CRITICAL-red)

---

## 📋 Overview

| | |
|---|---|
| **Client** | Mediroza General Hospital |
| **Target** | `https://medirozahospital.com` |
| **Engagement Type** | Full Black-Box Penetration Test |
| **Duration** | 5 Days |
| **Authorisation** | Written permission granted by client |
| **Prepared By** | Anurag Verma — Cybersecurity Intern, Networkwalks Academy |
| **Classification** | Confidential — Authorised Personnel Only |
| **LinkedIn** | [linkedin.com/in/anurag-verma-5469963a0](https://www.linkedin.com/in/anurag-verma-5469963a0/) |
| **GitHub** | [github.com/anuragverma-18](https://github.com/anuragverma-18) |

> ⚠️ This repository documents a **controlled, authorised, educational engagement**. All screenshots have redacted or blurred confidential data (passwords, patient identities, financial figures). No technique shown here should be used against any system without explicit written permission from its owner.

![Report cover page](<img width="1381" height="1139" alt="Penetration Testing Report Cover" src="https://github.com/user-attachments/assets/6fa29cc3-c36a-410f-8e37-2deaefbaf6d2" />

---

## 🎯 Objective

Identify exploitable vulnerabilities in the hospital's public-facing web infrastructure, demonstrate real impact through controlled exploitation, and deliver a professional report with risk ratings and remediation guidance — structured around four milestones:

| Milestone | Goal |
|---|---|
| **M1** | Gain initial access — retrieve 3 confidential PDF lab reports |
| **M2** | Crack the encryption protecting all 3 retrieved files |
| **M3** | Identify a further critical data exposure on the server |
| **M4** | Deliver a full professional penetration testing report |

---

## 🧰 Tools Used

![Tools used](<img width="872" height="467" alt="Tools" src="https://github.com/user-attachments/assets/da87b88d-375b-498f-8b5d-6e34833e800e" />


| Tool | Purpose |
|---|---|
| **Burp Suite (Community)** | Intercepting proxy — inspect, modify and replay HTTP requests |
| **Browser DevTools** | Page source review, request/response inspection |
| **John the Ripper / Johnny (GUI)** | Dictionary attacks against extracted PDF password hashes |
| **pdf2john / exiftool** | Hash extraction from protected PDFs; post-decryption metadata inspection |
| **Networkwalks Password Cracker** | Supplementary dictionary attack tool |
| **rockyou.txt** | Standard leaked-password wordlist |

---

## 🔍 Methodology

1. **Reconnaissance** — manually mapped the site, distinguishing static (`.html`) pages from dynamic (`.php`) ones that actually process input.
2. **Vulnerability Identification** — systematically tested how the Patient and Staff login forms handled malformed input.
3. **Exploitation** — incrementally built and tested payloads, observing exact server responses at every step rather than guessing blindly.
4. **Post-Exploitation Analysis** — reviewed retrieved files' metadata for anything pointing to further exposure.

---

## 🚩 Findings

### M1 — SQL Injection → Authentication Bypass
**Risk: 🔴 Critical**

Submitting a single apostrophe in the Patient Portal username field returned a raw MySQL syntax error — confirming unsanitised input was being concatenated directly into the login query.

![Burp Suite capturing the login request/response](<img width="933" height="897" alt="burpsuite" src="https://github.com/user-attachments/assets/2d4c19ad-ea38-43b2-af94-aa678e45e6fc" />


After iterating through several payload variants (boolean tautologies, inline comments, quote-balancing), authentication was bypassed entirely using:

```
Username: admin' -- 
Password: (blank)
```

The `-- ` comments out the rest of the query — including the password check — so the database authenticates on username alone. Server responded `302 Found → portal.php`.

```sql
SELECT * FROM users WHERE username = 'admin' --  ' AND password = ''
```

Once inside, the portal exposed three password-protected lab report PDFs:

![Patient portal showing 3 encrypted lab reports](<img width="946" height="649" alt="Patient_reports" src="https://github.com/user-attachments/assets/633bcaed-69aa-4bf5-bb46-4751b9145163" />
![Uploading Patient_reports.png…]()


---

### M2 — Weak PDF Encryption Passwords
**Risk: 🟠 High**

All three PDFs used standard 128-bit PDF encryption, but each was protected with a weak, dictionary-crackable password. Hashes were extracted via `pdf2john` and cracked using John the Ripper / Johnny and a supplementary cracking tool, using `rockyou.txt` as the dictionary source.

![PDF password successfully cracked](<img width="1090" height="645" alt="psswd_cracked" src="https://github.com/user-attachments/assets/cb9bc5d4-53c4-47a9-a0e3-ac37f6209495" />

![M2 findings table from report]<img width="857" height="347" alt="key_findings" src="https://github.com/user-attachments/assets/1ea01403-f6fb-4da6-b055-84eaa07af55b" />

No two files shared a password, and no rate-limiting was encountered — confirming the control exists on paper but offers negligible real-world protection.

---

### M3 — Critical Data Exposure via Metadata Trail
**Risk: 🔴 Critical**

Inspecting the decrypted PDFs' metadata with `exiftool` revealed an internal comment never meant to be patient-facing:

```
Comments: DB backup moved to /old before site migration, do not delete
```

Following that lead directly to the live server uncovered an **unauthenticated, publicly browsable directory** containing a full legacy database backup:

```
GET https://medirozahospital.com/old/
→ Index of /old/
→ mediroza_db_backup_2019.sql   (7 KB, no authentication required)
```

The dump contained complete `staff` (names, job titles, salaries, national IDs) and `shareholders` (names, equity stakes) tables — a single forgotten file exposing the hospital's entire payroll and ownership structure.

---

## 📊 Risk Rating Summary

![Risk ratings](<img width="852" height="537" alt="risk_ratings" src="https://github.com/user-attachments/assets/91add949-970f-4df7-af42-aa50abcbe7c4" />


| # | Finding | Risk |
|---|---|---|
| 1 | SQL Injection — authentication bypass | 🔴 Critical |
| 2 | Weak PDF passwords on patient reports | 🟠 High |
| 3 | Sensitive metadata disclosure in patient PDFs | 🟡 Medium |
| 4 | Publicly exposed legacy database backup | 🔴 Critical |

---

## 🛠️ Key Recommendations

- Rewrite all SQL queries using **parameterised queries / prepared statements** — never concatenate user input.
- Disable verbose database error messages in production.
- Enforce strong, randomly generated passwords on any auto-protected documents.
- Strip metadata from patient-facing files before release.
- Remove `/old/`, disable directory listing site-wide, and store backups outside the public web root.

Full details, proof-of-exploitation, and the complete remediation plan are in the final report:

---

## 🔒 Disclaimer

This project was conducted in a controlled, educational environment with explicit written authorisation from the (simulated) client, as part of a Networkwalks Academy internship. All passwords, patient identities, employee records, and financial figures shown in this repository and the accompanying report have been redacted or blurred. These techniques must never be applied to any system without explicit written permission from its owner.

---

## 👨‍💻 Author

**Anurag Verma**
Cybersecurity Intern — Networkwalks Academy

🔗 [LinkedIn](https://www.linkedin.com/in/anurag-verma-5469963a0/) · [GitHub](https://github.com/anuragverma-18)

