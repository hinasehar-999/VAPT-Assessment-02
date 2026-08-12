# F-02 — Insecure Session Cookie Configuration

**Severity:** Medium

## Description

The application's authentication token is stored in a browser cookie with
HttpOnly disabled, Secure disabled, and SameSite set to None.

## Affected Component

Authentication `token` cookie

## Evidence

The `token` cookie was observed with:

- HostOnly: true
- HttpOnly: false
- Secure: false
- SameSite: None

Evidence screenshot:

`evidence/F-02/F-02-token-cookie-security-flags.png`

## Security Impact

Without the HttpOnly attribute, client-side JavaScript can access the session
cookie if an XSS condition is present. Without Secure, the cookie is not
restricted to HTTPS. SameSite=None permits cross-site cookie transmission,
which can increase exposure depending on other application protections.

## Recommendation

Configure authentication cookies with:

- HttpOnly: true
- Secure: true when served over HTTPS
- An appropriate SameSite policy, preferably Lax or Strict where application
requirements permit.

Also review XSS and CSRF protections.
