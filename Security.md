Iris holds personal and financial information about low-income households, so security is a core requirement. Privacy rules are on [[Privacy & Data Protection]].

## Requirements

| ID | Requirement |
| --- | --- |
| SEC-01 | HTTPS only (HSTS); secure, HttpOnly, SameSite=Lax session cookies; CSRF protection |
| SEC-02 | Passwords hashed with Argon2; at least 10 characters; common passwords refused |
| SEC-03 | Two-factor sign-in (authenticator app) required for intake workers and admins |
| SEC-04 | Sign-in limited to 5 failed attempts per 15 minutes; public forms rate-limited |
| SEC-05 | Permission checked on the server for every endpoint; deny by default; tested automatically |
| SEC-06 | Uploaded files are private; staff open them through links that expire after 5 minutes; uploads limited by type and size; photo metadata removed |
| SEC-07 | Secrets never in the repository |
| SEC-08 | Every access to a household file and every decision written to an append-only audit log |
| SEC-09 | Logs never contain personal data or document content |
| SEC-10 | Dependencies audited in CI; regular OWASP ZAP baseline scan |

## User stories

| Story | Covers |
| --- | --- |
| [US-01 Sign in and sign out](https://github.com/B-A-D-R-SL/iris/issues/422) | Sign-in, failed-attempt limit |
| [US-07 Role-based access on every request](https://github.com/B-A-D-R-SL/iris/issues/434) | Permission matrix, deny by default, automated test of every endpoint |
| [US-09 Two-factor sign-in for staff](https://github.com/B-A-D-R-SL/iris/issues/436) | Authenticator app for intake workers and admins, recovery codes |
| [US-62 Audit log](https://github.com/B-A-D-R-SL/iris/issues/547) | Record of file access and decisions |
| [SET-27 Accessibility and security audit](https://github.com/B-A-D-R-SL/iris/issues/418) | Security audit |

## What's in place today

- **Secrets stay out of the code.** The Django secret key comes from an environment variable, `.env` files are ignored by Git, and CI tokens are stored as GitHub secrets. Production refuses to start with the placeholder key.
- **Production settings.** Debug off, allowed hosts required, HTTPS redirect, secure session and CSRF cookies ([production.py](https://github.com/B-A-D-R-SL/iris/blob/main/backend/iris/settings/production.py)).
- **Password checks.** Passwords that are too short, too common, only numbers or too close to the user's details are refused.
- **Dependency audits.** CI fails on known vulnerabilities: `pip-audit` for the backend, and `pnpm audit` on high and critical issues for the frontend.
- **Locked-down CI.** The CI workflow has read-only access and pins every action to an exact commit.
- **Append-only audit log (SEC-08).** Household search records which household files were returned and who searched for them. [FIX-09](https://github.com/B-A-D-R-SL/iris/pull/658) adds an audit event that records who published a rule, its type, and its version. The application log emits `rule_published` after the publication commits.
- **Logs without personal data.** Backend logs keep only a fixed list of fields; message text, exception details, request bodies, query strings, headers and personal information are dropped ([[Infrastructure & Tools]]).
- **Code review.** [Review rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/05-process/review-rules.md) 4 (every endpoint checks role and ownership, deny by default) and 5 (no sensitive data in logs, emails or storage). CodeRabbit's setup includes matching "Role and ownership" and "Sensitive data" checks.
- **Branch protection.** `main` only accepts pull requests with a teammate's approval and passing backend and frontend checks.
- **SonarQube Cloud.** Pull requests and `main` are scanned, and the quality gate includes security conditions.

The other requirements arrive with the user stories above.
