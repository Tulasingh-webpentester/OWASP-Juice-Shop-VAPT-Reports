# OWASP Juice Shop – Blocked RCE DoS

**Vulnerability Category:** Insecure Deserialization  
**Challenge:** Blocked RCE DoS  
**Affected Parameter:** `orderLinesData`  
**Attack Classification:** Remote Code Execution (RCE) / Denial of Service (DoS)  
**Testing Environment:** OWASP Juice Shop – Local Lab  
**Status:** Successfully Solved

---

## Overview

This assessment documents the Blocked RCE DoS challenge in OWASP Juice Shop. The objective was to identify the application's handling of serialized input and trigger its detection mechanism for an RCE-based denial-of-service attack.

The challenge was completed by submitting a crafted JavaScript payload through the `orderLinesData` parameter. The application's success notification and Score Board confirmed completion of the challenge.

## Technical Details

| Attribute | Details |
|---|---|
| Input Parameter | `orderLinesData` |
| Vulnerability Area | Insecure Deserialization |
| Attack Scenario | RCE-based DoS |
| Validation | Challenge success notification and Score Board |

The submitted input represented an immediately invoked JavaScript function containing an infinite loop. If interpreted as executable code in a server-side process, this type of construct could cause prolonged execution and affect process availability.

**Assessment limitation:** Successful challenge completion confirms that the intended detection condition was triggered. It does not independently establish arbitrary code execution or service-wide denial of service.

## Security Impact

Unsafe processing or execution of attacker-controlled serialized data may expose an application to:

- Server-side resource exhaustion.
- Unresponsive application workers or processes.
- Degraded service availability.
- Potential denial of service affecting legitimate users.

Actual impact depends on the execution context and implemented security controls.

## Remediation

- Avoid executing or evaluating untrusted input.
- Use safe JSON parsing and strict schema validation.
- Validate serialized order-related data on the server.
- Apply execution timeouts and resource limits.
- Keep application dependencies and runtime components updated.
- Include insecure deserialization and code-execution scenarios in security testing.

## Evidence

| Evidence | Description |
|---|---|
| [Screenshot 01](./Screenshots/request-payload.png) | Request containing the challenge input |
| [Screenshot 02](./Screenshots/challenge-solved.png) | Successful challenge notification |
| [Screenshot 03](./Screenshots/scoreboard.png) | Score Board completion verification |

## Detailed Assessment Report

[View / Download – Blocked RCE DoS VAPT Report (PDF)](./Blocked-RCE-DoS-Report.pdf)

---

**Project:** OWASP Juice Shop – VAPT Assessment  
**Assessment Type:** Authorized Security Testing  
**Environment:** Local Lab
