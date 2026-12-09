# V11-full-tier: Full, realistic Full tier capsule

Sample Organization M (SFF): a complete impact model, with a program, service, activities, inputs, outputs, beneficial and contributing stakeholders, a counterfactual, an impact risk and a stakeholder report, as well as Outcomes, Indicators, reports and targets.

## What to check after a round trip

- These properties are written as prefixed keys, because the CIDS/SFF contexts have no term for them (or, for `cids:hasComment`, the SFF term means something else). They must all come back: `cids:beneficialSizeEnd`, `cids:beneficialSizeStart`, `cids:contributes`, `cids:forImpactReport`, `cids:forIndicatorReport`, `cids:forTarget`, `cids:hasActualAmount`, `cids:hasComment`, `cids:hasConsequence`, `cids:hasContributingStakeholder`, `cids:hasLikelihood`, `cids:hasPlannedAmount`, `cids:hasTarget`, `cids:hasType`, `cids:inputFor`, `cids:performs`, `i72:numberOf`, `oep:partOf`, `prov:wasGeneratedBy`, `sch:codeValue`, `sch:dateCreated`. An importer that only maps context terms will drop them silently.
- `cids:hasComment` stays `cids:hasComment`. It must not turn into `sff:hasComment` (the SFF context maps the short key `hasComment` to `sff:hasComment`).
- Measures keep their IRIs. They are not turned into blank nodes or nested copies (the Essential tier requires `i72:value` to point at an IRI).
- `isUnderserved` stays an `xsd:boolean`, and enumerated values such as `hasCatchmentArea: "local"` keep their exact text.
- Nodes with two types (`cids:BeneficialStakeholder` + `cids:Stakeholder`, `cids:EvidenceRisk` + `cids:ImpactRisk`, `cids:ImpactPathway` + `cids:ImpactModel`) keep both types.
- `cids:beneficialSizeStart` / `cids:beneficialSizeEnd` stay `xsd:positiveInteger`.
- "Homes retrofitted" comes back as one Indicator with both `forOutcome` links.

Note: this capsule passes Basic tier, SFF and Essential tier validation (published shapes as of 8 December 2026). It also passes the Full tier once the duplicate `sh:minCount` values in the published Full tier shapes are resolved; pyshacl rejects them as published.
