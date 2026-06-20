# 19. Unprotected admin functionality with unpredictable URL

**Topic:** Authorization (Access Control)  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The admin URL is randomized but leaked in client-side JavaScript. Once discovered, the endpoint still lacks proper access control.

## Exploitation Steps

1. Inspect page source and linked JavaScript.
2. Find the hidden administrator path embedded in the script.
3. Navigate directly to the discovered path.
4. Delete the target user.

## Payloads Used

```text
Leaked admin path from JavaScript
```

```text
GET /admin-*/delete?username=carlos
```

## Impact

Sensitive administrative functionality remains accessible to unauthorized users once the hidden path is discovered.

## Mitigation Techniques

Never expose privileged URLs to unauthorized clients, and enforce role checks on server-side handlers.

## Key Learning

Unpredictable URLs are not authorization; leaked client-side references make them discoverable.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 19](../../screenshots/19-authorization-access-control-unprotected-admin-functionality-with-unpredictable-url.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
