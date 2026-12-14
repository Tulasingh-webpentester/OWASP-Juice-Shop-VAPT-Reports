# OWASP Juice Shop – Extra Language

**Platform:** OWASP Juice Shop  
**Category:** Broken Anti Automation  
**Challenge:** Extra Language  
**Vulnerability:** Unintended Exposure of Language Resource  
**Affected Endpoints:** `GET /rest/languages`, `GET /assets/i18n/tlh_AA.json`  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved

---

## 1. Executive Summary

An unintended language resource exposure was identified in the OWASP Juice Shop application.

During testing, an additional language resource named `tlh_AA.json` was discovered in the application's static assets. The file was associated with the Klingon (`tlh_AA`) language and was accessible directly, even though it was not included in the normal language selection options.

The language resource was successfully retrieved through a direct HTTP request, resulting in successful completion of the Extra Language challenge.

## 2. Proof of Concept (PoC)

**Testing Steps:**

1. Accessed the OWASP Juice Shop application.
2. Intercepted the `GET /rest/languages` request using Burp Suite.
3. Inspected the language configuration returned by the application.
4. Identified the additional language resource named `tlh_AA.json`.
5. Located the resource under the application's static assets.
6. Requested `/assets/i18n/tlh_AA.json` directly.
7. Successfully retrieved the Klingon language file.
8. Observed the challenge success notification.
9. Verified the green completion indicator on the Juice Shop scoreboard.

**Affected Resource:**

```http
GET /assets/i18n/tlh_AA.json
```

## 3. Technical Analysis

**Observed Application Behavior:**

| Parameter | Result |
|---|---|
| Language API | `GET /rest/languages` |
| Additional Language | Klingon |
| Language Code | `tlh_AA` |
| Resource File | `tlh_AA.json` |
| Resource Path | `/assets/i18n/tlh_AA.json` |
| Access Result | Successfully Retrieved |
| Challenge Result | Successfully Solved |

The application exposed an additional language resource through its static assets. Although the language was not available through the normal language selection interface, the resource could still be accessed directly using its URL.

## 4. Security Impact

Potential consequences include:

- Exposure of unintended application resources.
- Disclosure of unpublished translation content.
- Inconsistency between published language options and available static assets.
- Increased visibility into application resource structure.

*Note: The language file was successfully retrieved. No sensitive information disclosure or direct compromise of application functionality was demonstrated.*

## 5. Root Cause

The application deployment included an additional language resource that was not intended to be available through the normal production language-selection interface.

The static asset remained directly accessible because the resource was included in the deployed application files.

## 6. Remediation

- Review and remove unused or unintended language assets from production builds.
- Ensure the published language list matches the resources intended for production.
- Review static assets before deployment.
- Include unused resource checks in the release review process.
- Avoid including unnecessary development or challenge-specific resources in production builds.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | Burp Suite request to `/rest/languages` |
| 02 | Language configuration showing the `tlh_AA.json` resource |
| 03 | Direct request to `/assets/i18n/tlh_AA.json` |
| 04 | Successful Extra Language challenge notification |
| 05 | Juice Shop scoreboard showing the green completion indicator |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View Extra Language Report (PDF)](Extra-Language-VAPT-Report.pdf)

---

**Disclaimer:** This assessment was conducted exclusively in an authorized local OWASP Juice Shop lab environment for educational purposes.
