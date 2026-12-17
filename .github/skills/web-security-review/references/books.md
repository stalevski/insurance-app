# References — web security review

| Source | Pointer | What it supports |
|---|---|---|
| Hoffman, *Web Application Security* (O'Reilly, 2020) | Part I Recon (web application mapping, the structure of a modern web application, REST/JSON); Part II Offense; Part III Defense | the attacker's view: enumerate endpoints and ids, then defend each surface |
| `docs/SECURITY.md` in this repo | existing threat model | the repo's own threats and controls must agree with the checklist |
| OWASP Top 10 (primary source) | current categories | keep the checklist aligned with the current list |

Mapping: the checklist in `SKILL.md` is the defence half; the recon half is the `IDOR` and
enumeration checks. Every protection needs one negative test - a security claim with no failing
test is a comment.
