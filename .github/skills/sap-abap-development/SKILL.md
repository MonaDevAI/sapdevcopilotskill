---
name: sap-abap-development
description: Develop and verify classic ABAP ALV reports and simulation-first CSV or supported XLSX upload programs through discovered ADT MCP tools in standard-ABAP development packages.
---

# Classic ABAP development

Use this skill for classic executable ALV reports and file-upload programs. It does not create RAP business objects, Fiori applications, or a generic ABAP Cloud replacement.

1. Read the [classic ABAP contract](../../../docs/abap-report-contract.md) and the user's request brief. Do not interpret `rap-project.json` as a report/upload specification.
2. Select and read the complete prompt below. Treat its frontmatter as editor metadata. For inspection or diagnosis only, remain read-only; loading this skill does not authorize creation, activation, file transfer, or business posting.
3. Discover the actual ADT MCP tools, project/package/transport, existing sources, and installed release. Require a compatible standard-ABAP package for these classic workflows. Resolve missing target/source/parser/API details before the affected writes.
4. Follow the requested connected or source-only intent. Connected work must create/update real SAP repository objects and read back activation state. Do not silently downgrade an unavailable connection to local-files success.
5. Preserve source, access restrictions, business data, and existing transport ownership. Keep upload simulation on by default and distinguish validate-only from specified business-API posting.
6. Run available scope-appropriate checks and report actual evidence. Keep generation, activation, SAP GUI display, file upload, and business-posting results separate; unavailable operations remain explicit blockers.

| User request | Prompt |
| --- | --- |
| Classic ALV/SALV report, selection screen, read-only tabular report | [ALV report](../../prompts/abap-alv-report.prompt.md) |
| CSV upload, Excel/XLSX upload, file validation, simulation-first business upload | [File upload](../../prompts/abap-file-upload.prompt.md) |

The [worked examples](../../../examples/classic-abap/README.md) provide a bounded ALV request and a synthetic CSV validation scenario. These are instructions and fixtures, not pre-generated or SAP-validated programs.
