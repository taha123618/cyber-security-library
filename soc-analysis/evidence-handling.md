# SOC Evidence Handling

Evidence handling preserves the reliability and usability of information
collected during an investigation.

## Evidence principles

- Collect the minimum necessary data.
- Preserve source metadata and timestamps.
- Record who collected the evidence and when.
- Avoid modifying original records.
- Protect sensitive evidence with restricted access.
- Retain evidence according to policy and legal requirements.
- Document transformations and exports.

## Chain of custody

For each evidence item, record:

- item identifier;
- source system;
- collection time and time zone;
- collector;
- collection method;
- original location;
- storage location;
- access and transfer history;
- relevant hash or immutable identifier;
- handling restrictions.

## Safe collection

- Export original records before changing filters or formatting.
- Preserve alert and query identifiers.
- Use approved methods and tools.
- Avoid uploading sensitive evidence to unapproved external services.
- Encrypt exported evidence when it leaves the original system.
- Delete temporary copies after the required retention period.

## Working copies

Keep working copies separate from originals. If a copy is transformed:

1. retain the original;
2. record the transformation steps;
3. preserve conversion logs;
4. verify field and timestamp accuracy;
5. retain both copies when policy requires.

## Common mistakes

- Relying on screenshots without underlying records.
- Removing timezone or source metadata.
- Saving evidence in unrestricted chat or ticket fields.
- Editing logs directly.
- Losing the SIEM query that produced the result.
- Keeping data longer or shorter than policy permits.
