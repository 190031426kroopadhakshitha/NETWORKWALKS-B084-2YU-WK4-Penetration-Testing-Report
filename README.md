# NETWORKWALKS-B084-2YU-WK4-Penetration-Testing-Report
1. Executive Summary

Networkwalks conducted a 5-day black-box penetration test against the web infrastructure of Mediroza General Hospital (https://www.medirozahospital.com), under written authorization from the client, as part of Batch B083's Week 4 engagement.

The assessment identified a Critical severity vulnerability: a publicly accessible, unauthenticated database backup file (mediroza_db_backup_2019.sql) exposing confidential internal records, including the salaries of 30 hospital staff members and the shareholding structure of 10 individuals/entities with ownership stakes in the hospital. This file was discovered as a direct consequence of a directory listing misconfiguration present across multiple server paths.

A username enumeration vulnerability was also identified on the Patient Portal login page, which confirmed the existence of a valid administrative account ("admin") through differing error messages for valid versus invalid usernames. However, the corresponding password was not recovered within the testing window, despite SQL injection testing, dictionary-based brute-force attacks (using multiple wordlists including a custom site-specific list), and manual testing. Consequently, the three confidential patient lab report PDFs — the primary objective of Milestone 1 — were not retrieved.

Notably, the application's access controls on the patient file-download mechanism (download.php) and the /patient/reports/ directory were found to be correctly enforced, consistently redirecting unauthenticated requests to the login page. This demonstrates that not all areas of the application share the same weaknesses, and is noted as a positive control.

Overall risk to the client is rated Critical, driven primarily by the exposed database backup, which represents a severe breach of employee and shareholder confidentiality with potential legal (POPIA/data protection) and reputational consequences.

2. Scope and Methodology

Target: https://www.medirozahospital.com
Engagement type: Black-box penetration test and vulnerability assessment
Authorization: Written authorization provided by Mediroza General Hospital via Networkwalks (confirmed in engagement brief)
Duration: 5 days

Rules of engagement:

Testing limited strictly to the target domain
No social engineering
No denial-of-service testing
No testing outside agreed scope

Tools used:

whatweb, curl — service and technology fingerprinting
gobuster — directory and file enumeration
Mozilla Firefox (manual testing, view-source inspection)
Burp Suite Community Edition (Proxy, Repeater, Intruder) — request interception, manipulation, and automated testing
Hydra — authentication brute-force testing
CeWL — custom wordlist generation from target content
searchsploit — known-vulnerability lookup for identified software

Methodology:

Passive and active reconnaissance (technology fingerprinting, directory enumeration)
Authentication mechanism analysis (both Staff and Patient Portal login forms)
Input handling testing (SQL injection attempts)
Exploitation of discovered misconfigurations
Evidence collection and documentation

Limitations:
The 5-day window did not permit exhaustive password brute-forcing against the Patient Portal account. "Mediroza CMS 1.4.2" is a bespoke/custom CMS with no publicly documented vulnerabilities (confirmed via searchsploit), meaning all testing was performed manually without benefit of known exploit code.

3. Findings and Proof of Exploitation
Finding 1: Directory Listing Enabled on Multiple Paths — Critical

Description: Directory indexing (autoindex) is enabled on at least three server paths: /staff/, /old/, and /patient/. This allows any unauthenticated visitor to browse the full contents of these directories rather than being blocked or shown a custom error page.

Proof of exploitation:

https://www.medirozahospital.com/staff/ returned a full directory listing showing login.php
https://www.medirozahospital.com/old/ returned a full directory listing showing mediroza_db_backup_2019.sql
https://www.medirozahospital.com/patient/ returned a full directory listing showing reports/, download.php, error_log, login.php, logout.php, and portal.php

This finding is the root cause that enabled Finding 2 below.

Finding 2: Publicly Accessible Database Backup Exposing Staff and Shareholder Data — Critical

Description: A MySQL database backup file, mediroza_db_backup_2019.sql (7KB), was found sitting in the publicly browsable /old/ directory with no access control whatsoever. The file was downloaded directly via a standard HTTP GET request, with no authentication required.

Contents of the exposed file:

A staff table containing full name, job title, department, email, phone number, national ID number, and exact monthly salary (ZAR) for 30 hospital employees (e.g., Dr. Rajesh Naidoo — Chief Pathologist — R138,000/month).
A shareholders table containing shareholder name, exact share percentage, number of shares held, and share class for 10 shareholders, including named individuals and corporate/trust entities (e.g., "Cedar Health Holdings (Pty) Ltd" — 15%, "Reddy Family Trust" — 11%).
The file's own header comment explicitly states: "WARNING: contains confidential staff and shareholder records."

Proof of exploitation: File downloaded and its full contents extracted via command line (cat, grep, sed), confirming both table structures and complete data dumps for both tables.

Impact: This single file fully satisfies an attacker's objective of extracting both employee salary data and shareholder ownership details without any authentication, privilege escalation, or exploitation of application logic — it required only knowledge of the exposed directory path. It also exposes national ID numbers, a serious personal data breach under data protection regulation (e.g., POPIA in South Africa).

Finding 3: Username Enumeration on Patient Portal Login — Medium

Description: The Patient Portal login form (/patient/login.php) returns a distinct error message depending on whether the submitted username exists in the system, allowing an attacker to enumerate valid usernames without needing a password.

Proof of exploitation:

Submitting username=test&password=test → response: "Username not found"
Submitting username=admin&password=wrongpass123 → response: "Incorrect password"

This behavior was confirmed via Burp Suite Repeater and verified at scale using Burp Intruder against a list of 10 common usernames, confirming "admin" as the only valid username among those tested.

Impact: While this does not grant direct access, it significantly narrows an attacker's effort by confirming which usernames are valid, making subsequent password-guessing attacks more efficient and more likely to succeed over time.

Finding 4: SQL Injection Testing — No Exploitable Vulnerability Found (Negative Finding)

Description: Both the Staff Portal (/staff/login.php) and Patient Portal (/patient/login.php) login forms were tested against classic SQL injection payloads in both the username and password fields, including:

' OR '1'='1'-- -
admin'-- -
' OR 1=1-- -
" OR "1"="1

Result: All payloads were rejected consistently, returning the application's standard "Invalid username or password" / "Incorrect password" / "Username not found" messages with no behavioral difference, indicating the login forms likely use parameterized queries or equivalent input sanitization.

Note: This is documented as a negative finding (control working correctly) for completeness, as the brief requested documentation of all testing performed, not only successful exploits.

Finding 5: Access Controls Correctly Enforced on Patient File Download Mechanism (Positive Control)

Description: The download.php script and portal.php script, both located in /patient/, were tested directly without an authenticated session.

Proof of testing:

curl -sI https://www.medirozahospital.com/patient/download.php → HTTP 302 redirect to login.php
curl -sI https://www.medirozahospital.com/patient/download.php?file=report1.pdf → HTTP 302 redirect to login.php (parameter tampering did not bypass the redirect)
curl -sI https://www.medirozahospital.com/patient/portal.php → HTTP 302 redirect to login.php
Direct file guesses against /patient/reports/ (e.g., report1.pdf, lab1.pdf) returned HTTP 403 Forbidden

Conclusion: Unlike the /old/ and /staff/ directories, access to patient report files is correctly gated behind authentication, and directory listing is disabled for /patient/reports/. This is a positive security control and is noted for contrast against Findings 1 and 2.

Finding 6 (Unresolved): Patient Portal Admin Account — Password Not Recovered

Description: Having confirmed "admin" as a valid Patient Portal username (Finding 3), extensive password-guessing was attempted but did not succeed within the testing window.

Methods attempted:

Manual testing of 10 common/weak passwords
Burp Intruder automated attack against the same 10-password list
Hydra brute-force using SecLists' 10k-most-common.txt (10,000 entries)
Hydra brute-force using SecLists' medical-devices.txt (domain-specific list)
A custom wordlist generated via CeWL by crawling the target site's own content

Result: No password was recovered. This is documented transparently as an incomplete objective, consistent with real-world engagements where not every account is compromised within a fixed assessment window.

4. Risk Rating
Finding	Risk Rating	Justification
Directory listing enabled	Critical	Directly led to exposure of a database backup containing highly sensitive PII and financial data; present on multiple paths
Exposed database backup	Critical	Unauthenticated access to national ID numbers, salaries, and shareholder data — severe privacy/compliance breach
Username enumeration	Medium	Does not grant direct access but materially aids credential-based attacks
SQL injection (not exploitable)	Informational	No vulnerability found; documented for completeness
Download/portal access control	Informational (Positive)	Correctly implemented control; no remediation needed
Unrecovered admin password	N/A	Testing limitation, not a vulnerability in itself
5. Recommendations and Remediation
Disable directory listing (autoindex) server-wide. Add Options -Indexes (Apache) or equivalent LiteSpeed configuration to every directory, with no exceptions, and verify via a follow-up scan.
Immediately remove /old/mediroza_db_backup_2019.sql from the public web root. Database backups must never be stored inside a web-servable directory. Store backups outside the webroot, encrypted at rest, with access restricted to authorized personnel only.
Rotate any credentials or sensitive identifiers that may have been present in the exposed backup, and notify affected staff and shareholders in line with data protection obligations, given the exposure of national ID numbers and financial data.
Fix the username enumeration vulnerability by returning an identical, generic error message (e.g., "Invalid username or password") regardless of whether the username exists.
Implement account lockout / rate-limiting on both login forms after a small number of failed attempts, to slow down brute-force attacks regardless of wordlist used.
Conduct a full audit of all server directories for other potentially exposed backup, log, or configuration files, given the pattern of misconfiguration found during this engagement.
Maintain current access controls on download.php, portal.php, and the /patient/reports/ directory, as these were found to be functioning correctly.
