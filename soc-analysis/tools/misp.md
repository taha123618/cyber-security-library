# MISP

MISP is an open-source platform for collecting, storing, correlating, and
sharing structured threat intelligence.

## Common SOC uses

- Store indicators, incidents, malware samples, and relationships.
- Share threat intelligence with trusted partners.
- Enrich alerts and observed indicators.
- Correlate internal sightings with external reports.
- Track indicators across events and organizations.
- Feed approved indicators to detection platforms.

## Data model

Typical elements include:

- events;
- attributes;
- objects;
- tags;
- galaxies or threat actors;
- organizations;
- sightings;
- relationships.

## Investigation workflow

1. Submit a known indicator or alert context.
2. Search for matching events and attributes.
3. Review source, confidence, time range, and sharing scope.
4. Check related indicators and sightings.
5. Confirm whether the indicator is still relevant and active.
6. Record enrichment evidence in the incident record.

## Operational considerations

- Add provenance, confidence, validity, and category to intelligence.
- Respect sharing and taxonomy rules.
- Avoid blocking an indicator solely because it appears in external data.
- Set expiration and review dates.
- Validate feeds before automatic ingestion or blocking.
