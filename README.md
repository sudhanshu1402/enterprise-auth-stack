<div align="center">

<img src="https://raw.githubusercontent.com/sudhanshu1402/enterprise-auth-stack/main/assets/hero.svg" width="100%" alt="enterprise-auth-stack as a blueprint: browser to Express and Passport, which reads the tenant&#x27;s IdP config from Secrets Manager on every request, talks to the tenant IdP, and issues a 1 hour internal JWT. When the IdP rotates its cert, the very next login works. Spec: Admin maps to admin, else member; duplicate SCIM user returns 409; rate limits 600 and 300 per 15 minutes." />

[![CI](https://github.com/sudhanshu1402/enterprise-auth-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/sudhanshu1402/enterprise-auth-stack/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

# SAML sign-in and SCIM provisioning

What happens when a tenant rotates its signing certificate? This reference implementation [loads tenant configuration](src/secrets.ts) on each request. That trades a Secrets Manager lookup for fresh configuration at sign-in.

SAML handles authentication. [SCIM routes](src/routes/scim.ts) manage the user lifecycle. The demo stores users in memory, so restarting the process clears them.

## Architecture

```mermaid
graph TB
    Browser[Browser] -->|GET /saml/:tenantId/login| API[Express + Passport.js]
    API -->|Fetch tenant SAML config| SM[AWS Secrets Manager]
    SM -->|entryPoint, issuer, cert| API
    API -->|SAML AuthnRequest| IdP[Enterprise IdP - Okta / Azure AD]
    IdP -->|SAML Assertion POST| API
    API -->|JIT Role Mapping| JWT[Issue Internal JWT]
    JWT -->|Uniform token| MS[Internal Microservices]

    IdP2[IdP Admin Console] -->|SCIM 2.0 Push| SCIM[SCIM Provisioning Router]
    SCIM -->|Create/Delete Users| DB[(User Database)]

    style API fill:#2d3748,color:#fff
    style SM fill:#ff9900,color:#000
    style IdP fill:#0052cc,color:#fff
    style JWT fill:#059669,color:#fff
```

`/api/auth/saml/:tenantId/login`: fetch config, build the AuthnRequest, verify the signed assertion, map groups to roles (`Admin` -> `admin`, else `member`), issue a 1h JWT.

## Proof it runs

![sign, verify, rotate the secret: the old token FAILS verification against the rotated secret, a new token issued under it verifies clean](https://raw.githubusercontent.com/sudhanshu1402/enterprise-auth-stack/main/assets/demo.svg)

Calls the real `issueInternalToken` and `mapGroupsToRole` exports directly, no server needed. `npm run assets` regenerates it from `scripts/demo-sign-verify-rotate.ts`.

## Key decisions

| Decision | Why | Trade-off |
|---|---|---|
| IdP config resolved per request | rotated cert works immediately | 2 Secrets Manager calls/login |
| JIT role mapping from `groups` | no manual provisioning pre-login | role change needs fresh login |
| Dev fallbacks fail closed in prod | never trust a mock IdP or dev key | `.env` must be set right |

Full reasoning: [docs/DESIGN.md](docs/DESIGN.md).

## SCIM

Bearer-secured CRUD + PATCH deprovision. Duplicate `userName` -> 409, `scimType: uniqueness`.

```bash
curl -X POST http://localhost:3000/scim/v2/Users \
  -H "Authorization: Bearer $SCIM_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"userName": "jane@corp.com", "name": {"givenName": "Jane"}, "active": true}'
```

## Rate limits

Per-IP, on by default. `/api/auth/saml/:tenantId/login` is unauthenticated and resolves the
tenant IdP from Secrets Manager on every request, so without a cap anyone who can guess a
tenant slug turns sockets into a bill.

| Routes | Default | Override |
|---|---|---|
| SAML login + callback | 600 / 15 min | `SSO_RATE_LIMIT` |
| `/scim/v2` | 300 / 15 min | `SCIM_RATE_LIMIT` |

Deliberately loose: a B2B tenant egresses through a handful of NAT addresses, so several
hundred real employees can share one source IP during a morning login rush. Locking out a
paying customer is the worse failure.

Behind a load balancer, set `TRUST_PROXY` to the number of proxy hops. Left unset Express
trusts nothing, which is right for a directly reachable process and safe everywhere else,
but behind a balancer it means every request arrives from one address and the whole
internet shares a single bucket.

## Run it

```bash
npm install
cp .env.example .env      # AWS_REGION, JWT keys, SCIM token
npm run dev
```

OpenAPI spec at `/api-docs`.

## Tests

```bash
npm test    # no network, no AWS credentials
```

Covers role mapping, SAML resolution + replay cache, JWT claims, SCIM store + patch parsing, prod/dev fallbacks, OpenAPI-vs-routes parity.

## Deploy

```bash
docker build -t auth-stack .
docker run -e AWS_REGION=us-east-1 -e NODE_ENV=production \
  -e SCIM_BEARER_TOKEN=... -e JWT_SECRET_DEV_ONLY=... auth-stack
```

Non-root image; `render.yaml` included.

## What it doesn't do

| Gap | Real answer |
|---|---|
| Replay cache is an in-process `Map` | needs Redis for >1 replica |
| Rate limits count per process | same: a shared store for >1 replica |
| SAML only | most modern IdPs speak OIDC |
| HS256 shared secret | RS256 + public key is the real answer |
| No audit log | first thing compliance asks for |
| SCIM is synchronous | a 1000-user sync will feel it |

## Deep-dive

[System Design Portal](https://sudhanshu1402.github.io/system-design-portal/auth-stack).

---

<sub>Part of [sudhanshu1402](https://github.com/sudhanshu1402)'s work: [keel](https://github.com/sudhanshu1402/keel) · [nocap](https://github.com/sudhanshu1402/nocap) · [receipts](https://github.com/sudhanshu1402/receipts) · **enterprise-auth-stack** · [distributed-queue-engine](https://github.com/sudhanshu1402/distributed-queue-engine) · [multi-region-mongo-patterns](https://github.com/sudhanshu1402/multi-region-mongo-patterns) · [otel-sdk-node](https://github.com/sudhanshu1402/otel-sdk-node) · [llm-assessment-pipeline](https://github.com/sudhanshu1402/llm-assessment-pipeline). Write-ups on the [System Design Portal](https://sudhanshu1402.github.io/system-design-portal/).</sub>

## License

MIT
