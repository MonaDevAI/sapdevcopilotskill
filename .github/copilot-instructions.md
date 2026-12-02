# Repository instructions

This repository contains GitHub Copilot prompts for ABAP RAP development and classic ABAP reports/uploads, not an SAP runtime or a deployed Fiori application.

- Keep the five RAP templates focused and put their shared behavior in `docs/generation-contract.md`. The two classic ABAP prompts use `docs/abap-report-contract.md` and the separate `sap-abap-development` skill.
- Read the applicable contract and selected prompt before generation. Classic ALV/upload workflows use a request brief, not the RAP JSON model. Do not run generation just because this repository is opened.
- Connected ABAP development uses authenticated ABAP/ADT MCP tools to create/update and activate real SAP repository objects, not just local source files. An explicit connected creation request takes precedence over a saved sample `target.mode: "source-only"`; report the effective mode, resolve and validate the actual target before writes, and do not silently rewrite user configuration. Respect explicit source-only and read-only requests. If MCP is unavailable, report connected work blocked rather than claiming local generation completed it.
- Supported outputs are RAP backend objects, CDS/UI annotations, service bindings/ADT preview, and explicitly requested classic ALV/upload programs in compatible standard-ABAP packages. Frontend generation is not an option: do not create UI projects/manifests, npm scripts, UI5 build configuration, or local JavaScript harnesses, and do not install/build/lint existing frontend projects. Preserve existing generated frontend files. Overview requests prepare RAP data/annotations, not a complete OVP application.
- ABAP generation through Eclipse ADT MCP does not require this repository's Node.js/npm/Ajv tools or `node_modules`. If the optional checker is unavailable, inspect the configuration directly, report the automated check as not run, and continue when genuine configuration/SAP prerequisites are satisfied. Do not require dependency installation solely to generate ABAP.
- Preserve the RAP configuration contract in `rap-project.json` and `rap-project.schema.json`; do not add report/upload properties to it.
- Classic uploads default to simulation/validate-only. Actual posting requires an explicitly specified supported business API and transaction policy; never update standard SAP tables directly. Activation does not prove SAP GUI display, file upload, or business posting.
- Never claim SAP activation, service publication, or browser validation without actual tool evidence.
- Discover MCP capabilities at runtime. Do not assume one server's tool names or schemas apply to another.
- All-tools requests use `sap-adt-mcp`, `abap-mcp-capabilities`, and `docs/adt-mcp-capabilities.md`. Inventory every exposed origin/name pair and schema using complete discovery when possible; label partial visibility explicitly. Metadata discovery does not authorize SAP operations, require RAP/classic inputs, or prove successful execution.
- Keep credentials, MCP tokens, and authenticated test state out of version control.
- Avoid release-specific SAP syntax unless the target release or official documentation supports it.
- Put related validator regression tests together in `tests/validate.test.mjs`.
- When maintaining this prompt library or its validator, run `npm run check` and `npm test`. These maintainer checks are not prerequisites for generating an application and are not SAP application validation.
