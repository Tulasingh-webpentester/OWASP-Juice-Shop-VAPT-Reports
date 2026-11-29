
# OWASP Juice Shop – Login Admin (SQL Injection)

**Platform:** OWASP Juice Shop v20.2.0

**Category:** Injection – SQL Injection

**Challenge:** Login Admin

**Difficulty:** 2 Stars

**Vulnerability Type:** SQL Injection | Authentication Bypass

**Affected Endpoint:** POST /rest/user/login

**Tool:** Web Browser

**Environment:** Local Authorized Lab

**Status:** Successfully Completed – Main and Coding Challenges

## 1. Executive Summary

This report documents an SQL Injection vulnerability in the OWASP Juice Shop login functionality.

A crafted SQL injection payload manipulated the email parameter and bypassed the normal password verification condition, resulting in successful authentication as the administrator account.

The associated coding challenge demonstrated the importance of using parameterized SQL queries to prevent authentication bypass vulnerabilities.

## 2. Objective

Demonstrate how SQL Injection in the login functionality can bypass administrator authentication without knowing the administrator's password.

## 3. Technical Execution

### A. Target Identification

- Accessed the Juice Shop login page.
- Identified the login endpoint as the testing target.
- Examined the email and password input fields.

### B. SQL Injection Exploitation

- Entered a Boolean-based SQL injection payload in the email field.
- Supplied an arbitrary test value in the password field.
- Submitted the login request through the browser.
- Successfully authenticated as the administrator account.
- Verified access to the administration functionality.

**Affected Endpoint:**

`POST /rest/user/login`

**Test Payload:**

`' OR 1=1--`

**Testing Tool:** Web Browser

### C. Coding Challenge – Find It

- Examined the login-related source code.
- Identified unsafe SQL query construction.
- Located direct concatenation of user-controlled email input into the SQL query.

### D. Coding Challenge – Fix It

- Selected the Sequelize parameter-binding remediation.
- Verified the challenge's secure query construction fix.
- Successfully completed the coding challenge.

## 4. Security Impact

- Unauthorized administrator account access.
- Authentication bypass without the administrator's password.
- Potential access to administrative functionality.
- Potential exposure or modification of application data.

## 5. Root Cause

- Direct concatenation of user-controlled email input into SQL statements.
- Lack of parameterized query execution.
- Insufficient separation between SQL instructions and user-supplied data.

## 6. Recommended Remediation

- Use Sequelize bind parameters or prepared statements.
- Never concatenate user-controlled input directly into SQL queries.
- Validate authentication inputs on the server.
- Apply secure password verification practices.
- Enforce least-privilege access controls.
- Monitor suspicious authentication requests.

## 7. Evidence

The accompanying PDF includes:

- Login form showing the SQL injection test payload.
- Successful administrator authentication evidence.
- Administration page access.
- Find It coding challenge evidence.
- Fix It coding challenge evidence.
- Successful challenge notification and scoreboard indicator.

## 8. Professional Lab Report

[View Login Admin SQL Injection Report](./Login-Admin-Report.pdf)

## 9. Scope Disclaimer

All testing was performed exclusively in an authorized local OWASP Juice Shop environment for educational purposes.
