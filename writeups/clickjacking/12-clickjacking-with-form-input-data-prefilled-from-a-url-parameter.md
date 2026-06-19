# 12. Clickjacking with form input data prefilled from a URL parameter

**Topic:** Clickjacking  
**Level:** Apprentice  
**Status:** Verified solved - optional topic  
**Lab Link:** [Clickjacking with form input data prefilled from a URL parameter](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The account page accepts an email value from the URL and renders it in the form. Clickjacking causes the victim to submit an attacker-chosen email update.

## Exploitation Steps

1. Open the account page with the email parameter prefilled.
2. Frame the page on the exploit server.
3. Align a decoy button over the real Update email button.
4. Deliver the exploit to the victim so the framed form is submitted.

## Payloads Used

```text
/my-account?email=attacker@evil-user.net
```

## Impact

A victim can be induced to change account data to attacker-controlled values.

## Mitigation Techniques

Prevent framing with CSP frame-ancestors, ignore sensitive form values supplied by URL parameters, and require explicit user confirmation.

## Key Learning

Prefilled state plus clickjacking can turn a single click into an account-setting change.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 12](../../screenshots/12-clickjacking-clickjacking-with-form-input-data-prefilled-from-a-url-parameter.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
