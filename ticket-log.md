# Ticket Log (Simulated, Self-Practice)

These tickets are made up to practice logging, updating and closing support tickets.

---

### TKT-001: User cannot open the Sales report
- **Priority:** Medium | **Status:** Closed | **Category:** Access
- **Issue:** User gets "You don't have access" on the Sales report link.
- **Steps tried:** Confirmed correct account and link. Checked workspace roles. User was not in the workspace.
- **Resolution:** Workspace admin added the user as Viewer. User confirmed access. (KB-001)

### TKT-002: Revenue chart is blank
- **Priority:** Medium | **Status:** Closed | **Category:** Display
- **Issue:** The revenue visual on page 2 shows empty.
- **Steps tried:** Checked the Filters pane. A page-level filter was set to a year with no data. Checked fields, all present.
- **Resolution:** Filter reset to all years. Visual loaded. (KB-002)

### TKT-003: Dashboard shows last week's data
- **Priority:** High | **Status:** Escalated | **Category:** Refresh
- **Issue:** Data has not updated for 3 days.
- **Steps tried:** Opened refresh history. Error says data source credentials are invalid.
- **Resolution:** Escalated to the dataset owner to update credentials. Ticket updated with the error text. (KB-003)

### TKT-004: Region slicer does not change the map
- **Priority:** Low | **Status:** Closed | **Category:** Usage
- **Issue:** Clicking a region does not filter the map visual.
- **Steps tried:** Checked Edit interactions. The slicer's effect on the map was turned off.
- **Resolution:** Interaction turned back on (with owner approval). Map now filters. (KB-004)

### TKT-005: Regional manager sees no data
- **Priority:** Medium | **Status:** Closed | **Category:** Security
- **Issue:** User opens the report but all visuals are empty.
- **Steps tried:** Checked dataset security. User was not assigned to the regional RLS role.
- **Resolution:** Dataset owner added the user to the correct role. User confirmed data visible. (KB-006)

---

## Ticket template

```
Ticket ID:
Date / Time:
User:
Report:
Priority:
Category: (Access / Display / Refresh / Usage / Security)
Issue:
Steps tried:
Resolution:
Status: (Open / In Progress / Escalated / Closed)
Time taken:
```
