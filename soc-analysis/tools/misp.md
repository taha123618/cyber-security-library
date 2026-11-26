# MISP

## Purpose

MISP is an open-source platform for collecting, storing, correlating, and
sharing structured threat intelligence.

## Overview

Its event, attribute, object, sighting, and sharing models help teams preserve
indicator context and control distribution between organizations.

## Use cases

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

## Recommended workflow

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

## Installation

Use the official MISP deployment documentation for a supported installation
or hosted instance. Configure authentication, organizations, sharing groups,
taxonomies, feed schedules, backups, and retention before importing
operational intelligence. Keep API keys in a secret manager.

## Usage

Analysts typically search or create events in the web interface, review
attribute provenance and distribution, then share only under the approved
organization policy. The REST API and automation libraries are versioned;
consult the API documentation for the instance in use.

| Data item | Review before sharing |
|---|---|
| Event | Source, date, threat context, confidence, and distribution. |
| Attribute | Type, category, value, validity, and to_ids status. |
| Sighting | Sensor/source, timestamp, and organization visibility. |
| Feed | Provider, update time, licensing, and import policy. |

## Command reference

Analyst workflows are primarily managed through the web interface; API
endpoints and automation libraries depend on the deployed version.

## Examples

In a test instance, create an event containing a synthetic indicator, add
source and confidence metadata, and set distribution to the local organization.
Verify that the event is not shared externally unless the sharing policy
explicitly permits it.

## Requirements and dependencies

MISP requires compatible server dependencies, sufficient storage, scheduled
maintenance, and role-based access controls. Integrations and feeds may need
API keys, network access, and their own licensing approval.

## Limitations and troubleshooting

Indicator quality varies by source and age; a match alone is not sufficient
to block traffic. Sharing settings, feed licensing, and API permissions can
affect what users see. Review provenance and distribution when an expected
event or attribute is missing.

## Additional resources

- [MISP project and documentation](https://www.misp-project.org/documentation/)
- [MISP source repository](https://github.com/MISP/MISP)
