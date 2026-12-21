# SOP: Handling a Power BI Support Request

**Purpose:** A fixed step-by-step process for first-level Power BI support.
**Scope:** Access issues, display issues, refresh issues and basic usage questions.

## Steps

1. **Receive and log.** Create a ticket with the user's name, report name, issue description and time received. Set the priority.
2. **Clarify.** Confirm the exact error message, report link, user account and when the issue started. Ask for a screenshot if needed.
3. **Check access.** Is the user signed in with the right account? Do they have the right workspace role and license?
4. **Check the report.** Check filters, slicers, fields and visuals. Compare with how the report looks for another user if possible.
5. **Check data refresh.** Look at the refresh history for failures or old data.
6. **Apply the fix.** Use the matching article in `knowledge-base.md`. Note every step tried.
7. **Escalate if needed.** If it needs an admin, a gateway or a developer change, or it is close to the SLA limit, escalate with the notes from steps 1 to 6.
8. **Confirm with the user.** Ask the user to check that the issue is solved.
9. **Close and document.** Update the ticket with cause, fix and time taken. Close it.
10. **Update the knowledge base.** If the issue was new, add a short article for it.

## Rules

- Never share data the user is not allowed to see.
- Never change RLS or permissions without the owner's approval.
- Always write what was tried, even when the fix fails.
- Escalate early when you cannot fix it within the target time.

## Priority guide (sample)

| Priority | Example | Target response |
|---|---|---|
| High | Executive dashboard down for many users | 1 hour |
| Medium | One user cannot open a report | 4 hours |
| Low | Question about how to use a filter | 1 business day |

These targets are sample values for practice, not from a real SLA.
