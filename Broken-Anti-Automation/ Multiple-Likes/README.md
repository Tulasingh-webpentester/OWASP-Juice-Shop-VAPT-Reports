# OWASP Juice Shop – Multiple Likes

**Challenge:** Multiple Likes  
**Category:** Broken Anti-Automation  
**Platform:** OWASP Juice Shop  
**Vulnerability:** Race Condition  
**Status:** Successfully Solved

## Overview

The Multiple Likes challenge demonstrates a Race Condition vulnerability in the product review system. By sending multiple parallel requests, the application's one-like-per-user restriction was bypassed, allowing the same user to like a review multiple times.

## Testing Summary

- Created a product review using a test account.
- Identified the target review ID.
- Sent 50 parallel requests using Bash and cURL.
- Successfully triggered the race condition.
- Observed the same user liking the review 8 times.
- Verified successful challenge completion on the scoreboard.

## Impact

- Manipulation of product popularity and like counts.
- Duplicate database entries.
- Potential data integrity issues and resource consumption.

## Remediation

- Implement a unique database constraint on `(reviewId, userId)`.
- Use database transactions and appropriate locking.
- Implement API-level rate limiting.

## Tools Used

- Burp Suite
- Bash
- cURL
- Web Browser

## PDF Report

📄 [View Multiple Likes VAPT Report (PDF)](Multiple-Likes-VAPT-Report.pdf)
