---
name: sap-adt-mcp
description: Discover all tools exposed by a connected Eclipse ADT MCP server and explain exact inputs, usage, effects, availability and verification without assuming a fixed tool catalog or executing SAP changes.
---

# ADT MCP discovery and usage

Use this skill for requests about all available ABAP/ADT MCP tools, their capabilities, and how to use them. It is an inventory workflow, not authorization to run every tool or generate an application.

1. Read the [capability and usage guide](../../../docs/adt-mcp-capabilities.md) and complete [inventory prompt](../../prompts/abap-mcp-capabilities.prompt.md).
2. Discover actual tools/schemas from the intended client-visible ADT server, including accessible pagination/deferred groups. Mark incomplete enumeration partial; never replace actual discovery with the guide's illustrative families.
3. Include every discovered origin/name pair and usage entry, even when unclassified. Reconcile discovered/recorded counts and state whether complete discovery was possible.
4. Separate metadata availability from permissions, actual invocation, and verified outcomes. Do not call development, activation, execution, data-access, or administrative tools just to build the inventory.
5. Return the inventory in chat by default. No SAP target configuration or Node.js tooling is required for client-visible metadata discovery.
6. For a subsequent authorized development request, select [sap-rap-development](../sap-rap-development/SKILL.md) or [sap-abap-development](../sap-abap-development/SKILL.md) as appropriate and follow its contract. Do not silently run those workflows during discovery.
