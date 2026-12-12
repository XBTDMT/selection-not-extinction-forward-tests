# Selection, Not Extinction: frozen forward tests

Tony Noel. Frozen December 11, 2026; published December 12, 2026.

I am freezing two tests from my forthcoming paper, "Selection, Not Extinction: Elliptic-Curve Exposure, Migration Capacity and Gatekeeper Discretion in Digital Assets," before the paper is released and before any event that could score them.

H2 asks whether a chain loses value relative to Bitcoin when an official or lab statement names its signature scheme and not Bitcoin's. It is scored at the next such statement, under written rules, on two data providers, and reported as not run if no statement qualifies by December 31, 2027.

H4 asks whether gatekeepers move first. For a fixed list of ETF sponsors, custodians, stablecoin issuers and exchanges, it records by December 31, 2028 whether any of them publishes a dated post-quantum requirement for a chain or asset it supports, and whether that requirement comes before any publicly demonstrated practical attack on the chain's signature scheme.

The full wording, rules, scoring notes and fund list are in `forward_tests_frozen_v8.txt`. The paper will cite this repository and this hash. Any later change to the file will not match it.

## Verify

SHA-256 of `forward_tests_frozen_v8.txt`:

`023aa77c3fe067edbf0a038728403eae870ba684072f1cff81a39084a59c2e65`

macOS: `shasum -a 256 forward_tests_frozen_v8.txt`
Linux: `sha256sum forward_tests_frozen_v8.txt`

A Bitcoin timestamp proof made with OpenTimestamps is in `forward_tests_frozen_v8.txt.ots`. Check it with `ots verify forward_tests_frozen_v8.txt.ots`.

This repository will not be edited after publication, except to add the upgraded timestamp proof.
