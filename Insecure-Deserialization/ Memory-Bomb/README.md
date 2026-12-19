# OWASP Juice Shop – Memory Bomb

**Challenge:** Memory Bomb  
**Category:** Insecure Deserialization  
**Target:** `http://127.0.0.1:3000/file-upload`  
**Affected Endpoint:** `POST /file-upload`  
**File Format:** YAML  
**Tools:** Kali Linux, cURL  
**Status:** Successfully Solved

---

## 1. Executive Summary

The Memory Bomb challenge demonstrates the potential risks of processing specially crafted YAML files through a vulnerable file-upload endpoint. A YAML file containing nested anchors and aliases was created and uploaded to the local OWASP Juice Shop instance using cURL.

The server returned an HTTP `503 Service Unavailable` response, and the challenge success notification confirmed that the required challenge condition had been met.

## 2. Methodology

1. Created a file named `yamlBomb.yml` in Kali Linux.
2. Added nested YAML anchors and aliases to construct a potentially resource-intensive data structure.
3. Verified the file contents and confirmed that the file was created successfully.
4. Uploaded the file to the `/file-upload` endpoint using cURL.
5. Observed the HTTP `503 Service Unavailable` response.
6. Verified successful challenge completion through the success notification and Score Board.

## 3. Technical Analysis

| Attribute | Details |
|---|---|
| File | `yamlBomb.yml` |
| Format | YAML |
| Endpoint | `POST /file-upload` |
| Observed Response | HTTP 503 Service Unavailable |

The YAML file used anchors (`&`) and aliases (`*`) to reference previously defined sequences across multiple nested levels. Depending on the parser implementation and alias-handling behavior, such structures may require excessive memory or processing resources.

The HTTP response indicates temporary service unavailability. However, it does not independently establish the precise internal cause of the unavailability.

## 4. Security Impact

Unsafe processing of resource-intensive YAML input may lead to:

- Excessive memory consumption.
- Increased CPU usage and processing delays.
- Application instability or service unavailability.
- Potential denial of service affecting legitimate users.

## 5. Recommended Remediation

- Use safe YAML parsing methods and disable aliases where unnecessary.
- Enforce limits on file size, nesting depth, and alias expansion.
- Validate uploaded files before processing them.
- Apply memory limits, timeouts, and process isolation.
- Monitor file-processing errors and resource consumption.

## 6. Evidence

| Evidence | Description |
|---|---|
| [Screenshot 01](./Screenshots/yaml-payload.png) | YAML payload containing nested anchors and aliases |
| [Screenshot 02](./Screenshots/upload-request.png) | cURL upload request and HTTP response |
| [Screenshot 03](./Screenshots/challenge-solved.png) | Successful challenge notification |
| [Screenshot 04](./Screenshots/scoreboard.png) | Score Board verification |

## 7. Conclusion

The Memory Bomb challenge was successfully completed by creating and uploading a specially crafted YAML file to the local Juice Shop file-handling endpoint.

The HTTP response and successful challenge notification were documented as evidence. This exercise highlights the importance of safely parsing untrusted structured data and enforcing resource limits to reduce denial-of-service risks.

---

## Detailed VAPT Report

[**View / Download Memory Bomb – VAPT Report (PDF)**](./Memory-Bomb-Report.pdf)

---

**Project:** OWASP Juice Shop – VAPT Assessment  
**Assessment Type:** Authorized Local Lab Testing
