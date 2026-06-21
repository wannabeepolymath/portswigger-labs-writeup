# 24. Limit overrun race conditions

**Topic:** Race Conditions  
**Level:** Apprentice  
**Status:** Verified solved - optional topic  
**Lab Link:** [Limit overrun race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The coupon redemption limit is checked in a non-atomic workflow. Parallel submissions pass the limit check before the application updates the redemption count.

## Exploitation Steps

1. Log in and add the target item to the cart.
2. Prepare many identical coupon-redemption requests.
3. Send the requests in parallel using a race workflow.
4. Confirm multiple discounts are applied and checkout succeeds.

## Payloads Used

```text
Parallel POST /cart/coupon requests with the same coupon code
```

## Impact

Race windows can bypass per-user limits and cause financial loss.

## Mitigation Techniques

Use atomic transactions, row-level locks, idempotency keys, and server-side invariant checks at commit time.

## Key Learning

A correct-looking limit check can still fail when multiple requests execute concurrently.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 24](../../screenshots/24-race-conditions-limit-overrun-race-conditions.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
