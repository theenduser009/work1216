# Audit Logs · Archer to OSCAL mapping review

[Download the complete ZIP](Audit-Logs-Mapping-Review.zip) · [Excel mapping](Archer-to-OSCAL.xlsx) · [Plain-text workflow](Workflow.txt) · [Speaking notes](Speaking-notes.txt)

## Present the example

Open [Archer-to-OSCAL.xlsx](Archer-to-OSCAL.xlsx). The single sheet shows eight Archer fields, their OSCAL models and their JSON paths. Read rows 2–6 for the package, baseline and standard. Use rows 7–9 for the control number, assignment ID and provider reference.

For questions about an individual value, extract the ZIP and open **Walkthrough.html**. The offline viewer includes additional examples and proposed fields.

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
