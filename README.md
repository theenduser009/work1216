# Audit Logs in an OSCAL System Security Plan

**[Start with the complete mapping review](mapping-review/)** · [Download the meeting kit](mapping-review/Audit-Logs-Mapping-Review.zip) · [Read the workflow](mapping-review/Workflow.txt)

The mapping review follows one assignment through 16 guided steps and 51 field mappings. It includes two security plans, a proposed assessment plan and blank results and remediation templates.

## Earlier two-plan example

[Open the main JSON](system-security-plan.json) · [Download the Excel mapping](Archer-to-OSCAL-Mapping.xlsx)

**What does this plan tell us?** It identifies a system, its Audit Logs control and the other assignment that the system references in Archer. The system names and record IDs are fictional. The example preserves the direction of the original relationship.

[Download the offline package](Audit-Logs.zip) and open **SSP-Viewer.html** after extracting it.

## How to present it

> We followed the NIST OSCAL System Security Plan example and mapped one Archer control assignment into it. We replaced the system names and record IDs. For Audit Logs, the consumer assignment is 7100. The reference on that record points to 8100. When we open the second plan, we find 8100 on the provider assignment. Both plans use the same control.

1. Open [the system security plan](system-security-plan.json). Line 20 gives the system name. Look for the control ID on line 58 and the consumer ID on line 63.
2. On line 68, read the value of `control-to-inherit`. The text contains a list with one `ContentId`, **8100**. Match it to `archer-content-id` on line 63 of [the provider plan](references/provider-ssp.json). Rows 5 and 6 of the Excel map show the paths for the record ID and the assignment reference.
3. Both plans import [the profile](references/profile.json), which selects **Audit Logs** from [the catalog](references/catalog.json). The catalog retains the label `03.03.01`. The example uses `audit-03.03.01` as a local OSCAL identifier because an OSCAL identifier cannot start with a digit.

## What the mapping establishes

The assignment reference is an extension property. A reader can recover the provider ID by parsing the property value as JSON text. A reader must understand this convention to follow the reference. The documents leave the implementing service, division of responsibility and assessment outcome unspecified.

The example uses OSCAL 1.2.3. The system component, scope descriptions, status placeholders, local catalog and profile supply the document structure. The catalog carries the control label only. The Excel sheet lists each Archer field, the OSCAL model and the element path. Both plans use the same System Security Plan model.

**Question for review** — What further evidence should be supplied before representing this assignment as native OSCAL component inheritance?
