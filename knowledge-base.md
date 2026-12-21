# Knowledge Base: Power BI Troubleshooting

Each article uses the same format: **Issue, Likely cause, Fix, Escalate when**.

---

## KB-001: User cannot open a report (no access)

**Issue:** The user gets "You don't have access" or cannot see the report in their workspace or app.

**Likely cause**
- The user was never given access to the workspace, app or report.
- The user's workspace role is missing or too low.
- The user has no Power BI Pro license and the workspace is not on Premium or Fabric capacity.
- The user is opening an old or wrong link.

**Fix**
1. Confirm the user is signed in with the correct work account.
2. Confirm they are using the correct report link.
3. Check if the report is shared through a workspace, an app or a direct share.
4. Check the user's workspace role (Viewer, Contributor, Member, Admin). Viewers can open reports but cannot edit them.
5. Check the user's license. Sharing content from a non-Premium workspace usually needs a Pro license for the viewer.
6. Ask the workspace admin to add the user or update the role.

**Escalate when:** access needs an admin to change workspace permissions, a license must be assigned, or the user already has the right role and still cannot open the report.

**Screenshot:** Power BI Service, My workspace, where my published reports and semantic models are listed and access is managed.

![Power BI Service, My workspace, where my published reports and semantic models are listed and access is managed.](screenshots/01-workspace-service.png)

---

## KB-002: Visual is blank or shows an error

**Issue:** A chart or table shows empty, or shows "Something's wrong with one or more fields".

**Likely cause**
- A field or measure used in the visual was renamed, moved or deleted in the dataset.
- A filter (visual, page or report level) is hiding all the data.
- A DAX measure returns an error or blank.
- A relationship between tables is missing or inactive.

**Fix**
1. Open the Filters pane and check visual, page and report filters.
2. Check whether the slicers on the page are set to a selection with no data.
3. Check that all fields in the visual still exist in the data model.
4. Check the measure for errors and check that the relationships are active.
5. Reset to default or clear filters, then reload the report.

**Escalate when:** the dataset schema changed, a DAX measure is broken, or the fix needs report-owner or developer changes.

---

## KB-003: Data refresh failed

**Issue:** The report shows old data, or the user gets a refresh failure notice.

**Likely cause**
- Data source credentials expired or changed.
- The gateway is offline (for on-premises data sources).
- The source file, table or column was moved, renamed or deleted.
- The refresh timed out.
- The daily refresh limit was reached (8 scheduled refreshes per day on Pro, 48 on Premium).

**Fix**
1. Open the dataset's refresh history in Power BI Service and read the error message.
2. If the error says credentials, ask the dataset owner to update them in the dataset settings.
3. If the gateway is offline, check its status and report it to the gateway admin.
4. Confirm the source file or table still exists with the same name and columns.
5. Run a manual refresh once the cause is fixed.

**Escalate when:** the gateway is down, the source system is unavailable, or the data source needs an owner or IT change.

**Screenshot:** Power Query Editor with the applied steps for Sales_Clean (Diwali retail project). A renamed or removed column in these steps is a common cause of refresh errors.

![Power Query Editor with the applied steps for Sales_Clean (Diwali retail project). A renamed or removed column in these steps is a common cause of refresh errors.](screenshots/06-power-query-steps.png)

**Screenshot:** Query Dependencies view showing which source feeds which tables. Useful for tracing where a refresh problem starts.

![Query Dependencies view showing which source feeds which tables. Useful for tracing where a refresh problem starts.](screenshots/07-query-dependencies.png)

---

## KB-004: Filter or slicer shows wrong data

**Issue:** Numbers do not change when the user clicks a slicer, or totals look wrong.

**Likely cause**
- Visual interactions are turned off between the slicer and the visual.
- Slicer sync is not set up for other pages.
- Relationship direction or missing relationship between tables.
- A page-level or report-level filter is stopping the change.
- Blank or duplicate values in the data.

**Fix**
1. Check Edit interactions to confirm the slicer filters that visual.
2. Check Sync slicers if the slicer should work across pages.
3. Check the relationships in Model view.
4. Check the Filters pane for conflicting filters.
5. Compare the number with the source data for a quick sanity check.

**Escalate when:** the data model or DAX logic is wrong and the report owner has to change it.

**Screenshot:** Edit interactions turned on in my Amravati AQI report to check how a visual filters the others.

![Edit interactions turned on in my Amravati AQI report to check how a visual filters the others.](screenshots/04-edit-interactions.png)

**Screenshot:** Model view of the Diwali retail project showing the star schema relationships.

![Model view of the Diwali retail project showing the star schema relationships.](screenshots/05-model-view.png)

---

## KB-005: Report is slow to load

**Issue:** The report takes a long time to open or respond to clicks.

**Likely cause**
- Too many visuals on one page.
- Very large tables or high-cardinality fields.
- Heavy DAX measures.
- DirectQuery source with slow queries.
- Large or unoptimized data model.

**Fix**
1. Check if the slowness is for one user or for everyone.
2. Try a different browser or clear the cache.
3. Ask the report owner to run Performance Analyzer in Power BI Desktop to find the slow visual.
4. Suggest fewer visuals per page, fewer columns in the model and simpler measures.

**Escalate when:** the slowness is for all users or needs a model or DAX change by the report developer.

**Screenshot:** Performance Analyzer on my Global Movie dashboard showing how long each visual takes to load (in ms).

![Performance Analyzer on my Global Movie dashboard showing how long each visual takes to load (in ms).](screenshots/03-performance-analyzer.png)

---

## KB-006: Data is missing because of Row-Level Security (RLS)

**Issue:** A user sees an empty report or only part of the data, while other users see more.

**Likely cause**
- The user is not assigned to any RLS role.
- The RLS filter does not match the user's value (for example region or email).
- The user is wrongly assumed to be a viewer. RLS applies to viewers, not to users with edit permission in the workspace.

**Fix**
1. Open the dataset's Security settings in Power BI Service and check which role the user is in.
2. Use "Test as role" to view the report as that user.
3. Check that the user's email or region value matches the RLS rule.
4. Ask the dataset owner to add the user to the correct role.

**Escalate when:** the RLS rule itself is wrong or needs to change, which is the report owner's decision.

**Screenshot:** Manage security roles in Power BI Desktop, where a row-level security role and its DAX filter are set up (practice role in my Global Movie project).

![Manage security roles in Power BI Desktop, where a row-level security role and its DAX filter are set up (practice role in my Global Movie project).](screenshots/02-rls-manage-roles.png)
