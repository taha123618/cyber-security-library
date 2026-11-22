# SOC Threat Hunting

Threat hunting is the structured search for activity that automated detections
have not identified or have not classified confidently.

## Hunt lifecycle

1. Create a hypothesis based on a threat, behavior, or observed gap.
2. Identify data sources that can prove or reject the hypothesis.
3. Define baseline behavior and expected exclusions.
4. Search a bounded time period and population.
5. Validate suspicious results through supporting evidence.
6. Document findings, false positives, and new detections.

## Hypothesis examples

- Accounts used from two distant locations within an improbable time may indicate
  account misuse.
- Rare signed binaries launched from temporary directories may indicate
  unauthorized execution.
- External connections immediately after a user download may indicate malicious
  follow-on activity.
- Cloud roles enabled shortly before sensitive API calls may indicate privilege
  abuse.

## Hunt structure

| Section | Purpose |
|---|---|
| Hypothesis | State what the hunt expects to find |
| Data | Identify required logs and fields |
| Scope | Define assets, users, time range, and exclusions |
| Method | Describe the search and validation process |
| Findings | Record confirmed, benign, and inconclusive results |
| Detections | Recommend analytics or automation gaps |
| Follow-up | Define owners, deadlines, and response actions |

## Validation

Do not declare malicious activity because a value is rare. Validate the result
against:

- asset role;
- user behavior;
- application context;
- deployment and patching records;
- approved changes;
- independent telemetry.

A successful hunt can produce a confirmed incident, a new detection, improved
baseline data, or evidence that the hypothesis was unsupported.
