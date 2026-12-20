# OWASP Juice Shop – Vulnerable Library

**Challenge:** Vulnerable Library  
**Category:** Vulnerable Components  
**Platform:** OWASP Juice Shop  
**Difficulty:** As displayed in the application  
**Status:** Successfully Solved

## 1. Executive Summary
An outdated dependency was identified in the application's exposed backup configuration file. The library and its version were researched and reported through the Customer Feedback form.

## 2. Testing Methodology
- Accessed the exposed `package.json.bak` file.
- Inspected the dependency list.
- Identified `express-jwt` version `0.1.3`.
- Reviewed relevant security advisories.
- Submitted the finding through Customer Feedback.
- Verified successful completion on the Score Board.

## 3. Key Finding

| Item | Details |
|---|---|
| File | `package.json.bak` |
| Library | `express-jwt` |
| Version | `0.1.3` |
| Finding | Outdated vulnerable dependency |

## 4. Potential Impact
Depending on the implementation and configuration, vulnerable JWT-related dependencies may weaken token verification and authentication security.

## 5. Recommended Remediation
- Upgrade `express-jwt` to a supported, secure version.
- Review and update vulnerable transitive dependencies.
- Perform regular dependency security audits.
- Maintain and verify dependency lock files.

## 6. Evidence
Screenshots document the backup file, identified dependency, Customer Feedback submission, success notification, and Score Board confirmation.

## 7. Conclusion
The challenge was successfully completed by identifying `express-jwt` version `0.1.3` and reporting the dependency through Customer Feedback.

---

**Full Technical Report:**  
[View / Download – Vulnerable Library VAPT Report (PDF)](./Vulnerable-Library-Report.pdf)
