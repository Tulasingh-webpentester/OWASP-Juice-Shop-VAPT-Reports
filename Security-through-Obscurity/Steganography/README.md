# OWASP Juice Shop – Steganography

**Challenge:** Steganography  
**Category:** Security through Obscurity  
**Platform:** OWASP Juice Shop  
**Status:** Successfully Solved

## 1. Executive Summary
The challenge demonstrates how hidden information can be embedded within ordinary image files. By identifying and analyzing an application image with OpenStego, the concealed character name was recovered and the challenge was successfully completed.

## 2. Testing Methodology
- Inspected network activity using Browser Developer Tools.
- Identified the `5.png` image request.
- Analyzed the image using OpenStego.
- Successfully extracted the hidden information.
- Identified the character as **Pickle Rick**.
- Submitted the name with the required CAPTCHA.
- Verified successful completion on the Score Board.

## 3. Technical Findings

| Item | Observation |
|---|---|
| Artifact | `5.png` |
| Analysis Tool | OpenStego |
| Extracted Information | Pickle Rick |
| Result | Challenge successfully solved |

## 4. Security Observation
Steganography can conceal information inside ordinary-looking media files. Hidden content in publicly accessible images may unintentionally disclose application clues or other sensitive information.

## 5. Recommended Remediation
- Inspect public media files for hidden data before publishing.
- Remove unintended metadata and embedded content.
- Never store credentials or sensitive information inside publicly accessible files.
- Include media-file analysis in security assessments where relevant.

## 6. Evidence
Screenshots cover the image request, OpenStego extraction, challenge submission, success notification, and Score Board confirmation.

## 7. Conclusion
The challenge was successfully completed by extracting the concealed information from `5.png` using OpenStego and identifying the character as **Pickle Rick**.

---

**Full Technical Report:**  
[View / Download – Steganography VAPT Report (PDF)](./Steganography-Report.pdf)
