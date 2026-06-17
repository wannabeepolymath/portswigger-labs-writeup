# 04. Blind OS command injection with time delays

**Topic:** Command Injection  
**Level:** Practitioner  
**Status:** Verified solved  
**Lab Link:** [Blind OS command injection with time delays](https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays)

## Student Details

- Name: Daksh Jain
- Roll Number: 23bcs10125
- Batch: 2027
- Scaler Mail: daksh.23bcs10125@sst.scaler.com
- Author Mail: dakshjainn2004@gmail.com
- Date: 22 June 2026

## Vulnerability Description

The feedback form runs a command in the background but does not return output. Time-based payloads prove execution by delaying the HTTP response.

## Exploitation Steps

1. Open the feedback form and submit a normal message.
2. Identify the email parameter as a suitable injection point.
3. Inject a command that causes a measurable delay.
4. Confirm that the response delay solves the blind command-injection lab.

## Payloads Used

```text
email=x||ping -c 10 127.0.0.1||
```

## Impact

Blind command execution is still critical because attackers can use timing, redirection, or outbound channels to extract data or alter the system.

## Mitigation Techniques

Do not concatenate user input into shell commands. If command execution is unavoidable, use safe process APIs with fixed arguments and strict validation.

## Key Learning

A lack of visible command output does not remove risk; timing side channels can prove and exploit command execution.

## Screenshot Evidence

![Live PortSwigger screenshot for lab 04](../../screenshots/04-command-injection-blind-os-command-injection-with-time-delays.png)

This screenshot was captured from the authenticated PortSwigger Web Security Academy lab page and shows the live lab page/status for this writeup.
