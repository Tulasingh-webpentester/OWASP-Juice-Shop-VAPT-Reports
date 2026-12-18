# Premium Paywall – OWASP Juice Shop

[📄 View / Download Full VAPT Report (PDF)](./Premium-Paywall-Report.pdf)

## Overview

- **Application:** OWASP Juice Shop
- **Challenge:** Premium Paywall
- **Category:** Cryptographic Issues
- **Severity:** Informational (Lab-Specific Observation)
- **Assessment Type:** Authorized Web Application Security Assessment (Local Lab)
- **Affected Component:** Client-side resources and hidden application route

The assessment identified encrypted client-side data containing a concealed application route. The ciphertext and the required decryption parameters were accessible through the browser environment. After decrypting the value, the recovered route was accessed directly, resulting in successful challenge completion.

## Testing Methodology

1. Opened the OWASP Juice Shop application in the browser.
2. Inspected the rendered document using Browser Developer Tools.
3. Searched for the identifier `IvLuRfBJ`.
4. Located the associated Base64-encoded ciphertext.
5. Decrypted the ciphertext using OpenSSL and the AES-256-CBC parameters available in the local lab.
6. Accessed the recovered route directly.
7. Verified successful challenge completion through the application notification and scoreboard.

## Technical Details

- **Observed Identifier:** `IvLuRfBJ`
- **Cryptographic Algorithm:** AES-256-CBC
- **Encoding:** Base64
- **Decryption Utility:** OpenSSL
- **Discovery Method:** Browser Developer Tools – Elements panel

**Recovered Route:**

```text
/this/page/is/hidden/behind/an/incredibly/high/paywall/that/could/only/be/unlocked/by/sending/1btc/to/us
```

The route was recovered from client-accessible encrypted data. The AES key is intentionally excluded from this public documentation.

## Security Impact

- Client-accessible encrypted data can be inspected and decrypted when the required key and parameters are also exposed to the client.
- Concealed routes may be discovered and accessed directly.
- If a production application relies on hidden routes to protect premium resources, users may be able to bypass the intended discovery restriction.
- Unauthorized access to premium content or subscription bypass was **not independently demonstrated** in this lab.

## Root Cause

- Sensitive route information and associated decryption material were exposed to the client.
- The application relied on concealment rather than an independently enforced server-side authorization mechanism.
- Client-side encryption was used in a context where it could not provide an authorization boundary.

## Recommended Remediation

- Enforce subscription and entitlement checks on the server for every premium resource and relevant API request.
- Do not use hidden routes, obfuscated identifiers, or client-side encryption as access-control mechanisms.
- Keep sensitive cryptographic keys and authorization decisions server-side.
- Use authenticated encryption where confidentiality and integrity are required, with keys securely managed outside the client.
- Reject direct requests to premium endpoints when the requester lacks the required entitlement.
- Test authorization through direct URL access, API requests, and alternate client workflows.

## Evidence

Add the following screenshots to the `Screenshots/` directory:

1. Browser Developer Tools showing the encrypted identifier and associated data.
2. Terminal output showing the OpenSSL decryption process and recovered route. Redact the AES key.
3. Browser access to the recovered route.
4. Premium Paywall challenge success notification.
5. Scoreboard showing successful challenge completion.

## Conclusion

The Premium Paywall challenge was successfully completed by recovering an encrypted route from client-accessible resources and accessing it directly.

This exercise demonstrates that client-side encryption and route concealment cannot replace server-side authorization controls.

**Assessment Limitation:** This finding documents the behavior of the OWASP Juice Shop local lab. Production exploitability, unauthorized premium-content access, and business impact require independent validation.

## Disclaimer

This assessment was conducted in an authorized local OWASP Juice Shop lab environment for educational and security research purposes only. The findings should not be interpreted as confirmation of a vulnerability in any production application.
