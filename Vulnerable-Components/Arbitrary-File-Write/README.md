# OWASP Juice Shop – Arbitrary File Write (Zip Slip)

**Challenge:** Arbitrary File Write – Overthewire  
**Category:** Vulnerable Components  
**Difficulty:** 6 Stars  
**Platform:** OWASP Juice Shop  
**Finding Type:** Arbitrary File Write / Path Traversal  
**Status:** Successfully Solved

## 1. Executive Summary
The application's ZIP extraction functionality was vulnerable to Zip Slip. Insufficient archive path validation allowed a crafted ZIP entry to overwrite a file outside the intended extraction directory.

## 2. Testing Methodology
- Created a crafted archive named `exploit.zip`.
- Included a path traversal entry targeting `../../ftp/legal.md`.
- Uploaded the archive through the Customer Complaint form.
- Inspected `legal.md` and confirmed that its original content was overwritten.
- Verified successful challenge completion on the Score Board.

## 3. Technical Findings

| Item | Details |
|---|---|
| Archive | `exploit.zip` |
| Archive Size | 158 bytes |
| Attack Type | Zip Slip |
| Target File | `legal.md` |
| Result | Unauthorized file overwrite confirmed |

**Content verification:**
- Original: Lorem ipsum legal text
- Modified: `HACKED BY ETHICAL HACKER`

## 4. Security Impact
An attacker may overwrite files outside the intended extraction directory. Depending on application permissions and accessible files, this could compromise file integrity or disrupt application functionality.

**Note:** Remote Code Execution was not demonstrated.

## 5. Recommended Remediation
- Canonicalize and validate archive entry paths.
- Reject paths resolving outside the extraction directory.
- Use secure ZIP extraction libraries.
- Apply least-privilege filesystem permissions.
- Prevent unauthorized overwriting of existing files.

## 6. Evidence
Screenshots document the crafted archive, upload process, modified file content, success notification, and Score Board confirmation.

## 7. Conclusion
The challenge was successfully completed by demonstrating a Zip Slip vulnerability that allowed an unauthorized file overwrite. This highlights the importance of secure archive extraction and strict path validation.

---

**Full Technical Report:**  
[View / Download – Arbitrary File Write VAPT Report (PDF)](./Arbitrary-File-Write-Report.pdf)
