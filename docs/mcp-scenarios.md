# Eclipse ADT MCP scenarios

Use the ADT MCP tools already exposed to Copilot in Eclipse. The requests below are natural-language chat instructions, not new slash commands, terminal commands, or hardcoded MCP tool names. The five generation templates remain unchanged.

Complete the [Eclipse MCP setup](setup.md#connected-generation-through-eclipse-adt-mcp), reference your selected configuration in chat, and follow the [generation contract](generation-contract.md). Default to [rap-project.json](../rap-project.json) only when no other configuration was selected.

Tool names, schemas, generators, and permissions depend on the installed server. Discover them before use; a capability listed below is a requirement to check, not a promise that every ADT server implements it. When a capability is unavailable, report the exact missing operation and any supported ADT manual step. Do not invent a tool call or substitute local files for a connected result.

For a complete inventory of every exposed tool, not just the RAP scenarios below, use the [capability and usage catalog](adt-mcp-capabilities.md) and its `sap-adt-mcp` discovery skill. It records exact schemas/usage and explicitly labels partial enumeration.

## 1. Discover tools and the SAP target

Start with this read-only request:

```text
Use the connected Eclipse ADT MCP server in read-only mode.
List the actual available tools and their input schemas relevant to RAP:
project/package discovery, repository search/source reading, generators,
source updates, activation/diagnostics, ATC, ABAP Unit, and service inspection.
Show which capabilities are available, unavailable, or not yet verified.
Discover accessible ABAP projects and inspect the configured target.
Do not create or change objects, activate, publish, or load business data.
Ask only for target selections that remain unresolved.
```

Expected result: actual tool names and supported operations, observed project/package access, and unresolved target details. Do not probe a write operation just to prove write access. Seeing a tool does not prove a successful SAP operation or permission to write.

## 2. Inspect an existing RAP business object

```text
Using the selected configuration and ADT MCP, inspect the existing RAP BO
without changing it. Search by the configured object names and read sources.
Trace active/draft tables, root/projection CDS, behaviors, implementation,
metadata extensions, service definition, and service binding.
Check UUID keys, field semantics, draft handling, entity/total ETags,
projection exposure, activation state, and preserved access checks.
Report missing or incompatible objects with actual identifiers and diagnostics.
Do not generate missing prerequisites or publish the service.
```

Expected result: a read-back object inventory and evidence-backed gaps, not a list of objects assumed to exist. An absent BO is a reported prerequisite, not authorization to create one.

## 3. Extend the existing BO with a field

```text
Use ADT MCP in connected mode to extend the configured existing RAP BO.
Add an optional BuyerReference string field of length 40.
Update the selected configuration to describe this requested addition.
Inspect existing objects and show the affected field/dependency delta first.
Preserve existing data and update active/draft persistence, CDS projections,
behavior field handling, and relevant list/object annotations consistently.
Do not recreate tables, remove fields, or change unrelated objects.
Resolve any migration requirement before the affected SAP writes.
Activate changed dependencies, read them back, and verify service metadata.
```

Expected result: the configuration delta, affected SAP objects, read-back activation state, and metadata exposing the field. If the field already exists compatibly, reuse it. If the BO is absent or incompatible, report that prerequisite rather than creating a different application.

For another field, specify its supported type, length/precision, required/default values, and any currency/unit reference. Required fields on populated tables need an explicit existing-data strategy; do not silently backfill business records.

## 4. Add or correct a fixed-value help

```text
Use ADT MCP in connected mode to inspect configured fields with allowedValues.
For those fields, create or correct the supported fixed-value help/text
objects and CDS annotations, reusing compatible existing objects.
Keep keys/texts aligned with the configured allowed values and preserve
existing authorization restrictions. Do not invent a standard SAP source.
Ensure server-side validation rejects values outside the allowed set;
a selection list alone is not validation.
Activate the affected objects, inspect real metadata, and report checks.
Do not load data or run write tests without authorized test-data scope.
```

Expected result: actual value-help dependencies, compatible annotations, server-validation evidence, and separate statuses for checks not executed. When no field has `allowedValues`, ask which configured field/source is intended instead of fabricating values.

## 5. Run available ATC and ABAP Unit checks

```text
Use the available ADT MCP check tools for the configured RAP objects.
Inspect applicable ATC checks and existing focused ABAP Unit tests first.
Run supported checks in the authorized development/test target.
Do not run tests with persistent business-data effects unless that scope
and test data are explicitly authorized. Do not create tests or repair code
as part of this check-only request.
Report exact object/class scope, tools, diagnostics, and passed/failed counts.
Mark unavailable tools, absent tests, and unexecuted checks explicitly.
```

Expected result: actual SAP check results, not a repository-validator pass presented as ABAP validation. A class without tests is not a successful behavioral test. Test authoring or fixes can be requested separately using the observed gaps.

## 6. Diagnose and repair introduced activation errors

```text
Use ADT MCP in connected mode to inspect the configured RAP objects and
their actual activation diagnostics after the requested generation/change.
Identify the first failing dependency and read its source and references.
Fix only errors introduced by that change; preserve unrelated code, access
checks, business behavior, and package/language-version compatibility.
Use supported syntax and discovered APIs rather than guessing replacements.
Activate affected dependencies in supported order, reread their state,
and rerun the checks affected by the repair.
Report unresolved errors and partial/inactive objects without hiding them.
```

Expected result: the diagnosed cause, exact source changes, and observed activation/check outcomes. If the cause is missing authorization, unsupported release features, or an unrelated defect, report it rather than broadening permissions or rewriting the BO.

For diagnosis only, explicitly say **read-only; do not repair or activate**. Inspection alone never authorizes changes.

## 7. Check the real OData service and ADT preview

```text
Inspect the configured RAP service through available ADT MCP tools.
Read the actual definition, UI service binding, and publication state.
If accessible, read real $metadata and verify the configured entity-set
alias, exposed fields, draft capabilities, and annotation references.
For configured analytics, inspect supported aggregation and run a read-only
$apply query that preserves currency/unit grouping when authorized.
Use supported ADT preview or provide its exact observed/manual steps.
Do not publish an unpublished binding, generate a frontend, insert data,
or run draft CRUD as part of this read-only request.
```

Expected result: verified metadata/capabilities and preview evidence or explicit blockers. Metadata alone does not establish a working preview, complete dashboard, successful CRUD, or correct business authorization. If a separate authorized publication operation is needed, report it.

## 8. Review transport membership

```text
Using read-only ADT MCP capabilities, inspect the changed RAP objects
against the configured development package and transport request/task.
Where supported, check object membership, ownership/locks, request/task
status, and missing dependencies. List unavailable checks separately.
Do not create, reassign, release, or import transports, unlock objects,
or switch systems. Provide a readiness report and required owner actions.
```

Expected result: observed object/request relationships and any manual checks. Activation does not prove transport completeness or authorize release.

## Record results without changing the requested scope

Use the contract's verification statuses: **passed**, **failed**, **blocked**, **not run**, or **not applicable**. Include the selected configuration, effective execution intent, actual target, tools invoked, SAP object identifiers, observed results, and remaining manual steps. Keep credentials, tokens, business records, and authenticated state out of reports.

For read-only scenarios, return the report in chat; do not create SAP objects, change configuration, or write a local report unless requested. For authorized changes, use the contract's existing `GENERATION-REPORT.md` location and preserve prior evidence. Do not invoke a creation template merely to satisfy an inspection or check request.
