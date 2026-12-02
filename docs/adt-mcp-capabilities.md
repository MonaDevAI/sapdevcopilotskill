# ADT MCP capabilities and usage

This is a usage catalog for **Eclipse-hosted ADT MCP**, not a claim that every SAP or ADT feature is exposed through MCP. The authoritative capability list is the tool metadata your installed server exposes to your client with its current access. SAP release, ADT/server version, client support, and permissions can change that list.

Use the [setup guide](setup.md#connected-generation-through-eclipse-adt-mcp) first. Do not copy tool names or signatures from a different MCP server, including third-party ABAP servers or the VS Code variant. No live ADT server was inventoried to produce this repository.

## Discover every exposed tool

In a supporting Eclipse Copilot client, select **sap-adt-mcp** or **abap-mcp-capabilities** from the chat `/` picker. Custom commands are optional; this ordinary chat request also works:

```text
Use the sap-adt-mcp skill.
Inventory every tool exposed by my connected Eclipse ADT MCP server.
Use client-supported discovery and include all pages or deferred tool groups
when accessible. Keep exact tool names, server origins, and input schemas.
For every discovered tool, explain its purpose, required inputs, optional
inputs, likely effects, a copyable usage request, and expected evidence.
Include unfamiliar tools under Unclassified rather than omitting them.
Distinguish metadata discovery from actual invocation and successful results.
Do not invoke development, execution, data access, or administrative tools
merely to test their availability. Do not change any SAP objects or data.
If the client cannot expose the full list/schemas, mark the inventory partial
and identify exactly what could not be enumerated.
Return the inventory in chat; do not write files unless I ask.
```

MCP defines tool discovery through `tools/list`, including pagination. That is a **protocol operation performed by the client**, not an Eclipse slash command or a terminal command to paste. Use the actual client's supported discovery facilities; do not assume the model can issue raw protocol requests or access every schema at once.

### Per-tool inventory

Record one entry per **server origin + exact tool name**, even when several tools serve the same family:

| Inventory field | What to record |
| --- | --- |
| Origin/version | Actual client server identifier and observed server/ADT version, if exposed; otherwise unknown |
| Exact name and purpose | Name/description from metadata, not an invented alias |
| Inputs | Visible JSON schema, required/optional fields, types, enums, constraints, and unresolved target values |
| Effects | Read, source edit/create, activation, execution, data mutation, administration, or unknown; explain uncertainty |
| Usage | A natural-language request and, only when the schema supports it, a clearly illustrative argument example |
| Evidence | What a successful operation would need to return; separately record any actual invocation/result |
| Availability | Discovered, not exposed to this client, discovery blocked, or unknown |
| Execution | Not run, passed, failed, or blocked; discovery alone is not a passed operation |

Do not put real credentials, connection tokens, business records, or authenticated state into schema examples or reports. Treat metadata annotations as hints, not permission or conclusive proof of effects. Do not execute an unfamiliar tool to find out whether it writes.

Count the tools discovered and the tools recorded. Those counts must match, with no silent omissions or duplicate origin/name entries. A matching count proves coverage only when complete discovery was actually available; otherwise say **partial inventory**. A tool not exposed to this client is not proof that SAP has no equivalent feature.

If the server/client also exposes MCP resources, resource templates, or server-defined prompts, list those separately using their actual advertised discovery facilities. They are not additional tools and must not inflate the tool count. Do not assume they are supported.

## Capability families and copyable usage

The rows below are **tasks to check against discovered tools**, not a fixed supported-tool list. Examples containing a change request require a confirmed target and explicit authorization for that operation. Merely choosing the inventory skill does not authorize them.

| Capability family | Example chat request | Evidence and limits |
| --- | --- | --- |
| Projects and target context | "List accessible ABAP projects and inspect the selected project's release and package language compatibility. Read-only." | Observed project/target metadata, not a local JSON string |
| Packages and object discovery | "Find the configured customer package and list the matching RAP/report objects without changing them." | Actual identifiers/types; restrict search to the intended scope |
| Source retrieval | "Read this program/class/CDS source and explain its implementation. Do not edit." | Retrieved source and real object reference, not a guessed implementation |
| References and dependencies | "Find available where-used/dependency information for this CDS entity and explain change impact. Read-only." | Actual reference results if exposed; do not claim a complete graph from names alone |
| DDIC/CDS metadata | "Inspect these fields, keys, data elements, currency/unit references, and supported types. Do not create tables." | Discovered definitions and release compatibility |
| Documentation/API discovery | "Use available documentation or released-API lookup tools for this requirement and identify unsupported assumptions." | Tool/source references if supported; metadata search is not proof an API is usable in the package |
| Supported generators | "List generators available for the requested RAP object types and inspect their required inputs. Do not run generation." | Actual generator metadata; distinguish inspecting from invoking a generator |
| RAP creation and extension | "Use the RAP skill and selected configuration to create or extend the requested BO through MCP, then verify activation." | Follow the [RAP contract](generation-contract.md); real persisted objects and activation readback |
| Classic reports and uploads | "Use sap-abap-development to develop the requested ALV report or simulation-first file upload in my confirmed target." | Follow the [classic contract](abap-report-contract.md); standard-ABAP compatibility and verified source/activation |
| Source editing/refactoring | "Inspect this requested field change, update only affected sources through supported tools, and preserve unrelated code." | Actual before/after source and affected-object inventory; refactoring support must be discovered |
| Syntax and diagnostics | "Check syntax and inspect actual errors for these objects. Do not repair or activate yet." | Actual diagnostic messages/locations; distinguish saved/inactive/active source where available |
| Activation | "Activate only the objects changed by my authorized development request in supported dependency order and read back their state." | Actual activation results; no activation in inventory/read-only mode |
| ATC/static checks | "Run the available applicable ATC checks for these objects and report findings without suppressing them." | Check scope, findings and status; missing capability is not a pass |
| ABAP Unit | "Inspect focused tests and run isolated tests in my authorized development target; report counts and failures." | Real test results; inspect execution effects and do not assume arbitrary tests are read-only |
| Service/binding metadata | "Inspect the real service definition, binding, publication state and accessible metadata. Do not publish." | Actual entity sets/capabilities and publication state, or an explicit unavailable operation |
| ADT preview | "Use supported preview inspection for this binding, or provide the actual manual ADT steps. Do not claim a rendered UI without observing it." | Separate activation, publication, metadata and rendered-preview evidence |
| Authorized data reads | "If an appropriate read capability exists, inspect only the authorized fields/records needed for this check with a strict result limit." | Bounded authorized results; do not assume a SQL/data-browser tool exists or bypass application restrictions |
| Runtime diagnostics | "List any exposed runtime-log, dump or diagnostic capabilities and their required inputs. Do not execute or debug programs." | Metadata first; SAP GUI/debugger/dump access is not guaranteed by MCP support |
| Performance analysis | "Identify any exposed profiling/trace analysis tools and supported read-only results. Do not start a trace or load test." | Exposed tools or explicit unavailable/manual steps; normal ADT features do not prove MCP exposure |
| Transports and locks | "Inspect available object membership, request/task state and lock information for my changes. Do not reassign, unlock, release or import anything." | Observed metadata where supported; no implicit administrative changes |

For detailed RAP requests, use the [eight worked MCP scenarios](mcp-scenarios.md). For ALV and upload briefs, use the [classic examples](../examples/classic-abap/README.md). These examples do not grant capabilities missing from the server.

### Features that must not be assumed

An ADT installation can have features that its MCP interface does not expose. In particular, discover support before promising:

- Arbitrary object-type creation, mass source changes, or automated refactoring.
- SAP GUI automation, ALV rendering, frontend file dialogs, or transfer of a client-machine file to SAP.
- Program/job execution, background scheduling, debugger control, dump retrieval, profiling, or SQL tracing.
- Service publication, authenticated browser execution, arbitrary database queries, or business transactions.
- Transport creation/reassignment/release/import, lock changes, or access administration.

For these features, a useful usage entry may be **inspect availability and supply manual steps**, not an executable MCP workflow. Unsupported operations stay blocked; do not silently substitute another SAP system, third-party server, or unapproved execution path.

## Turn a discovered tool into a demonstrated capability

Use this progression for each selected tool:

1. **Discovered:** record its actual schema and origin without invoking it.
2. **Scoped:** resolve the real target, inputs, effects, and authorized operation. Keep read-only requests read-only.
3. **Invoked:** use the discovered schema through the normal client permission flow; record the actual operation/result.
4. **Verified:** inspect the relevant persisted object, diagnostic, test outcome, metadata, or runtime result. An error-free tool call alone may not establish the requested outcome.

Do not bulk-call every discovered tool for a demonstration. Source changes, activation, tests, program execution, data reads and business posting have different effects and evidence requirements. Demonstrate only the requested, authorized operations.

### Example evidence summary

Return these fields using observed values, not fabricated sample counts:

```text
Server/client scope and observed versions:
Discovery completeness: complete / partial / blocked
Discovered tool count:
Recorded tool count:
Unclassified tools:
Tools invoked and actual outcomes:
Checks/operations not run:
Missing capabilities and manual alternatives:
```

Keep the inventory in chat by default. If explicitly asked to save it, use a confirmed workspace path, preserve existing content, and redact sensitive values. Rediscover after changing the ADT/server version, enabled tools, access policy, or connected server.

## Sources and scope

- [SAP: Enabling ADT MCP Server](https://help.sap.com/docs/ABAP_AI/c7f5ef43ab274d078baf22f995fd2161/6f6e72852b9746ffbe083d5a818fbbec.html) describes the Eclipse server setup; consult documentation matching your installation.
- [MCP tools specification](https://modelcontextprotocol.io/specification/latest/server/tools) describes tool discovery, schemas, pagination, and invocation at the protocol level. Use the protocol version negotiated by the actual client/server.
- [Repository references](references.md) distinguish Eclipse ADT MCP, the VS Code variant, and client configuration.

The catalog is original usage guidance, not a captured live tool inventory or a universal SAP-supported command list.
