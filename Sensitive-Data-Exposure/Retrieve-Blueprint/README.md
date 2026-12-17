# OWASP Juice Shop – Retrieve Blueprint

**Category:** Sensitive Data Exposure / Publicly Accessible Sensitive Files  
**Challenge:** Retrieve Blueprint  
**Target:** `http://127.0.0.1:3000/assets/public/images/products/JuiceShop.stl`  
**Tools:** Web Browser, Terminal (wget, ExifTool)  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Retrieve-Blueprint-Report.pdf)

## 1. Overview

This challenge demonstrates the risks of storing proprietary files in publicly accessible web directories.

Metadata analysis of a product image revealed information about the software used to create the product. Further investigation identified an exposed 3D blueprint that could be downloaded directly without authentication.

## 2. Testing Methodology

- Identified the 3D-printed Juice Shop product.
- Downloaded its product image using `wget`.
- Analyzed the image metadata using ExifTool.
- Observed the `Make` metadata field identifying OpenSCAD.
- Investigated the publicly accessible product assets directory.
- Retrieved the exposed `JuiceShop.stl` blueprint through its direct URL.
- Verified successful challenge completion.

## 3. Technical Details

- **Exposed Directory:** `/assets/public/images/products/`
- **Exposed File:** `JuiceShop.stl`
- **Vulnerability:** Sensitive file exposure
- **Discovery Technique:** Image metadata analysis
- **Access Control:** Blueprint accessible without authentication

**Commands used:**

```bash
wget http://127.0.0.1:3000/assets/public/images/products/3d_keychain.jpg

exiftool 3d_keychain.jpg
```

The image metadata provided a clue about the product's creation software. The investigation subsequently identified the blueprint in the publicly accessible assets directory.

## 4. Security Impact

- **Intellectual Property Exposure:** Proprietary product designs may be copied without authorization.
- **Financial Loss:** Competitors may reproduce products using exposed design files.
- **Business Risk:** Unauthorized distribution of product blueprints may reduce commercial advantage.

## 5. Root Cause

- Sensitive blueprint files were stored within a publicly accessible web directory.
- No effective access restrictions were applied to proprietary downloadable assets.
- Image metadata exposed additional information about the product's creation process.

## 6. Recommended Remediation

- Store proprietary blueprints outside the public web root.
- Enforce authentication and authorization before allowing sensitive file downloads.
- Remove unnecessary metadata from uploaded images.
- Apply restrictive access permissions to sensitive assets.
- Review publicly accessible directories for unintended file exposure.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- Product page showing the 3D-printed product.
- ExifTool output showing the OpenSCAD metadata.
- Browser evidence of the blueprint download.
- Successful challenge completion notification.

## 8. Conclusion

The challenge was successfully completed by combining image metadata analysis with direct file retrieval. It demonstrates how publicly accessible directories and insufficient file access controls can expose proprietary business assets.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational purposes only.
