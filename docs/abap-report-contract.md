# Classic ABAP report and upload contract

Use this contract for the ALV-report and file-upload prompts. These are classic ABAP workflows, separate from the [RAP generation contract](generation-contract.md). They use a request brief in chat, not new properties in `rap-project.json` or a second interpretation of its business-object model.

## 1. Resolve the request brief

Read the selected prompt, relevant existing sources, and the supplied brief. Ask only for essential missing requirements that cannot be discovered.

| Input | Required detail |
| --- | --- |
| Intent | ALV report or file upload; connected development, source-only drafting, or read-only inspection |
| SAP target | Actual ADT project, customer package, transport request/task for transportable packages, and observed release/language compatibility |
| Program | Customer executable-program name, purpose, and create-versus-extend intent |
| ALV inputs | Authorized data source, columns, selection criteria, row limit, and currency/unit or total requirements |
| Upload inputs | CSV or XLSX, file-access channel, column mapping, types/lengths, required values, validation rules, duplicate keys, and posting mode |
| Posting inputs | For business posting: supported API, field mapping, authorization checks, duplicate/retry behavior, transaction boundaries, and explicitly authorized test scope |

Use customer object names valid for the target, collision-check them, and keep executable-program names within the target's supported limits. The supplied examples use `Z` names of at most 30 characters. Inspect existing objects before changing them; do not overwrite unrelated programs.

These prompts target a package supporting **standard ABAP** and classic executable reports. Traditional selection screens, SAP GUI frontend services, and SALV are not an ABAP Cloud implementation. If the package only supports ABAP Cloud, report the incompatibility and discuss an appropriate separate design; do not silently change its language version or generate classic objects there.

Do not create RAP tables, draft behavior, OData bindings, or frontend projects merely because this repository also includes RAP prompts.

## 2. Establish execution intent and MCP capabilities

Follow the [Eclipse ADT MCP setup](setup.md#connected-generation-through-eclipse-adt-mcp). Discover actual tool names and schemas for repository inspection, source creation/update, activation, diagnostics, ATC, ABAP Unit, and execution where exposed. A documented capability is not proof that the installed server provides it.

- An explicit request to create/update/activate through MCP selects connected development. Resolve the real target before SAP writes. Do not copy the RAP sample's target or choose another system/package/transport automatically.
- Read-only requests never authorize source changes, activation, publication, transport changes, or business-data writes. Do not generate just because the repository or skill is loaded.
- In connected development, create/update the real SAP repository objects, activate them in dependency order, inspect diagnostics, and read back their state. Missing MCP access or a required operation is a blocker, not permission to claim success from local files.
- Source-only requests produce clearly labeled local ABAP drafts and import/activation steps without SAP writes. SAP activation and runtime checks remain unverified.
- Use only the authorized development target and existing package/transport. `$TMP` must not use a transport. Do not create/release/import transports or broaden access to work around a blocker.

Creating and activating a report does **not** prove it executed. A connected ADT MCP server does not necessarily expose SAP GUI execution, a frontend file chooser, filesystem transfer, background scheduling, or posting APIs. Identify these operations separately and provide manual SAP GUI/ADT steps where needed.

## 3. Preserve data and execution boundaries

Inspect existing authorization checks, supported APIs, and target types. Preserve them; do not weaken checks to make the program run. In particular:

- ALV retrieval is read-only. Bound database selection and preserve amount/currency and quantity/unit meanings; do not present mixed currencies/units as an unqualified total.
- Resolve whether input comes from a SAP GUI frontend file or an authorized application-server logical file. Frontend dialogs do not work in background processing or automatically through ADT MCP. Do not assume the Copilot client's local path is accessible to the SAP runtime.
- For CSV, specify delimiter, encoding, header handling, quoting/escaped quotes, and supported record boundaries. Reject malformed or unsupported records explicitly; do not parse by a naive delimiter split.
- For XLSX, discover a compatible, authorized parser and its actual interface. Validate sheet/header/type handling and leading zeros. Do not rename CSV content to `.xlsx`, assume an optional library exists, or silently change formats when the parser is missing.
- Default an unspecified upload posting mode to **validate-only** and clearly report that choice. Include a simulation parameter defaulting on. Simulation must not call mutating business APIs, commit business changes, update standard tables, or produce a success-shaped posting result.
- Actual posting requires an explicitly selected supported business API and complete mapping/transaction rules. Do not write directly to standard SAP tables or invent an API, custom persistence, or a business-posting stub and call it implemented.
- Keep field validation, within-file duplicates, existing-business-object checks where supported, posting results, and retry outcomes distinct. Resolve whole-file versus per-record transaction behavior before implementing posting. Honor API return messages and verified commit/rollback semantics.
- Development authorization is not test-data authorization. Do not execute live uploads/posting, schedule jobs, or insert sample data unless separately requested for the authorized test target. Use synthetic fixtures and isolated test doubles for offline/unit checks.

## 4. Generate and verify only the selected workflow

Separate selection/file I/O, parsing or retrieval, validation, presentation, and business posting into testable units. Use local helper classes when appropriate; do not create extra global objects without a reason.

For connected changes, inspect syntax/activation diagnostics, repair introduced errors, and read back the program and any dependencies. Run available ATC and focused ABAP Unit tests; add tests for nontrivial parsing, validation, or calculation behavior. Do not claim a missing or unexecuted check passed.

For an ALV report, verify selection behavior, empty results, row limits, display metadata, and currency/unit handling. For uploads, cover valid and malformed input, missing required values, type/length failures, duplicates, simulation with no business side effects, and API error/transaction behavior if posting is implemented.

The repository's Node.js checks validate prompt structure and links, not these request briefs, generated ABAP, file parsers, or live SAP behavior. Node.js/npm are not prerequisites for SAP development. Do not install dependencies solely to generate a report.

## 5. Deliver sources and evidence

For authorized generation, place supplementary sources and `GENERATION-REPORT.md` under `generated/classic-abap/<program-name>/`, using the actual program name. Keep resolved output paths inside the workspace, including through existing symlinks, and preserve unrelated files. Do not commit generated business data or credentials. Read-only inspection returns evidence in chat unless a local report is requested.

Record:

- Request brief, effective mode, actual project/package/transport, release/language, and discovered MCP capabilities.
- SAP object names/types, source changes, activation diagnostics, and read-back state.
- For uploads: input format/channel, mapping, validation and duplicate policy, posting mode/API, simulation behavior, transaction policy, and any missing implementation prerequisite.
- Checks marked **passed**, **failed**, **blocked**, **not run**, or **not applicable**, with the actual operation/result and remaining manual steps.
- Separate statuses for generation, activation, ATC/ABAP Unit, SAP GUI/ALV display, file transfer/parsing, and any actual business posting.

Keep tokens, passwords, connection secrets, full business records, and authenticated state out of reports. Use row numbers, masked keys, and actionable error messages for upload diagnostics.
