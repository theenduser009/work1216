# Source One ATO · Archer to OSCAL 1.2.3

[Copy the team email](Team-Email.txt) · [Download the simple Excel sheet](ATO-Mapping-Simple.xlsx?raw=1)

**Start with rows 2–15** in the simple sheet for the authorization workflow. The remaining rows are alphabetical. Filter column E to **Change to column C** to focus on the 44 proposed path changes.

| Path check in column E | Rules | Action |
|---|---:|---|
| Match — no path change | 69 | Keep the path. Check column D for evidence or approval conditions. The recommended security category remains on hold until the impact ratings are confirmed. |
| Change to column C | 44 | Review the proposed destination and confirm the source data before changing the mapping. |
| Change to C if shared | 23 | Only use the property value path if the recipient needs this extension. Agree on its name and namespace first. |
| Omit from OSCAL | 37 | Retain the field in Archer. |
| Hold — review first | 2 | Confirm the governing baseline or overlay before selecting a path. |

A match compares the path text only. It cannot validate the value, prove approval or resolve a reference. The first part of a path identifies the model.

[Detailed Excel with property names and notes](Archer-OSCAL-Classification.xlsx?raw=1) · [View or copy the detailed CSV](Archer-OSCAL-Classification.csv)

## What the reviewer asked

Could an assessor follow one control from the approved baseline to the exact component that implements it, see what was tested, and trace a failure to a responsible owner and a decision? The reviewer asked us to demonstrate that chain with a small, sanitized Archer export. She questioned whether a receiving tool could interpret the custom properties, distinguish a recommended baseline from the one actually adopted, and tell which parts of a control are inherited. She wanted to see where the source captures each decision and where more detail must be collected. A successful JSON import alone would leave those questions open.

**In the detailed workbook only, use its original order.** Start with the baseline in rows 147 and 177, the implementation in row 158, the provider link in row 179 and the controls selected for testing in row 90.

### Questions for the working session

These are paraphrases of the discussion. The proposed checks are follow-up work.

1. **What drives the baseline?** Show one system’s purpose, boundary, information types and impact ratings for confidentiality, integrity and availability. Who calculates the recommendation, what rules apply, and who approves or overrides it? Where does the decision survive a change of version?
2. **Which requirements actually apply?** Show the starting catalog and revision, the selected profile and one addition, exclusion or change with its rationale. Can we account for every applicable control? How does the list selected for testing relate to the implementation scope?
3. **Where does the implementation live?** Start with an allocated control. Open one statement and show the component, expected behavior, owner and frequency. Can we distinguish two servers that implement the same statement differently? Use a whole-system component for shared system-wide behavior. If the source only tracks systems, investigate whether subsystem records could capture the missing detail.
4. **What is inherited?** Follow the consumer assignment to the provider. What work does the provider actually perform? Which obligations remain local? If the provider has a deficiency, which other systems, components and statements depend on it?
5. **How is it assessed?** Show the plan, expected behavior, method, test date, evidence and actual result for that statement. Can an assessor locate the failed step without reconstructing it from a percentage or screenshot? Who decides whether to fix the implementation or correct an outdated plan?
6. **What supports authorization?** Show the System Security Plan (SSP), assessment results, evidence, open findings, risk decisions and any Plans of Action and Milestones (POA&Ms). Who accepts remaining risk and signs the authorization? How do monitoring, new findings, retesting and closure affect that decision?
7. **Why use a property here?** What would another tool understand if it ignored local properties? Where can a standard structure or recognized property carry the meaning? Which local fields can stay in Archer?
8. **Can another tool use the export?** Check both the JSON structure and the model-specific Metaschema constraints, including required combinations, allowed values and references. Compare results with a second implementation. Example files illustrate structure and do not prescribe how to implement a control.
9. **Where will missing detail be captured?** The team chooses the storage platform. Identify missing relationships early, assign someone to maintain them and preserve them through export. A change of database cannot supply missing business decisions.

