# 26. Basic SSRF against the local server

**Topic:** SSRF  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The stock checker fetches the URL supplied in the stockApi parameter. Pointing it at localhost reaches the internal admin interface from the server side.

## Exploitation Steps

1. Capture a stock-check request.
2. Replace the stockApi URL with the localhost admin URL.
3. Use the internal delete-user endpoint for carlos.
4. Confirm the lab solves after the server-side request is made.

## Payloads Used

```text
stockApi=http://localhost/admin/delete?username=carlos
```

## Impact

SSRF can access internal services that are unreachable directly from the internet.

## Mitigation Techniques

Use strict URL allow-lists, block loopback/private IP ranges, and separate internal admin services from user-triggered fetch functionality.

## Key Learning

Server-side fetch features must treat URLs as high-risk input.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 26](../../screenshots/26-ssrf-basic-ssrf-against-the-local-server.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
