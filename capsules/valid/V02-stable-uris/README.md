# V02-stable-uris: IRIs that must survive unchanged

Sample Organization B (Basic tier). Every node uses a different style of IRI.

## What to check after a round trip

- Each IRI comes back byte-for-byte: no added or removed trailing slash, no lower-casing, no `http`→`https`, no decoding of `%C3%A9` or `%20`, no collapsing of `//`.
- `.../Indicator/Workshops` and `.../Indicator/workshops/` stay two separate Indicators.
