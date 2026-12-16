# OWASP Juice Shop – Exposed Credentials

**Web Application Security Assessment | VAPT Lab Report**

[📄 View / Download Full VAPT Report (PDF)](./Exposed-Credentials-Report.pdf)

---

## 1. Assessment Overview

| Field | Details |
|---|---|
| Application | OWASP Juice Shop |
| Challenge | Exposed Credentials |
| Vulnerability Category | Sensitive Data Exposure |
| Affected Resource | `/main.js` |
| Assessment Type | Web Application Security Testing |
| Testing Environment | Localhost / Controlled Lab |
| Tools Used | Kali Linux, Browser Developer Tools |
| Difficulty | Beginner |
| Result | Successfully Solved |

## 2. Executive Summary

The Exposed Credentials challenge demonstrates the security risks associated with embedding sensitive authentication information directly within client-side JavaScript files.

During the assessment, the application's `main.js` JavaScript bundle was inspected using Browser Developer Tools. Hardcoded testing-account credentials were identified and validated in the controlled lab environment.

## 3. Assessment Objective

- Identify hardcoded credentials in client-side JavaScript.
- Understand frontend information exposure.
- Validate the discovered testing credentials.
- Assess potential security implications.
- Recommend remediation measures.

## 4. Testing Methodology

- Application access
- JavaScript source-code inspection
- Credential discovery
- Credential validation
- Challenge verification

## 5. Technical Analysis

| Parameter | Description |
|---|---|
| Vulnerability | Hardcoded Credentials |
| Affected Component | Client-side JavaScript |
| Affected Resource | `/main.js` |
| Root Cause | Sensitive credentials embedded in frontend code |
| Validation | Successful authentication in the lab |

## 6. Security Impact

- Unauthorized authentication
- Information disclosure
- Account misuse
- Credential reuse risks
- Potential privilege escalation

## 7. Recommended Remediation

- Never embed passwords or authentication secrets in frontend code.
- Store sensitive credentials securely on the server.
- Rotate exposed credentials.
- Remove unused testing accounts.
- Apply least-privilege access controls.
- Implement automated secret scanning.

## 8. Proof of Concept (PoC) – Evidence

| Evidence | Description |
|---|---|
| Screenshot 01 | JavaScript source-code inspection |
| Screenshot 02 | Login page |
| Screenshot 03 | Successful authentication |
| Screenshot 04 | Score Board challenge completion |

**Evidence Directory:** `./Screenshots/`

## 9. Conclusion

The Exposed Credentials challenge was successfully completed in a controlled OWASP Juice Shop laboratory environment. The assessment demonstrates why authentication secrets must never be included in publicly accessible frontend resources.

## 10. Disclaimer

This assessment was performed exclusively in a controlled OWASP Juice Shop laboratory environment for educational purposes.

---

**Project:** OWASP Juice Shop – VAPT Reports  
**Focus Area:** Web Application Security | Ethical Hacking  
**Assessment Status:** Successfully Completed
