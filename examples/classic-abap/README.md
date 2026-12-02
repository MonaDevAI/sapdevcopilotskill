# Classic ABAP demonstrations

Use these requests in Eclipse Copilot with [ADT MCP configured](../../docs/setup.md#connected-generation-through-eclipse-adt-mcp). Select `sap-abap-development` or the matching `abap-*` prompt in the chat `/` picker, or attach the prompt and [classic ABAP contract](../../docs/abap-report-contract.md).

Supply or discover and confirm your real development project, customer package, transport/task, and standard-ABAP compatibility before writes. These request briefs are separate from the RAP JSON configuration. Neither example has been generated, activated, or executed in an SAP system by this repository.

## ALV report

```text
Use the sap-abap-development skill and abap-alv-report prompt.
Create ZDEMO_CARRIER_ALV through connected Eclipse ADT MCP in my
authorized standard-ABAP development package and transport.
Discover/confirm the real target before writes.

Use SCARR only if this demo table exists and its data is authorized.
Display CARRID, CARRNAME, and CURRCODE with meaningful column labels.
Provide a carrier-ID selection range and a maximum-row parameter
defaulting to 200 with an upper bound of 1000.
Use read-only SALV, ordered by carrier ID, with no business-data updates.
Handle no data and invalid selections explicitly. Do not create SCARR
or silently substitute another source if it is unavailable.

Create/update and activate the program using available MCP tools,
read back its state, and run supported checks.
Report actual outcomes and SAP GUI display steps separately.
```

Inspect the real source and activation state in ADT. For runtime acceptance, execute the report in an available authorized SAP GUI session and check selection bounds, empty results, column labels, and row count. Do not describe the ALV as rendered based only on activation.

## CSV validation/upload program

The [synthetic sample](upload.sample.csv) contains five data rows. It deliberately includes failures; it must not be used as evidence that all records should post.

```text
Use the sap-abap-development skill and abap-file-upload prompt.
Create ZDEMO_REQUEST_UPLOAD through connected Eclipse ADT MCP in my
authorized standard-ABAP development package and transport.
Discover/confirm the real target before writes.

Input: SAP GUI frontend CSV, UTF-8, comma delimiter, header required.
Limit file size to 1 MiB and data rows to 1000.
Support quoted commas and escaped double quotes; reject multiline
records explicitly for this demonstration.
Map the exact header RequestId,Description,Quantity,Unit:
- RequestId: required string, maximum 20, unique within this file.
- Description: required string, maximum 80.
- Quantity: required positive integer.
- Unit: required string, allowed values EA only.

Posting mode is validate-only. Include simulation defaulting on;
do not call a mutating business API, commit data, insert sample records,
or create persistence tables. This is not a business-posting program.
Use examples/classic-abap/upload.sample.csv as synthetic test input;
do not assume its local path is reachable by the SAP runtime.

Add focused parser/validation unit tests with no frontend dependency.
Activate, read back state, and run available checks through MCP.
Report validation counts separately from unexecuted GUI/file tests.
```

Expected fixture interpretation, excluding the header:

| Outcome | Rows | Reason |
| --- | --- | --- |
| Accepted for validation | 1, 2 | Valid fields; the quoted comma in row 2 is part of the description |
| Rejected | 3 | Quantity must be positive |
| Rejected | 4 | Duplicate `RequestId` from row 1 |
| Rejected | 5 | Required quantity is missing |

Expected totals are **2 accepted for validation, 3 rejected, and 0 posted**. These are manual expectations, not executed SAP results or an implementation of a CSV parser.

### Extend to business posting or Excel

For actual business posting, provide the intended supported API, field mapping, authorization requirements, cross-run duplicate/retry rules, transaction policy, and authorized test target/data. Request that change explicitly; do not treat the validate-only example as an implemented posting adapter.

For XLSX, select the worksheet/header mapping and verify a release-compatible parser/interface in the target first. The CSV fixture is not an Excel workbook. Missing parser support must be reported, not bypassed by changing the file extension or silently accepting a different format.
