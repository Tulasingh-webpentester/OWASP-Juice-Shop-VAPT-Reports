# OWASP Juice Shop – Blockchain Hype

**Challenge:** Blockchain Hype  
**Category:** Security through Obscurity  
**Tags:** Contraption, Code Analysis, Web3, With Coding Challenge  
**Status:** Successfully Solved

## 1. Executive Summary
The challenge demonstrates how client-side JavaScript can expose references to hidden application resources. By analyzing `main.js`, the Token Sale-related resource was identified and the challenge was successfully completed.

## 2. Testing Methodology
- Inspected the application's `main.js` file.
- Searched for the `app-token-sale` reference.
- Identified the resource path:

  `/assets/public/images/padding/56px.png`
- Accessed the resource and verified challenge completion.
- Completed the associated Find It and Fix It coding challenges.

## 3. Technical Findings

| Item | Observation |
|---|---|
| Source File | `main.js` |
| Search Term | `app-token-sale` |
| Discovered Path | `/assets/public/images/padding/56px.png` |
| Result | Successfully solved |

## 4. Security Observation
Client-side JavaScript is accessible for inspection. Hiding functionality in the interface does not prevent discovery when its references remain in publicly delivered source code.

## 5. Potential Impact
- Premature disclosure of upcoming features.
- Discovery of hidden application resources.
- Exposure of sensitive information embedded in client-side assets.

## 6. Recommended Remediation
- Keep confidential information out of public JavaScript files.
- Enforce server-side authorization for restricted resources.
- Do not rely on hidden URLs or obfuscation for security.
- Review client-side bundles before deployment.

## 7. Evidence
Screenshots document the `main.js` search, discovered resource, successful challenge, Find It selections, and Fix It secure-code selection.

## 8. Conclusion
The challenge was completed through client-side source-code analysis and resource discovery. The coding challenges further demonstrated the importance of identifying and correcting insecure code.

---

**Full Technical Report:**  
[View / Download – Blockchain Hype VAPT Report (PDF)](./Blockchain-Hype-Report.pdf)
