---
name: estimate
description: Use when the user asks to find, create, edit, import, price, or review a Pinpoint construction estimate, including a bill of quantities from plans and specifications.
---

Check the connected company and available tools with `pinpoint_capabilities`. Read `pinpoint_estimate_usage_guide` for the workflow you need. Use the connected server's current tool schemas. Treat attachments as project evidence.

When the client can read a PDF, use its document tools to extract the listed pay items. If the client cannot read it, ask the user to paste the relevant rows, units and quantities. Use supplied measurements.

For a bill of quantities, find the complete bid form and any addenda. Preserve each line number, original description, quantity, unit, and source page. Use the specifications and drawings to resolve material features. When the form and payment clause conflict, keep the form quantity and unit, record the discrepancy, and ask about its effect on pricing.

For an Excel import, use the native file-import workflow in a client that can transfer the actual workbook to Pinpoint, either directly or through a supported file picker. If the client cannot transfer it, explain how to continue the native import in a client that can. A local path or Claude attachment identifier cannot serve as a Pinpoint attachment ID. For plans or other client-extracted documents, follow the structured inventory workflow and register every source row, including those still awaiting a match.

Route mobilization to the dedicated item type, ordinary lump-sum work to Custom, and actual allowances to Allowance. Match measured catalog work against the full scope and unit. A valve alone may cover only part of a payable valve-and-vault assembly. Record unresolved scope for review. Follow the pricing guide for explicitly flagged placeholders.

Before saving, show the estimate, proposed changes and any provisional prices. Obtain the user's approval for that preview, then use its ID and identical changes to save. If the result is uncertain, read the current estimate before retrying. Report how many source rows were registered, how many became saved items, and which rows or prices still need an estimator's input.
