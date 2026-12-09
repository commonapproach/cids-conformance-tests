# V03-literal-fidelity: Text, numbers and dates that must survive unchanged

Coopérative d’habitation Échantillon C (Basic tier). Values that importers often change by accident.

## What to check after a round trip

- Text is not trimmed, re-encoded, HTML-escaped or truncated.
- `hasNumericalValue` strings are not converted to numbers and back: `"27.50"` must not become `"27.5"` and `"1250000.00"` must not become `"1250000"` or `"1.25E6"`.
- Dates keep their written form. `2023-01-01T05:00:00Z` rewritten as `2023-01-01T00:00:00-05:00` is the same instant, but it is better to keep it as written.
