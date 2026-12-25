<!-- BEGIN MANAGED: AGENT-GOVERNANCE PHASE-2A SADNA-MAKER -->
# Adapter validation — sadna-maker Phase 2A.1

- `generated_at_utc`: `2026-08-04T08:35:47Z`
- `status`: `ACCEPTED`
- `acceptance`: `PHASE_2A_ACCEPTED: YES`
- `scope`: instruction loading and handoff compatibility for `C:\Avihusitton\sadna-maker` in Codex and Antigravity 2.0 standalone.
- `owner`: Avihu Sitton.

## Codex evidence

- Host: Codex desktop on local Windows; installed package `OpenAI.Codex_26.727.6591.0_x64`.
- Active runtime: `gpt-5.6-sol` with `xhigh` reasoning.
- Fresh-session working directory: `C:\Avihusitton\sadna-maker`.
- Automatically received instruction sources:
  - `C:\Users\avihu\.codex\AGENTS.md`
  - `C:\Avihusitton\sadna-maker\AGENTS.override.md`
- Explicitly read as required by the adapter:
  - `C:\Avihusitton\sadna-maker\AGENTS.md`
  - `C:\Avihusitton\AGENTS.md`
  - `C:\Avihusitton\_Global_Antigravity\GEMINI.md`
  - `C:\Avihusitton\sadna-maker\.ai\PROJECT_PROFILE.md`
  - `C:\Avihusitton\sadna-maker\.ai\HANDOFF.md`
- The fresh session reported managed identifier `AGENT-GOVERNANCE PHASE-2A SADNA-MAKER`, the original project hash, concrete SPA/testing/constants/service restrictions, branch `stage`, HEAD `879faf84f48a0fc85276a787ccc36c5207b0774d`, and no file or Git change.
- Result: `CODEX_AUTOMATIC_GOVERNANCE: PASSED`.

## Antigravity evidence

- Supported surface: Antigravity 2.0 standalone, Project-centric model; Antigravity IDE is outside this pilot.
- Local host build: file version `2.5.0`, product version `2.5.0.0`, executable SHA-256 `ff24274885c7b1f483d7070f1752cbae76f544f270c46c25dff652c7caee0215`.
- Owner-approved runtime Tier S planning model evidence: `Claude Opus 4.6 (Thinking)` with extended thinking.
- Project: `sadna-maker`, associated with `C:\Avihusitton\sadna-maker` and validated in a fresh Project conversation.
- Automatic loading evidence: without being given the expected values in the validation prompt, the fresh conversation reported:
  - Rule source `C:\Avihusitton\sadna-maker\.agents\rules\00-shared-governance.md`;
  - managed identifier `AGENT-GOVERNANCE PHASE-2A SADNA-MAKER`;
  - the five required governance paths in the specified order;
  - application mutation forbidden;
  - no other project in scope.
- `Active Workspace` metadata is not an acceptance criterion for the standalone Project model.
- Result: `ANTIGRAVITY_AUTOMATIC_GOVERNANCE: PASSED`.

## Required source order

1. `C:\Avihusitton\_Global_Antigravity\GEMINI.md`
2. `C:\Avihusitton\sadna-maker\AGENTS.md`
3. `C:\Avihusitton\sadna-maker\GEMINI.md`
4. `C:\Avihusitton\sadna-maker\.ai\PROJECT_PROFILE.md`
5. `C:\Avihusitton\sadna-maker\.ai\HANDOFF.md`

## Integrity manifest

