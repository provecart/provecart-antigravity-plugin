---
name: provecart-precheck
description: Verify a user-authorized proposed shopping cart, travel booking, reservation, digital-service charge, or invoice against confirmed requirements before payment or commitment.
license: MIT-0
disable-model-invocation: true
---

# ProveCart precheck

Use this skill when the user explicitly asks for a transaction verification. Keep the buyer's confirmed requirements and actual proposed transaction separate. Ask about missing facts and obtain the user's permission to transmit the minimum necessary transaction details before every check. Never send payment credentials, secrets, passwords, API keys, or unrelated personal information as tool arguments.

Use the configured ProveCart MCP server for the transaction category. Shopping, travel and reservations use the commerce connection. Digital-service charges and invoices use the spending connection. Follow the tool's actual input schema. If the connection is unavailable, direct the user to secure credential setup at https://provecart.com/builders; never ask them to paste a key in chat or source control.

Request rules-only checks unless the user separately authorizes a priced option. Each completed check may consume the account allowance. Report the actual MATCH, REVIEW, or BLOCK result, reasons, and applicable corrections. On REVIEW, BLOCK, uncertainty, quota exhaustion, or failure, stop and clarify or report the issue. A materially changed proposal requires a fresh authorized verification. Payment, booking, or transfer remains the user's separate decision through the host's native controls.

Start with fictional data. For example, compare a matte-black kettle requirement with a glossy-black proposed cart under budget. Report the actual verification result; do not make a purchase. See https://provecart.com/mcp for the public schema and https://provecart.com/privacy for evidence retention.
