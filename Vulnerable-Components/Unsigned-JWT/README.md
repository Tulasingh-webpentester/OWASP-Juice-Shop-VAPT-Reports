# OWASP Juice Shop – Unsigned JWT

**Challenge:** Unsigned JWT  
**Category:** Vulnerable Components  
**Difficulty:** 5 Stars  
**Platform:** OWASP Juice Shop  
**Status:** Successfully Solved

## 1. Executive Summary
The application accepted an unsigned JWT using the `alg: none` header. Modifying the token identity demonstrated improper JWT signature validation and potential user impersonation.

## 2. Testing Methodology
- Captured a valid JWT after authentication.
- Modified the JWT header to use `alg: none`.
- Changed the payload email to `jwtn3d@juice-sh.op`.
- Generated the modified token using Python.
- Submitted the token through the browser Console.
- Verified the returned user identity and challenge completion.

## 3. Key Finding

| Item | Details |
|---|---|
| Vulnerability | Improper JWT Signature Validation |
| JWT Algorithm | `none` |
| Modified Identity | `jwtn3d@juice-sh.op` |
| Result | Unsigned token accepted |

## 4. Security Impact
An application that accepts unsigned authentication tokens may allow attackers to forge identities, impersonate users, and potentially access unauthorized functionality.

## 5. Recommended Remediation
- Reject unsigned JWTs where signatures are required.
- Enforce a server-side allowlist of signing algorithms.
- Use maintained JWT libraries with secure verification.
- Validate signatures, issuer, audience, and expiration claims.

## 6. Evidence
Screenshots document token generation, browser Console response, successful challenge notification, and Score Board verification.

## 7. Conclusion
The challenge was successfully completed by submitting a modified unsigned JWT and verifying that the application accepted the forged identity.

---

**Full Technical Report:**  
[View / Download – Unsigned JWT VAPT Report (PDF)](./Unsigned-JWT-Report.pdf)
