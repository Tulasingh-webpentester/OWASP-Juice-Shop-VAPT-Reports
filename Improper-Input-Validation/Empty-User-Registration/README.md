# OWASP Juice Shop – Empty User Registration

**Platform:** OWASP Juice Shop  
**Category:** Improper Input Validation  
**Vulnerability:** Insufficient Server-Side Input Validation  
**CWE:** CWE-20 – Improper Input Validation  
**Affected Endpoint:** `POST /api/Users`  
**Affected Parameters:** `email`, `password`, `passwordRepeat`  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved  

---

## 1. Executive Summary

A server-side input validation weakness was identified in the OWASP Juice Shop registration functionality.

The application accepted a registration request after the mandatory `email`, `password`, and `passwordRepeat` parameters were removed. The server returned `201 Created` and created a user record with a `null` email value.

## 2. Proof of Concept (PoC)

**Testing Steps:**

1. Opened the registration page.
2. Intercepted `POST /api/Users` using Burp Suite.
3. Sent the request to Burp Suite Repeater.
4. Removed `email`, `password`, and `passwordRepeat` from the JSON body.
5. Retained `securityQuestion` and `securityAnswer`.
6. Forwarded the modified request.

**Modified JSON Payload:**

```json id="g58j5q"
{
  "securityQuestion": {
    "id": 1,
    "question": "?",
    "createdAt": "2026-11-01T05:45:23.890Z",
    "updatedAt": "2026-11-01T05:45:23.890Z"
  },
  "securityAnswer": "test"
}
```

## 3. Technical Analysis

**Observed Server Response:**

| Parameter | Result |
|---|---|
| HTTP Status | `201 Created` |
| User ID | `27` |
| Email | `null` |

The server successfully created a user record despite the missing mandatory registration parameters.

## 4. Security Impact

Potential consequences include:

- Creation of incomplete user records.
- Inconsistent account information.
- Database integrity issues.
- Unexpected application behavior.

*Note: Authentication bypass and account takeover were not demonstrated.*

## 5. Root Cause

The registration endpoint does not adequately enforce server-side validation of mandatory input parameters before creating a user record.

## 6. Remediation

- Enforce server-side validation for all mandatory fields.
- Reject missing, empty, and null registration values.
- Validate email format and password confirmation.
- Apply appropriate database constraints.
- Return `400 Bad Request` for incomplete registration requests.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | Original registration request |
| 02 | Modified request in Burp Suite |
| 03 | Server response showing `201 Created` and `email: null` |
| 04 | Successful challenge completion |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View Empty User Registration Report (PDF)](Empty-User-Registration-Report.pdf)

---

**Disclaimer:** This assessment was conducted exclusively in an authorized local OWASP Juice Shop lab environment for educational purposes.
