# Evidence Boundaries

Atlas-style audit output should keep evidence honest.

## Observed Facts

Observed facts come directly from a crawl, render, provider response, parser, screenshot, or user-provided source.

Examples:

- URL returned status 200.
- Page title was present.
- Canonical tag pointed to a different URL.
- Provider credentials were missing.
- Screenshot capture failed.

## Derived Findings

Derived findings are interpretations built from observed facts.

Examples:

- The page may have weak internal support.
- The crawl surface appears coverage-limited.
- A recommendation should be prioritized because it affects important pages.

## Measurement Gaps

Missing, skipped, blocked, or failed provider coverage is a measurement gap. It is not proof that the site is healthy, unhealthy, fast, slow, indexed, unindexed, visible, invisible, trusted, or untrusted.

## Client-Visible Recommendations

A recommendation should be client-visible only when the supporting evidence is clear enough to act on. If the evidence is diagnostic-only, blocked, stale, challenge-tainted, or provider-gapped, it should stay in operator notes or be framed as a next measurement step.
