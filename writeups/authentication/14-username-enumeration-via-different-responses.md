# 14. Username enumeration via different responses

**Topic:** Authentication  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The login form returns different error messages for invalid usernames and incorrect passwords. This allows a valid username to be identified before brute-forcing the password.

## Exploitation Steps

1. Submit login attempts with candidate usernames and a fixed invalid password.
2. Compare the error responses to identify the valid username.
3. Use the valid username with candidate passwords.
4. Log in successfully once the correct password is found.

## Payloads Used

```text
Invalid username vs Incorrect password response comparison
```

## Impact

Account discovery makes password attacks faster and more reliable, especially when combined with weak passwords or missing rate limits.

## Mitigation Techniques

Use generic login errors, rate-limit attempts, add account lockout protections carefully, and monitor credential stuffing patterns.

## Key Learning

Small response differences can leak enough information to make authentication attacks practical.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 14](../../screenshots/14-authentication-username-enumeration-via-different-responses.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
