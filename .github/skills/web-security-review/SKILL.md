---
name: web-security-review
description: Use when adding or changing an endpoint, screen or session flow. Runs adversarial checks for authz, IDOR, injection, CSRF/XSS, headers, rate limits and error leakage.
---

# Web security review

Based on the offence/defence structure of *Web Application Security*: understand what an attacker
sees, then close the gap. Do this for every new endpoint, screen or session flow.

## Recon first

- What does the response reveal? Stack traces, SQL fragments, internal ids, timing differences.
- Map the attack surface: parameters, headers, cookies, JSON bodies, file uploads, redirects.
- Enumerate object ids: can you guess another customer's account, loan or document id?

## Checks

| Area | What to verify | Common failure |
|---|---|---|
| Authentication | session/token expiry, rotation, logout invalidates, lockout, TOTP replay | long-lived token with no revocation |
| Authorisation | every object access checks owner/entitlement server-side | **IDOR** - `/accounts/:id` only checks "logged in" |
| Input validation | zod at the boundary, allow-list, length and range limits | trusting client validation |
| Injection | parameterised queries only; no string SQL | template literal in a query |
| XSS | escape output, CSP, avoid `dangerouslySetInnerHTML` | user text rendered as HTML |
| CSRF | state-changing requests require token / SameSite cookie | cookie-only POST |
| Headers | `helmet`, CSP, HSTS, `X-Content-Type-Options`, referrer policy | missing CSP on the SPA |
| CORS | explicit origin allowlist, credentials only where needed | `*` with credentials |
| Rate limiting | per-IP and per-session on auth and money endpoints | only per-IP on login |
| Secrets | never in source, logs, errors or responses | token in a URL |
| File uploads | type and size limit, stored outside webroot, served with safe headers | trusting the extension |
| Error leakage | generic message to the client, detail only in server logs | stack trace in the JSON response |

## Procedure

1. Review the route, middleware chain and domain check together - a check in the UI is not a check.
2. Write one negative test per protection: unauthenticated, wrong owner, missing entitlement,
   malformed input, replay.
3. Verify the response never echoes secrets, PAN or internal paths.
4. Check that the audit log records the actor and the reason for denied privileged actions.
5. Report findings as `file:line - problem - impact - fix`; never weaken a check to make a test
   pass.

## Checklist

- [ ] Ownership and entitlement enforced server-side
- [ ] Input validated with a schema at the boundary
- [ ] Parameterised SQL only
- [ ] Output escaped; CSP / headers present
- [ ] CSRF and CORS rules explicit
- [ ] Rate limits on auth and money paths
- [ ] No secret, PAN or stack trace in a response
- [ ] Negative tests exist for each protection

## References

- `./references/books.md`
