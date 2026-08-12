# F-04 — Broken Object Level Authorization (BOLA) in Basket Access

**Severity:** High

## Description

The application fails to enforce object-level authorization on the basket
endpoint. An authenticated customer was able to access another user's basket
by modifying the basket identifier in the request URL.

The authenticated test account owned Basket ID `6` (UserId `25`). Changing the
requested object identifier to Basket ID `1` returned the basket belonging to
UserId `1`.

## Affected Component

Basket API:

`GET /rest/basket/{basketId}`

## Evidence

Authorized baseline:

`GET /rest/basket/6`

Returned the authenticated test user's basket:

- Basket ID: `6`
- UserId: `25`

Authorization test:

`GET /rest/basket/1`

Returned:

- Basket ID: `1`
- UserId: `1`
- Product information
- Basket item quantities

Evidence screenshot:

`evidence/F-04/F-04-broken-object-level-authorization.png`

## Security Impact

An authenticated user can access another user's basket data by changing the
object identifier in the request.

Depending on the information and operations exposed by the endpoint, this
could lead to unauthorized disclosure or manipulation of other users'
e-commerce data.

## Recommendation

- Enforce server-side ownership checks for every basket object requested.
- Verify that the authenticated user's ID matches the owner of the requested
  basket before returning or modifying basket data.
- Return `403 Forbidden` when an authenticated user attempts to access an
  object they do not own.
- Do not rely on client-side controls or unpredictable object identifiers as
  an authorization mechanism.
- Apply object-level authorization consistently across all APIs that access
  user-owned resources.

## References

- OWASP API Security Top 10 — Broken Object Level Authorization
- OWASP Authorization Cheat Sheet
