# Audit Logs · Archer to OSCAL

**Source One ATO review** · [Copy the team email](ato-classification/Team-Email.txt) · [Download the simple Excel sheet](ato-classification/ATO-Mapping-Simple.xlsx?raw=1) · [Read the review notes](ato-classification/)

**[Download the final demo ZIP](final-demo/Audit-Logs-Final.zip?raw=1)** · [Speaking guide](final-demo/Presenter-notes.pdf) · [Excel mapping](final-demo/Archer-to-OSCAL.xlsx?raw=1) · [CSV](final-demo/Archer-to-OSCAL.csv?raw=1)

Extract the ZIP and open **Present.html** in a browser. Share that window and keep the speaking guide beside you. The separate speaking guide covers all seven screens. The walkthrough runs offline.

1. **Workflow and mapping** — Start with the [Archer workflow](final-demo/Archer-workflow.txt). Follow scope, assignment and assessment. In **Mapping**, choose a group and click a field to see its exact JSON line. The 30 entries cover source fields, links, proposed placements and pending details.
2. **System and control selection** — Select **How the files connect** for the diagram. Open the [consumer SSP](final-demo/oscal/system-security-plan.json). Follow the [Profile](final-demo/oscal/profile.json) to the [Catalog](final-demo/oscal/catalog.json) to see which control the example selects.
3. **Two SSPs** — Compare assignment 7100 with the [provider SSP](final-demo/oscal/provider-ssp.json). The consumer’s reference to 8100 matches the provider’s assignment ID.
4. **Review** — Confirm the field placement, baseline, responsibilities and evidence needed for assessment.

This example uses fictional names and IDs. The provider reference is an Archer ID in a custom property. The four JSON documents illustrate the mapping through the assignment match. Assessment, remediation and retesting appear only in the workflow overview.

[Browse the final demo files](final-demo/)

<details>
<summary>Earlier examples and reference files</summary>

# Audit Logs in an OSCAL System Security Plan

**[Open the simple Excel mapping](mapping-review/Archer-to-OSCAL.xlsx)** · [Download the meeting kit](mapping-review/Audit-Logs-Mapping-Review.zip) · [Read the workflow](mapping-review/Workflow.txt)

Use the single sheet for the demo. The [full review folder](mapping-review/) includes the JSON files and offline walkthrough.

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

</details>
