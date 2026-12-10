# OWASP Juice Shop – Admin Registration

**Platform:** OWASP Juice Shop  
**Category:** Broken Access Control  
**Vulnerability:** Mass Assignment (Auto-Binding)  
**CWE:** CWE-915 – Improperly Controlled Modification of Dynamically-Determined Object Attributes  
**Affected Endpoint:** `POST /api/Users`  
**Manipulated Parameter:** `role`  
**Testing Tools:** Burp Suite, Browser Developer Tools  
**Severity:** Critical (subject to formal CVSS assessment)  
**Status:** Successfully Solved  

---

## 1. Executive Summary

A Mass Assignment vulnerability was identified in the OWASP Juice Shop user registration functionality.

The registration API accepted a client-controlled `role` parameter. By injecting `"role": "admin"` into the registration request, it was possible to create a new account with administrative privileges.

Successful authentication and access to the Administration Dashboard confirmed unauthorized privilege escalation.

## 2. Proof of Concept (PoC)

**Affected Endpoint:** `POST /api/Users`

**Testing Steps:**

1. Opened the OWASP Juice Shop registration page.
2. Entered valid registration details using a unique email address.
3. Intercepted the registration request using Burp Suite.
4. Sent the request to Burp Suite Repeater.
5. Injected the `role` parameter with the value `admin`.
6. Forwarded the modified request to the server.
7. Observed the successful account creation response.
8. Logged in using the newly created account.
9. Accessed `/#/administration` and verified administrative dashboard access.

**Modified JSON Payload:**

```json
{
  "email": "hacker_admin@test.com",
  "password": "Pass@123",
  "passwordRepeat": "Pass@123",
  "role": "admin"
}
```

*Note: Use dummy credentials only in your local lab.*

## 3. Technical Analysis

| Parameter | Observed Result |
|---|---|
| Endpoint | `POST /api/Users` |
| Vulnerability | Mass Assignment |
| Manipulated Parameter | `role` |
| Injected Value | `admin` |
| HTTP Response | `201 Created` |
| Assigned Privilege | Administrator |
| Authentication | Successful |
| Authorization | Administration Dashboard accessible |

The backend accepted a sensitive user attribute supplied by the client and used it during account creation without adequately enforcing privilege restrictions.

## 4. Security Impact

The vulnerability allows an unauthenticated user to create an account with administrative privileges.

Potential consequences include:

- Unauthorized access to administrative resources.
- Exposure of sensitive application information.
- Unauthorized modification or deletion of application data.
- Manipulation of application records.
- Compromise of application integrity and administrative controls.

## 5. Root Cause Analysis

The vulnerability originates from insufficient restrictions on automatically bound user attributes during account creation.

The backend uses the Finale library to generate API endpoints. The User model's `excludeAttributes` configuration does not adequately exclude the sensitive `role` attribute.

Additionally, the user creation hook does not enforce the default customer role, allowing the client-supplied value to influence the newly created account's privileges.

## 6. Remediation Recommendations

- Exclude sensitive attributes such as `role` from user-controlled registration input.
- Implement server-side allowlisting of permitted registration properties.
- Enforce the default `customer` role during account creation.
- Restrict privilege-related attribute modifications to authorized administrative operations.
- Add automated security tests to ensure registration requests cannot assign elevated privileges.

**Coding Challenge Fix:**

```javascript
context.instance.role = 'customer'
```

This server-side change enforces the default customer role during user creation, overriding a client-supplied role value.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | Original registration request in Burp Suite. |
| 02 | Modified request containing `"role": "admin"`. |
| 03 | Server response confirming administrative role assignment. |
| 04 | Successful access to the Administration Dashboard. |
| 05 | Vulnerable User model configuration. |
| 06 | Applied server-side remediation. |
| 07 | Successful challenge notification. |
| 08 | Juice Shop scoreboard showing challenge completion. |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View Admin Registration Report (PDF)](Admin-Registration-Report.pdf)

---

**Disclaimer:** This assessment was performed exclusively in an authorized local OWASP Juice Shop lab environment for educational and cybersecurity learning purposes.
