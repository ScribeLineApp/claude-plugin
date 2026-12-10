---
name: week-recap
description: Use when the user asks for a summary of crew hours, expenses, mileage, or field notes over a day, week, or pay period.
---

# Week Recap (Hours, Expenses & Field Notes)

Roll up what the crew actually worked on over a date range so the owner can
review time before payroll or invoicing.

## Steps

1. Confirm the date range from the user's question (for example, "this week"
   or "last week" in their timezone; state the exact dates you queried in your
   reply).
2. Call `list_hours`, `list_expenses`, `list_notes`, and `list_crew` for that
   window.
3. Present a tight rollup:
   - **Hours by project** and **hours by crew member**, plus total hours and
     logged mileage if any.
   - **Expenses logged**, grouped by project or category (when the user's role
     sees money).
   - **Notable field notes:** issues, blockers, or purchase notes worth the
     owner's eye.
   - Flag any active crew member with zero hours in the window only as a quick
     heads-up ("No hours logged for Sam this week"), without assuming an error.
4. Keep every number faithful to the returned records; if a list is paginated
   and truncated, say so and offer to pull the rest.
