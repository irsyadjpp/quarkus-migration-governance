# Setup — Quarkus Migration Governance for Cline

1. Copy `.clinerules/quarkus-migration.md` into your repo's `.clinerules/` folder (create it if it
   doesn't exist) — or, if your Cline version doesn't support the folder form, copy its content
   into a single `.clinerules` file at repo root instead.
2. Copy the `docs/quarkus-migration-governance/` folder into your repo (any location — just keep
   the paths referenced inside `quarkus-migration.md` consistent, or update them if you move it).
3. Open a Cline task in that repo and try something like "assess this service for Quarkus
   migration" or "generate a BRD for this service" — Cline should read `.clinerules/`
   automatically, then open the matching reference file per the router table.

## If it still doesn't follow the reference files

Cline's rule-loading behavior isn't something I can verify live in this session — if it loads
`.clinerules` but doesn't open the referenced files on its own, that's an instruction-following
gap rather than a discovery gap (the file IS in context, it's just not being acted on). Two
things to try:

- Explicitly ask in your task message: "read docs/quarkus-migration-governance/references/phase-0-discovery.md first."
- For the BRD/FSD/SRS/TSD prompts specifically, skip the router entirely and paste the full
  content of the relevant `*-generation-prompt.md` file directly as your task message — this
  always works regardless of how well Cline follows the router instruction.

## Keeping this in sync

This bundle is generated from the same source as the Claude Agent Skills package
(`quarkus-migration-governance.skill`). If you update one, the other will drift unless you
regenerate both from the same edits — there's no automatic sync between the two formats.
