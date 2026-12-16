# Audit Logs · Archer to OSCAL mapping review

[Download the complete ZIP](Audit-Logs-Mapping-Review.zip) · [Excel mapping](Archer-to-OSCAL.xlsx) · [Plain-text workflow](Workflow.txt) · [Speaking notes](Speaking-notes.txt)

## Present the example

1. Extract the ZIP. Open **Archer-to-OSCAL.xlsx** on the **Walkthrough** sheet. Read across from each Archer field to its OSCAL model and destination.
2. Open **Walkthrough.html** in a browser. Click **Next** in **Guided** mode to walk through 16 fields. Choose **All fields** to search all 51 mappings and inspect the JSON excerpts. The viewer runs offline.
3. Pause on field **24**, then select **27**. The consumer assignment 7100 points to 8100. The provider has 8100 as its own assignment ID. Ask each team to confirm what it does for Audit Logs.
4. Use **Decisions** in the workbook to record which source, model and field the reviewers accept. Keep the speaking notes off the shared screen.

## Inspect the files

| File | What to review |
| --- | --- |
| [Catalog](oscal/catalog.json) | Control label, related standard and example baseline combination |
| [Profile](oscal/profile.json) | Baseline recommendation, control set edition and one explicit selection |
| [Consumer SSP](oscal/system-security-plan.json) | Assignment 7100 and its reference to 8100 |
| [Provider SSP](oscal/provider-ssp.json) | Matching assignment 8100 and the contribution still to confirm |
| [Assessment Plan](oscal/assessment-plan.json) | Proposed scope for a review of the consumer system |
| [Assessment Results template](templates/assessment-results.template.json) | Where to record evidence and findings after an assessment |
| [POA&M template](templates/plan-of-action-and-milestones.template.json) | Where to record a confirmed issue, owner, milestones and remediation |
| [Machine-readable field map](mapping.json) | File, JSON pointer, value, mapping type and review note for each field |

## What has been checked

The five examples in `oscal/` passed OSCAL 1.2.3 schema and command-line checks. The sample Profile resolves to the local Audit Logs control. The assignment reference uses an extension property. A reviewer still needs to confirm the actual service, shared responsibilities and approved baseline.

**These files are for mapping review only.** Names and record IDs are fictional. Files in `templates/` contain intentional nulls. They cannot be submitted as completed OSCAL documents. A null means the review lacks a verified value. The example makes no claim that a test ran, an issue exists or a control passed.
