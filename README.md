# Web Application Security Assessment — Assessment-02

## Overview

This project documents a manual web application security assessment of the OWASP Juice Shop within a locally hosted, authorized training environment.

The assessment focuses on identifying security weaknesses, validating their impact, collecting reproducible evidence, assigning risk ratings, and providing practical remediation recommendations.

## Target

**Application:** OWASP Juice Shop  
**Environment:** Local authorized training environment  
**Target URL:** http://127.0.0.1:3000  
**Assessment Type:** Web Application Security Assessment

## Objective

The objective of this assessment was to:

- Identify security vulnerabilities in the target application.
- Validate findings through controlled manual testing.
- Assess potential technical and business impact.
- Capture reproducible evidence for confirmed findings.
- Prioritize vulnerabilities according to severity.
- Provide practical remediation recommendations.

## Authorization and Ethics

All testing documented in this repository was performed exclusively against the locally hosted OWASP Juice Shop training environment.

No external, third-party, or unauthorized systems were tested.

Testing activities were limited to the defined local scope and were conducted for cybersecurity education, assessment practice, and portfolio development.

## Scope

### In Scope

- OWASP Juice Shop application running locally.
- Application APIs and functionality exposed through the local instance.
- Authentication and session behavior.
- Authorization and access-control behavior.
- API response handling.
- Security configuration.
- Error handling and information exposure.

### Out of Scope

- External websites and third-party applications.
- Production systems.
- Third-party infrastructure or services.
- Systems outside the defined assessment scope.
- Any activity that could affect systems outside the defined assessment scope.

## Methodology

The assessment followed a structured manual testing workflow:

1. **Application Reconnaissance**
   - Application discovery
   - HTTP response analysis
   - API endpoint identification
   - Basic technology and configuration observation

2. **Authentication Testing**
   - Login behavior
   - Authentication response handling
   - Session/token behavior
   - Authenticated versus unauthenticated request comparison

3. **Authorization Testing**
   - Access-control verification
   - Object-level authorization testing
   - User-owned resource access comparison
   - Administrative endpoint authorization review

4. **Input Validation Testing**
   - Safe parameter handling checks
   - Error behavior
   - Reflection testing
   - Basic injection indicators

5. **Security Configuration Review**
   - Session cookie security attributes
   - Security headers
   - Error handling behavior
   - Information exposure

6. **Evidence Collection**
   - HTTP responses
   - Browser developer-tool observations
   - Sanitized screenshots
   - Reproducible request/response evidence

7. **Risk Assessment**
   - Severity classification
   - Technical impact
   - Potential business impact
   - Remediation priority

8. **Reporting**
   - Finding documentation
   - Evidence references
   - Remediation recommendations
   - Final risk summary

## Tools and Technologies

- Kali Linux
- Docker
- OWASP Juice Shop
- cURL
- Firefox Developer Tools
- Manual HTTP/API testing
- Command-line inspection and evidence collection

## Findings Summary

| ID | Finding | Severity |
|---|---|---|
| F-01 | Sensitive Password-Derived Data Exposed in JWT Payload | High |
| F-02 | Insecure Session Cookie Configuration | Medium |
| F-03 | Verbose Error and Stack Trace Information Disclosure | Low |
| F-04 | Broken Object Level Authorization (BOLA) in Basket Access | High |

## Risk Overview

The assessment identified two high-severity, one medium-severity, and one low-severity finding.

### High Priority

**F-01 — Sensitive Password-Derived Data Exposed in JWT Payload**

Sensitive password-derived information was observed within a client-visible JWT payload. This unnecessarily exposes authentication-related data to the client.

**F-04 — Broken Object Level Authorization (BOLA) in Basket Access**

An authenticated customer was able to access another user's basket by changing the basket identifier, demonstrating an object-level authorization failure.

### Medium Priority

**F-02 — Insecure Session Cookie Configuration**

The authentication token cookie was observed with `HttpOnly=false`, `Secure=false`, and `SameSite=None`, increasing session exposure risk when combined with other weaknesses.

### Low Priority

**F-03 — Verbose Error and Stack Trace Information Disclosure**

Unexpected API requests resulted in detailed error responses exposing framework information, internal paths, source files, and stack-trace details.

## Assessment Decision Log

The assessment deliberately distinguishes confirmed vulnerabilities from observations and unsuccessful tests.

### Confirmed Findings

- Sensitive password-derived data was confirmed in the client-visible JWT.
- Authentication cookie security attributes were confirmed to be weak.
- Detailed stack traces and internal application paths were confirmed in error responses.
- Unauthorized access to another user's basket was confirmed through object-level authorization testing.

### Tests Not Reported as Vulnerabilities

- Product search SQL injection checks did not produce database errors or other evidence of SQL injection.
- Search input reflection testing did not demonstrate reflected XSS.
- Unauthenticated access to `/rest/admin/application-configuration` returned configuration data, so it was not reported as an unauthorized administrative access vulnerability.
- The basket `OPTIONS` response advertised HTTP methods but did not itself demonstrate unauthorized modification.

This distinction was maintained to reduce false positives and ensure that only evidence-supported findings were included in the final report.

## Evidence Structure

Each confirmed finding has a corresponding evidence file:

```text
evidence/
├── F-01/
│   └── F-01-jwt-password-field.png
├── F-02/
│   └── F-02-token-cookie-security-flags.png
├── F-03/
│   └── F-03-verbose-error-stacktrace.png
└── F-04/
    └── F-04-broken-object-level-authorization.png

```
## Finding Structure

Each finding is documented using the following structure:

- Title
- Severity
- Description
- Affected Component
- Evidence
- Security Impact
- Recommendation
- References

## Recommended Remediation Priority

The recommended remediation order is:

1. **F-04 — Broken Object Level Authorization (BOLA)**
2. **F-01 — Sensitive Password-Derived Data Exposed in JWT Payload**
3. **F-02 — Insecure Session Cookie Configuration**
4. **F-03 — Verbose Error and Stack Trace Information Disclosure**

## Project Structure

```text
VAPT-Assessment-02/
├── README.md
├── findings/
│   ├── F-01-jwt-password-exposure.md
│   ├── F-02-insecure-session-cookie.md
│   ├── F-03-verbose-error-disclosure.md
│   └── F-04-broken-object-level-authorization.md
├── evidence/
│   ├── F-01/
│   │   └── F-01-jwt-password-field.png
│   ├── F-02/
│   │   └── F-02-token-cookie-security-flags.png
│   ├── F-03/
│   │   └── F-03-verbose-error-stacktrace.png
│   └── F-04/
│       └── F-04-broken-object-level-authorization.png
├── screenshots/
└── report/
## Key Takeaways

This assessment demonstrates practical skills in:

- Web application reconnaissance
- API security testing
- Authentication and session analysis
- Authorization testing
- BOLA/IDOR identification
- Security configuration review
- Error and information disclosure analysis
- Evidence-driven vulnerability validation
- Risk prioritization
- Professional security reporting

## Disclaimer

This repository is provided for educational and portfolio purposes.

All testing described in this project was conducted against an intentionally
vulnerable, locally hosted training application within an authorized scope.

Do not reproduce these techniques against systems without explicit permission
from the system owner.

## References

- OWASP Application Security Verification Standard
- OWASP API Security Top 10
- OWASP Authentication Cheat Sheet
- OWASP Session Management Cheat Sheet
- OWASP Authorization Cheat Sheet
- OWASP Error Handling Cheat Sheet
- OWASP JSON Web Token Cheat Sheet
