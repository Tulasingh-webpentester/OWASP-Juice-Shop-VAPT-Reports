# OWASP Juice Shop – Payback Time

**Platform:** OWASP Juice Shop  
**Category:** Improper Input Validation  
**Vulnerability:** Negative Quantity Manipulation  
**CWE:** CWE-20 – Improper Input Validation  
**Affected Endpoint:** `PUT /api/BasketItems/{id}`  
**Affected Parameter:** `quantity`  
**Testing Tool:** Burp Suite  
**Status:** Successfully Solved

---

## 1. Executive Summary

A business logic validation weakness was identified in the OWASP Juice Shop shopping basket functionality.

The application accepted a negative product quantity through the basket update API. By modifying the `quantity` parameter to `-999`, it was possible to manipulate the order calculation and generate a negative total price.

The application subsequently accepted the order, resulting in successful completion of the Payback Time challenge.

## 2. Proof of Concept (PoC)

**Testing Steps:**

1. Added a product, such as Apple Juice, to the shopping basket.
2. Intercepted the `PUT /api/BasketItems/{id}` request using Burp Suite.
3. Sent the intercepted request to Burp Suite Repeater.
4. Modified the JSON request body by changing the `quantity` parameter to `-999`.
5. Forwarded the modified request to the server.
6. Observed that the server accepted the request and returned `200 OK`.
7. Proceeded to checkout and observed a negative total price of `-1969.55¤` in the Order Summary.
8. Placed the order successfully.
9. Observed the successful Payback Time challenge notification.

**Modified JSON Payload:**

```json
{
  "quantity": -999
}
```

## 3. Technical Analysis

**Observed Server Behavior:**

| Parameter | Result |
|---|---|
| Affected Endpoint | `PUT /api/BasketItems/{id}` |
| Original Quantity | Positive product quantity |
| Modified Quantity | `-999` |
| HTTP Status | `200 OK` |
| Order Total | `-1969.55¤` |
| Final Result | Order successfully placed |

The server accepted a negative quantity without enforcing appropriate validation. This allowed the basket calculation to produce an invalid negative order total.

## 4. Security Impact

Potential consequences include:

- Manipulation of shopping basket calculations.
- Generation of invalid negative order totals.
- Financial discrepancies in order processing.
- Abuse of purchasing and checkout workflows.
- Potential integrity issues in order records.

*Note: A negative order total and successful order placement were demonstrated. Actual financial loss or payment bypass was not independently established.*

## 5. Root Cause

The basket update endpoint does not adequately enforce server-side validation of the `quantity` parameter before updating basket items and calculating order totals.

The backend accepts negative quantity values instead of restricting the parameter to valid positive integers.

## 6. Remediation

- Enforce server-side validation requiring product quantities to be positive integers.
- Reject negative, zero, fractional, and otherwise invalid quantity values.
- Implement appropriate minimum and maximum quantity limits.
- Recalculate order totals on the server using trusted product pricing data.
- Validate basket contents before checkout and order creation.
- Implement automated tests for negative quantities and boundary values.
- Return `400 Bad Request` for invalid quantity values.

## 7. Evidence

| Screenshot | Description |
|---|---|
| 01 | Modified basket request showing `quantity: -999` in Burp Suite Repeater |
| 02 | Server response showing `200 OK` |
| 03 | Order Summary displaying the negative total price |
| 04 | Order placement process and resulting order state |
| 05 | Successful Payback Time challenge notification |
| 06 | Scoreboard showing the completed challenge |

**Evidence Folder:** `Evidence/`

## 8. Professional Lab Report

[View Payback Time Report (PDF)](Payback-Time-VAPT-Report.pdf)

---

**Disclaimer:** This assessment was conducted exclusively in an authorized local OWASP Juice Shop lab environment for educational purposes.
