# 22. Excessive trust in client-side controls

**Topic:** Business Logic Vulnerabilities  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Excessive trust in client-side controls](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The application trusts the item price submitted by the client when adding products to the cart. Modifying the request allows expensive products to be purchased cheaply.

## Exploitation Steps

1. Add the target product to the cart and intercept the request.
2. Change the price parameter to a low value.
3. Forward the request and review the cart total.
4. Checkout using available store credit.

## Payloads Used

```text
price=1
```

## Impact

Client-side price manipulation causes direct financial loss.

## Mitigation Techniques

Calculate prices server-side from trusted product records and ignore client-submitted pricing fields.

## Key Learning

Client controls can improve UX, but the server must remain the source of truth for business rules.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 22](../../screenshots/22-business-logic-vulnerabilities-excessive-trust-in-client-side-controls.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
