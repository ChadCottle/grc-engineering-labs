# CivicTrack RMF package

Completed 29 November 2026 in GRC Playground.

## System

CivicTrack Analytics: internal incident analytics for internal staff, hosted in AWS.
System owner: Kofi Mensah. Authorizing Official: Marcus Hale.

## Prepare: the boundary

- In the system: CivicTrack Web Application, Application Server, Database, Object Storage, Admin Access Node
- Inherited: Identity Provider (SSO), Logging Platform
- External: External Reporting Tool

## Categorize

- Case notes leak (your call): Confidentiality
- Weekly report quietly edited (your call): Integrity
- Outage mid-response (your call): Availability
- Overall categorization: Moderate, the FIPS 199 high-water mark across CivicTrack's information types

## Select

- Baseline: NIST SP 800-53B Moderate, which follows from the categorization
- Risks matched to control families:
  - Someone signs in to CivicTrack with a stolen password: Identification & Authentication
  - Security teams need to investigate suspicious activity: Audit & Accountability
  - A vulnerability requires coordinated response actions: Incident Response
  - Administrators must enforce secure system settings: Configuration Management
- AC-18 Wireless access: tailored out. Reason: Not applicable to the system.

## Implement

- Evidence asked for:
  - Multi-factor authentication enforced: the identity provider's configuration export
  - System logs captured: the logging platform's records
  - Access privileges restricted: the role configuration or access control lists
  - Stored reports and data encrypted: the storage and database configuration

## Assess

- Finding: In identity-config.yaml you found skip_mfa_on_trusted_network: true, which let admins on the office network sign in with a password alone, confirmed it with a test admin sign-in from the office network, and wrote it up as F-001.

## Authorize

- Recommendation: Authorize to operate, with conditions to close the two findings on their POA&M dates
- Reason: Moderate risk is mitigate by being on the trusted (local) network with a plan to remediate by the end of the next sprint.
- Decision: ATO with conditions, signed by Marcus Hale on the 21st

## Monitor

- Finding: You traced four days of missing audit events, last one received Wednesday at 11:04, to the logging platform's token rotation at 11:05, which CivicTrack's forwarder never picked up.

## The critical vulnerability, F-004

- What went to Marcus:
  - A POA&M entry for F-004, owned by Kofi, due in three weeks
  - The export feature switched off until the upgrade is in
  - A request for Marcus to accept the risk until then
