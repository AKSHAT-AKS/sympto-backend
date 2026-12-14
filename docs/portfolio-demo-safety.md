# Portfolio demo: isolation and acceptance gates

This is a proposed deployment design, not a claim that the current API implements demo mode. The existing Express/Mongoose application supports authentication, encrypted assessment storage and external AI analysis. Do not expose those production-style flows as a public portfolio sandbox.

## Attribution

Original team repositories: [backend](https://github.com/AyushShuklaIIIT/sympto-backend) and [frontend](https://github.com/AyushShuklaIIIT/sympto-frontend). Preserve their history and existing attribution. Portfolio-specific changes are AI-assisted; individual team contributions must be verified before claiming them.

## Isolation design

Use a separate static demo with bundled fictional fixtures and deterministic, prewritten educational output. No database, authentication, email, analytics, external AI calls or network submission of assessment values. Do not connect the demo to the existing API, even for its public AI warm-up endpoint. Use no production environment variables. Display a persistent notice: fictional data only; not a diagnostic or medical advice tool. Avoid free-text health inputs and real-looking personal identifiers.

The existing API remains a separate engineering example. Its health endpoint is not evidence that authentication, encryption or medical analysis is safe for public use. Do not run crypto cleanup scripts against any shared database.

## Acceptance checklist before linking from portfolio

| Check | Expected result |
| --- | --- |
| Load demo in a fresh browser | Fictional scenario and disclaimer visible |
| Select each bundled scenario | Deterministic educational output, no diagnosis |
| Inspect browser network while interacting | No assessment submission, AI warm-up, analytics or email requests |
| Reload and open a second browser session | No user-specific health state persisted or shared |
| Inspect deployment configuration | No MongoDB, JWT, encryption or AI credentials |
| Attempt arbitrary input | No free-text or upload surface for health records |
| Inspect source and credits | Original team links and AI-assisted portfolio modifications disclosed |

Record the tested commit, deployment URL, browser and observed results before marking any check passed. Until then, label the demo proposed and do not add a live link to the portfolio.

## Interview notes

A synthetic static demo reduces the attack surface by removing persistence and external processing, rather than relying on a disclaimer to protect sensitive data. Explain the distinction between authentication, authorization, encryption at rest and data minimization. A production medical application would require separate clinical, privacy and security validation; this portfolio demo is not that validation.
