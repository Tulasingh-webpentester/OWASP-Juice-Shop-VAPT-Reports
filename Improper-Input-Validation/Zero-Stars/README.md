# OWASP Juice Shop – Zero Stars

**Platform:** OWASP Juice Shop

**Category:** Improper Input Validation

**Challenge:** Zero Stars

**Vulnerability Type:** Insufficient Server-Side Input Validation

**Affected Functionality:** Customer Feedback

**Affected Parameter:** `rating`

**Tools:** Burp Suite | Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

This report documents an input validation weakness in the OWASP Juice Shop Customer Feedback functionality.

During testing, the application accepted a zero-star rating even though the feedback interface initially provided a one-star rating selection.

By intercepting and modifying the feedback submission request using Burp Suite, the `rating` parameter was changed from `1` to `0`. The server accepted the modified input, resulting in successful challenge completion.

## 2. Objective

Evaluate whether server-side validation properly enforces the permitted rating values when processing customer feedback submissions.

## 3. Technical Execution

### A. Customer Feedback Testing

- Accessed the Customer Feedback section.
- Selected a one-star rating.
- Prepared a feedback submission.
- Enabled Burp Suite Proxy interception.
- Submitted the feedback.

### B. HTTP Request Analysis

- Intercepted the feedback submission request.
- Identified the `rating` parameter.
- Modified the rating value from `1` to `0`.
- Forwarded the modified request to the server.
- Observed that the application accepted the zero-star rating.

**Affected Parameter:** `rating`

**Original Value:** `1`

**Modified Value:** `0`

**Testing Tool:** Burp Suite

**Observed Result:** Zero-star feedback accepted.

### C. Challenge Verification

- Observed successful feedback submission.
- Verified that the application accepted the modified rating.
- Confirmed successful challenge completion through the Juice Shop scoreboard.

## 4. Security Impact

- Users may submit ratings outside the intended rating range.
- Customer feedback data integrity may be compromised.
- Manipulated ratings could potentially affect rating statistics.
- Business decisions based on customer feedback may be affected if manipulated values are included in reporting.

## 5. Root Cause Analysis

The observed behavior indicates insufficient server-side enforcement of rating constraints.

The application accepted a client-controlled rating value without rejecting the tested zero-star value.

## 6. Recommended Remediation

- Implement strict server-side validation for rating values.
- Enforce the permitted rating range at the API level.
- Reject invalid rating values with an appropriate HTTP `400 Bad Request` response.
- Treat all client-submitted parameters as untrusted input.
- Validate input data types and unexpected values.
- Include boundary-value validation in automated security tests.

## 7. Evidence

The accompanying PDF includes:

- Customer Feedback interface showing the initial one-star selection.
- Burp Suite intercepted request showing the modified `rating=0` parameter.
- Successful exploitation notification.
- Juice Shop scoreboard showing the Zero Stars challenge completion indicator.

## 8. Professional Lab Report

[View Zero Stars Report](Zero-Stars-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.

This report documents a controlled security assessment and is intended for cybersecurity learning and vulnerability research.
