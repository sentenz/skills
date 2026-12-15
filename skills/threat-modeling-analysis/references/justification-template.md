# Justification Templates

After [review steps 1–13](../SKILL.md#43-review), choose the pattern for the final `State`. Replace bracketed text with row-specific evidence. The [example analysis](Example_Threat_Model_Analysis.csv) illustrates narrative structure. Its findings apply only to that example.

- [1. Control and Mitigation Clauses](#1-control-and-mitigation-clauses)
- [2. Universal Rules](#2-universal-rules)
- [3. Mitigated](#3-mitigated)
- [4. Not Applicable](#4-not-applicable)
- [5. Needs Investigation](#5-needs-investigation)
- [6. Not Started](#6-not-started)

## 1. Control and Mitigation Clauses

Use the [control classification and EMB3D decisions](mapping-rules.md#6-control-classification-and-emb3d-mitigations) from the review. Include only supported clauses. Keep the two control categories and each mitigation level separate. Omit empty labels.

| Finding | Wording in `Justification` |
| --- | --- |
| Implemented control | `Implemented controls: [verified product behavior].` |
| Compensating control | `Compensating controls: [external measure and effect].` |
| Applicable recommendation | `EMB3D [source level] mitigation: [exact source name] (MID-NNN).` |
| Verified implementation of that MID | Follow the mitigation with `Device-specific evidence: [record and result].` Describe the behavior separately under `Implemented controls:`. |

A finding supported solely by external measures might read `Compensating controls: The locked cabinet limits access to authorized maintenance staff.` Omit the `Implemented controls:` clause. For a catalog recommendation without verified implementation, use only the EMB3D clause.

## 2. Universal Rules

- Write one concise paragraph without semicolons or embedded line breaks. Follow the [CSV output contract](../SKILL.md#42-preparation) for quoting.
- Lead with the scenario and decision rationale. Include assumptions, evidence gaps and the reason for intentional blanks or `N/A` once. Never invent evidence to complete a template.
- Describe the behavior, device property or weakness in words. Keep identifiers and scores in their dedicated fields. Repeat a CWE ID only for disambiguation or to explain a [reviewed exception](mapping-rules.md#13-mitre-cwe-mapping-rules). For an `Allowed-with-Review` or `Discouraged` entry, the validator recognizes ``CWE needs more-specific `Allowed`: [CWE ID and reason no better mapping fits].``
- Include the protocol, trust relationship, access requirements, validation behavior, actor, severity, likelihood or inherent risk only when they explain the decision.
- For finalized rows, include the [treatment evidence](mapping-rules.md#114-treatment-evidence-requirements). Distinguish pending approval from recorded approval.

## 3. Mitigated

```plaintext
[Actor or failure mode] can [action] through [interface or trust relationship], causing [effect]. [Component or process] relies on [limitation]. [Optional access and capability rationale.] [Applicable control and mitigation clauses.] Residual risk is [level] after [measures and remaining exposure]. Treatment is [decision] because [rationale and treatment evidence]. [Owner or stakeholder] [recorded approval through the documented mechanism or is awaiting approval].
```

For `Acceptance`, explain why the remaining risk meets the acceptance threshold. For `Transfer`, state which consequences the named third party assumes under the agreement and which the product owner retains.

## 4. Not Applicable

```plaintext
[Candidate scenario] does not apply because [architectural contradiction, absent capability, removed element, or out-of-scope boundary]. [Evidence] confirms that [rejected precondition or unavailable effect] even for [minimum capable actor and rationale]. [Optional: The related weakness remains covered by threat row [Id or title] through [applicable path].]
```

Do not add mitigation tiers, residual-risk ownership, or approval prose when the row has no residual risk and `Risk Approval = Not Required`.

## 5. Needs Investigation

```plaintext
[Candidate scenario and affected interface]. The row remains Needs Investigation because [specific evidence gap or conflict]. The gap prevents a defensible decision for [affected mappings, score, actor, treatment, or approval]. Resolve it with [required artifact, test, owner decision, or architecture clarification].
```

Follow the [blocking gates](../SKILL.md#41-foundation) for unsupported fields. Describe the missing evidence without implying mitigation or approval.

## 6. Not Started

Preserve the native source justification and leave enrichment and governance fields blank. Do not synthesize a reviewed narrative for an unreviewed row.
