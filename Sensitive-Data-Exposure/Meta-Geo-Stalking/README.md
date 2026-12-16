# OWASP Juice Shop – Meta Geo Stalking

**Web Application Security Assessment | VAPT Lab Report**

[📄 View / Download Full VAPT Report (PDF)](./Meta-Geo-Stalking-Report.pdf)

---

## 1. Assessment Overview

| Field | Details |
|---|---|
| Application | OWASP Juice Shop |
| Challenge | Meta Geo Stalking |
| Vulnerability Category | Sensitive Data Exposure |
| Additional Security Weakness | Insecure Account Recovery |
| Affected Component | Photo Wall / Image Upload |
| Target | `http://127.0.0.1:3000/#/photo-wall` |
| Assessment Type | Web Application Security Testing |
| Testing Environment | Localhost / Controlled Lab |
| Tools Used | Kali Linux, ExifTool, Google Maps |
| Difficulty | Beginner |
| Result | Successfully Solved |

## 2. Executive Summary

The Meta Geo Stalking challenge demonstrates the privacy and account security risks associated with exposing sensitive metadata in publicly uploaded images.

During the assessment, an image uploaded to the OWASP Juice Shop Photo Wall was downloaded and inspected using ExifTool. The image contained EXIF metadata, including GPS location information.

The extracted location information was analyzed using Google Maps to identify the geographical location associated with the image.

This information was then used to answer the target user's security question through the application's Forgot Password mechanism. The password reset process was successfully completed in the controlled laboratory environment.

This assessment highlights how exposed image metadata and weak account recovery mechanisms can be combined to compromise user accounts.

## 3. Assessment Objective

The primary objectives were:

- Identify sensitive metadata in publicly accessible uploaded images.
- Extract GPS information from image EXIF metadata.
- Understand the privacy risks of location disclosure.
- Analyze the security of knowledge-based account recovery.
- Validate the password reset workflow in the controlled lab.
- Recommend appropriate security controls.

## 4. Testing Methodology

**Step 1 – Photo Wall Inspection**

- Accessed the OWASP Juice Shop application.
- Navigated to the Photo Wall page.
- Identified the image uploaded by the target user.
- Examined the associated image caption.

**Step 2 – Image Download**

- Downloaded the publicly accessible image from the Photo Wall.
- Saved the image locally for metadata analysis.

**Step 3 – EXIF Metadata Analysis**

- Used ExifTool to inspect the downloaded image.
- Examined available EXIF metadata fields.
- Identified GPS latitude and longitude information embedded in the image.

**Step 4 – Geographical Location Identification**

- Analyzed the extracted GPS information using Google Maps.
- Identified the geographical location associated with the image.
- Determined that the location provided a clue relevant to the user's security question.

**Step 5 – Password Recovery Validation**

- Navigated to the application's Forgot Password page.
- Entered the target account email address.
- Used the location information to answer the security question.
- Successfully completed the password reset process in the lab.

**Step 6 – Challenge Verification**

- Accessed the OWASP Juice Shop Score Board.
- Verified successful completion of the Meta Geo Stalking challenge.

## 5. Technical Analysis

| Parameter | Description |
|---|---|
| Vulnerability | Sensitive Metadata Exposure |
| Affected Component | Image Upload / Photo Wall |
| Metadata Type | EXIF GPS Information |
| Discovery Technique | Metadata Analysis |
| Analysis Tool | ExifTool |
| Location Analysis | Google Maps |
| Additional Weakness | Predictable Security Question |
| Account Recovery | Forgot Password Mechanism |
| Validation | Successful password reset in the lab |

### Technical Explanation

EXIF (Exchangeable Image File Format) metadata stores information associated with digital images.

Depending on the device and image-processing workflow, metadata may include:

- GPS latitude and longitude.
- Date and time information.
- Camera or device details.
- Image orientation and other technical attributes.

When an application publishes uploaded images without removing sensitive metadata, users may be able to retrieve information that was not intended for public disclosure.

In this challenge, GPS metadata provided geographical information that helped identify the answer to a security question.

The issue demonstrates how seemingly harmless image uploads can reveal sensitive information and contribute to account recovery attacks.

## 6. Security Impact

Potential security consequences include:

- **Location Disclosure:** GPS metadata may reveal locations associated with uploaded photographs.
- **Privacy Violation:** Personal activities and frequently visited locations may become identifiable.
- **Targeted OSINT Attacks:** Publicly accessible image metadata can assist targeted information gathering.
- **Account Takeover:** Weak security questions may allow attackers to reset account passwords.
- **Identity Misuse:** Compromised accounts may be used for unauthorized activities.

**Impact Assessment:** The severity depends on the sensitivity of the exposed location information and the security of the account recovery process.

## 7. Root Cause

The primary security weaknesses identified were:

- **EXIF Metadata Not Removed:** Uploaded images retained sensitive GPS information.
- **Insufficient Upload Processing:** Sensitive metadata was not adequately sanitized before public distribution.
- **Weak Security Questions:** The account recovery process relied on information that could be discovered through OSINT.
- **Insufficient Recovery Protection:** Additional verification controls were not sufficient to prevent the demonstrated password reset.

## 8. Recommended Remediation

1. Strip GPS coordinates and other sensitive EXIF metadata from uploaded images on the server side.
2. Re-encode uploaded images before storing or publishing them.
3. Validate and securely process all uploaded files.
4. Avoid relying on publicly discoverable information for account recovery.
5. Replace knowledge-based security questions with secure recovery methods.
6. Require verified email or another strong authentication factor for password resets.
7. Implement multi-factor authentication (MFA).
8. Apply rate limiting and monitoring to password recovery endpoints.
9. Notify users about sensitive metadata risks when uploading images.
10. Conduct regular security reviews of file-upload and account-recovery functionality.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots provide evidence of the assessment:

| Evidence | Description |
|---|---|
| Screenshot 01 | Photo Wall displaying the target user's uploaded image. |
| Screenshot 02 | ExifTool output showing the presence of GPS metadata. |
| Screenshot 03 | Google Maps location identification. |
| Screenshot 04 | Forgot Password workflow in the controlled lab. |
| Screenshot 05 | Successful challenge completion notification and Score Board. |

**Evidence Directory:** `./Screenshots/`

**Security Note:** Redact exact GPS coordinates, personal information, email addresses where appropriate, and account recovery answers before publishing screenshots or reports.

## 10. Conclusion

The Meta Geo Stalking challenge was successfully completed by identifying GPS information embedded in a publicly accessible image and demonstrating how the exposed location information could be used to answer a security question in the laboratory environment.

This assessment highlights the risks of retaining sensitive metadata in uploaded images and relying on predictable information for account recovery.

Removing sensitive EXIF metadata, implementing secure password recovery mechanisms, and introducing stronger authentication controls can significantly reduce these risks.

## 11. Disclaimer

This assessment was performed exclusively in a controlled OWASP Juice Shop laboratory environment for educational and cybersecurity learning purposes.

No unauthorized systems or applications were targeted.

---

**Project:** OWASP Juice Shop – VAPT Reports  
**Category:** Sensitive Data Exposure  
**Focus Area:** EXIF Metadata | OSINT | Account Recovery Security  
**Assessment Status:** Successfully Completed
