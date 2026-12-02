---
name: abap-file-upload
description: Develop a classic ABAP CSV or supported XLSX upload program with explicit mapping, validation, duplicate handling, simulation-first processing, and optional specified business-API posting.
agent: agent
argument-hint: Program name, SAP target, file format/channel, column rules, duplicate keys, and posting requirements
---

# Classic ABAP file-upload program

Read and follow the complete [classic ABAP contract](../../docs/abap-report-contract.md). Use the user's request brief, not `rap-project.json`. Start with the [synthetic CSV example](../../examples/classic-abap/README.md) when a validation-only demonstration is requested.

## Resolve the input and posting contract

1. Establish execution intent and the real standard-ABAP target. Discover actual MCP tools and inspect existing programs, parser facilities, authorization checks, and any supplied business API.
2. Resolve CSV versus XLSX, SAP GUI frontend versus application-server logical-file access, column/header mapping, types/lengths, date/decimal conventions, required/allowed values, file/row limits, and duplicate keys.
3. For XLSX, verify a compatible parser and its interface before implementing that path. If unavailable, report the missing parser; do not fake support or silently replace Excel with CSV.
4. State **validate-only** when no posting mode is supplied. For actual posting, resolve the supported business API, complete mapping, authorization, duplicate/retry semantics, and whole-file/per-record transaction behavior. Do not guess missing business rules.

## Develop the upload

1. Separate file I/O, parser, typed row mapping, validation, duplicate detection, posting adapter when specified, and result presentation. Keep parsing/validation testable without SAP GUI or a live business API.
2. Implement the selected file-access channel using verified facilities. Do not use frontend dialogs in a background path or treat a developer-machine file as an application-server file.
3. Handle the declared encoding, headers, quoted/escaped CSV values, and supported record boundaries correctly. Reject malformed input, unsupported headers, conversion/length errors, missing values, and invalid ranges with row-level messages. Preserve significant leading zeros.
4. Detect within-file duplicates using the requested key. Check existing business records through an authorized supported read API when required; do not claim cross-run idempotency from within-file deduplication alone.
5. Include simulation defaulting on. Validate-only mode has no posting implementation and must say so. If posting is implemented, simulation must bypass mutating API calls and business commits, not merely roll them back afterward.
6. For explicitly specified posting, use the verified business API and transaction model. Handle business errors, commits/rollbacks, partial outcomes, retries, and duplicate rejection explicitly. Never update standard SAP tables directly or count a stub, simulation, or failed call as posted.
7. Produce a bounded processing log distinguishing accepted-for-validation, rejected, simulated, posted, and posting-failed outcomes. Mask sensitive keys and avoid logging full records, secrets, or file contents.
8. In connected development, create/update and activate the actual program/dependencies through MCP, inspect diagnostics, repair introduced errors, and read back their state.

## Verify and report

- Add focused ABAP Unit tests for parsing/mapping, quoted delimiters, malformed/oversized rows, required/type/range failures, and duplicates. Use test doubles for posting.
- Verify that simulation calls no mutating API. If posting is implemented, test API failures and the selected transaction/retry behavior without live business writes.
- Run available syntax/ATC and focused unit checks. Run an actual file upload or business posting only with explicitly authorized test scope/data.
- Report parser availability, input/mapping rules, test evidence, separate validation/posting counts, and manual SAP GUI/background steps.
- Distinguish activation from runtime execution and validation-only from a complete business upload. Deliver sources and the contract's verification report with exact blockers.
