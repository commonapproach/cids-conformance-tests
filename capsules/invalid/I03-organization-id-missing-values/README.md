# I03-organization-id-missing-values: OrganizationID with no identifier and no issuer

The OrganizationID node exists but has neither `hasIdentifier` nor `issuedBy`.

## Validation error

- `org:hasIdentifier` (MinCount, SFF only): An OrganizationID needs the identifier itself (e.g. the business number).
- `org:issuedBy` (MinCount, SFF only): An OrganizationID needs the organization that issued it (e.g. Canada Revenue Agency).
