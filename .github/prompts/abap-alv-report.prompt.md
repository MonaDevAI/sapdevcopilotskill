---
name: abap-alv-report
description: Develop or extend a classic read-only ABAP ALV report through discovered ADT MCP tools, with bounded selection, SALV display, activation, and evidence.
agent: agent
argument-hint: Program name, SAP target, data source, columns, selection criteria, and row limit
---

# Classic ABAP ALV report

Read and follow the complete [classic ABAP contract](../../docs/abap-report-contract.md). Use the user's request brief, not `rap-project.json`. For a worked request, see the [classic ABAP examples](../../examples/classic-abap/README.md).

## Resolve target and source

1. Establish execution intent, real project/package/transport, and compatibility with standard ABAP. Respect source-only and read-only requests. Discover the installed MCP tools and inspect any existing program before changes.
2. Resolve the requested authorized data source, column types/texts, selection fields, and row limit. Read its DDIC/CDS metadata and dependencies. A demo table name is not proof that the target contains it. Report missing sources rather than creating or silently substituting business tables.
3. Preserve existing authorization restrictions and data-access semantics. Do not assume that access to source code or a table definition authorizes unrestricted reading of its business data.

## Develop the report

1. Create or extend the requested executable report, keeping selection, retrieval, and display logic separate. Prefer target-supported SALV for a read-only SAP GUI display; verify the available classes/interfaces.
2. Generate typed selection parameters/ranges and a bounded database query. Use bound values and authorized, fixed source/field references rather than interpolating unchecked input into SQL.
3. Provide requested labels, column ordering, sorting/filtering, and only meaningful totals. Keep currency/unit references or separate contexts; never combine unlike amounts or quantities into one total.
4. Handle no-data results, invalid selection input, and display/retrieval errors explicitly. Do not enable editing, database updates, navigation actions, or extra business operations unless separately requested and specified.
5. In connected development, create/update through MCP, activate, inspect diagnostics, and read back the actual program. Preserve unrelated source and fix introduced errors only.

## Verify and report

- Run available syntax/ATC checks and focused ABAP Unit tests for nontrivial retrieval helpers or calculations, using isolated or authorized data.
- Verify selection bounds, empty results, labels, and semantic grouping. Mark checks that require unavailable execution tools separately.
- Exercise the real ALV display only when the necessary SAP GUI/runtime and authorized data are available. An activated report is not evidence that the ALV rendered.
- Deliver supplementary sources, the object inventory, exact SAP GUI execution steps, and the contract's verification report. Identify missing source/API/release support explicitly.
