# OWASP Juice Shop – Login Amy

**Challenge:** Login Amy  
**Category:** Sensitive Data Exposure (OSINT)  
**Severity:** High  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/#/login`  
**Authentication Endpoint:** `POST /rest/user/login`  
**Tools:** Google Search, Browser, OSINT Techniques

[📄 View / Download Full VAPT Report (PDF)](./Login-Amy-Report.pdf)

---

## 1. Assessment Overview

The Login Amy challenge demonstrates how publicly available information, predictable password construction, and personal details can be combined to compromise an account.

The assessment focused on identifying the user's original password through OSINT research rather than exploiting a technical authentication vulnerability.

The challenge was successfully completed by identifying a publicly documented password example and correlating its structure with information about the target user.

## 2. Executive Summary

During the assessment, Amy's account email address was identified through the application's Admin panel.

The challenge hint contained distinctive wording referring to an extremely long password-cracking timeframe and an important final note. Searching this wording led to the GRC Password Haystack website.

The website contained a publicly documented password example. Further analysis suggested that Amy had reused the example's structure while replacing its base word with personal information and applying a predictable character substitution.

By correlating the publicly available example with the user's personal information, the original password pattern was identified.

The assessor successfully authenticated to Amy's account using the original credentials without SQL injection, brute-force attacks, or authentication bypass techniques.

## 3. Assessment Objectives

- Identify the target user's registered email address.
- Analyze the challenge hints for publicly searchable information.
- Perform OSINT research to identify the password construction pattern.
- Correlate publicly available information with predictable password behavior.
- Authenticate using the original credentials without exploiting SQL injection or bypassing authentication.
- Recommend stronger password selection and authentication controls.

## 4. Testing Methodology

1. Navigated to the application's Admin panel.
2. Identified Amy's registered email address:

   `amy@juice-sh.op`

3. Examined the challenge hint containing the phrases:
   - `93.83 billion trillion trillion centuries`
   - `One Important Final Note`

4. Searched the distinctive wording using Google.
5. Identified the GRC Password Haystack website.
6. Examined the publicly documented example password pattern:

   `D0g` followed by a sequence of dots.

7. Correlated the example with personal information associated with Amy.
8. Identified a predictable modification of the example using a personal name and a simple character substitution.
9. Used the resulting credential in the normal application login form.
10. Successfully authenticated as Amy and verified challenge completion.

**Security precaution:** The complete password has been intentionally omitted from this public report.

## 5. Technical Details

| Parameter | Observation |
|---|---|
| Challenge | Login Amy |
| Target Account | Amy |
| Email | `amy@juice-sh.op` |
| Discovery Method | OSINT |
| External Reference | GRC Password Haystack |
| Password Pattern | Public example modified using personal information |
| Character Substitution | Predictable leet-speak substitution |
| Authentication Endpoint | `POST /rest/user/login` |
| Authentication Method | Normal login |
| SQL Injection | Not used |
| Authentication Bypass | Not used |

### OSINT Findings

The challenge hint contained distinctive wording that could be searched online.

The search led to a publicly accessible password-strength demonstration containing an example password structure.

The assessment showed how a user may unintentionally create a predictable password by retaining a public example's structure and modifying only a small portion using personal information.

### Authentication Verification

The identified credentials were submitted through the normal login functionality.

The application accepted the credentials and authenticated the assessor as Amy.

No SQL injection, brute-force attack, or authentication bypass was required.

## 6. Security Impact

- **Account Takeover:** Attackers may gain unauthorized access when users construct passwords from publicly known examples and predictable personal details.
- **Personal Data Exposure:** A compromised account may expose user-specific information available within the application.
- **OSINT-Assisted Credential Guessing:** Public websites, personal details, and password habits can be combined to identify likely credentials.
- **Credential Reuse Risk:** Similar password construction patterns may affect other accounts or services.
- **Authentication Weakness:** Lack of additional authentication controls can increase the impact of a compromised password.

## 7. Root Cause Analysis

### 7.1 Predictable Password Construction

The password followed a publicly documented example structure rather than using an independently generated secret.

### 7.2 Use of Personal Information

Personal information was incorporated into the password, making it more susceptible to targeted OSINT research.

### 7.3 Predictable Character Substitution

A simple character substitution was used instead of generating a genuinely independent password.

### 7.4 Insufficient Additional Authentication

The successful login demonstrated the risk of relying exclusively on a password without an additional authentication factor.

## 8. Recommended Remediation

### 8.1 Use Unique, Random Passwords

- Generate passwords using a trusted password manager.
- Avoid copying password examples from public websites.
- Do not incorporate names, relationships, birthdays, or other publicly discoverable personal details.
- Avoid predictable substitutions and recognizable password templates.

### 8.2 Improve Password Security Controls

- Screen new passwords against known compromised-password lists.
- Prevent commonly used and compromised passwords.
- Avoid relying exclusively on arbitrary complexity rules.
- Encourage unique passwords for every service.

### 8.3 Implement Multi-Factor Authentication

- Enable MFA for user accounts.
- Prefer phishing-resistant authentication methods where supported.
- Apply additional verification to sensitive account activities.

### 8.4 Improve User Awareness

- Educate users about OSINT-assisted credential attacks.
- Explain the risks of using publicly documented password examples.
- Encourage the use of password managers and randomly generated credentials.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots document the controlled lab assessment:

| Screenshot | Description |
|---|---|
| Screenshot 1 | GRC Password Haystack page displaying the publicly documented example pattern. |
| Screenshot 2 | Normal login workflow demonstrating successful authentication, with the password hidden. |
| Screenshot 3 | Login Amy challenge completion notification. |
| Screenshot 4 | Scoreboard showing successful challenge completion. |

**Evidence Directory:** `./Screenshots/`

## 10. Conclusion

The Login Amy challenge was successfully completed through OSINT research and analysis of a predictable password construction pattern.

The assessment demonstrated how publicly available password examples and personal information can be combined to identify a user's original credentials without exploiting an application vulnerability through SQL injection or authentication bypass.

This exercise highlights the importance of unique password generation, avoiding personal information in passwords, and implementing multi-factor authentication.

## 11. Disclaimer

This assessment was performed exclusively within the intentionally vulnerable OWASP Juice Shop training environment for educational and cybersecurity learning purposes.

All testing activities were conducted in a controlled lab environment. Passwords and sensitive authentication information have been omitted from this public documentation.
