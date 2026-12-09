# V04-uncommon-properties: Less common CIDS properties

Sample Organization D (Basic tier plus optional properties). Uses properties that are valid CIDS but rarely appear in Basic tier exports, so importers often drop them.

## What to check after a round trip

- These properties come back with their values: `hasWebAddress`, `hasPurpose`, `numberOfEmployees`, `hasContact`, `hasCharacteristic`, `hasID`, `extendedAddress`, `postOfficeBoxNumber`, `hasIdentifier`, `hasCode`, `definedBy`, `cids:describesPopulation`, `canProduce`, `relatesTo`, `hasSpecification`, `sch:codeValue`.
- `hasBaseline` and `hasThreshold` come back as Measures with both `hasNumericalValue` and `unit_of_measure`.
- The comments come back as `cids:hasComment`. **Watch out:** the SFF context maps the short key `hasComment` to `sff:hasComment`, so an exporter that writes `"hasComment"` with both contexts loaded produces the wrong property.
- The standards body node keeps both of its types.
