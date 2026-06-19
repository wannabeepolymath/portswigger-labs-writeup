# 11. Basic clickjacking with CSRF token protection

**Topic:** Clickjacking  
**Level:** Apprentice  
**Status:** Verified solved - optional topic  
**Lab Link:** [Basic clickjacking with CSRF token protection](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The account page can be framed by an attacker. A transparent iframe is aligned over a decoy button so the victim unknowingly clicks the real delete-account button.

## Exploitation Steps

1. Log in and identify the Delete account button position.
2. Host an exploit page containing the victim account page in a transparent iframe.
3. Place a visible decoy button over the real framed button.
4. Deliver the exploit to the victim and confirm the account deletion action fires.

## Payloads Used

```text
<iframe src="https://LAB.web-security-academy.net/my-account" style="opacity:0.0001;position:absolute;top:0;left:0"></iframe>
```

## Impact

Victims can be tricked into performing sensitive actions even when the action itself uses a valid CSRF token.

## Mitigation Techniques

Use frame-ancestors in CSP or X-Frame-Options, and require re-authentication or explicit confirmation for destructive actions.

## Key Learning

CSRF tokens do not stop UI redress attacks when the legitimate page can be framed.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 11](../../screenshots/11-clickjacking-basic-clickjacking-with-csrf-token-protection.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
