# OWASP Juice Shop – Legacy Typosquatting

**Challenge:** Legacy Typosquatting  
**Category:** Vulnerable Components  
**Difficulty:** 4 Stars  
**Platform:** OWASP Juice Shop  
**Status:** Successfully Solved

## 1. Executive Summary
An exposed backup configuration file revealed a potentially suspicious npm dependency named `epilogue-js`. The finding highlights a possible software supply-chain risk involving package typosquatting.

## 2. Testing Methodology
- Inspected the `/ftp/` directory.
- Identified the exposed `package.json.bak` file.
- Accessed the backup using the lab's null-byte bypass technique.
- Examined dependencies and identified `epilogue-js: ~0.7`.
- Submitted the finding through the Customer Feedback form.
- Verified successful completion on the Score Board.

## 3. Key Finding

| Item | Observation |
|---|---|
| Exposed File | `package.json.bak` |
| Dependency | `epilogue-js` |
| Version Range | `~0.7` |
| Concern | Potential package typosquatting |

## 4. Potential Impact
Exposed dependency information may help attackers identify suspicious or vulnerable components. Installing a malicious lookalike package could introduce software supply-chain risks.

## 5. Recommended Remediation
- Restrict public access to backup and configuration files.
- Verify package names, maintainers, and provenance.
- Use dependency lock files.
- Perform regular software composition and dependency audits.

## 6. Evidence
Screenshots document the exposed backup file, suspicious dependency, feedback submission, success notification, and Score Board confirmation.

## 7. Conclusion
The challenge was successfully completed by identifying the `epilogue-js` dependency in the exposed backup file and reporting the finding through Customer Feedback.

---

**Full Technical Report:**  
[View / Download – Legacy Typosquatting VAPT Report (PDF)](./Legacy-Typosquatting-Report.pdf)
