# Severity Rating Calibrator

Rate usability problems with two independent frameworks and get a report-ready severity statement with full rationale.

**[Try it live →](https://dekic648.github.io/severity-rating-calibrator/)**

## What it does

Severity ratings are one of the most subjective parts of usability reporting. Different researchers rate the same problem differently, and stakeholders question the ratings. This tool removes the guesswork by running your finding through two established frameworks side by side.

**UserFocus method** (David Travis, 2009) — a 3-question decision tree:
1. Does this occur on a red route?
2. Is it difficult to overcome?
3. Is it persistent?

**Nielsen method** (Jakob Nielsen, 1993) — rate three dimensions 0–4:
- Frequency, Impact, Persistence → averaged to a severity score

The tool then:
- Shows both verdicts (Critical / Serious / Medium / Low)
- Flags whether the frameworks **agree or disagree**
- Provides **reconciliation guidance** when they differ
- Generates a **copy-paste report statement** with the finding, ratings, and rationale

## Why two frameworks?

When both frameworks converge on the same severity, you can report it with high confidence. When they disagree, the tool defaults to the higher rating (safer to over-flag) and explains why.

## License

MIT
