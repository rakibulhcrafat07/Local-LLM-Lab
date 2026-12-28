# Sanitization Rule

Before every commit, remove or replace:

| Item | Replace with |
|---|---|
| Client / company names | `Client-A`, `example.com` |
| Public IPs | `203.0.113.x` (TEST-NET-3) |
| Real logs | Sanitized or made-up samples only |
| Passwords, API keys, tokens, private keys | never commit |
| Email addresses, user names in screenshots | grey out |
| MAC addresses, serials, machine IDs | remove |
| Running-app lists in screenshots | crop out |

Check before pushing:

```bash
git diff --cached | grep -Ei 'password|passwd|secret|token|api[_-]?key|BEGIN (RSA |EC )?PRIVATE KEY'
```

The word `token` also matches normal text such as `tokens/s`. Review each match by eye.
