# Evidence Index

## Purpose

This evidence index provides a consolidated reference to the screenshots collected during the security assessment. Each evidence item is mapped to its corresponding finding and documents the observed security condition.

## Evidence Overview

| Finding | Evidence File                                              | Evidence Description                                                                                                    |
| ------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| F-01    | `evidence/F-01/F-01-jwt-password-field.png`                | Shows the `password` field containing password-derived data within the client-visible JWT payload.                      |
| F-02    | `evidence/F-02/F-02-token-cookie-security-flags.png`       | Shows the authentication cookie configuration, including HttpOnly disabled, Secure disabled, and SameSite set to None.  |
| F-03    | `evidence/F-03/F-03-verbose-error-stacktrace.png`          | Shows the verbose error response exposing framework version, internal paths, source files, and stack trace information. |
| F-04    | `evidence/F-04/F-04-broken-object-level-authorization.png` | Shows unauthorized access to another user's basket through modification of the basket identifier.                       |

## Evidence Handling

All evidence screenshots were collected during the authorized security assessment and are stored within the corresponding finding directories.

Sensitive authentication values and credential-derived information were redacted where appropriate before inclusion in the assessment documentation.

Evidence files are referenced by relative path so that the report remains portable within the project repository.

## Evidence Mapping

### F-01 — JWT Password-Derived Data Exposure

**Evidence:**
`evidence/F-01/F-01-jwt-password-field.png`

**Purpose:** Demonstrates the presence of password-derived information within the client-visible JWT payload.

### F-02 — Insecure Session Cookie Configuration

**Evidence:**
`evidence/F-02/F-02-token-cookie-security-flags.png`

**Purpose:** Demonstrates the observed security attributes of the authentication token cookie.

### F-03 — Verbose Error and Stack Trace Disclosure

**Evidence:**
`evidence/F-03/F-03-verbose-error-stacktrace.png`

**Purpose:** Demonstrates disclosure of framework and internal application implementation details through an error response.

### F-04 — Broken Object Level Authorization

**Evidence:**
`evidence/F-04/F-04-broken-object-level-authorization.png`

**Purpose:** Demonstrates that an authenticated user could access another user's basket by changing the basket identifier.

## Evidence Verification

The evidence files listed in this index correspond to the evidence paths documented in the individual finding reports.

Evidence should be reviewed together with the relevant finding description, impact, and remediation recommendation.
