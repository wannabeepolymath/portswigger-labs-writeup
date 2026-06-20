# 18. Unprotected admin functionality

**Topic:** Authorization (Access Control)  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The admin panel is exposed at a predictable path and does not enforce access control. Browsing directly to the URL exposes administrative actions.

## Exploitation Steps

1. Browse common administrative paths.
2. Open /administrator-panel.
3. Use the exposed delete function for the target user.
4. Confirm the lab is solved.

## Payloads Used

```text
GET /administrator-panel
```

```text
GET /administrator-panel/delete?username=carlos
```

## Impact

Unauthenticated users can perform privileged actions.

## Mitigation Techniques

Apply server-side authorization checks to every administrative route and avoid relying on hidden URLs.

## Key Learning

Security by obscurity fails when authorization is not enforced on the endpoint itself.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 18](../../screenshots/18-authorization-access-control-unprotected-admin-functionality.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
