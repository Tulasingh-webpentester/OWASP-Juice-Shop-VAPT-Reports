# OWASP Juice Shop – Nested Easter Egg

**Application:** OWASP Juice Shop  
**Assessment Type:** Authorized Local Lab Assessment  
**Category:** Cryptographic Issues  
**Challenge:** Nested Easter Egg  
**Difficulty:** Shenanigans  
**Challenge Rating:** Good for Demos  
**Severity:** Informational (Challenge-based finding)  
**Affected Functionality:** FTP / Easter Egg Resource  
**Tools:** Burp Suite, Kali Linux Terminal, Base64, ROT13, Web Browser  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Nested-Easter-Egg-Report.pdf)

## 1. Overview

This challenge demonstrates how multiple layers of reversible encoding and substitution techniques can conceal a resource location.

During the assessment, an Easter Egg resource was discovered through HTTP request interception and response analysis. The initial response contained a Base64-encoded string. Decoding it revealed a ROT13-obfuscated path, which exposed the final hidden Easter Egg URL.

## 2. Testing Methodology

- Located the Easter Egg resource through the FTP-related challenge functionality.
- Intercepted the relevant HTTP request using Burp Suite.
- Modified the request as required and forwarded it to the server.
- Observed the HTTP 200 OK response containing the initial Easter Egg message.
- Identified the Base64-encoded string in the response body.
- Decoded the Base64 string using Kali Linux.
- Applied ROT13 substitution to reveal the final hidden path.
- Opened the resulting URL in the browser.
- Navigated back and observed the successful challenge completion notification.

## 3. Technical Details

- **Vulnerability:** Information concealment through reversible encoding
- **First Technique:** Base64 decoding
- **Second Technique:** ROT13 substitution
- **HTTP Response:** 200 OK
- **Affected Functionality:** FTP / Easter Egg resource
- **Discovery Technique:** HTTP response analysis and nested decoding

**Base64 Decoding Command:**

```bash
echo "L2d1ci9xcmlmL25lci9mYi9zaGFhbC9ndXJsL3V2cS9uYS9ybmZncmUvcnR0L2p2Z3V2YS9ndXIvcm5mZ3JlL3J0dA==" | base64 -d
```

**ROT13 Decoding Command:**

```bash
echo "/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Final Discovered Path:**

```text
/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg
```

The investigation revealed two layers of reversible transformations:

| Layer | Technique | Result |
|---|---|---|
| First | Base64 decoding | Revealed an encoded path |
| Second | ROT13 substitution | Revealed the final Easter Egg URL |

## 4. Security Impact

- **Information Disclosure:** Hidden resource locations can be discovered through simple decoding.
- **Weak Obfuscation:** Base64 and ROT13 provide no actual confidentiality.
- **Security Misconfiguration Risk:** Relying on hidden paths instead of access controls may expose sensitive resources.
- **Unauthorized Discovery:** Attackers may identify concealed resources if they are publicly accessible.

## 5. Root Cause

- The Easter Egg resource location was concealed using reversible encoding techniques.
- Base64 and ROT13 were used instead of actual cryptographic protection.
- These techniques do not prevent users from recovering the original resource path.

## 6. Recommended Remediation

- Do not use Base64 or ROT13 to protect sensitive information.
- Avoid exposing sensitive resource paths in publicly accessible responses.
- Enforce proper server-side authentication and authorization.
- Use established cryptographic algorithms when confidentiality is required.
- Never rely on security through obscurity as an access-control mechanism.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Burp Suite request interception and modified request.
- HTTP 200 OK response containing the initial Easter Egg message and Base64 string.
- Kali Linux terminal showing Base64 decoding output.
- Terminal showing ROT13 transformation and the final hidden path.
- Browser displaying the final hidden URL.
- Successful Nested Easter Egg challenge notification.
- Scoreboard showing the completed challenge.

## 8. Conclusion

The Nested Easter Egg challenge was successfully completed by analyzing an intercepted HTTP response and applying Base64 decoding followed by ROT13 substitution.

The challenge demonstrates that multiple layers of reversible encoding can conceal resource locations but do not provide actual cryptographic security.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational and portfolio purposes only. Do not test systems without explicit authorization.
