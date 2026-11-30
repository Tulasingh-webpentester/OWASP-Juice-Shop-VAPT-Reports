# OWASP Juice Shop – Repetitive Registration

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Improper Input Validation

**Challenge:** Repetitive Registration

**Vulnerability Type:** Password Confirmation Validation Bypass

**Affected Endpoint:** `POST /api/Users`

**Tools:** Burp Suite | Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

This report documents an input validation weakness in the OWASP Juice Shop registration functionality.

During testing, the application accepted a registration request even when the `password` and `passwordRepeat` parameters contained different values. By intercepting and modifying the registration request, it was possible to create an account despite the password confirmation mismatch.

## 2. Objective

Evaluate whether password confirmation validation is independently enforced by the backend when a registration request contains inconsistent password values.

## 3. Technical Execution

### A. Registration Form Testing

- Accessed the registration page.
- Entered the required registration details.
- Supplied different values in the Password and Repeat Password fields.
- Examined the registration behavior.

### B. HTTP Request Analysis

- Enabled Burp Suite Intercept.
- Captured the registration request.
- Identified the `password` and `passwordRepeat` parameters.
- Modified the password confirmation value.
- Forwarded the modified request to the application.

**HTTP Method:** `POST`

**Affected Endpoint:** `/api/Users`

**Observed Response:** `201 Created`

### C. Authentication Verification

- Observed successful account creation.
- Attempted authentication using the submitted password.
- Successfully logged in with the newly created test account.
- Verified successful challenge completion through the Juice Shop scoreboard.

## 4. Security Impact

- Password confirmation requirements can be bypassed through direct request manipulation.
- Registration behavior may differ from the validation presented by the frontend.
- Users may unintentionally create accounts with passwords different from their intended confirmation.
- Inconsistent validation can reduce confidence in application registration controls.

## 5. Root Cause Analysis

The observed behavior indicates insufficient backend enforcement of password confirmation consistency.

The application appears to rely on client-side validation or does not independently verify that the supplied password values match before account creation.

## 6. Recommended Remediation

- Compare `password` and `passwordRepeat` on the server before creating an account.
- Reject mismatched values with an appropriate HTTP `400 Bad Request` response.
- Retain client-side validation for usability.
- Validate all required registration fields server-side.
- Include password mismatch scenarios in automated security tests.

## 7. Evidence

The accompanying PDF includes:

- Modified registration request showing different password values.
- Server response showing `201 Created`.
- Successful login using the submitted password.
- Challenge completion notification.
- Scoreboard showing the challenge's green completion indicator.

## 8. Professional Lab Report

[View Repetitive Registration Report](./Repetitive-Registration-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
