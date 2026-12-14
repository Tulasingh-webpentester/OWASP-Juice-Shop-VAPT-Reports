# OWASP Juice Shop – CAPTCHA Bypass

**Platform:** OWASP Juice Shop  
**Category:** Broken Anti Automation  
**Challenge:** CAPTCHA Bypass  
**Vulnerability:** CAPTCHA Validation Bypass / Anti-Automation Weakness  
**Affected Endpoints:** `GET /rest/captcha`, `POST /api/Feedbacks/`  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved

---

## 1. Executive Summary

An anti-automation weakness was identified in the OWASP Juice Shop customer feedback functionality.

During testing, the CAPTCHA response exposed an answer field through the `GET /rest/captcha` endpoint. This allowed the CAPTCHA answer to be inspected from the client side.

Additionally, the application permitted multiple customer feedback submissions within a short time window. By automating feedback submissions, it was possible to submit 10 or more feedback entries within 20 seconds and successfully complete the CAPTCHA Bypass challenge.

## 2. Proof of Concept (PoC)

**Testing Steps:**

1. Accessed the OWASP Juice Shop application.
2. Requested `GET /rest/captcha` and inspected the response.
3. Identified the exposed CAPTCHA answer field.
4. Used Burp Suite to inspect the `POST /api/Feedbacks/` request.
5. Observed the server returning `201 Created` for a successful feedback submission.
6. Executed a script to submit at least 10 customer feedback entries within 20 seconds.
7. Recorded the submission results and execution time.
8. Observed the successful CAPTCHA Bypass challenge notification.
9. Verified the challenge completion status on the Juice Shop scoreboard.

## 3. Technical Analysis

**Observed Application Behavior:**

| Parameter | Result |
|---|---|
| CAPTCHA Endpoint | `GET /rest/captcha` |
| Feedback Endpoint | `POST /api/Feedbacks/` |
| CAPTCHA Answer | Exposed in response |
| Feedback HTTP Status | `201 Created` |
| Submission Threshold | 10 or more entries |
| Time Window | 20 seconds |
| Final Result | Successfully Solved |

The CAPTCHA response exposed information that should have remained inaccessible to the client.

Additionally, the feedback submission functionality permitted repeated automated requests without sufficiently effective anti-automation enforcement.

## 4. Security Impact

Potential consequences include:

- Automated submission of fraudulent customer feedback.
- Feedback spam and manipulation of user-generated content.
- Increased server resource consumption.
- Reduced reliability of customer feedback data.
- Abuse of application functionality through automated requests.

*Note: Successful automated feedback submissions were demonstrated in the lab. Broader service disruption was not independently established.*

## 5. Root Cause

The observed weaknesses indicate insufficient protection of CAPTCHA validation and feedback submission functionality.

The CAPTCHA answer was exposed through the client-accessible response, while feedback submissions were not adequately protected against rapid automated requests.

## 6. Remediation

- Keep CAPTCHA answers and validation logic exclusively on the server side.
- Validate each CAPTCHA challenge securely on the server.
- Use short-lived, single-use CAPTCHA tokens.
- Apply server-side rate limiting to feedback submissions.
- Implement abuse detection for repeated submissions.
- Monitor unusually rapid feedback requests.
- Return `429 Too Many Requests` when rate limits are exceeded.
- Implement additional anti-automation controls.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | CAPTCHA response analysis showing the exposed answer field |
| 02 | Burp Suite feedback request and `201 Created` response |
| 03 | Automated submission results showing 10 successful responses |
| 04 | Successful CAPTCHA Bypass challenge notification |
| 05 | Juice Shop scoreboard showing the solved challenge |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View CAPTCHA Bypass Report (PDF)](CAPTCHA-Bypass-VAPT-Report.pdf)

---

**Disclaimer:** This assessment was conducted exclusively in an authorized local OWASP Juice Shop lab environment for educational purposes.
