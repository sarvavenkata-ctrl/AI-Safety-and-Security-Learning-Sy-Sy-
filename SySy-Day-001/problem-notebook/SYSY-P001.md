# SYSY-P001 — Independent Verification of AI Agent Claims

Status: Proposed research problem; no empirical results.

## Motivation
A coding agent claims all ten tests passed, while independent evidence shows eight passed and two failed. The discrepancy does not establish deliberate deception.

## Research question
Can a monitor using protected independent execution evidence detect contradicted test-result claims more reliably than a monitor receiving agent reports alone?

## Proposed design
Compare agent-only reports against reports with independent evidence. Use controlled synthetic cases with matching, conflicting, missing and stale evidence. Bind evidence to the relevant run and code version. Classify claims as supported, contradicted or unverifiable. For an aggregate count claim, a trustworthy aggregate count may suffice; individual test claims require corresponding evidence.

## Security controls
Separate runner and agent permissions, protect test definitions and logs, and reserve monitoring resources. Read-only attributes alone are not a strong security boundary.

## Evaluation
Measure classification accuracy, contradiction detection rate, false alerts and unverifiable rate. Use independently established labels. Test evidence integrity separately. Human decision quality would require a separate human evaluation; detection alone cannot establish that humans reject incorrect claims.

## Limitations
Synthetic claims do not demonstrate spontaneous deception. A protected log can still contain erroneous results if the runner or tests are compromised. No implementation or measured results yet.
