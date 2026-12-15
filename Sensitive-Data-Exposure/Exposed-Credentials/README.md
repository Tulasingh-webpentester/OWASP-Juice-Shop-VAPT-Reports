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

During the assessment, the application's `main.js` JavaScript bundle was inspected using Browser Developer Tools. The investigation revealed hardcoded credentials associated with a testing account.

The credentials were subsequently used to authenticate to the application, confirming that the exposed testing account was valid.

This finding demonstrates that information delivered to the browser should never contain confidential authentication secrets, as client-side resources can be accessed and inspected by users.

## 3. Assessment Objective

The primary objectives of this assessment were:

- Identify hardcoded credentials in client-side JavaScript.
- Understand how frontend resources can expose sensitive information.
- Validate whether the discovered testing credentials were functional.
- Understand the security implications of exposed authentication information.
- Recommend appropriate remediation measures.

## 4. Testing Methodology

The following methodology was used to complete the challenge:

**Step 1 – Application Access**

- Launched the OWASP Juice Shop application in the browser.
- Accessed the locally hosted application.

**Step 2 – Source Code Inspection**

- Opened Browser Developer Tools using `F12`.
- Navigated to the Sources tab.
- Located the application's `main.js` JavaScript bundle.

**Step 3 – Credential Discovery**

- Searched the JavaScript source code for the testing account email:

```text
testing@juice-sh.op
```

- Identified hardcoded credential assignments in the client-side JavaScript.

**Exposed Credential Pattern:**

```javascript
testingUsername = `testing@juice-sh.op`,
testingPassword = `[REDACTED]`
```

**Step 4 – Credential Validation**

- Entered the discovered testing account credentials into the application's login page.
- Successfully authenticated to the testing account.
- Confirmed that the credentials were valid.

**Step 5 – Challenge Verification**

- Opened the OWASP Juice Shop Score Board.
- Verified successful completion of the Exposed Credentials challenge.

## 5. Technical Analysis

| Parameter | Description |
|---|---|
| Vulnerability | Hardcoded Credentials |
| Affected Component | Client-side JavaScript |
| Affected Resource | `/main.js` |
| Root Cause | Sensitive credentials embedded in frontend code |
| Security Weakness | Exposure of authentication information |
| Validation | Successful authentication in the lab |

### Technical Explanation

Client-side JavaScript files are delivered to the user's browser and can be inspected using browser developer tools or retrieved directly from the application.

When sensitive authentication credentials are embedded in these files, users may be able to discover them without requiring privileged access to the server.

Even credentials created exclusively for testing purposes can introduce security risks if they remain active in an application.

## 6. Security Impact

Potential security consequences include:

- **Unauthorized Authentication:** Attackers may use exposed credentials to access the associated account.
- **Information Disclosure:** Account-accessible information may become exposed.
- **Account Misuse:** Exposed accounts may be used to access application functionality.
- **Credential Reuse Risks:** Reused credentials may expose other environments or services.
- **Privilege Escalation Opportunities:** Excessive permissions assigned to testing accounts may increase the potential impact.

**Impact Assessment:** The actual severity depends on account privileges, accessible functionality, and the sensitivity of the associated data.

## 7. Recommended Remediation

The following security measures are recommended:

1. Never embed passwords, API keys, or authentication secrets in client-side JavaScript.
2. Store sensitive credentials securely on the server side.
3. Rotate credentials immediately after exposure.
4. Remove unused testing accounts from production environments.
5. Implement role-based access control and least-privilege principles.
6. Use dedicated secrets-management solutions.
7. Integrate automated secret scanning into CI/CD pipelines.
8. Conduct regular security reviews of frontend application bundles.

## 8. Proof of Concept (PoC) – Evidence

The following screenshots provide evidence of the assessment:

| Evidence | Description |
|---|---|
| Screenshot 01 | Browser Developer Tools showing the `main.js` bundle and credential discovery. |
| Screenshot 02 | Login page showing the testing account username. |
| Screenshot 03 | Successful authentication using the discovered credentials. |
| Screenshot 04 | Juice Shop Score Board confirming challenge completion. |

**Evidence Directory:** `./Screenshots/`

**Security Note:** All passwords and sensitive authentication information must be redacted before publishing screenshots or reports.

## 9. Conclusion

The Exposed Credentials challenge was successfully completed by identifying hardcoded testing-account credentials within the client-side JavaScript bundle and validating their functionality through authentication.

This assessment highlights the importance of secure credential management and demonstrates why authentication secrets must never be included in publicly accessible frontend resources.

Implementing secure secrets management, credential rotation, least-privilege access controls, and automated security scanning can significantly reduce the risk of credential exposure.

## 10. Disclaimer

This assessment was performed exclusively in a controlled OWASP Juice Shop laboratory environment for educational and cybersecurity learning purposes.

No unauthorized systems or applications were targeted.

---

**Project:** OWASP Juice Shop – VAPT Reports  
**Focus Area:** Web Application Security | Ethical Hacking | Vulnerability Assessment  
**Assessment Status:** Successfully Completed
