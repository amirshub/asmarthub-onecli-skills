# Reference — Home Assistant replay checklist

## Apply order

1. §0 Foundation (`types.ts`, `api-key-connect-defaults.ts`, merge `connect/route.ts` api_key path).
2. §1 Web HA files + registry + icon.
3. §2 `extractLabel` + `connection_domain`.
4. §3 Gateway `apps.rs` + `connect.rs`.
5. `pnpm check`; manual: connect HA, agent request under a hostname under `connection_domain`, confirm Bearer injection.

## §0 files (foundation)

- [ ] `apps/web/src/lib/apps/types.ts` — contexts + `PrepareApiKeyConnectionResult` + `AppDefinition` optional hooks
- [ ] `apps/web/src/lib/apps/api-key-connect-defaults.ts` — full file (includes Bedrock `apiKey` branch for coexistence)
- [ ] `apps/web/src/app/api/apps/[provider]/connect/route.ts` — thin dispatcher merged with upstream shape

## §1 Web (HA-only)

- [ ] `apps/web/src/lib/apps/home-assistant.ts`
- [ ] `apps/web/src/lib/apps/home-assistant-connect.ts`
- [ ] `apps/web/src/lib/apps/registry.ts` — import + `apps` entry
- [ ] `apps/web/public/icons/home-assistant.svg`

## §2 Labels

- [ ] `apps/web/src/lib/services/connection-service.ts` — `extractLabel` first checks `connection_domain`

## §3 Gateway

- [ ] `apps/gateway/src/apps.rs` — provider entry, `host_under_connection_domain`, `ha_connection_metadata_matches_host`, `build_app_injection_rules` / test helpers, unit tests
- [ ] `apps/gateway/src/connect.rs` — filter `resolve_app_connections` + `has_account_credentials`

## Metadata / credentials (HA)

**`AppConnection.metadata`:**

```json
{ "connection_domain": "ha.example.com" }
```

**Encrypted credentials JSON:** at least `access_token` (long-lived token); form fields may be spread for debugging — **gateway host matching uses metadata only**.

## HA REST

- https://developers.home-assistant.io/docs/api/rest/

## NanoClaw context

- `docs/nanoclaw-integration.md` — agents use gateway; CONNECT hostname can be a subdomain of `connection_domain`.
