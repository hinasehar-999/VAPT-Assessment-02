# F-01 — Sensitive Password-Derived Data Exposed in JWT Payload

**Severity:** High

## Description

The authenticated user's JSON Web Token (JWT) contains a `password` field
within its client-visible payload. The field contains a password-derived value
and is therefore sensitive authentication information that should not be
included in a client-side session token.

## Affected Component

Authenticated user session / JWT payload

## Evidence

After authenticating with a dedicated test account, the JWT payload was
inspected locally and confirmed to contain a `password` field.

Evidence screenshot:

`evidence/F-01/F-01-jwt-password-field.png`

The actual token and password-derived value were redacted from the evidence
shared in the report.

## Security Impact

Including password-derived information in a client-visible JWT unnecessarily
exposes sensitive authentication data to the client. If an attacker obtains a
valid session token through another vulnerability or session compromise, the
exposed password-derived value could increase the risk of offline credential
analysis or password cracking.

It also violates the principle of minimizing sensitive data within
client-side authentication tokens.

## Recommendation

- Remove password hashes and other sensitive authentication data from JWT
  claims.
- Include only the minimum information required for authentication and
  authorization.
- Review JWT claims to ensure sensitive credentials and credential-derived
  values are never exposed to the client.
- Invalidate and reissue tokens after implementing the change.
- Review the application's session and authentication architecture for other
  sensitive data exposure.

## References

- OWASP JSON Web Token for Java Cheat Sheet
- OWASP Authentication Cheat Sheet
- OWASP API Security — Excessive Data Exposure
