
# OWASP Juice Shop – SSTi (Server-Side Template Injection)

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Injection – Server-Side Template Injection

**Challenge:** SSTi

**Difficulty:** 6 Stars

**Vulnerability Type:** Server-Side Template Injection (SSTI) | Remote Code Execution Risk

**Affected Functionality:** User Profile – Username Field

**Tool:** Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

This report documents a Server-Side Template Injection vulnerability in the OWASP Juice Shop user profile functionality.

A crafted Pug template expression was evaluated by the server, demonstrating that user-controlled input was interpreted as template syntax rather than plain text.

The challenge also demonstrated the potential for server-side command execution in the intentionally vulnerable lab environment.

## 2. Objective

Identify and demonstrate Server-Side Template Injection through the user profile functionality and verify the challenge completion condition.

## 3. Technical Execution

### A. SSTI Identification

- Accessed the legacy User Profile page.
- Identified the username field as a potential injection point.
- Submitted a mathematical template expression.
- Observed server-side expression evaluation.

**Test Expression:**

`#{7*7}`

**Observed Output:**

`49`

### B. Server-Side Execution Analysis

- Examined the behavior of Pug-style template expression evaluation.
- Investigated the security implications of processing user-controlled template expressions.
- Performed the challenge's command-execution testing in the authorized local environment.
- Verified successful challenge completion.

**Security Note:** Full malware download URLs, executable commands, and binary files are intentionally excluded from this public report.

## 4. Security Impact

- Potential remote code execution.
- Unauthorized server-side command execution.
- Potential access to application files and environment information.
- Possible compromise of application server integrity.
- Potential exposure of sensitive application data.

## 5. Root Cause

- User-controlled input was interpreted as server-side template syntax.
- Insufficient separation between template code and untrusted user data.
- Unsafe exposure of server-side runtime functionality.

## 6. Recommended Remediation

- Never compile user-controlled input as a template.
- Render usernames and user data as plain text.
- Avoid exposing sensitive runtime objects to template contexts.
- Restrict access to command-execution functionality.
- Run applications with least-privilege permissions.
- Restrict unnecessary filesystem and network access.
- Follow secure template-rendering practices.

## 7. Evidence

The accompanying PDF includes:

- Profile page showing mathematical template evaluation.
- Sanitized evidence of command-execution testing.
- Successful SSTi challenge notification.
- Scoreboard completion indicator.

## 8. Professional Lab Report

[View SSTi Report](./SSTI-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop training environment for educational purposes.
