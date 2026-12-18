# OWASP Juice Shop – Imaginary Challenge

**Application:** OWASP Juice Shop  
**Assessment Type:** Authorized Local Lab Assessment  
**Category:** Cryptographic Issues  
**Challenge:** Imaginary Challenge  
**Objective:** Solve challenge #999, which does not exist.  
**Severity:** High (Lab-specific; production impact requires validation)  
**Affected Endpoint:** `PUT /rest/continue-code/apply/{continueCode}`  
**Affected Functionality:** Challenge Progress Tracking  
**Technology:** Hashids  
**Tools:** Browser Developer Tools, Python 3, Hashids Library, Burp Suite  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Imaginary-Challenge-Report.pdf)

## 1. Overview

This challenge demonstrates how predictable token generation and weak integrity validation can allow unauthorized manipulation of application state.

During the assessment, the application's continuation-code mechanism was inspected. The application used the Hashids library with a publicly known default salt, a minimum length of 60, and a predictable alphabet.

By reproducing the configuration in Python, a continuation code for the non-existent challenge ID 999 was generated and submitted to the application's continuation-code endpoint. The server accepted the code, and the Imaginary Challenge was marked as solved.

## 2. Testing Methodology

- Opened OWASP Juice Shop in the local lab environment.
- Inspected challenge continuation functionality using Browser Developer Tools.
- Observed an existing `continueCode` to understand the token format.
- Identified the Hashids configuration.
- Reproduced the configuration using Python 3 and the Hashids library.
- Generated a continuation code for challenge ID 999.
- Submitted the generated code using Burp Suite.
- Observed the HTTP 200 OK response.
- Verified successful challenge completion in the application.

## 3. Technical Details

- **Library:** Hashids
- **Minimum Length:** 60
- **Alphabet:** Predictable alphanumeric character set
- **Challenge ID:** 999
- **HTTP Method:** PUT
- **Affected Endpoint:** `/rest/continue-code/apply/{continueCode}`
- **Observed Response:** HTTP 200 OK
- **Vulnerability:** Predictable token generation and insufficient integrity validation

**Python Code Used:**

```python
from hashids import Hashids

hashids = Hashids(
    salt='this is my salt',
    min_length=60,
    alphabet='abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890'
)

print(hashids.encode(999))
```

**Generated Continuation Code:**

The generated code is documented in the detailed PDF report. Avoid publishing live authentication tokens or unrelated secrets.

**Security Observations:**

- Hashids provides reversible encoding and obfuscation, not cryptographic authentication.
- A publicly known salt and predictable configuration allow reproduction of the token-generation logic.
- A fabricated continuation code for challenge ID 999 was accepted.
- The application marked the non-existent challenge as completed.

## 4. Security Impact

- **Application Integrity Compromise:** Challenge progress can be manipulated without completing the intended workflow.
- **Scoreboard Manipulation:** Challenge completion records may become unreliable.
- **Unauthorized State Changes:** Fabricated continuation values may be accepted by the application.
- **Trustworthiness Risk:** Client-generated values may influence server-side application state without adequate validation.

The severity is specific to this intentionally vulnerable lab. Production impact requires assessment of the actual business functionality affected.

## 5. Root Cause

- The application relied on predictable Hashids encoding for continuation codes.
- A publicly known default salt and predictable parameters were used.
- The server did not adequately verify the authenticity of client-submitted continuation codes.
- Challenge completion was not sufficiently validated against trusted server-side state.

## 6. Recommended Remediation

- Do not use Hashids as a security mechanism or digital signature.
- Generate continuation tokens using cryptographically secure random values.
- Protect token integrity using HMAC-SHA-256 or an equivalent authenticated signing mechanism.
- Validate challenge completion independently on the server side.
- Maintain authoritative challenge progress in a server-side database or trusted session.
- Reject invalid, fabricated, expired, replayed, and non-existent challenge identifiers.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Browser Developer Tools showing an existing continuation code.
- Python terminal showing Hashids configuration and forged code generation for challenge ID 999.
- Burp Suite request containing the generated continuation code.
- Burp Suite response showing HTTP 200 OK.
- Juice Shop success notification confirming completion of Imaginary Challenge.
- Scoreboard showing the completed challenge.

## 8. Conclusion

The assessment successfully demonstrated challenge progress manipulation through a forged continuation code.

By reproducing the application's predictable Hashids configuration, a code for the non-existent challenge ID 999 was generated and accepted by the server.

The application should replace predictable encoding with authenticated token generation and enforce independent server-side challenge completion validation.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational and portfolio purposes only. Do not test systems without explicit authorization.
