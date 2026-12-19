# XXE Denial of Service – OWASP Juice Shop

[📄 View / Download Full VAPT Report (PDF)](./XXE-DoS-Report.pdf)

## Overview

- **Application:** OWASP Juice Shop
- **Challenge:** XXE DoS
- **Category:** Injection – XML External Entity (XXE)
- **Severity:** Not Assigned – requires availability impact validation
- **Environment:** Authorized Local Lab (`http://127.0.0.1:3000`)
- **Affected Endpoint:** `POST /file-upload`
- **Affected Parameter:** Multipart form-data `file` (B2B Interface)
- **Tools Used:** Pluma (Text Editor), Web Browser

The assessment examined whether the B2B complaint file-upload workflow safely handles XML documents containing nested entity declarations. The test case was designed to trigger exponential entity expansion, commonly known as a Billion Laughs attack.

## Testing Methodology

1. Prepared an XML test file containing nested entity declarations.
2. Opened the Juice Shop complaint form at `/#/complain`.
3. Completed the required complaint fields.
4. Selected the XML test file in the invoice/file-upload field.
5. Submitted the request in the authorized local lab.
6. Observed the HTTP request behavior and checked application availability.
7. Reviewed the challenge scoreboard.

## Technical Details

- **Vulnerability:** XML Entity Expansion
- **Attack Type:** Billion Laughs / XML Entity Expansion DoS
- **Endpoint:** `POST /file-upload`
- **Input:** Multipart form-data `file`
- **XML Feature:** Nested DTD entity declarations

### Attack Mechanism

The test document defines a chain of entities in which each entity references the previous entity multiple times. The final document references the deepest entity, potentially causing exponential expansion during XML parsing.

The full high-expansion payload is intentionally not reproduced in this public README.

### Observed Behavior

The reported observation was that the upload request hung for more than two seconds or timed out.

A request delay alone does not establish a service-wide denial of service. Confirmed resource exhaustion, sustained unavailability, or a server crash requires separate evidence.

## Security Impact

- **Resource Exhaustion:** Excessive entity expansion may consume CPU and memory.
- **Service Degradation:** Parser resource consumption may delay legitimate requests.
- **Availability Impact:** Vulnerable configurations may cause application unavailability or process crashes.

## Root Cause

A potential root cause is XML parsing that permits DTD declarations and entity expansion without sufficient safeguards.

The exact parser implementation and runtime configuration have not been independently verified.

## Recommended Remediation

- Disable DTD processing and external/general entity expansion when not required.
- Configure parser-specific limits for entity expansion, document size, and nesting depth.
- Implement strict XML parsing timeouts.
- Reject XML uploads if XML processing is unnecessary.
- Apply upload-size restrictions and resource monitoring.
- Use maintained XML parsing libraries with secure defaults.
- Keep parsing dependencies updated.

## Evidence

Add the following screenshots to the `Screenshots/` directory:

1. XML test file showing nested entity declarations.
2. Multipart upload request to `POST /file-upload`.
3. HTTP response or timing evidence showing the observed delay or timeout.
4. Application availability check and scoreboard state, if captured.

Avoid publishing a high-expansion payload that could be reused to exhaust resources.

## Conclusion

The assessment tested the OWASP Juice Shop XML upload workflow for entity-expansion behavior.

The reported request delay may indicate parser resource consumption, but it does not independently prove a successful denial-of-service condition. Additional controlled evidence is required to confirm the availability impact.

**Assessment Limitation:** This report documents an authorized OWASP Juice Shop local-lab observation. Production exploitability and service-wide impact have not been established.

## Disclaimer

This assessment was conducted in an authorized local OWASP Juice Shop lab environment for educational and security research purposes only. Resource-exhaustion testing should never be performed against production systems without explicit authorization.
