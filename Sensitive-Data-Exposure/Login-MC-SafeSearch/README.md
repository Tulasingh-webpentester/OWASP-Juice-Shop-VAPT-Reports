# OWASP Juice Shop – Login MC SafeSearch

**Web Application Security Assessment | VAPT Lab Report**

[📄 View / Download Full VAPT Report (PDF)](./Login-MC-SafeSearch-Report.pdf)

---

## 1. Assessment Overview

| Field | Details |
|---|---|
| Application | OWASP Juice Shop |
| Challenge | Login MC SafeSearch |
| Vulnerability Category | Sensitive Data Exposure |
| Security Concept | OSINT-Based Credential Discovery |
| Target | `http://127.0.0.1:3000/#/login` |
| Authentication Endpoint | `POST /rest/user/login` |
| Assessment Type | Web Application Security Testing |
| Testing Environment | Localhost / Controlled Lab |
| Tools Used | Browser, OSINT Research |
| Difficulty | Beginner |
| Result | Successfully Solved |

## 2. Executive Summary

The Login MC SafeSearch challenge demonstrates how publicly available information can help attackers discover predictable passwords and compromise user accounts.

During the assessment, a product review was examined, revealing the email address associated with MC SafeSearch. OSINT research was then conducted using publicly available information related to the user and the music video "Protect Ya' Passwordz".

The research revealed a password pattern based on the user's pet name and a predictable character substitution. The discovered credentials were successfully validated in the controlled OWASP Juice Shop environment.

This assessment highlights the security risks associated with predictable passwords and publicly exposed personal information.

## 3. Assessment Objective

The primary objectives were:

- Identify publicly available information associated with the target user.
- Understand how OSINT can assist in credential discovery.
- Analyze the password pattern disclosed through public information.
- Validate the discovered credentials without SQL Injection or authentication bypass.
- Evaluate potential account security risks.
- Recommend appropriate security controls.

## 4. Testing Methodology

**Step 1 – Product Review Inspection**

- Accessed the OWASP Juice Shop application.
- Inspected publicly accessible product reviews.
- Identified the email address associated with MC SafeSearch.

**Step 2 – OSINT Research**

- Conducted OSINT research on MC SafeSearch.
- Identified the music video titled "Protect Ya' Passwordz".
- Analyzed publicly available information to understand the disclosed password pattern.

**Step 3 – Password Pattern Analysis**

- Identified the reference to the user's pet name.
- Analyzed the character substitution pattern described in the media.
- Derived the candidate password for controlled lab validation.

**Step 4 – Credential Validation**

- Navigated to the application login page.
- Entered the discovered email address and candidate password.
- Successfully authenticated to the account in the lab environment.

**Step 5 – Challenge Verification**

- Accessed the OWASP Juice Shop Score Board.
- Confirmed successful completion of the Login MC SafeSearch challenge.

## 5. Technical Analysis

| Parameter | Description |
|---|---|
| Vulnerability | Predictable Password / Credential Exposure |
| Affected Component | User Authentication |
| Information Source | Product Review and Public Media |
| Discovery Technique | Open Source Intelligence (OSINT) |
| Authentication Endpoint | `POST /rest/user/login` |
| Root Cause | Predictable password pattern derived from public information |
| Validation | Successful authentication in the controlled lab |

### Technical Explanation

OSINT involves collecting and analyzing information that is publicly available.

In this challenge, information from a product review and publicly accessible media provided clues about the target user's password pattern.

Predictable personal references, such as pet names, combined with simple character substitutions, can make passwords easier to guess.

The successful authentication demonstrated that publicly available personal information can contribute to account compromise when weak password practices are used.

## 6. Security Impact

Potential security consequences include:

- **Account Takeover:** An attacker may gain unauthorized access to the affected account.
- **Privacy Breach:** Personal information and account-accessible data may be exposed.
- **Order History Exposure:** Sensitive purchase or transaction information may become accessible.
- **Identity Misuse:** A compromised account may be misused to impersonate its legitimate owner.
- **Credential Reuse Risks:** Similar password patterns may expose other accounts if reused.

**Impact Assessment:** The actual severity depends on the account's privileges, accessible information, and available application functionality.

## 7. Root Cause

The primary security weaknesses identified were:

- **Predictable Password Pattern:** The password was based on personal information and a simple character substitution.
- **Public Information Exposure:** Publicly accessible media disclosed clues that helped derive the password.
- **Insufficient Password Strength:** The password pattern was not sufficiently resistant to informed guessing.
- **Missing Additional Authentication Protection:** Multi-factor authentication can provide an additional security layer against compromised passwords.

## 8. Recommended Remediation

1. Encourage users to create long, unique, randomly generated passwords.
2. Avoid passwords based on pet names, birthdays, personal interests, or publicly available information.
3. Use password managers to generate and store strong passwords.
4. Implement multi-factor authentication (MFA).
5. Apply rate limiting and monitoring to authentication endpoints.
6. Detect and prevent commonly used and compromised passwords.
7. Educate users about OSINT-based password guessing risks.
8. Monitor suspicious login attempts and notify users about unusual account activity.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots provide evidence of the assessment:

| Evidence | Description |
|---|---|
| Screenshot 01 | Product review showing the target email address. |
| Screenshot 02 | Public media showing clues related to the password pattern. |
| Screenshot 03 | Login page showing the authentication attempt. |
| Screenshot 04 | Successful authentication in the lab environment. |
| Screenshot 05 | Score Board confirming challenge completion. |

**Evidence Directory:** `./Screenshots/`

**Security Note:** Passwords and other sensitive authentication information must be redacted from all public screenshots and reports.

## 10. Conclusion

The Login MC SafeSearch challenge was successfully completed using OSINT research and password pattern analysis, without using SQL Injection or any authentication bypass technique.

This assessment demonstrates how publicly available information and predictable password patterns can contribute to unauthorized account access.

Strong unique passwords, multi-factor authentication, user awareness, and appropriate authentication monitoring can significantly reduce these risks.

## 11. Disclaimer

This assessment was performed exclusively in a controlled OWASP Juice Shop laboratory environment for educational and cybersecurity learning purposes.

No unauthorized systems or applications were targeted.

---

**Project:** OWASP Juice Shop – VAPT Reports  
**Category:** Sensitive Data Exposure  
**Focus Area:** OSINT | Authentication Security | Ethical Hacking  
**Assessment Status:** Successfully Completed
