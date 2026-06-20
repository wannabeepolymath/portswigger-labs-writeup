# 17. JWT authentication bypass via flawed signature verification

**Topic:** JWT  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [JWT authentication bypass via flawed signature verification](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The application accepts an unsigned token when the algorithm is set to none. The attacker modifies the claims and removes the signature requirement.

## Exploitation Steps

1. Capture the JWT from an authenticated request.
2. Edit the header to use alg none.
3. Change the subject claim to administrator.
4. Submit the unsigned token and delete the target user from the admin panel.

## Payloads Used

```text
{"alg":"none","typ":"JWT"}
```

```text
{"sub":"administrator"}
```

## Impact

Algorithm confusion allows token forgery and privilege escalation.

## Mitigation Techniques

Maintain a server-side allow-list of accepted algorithms, disallow none, and bind verification keys to expected algorithms.

## Key Learning

The algorithm in a token header must not be blindly trusted by the verifier.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 17](../../screenshots/17-jwt-jwt-authentication-bypass-via-flawed-signature-verification.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
