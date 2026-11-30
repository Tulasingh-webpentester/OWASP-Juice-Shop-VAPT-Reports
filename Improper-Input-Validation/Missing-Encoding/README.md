
# OWASP Juice Shop – Missing Encoding

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Improper Input Validation

**Challenge:** Missing Encoding

**CWE:** CWE-20 – Improper Input Validation (Challenge Classification)

**Affected Component:** Photo Wall – Image Retrieval

**Affected Resource:** `/assets/public/images/uploads/[filename].jpg`

**Tool:** Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

During testing of the OWASP Juice Shop Photo Wall functionality, an image belonging to Bjoern's cat failed to load because its filename contained an unencoded reserved URL character (`#`).

Browser inspection revealed that the character was interpreted as a URL fragment delimiter rather than filename data.

Replacing `#` with its URL-encoded representation `%23` allowed the intended image resource to load successfully.

## 2. Objective

Identify and demonstrate improper handling of reserved URL characters in image filenames and verify successful image retrieval through correct URL encoding.

## 3. Technical Execution

### A. Issue Identification

- Accessed the Photo Wall functionality.
- Identified a broken image belonging to Bjoern's cat.
- Inspected the broken image element using browser developer tools.
- Examined the image resource URL.
- Identified an unencoded `#` character in the filename.

### B. URL Encoding Test

**Original Character:**

`#`

**URL-Encoded Representation:**

`%23`

- Copied the original image URL.
- Replaced the unencoded `#` character with `%23`.
- Opened the modified URL in the browser.
- Verified that the image loaded successfully.
- Confirmed successful challenge completion through the scoreboard.

## 4. Technical Analysis

| Parameter | Observation |
|---|---|
| Affected functionality | Photo Wall |
| Affected resource | Uploaded image |
| Special character | `#` |
| Encoded representation | `%23` |
| Original behavior | Image failed to load |
| Modified behavior | Image loaded successfully |

## 5. Security Impact

- Image retrieval failures when filenames contain reserved URL characters.
- Broken image references.
- Inconsistent behavior in components that dynamically construct image URLs.

No unauthorized access, sensitive data disclosure, or server-side compromise was demonstrated during this test.

## 6. Root Cause

The issue occurred because the reserved `#` character was not properly URL-encoded when included in an image filename.

Browsers interpret an unencoded `#` as a fragment delimiter. Consequently, the fragment portion is not included in the HTTP request sent to the server.

## 7. Recommended Remediation

- Apply proper URL encoding to individual filename components.
- Use JavaScript's `encodeURIComponent()` when constructing image URLs.
- Validate and normalize filenames during file uploads.
- Consider generating server-controlled filenames.
- Test image retrieval with reserved characters such as `#`, `?`, and `%`.

## 8. Evidence

The accompanying PDF includes:

- Browser inspection showing the broken image URL.
- Evidence of the unencoded `#` character.
- Successful image retrieval after replacing `#` with `%23`.
- Juice Shop challenge solved notification.
- Scoreboard showing the Missing Encoding challenge completed.

## 9. Professional Lab Report

[View Missing Encoding Report](./Missing-Encoding-Report.pdf)

## 10. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
