---
name: project-pulse
description: Use when the user asks how a project or prospect is going, whether a project is over or under budget, what has been logged or billed on it, or what open issues exist.
---

# Project Pulse (Budget, Work & Field Status)

Give the owner a fast, honest picture of where one project stands right now —
hours burned, costs against budget, billing progress, and what the crew noted
in the field.

## Steps

1. Find the project with `list_projects` (matching by name, client, or status).
   If more than one project matches, ask which one they mean or briefly list
   the matches.
2. Call `get_project` and `project_budget` for that project.
3. When the user wants field detail or recent activity, also call `list_hours`,
   `list_expenses`, and `list_notes` filtered to that project.
4. Summarize in plain craftsperson order:
   - **Status & client:** active/prospect status, client, contract type, and
     key dates.
   - **Budget vs actuals** (if their role sees money): bid/estimate total,
     labor + expenses spent so far, amount invoiced and paid, and remaining
     headroom or overrun.
   - **Work & field notes:** total hours logged, recent activity by station,
     and any open issues or purchase notes from the field.
   - Keep it scannable; skip empty sections instead of padding with zeroes.
