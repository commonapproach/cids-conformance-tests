# V06-portfolio-incremental-import: Three organizations, imported in two steps

A three-organization portfolio. Part 1 has every year up to 2024, part 2 has only 2025. Importing both must give the same result as importing the merged file.

## Files

- `part-1-up-to-2024.jsonld`: Reports for 2019-2024; 2024 SFF profiles.
- `part-2-2025.jsonld`: Reports for 2025 only; 2025 SFF profiles.
- `expected-after-both-parts.jsonld`: Part 1 and part 2 merged.

## What to check after a round trip

- Import `part-1-up-to-2024.jsonld`, then export. The export must match part 1.
- Then import `part-2-2025.jsonld` on top, and export again. The export must match `expected-after-both-parts.jsonld`: nothing from part 1 is lost or duplicated, and the 2025 data is added.
- Shared nodes (Organizations, Outcomes, Indicators, Addresses) are updated in place, not created again under a new IRI.
