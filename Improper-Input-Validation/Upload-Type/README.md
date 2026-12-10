# OWASP Juice Shop – Upload Type (File Upload)

**Platform:** OWASP Juice Shop  
**Category:** Improper Input Validation  
**Vulnerability:** Insufficient Server-Side File Upload Validation  
**Severity:** Medium (Provisional)  
**CVSS 3.1:** 5.3 (Provisional – Requires Verification)  
**Affected Endpoint:** `POST /file-upload`  
**Affected Parameter:** Multipart form-data `filename`  
**Affected Functionality:** Complaint File Upload  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved

---

## 1. Executive Summary

A server-side file upload validation weakness was identified in the OWASP Juice Shop complaint functionality.

The application restricts file uploads to `.pdf` and `.zip` extensions through client-side JavaScript validation. However, the server-side upload endpoint does not adequately enforce the permitted file types.

By intercepting and modifying the multipart HTTP request using Burp Suite, it was possible to change the uploaded filename extension from `.pdf` to `.html` and modify the corresponding MIME type from `application/pdf` to `text/html`.

The server accepted the modified request and returned `204 No Content`, demonstrating insufficient server-side file validation. The Upload Type challenge was successfully completed.

## 2. Proof of Concept (PoC)

**Testing Steps:**

1. Navigated to the OWASP Juice Shop complaint page (`/#/complain`).
2. Selected a valid PDF file for uploading.
3. Intercepted the `POST /file-upload` request using Burp Suite.
4. Sent the intercepted request to Burp Suite Repeater.
5. Modified the multipart filename from `test.pdf` to `test.html`.
6. Changed the corresponding MIME type from `application/pdf` to `text/html`.
7. Forwarded the modified request to the server.
8. Observed the server response `204 No Content`.
9. Verified successful completion of the Upload Type challenge on the Juice Shop scoreboard.

**Modified Multipart Request Values:**

| Parameter | Original Value | Modified Value |
|---|---|---|
| Filename | `test.pdf` | `test.html` |
| Content-Type | `application/pdf` | `text/html` |
| HTTP Method | `POST` | `POST` |
| Endpoint | `/file-upload` | `/file-upload` |
| Server Response | — | `204 No Content` |

## 3. Technical Analysis

The application relies on client-side file-extension restrictions without effectively enforcing the same restrictions on the server.

An attacker can bypass browser-side validation by intercepting and modifying the multipart HTTP request before submission.

The server accepted the modified filename and MIME type instead of rejecting the unauthorized file extension.

**Observed Server Behavior:**

| Parameter | Result |
|---|---|
| Affected Endpoint | `POST /file-upload` |
| Original Extension | `.pdf` |
| Modified Extension | `.html` |
| Original MIME Type | `application/pdf` |
| Modified MIME Type | `text/html` |
| HTTP Response | `204 No Content` |
| Challenge Result | Successfully Solved |

## 4. Security Impact

Potential consequences include:

- Upload of file types that are not intended to be permitted.
- Hosting of potentially malicious HTML content.
- Potential stored Cross-Site Scripting (XSS), depending on file storage and serving behavior.
- Phishing content hosting.
- Distribution of potentially malicious files.
- Increased risk of abuse of the application's file upload functionality.

*Note: Successful acceptance of the modified upload was demonstrated. Execution of uploaded content, Stored XSS, and compromise of other users were not independently established.*

## 5. Root Cause

The file upload endpoint does not adequately enforce server-side validation of permitted file extensions and MIME types.

The application relies on client-side JavaScript restrictions that can be bypassed by directly modifying the multipart HTTP request.

## 6. Remediation

- Enforce a strict server-side allowlist of permitted file extensions, such as `.pdf` and `.zip`.
- Validate actual file content using file signatures (magic bytes).
- Do not trust client-supplied MIME types or filenames.
- Generate unique server-side filenames instead of relying on user-supplied filenames.
- Store uploaded files outside the web root or in isolated storage.
- Serve uploaded files with appropriate `Content-Disposition: attachment` headers.
- Apply file-size limits and additional upload security checks.
- Prevent execution of uploaded files on the application server.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | Original PDF upload request |
| 02 | Modified multipart request showing `test.html` and `text/html` |
| 03 | Server response showing `204 No Content` |
| 04 | Juice Shop scoreboard showing successful Upload Type challenge completion (2/2) |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View Upload Type VAPT Report (PDF)](Upload-Type-VAPT-Report.pdf)

---

**Disclaimer:** This assessment was conducted exclusively in an authorized local OWASP Juice Shop lab environment for educational purposes.
