# References — architecture decisions

| Source | Pointer | What it supports |
|---|---|---|
| Richards, Ford, Sadalage & Dehghani, *Software Architecture: The Hard Parts* | ch. 1 "What Happens When There Are No Best Practices" — Architectural Decision Records, Architecture Fitness Functions | the ADR format and the "fitness function" idea: a decision needs an executable check |
| *Software Architecture and Decision-Making* | the decision-record and trade-off framing | writing options, consequences and revisit triggers honestly |
| V. Vernon, *Implementing Domain-Driven Design* | ch. 13 integrating bounded contexts | when a decision changes a boundary, record it against the context map |

Mapping: `docs/decisions/NNNN-<slug>.md`; money and permission decisions must name their fitness
function (a test, a lint rule, or a CI check). A decision without a check is a wish.
