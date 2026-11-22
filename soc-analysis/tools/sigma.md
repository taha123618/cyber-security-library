# Sigma

Sigma is a vendor-neutral format for describing security detection rules.
It allows analysts to express a detection once and convert it for supported
SIEM query languages.

## Rule structure

A Sigma rule usually contains:

- title and identifier;
- author and status;
- log source;
- detection selection and conditions;
- false-positive notes;
- severity and tags;
- references.

## Common SOC uses

- Create portable detection definitions.
- Compare detections across data sources and SIEM platforms.
- Review detection coverage.
- Standardize rule metadata and testing.
- Convert rules into supported SIEM queries.

## Rule development workflow

1. Choose a behavior and threat hypothesis.
2. Verify the actual field names and log source.
3. Create a small, testable selection.
4. Validate against known benign and malicious events.
5. Convert it to the target SIEM query format.
6. Tune false positives and document exclusions.
7. Schedule review and retirement criteria.

Do not deploy converted rules without testing field mappings, timing,
case sensitivity, and expected output in the target platform.
