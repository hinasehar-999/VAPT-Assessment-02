# Risk Matrix

## Purpose

This risk matrix provides a consolidated overview of the vulnerabilities identified during the security assessment. Findings are prioritized according to their potential impact and exploitation risk.

## Findings Risk Overview

| Finding | Severity | Risk Level | Primary Impact                                               | Remediation Priority |
| ------- | -------- | ---------- | ------------------------------------------------------------ | -------------------- |
| F-01    | High     | High       | Exposure of password-derived data in JWT payload             | High                 |
| F-02    | Medium   | Medium     | Weak authentication cookie security controls                 | Medium               |
| F-03    | Low      | Low        | Disclosure of framework and internal application information | Low                  |
| F-04    | High     | High       | Unauthorized access to another user's basket data            | High                 |

## Risk Prioritization

### High — High Priority

**F-01** and **F-04** should be prioritized for remediation.

F-01 exposes password-derived information within a client-visible JWT payload, increasing the risk associated with session compromise and credential analysis.

F-04 demonstrates a broken object-level authorization condition where an authenticated user can access another user's basket by modifying the basket identifier.

### Medium — Medium Priority

**F-02** should be addressed after the High-severity findings. The authentication cookie lacks important security attributes, increasing exposure to client-side access, insecure transport, and cross-site transmission risks.

### Low — Lower Priority

**F-03** should also be remediated as part of application hardening. Verbose error responses disclose implementation details that can assist attacker reconnaissance.

## Recommended Remediation Order

1. **F-01 — High**
2. **F-04 — High**
3. **F-02 — Medium**
4. **F-03 — Low**

## Risk Assessment Note

Severity ratings represent the potential security impact and risk associated with the identified vulnerabilities within the authorized assessment environment. Detailed technical evidence, affected components, validation results, impact analysis, and remediation recommendations are documented in the corresponding finding reports.

