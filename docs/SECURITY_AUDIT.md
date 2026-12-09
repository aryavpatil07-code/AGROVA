# Agrova — Initial Security Audit

Audit scope: publicly readable default-branch files and selected source/configuration files inspected during this review. This is a static, limited review; it is not a penetration test, dependency vulnerability scan, deployment audit or proof that the repository contains no secrets.

## Confirmed findings

### High priority — demo OTP is not authentication
`src/components/RoleSelectionScreen.jsx` sets the OTP to the literal `1234` in the browser and accepts it locally. Anyone can bypass the intended verification. Remove this demo flow before production and use a server-side OTP provider with rate limits, expiry, attempt limits and abuse monitoring.

### High priority — client-side environment values are public
`src/components/PricePredictor.jsx` reads `import.meta.env.VITE_API_KEY` and `VITE_API_ENDPOINT`. Vite embeds VITE-prefixed values into the browser bundle. Never put private credentials in VITE variables. Move authenticated requests behind a server API; keep provider keys server-side.

### Medium priority — simulated data is presented as live/verified
The price predictor contains timer-driven random market events, fixed sample logs, hard-coded consensus percentages and sample anomaly records. These are simulations, not a real market feed. Clearly label demo data and do not show fabricated prices or verification as live facts.

### Medium priority — Python predictor has a runtime import defect
`mandi_ml_predictor.py` reads `os.getenv("AGROVA_API_KEY")` but did not import `os`. A fix adding the missing import is included on this branch.

### Medium priority — data quality rules can reject valid market movements
The Python sanitizer uses static crop benchmarks and rejects old records beyond 60 days. That is unsuitable for historical training data and may reject legitimate price spikes. Make validation configurable by use case; preserve source records and quarantine with reasons rather than silently discarding.

## Secret scan status
A repository code search for common credential-related terms returned no matches in the available search response. This is not a guarantee that no secret exists: the search index may be incomplete, encoded values may evade search, and deployment secrets are outside repository scope. Review all history and deployment settings manually.

## Immediate incident-response actions
1. Rotate any credential that has ever been committed or placed in a VITE_* variable. Deleting it from the latest commit is not enough.
2. Check Git history, Vercel environment variables, deployment logs and provider dashboards for unexpected use.
3. Set least-privilege scopes, usage limits, domain/IP restrictions where supported, and alerts.
4. Keep production secrets in server-side environment variables or a secret manager.
5. Add secret scanning and dependency scanning to CI.
6. Add authentication, authorization, rate limiting, input validation, secure cookies and audit logs before handling real users or payments.

## Not verified in this review
- Vercel environment variables and deployment configuration.
- Runtime API endpoints and network traffic.
- Full Git history secret scanning.
- Dependency CVEs and Android release signing.
- Database security, authorization rules and production access controls.

Do not treat the application as production-secure until these checks are completed.
