---
name: asmarthub-home-assistant-onecli
description: >-
  Replays the OneCLI Home Assistant app on a clean tree: REST API Bearer token,
  connection-domain metadata for gateway host matching, NanoClaw-style dynamic
  hosts. Includes §0 API-key connect foundation (types, thin connect route,
  defaults) required before HA; Bedrock skill depends on this §0. Use for HA,
  Asmarthub, gateway apps.rs/connect.rs, or merging upstream onecli/onecli.
disable-model-invocation: true
---

# Asmarthub — Home Assistant on OneCLI (replay skill)

Use this skill when porting **Home Assistant** onto a **fresh or upstream** [onecli/onecli](https://github.com/onecli/onecli) checkout. Paths are relative to the repo root unless noted.

**Companion:** [bedrock-onecli](../bedrock-onecli/SKILL.md) documents Bedrock-only deltas and assumes **§0 Foundation** below is already applied (or duplicated there).

## Execution order on a clean clone

1. Merge or check out clean [onecli/onecli](https://github.com/onecli/onecli) `main` (resolve `projectId` / `credentials_import` as upstream dictates).
2. Apply **this skill** (§0 foundation + §1–§3 Home Assistant); checklist: [reference.md](reference.md).
3. Apply **[bedrock-onecli](../bedrock-onecli/SKILL.md)** (Bedrock deltas + container-config); after upstream edits to [`api-key-connect-defaults.ts`](apps/web/src/lib/apps/api-key-connect-defaults.ts), confirm the Bedrock `apiKey` branch still exists. Checklist: [bedrock reference](../bedrock-onecli/reference.md).
4. Run `pnpm check` and the smoke steps in each skill’s `reference.md`.

Index entry point: [../README.md](../README.md).

<a id="foundation-api-key-connect"></a>

## §0 Foundation — API key connect platform (apply once per tree)

Home Assistant needs a **generic** POST handler and **typed hooks** on `AppDefinition`; implement these before §1–§3.

### 0.1 Types — [`apps/web/src/lib/apps/types.ts`](apps/web/src/lib/apps/types.ts)

Add (or preserve):

- Imports: `NextResponse` (type) from `next/server`, `PrismaClient` from `@onecli/db`.
- `ApiKeyConnectContext`: `{ accountId, providerId, fields }` — **rename `accountId` to match upstream** (e.g. `projectId`) if the clean tree uses that.
- `ApiKeyBeforeConnectContext`: extends above with `db: PrismaClient`.
- `PrepareApiKeyConnectionSuccess` / `PrepareApiKeyConnectionFailure` / `PrepareApiKeyConnectionResult` discriminated union (`ok: true` vs `ok: false` + `response`).
- On `AppDefinition`, optional: `apiKeyOptionalFieldNames`, `beforeApiKeyConnect`, `prepareApiKeyConnection`.

### 0.2 Defaults module — [`apps/web/src/lib/apps/api-key-connect-defaults.ts`](apps/web/src/lib/apps/api-key-connect-defaults.ts)

- `isApiKeyMethod` type guard on `ConnectionMethod`.
- `resolveAccessTokenFieldName(app, providerId)`: for `providerId === "bedrock"` use field named `apiKey` if present; else first field in `connectionMethod.fields` (needed if Bedrock exists; see Bedrock skill).
- `buildDefaultApiKeyCredentials`: `{ access_token: fields[tokenField], ...fields }`.

### 0.3 Thin connect route — [`apps/web/src/app/api/apps/[provider]/connect/route.ts`](apps/web/src/app/api/apps/[provider]/connect/route.ts)

**Upstream note:** canonical upstream may support `credentials_import`, OAuth rejection only, and `auth.projectId`. **Merge** this pattern into the **`api_key` branch** (or equivalent), do not delete upstream-only flows.

For the **api_key** path, enforce:

1. `resolveApiAuth` → tenant id (this doc says `accountId`; align with upstream).
2. `getApp(provider)`; reject if not `api_key` or unavailable (match product rules).
3. Parse `body.fields` + optional `connectionId`.
4. Required-field loop: skip names in `app.apiKeyOptionalFieldNames ?? []` (use `.some` for compatibility).
5. `beforeCtx = { accountId, providerId: provider, fields, db }`; `gate = await app.beforeApiKeyConnect?.(beforeCtx)`; if `gate` return it.
6. If `app.prepareApiKeyConnection`: `result = await app.prepareApiKeyConnection({ accountId, providerId, fields })`; else `buildDefaultApiKeyCredentials` → `{ ok: true, credentials }`.
7. **`if (result.ok === false) return result.response`** (narrowing for TypeScript).
8. `connectionOptions = metadata !== undefined ? { metadata } : undefined`.
9. `reconnectConnection` / `createConnection` / `listConnectionsByProvider` as today; `invalidateGatewayCache(request)`.

Imports: `buildDefaultApiKeyCredentials`, `PrepareApiKeyConnectionResult`, `db`, connection-service, etc.

---

## §1 Web — Home Assistant app

| File | Action |
|------|--------|
| [`apps/web/src/lib/apps/home-assistant.ts`](apps/web/src/lib/apps/home-assistant.ts) | `AppDefinition` `id: "home-assistant"`, `api_key` fields (`connectionDomain`, `accessToken`, `originUrl`), `apiKeyOptionalFieldNames: ["originUrl"]`, `prepareApiKeyConnection: prepareHomeAssistantApiKeyConnection` |
| [`apps/web/src/lib/apps/home-assistant-connect.ts`](apps/web/src/lib/apps/home-assistant-connect.ts) | Domain normalization (≥2 labels, hostname or `https://` URL), optional `GET {origin}/api/` probe with Bearer when origin host is **not** private/local; return `PrepareApiKeyConnectionResult`; metadata `connection_domain`; credentials `access_token` + spread `fields` |
| [`apps/web/src/lib/apps/registry.ts`](apps/web/src/lib/apps/registry.ts) | `import { homeAssistant } from "./home-assistant"`; add `homeAssistant` to `apps` array |
| [`apps/web/public/icons/home-assistant.svg`](apps/web/public/icons/home-assistant.svg) | Icon asset |

HA REST: [REST API](https://developers.home-assistant.io/docs/api/rest/) — Bearer long-lived token, `Content-Type: application/json`, health `GET /api/` (trailing slash).

---

## §2 Labels — [`apps/web/src/lib/services/connection-service.ts`](apps/web/src/lib/services/connection-service.ts)

In `extractLabel`, prefer `metadata.connection_domain` (string) before email/username/name.

---

## §3 Gateway — Rust

### [`apps/gateway/src/apps.rs`](apps/gateway/src/apps.rs)

- `AppProvider` for `home-assistant` with **empty** `host_rules` (no static hostname in `providers_for_host`).
- `host_under_connection_domain(request_host, domain)` — apex or `.{domain}` suffix, ASCII case-insensitive; not substring.
- `ha_connection_metadata_matches_host(metadata, hostname)` — reads `metadata["connection_domain"]`.
- In `build_app_injection_rules` and `#[cfg(test)]` `build_app_injections`: if `provider == "home-assistant"`, Bearer `Authorization` for path `*`.
- Tests: domain matcher edge cases; injection rules; `providers_for_host` must **not** list `home-assistant` statically.

### [`apps/gateway/src/connect.rs`](apps/gateway/src/connect.rs)

In `resolve_app_connections` and `has_account_credentials`: include a row when `host_providers.contains(provider)` **OR** `ha_connection_metadata_matches_host(row.metadata, hostname)` — do **not** early-return when `providers_for_host` is empty; HA matches via metadata only.

---

## §4 Upstream merge notes

- **Tenant id:** upstream `connect` may use `projectId`; keep hooks and Prisma filters consistent with the merged schema.
- **`credentials_import` / BYOC:** preserve upstream [`connect/route.ts`](apps/web/src/app/api/apps/[provider]/connect/route.ts) behavior; fold §0.3 **only** into the `api_key` code path after merge.
- **401 UX:** `provider_for_host_and_path` may still not recognize HA; optional limitation.

---

## Quick “where did it go?” table

| Concern | Location |
|---------|----------|
| Foundation | §0 — `types.ts`, `api-key-connect-defaults.ts`, `connect/route.ts` |
| HA UI + prepare | `home-assistant.ts`, `home-assistant-connect.ts` |
| Registry + icon | `registry.ts`, `public/icons/home-assistant.svg` |
| Labels | `connection-service.ts` `extractLabel` |
| CONNECT + inject | `apps/gateway/src/apps.rs`, `apps/gateway/src/connect.rs` |

Full replay checklist: [reference.md](reference.md).
