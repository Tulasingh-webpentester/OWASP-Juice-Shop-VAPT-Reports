# OWASP Juice Shop – Weird Crypto

**Category:** Cryptographic Issues / Sensitive Data Exposure  
**Challenge:** Weird Crypto  
**Tools:** Browser Developer Tools, JWT.io  
**Severity:** Informational (Challenge-based finding; production severity requires further assessment)  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Weird-Crypto-Report.pdf)

## 1. Overview

This challenge demonstrates the security risks of exposing password hashes within client-accessible authentication tokens and using weak cryptographic algorithms.

During the assessment, an authentication JWT was extracted using Browser Developer Tools and decoded using JWT.io. The decoded payload contained a password field holding a 32-character hash identified as MD5.

## 2. Testing Methodology

- Logged in to the OWASP Juice Shop application using an authorized test account.
- Opened Browser Developer Tools and inspected authentication storage and network traffic.
- Extracted the authentication JWT.
- Decoded the JWT using JWT.io.
- Inspected the decoded payload and identified the password field.
- Identified the observed 32-character hash as an MD5 hash.
- Navigated to the Customer Feedback section (`/#/contact`).
- Submitted `MD5` in the feedback comment field.
- Observed the successful completion notification for the Weird Crypto challenge.

## 3. Technical Details

- **Affected Functionality:** Authentication token / password hash exposure
- **Observed Algorithm:** MD5
- **Vulnerability:** Sensitive information exposure and weak password hashing
- **Discovery Technique:** JWT inspection and payload analysis
- **Affected Data:** Password hash included in a client-accessible JWT payload

The decoded JWT payload contained a password field with a 32-character hash. The actual hash and account-specific information are intentionally redacted from this public documentation.

**Security Observations:**

- MD5 is unsuitable for password storage because it is computationally fast and does not provide built-in salting.
- Standard signed JWT payloads are encoded, not encrypted, and can be decoded by anyone possessing the token.
- Password hashes should never be included in client-accessible authentication tokens.

## 4. Security Impact

- **Offline Password Cracking:** An attacker obtaining a valid token may extract the exposed hash and attempt offline password cracking.
- **Credential Compromise:** Recovery of the original password may compromise accounts where the same password is reused.
- **Sensitive Data Exposure:** Authentication-related information is unnecessarily disclosed to token holders.
- **Account Security Risk:** Exposure of password hashes can increase the impact of token theft.

## 5. Root Cause

- Password hash information was included in the JWT payload.
- The observed hash was identified as MD5.
- Token generation or user-data serialization did not adequately exclude sensitive authentication attributes.
- The exact backend password-storage implementation requires source-code verification.

## 6. Recommended Remediation

- Replace MD5 with a modern password-hashing algorithm such as Argon2id, bcrypt, or PBKDF2.
- Use a unique, cryptographically secure salt for every password.
- Never include passwords or password hashes in JWT payloads.
- Keep JWT claims limited to necessary information, such as user ID, role, issuer, audience, and expiration.
- Review token-generation logic and user-data serialization.
- Revoke affected tokens and assess credential-reset requirements if this behavior exists outside the training lab.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Browser Developer Tools showing the extracted authentication token.
- JWT.io decoded payload showing the password field (hash redacted).
- Customer Feedback form showing the submitted `MD5` comment.
- Successful challenge completion notification.
- Scoreboard showing the completed challenge, if available.

## 8. Conclusion

The Weird Crypto challenge was successfully completed by inspecting the authentication JWT and identifying an MD5 hash exposed within its payload.

The finding demonstrates the importance of using modern password-hashing algorithms and excluding sensitive authentication data from client-accessible tokens.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational and portfolio purposes only. Do not test systems without explicit authorization.
