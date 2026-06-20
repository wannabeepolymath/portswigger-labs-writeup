# 16. JWT authentication bypass via unverified signature

**Topic:** JWT  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [JWT authentication bypass via unverified signature](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The server trusts the JWT payload without validating the signature. Changing the subject claim to administrator grants administrator access.

## Exploitation Steps

1. Log in and capture the session JWT.
2. Decode the JWT header and payload.
3. Change the sub claim to administrator.
4. Send the modified token and access the admin panel.

## Payloads Used

```text
{"sub":"administrator"}
```

## Impact

Any user can forge identity claims and impersonate privileged accounts.

## Mitigation Techniques

Always verify JWT signatures, reject malformed tokens, and enforce expected algorithms and issuers.

## Key Learning

JWT payloads are only trustworthy after cryptographic validation.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 16](../../screenshots/16-jwt-jwt-authentication-bypass-via-unverified-signature.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
