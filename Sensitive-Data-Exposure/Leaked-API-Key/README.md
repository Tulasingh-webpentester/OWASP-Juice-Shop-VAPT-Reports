# OWASP Juice Shop – Leaked API Key

**Category:** Sensitive Data Exposure / Hardcoded Secrets  
**Challenge:** Leaked API Key  
**Target:** `http://127.0.0.1:3000/#/contact`  
**Tools:** Terminal (Grep), Web Browser  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Leaked-API-Key-Report.pdf)

## 1. Overview

This challenge demonstrates the security risks of storing sensitive API keys directly in application source code.

Source code analysis revealed a hardcoded API key in the backend verification logic. The finding was reported through the application's Contact Us form, successfully completing the challenge.

## 2. Testing Methodology

- Reviewed challenge hints to identify the relevant background process.
- Performed source code analysis using the `grep` command.
- Located a hardcoded API key in `routes/verify.ts`.
- Verified the location of the exposed secret in the backend code.
- Reported the finding through the Contact Us form.
- Confirmed successful challenge completion.

## 3. Technical Details

- **Affected File:** `routes/verify.ts`
- **Affected Location:** Line 338 (as observed in the lab source)
- **Vulnerability:** Hardcoded API Key
- **Discovery Technique:** Static Source Code Analysis
- **Exposed Secret:** `[REDACTED]`

The source code contained a sensitive key directly within backend verification logic, making it discoverable through local source code inspection.

## 4. Security Impact

- **Unauthorized API Usage:** An exposed key may allow unauthorized access to services associated with it.
- **Financial Impact:** Misuse of API credentials may result in unexpected service charges.
- **Data Exposure:** Depending on its permissions, a compromised key may expose sensitive information.
- **Third-Party Risk:** Credentials associated with external services may affect connected systems.

## 5. Root Cause

- Sensitive credentials were embedded directly in application source code.
- No effective separation between application logic and secret configuration.
- Insufficient secret-scanning controls during development and deployment.

## 6. Recommended Remediation

- Remove hardcoded secrets from source code.
- Revoke and rotate any exposed API keys immediately.
- Store credentials in environment variables or a dedicated secrets manager.
- Apply least-privilege permissions to API credentials.
- Use automated secret-scanning tools in development and CI/CD pipelines.
- Review Git history for previously committed secrets and remediate exposure.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Terminal search identifying the affected source file.
- Redacted evidence of the hardcoded secret.
- Contact Us form submission.
- Successful challenge completion notification.

## 8. Conclusion

The challenge was successfully completed through source code analysis and identification of a hardcoded API key. It highlights the importance of secure secret management, credential rotation, and automated secret scanning throughout the software development lifecycle.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational purposes only.