**Bring to the next review** — one well-documented system with two to five controls, a sanitized source extract and the corresponding OSCAL documents. Preserve the relationships while replacing identifying values. Pick one control and show the source, output, evidence and unresolved questions side by side.

## How to read the detailed workbook

Read across from the field name to its current destination, proposed destination and recommended classification. Filter the last column to isolate export decisions. The workbook covers 175 rules and 172 distinct names, including four configuration settings. Three names have two roles each. Brackets `[]` mark a list.

| Recommended destination | Rules | What to do |
|---|---:|---|
| OSCAL native field | 115 | Use a NIST-defined element or structure after verifying its meaning and required supporting information. This includes 31 possible observations requiring evidence and three rules on hold. |
| Standard OSCAL property | 0 direct | No existing mapped property name was confirmed as a standard name in its context. Three conditional examples appear below. |
| OSCAL extension property | 23 | Omit by default. Include only if a recipient needs it and agrees on its name, namespace and meaning. |
| Archer only | 37 | Keep the local workflow, helper or summary in Archer. Export the underlying decision or evidence separately when relevant. |
| Separate NIST Risk Management Framework (RMF) property | 0 direct | No separate NIST RMF property was identified in these rules. |

NIST defines OSCAL. A **native field** such as `system-name` is already a NIST-defined OSCAL field. A NIST control number or impact rating is content whose authority and edition need verification. The field that carries it is a separate decision. Only classes with rows appear in the filter.

### Three examples to walk through

- **Baseline.** Find both `BASELINE_RECOMMENDATION` rows. A recommendation label can be kept as optional context. Verify the actual source before using `profile.imports[].href`. The SSP points to the adopted profile through `system-security-plan.import-profile.href`. The separate `CONTROL_SET_TO_ASSESS` row identifies the scope of a particular assessment.
- **Implementation.** Find `IMPLEMENTATION_DETAILS`. The reviewer needs a description for the component doing the work. Under an implemented requirement, use `by-components[].description` or `statements[].by-components[].description` for statement-specific work. At least one component implementation is required within each implemented requirement.
- **Inheritance.** Find `CONTROL_TO_INHERIT`. A link between Archer assignments is a starting point. Verify the work and match the consumer’s `inherited[].provided-uuid` to the provider’s `export.provided[].uuid` under the respective component implementations. Record outstanding consumer duties separately.

<details>
<summary>Standard property examples and validation details</summary>

### When a standard property can help

The `props[]` list is part of OSCAL. The property name and meaning still depend on the parent and namespace. Without an explicit namespace, the default OSCAL rules apply. A custom namespace can allow a local property to travel, but the receiving tool may ignore it.

| Archer field | Conditional standard property | Evidence needed |
|---|---|---|
| `INFORMATION_CLASSIFICATION` | SSP system characteristics · `marking` | Confirm the value is an actual classification or sensitivity marking. |
| `INHERITED_CONTROL_SELECTION` | SSP implemented requirement · `control-origination` set to `inherited` | Verify actual inheritance at this scope. Preserve the specific contribution link. |
| `RISK_ACCEPTANCE_RBDS` | Assessment Results risk · `accepted` | Confirm a final risk acceptance decision with no further action. |

### What was checked

All 47 distinct proposed export paths were checked against the NIST OSCAL 1.2.3 complete JSON Schema. The review also used the 1.2.3 XML Metaschemas for metadata, SSP, profile and assessment constraints. In synthetic examples, the OSCAL CLI accepted the three standard properties above in their stated locations. It rejected an unqualified `information-classification` property under system characteristics and accepted it with a custom namespace.

The **current** mapping includes 80 direct custom properties and 35 score properties without explicit namespaces. Their combined count of 115 happens to equal the number of **recommended** native destinations. They are different sets of rules. Six current properties have explicit extension namespaces. For the 39 rows labeled “Native + source tracking,” check any extra `source-field` property separately. Keep such tracking internal or give it an agreed extension namespace.

These are mapping recommendations. The review did not establish production data completeness, approve a baseline, validate a live authorization package or change the exporter.

</details>
