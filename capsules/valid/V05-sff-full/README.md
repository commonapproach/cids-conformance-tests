# V05-sff-full: Full, realistic SFF capsule for one organization

Sample Organization E: every SFF node type, three Indicators with seven years of annual reports (2019-2025).

## What to check after a round trip

- All 21 IndicatorReports come back with their exact values and periods.
- Codelist IRIs (`https://codelist.commonapproach.org/...`, `https://metadata.un.org/sdg/...`) come back exactly. They are not swapped for labels.
- `hasTeamSize`, `hasEDGSize` and `hasSize` stay `xsd:nonNegativeInteger`, and `reportedDate` stays `xsd:dateTime`.
