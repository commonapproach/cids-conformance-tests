# V01-indicator-multiple-outcomes: One Indicator linked to several Outcomes

Sample Organization A (Basic tier). The Indicator "Tonnes of food recovered" serves three Outcomes, and the Outcome "Improved food security" is measured by two Indicators.

## What to check after a round trip

- `https://sample-org-a.example/Indicator/TonnesFoodRecovered/` comes back as **one** Indicator node, not one copy per Outcome.
- That Indicator keeps all three `forOutcome` links, and each of the three Outcomes keeps its `hasIndicator` link back to it.
- Its four IndicatorReports still point at the one Indicator.
