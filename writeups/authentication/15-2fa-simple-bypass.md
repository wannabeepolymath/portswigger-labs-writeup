# 15. 2FA simple bypass

**Topic:** Authentication  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

After password authentication, the application allows direct access to the account page before the second factor is completed.

## Exploitation Steps

1. Log in with valid first-factor credentials.
2. Observe that the application redirects to a 2FA verification page.
3. Change the URL directly to /my-account.
4. Confirm access to the authenticated account without submitting the 2FA code.

## Payloads Used

```text
GET /my-account after first-factor login
```

## Impact

The second factor is ineffective if protected pages trust the partial authentication session.

## Mitigation Techniques

Track authentication state server-side and require completed MFA before granting access to any authenticated route.

## Key Learning

MFA must be enforced across authorization checks, not just through the visible login flow.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 15](../../screenshots/15-authentication-2fa-simple-bypass.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
