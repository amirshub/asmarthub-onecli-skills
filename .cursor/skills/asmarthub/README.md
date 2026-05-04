# Asmarthub skills

Project-local Cursor skills for smart-home / gateway work and related LLM provider wiring.

| Skill | Path |
|-------|------|
| Home Assistant × OneCLI (includes §0 API-key connect foundation) | [home-assistant-onecli/SKILL.md](home-assistant-onecli/SKILL.md) |
| Amazon Bedrock × OneCLI (prerequisite: HA skill §0) | [bedrock-onecli/SKILL.md](bedrock-onecli/SKILL.md) |

<a id="replay-on-a-clean-upstream-checkout"></a>

## Replay on a clean upstream checkout

Use this when you want **current** [onecli/onecli](https://github.com/onecli/onecli) `main` plus the Asmarthub patches:

1. Merge or check out clean [onecli/onecli](https://github.com/onecli/onecli) `main` (resolve `projectId` / `credentials_import` as upstream dictates).
2. Apply the **Home Assistant** skill ([SKILL.md](home-assistant-onecli/SKILL.md) — includes §0 foundation + HA); use [home-assistant-onecli/reference.md](home-assistant-onecli/reference.md) as a file checklist.
3. Apply the **Bedrock** skill ([SKILL.md](bedrock-onecli/SKILL.md)); after any upstream edits to `api-key-connect-defaults.ts`, confirm the Bedrock `apiKey` branch is still present. Use [bedrock-onecli/reference.md](bedrock-onecli/reference.md) for checks.
4. Run `pnpm check` and the smoke steps in each skill’s `reference.md`.

The same steps appear at the top of [home-assistant-onecli/SKILL.md](home-assistant-onecli/SKILL.md).

Add more skills here as sibling folders (each with its own `SKILL.md`).
