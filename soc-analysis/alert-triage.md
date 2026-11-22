# SOC Alert Triage

Alert triage is the process of determining whether a security alert represents
malicious activity, a benign event, or insufficient evidence.

## Triage workflow

1. Read the alert type, timestamp, source, target, severity, and detection logic.
2. Identify the user, host, account, process, network endpoint, and asset owner.
3. Check whether the event matches normal behavior or an approved change.
4. Gather supporting evidence from endpoint, identity, network, and application logs.
5. Assign a disposition and document the reason.
6. Escalate confirmed or high-confidence incidents to the response process.

## Common dispositions

| Disposition | Meaning |
|---|---|
| True positive | Malicious or policy-violating activity is confirmed |
| Benign true positive | Detection fired correctly but activity is authorized |
| False positive | Detection does not represent the behavior it intended to identify |
| Inconclusive | Evidence is insufficient for a reliable decision |
| Duplicate | An alert repeats an existing case or incident |

## Evidence to collect

- Original alert and detection rule.
- Related events within a relevant time window.
- Process, command line, network, and file context.
- Identity and authentication context.
- Asset criticality and owner.
- External context, if approved by policy.

## Useful questions

- What happened, on which asset, and for which account?
- Was the activity expected, scheduled, or authorized?
- Does the behavior occur elsewhere or by only one entity?
- Is the evidence direct or based on inference?
- What validation is still required before containment?

Record unresolved assumptions explicitly. Do not close an alert merely because
the source system did not provide an expected field.
