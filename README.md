# ScribeLine for Claude

Connect Claude to your ScribeLine company to read projects, prospects, crew hours, expenses, estimates, budgets, and outstanding invoices under your own sign-in.

ScribeLine is project management and invoicing software built for working owner-operators in construction and service trades. This plugin pairs ScribeLine's remote MCP server (`https://mcp.scribeline.app`) with four workflow skills so Claude answers questions using your live company records and ScribeLine's terminology.

## What is included

- **Remote MCP connector (`https://mcp.scribeline.app`)**: Read-only access to your projects, prospects, stations, clients, estimates, invoices, outstanding balances, project budgets against actuals, logged hours, expenses, field notes, crew roster, and expense categories.
- **`scribeline-vocabulary` skill**: Keeps company, project, prospect, station, and Desk language accurate, and enforces ScribeLine's ground rules around numbers and read-only boundaries.
- **`who-owes-me` skill**: Summarizes unpaid and overdue invoices by age and drafts polite, direct client follow-ups you can send yourself.
- **`project-pulse` skill**: Rolls up a project's status, budget versus actuals, hours logged, expenses, and open field notes in one pass.
- **`week-recap` skill**: Summarizes crew hours, mileage, expenses, and notable field notes across a day, week, or pay period.

## Example prompts

- "Who owes me money right now, and which invoices are more than 30 days old?"
- "How are we tracking against budget on the Miller porch project?"
- "How many hours did the crew log last week, broken down by project?"
- "Summarize the open field notes and recent expenses on our active projects."

## Sign-in, permissions, and privacy

When you connect ScribeLine, you sign in with your ScribeLine email and password, choose which company to connect, and approve read-only access. Your ScribeLine role is enforced on the server on every request: if your role hides financial figures, Claude never receives invoice totals, budgets, or pay amounts.

This connection is strictly read-only. Claude cannot edit, send, approve, pay, or delete anything in ScribeLine. You can revoke access at any time from **Settings ▸ Connected Assistants** on the Desk.

- Setup guide: [Connect Claude or ChatGPT to ScribeLine](https://www.scribeline.app/help/connect-claude-or-chatgpt)
- Privacy policy: [ScribeLine Privacy Policy](https://www.scribeline.app/privacy)
- Support and help docs: [ScribeLine Help](https://www.scribeline.app/help)
