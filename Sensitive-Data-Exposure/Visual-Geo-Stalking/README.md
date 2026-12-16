# OWASP Juice Shop – Visual Geo Stalking

**Challenge:** Visual Geo Stalking  
**Category:** Sensitive Data Exposure  
**Severity:** High  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/#/photo-wall`  
**Affected Functionality:** Photo Wall and Forgot Password  
**Tools:** Kali Linux, Web Browser, Image Zoom

[📄 View / Download Full VAPT Report (PDF)](./Visual-Geo-Stalking-Report.pdf)

---

## 1. Assessment Overview

The Visual Geo Stalking challenge demonstrates how publicly uploaded images can unintentionally disclose sensitive information through visible visual clues.

During the assessment, an image uploaded by a user was examined closely. The image contained identifiable workplace information that revealed the answer to the user's security question.

This information was subsequently used in the password recovery workflow to demonstrate account takeover.

## 2. Executive Summary

The assessment identified a publicly accessible photograph uploaded by a user named Emma on the OWASP Juice Shop Photo Wall.

The image contained a visible workplace identifier. By downloading and zooming into the image, the workplace name could be identified without requiring EXIF metadata analysis or specialized forensic tools.

The discovered information matched the answer to the user's security question. The Forgot Password functionality accepted this answer, allowing the account password to be reset.

The challenge was successfully completed in the controlled lab environment.

## 3. Assessment Objectives

- Examine publicly accessible user-uploaded images.
- Identify sensitive information disclosed through visual content.
- Demonstrate how publicly available information can reveal security question answers.
- Assess the security of the password recovery mechanism.
- Recommend safer account recovery and user-upload protections.

## 4. Testing Methodology

1. Navigated to the Photo Wall page:

   `http://127.0.0.1:3000/#/photo-wall`

2. Examined publicly accessible photographs and captions.
3. Identified the image uploaded by the user `E=ma²` (Emma), with the caption:

   `My old workplace...`

4. Downloaded the image for closer examination.
5. Used browser image zoom to inspect visible details.
6. Identified a workplace name displayed within the image.
7. Navigated to the Forgot Password functionality.
8. Entered the target account's registered email address in the controlled lab.
9. Submitted the answer obtained from the visual clue.
10. Successfully reset the account password and confirmed challenge completion.

**Security precaution:** The actual security question answer and account recovery details are intentionally redacted from this public report.

## 5. Technical Details

| Parameter | Observation |
|---|---|
| Challenge | Visual Geo Stalking |
| Image source | Public Photo Wall |
| Image uploader | `E=ma²` (Emma) |
| Image caption | My old workplace... |
| Information disclosed | Workplace identifier |
| Discovery technique | Visual image inspection and zoom |
| Affected functionality | Forgot Password |
| HTTP endpoint | `POST /rest/user/reset-password` |
| Security weakness | Predictable security question answer |

### Visual Information Disclosure

The uploaded photograph contained text identifying the user's former workplace.

The information was readable by examining the image at a higher zoom level. This demonstrated that sensitive information can be disclosed through image content even when no GPS coordinates or other metadata are present.

### Password Recovery Weakness

The Forgot Password functionality relied on a security question whose answer could be discovered through publicly available visual information.

This allowed the information obtained from the Photo Wall to be used in the account recovery workflow.

## 6. Security Impact

- **Account Takeover:** Attackers may reset a user's password if they can discover the corresponding security question answer.
- **Privacy Breach:** Images may reveal workplace details, organizational affiliations, and other personal information.
- **OSINT Exploitation:** Public photographs can provide clues for targeted reconnaissance.
- **Unauthorized Access:** Weak account recovery mechanisms can allow attackers to bypass the normal authentication process.
- **Reputational Damage:** Successful account compromise can undermine user confidence in the application.

## 7. Root Cause Analysis

### 7.1 Weak Security Questions

The security question relied on information that could be discovered through publicly available content.

### 7.2 Sensitive Visual Information Disclosure

The uploaded photograph exposed workplace-related information that the user may not have intended to share.

### 7.3 Insecure Account Recovery Design

The password recovery process relied on a knowledge-based answer that was not sufficiently resistant to OSINT-based discovery.

### 7.4 Insufficient Secondary Verification

The recovery workflow did not require an additional independent authentication factor in this lab scenario.

## 8. Recommended Remediation

### 8.1 Improve Account Recovery

- Avoid relying on security questions as the primary account recovery mechanism.
- Use verified email-based recovery with short-lived, single-use reset tokens.
- Implement MFA or another independent verification factor for sensitive recovery operations.
- Apply rate limiting and monitoring to password reset attempts.

### 8.2 Protect User Privacy

- Educate users about sensitive information visible in uploaded photographs.
- Warn users about sharing workplace identifiers, access badges, addresses, and organizational information.
- Provide privacy guidance before public image uploads.

### 8.3 Secure Image Upload Functionality

- Provide optional image privacy checks before publication.
- Allow users to crop or redact sensitive visual information.
- Avoid treating image metadata removal as sufficient protection because visible image content can still disclose sensitive details.

### 8.4 Monitor Account Recovery Activity

- Detect unusual password reset attempts.
- Apply rate limits and abuse prevention controls.
- Notify users when their account recovery details are changed.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots document the controlled lab assessment:

| Screenshot | Description |
|---|---|
| Screenshot 1 | Photo Wall displaying Emma's uploaded photograph and caption. |
| Screenshot 2 | Zoomed image showing the identifiable workplace clue, with sensitive information redacted. |
| Screenshot 3 | Forgot Password workflow, with the security answer hidden. |
| Screenshot 4 | Visual Geo Stalking challenge completion notification. |
| Screenshot 5 | Scoreboard showing successful challenge completion. |

**Evidence Directory:** `./Screenshots/`

## 10. Conclusion

The Visual Geo Stalking challenge was successfully completed by examining a publicly uploaded photograph, identifying sensitive workplace information, and demonstrating how that information could be used to answer a security question during password recovery.

This assessment highlights that sensitive information can be disclosed through ordinary visual content, not just metadata or application responses.

It also demonstrates why security questions should not be treated as reliable authentication factors and why secure account recovery mechanisms are essential.

## 11. Disclaimer

This assessment was performed exclusively within the intentionally vulnerable OWASP Juice Shop training environment for educational and cybersecurity learning purposes.

All testing activities were conducted in a controlled lab environment. Sensitive account recovery information has been redacted from this public documentation.
