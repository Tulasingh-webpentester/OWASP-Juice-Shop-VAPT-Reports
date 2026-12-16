# OWASP Juice Shop – Forgotten Sales Backup

**Challenge:** Forgotten Sales Backup  
**Category:** Sensitive Data Exposure (Null Byte Injection)  
**Severity:** High  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/ftp/coupons_2013.md.bak`  
**Tools:** Burp Suite, Browser

[📄 View / Download Full VAPT Report (PDF)](./Forgotten-Sales-Backup-Report.pdf)

---

## 1. Overview

The Forgotten Sales Backup challenge demonstrates how improper URL decoding and weak file-extension validation can expose restricted backup files.

The `/ftp/` endpoint allowed specific file extensions, but a double-encoded null byte was used to bypass the validation mechanism and retrieve a `.bak` file containing business-sensitive coupon information.

## 2. Testing Methodology

1. Navigated to the `/ftp/` directory and identified `coupons_2013.md.bak`.
2. Attempted direct access and observed a `403 Forbidden` response.
3. Captured the request using Burp Suite Proxy.
4. Sent the request to Burp Repeater.
5. Modified the request path using a double-encoded null byte:

   `GET /ftp/coupons_2013.md.bak%2500.md`

6. Sent the modified request.
7. Observed a `200 OK` response containing the backup file contents.
8. Verified successful challenge completion.

## 3. Technical Details

| Parameter | Observation |
|---|---|
| Endpoint | `/ftp/` |
| HTTP Method | GET |
| Restricted File | `coupons_2013.md.bak` |
| Initial Response | `403 Forbidden` |
| Bypass Technique | Double-encoded Null Byte |
| Payload | `%2500.md` |
| Successful Response | `200 OK` |
| Exposed Data | Historical coupon codes |

### Bypass Explanation

- `%25` represents the encoded percent character.
- Double decoding can transform `%2500` into `%00`.
- Improper validation allowed the manipulated filename to pass the extension check.
- The observed application behavior resulted in access to the restricted backup file.

## 4. Security Impact

- **Sensitive Data Exposure:** Confidential business information became accessible.
- **Financial Risk:** Exposed coupon codes could potentially be misused.
- **Validation Bypass:** Improper URL decoding undermined the file-extension restriction.
- **Information Disclosure:** Backup files exposed through public directories may reveal historical or confidential data.

## 5. Root Cause

- Improper URL decoding and input normalization.
- Weak file-extension validation based on string suffixes.
- Insufficient handling of null bytes.
- Backup files stored inside a web-accessible directory.

## 6. Recommended Remediation

- Normalize and decode filenames exactly once before validation.
- Reject null bytes and unexpected control characters.
- Enforce a strict server-side filename allowlist.
- Resolve file paths safely and verify they remain within the intended directory.
- Store backup files outside the public web root.
- Apply least-privilege filesystem permissions.
- Add security tests for encoded and double-encoded path inputs.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | FTP directory listing showing the backup file. |
| 02 | Burp Repeater displaying the modified request. |
| 03 | Successful `200 OK` response with sensitive data redacted. |
| 04 | Forgotten Sales Backup challenge completion notification. |
| 05 | Scoreboard showing successful completion. |

**Evidence Directory:** `./Screenshots/`

## 8. Conclusion

The Forgotten Sales Backup challenge was successfully solved by exploiting improper handling of a double-encoded null byte to bypass file-extension validation and retrieve a restricted backup file.

This assessment highlights the importance of secure URL decoding, strict filename validation, safe file handling, and storing backup files outside publicly accessible directories.

## Disclaimer

Testing was performed exclusively in the OWASP Juice Shop lab environment for educational purposes. Sensitive business data has been omitted from this public documentation.
