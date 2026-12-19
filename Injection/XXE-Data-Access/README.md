# XXE Data Access – OWASP Juice Shop

[📄 View / Download Full VAPT Report (PDF)](./XXE-Data-Access-Report.pdf)

## Overview

- **Application:** OWASP Juice Shop
- **Challenge:** XXE Data Access
- **Category:** Injection – XML External Entity (XXE)
- **Severity:** Not Assigned – requires context-based validation
- **Environment:** Authorized Local Lab (`http://127.0.0.1:3000`)
- **Affected Endpoint:** `POST /file-upload`
- **Affected Parameter:** Multipart form-data `file` (B2B Interface)
- **Tools Used:** Burp Suite, Web Browser, Pluma Text Editor

The assessment identified XXE behavior in the B2B complaint file-upload workflow. A crafted XML document containing an external entity referencing `/etc/passwd` was processed by the application. The observed response reportedly disclosed local file contents.

## Testing Methodology

1. Created a crafted XML file named `xxe.xml`.
2. Declared an external entity referencing `file:///etc/passwd`.
3. Opened the Juice Shop complaint form at `/#/complain`.
4. Completed the required complaint fields.
5. Uploaded the crafted XML file through the invoice/file-upload field.
6. Inspected the HTTP response using the browser and Burp Suite.
7. Verified challenge completion through the application notification or scoreboard.

## Technical Details

- **Vulnerability:** XML External Entity (XXE) Injection
- **Endpoint:** `POST /file-upload`
- **Input:** Multipart form-data `file`
- **XML Feature:** DTD and external entity resolution
- **External Resource:** `file:///etc/passwd`

### Proof-of-Concept XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [
  <!ELEMENT foo ANY>
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<foo>&xxe;</foo>
```

### Observed Behavior

The server response reportedly contained local file contents, including entries from `/etc/passwd`.

The exact XML parser library and runtime configuration have not been independently verified. References to a particular library or parser option should be treated as hypotheses until confirmed through source-code or runtime inspection.

## Security Impact

- **Local File Disclosure:** Files readable by the application process may be exposed.
- **Server-Side Request Forgery (SSRF):** External entity resolution may permit requests to internal or external services, depending on parser and network configuration.
- **Denial of Service (DoS):** Unsafe entity expansion may consume excessive application resources.

Local file disclosure was the demonstrated lab observation. SSRF and DoS were not independently demonstrated.

## Root Cause

The observed behavior is consistent with processing untrusted XML while permitting DTD declarations and external entity resolution.

The specific parser implementation and runtime configuration remain unverified.

## Recommended Remediation

- Disable DTD processing and external entity resolution using the secure configuration recommended by the XML parser.
- Use XML parsers with secure defaults and prevent external resource loading.
- Reject XML uploads if XML processing is not required.
- Enforce a strict file-type allowlist and validate file content.
- Apply upload-size and parser resource limits.
- Keep XML parsing dependencies updated.
- Prevent parser errors and upload responses from disclosing local file contents or sensitive internal details.

## Evidence

Add the following screenshots to the `Screenshots/` directory:

1. Crafted `xxe.xml` payload showing the external SYSTEM entity declaration.
2. Burp Suite request showing multipart upload to `POST /file-upload`.
3. Server response showing the observed local file contents.
4. Juice Shop scoreboard confirming successful challenge completion.

Redact sensitive file contents and unrelated information before publishing screenshots.

## Conclusion

The XXE Data Access challenge was reported as successfully demonstrated through the B2B complaint file-upload workflow. This exercise demonstrates the risks of processing untrusted XML with unsafe external entity handling.

Secure XML parser configuration and strict file-upload validation are essential to prevent XXE-related information disclosure.

**Assessment Limitation:** This report documents an OWASP Juice Shop local-lab observation. The exact parser library/configuration, broader file access, SSRF, denial-of-service impact, and production exploitability require separate validation.

## Disclaimer

This assessment was conducted in an authorized local OWASP Juice Shop lab environment for educational and security research purposes only. The findings should not be interpreted as confirmation of a vulnerability in any production application.
