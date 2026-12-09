# CIDS Conformance Tests

Example [CIDS](https://github.com/commonapproach/CIDS) capsules for testing import and export. Test tools will follow.

The capsules are not exhaustive. They cover common cases and the edge cases we have seen cause problems, to help you test conformance. Common Approach does not certify or endorse products.

## Capsules

- [`capsules/valid/`](capsules/valid/): 11 valid capsules. V10 and V11 are full Essential and Full tier examples.
- [`capsules/invalid/`](capsules/invalid/): 14 capsules, each with one known error.

Each capsule has a README and a JSON-LD file (V06 has three). Some capsules share a sample organization, so import each one into an empty workspace. All data is synthetic.
