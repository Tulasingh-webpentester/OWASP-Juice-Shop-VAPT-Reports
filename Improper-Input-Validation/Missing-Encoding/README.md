
# OWASP Juice Shop – Missing Encoding

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Improper Input Validation

**Challenge:** Missing Encoding

**CWE:** CWE-177 – Improper Handling of URL Encoding (Hex Encoding)

**Affected Component:** Photo Wall – Image Retrieval

**Affected Resource:** `/assets/public/images/uploads/[filename].jpg`

**Tool:** Web Browser | Developer Tools

**Environment:** Local Authorized Lab

**Status:** Successfully Completed

## 1. Executive Summary

The assessment identified improper handling of reserved URL characters in image filenames within the OWASP Juice Shop Photo Wall functionality.

An image belonging to Bjoern's cat appeared broken because its filename contained unencoded `#` characters.

Browser inspection revealed that these characters were interpreted as URL fragment delimiters rather than filename data.

By replacing the unencoded `#` characters with their URL-encoded representation `%23`, the intended image resource was successfully retrieved.

This demonstrated an improper URL encoding issue affecting image resource retrieval.

## 2. Vulnerability Description

The application references image URLs containing filenames with reserved URL characters without properly encoding those characters.

During testing, the image filename contained `#` characters.

In a URL, `#` identifies the beginning of a fragment. Browsers do not transmit the fragment portion to the server as part of the HTTP request.

Consequently, the original image URL did not correctly reference the intended filename, resulting in a broken image.

## 3. Proof of Concept (PoC)

1. Navigated to the Photo Wall functionality in OWASP Juice Shop.
2. Identified the broken image belonging to Bjoern's cat.
3. Right-clicked the broken image and selected Inspect.
4. Inspected the HTML `<img>` element and identified unencoded `#` characters in the image filename.
5. Copied the image resource URL.
6. Replaced the unencoded `#` characters with `%23`.
7. Opened the modified URL in the browser.
8. Verified that the intended image loaded successfully.
9. Confirmed successful challenge completion through the Juice Shop scoreboard.

**Original URL Behavior:**

The unencoded `#` characters were interpreted as fragment delimiters.

**Modified URL Behavior:**

The encoded `%23` characters were correctly included as part of the requested filename.

## 4. Technical Analysis

| Parameter | Observation |
|---|---|
| Affected Functionality | Photo Wall |
| Affected Resource | Uploaded Image |
| Reserved Character | `#` |
| URL-Encoded Representation | `%23` |
| Original Behavior | Image failed to load |
| Modified Behavior | Image loaded successfully |
| Testing Method | Browser Developer Tools |

## 5. Security Impact

The issue causes image retrieval failures when filenames contain reserved URL characters that are not properly encoded.

Potential consequences include:

- Broken image references.
- Inconsistent image retrieval behavior.
- Incorrect URL construction when filenames contain reserved characters.

No unauthorized access, sensitive data disclosure, or server-side compromise was demonstrated during this assessment.

## 6. Root Cause Analysis

The issue occurs because reserved `#` characters are not properly URL-encoded when used in image filenames within resource URLs.

The browser interprets these characters as fragment delimiters rather than filename data.

This prevents the complete intended filename from being included in the HTTP request.

## 7. Remediation Recommendations

- Apply proper URL encoding to individual filename components before constructing image URLs.
- Use JavaScript's `encodeURIComponent()` for filename components.
- Implement server-side filename validation and normalization during file uploads.
- Consider generating server-controlled filenames instead of directly using user-supplied filenames.
- Test image retrieval with reserved URL characters, including `#`, `?`, and `%`.
- Avoid double encoding or inconsistent decoding of URL components.

## 8. Evidence and Screenshots

**Screenshot 1 – HTML Element Inspection**

Browser Developer Tools showing the broken image element and unencoded `#` characters in the image filename.

**Screenshot 2 – Successful Image Retrieval**

The modified image URL containing `%23` successfully retrieves and displays the intended image.

**Screenshot 3 – Challenge Completion**

Juice Shop challenge solved notification and scoreboard displaying the Missing Encoding challenge as completed.

## 9. Conclusion

[View Missing Encoding Report](./Missing-Encoding-Report.pdf)
The Missing Encoding challenge demonstrated how improper handling of reserved URL characters can prevent legitimate resources from being retrieved.

By URL-encoding the `#` characters as `%23`, the intended image was successfully loaded.

This exercise highlights the importance of correct URL construction, percent encoding, and consistent handling of reserved characters in web applications.

## 10. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.


