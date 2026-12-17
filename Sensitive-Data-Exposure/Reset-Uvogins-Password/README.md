# OWASP Juice Shop – Reset Uvogin's Password

**Category:** Sensitive Data Exposure / Insecure Password Recovery (OSINT)  
**Challenge:** Reset Uvogin's Password  
**Target:** `http://127.0.0.1:3000/#/forgot-password`  
**Tools:** Web Browser, Google Search, Wayback Machine  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Reset-Uvogins-Password-Report.pdf)

## 1. Overview

This challenge demonstrates how publicly available personal information can be used to compromise password recovery mechanisms based on Knowledge-Based Authentication (KBA).

OSINT techniques were used to discover information that helped answer the target account's security question. The password was successfully reset, and the associated coding challenge was completed.

## 2. Testing Methodology

- Examined a product review containing a clue associated with the target user.
- Used the clue to identify the user's public social media profile.
- Analyzed archived social media content using the Wayback Machine.
- Correlated the discovered information with the account's security question.
- Used the Forgot Password functionality to reset the account password.
- Examined the `securityQuestions.yml` file in the coding challenge.
- Selected the remediation that replaces security-question-based recovery with a time-limited password-reset link.

## 3. Technical Details

**Vulnerable Endpoint:** `POST /rest/user/reset-password`

**Affected Functionality:** Forgot Password / Account Recovery

**Primary Vulnerability:** Insecure Knowledge-Based Authentication (KBA)

The account recovery process relied on a security-question answer that could be discovered through publicly available information and OSINT research.

The coding challenge also demonstrated the weakness of using personal questions as an authentication factor.

## 4. Security Impact

- **Account Takeover:** Attackers may reset passwords without knowing the original password.
- **Privacy Exposure:** Public personal information can be used to compromise account recovery.
- **Authentication Weakness:** Security questions provide inadequate protection when answers are discoverable or guessable.

## 5. Root Cause

- Reliance on predictable security questions for password recovery.
- Insufficient protection against OSINT-based discovery of security answers.
- Absence of a stronger, independently verified recovery mechanism.

## 6. Recommended Remediation

- Replace security-question-based recovery with secure, single-use password-reset links.
- Send recovery links to previously verified email addresses.
- Apply short expiration periods and invalidate reset tokens after use.
- Implement rate limiting and monitoring for password-reset attempts.
- Require additional verification for high-risk account recovery requests.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Product review containing the initial clue.
- OSINT profile and archived information.
- Forgot Password workflow.
- Successful password reset.
- Coding Challenge: Find It and Fix It.
- Challenge completion notification.

## 8. Conclusion

The challenge was successfully completed using OSINT techniques to exploit an insecure password recovery mechanism. It highlights why security questions should not be treated as reliable authentication factors and why password recovery should use securely generated, time-limited, single-use reset tokens.

**Disclaimer:** This assessment was conducted in the intentionally vulnerable OWASP Juice Shop lab environment for educational purposes only.
