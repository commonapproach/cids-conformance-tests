# V10-essential-tier: Full, realistic Essential tier capsule

Sample Organization L: a training kitchen with two Outcomes, two Indicators (one linked to both Outcomes) and three years of reports, with everything the Essential tier asks for: targets, baselines, stakeholders, stakeholder outcomes and impact reports.

## What to check after a round trip

- These properties are written as prefixed keys, because the CIDS/SFF contexts have no term for them (or, for `cids:hasComment`, the SFF term means something else). They must all come back: `cids:forIndicatorReport`, `cids:forTarget`, `cids:hasComment`, `cids:hasTarget`, `sch:codeValue`, `sch:dateCreated`. An importer that only maps context terms will drop them silently.
- `cids:hasComment` stays `cids:hasComment`. It must not turn into `sff:hasComment` (the SFF context maps the short key `hasComment` to `sff:hasComment`).
- Measures keep their IRIs. They are not turned into blank nodes or nested copies (the Essential tier requires `i72:value` to point at an IRI).
- `isUnderserved` stays an `xsd:boolean`, and enumerated values such as `hasCatchmentArea: "local"` keep their exact text.
- "Community meals served" comes back as one Indicator with both `forOutcome` links.

Note: this capsule passes Basic tier, SFF and Essential tier validation (published shapes as of 8 December 2026).
