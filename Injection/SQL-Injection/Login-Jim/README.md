
# OWASP Juice Shop – Login Jim (SQL Injection)

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Injection – SQL Injection

**Challenge:** Login Jim

**Vulnerability Type:** SQL Injection | Authentication Bypass

**Affected Endpoint:** POST /rest/user/login

**Tool:** Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed – Main and Coding Challenges

## 1. Executive Summary

This report documents an SQL Injection vulnerability in the OWASP Juice Shop login functionality.

A crafted SQL injection payload in the email parameter bypassed the normal password verification condition, allowing authentication as Jim's test account without knowing the account password.

The associated coding challenge demonstrated the importance of parameterized SQL queries for preventing authentication bypass vulnerabilities.

## 2. Objective

Demonstrate how SQL Injection in the login functionality can bypass authentication for the Jim test account.

## 3. Technical Execution

### A. Target Identification

- Accessed the Juice Shop login page.
- Identified the login endpoint as the testing target.
- Examined the email and password input fields.

### B. SQL Injection Exploitation

- Entered a SQL injection payload in the email field.
- Supplied an arbitrary test value in the password field.
- Submitted the login request through the browser.
- Successfully authenticated as Jim's test account.
- Verified the account identity through the user interface.

**Affected Endpoint:**

`POST /rest/user/login`

**Test Payload:**

`jim@juice-sh.op'--`

**Testing Tool:** Web Browser

### C. Coding Challenge – Find It

- Examined the login-related source code.
- Identified unsafe SQL query construction.
- Located direct concatenation of user-controlled email input into the SQL statement.

### D. Coding Challenge – Fix It

- Selected the Sequelize parameter-binding remediation.
- Used parameterized values for email and password.
- Successfully completed the Fix It challenge.

## 4. Security Impact

- Unauthorized access to the targeted user account.
- Potential exposure of account-related information.
- Potential access to orders and other user-specific functionality.
- Risk of broader account compromise if the same vulnerability affects other accounts.

## 5. Root Cause

- Direct concatenation of user-controlled email input into SQL statements.
- Lack of parameterized query execution.
- Insufficient separation between SQL instructions and user-supplied data.

## 6. Recommended Remediation

- Use Sequelize bind parameters or prepared statements.
- Avoid dynamically concatenating user input into SQL queries.
- Validate authentication inputs on the server.
- Apply secure password verification practices.
- Enforce appropriate authentication and access controls.
- Monitor suspicious login requests.

## 7. Evidence

The accompanying PDF includes:

- Login form showing the SQL Injection test payload.
- Successful authentication as Jim's test account.
- Find It coding challenge evidence.
- Fix It coding challenge evidence.
- Successful challenge notification.
- Scoreboard completion indicator.

## 8. Professional Lab Report

[View Login Jim SQL Injection Report](./Login-Jim-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
