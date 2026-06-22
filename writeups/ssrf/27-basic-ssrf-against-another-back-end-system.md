# 27. Basic SSRF against another back-end system

**Topic:** SSRF  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The vulnerable stock checker can access a private back-end network. Scanning the internal address range identifies the admin service and allows user deletion.

## Exploitation Steps

1. Capture the stock-check request.
2. Iterate stockApi across the 192.168.0.0/24 range on port 8080.
3. Identify the back-end host that returns the admin interface.
4. Submit the internal delete request for carlos.

## Payloads Used

```text
stockApi=http://192.168.0.X:8080/admin/delete?username=carlos
```

## Impact

SSRF can map and exploit internal network services from the application server's trust position.

## Mitigation Techniques

Block private address ranges, proxy outbound requests through allow-listed destinations, and monitor internal service access patterns.

## Key Learning

SSRF frequently combines internal network discovery with privileged internal endpoints.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 27](../../screenshots/27-ssrf-basic-ssrf-against-another-back-end-system.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
