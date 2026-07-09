# PRD -- Authenticate via shared government login (P_AUTH)

**Capability (Epic):** C_AUTH -- Whole-of-government authentication · domain: Platform foundations · reuse tier: country

**System of record / integration:** Shared whole-of-government auth (Keycloak) (AUTH, type: external)

**Trigger:** User action — sign in

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-01A &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-01A | 05_decision_log.md | 2d BM-01A |

## Purpose

Authenticate the user against Guyana's shared, Keycloak-based whole-of-government authentication layer; integrate with the shared token, do not build a bespoke NIS login.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T1 | 1 | J1 -- Access my contribution record & statements online (Insured Contributor) | user | Self-service portal | **Authenticate via shared government login** -- User signs in through Guyana's shared, Keycloak-based whole-of-government authentication layer (SSO token), not a bespoke NIS login. |
| T5 | 1 | J2 -- Register & remit via self-service (Employer) | user | Self-service portal | **Authenticate via shared government login** -- Employer signs in via the shared whole-of-government authentication layer (BM-01A). |
| T21 | 1 | J8 -- View entitlement, claim benefits & track status online (Beneficiary / Pensioner) | user | Self-service portal | **Authenticate via shared government login** -- Beneficiary/pensioner signs in through Guyana's shared, Keycloak-based whole-of-government authentication layer (SSO token), not a bespoke NIS login. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Authentication token (idtoken) | R | Shared whole-of-government auth (Keycloak) (authgw) | Shared whole-of-government SSO token (Keycloak); NIS is one participating service. mode=to-be, trace BM-01A. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-01A | policy | NIS digital channels authenticate against the shared, Keycloak-based whole-of-government authentication layer (a common login/SSO token across participating Guyana government services). NIS does not build a bespoke login/SSO. Does not resolve biometric identity/de-dup (BM-03, deferred). |

## Acceptance Criteria

**AC-P_AUTH-1** (ref BM-01A, type: policy)
- GIVEN the authenticate via shared government login process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "NIS digital channels authenticate against the shared, Keycloak-based whole-of-government authentication layer (a common login/SSO token across participating Guyana government services). NIS does not build a bespoke login/SSO. Does not resolve biometric identity/de-dup (BM-03, deferred)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule BM-01A: NIS digital channels authenticate against the shared, Keycloak-based whole-of-government authentication layer (a common login/SSO token across participating Guyana government services). NIS does not build a bespoke login/SSO. Does not resolve biometric identity/de-dup (BM-03, deferred).
