# OWASP Juice Shop – Local File Read

**Challenge:** Local File Read  
**Category:** Vulnerable Components  
**Platform:** OWASP Juice Shop  
**Status:** Successfully Solved

## 1. Executive Summary
The challenge demonstrates how insufficient file-access restrictions may allow users to access unintended local files through vulnerable application functionality.

## 2. Testing Methodology
- Opened the Data Erasure form.
- Inspected the page source and relevant parameters.
- Captured the original HTTP request using Burp Suite.
- Modified the request to test local file access.
- Submitted the modified request and verified the result.
- Confirmed successful completion on the Score Board.

## 3. Security Impact
Unauthorized local file access may expose sensitive configuration files, application source code, or other server-side information, depending on filesystem permissions.

## 4. Recommended Remediation
- Restrict file access to approved directories.
- Validate and canonicalize file paths server-side.
- Prevent user input from accessing unintended files.
- Apply least-privilege filesystem permissions.

## 5. Evidence
Screenshots document the Data Erasure form, source-code inspection, original and modified Burp Suite requests, success notification, and Score Board verification.

## 6. Conclusion
The challenge was successfully completed by testing the application's file-access functionality and verifying the result.

---

**Full Technical Report:**  
[View / Download – Local File Read VAPT Report (PDF)](./Local-File-Read-Report.pdf)
