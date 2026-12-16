# OWASP Juice Shop – Password Hash Leak

**Challenge:** Password Hash Leak  
**Category:** Sensitive Data Exposure  
**Severity:** High  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/rest/user/whoami`  
**Vulnerable Endpoint:** `GET /rest/user/whoami`  
**Tools:** Browser Developer Tools (Network Tab), Burp Suite

[📄 View / Download Full VAPT Report (PDF)](./Password-Hash-Leak-Report.pdf)

---

## 1. Assessment Overview

The Password Hash Leak challenge demonstrates how insufficient server-side authorization and field validation can expose sensitive user information through a REST API.

The assessment identified that the `/rest/user/whoami` endpoint accepts a user-controlled `fields` parameter. By modifying this parameter, it was possible to request the password property, which should never be exposed through a user-facing API response.

## 2. Executive Summary

During the assessment, the authenticated user's REST API endpoint was examined using Browser Developer Tools and Burp Suite.

The endpoint accepted a `fields` parameter that allowed the client to specify which user attributes should be returned. The original request retrieved the email field. By modifying the parameter to include `password`, the API response exposed the user's password hash.

This behavior violates the principle of least privilege and data minimization because sensitive authentication information was returned to the client without a legitimate requirement.

The challenge was successfully completed by demonstrating the exposure of the password hash.

## 3. Assessment Objectives

- Analyze the `/rest/user/whoami` REST API endpoint.
- Examine how the API handles the `fields` parameter.
- Identify unauthorized exposure of sensitive user properties.
- Demonstrate the security impact of password hash disclosure.
- Recommend secure API field selection and password storage practices.

## 4. Testing Methodology

1. Logged into the OWASP Juice Shop application using a valid test account.
2. Opened Browser Developer Tools using `F12`.
3. Navigated to the Network tab.
4. Identified the following API request:

   `GET /rest/user/whoami?fields=email`

5. Examined the request parameters and response structure.
6. Modified the `fields` parameter to include the password property:

   `GET /rest/user/whoami?fields=email,password`

7. Sent the modified request using the browser or Burp Suite.
8. Observed that the JSON response included the password hash.
9. Verified successful challenge completion through the application interface and scoreboard.

## 5. Technical Details

| Parameter | Observation |
|---|---|
| Endpoint | `/rest/user/whoami` |
| HTTP Method | GET |
| Vulnerable Parameter | `fields` |
| Original Request | `fields=email` |
| Modified Request | `fields=email,password` |
| Exposed Information | Password hash |
| Hash Algorithm | MD5 (as identified in the lab) |
| Authentication | Valid authenticated session |
| CWE Reference | CWE-200 – Exposure of Sensitive Information to an Unauthorized Actor |

### Request Comparison

**Original Request:**

`GET /rest/user/whoami?fields=email`

**Modified Request:**

`GET /rest/user/whoami?fields=email,password`

**Observed Behavior:**

The modified request returned the password property in the JSON response, exposing sensitive authentication information that should have remained server-side.

**Sensitive Evidence:** The actual password hash has been intentionally redacted from this public report.

## 6. Security Impact

- **Credential Exposure:** Attackers with access to the vulnerable endpoint may retrieve password hashes.
- **Offline Password Cracking:** Weak or reused passwords may be recovered through offline cracking attempts.
- **Account Compromise:** Recovered passwords may allow attackers to access affected accounts or other services where credentials are reused.
- **Privacy Violation:** Sensitive authentication information is disclosed through an API response.
- **Increased Attack Surface:** Exposed password hashes provide attackers with additional material for credential attacks.

## 7. Root Cause Analysis

### 7.1 Missing Server-Side Allowlist

The API did not adequately restrict the properties that clients could request through the `fields` parameter.

### 7.2 Excessive Data Exposure

Sensitive authentication information was included in a response intended for ordinary user-facing functionality.

### 7.3 Insufficient Property-Level Authorization

The application failed to enforce appropriate restrictions on access to sensitive user properties.

### 7.4 Weak Password Hashing

The lab identified MD5 as the password hashing algorithm. MD5 is not suitable for modern password storage because it is computationally fast and does not provide the protections offered by dedicated password hashing algorithms.

## 8. Recommended Remediation

### 8.1 Implement a Strict Field Allowlist

- Define permitted response properties on the server.
- Allow only fields required by the application, such as `email` and `username`.
- Reject requests containing restricted properties.
- Never rely on client-side validation for access control.

### 8.2 Exclude Sensitive Properties

- Never return password hashes, private authentication tokens, or other secrets through ordinary user profile APIs.
- Use explicit response DTOs or serializers.
- Ensure database entities are not returned directly to API clients.

### 8.3 Enforce Property-Level Authorization

- Apply authorization checks on the server for every sensitive property.
- Follow the principle of least privilege.
- Review API responses for excessive property exposure.

### 8.4 Upgrade Password Hashing

- Replace MD5 with a dedicated password hashing algorithm such as Argon2id or bcrypt.
- Use appropriate work factors and unique salts.
- Plan a secure migration for existing password hashes.

### 8.5 Security Testing

- Add automated API tests for restricted fields.
- Test unexpected and unauthorized field names.
- Review API responses for sensitive information before deployment.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots document the controlled lab assessment:

| Screenshot | Description |
|---|---|
| Screenshot 1 | Modified API request containing `fields=email,password`. |
| Screenshot 2 | API response demonstrating password hash exposure, with the hash redacted. |
| Screenshot 3 | Password Hash Leak challenge completion notification. |
| Screenshot 4 | Scoreboard showing successful challenge completion. |

**Evidence Directory:** `./Screenshots/`

## 10. Conclusion

The Password Hash Leak challenge was successfully completed by modifying the `fields` parameter of the `/rest/user/whoami` REST API endpoint.

The assessment demonstrated that insufficient server-side field restrictions can expose sensitive authentication information, including password hashes.

This finding highlights the importance of strict API response controls, property-level authorization, data minimization, and secure password hashing practices.

## 11. Disclaimer

This assessment was performed exclusively within the intentionally vulnerable OWASP Juice Shop training environment for educational and cybersecurity learning purposes.

All testing activities were conducted in a controlled lab environment. Sensitive authentication information has been redacted from this public documentation.
