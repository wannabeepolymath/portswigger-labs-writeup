# 25. Bypassing rate limits via race conditions

**Topic:** Race Conditions  
**Level:** Practitioner  
**Status:** Verified solved - optional topic  
**Lab Link:** [Bypassing rate limits via race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-bypassing-rate-limits)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The login rate limit increments too late in the workflow. Simultaneous password attempts can be processed before the rate-limit state is updated.

## Exploitation Steps

1. Prepare concurrent login attempts for the target account.
2. Send the batch in parallel so several attempts reach verification at the same time.
3. Identify the successful password from the responses.
4. Use the account access to complete the lab objective.

## Payloads Used

```text
Parallel POST /login requests
```

```text
Winning password recorded locally: superman
```

## Impact

Rate-limit bypass enables credential attacks that should have been blocked.

## Mitigation Techniques

Apply rate limits before expensive authentication checks and update counters atomically.

## Key Learning

Security counters must be race-safe; otherwise concurrency turns a limit into a suggestion.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 25](../../screenshots/25-race-conditions-bypassing-rate-limits-via-race-conditions.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
