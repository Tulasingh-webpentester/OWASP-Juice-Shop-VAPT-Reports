# OWASP Juice Shop – Privacy Policy Inspection

**Challenge:** Privacy Policy Inspection  
**Category:** Security through Obscurity  
**Platform:** OWASP Juice Shop  
**Difficulty:** As displayed on the Score Board  
**Status:** Successfully Solved

## 1. Executive Summary
The challenge demonstrates how webpage elements and HTTP error responses can reveal clues about hidden application resources. By inspecting the Privacy Policy page, analyzing HTML elements, and examining HTTP traffic with Burp Suite, the hidden resource path was identified.

## 2. Testing Methodology
- Inspected the Privacy Policy page and its hover effects.
- Examined HTML elements using Browser Developer Tools.
- Identified elements containing the `hot` CSS class.
- Analyzed the related request using Burp Suite.
- Observed a `404 Not Found` response referencing `/assets/private/thank-you.jpg`.
- Verified successful completion on the Score Board.

## 3. Key Finding
**Identified HTML element:**
`<span class="hot">...</span>`

**Observed resource path:**
`/assets/private/thank-you.jpg`

The response disclosed the resource path, but did not prove that the referenced file was accessible.

## 4. Security Impact
Unnecessary resource-path disclosure may help attackers map application resources. However, unauthorized file access was not demonstrated during this assessment.

## 5. Recommended Remediation
- Avoid exposing unnecessary internal paths in error responses.
- Enforce server-side authorization for private resources.
- Review HTML and client-side assets for information disclosure.
- Never rely on obscurity as a replacement for access control.

## 6. Evidence
Screenshots document the Privacy Policy inspection, HTML analysis, Burp Suite request and response, and successful challenge completion.

## 7. Conclusion
The challenge was successfully completed through browser inspection and HTTP traffic analysis. It highlights the importance of reviewing client-side elements and server responses for unintended information disclosure.

---

**Full Technical Report:**  
[View / Download – Privacy Policy Inspection VAPT Report (PDF)](./Privacy-Policy-Inspection-Report.pdf)
