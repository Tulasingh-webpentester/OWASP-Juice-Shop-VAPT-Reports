
# OWASP Juice Shop – User Credentials (SQL Injection)

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Injection – SQL Injection

**Challenge:** User Credentials

**Vulnerability Type:** UNION-Based SQL Injection | Credential Disclosure

**Affected Endpoint:** GET /rest/products/search?q=

**Tool:** Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed – Main and Coding Challenges

## 1. Executive Summary

This report documents a UNION-based SQL Injection vulnerability in the OWASP Juice Shop product search endpoint.

The vulnerability allowed user-controlled search input to manipulate the SQL query and retrieve sensitive information from the Users table, including email addresses and MD5 password hashes.

The associated coding challenge demonstrated the importance of parameterized queries for preventing SQL Injection.

## 2. Objective

Demonstrate how a SQL Injection vulnerability in the product search endpoint can expose sensitive user credential information.

## 3. Technical Execution

### A. Endpoint Identification

- Identified the product search endpoint as an injection point.
- Examined the search functionality through the web browser.
- Observed SQL query behavior during testing.

### B. UNION-Based SQL Injection

- Determined the original query's column structure.
- Constructed a UNION SELECT payload targeting the Users table.
- Executed the crafted payload directly through the browser URL.
- Retrieved user email addresses and MD5 password hashes.
- Verified successful challenge completion.

**Affected Endpoint:**

`GET /rest/products/search?q=`

**Extracted Information:**

- User email addresses.
- MD5 password hashes.

**Security Note:** Actual email addresses and password hashes have been redacted from this public report.

### C. Coding Challenge – Find It

- Examined the source code in `routes/search.ts`.
- Identified direct concatenation of user-controlled search criteria into the SQL query.
- Located the vulnerable query construction.

### D. Coding Challenge – Fix It

- Selected the parameterized-query remediation.
- Completed the challenge using Sequelize's replacements mechanism.
- Verified successful challenge completion.

## 4. Security Impact

- Exposure of user email addresses and password hashes.
- Potential account compromise if weak password hashes are recovered.
- Increased risk of unauthorized account access.
- Potential exposure of additional application data through SQL Injection.

## 5. Root Cause

- Direct concatenation of user-controlled input into SQL statements.
- Lack of parameterized query execution.
- Insufficient separation between SQL instructions and user-supplied data.

## 6. Recommended Remediation

- Use Sequelize replacements or bind parameters.
- Avoid dynamically concatenating user input into SQL queries.
- Apply server-side input validation.
- Follow database least-privilege principles.
- Store passwords using a modern adaptive password-hashing algorithm.
- Monitor suspicious search requests and database access patterns.

## 7. Evidence

The accompanying PDF includes:

- Browser URL showing the SQL Injection test.
- Sanitized JSON response demonstrating credential disclosure.
- Find It coding challenge evidence.
- Fix It coding challenge evidence.
- Successful challenge notification.
- Scoreboard completion indicator.

## 8. Professional Lab Report

[View User Credentials SQL Injection Report](./User-Credentials-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
