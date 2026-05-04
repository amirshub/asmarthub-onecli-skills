---
name: asmarthub-bedrock-onecli
description: >-
  Replays Amazon Bedrock API-key app on OneCLI: beforeApiKeyConnect vs Anthropic
  secret, optional model fields, apiKey→access_token defaults, container-config
  Bedrock env (CLAUDE_CODE_USE_BEDROCK, AWS_REGION, ANTHROPIC_DEFAULT_*).
  Prerequisite: API key connect foundation in home-assistant-onecli §0.
disable-model-invocation: true
---

# Asmarthub — Amazon Bedrock on OneCLI (replay skill)

Use after **§0 Foundation — API key connect platform** from the Home Assistant skill (same tree). If you need Bedrock **without** Home Assistant, copy §0 from there into this repo first.

**Prerequisite:** [home-assistant-onecli/SKILL.md — §0 Foundation](../home-assistant-onecli/SKILL.md#foundation-api-key-connect)

**Full fork order** (upstream `main` → HA skill → this skill → `pnpm check`): [../README.md#replay-on-a-clean-upstream-checkout](../README.md#replay-on-a-clean-upstream-checkout)

---

## §1 Connect — Bedrock app

### [`apps/web/src/lib/apps/bedrock.ts`](apps/web/src/lib/apps/bedrock.ts)

- `AppDefinition` `id: "bedrock"`, `connectionMethod.type: "api_key"` with fields: `region`, `apiKey`, three optional `anthropicDefault*Model` fields.
- `apiKeyOptionalFieldNames`: the three model override field names only (`region` and `apiKey` stay required).
- **`beforeApiKeyConnect: bedrockBeforeApiKeyConnect`** — no `prepareApiKeyConnection` (credentials use defaults).

### [`apps/web/src/lib/apps/bedrock-connect.ts`](apps/web/src/lib/apps/bedrock-connect.ts)

- `bedrockBeforeApiKeyConnect(ctx)`: query `ctx.db.secret.findFirst` for `type: "anthropic"` scoped by **`accountId`** (align with upstream if the schema uses `projectId` or another tenant column).
- If found: `NextResponse.json({ error: "…" }, { status: 400 })` with the exact message in [reference.md](reference.md).
- Else: `null` (route continues).

### [`apps/web/src/lib/apps/registry.ts`](apps/web/src/lib/apps/registry.ts)

- Ensure `bedrock` is imported and listed in `apps` (often already upstream).

---

## §2 Defaults — [`apps/web/src/lib/apps/api-key-connect-defaults.ts`](apps/web/src/lib/apps/api-key-connect-defaults.ts)

- **`resolveAccessTokenFieldName`:** when `providerId === "bedrock"`, use the field named `apiKey` if it exists in `connectionMethod.fields`; otherwise first field (same as other apps).
- **`buildDefaultApiKeyCredentials`:** `access_token` from that resolved field; **`...fields`** spreads all submitted strings into stored credentials (region + optional models + apiKey).

Without the Bedrock branch, `access_token` would incorrectly map to `region` (first field).

---

## §3 Container config — [`apps/web/src/app/api/container-config/route.ts`](apps/web/src/app/api/container-config/route.ts)

After resolving the agent and loading CA:

1. Load **Anthropic secret** metadata (selective vs account-wide) as today.
2. Load **`AppConnection`** for `provider: "bedrock"`, `status: "connected"`, same selective/account pattern.
3. **`authEnv` mutual exclusivity:** if **`bedrockConnection`** exists, **only** emit Bedrock-related vars (do not emit Anthropic placeholders in that branch):
   - `CLAUDE_CODE_USE_BEDROCK = "1"`
   - `AWS_BEARER_TOKEN_BEDROCK = "placeholder"` (orchestrator/SDK fills real value from stored credentials per product contract)
   - Decrypt `bedrockConnection.credentials` JSON: set `AWS_REGION` from `region`; optional `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL` from matching keys when non-empty strings.
4. **`else` branch:** existing Anthropic secret / legacy `ANTHROPIC_API_KEY` placeholder logic unchanged.

**Precedence:** a connected Bedrock row wins over Anthropic secret for **which** auth env block is emitted; connect-time guard still blocks creating Bedrock when an Anthropic secret exists (see §1).

---

## §4 Upstream merge

- Align **`accountId`** vs **`projectId`** (and Prisma `where` clauses) with the clean tree in `bedrock-connect.ts`, `container-config/route.ts`, and any `resolveApiAuth` result shape.
- After upstream edits to `api-key-connect-defaults.ts`, confirm the **`bedrock` / `apiKey`** branch is still present if Bedrock remains in `registry`.

---

Checklist and links: [reference.md](reference.md).
