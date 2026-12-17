# OWASP Juice Shop – Email Leak

**Category:** Sensitive Data Exposure / JSONP Cross-Domain Information Disclosure  
**Challenge:** Email Leak  
**Target:** `http://127.0.0.1:3000/rest/user/whoami`  
**Tools:** Web Browser, Burp Suite, JavaScript Console  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Email-Leak-Report.pdf)

## 1. Overview

This challenge demonstrates how JSONP support on an authenticated API endpoint can expose sensitive user information across origins.

The `/rest/user/whoami` endpoint accepted a callback parameter and returned user information as executable JavaScript. This behavior was used to demonstrate unauthorized cross-origin disclosure of the authenticated user's email address.

## 2. Testing Methodology

- Inspected the `/rest/user/whoami` endpoint.
- Added a `callback` parameter to verify JSONP support.
- Observed that the response wrapped user data in a JavaScript function call.
- Created a test webpage script that dynamically loaded the JSONP endpoint.
- Executed the test while authenticated in the browser.
- Confirmed that the user's email address was exposed through the callback.

## 3. Technical Details

- **Vulnerable Endpoint:** `GET /rest/user/whoami?callback=`
- **Vulnerability:** JSONP-based information disclosure
- **Affected Functionality:** Authenticated user information API
- **Exposed Data:** Authenticated user's email address

The server returned user information as executable JavaScript using the callback supplied in the request.

JSONP uses script loading, which is permitted cross-origin by browsers. Consequently, a malicious webpage may be able to read the JSONP response when the endpoint exposes authenticated information.

## 4. Security Impact

- **Information Disclosure:** Sensitive account information may be exposed to an untrusted origin.
- **Privacy Risk:** Attackers may collect email addresses and other returned personal information.
- **Further Attacks:** Disclosed information may support targeted phishing or other account attacks.

## 5. Root Cause

- JSONP enabled on an authenticated endpoint.
- Sensitive user information returned through executable JavaScript.
- Insufficient restrictions on cross-origin access to authenticated data.

## 6. Recommended Remediation

- Disable JSONP on sensitive and authenticated API endpoints.
- Return standard JSON responses with the correct content type.
- Configure CORS using an explicit allowlist of trusted origins where cross-origin access is required.
- Avoid returning unnecessary personal information from authenticated endpoints.
- Apply appropriate authentication and authorization controls.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Burp Suite request demonstrating JSONP support.
- Browser demonstration of the exposed email address.
- Successful challenge completion notification.

## 8. Conclusion

The challenge was successfully completed by demonstrating cross-origin information disclosure through JSONP on an authenticated API endpoint. It highlights the risks of using legacy JSONP functionality to expose sensitive data and the importance of restricting cross-origin access.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational purposes only.
