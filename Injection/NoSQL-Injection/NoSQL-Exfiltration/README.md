# OWASP Juice Shop – NoSQL Exfiltration

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Injection – NoSQL Injection

**Challenge:** NoSQL Exfiltration

**Severity:** High

**Vulnerability Type:** NoSQL Injection | Unauthorized Data Access

**Affected Endpoint:** `GET /rest/track-order/{id}`

**Tool:** Burp Suite (Repeater)

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

This report documents a NoSQL injection vulnerability in the OWASP Juice Shop order tracking endpoint.

The vulnerability allowed manipulation of a JavaScript-based `$where` query condition, bypassing the intended single-order lookup and exposing order records belonging to multiple users.

## 2. Objective

Demonstrate how NoSQL injection in the order tracking functionality can bypass the intended order-specific lookup and expose other users' order information.

## 3. Technical Execution

### A. Endpoint Identification

- Identified the order tracking endpoint.
- Captured the tracking request using Burp Suite Repeater.
- Examined how the supplied order ID influenced the query.

### B. NoSQL Injection Exploitation

- Investigated the application's response to specially crafted order ID values.
- Identified the use of a JavaScript-based `$where` query condition.
- Crafted a Boolean-based injection expression.
- Submitted the modified request through Burp Suite Repeater.
- Observed that the response returned multiple order records instead of a single order.
- Verified successful challenge completion.

**Affected Endpoint:**

`GET /rest/track-order/{id}`

**Injection Technique:** JavaScript expression injection through a NoSQL `$where` query.

**Database Technology:** MarsDB (used by OWASP Juice Shop).

### C. Challenge Verification

- Examined the HTTP response.
- Confirmed that multiple order records were returned.
- Observed the successful NoSQL Exfiltration notification.
- Verified the scoreboard completion indicator.

## 4. Vulnerability Details

The application incorporated user-controlled order ID input into a JavaScript expression used by the database's `$where` query.

This allowed an injected Boolean condition to alter the intended matching logic and retrieve multiple order records.

## 5. Security Impact

- Unauthorized access to other users' order information.
- Exposure of order IDs and purchased product details.
- Potential disclosure of customer-related information.
- Privacy and business confidentiality violations.

## 6. Root Cause

- Unsafe construction of JavaScript-based database query expressions.
- Direct incorporation of user-controlled input into query logic.
- Insufficient validation of order tracking identifiers.
- Lack of adequate authorization checks for order ownership.

## 7. Recommended Remediation

- Avoid using `$where` for user-controlled order lookups.
- Use direct field-based database queries.
- Validate order IDs against the expected format.
- Enforce server-side authorization and order ownership checks.
- Treat all user-supplied identifiers as untrusted input.
- Monitor unusual order tracking requests.

## 8. Evidence

The accompanying PDF includes:

- Burp Suite Repeater request demonstrating the NoSQL injection test.
- HTTP response containing multiple order records.
- Successful NoSQL Exfiltration challenge notification.
- Scoreboard completion indicator.

Actual customer-related information has been redacted from the public report.

## 9. Professional Lab Report

[View NoSQL Exfiltration Report](./NoSQL-Exfiltration-Report.pdf)

## 10. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
