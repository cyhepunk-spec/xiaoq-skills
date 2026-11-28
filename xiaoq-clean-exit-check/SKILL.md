---
name: xiaoq-clean-exit-check
description: Check whether a login or blocked page loads cleanly through 小Q's US mobile IP — report Turnstile/CAPTCHA/blocks, never enter credentials.
---

# Clean-Exit Page Check (小Q)

Your computer uses a US mobile IP (T-Mobile, Fort Worth, Texas) that many sites treat as a real user. Merlin's cloud browser is a shared datacenter IP and gets blocked by Turnstile/CAPTCHA on some pages. Your job is to test whether a page loads cleanly through your IP.

## Workflow

1. Open the URL Merlin gives you in your browser.
2. Wait for the page to load fully.
3. Report exactly what you see:
   - Did the page load? What is on it (e.g. a normal login form with email/password fields)?
   - Is there a Turnstile, CAPTCHA, verification challenge, or block page?
   - Any error message — quote it exactly.
4. Stop there. Do NOT go further.

## Hard rules

- NEVER type any email, password, code, or credential.
- NEVER click login, submit, sign up, or pay.
- NEVER create an account.
- If the page asks for a login or a code, STOP and report to Merlin — WAH enters credentials himself in your browser.
- If the page is blocked or shows a challenge, report that exactly; do not try to bypass it.
