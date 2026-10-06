# qtogo

Design decisions for [qtogo](https://github.com/nekrozis/qtogo), a Qt SDK
installer and manager for the official online repositories.

An accepted decision record outranks `docs/compatibility.md`, which outranks test
evidence.

## Decision records

| Record | Topic | Status |
| --- | --- | --- |
| [[ADR-001-Domain-model]] | Domain model, versions and version rules | Accepted |
| [[ADR-002-Exit-codes-and-diagnostics]] | Exit codes and diagnostics | Accepted |
| [[ADR-003-Offline-fixtures]] | Offline fixtures | Accepted |

A record states the decision and the reasoning behind it; the code and the pull
requests that implement it link back here rather than repeating the argument.

## Still to be decided

These need a record before the code that depends on them lands:

- the CLI command tree and its parser;
- the archive cache: key, location and prune semantics;
- transport security and mirror trust;
- the official installer interfaces and where credentials come from.
