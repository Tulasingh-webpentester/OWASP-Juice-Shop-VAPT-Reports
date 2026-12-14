# OWASP Juice Shop – Extra Language

**Challenge:** Extra Language  
**Category:** Broken Anti Automation  
**Platform:** OWASP Juice Shop  
**Vulnerability:** Unpublished Language Resource Exposure  
**Affected Endpoint:** `/assets/i18n/tlh_AA.json`  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved

## 1. Executive Summary

An unpublished language resource was discovered in the OWASP Juice Shop application. The `tlh_AA.json` translation file was accessible through the application's static assets, allowing retrieval of a language file that was not included in the production language options.

## 2. Vulnerability Description

The application exposed an additional language resource at `/assets/i18n/tlh_AA.json`.

The file was associated with the Klingon (`tlh_AA`) language and could be retrieved directly, even though it was not available through the normal language selection interface.

## 3. Methodology

1. Intercepted the `GET /rest/languages` request using Burp Suite.
2. Inspected the available language configuration and identified the additional language resource.
3. Located the `tlh_AA.json` file in the application's static assets.
4. Requested `/assets/i18n/tlh_AA.json` directly and successfully retrieved the language file.
5. Verified the challenge success notification and green completion mark on the scoreboard.

## 4. Evidence / Screenshots

**Screenshot 1 – Language API Request**

Shows the request to `/rest/languages`.

**Screenshot 2 – Additional Language Resource**

Shows the reference to the `tlh_AA.json` language file.

**Screenshot 3 – Direct Language File Request**

Shows the request to `/assets/i18n/tlh_AA.json`.

**Screenshot 4 – Challenge Success Notification**

Shows the notification confirming that the Extra Language challenge was solved.

**Screenshot 5 – Scoreboard**

Shows the green completion mark for the challenge.

## 5. Impact

An unpublished language resource was accessible outside the normal language-selection workflow. This demonstrates exposure of an unintended application asset. However, the file's availability alone does not establish exposure of sensitive information.

📄 **Download PDF Report:** [View Extra Language VAPT Report (PDF)](Extra-Language-VAPT-Report.pdf)

## 6. Remediation

- Review and remove unused or unintended language assets from production builds.
- Ensure the published language list matches the resources intended for production.
- Include static assets in release reviews and deployment checks.

## 7. Result

**Successfully Solved**

The `tlh_AA.json` language file was retrieved successfully, and the challenge completion was confirmed on the scoreboard.
