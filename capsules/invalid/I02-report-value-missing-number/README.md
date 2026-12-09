# I02-report-value-missing-number: IndicatorReport value with no number

The 2022 "Youth placed in jobs" report has a `value` Measure with a unit but no `hasNumericalValue`.

## Validation error

- `i72:hasNumericalValue` (MinCount, Basic tier and SFF): The Measure behind a report's value needs exactly one hasNumericalValue.
