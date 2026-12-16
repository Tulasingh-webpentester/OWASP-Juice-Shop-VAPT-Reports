# OWASP Juice Shop – Leaked Unsafe Product

**Category:** Sensitive Data Exposure / SQL Injection  
**Challenge:** Leaked Unsafe Product  
**Target:** `http://127.0.0.1:3000`  
**Tools:** Burp Suite, Web Browser, Google Search  
**Status:** Successfully Solved

[📄 View / Download Full VAPT Report (PDF)](./Leaked-Unsafe-Product-Report.pdf)

## 1. Overview

The challenge involved identifying a removed unsafe product by exploiting SQL Injection in the product search functionality. OSINT research was then used to locate publicly leaked ingredient information, which was reported through the shop's customer feedback mechanism.

## 2. Testing Methodology

- Tested the product search functionality for SQL Injection.
- Retrieved product records, including a soft-deleted product named **Rippertuer Special Juice**.
- Used a targeted Google search to locate related ingredient information on Pastebin.
- Identified the ingredients described in the leak as dangerous.
- Submitted the findings through the Contact Us feedback form.
- Verified successful challenge completion.

## 3. Technical Details

- **Vulnerable Endpoint:** `GET /rest/products/search?q=`
- **Vulnerability:** SQL Injection
- **Affected Functionality:** Product search
- **Exposed Record:** Soft-deleted product (Rippertuer Special Juice)
- **Additional Technique:** OSINT using public Pastebin content

The SQL Injection allowed retrieval of records that were not normally displayed in the shop, including the removed product.

## 4. Security Impact

- Exposure of records that should not be available through normal application functionality.
- Disclosure of potentially sensitive product and ingredient information.
- Potential customer health and safety consequences if unsafe products are sold.
- Reputational and legal risks arising from internal information exposure.

## 5. Root Cause

- Unsafe construction of database queries using user-controlled search input.
- Insufficient protection of database records that are excluded from normal application views.
- Exposure of internal product information through a publicly accessible paste service.

## 6. Recommended Remediation

- Use parameterized queries or prepared statements.
- Enforce server-side access controls and business rules when retrieving product records.
- Apply data minimization and restrict access to archived or deleted records.
- Establish policies to prevent disclosure of confidential information on public platforms.
- Review product safety information and supplier data-handling practices.

## 7. Evidence

Screenshots are available in the [`Screenshots/`](./Screenshots/) directory.

- SQL Injection testing in Burp Suite.
- Response containing the removed product record.
- OSINT findings from the public paste.
- Customer feedback submission.
- Successful challenge completion notification.

## 8. Conclusion

The challenge was successfully completed by combining SQL Injection testing with OSINT research. It demonstrates how insecure database queries and publicly exposed internal information can reveal records that should not be accessible and may create serious product-safety risks.

**Disclaimer:** This assessment was performed in the intentionally vulnerable OWASP Juice Shop lab environment for educational purposes only.