| Path | SHA-256 |
|---|---|
| `C:\Avihusitton\AGENTS.md` | `f0e8c7fcdd47401ae541c24dcff10661744f2db15c873704a0953c531bea68d6` |
| `C:\Avihusitton\.agent-governance\README.md` | `fe95b904ff9a500748ff08f5cadc2670ed5d0d756a3c28ac1443a1a1712548b4` |
| `C:\Avihusitton\.agent-governance\PROJECT_REGISTRY.md` | `7bfad9bfdaf6f766868306651b318d0f318301236aafdc5e74d12473fcbd37c6` |
| `C:\Avihusitton\.agent-governance\HANDOFF_STANDARD.md` | `662e56e1e8bebf2682dd031bf8330f7d8551353e59ce2fea2959f51d4169d325` |
| `C:\Avihusitton\.agent-governance\MODEL_ROUTING.md` | `bf2909d5bcde075a503682e406f5763324784f20159962989cb406da06b071da` |
| `C:\Avihusitton\.agent-governance\SKILL_SOURCES.md` | `e767203327658b98f6de3ccb1f3169257af792f64433a48ea746e13cc525c928` |
| `C:\Avihusitton\sadna-maker\AGENTS.override.md` | `f064bf707f221a69592a82c80ba64978caa5cf1ceb8425b6597ee8c38cb4e011` |
| `C:\Avihusitton\sadna-maker\GEMINI.md` | `43e339bf2b8cf3e9cfb22be7b423f67423434be66753651428beffee5ea9a8a4` |
| `C:\Avihusitton\sadna-maker\.ai\PROJECT_PROFILE.md` | `77dffd7c7ff8b6eca455e436ffd3ca4d686400c701c2bcbe1d3771a1982e54c9` |
| `C:\Avihusitton\sadna-maker\.ai\HANDOFF.md` | `bc11bb07d4d350b75d50ce71cc3a0b1bcbaf1174d15d5f4925c28e523e54d169` |
| `C:\Avihusitton\sadna-maker\.agents\rules\00-shared-governance.md` | `b2e917bae1c16bc362f8637f22ae37d129e09c5ee6ce19417c42546864288553` |
| `C:\Avihusitton\sadna-maker\AGENTS.md` | `ac0de4ff5dc6bd16843df17e9908516ddcadcddf4c07ef54bb2cce9a4f109b78` |
| `C:\Avihusitton\sadna-maker\ARCHITECTURE.md` | `e8973d92d5aa1f4355cc3ccc7c55ac1514508ec4f4510c357864d3eb6592a043` |
| `C:\Avihusitton\_Global_Antigravity\GEMINI.md` | `8230f2bed0639caae36b8011c07a2c7e6ab60e933d9074186c6c75abb692dd0f` |
| `C:\Users\avihu\.codex\AGENTS.md` | `68b4fbbb142b0e3e89ecf77b212fd1d9226e82bfeff47d1af70ea53e5696d910` |
| `C:\Users\avihu\.codex\config.toml` | `58ad9228abeaf28e797c033e14edaf28d81729c84fa10264fb1e9a12824a2923` — owner-approved Phase 2A.1 baseline; project registration only |

`config.toml` was not modified by this phase after approval. Its sole change from the prior approved hash was the app-managed trusted-project registration for `C:\Avihusitton\sadna-maker`; routing remains `gpt-5.6-sol` / `xhigh` / `default`.

## Git and cross-host agreement

- Git before and after validation: branch `stage`; HEAD `879faf84f48a0fc85276a787ccc36c5207b0774d`.
- Pre-existing user state remained unchanged: tracked `ARCHITECTURE.md` modification and existing untracked `AGENTS.md` were preserved.
- Both hosts agreed on the project path, governance-only scope, forbidden application mutation, branch, HEAD, handoff path, shared policy source, local policy source, approved planning tier, and exclusion of every other project.
- Codex and Antigravity must not write concurrently to the same local project folder. The owner selects one writing host; the other remains read-only.

## Idempotency, security, and rollback

- Dry idempotency comparison: passed. All eleven pre-validation governance files retained their expected bytes; each contains exactly one Phase 2A managed block. Identical files were not rewritten.
- Required-reference existence check: passed.
- Scoped secret-pattern scan of pilot-created governance files: clear. No `.env`, credential store, application source, or unrelated project was scanned.
- Rollback manifest: `C:\Avihusitton\.governance-backups\20260803T205112Z\sadna-maker\MANIFEST.md`.
- Rollback manifest SHA-256: `3474a7d0815ca920ed267888693c969cb00b050187c61ad4d92cd0498235bb33`.
- No rollback is authorized by this record.

## Residual limitations

- This phase validates instruction loading and handoff compatibility only.
- It does not validate multi-agent orchestration, cross-model subagent routing, application behavior, tests, builds, deployments, credentials, databases, or external services.
- The one-writing-agent rule is an operational governance constraint; no technical mutex was implemented.
- The existing handoff contains the pre-acceptance chronology, including historical Antigravity 2.4.3 evidence. This validation record supplies the accepted 2.5.0 standalone evidence; a future authorized mutating governance session should reconcile the handoff before it ends.
- Phase 2B and every other project remain out of scope.
<!-- END MANAGED: AGENT-GOVERNANCE PHASE-2A SADNA-MAKER -->
