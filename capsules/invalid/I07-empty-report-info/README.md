# I07-empty-report-info: ReportInfo with only an organization

The ReportInfo node has `forOrganization` but no name and no reporting period.

## Validation error

- `org:hasName` (MinCount, SFF only): ReportInfo needs a name.
- `prov:startedAtTime` (MinCount, SFF only): ReportInfo needs the start of the reporting period.
- `prov:endedAtTime` (MinCount, SFF only): ReportInfo needs the end of the reporting period.
