# 09. Reflected XSS into HTML context with nothing encoded

**Topic:** XSS  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The search term is reflected directly into the HTML response without output encoding. A script tag executes when the response renders.

## Exploitation Steps

1. Submit a normal search term and confirm it appears in the page.
2. Replace the search term with a script payload.
3. Load the crafted URL.
4. Confirm JavaScript execution in the browser.

## Payloads Used

```text
<script>alert(1)</script>
```

## Impact

An attacker can craft links that execute JavaScript in a victim's browser, allowing session theft, action forgery, or phishing.

## Mitigation Techniques

Encode output for the correct HTML context, validate inputs, and deploy a restrictive Content Security Policy as defense in depth.

## Key Learning

Reflected input in raw HTML context is exploitable with the simplest script payload when no characters are encoded.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 09](../../screenshots/09-xss-reflected-xss-into-html-context-with-nothing-encoded.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
