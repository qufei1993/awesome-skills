# FairValid Email Verification and Contact Discovery

First-party task instructions for checking email addresses and finding selected B2B contacts through an authenticated hosted MCP service.

## Overview

This collection contains FairValid's two original MIT task skills: email verification and FairMatch contact discovery. The instructions describe how an assistant selects the appropriate tools, inspects results and handles credit boundaries. The actual hosted verification/contact service is proprietary; these skills are not its local implementation and do not send outreach emails.

## Scenarios

- Verify an address or inspect an existing verification job's results
- Read available workspace credits before a credit-consuming operation
- Search for B2B contacts and review an unlock quote before selecting contacts

## Usage

Read the chosen skill and connect a supporting MCP client using the vendor's current setup guide at https://fairvalid.com/help/mcp . An account and OAuth or a scoped API key are required. Eligible workspaces share 300 free credits monthly across web, API and connectors; additional credits are paid. Valid/invalid verification uses one credit; unknown/catch-all has no net charge; newly delivered FairMatch contacts use four credits each. Review the user's intent and available credits before tool calls; source installation alone does not establish client-runtime compatibility or a successful verification.

## Skills

- [Email verification](https://github.com/moonlitnayeem/fairvalid-ai/blob/main/skills/email-verification/SKILL.md)
- [FairMatch contact discovery](https://github.com/moonlitnayeem/fairvalid-ai/blob/main/skills/fairmatch-leads/SKILL.md)

## Source

https://github.com/moonlitnayeem/fairvalid-ai
