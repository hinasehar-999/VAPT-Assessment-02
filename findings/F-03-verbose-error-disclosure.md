# F-03 — Verbose Error and Stack Trace Information Disclosure

**Severity:** Low

## Description

The application returns detailed error information when an unexpected API path
is requested. The error response discloses the underlying web framework
version, internal application paths, source file locations, and stack trace
details.

## Affected Component

Application error handling / invalid API route handling

## Evidence

Request:

`GET /rest/invalid-test`

The response returned HTTP 500 and exposed internal implementation details,
including:

- Express version: `4.22.1`
- Internal application paths under `/juice-shop/build/`
- Source file names and line numbers
- Internal route and utility modules

Evidence screenshot:

`evidence/F-03/F-03-verbose-error-stacktrace.png`

## Security Impact

Detailed error messages provide attackers with information about the
application's technology stack, internal directory structure, source modules,
and execution flow. This information can assist reconnaissance and make
targeted exploitation easier when combined with other vulnerabilities.

## Recommendation

- Return generic error messages to clients.
- Disable detailed stack traces and debug information in production.
- Log detailed exceptions server-side instead of exposing them in HTTP
  responses.
- Implement a centralized production-safe error handler.

## References

- OWASP Error Handling Cheat Sheet
- OWASP Information Exposure
