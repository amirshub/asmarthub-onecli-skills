# Reference — Bedrock replay checklist

## Prerequisite

- [ ] Complete [home-assistant-onecli §0 Foundation](../home-assistant-onecli/SKILL.md#foundation-api-key-connect) (types, defaults file with Bedrock branch, thin `connect/route.ts` api_key path).

## Bedrock files

- [ ] `apps/web/src/lib/apps/bedrock.ts`
- [ ] `apps/web/src/lib/apps/bedrock-connect.ts`
- [ ] `apps/web/src/lib/apps/registry.ts` — `bedrock` in `apps`
- [ ] `apps/web/public/icons/bedrock.svg` (if missing upstream)

## Defaults (verify after merge)

- [ ] `apps/web/src/lib/apps/api-key-connect-defaults.ts` — `providerId === "bedrock"` → field `apiKey` for `access_token`; `...fields` in credentials

## Container config

- [ ] `apps/web/src/app/api/container-config/route.ts` — Bedrock `AppConnection` query; `if (bedrockConnection)` branch sets `CLAUDE_CODE_USE_BEDROCK`, `AWS_BEARER_TOKEN_BEDROCK`, `AWS_REGION`, optional `ANTHROPIC_DEFAULT_*`; `else` = Anthropic path

## Exact connect guard error (JSON `error` string)

```
Bedrock and Anthropic are mutually exclusive. Remove your Anthropic secret before connecting Bedrock.
```

## AWS — Bedrock API keys

- https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys-use.html

## Smoke

1. `pnpm check`
2. With no Anthropic secret: POST connect for `bedrock` with region + apiKey → connection `connected`.
3. With Anthropic secret: connect returns **400** with message above.
4. GET `/api/container-config` with Bedrock connected: response `env` includes `CLAUDE_CODE_USE_BEDROCK=1` and `AWS_REGION` when region stored.
