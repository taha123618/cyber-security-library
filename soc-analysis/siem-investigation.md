# SIEM Investigation

A SIEM investigation correlates telemetry from multiple sources to answer a
defined security question.

## Investigation plan

Define:

- the trigger or hypothesis;
- the relevant time window;
- the affected accounts and assets;
- the expected data sources;
- the exclusion and confirmation criteria;
- the case or incident ticket where findings will be recorded.

## Correlation approach

Start with the strongest signal, such as:

- identity authentication;
- endpoint process execution;
- network connections;
- email delivery;
- cloud administrative actions.

Use a second independent source to validate the interpretation. A correlation
is stronger when multiple log sources agree on time, identity, and event.

## Example investigation steps

1. Search authentication failures and successes around the alert.
2. Identify the source address and account used.
3. Check whether the source address reached managed assets.
4. Review endpoint process and network events for those assets.
5. Determine whether the account or host received a change approval.
6. Record conclusions and remaining gaps.

## Search documentation

For every query, document:

- the SIEM or log source;
- the exact time range;
- the query text;
- filters and exclusions;
- result count;
- relevant result identifiers;
- analyst interpretation;
- follow-up query.

## Common pitfalls

- Mixing local and UTC timestamps.
- Assuming a missing field means the activity did not occur.
- Searching only for exact indicator values.
- Enriching too early and losing original evidence.
- Escalating without a second data source or clear rationale.
