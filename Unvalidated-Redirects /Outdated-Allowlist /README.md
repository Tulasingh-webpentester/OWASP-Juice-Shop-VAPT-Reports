# OWASP Juice Shop – Unvalidated Redirects: Outdated Allowlist

**Assessment Type:** Authorized Local Lab Assessment  
**Target:** `http://127.0.0.1:3000`  
**Vulnerability Category:** Unvalidated Redirects  
**Challenge:** Outdated Allowlist  
**Severity:** Low (Lab-Specific; Production Impact Requires Validation)  
**Affected Endpoint:** `GET /redirect?to=`  
**Code Components:** `redirectAllowlist`, `isRedirectAllowed()`  
**Tools Used:** Browser Developer Tools, Web Browser, Code Analysis Challenge  
**Status:** Successfully Solved

---

## 1. Executive Summary

The assessment identified an obsolete cryptocurrency destination retained in the application's redirect allowlist. The application continued to accept this destination, demonstrating inadequate maintenance of approved redirect entries.

Code analysis also identified a weakness in the redirect validation logic, which used substring matching through `url.includes()` instead of strict URL validation.

The challenge was successfully completed by identifying the outdated destination, verifying the redirect behavior, and completing the associated Find It and Fix It coding challenge.

## 2. Vulnerability Description

The application retained an outdated cryptocurrency address in its redirect allowlist. This allowed the application to redirect users to a cryptocurrency destination that was no longer intended to be promoted.

The issue was identified by inspecting the application's `main.js` file using Browser Developer Tools.

The associated coding challenge also exposed weaknesses in the allowlist validation logic, which relied on substring matching rather than strict destination validation.

## 3. Steps to Reproduce

### Step 1 – Identify the Redirect Endpoint

Inspected the application's `main.js` file using Browser Developer Tools and identified the following redirect URL:

`/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`

### Step 2 – Trigger the Redirect

Opened the identified redirect URL in the local browser:

`http://127.0.0.1:3000/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`

The application redirected the browser to the outdated cryptocurrency address.

### Step 3 – Verify Challenge Completion

The application displayed the following confirmation:

`You successfully solved a challenge: Outdated Allowlist`

## 4. Code Analysis – Coding Challenge

### Find It – Vulnerable Code

The following implementation was identified:

```typescript
export const isRedirectAllowed = (url: string) => {
  let allowed = false
  for (const allowedUrl of redirectAllowlist) {
    allowed = allowed || url.includes(allowedUrl)
  }
  return allowed
}
```

The use of `url.includes(allowedUrl)` performs substring matching instead of strict URL validation.

This can produce false-positive validation because an attacker-controlled URL may contain an approved URL string without having the same approved origin.

### Fix It – Selected Code Correction

The coding challenge presented a correction to the redirect allowlist by replacing the outdated blockchain address entry with an existing approved address entry.

The selected correction removed the obsolete destination from the active allowlist.

**Verification:** The Find It and Fix It coding challenge tasks were successfully completed.

## 5. Technical Analysis

The redirect mechanism relied on a predefined allowlist containing external URLs. However, the list retained a cryptocurrency destination that was no longer intended to be promoted.

Additionally, the validation function used substring matching rather than parsing and validating the destination URL against an exact approved origin and path.

This design weakens redirect validation and may permit unintended destinations if a crafted URL satisfies the substring check. An actual validation bypass should be independently demonstrated before claiming an exploitable open redirect.

## 6. Security Impact

- **Outdated Destination Exposure:** Users could be redirected to a cryptocurrency address that was no longer promoted.
- **Trust Abuse:** Unexpected external redirects may reduce user confidence in the application.
- **Potential Open Redirect Risk:** Substring-based validation may accept unintended destination URLs, depending on the surrounding redirect implementation.

No cryptocurrency transaction or financial loss was demonstrated during this assessment.

## 7. Root Cause

The redirect allowlist contained an outdated destination, and URL validation relied on substring matching rather than strict destination validation.

Insufficient maintenance of approved redirect destinations also contributed to the issue.

## 8. Recommended Remediation

- Remove outdated and unused destinations from the redirect allowlist.
- Parse destination URLs using a standard URL parser.
- Validate exact origins and explicitly approved paths.
- Avoid substring-based URL validation such as `url.includes()`.
- Allow only explicitly approved HTTPS destinations.
- Reject malformed URLs and unexpected URL schemes.
- Periodically review and maintain redirect allowlist entries.
- Add automated tests for malformed URLs and unapproved redirect destinations.

## 9. Evidence

| Evidence | Description |
|---|---|
| [Screenshot 01](./Screenshots/redirect-endpoint.png) | Browser Developer Tools showing the redirect endpoint identified in `main.js` |
| [Screenshot 02](./Screenshots/outdated-redirect.png) | Browser showing the redirect request to the outdated cryptocurrency address |
| [Screenshot 03](./Screenshots/challenge-solved.png) | Outdated Allowlist challenge success notification |
| [Screenshot 04](./Screenshots/find-it-code.png) | Find It challenge showing the vulnerable `isRedirectAllowed()` implementation |
| [Screenshot 05](./Screenshots/fix-it-code.png) | Fix It challenge showing the selected allowlist correction |
| [Screenshot 06](./Screenshots/scoreboard.png) | Challenge completion and Score Board verification |

## 10. Conclusion

The assessment identified an outdated redirect destination and weaknesses in URL allowlist validation.

The challenge was successfully completed by identifying the obsolete destination, verifying the redirect behavior, and completing the associated coding challenge.

Removing obsolete entries and enforcing strict URL validation are recommended to improve redirect security and reduce the risk of unintended redirection.

---

## Detailed VAPT Assessment Report

[**View / Download – Outdated Allowlist VAPT Report (PDF)**](./Outdated-Allowlist-Report.pdf)

---

**Project:** OWASP Juice Shop – VAPT Assessment  
**Assessment Type:** Authorized Local Lab Testing
