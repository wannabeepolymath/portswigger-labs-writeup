# 03. OS command injection, simple case

**Topic:** Command Injection  
**Level:** Apprentice  
**Status:** Verified solved  
**Lab Link:** [OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The stock checker passes the store ID to a server-side shell command. Command separators allow an attacker to append operating-system commands.

## Exploitation Steps

1. Open a product page and send the stock-check request.
2. Modify the storeId parameter with a shell command separator.
3. Append a harmless proof command to confirm command execution.
4. Forward the request and inspect the command output in the response.

## Payloads Used

```text
storeId=1|whoami
```

## Impact

Remote command execution can expose application users, files, environment variables, and may lead to full host compromise.

## Mitigation Techniques

Avoid shell execution for user-controlled data. Use safe APIs, strict allow-lists, argument separation, and least-privileged service accounts.

## Key Learning

A parameter that looks numeric is still dangerous if it is embedded in a shell command without separation.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 03](../../screenshots/03-command-injection-os-command-injection-simple-case.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
