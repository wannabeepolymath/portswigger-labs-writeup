# 10. Stored XSS into HTML context with nothing encoded

**Topic:** XSS  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [Stored XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The blog comment field stores user input and later renders it as HTML without encoding, causing every visitor to execute the injected script.

## Exploitation Steps

1. Open a blog post and locate the comment form.
2. Submit a comment containing a script payload.
3. Reload the post page.
4. Confirm that the stored payload executes from the page content.

## Payloads Used

```text
<script>alert(1)</script>
```

## Impact

Stored XSS is high impact because the malicious script is served persistently to other users without requiring a crafted link.

## Mitigation Techniques

Sanitize rich text, encode comment output, and use a strict allow-list if HTML formatting is supported.

## Key Learning

Persistence changes XSS risk substantially: a single malicious comment can affect many future users.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 10](../../screenshots/10-xss-stored-xss-into-html-context-with-nothing-encoded.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
