# OWASP Juice Shop – Supply Chain Attack

**Challenge:** Supply Chain Attack  
**Category:** Vulnerable Components  
**Platform:** OWASP Juice Shop  
**Status:** Successfully Solved

## 1. Executive Summary
The challenge involved inspecting an exposed backup package manifest to identify a third-party dependency relevant to the supply-chain security assessment.

## 2. Testing Methodology
- Inspected the `package.json.bak` backup file.
- Identified the dependency `eslint-scope` version `3.7.2`.
- Submitted the URL required by the challenge through Customer Feedback.
- Verified the success notification.
- Confirmed completion on the Juice Shop Score Board.

## 3. Key Finding

| Item | Details |
|---|---|
| Exposed File | `package.json.bak` |
| Dependency | `eslint-scope` |
| Version | `3.7.2` |
| Finding | Third-party dependency information disclosure |

## 4. Security Impact
Outdated or vulnerable dependencies may introduce software supply-chain risks. However, the observed version alone does not establish exploitability.

## 5. Recommended Remediation
- Audit third-party dependencies regularly.
- Check versions against trusted security advisories.
- Upgrade affected packages to supported versions.
- Integrate dependency scanning into CI/CD pipelines.
- Maintain and review dependency lockfiles.

## 6. Evidence
Screenshots document dependency identification, Customer Feedback submission, success notification, and Score Board verification.

## 7. Conclusion
The challenge was successfully completed by identifying the `eslint-scope` dependency, submitting the required URL, and verifying the solved status.

---

**Full Technical Report:**  
[View / Download – Supply Chain Attack VAPT Report (PDF)](./Supply-Chain-Attack-Report.pdf)
