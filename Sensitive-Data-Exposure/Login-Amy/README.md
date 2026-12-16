# OWASP Juice Shop – Login Amy

**Challenge:** Login Amy  
**Category:** Sensitive Data Exposure (OSINT)  
**Severity:** High  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/#/login`  
**Tools:** Google Search, Browser

[📄 View / Download Full VAPT Report (PDF)](./Login-Amy-Report.pdf)

---

## 1. Overview

The Login Amy challenge demonstrates how OSINT and predictable password patterns can lead to account compromise.

A publicly documented password example was correlated with personal information about the target user to identify the original password without using SQL injection, brute force, or authentication bypass.

## 2. Testing Methodology

1. Identified Amy's email address through the Admin panel.
2. Analyzed the challenge hints and searched the distinctive phrases on Google.
3. Discovered the GRC Password Haystack website.
4. Identified a publicly documented password pattern.
5. Correlated the pattern with personal information and predictable character substitution.
6. Successfully logged in as Amy using the original credentials.

**Note:** The actual password has been redacted from this public report.

## 3. Security Impact

- Account takeover through OSINT-assisted credential guessing.
- Exposure of personal information.
- Increased risk of credential reuse across other services.

## 4. Root Cause

- Use of a publicly documented password pattern.
- Incorporation of predictable personal information.
- Simple character substitution instead of a genuinely random password.
- Lack of additional authentication protection.

## 5. Recommended Remediation

- Use unique, randomly generated passwords.
- Avoid personal information and publicly known password patterns.
- Use a trusted password manager.
- Implement MFA, preferably phishing-resistant authentication.
- Screen passwords against known compromised-password lists.

## 6. Evidence

| Screenshot | Description |
|---|---|
| 01 | GRC Password Haystack example pattern |
| 02 | Successful login demonstration (password hidden) |
| 03 | Challenge completion notification |
| 04 | Scoreboard showing successful completion |

**Evidence Directory:** `./Screenshots/`

## 7. Conclusion

The challenge was successfully solved using OSINT research and predictable password-pattern analysis, demonstrating how publicly available information can contribute to account takeover.

## Disclaimer

Testing was performed exclusively in the OWASP Juice Shop lab environment for educational purposes. Sensitive credentials have been redacted.
