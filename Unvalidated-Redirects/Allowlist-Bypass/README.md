# OWASP Juice Shop – Allowlist Bypass

**Assessment Type:** Authorized Local Lab Assessment  
**Target:** `http://127.0.0.1:3000`  
**Category:** Unvalidated Redirects  
**Severity:** Medium (Lab-Specific)  
**Affected Component:** Redirect URL Validation  
**Tools:** Browser Developer Tools, Web Browser

## 1. Vulnerability Overview

The application used `url.includes(allowedUrl)` for redirect validation. This substring-based check could be bypassed using encoded URL fragment manipulation (`%23`), allowing redirection to an unapproved external website.

## 2. Testing & Validation

- Identified the vulnerable redirect validation mechanism.
- Crafted a redirect URL using `%23` to bypass the allowlist.
- Successfully redirected the browser to `https://google.com`.
- Confirmed the challenge success notification.
- Completed the **Find It** and **Fix It** coding challenges.

## 3. Code Analysis

**Vulnerable Code:**
```javascript
url.includes(allowedUrl)
```

**Selected Correction:**
```javascript
url === allowedUrl
```

Exact string matching prevents the demonstrated substring-based bypass. Production implementations should additionally validate parsed URL components.

## 4. Security Impact

- Unapproved external redirection.
- Potential phishing and abuse of application trust.
- Reduced user confidence in trusted application links.

## 5. Remediation

- Validate redirect destinations using a trusted URL parser.
- Allow only approved schemes, hostnames, ports and paths.
- Reject malformed or unapproved URLs.
- Test URL encoding and fragment-based bypass attempts.

## 6. Evidence

Screenshots document the crafted URL, external redirection, challenge completion, vulnerable and corrected code, and scoreboard result.

## 7. Conclusion

The assessment confirmed an allowlist validation bypass leading to an external redirect in the local lab. Strong destination validation is recommended to prevent similar vulnerabilities.

---

**Full VAPT Report:**

[View / Download – Allowlist Bypass VAPT Report (PDF)](./Allowlist-Bypass-Report.pdf)
