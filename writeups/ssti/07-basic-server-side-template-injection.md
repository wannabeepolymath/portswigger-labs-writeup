# 07. Basic server-side template injection

**Topic:** SSTI  
**Level:** Practitioner  
**Status:** Verified solved  
**Lab Link:** [Basic server-side template injection](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The application unsafely constructs an ERB template from the message parameter. ERB expressions are evaluated server-side, allowing Ruby command execution.

## Exploitation Steps

1. Find the message parameter used to render the out-of-stock message.
2. Test template evaluation with an arithmetic expression.
3. Confirm the response renders the expression result.
4. Use Ruby system execution through ERB to delete Carlos's morale.txt file.

## Payloads Used

```text
<%= 7*7 %>
```

```text
<%= system("rm /home/carlos/morale.txt") %>
```

## Impact

Server-side template injection can escalate from template evaluation to arbitrary command execution.

## Mitigation Techniques

Never render user-controlled template source. Use fixed templates, context-aware escaping, sandboxing, and strict separation between data and template code.

## Key Learning

Template syntax discovery is the first step; once the engine is identified, documentation often reveals code-execution primitives.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 07](../../screenshots/07-ssti-basic-server-side-template-injection.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
