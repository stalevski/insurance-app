# References — schema design

| Source | Pointer | What it supports |
|---|---|---|
| Date, *SQL and Relational Theory* (3rd ed.) | ch. 4 "No Duplicates, No Nulls"; ch. 8 "SQL and Constraints"; ch. 9 "SQL and Views"; ch. 3 tuples/relations/rows/tables | keys, nullable semantics, constraints vs application checks, view as derived relation |
| Fowler, *Patterns of Enterprise Application Architecture* | provenance/money patterns | storing value objects (money, dates) as columns |
| Kleppmann, *DDIA* | ch. 3 storage and retrieval | indexes and query plans |

Mapping: the repository models money as integer minor units, pins business dates as `DATE`, and
projects balances from postings (a derived view, not a column of truth). Constraints live in the
schema; an application check is a courtesy.
