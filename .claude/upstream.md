# Upstream Skill Tracking

All upstream-tracked skills. Update **Commit** (and **Tag**/**Version** where present) and **Last synced** when syncing.

Upstream file paths and the tracking model (release-tag vs commit) are listed per skill — they differ by upstream repo layout.

---

## writing-motoko

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (this repo has no releases/tags). Watch for changes to the skill folder between the pinned commit and `main`; the per-skill `version:` frontmatter field is a secondary signal.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.2.19 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream files:**
  - `skills/writing-motoko/SKILL.md`
  - `skills/writing-motoko/api-reference.md → references/api-reference.md`
  - `skills/writing-motoko/examples.md → references/examples.md`
  - `skills/writing-motoko/references/control-flow.md → references/control-flow.md`
  - `skills/writing-motoko/references/equality.md → references/equality.md`
  - `skills/writing-motoko/references/project-setup.md → references/project-setup.md`
  - `skills/writing-motoko/references/reserved-keywords.md → references/reserved-keywords.md`
  - `skills/writing-motoko/references/type-conversions.md → references/type-conversions.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** upstream ships `version:`, an object `compatibility:` (`toolchain.moc`/`mops.core`/`mops` CLI major), and `caffeineai-subscription:`, and no `metadata:` block. We replace it with our schema: owned `description` (tuned for repo-wide trigger evals), `license: Apache-2.0`, string `compatibility` (`moc >= 1.16.0, core >= 2.6.0, mops >= 3.0.0`), and `metadata.title`/`category`/`summary`/`keywords`. The moc floor is **ours, not upstream's**: upstream declares `>=1.11.2` while documenting `M0267` (first ships in moc 1.12.0, see caffeinelabs/skills#14) and the `.vals()` deprecation `M0269` (first ships in moc 1.16.0). The moc 2 diagnostics it documents (`M0272`, `M0273`, `M0274`, `M0275`, `M0277`) are for projects pinned to moc 2 and are left out of the floor.
  - **mops docs link → `mops-cli` skill:** the body's `https://docs.mops.one/` reference is rewritten to "Load the `mops-cli` skill …". Do not restore the external link on sync.
  - **`## Additional Resources` → `## Additional References`** (section renamed), plus an extra `- **mops tooling**: Load \`mops-cli\` …` bullet not in upstream.
  - **Reference-file paths:** upstream keeps `api-reference.md`/`examples.md` at the skill root; icskills places all non-SKILL files under `references/`, so intra-skill links are rewritten to `references/…`.

---

## migrating-motoko-actors

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.2.12 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream files:**
  - `skills/migrating-motoko-actors/SKILL.md`
  - `skills/migrating-motoko-actors/examples.md → references/examples.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** same transform as `writing-motoko` (owned `description`, `license`, string `compatibility`, `metadata`). The description drops the reference to the retired inline skill and points failures at `troubleshooting-motoko-migrations`.
  - **`## Additional Resources` → `## Additional References`** rename, plus an extra `- **mops tooling**: Load \`mops-cli\` …` bullet not in upstream.
  - **Reference-file path:** `examples.md → references/examples.md`; intra-skill link rewritten.

---

## troubleshooting-motoko-migrations

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.1.10 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream file:** `skills/troubleshooting-motoko-migrations/SKILL.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** same transform as the other two, but **not the same moc floor** — ours is `moc >= 1.15.0, core >= 2.5.0` against upstream's `>=1.11.2`, because this skill's error table documents `M0268` (first ships in moc 1.15.0) and `M0267` (1.12.0). See caffeinelabs/skills#14. The moc 2 diagnostic `M0278` it documents is for projects pinned to moc 2 and is left out of the floor. Body is otherwise 1:1 with upstream (the `## Related skills` heading is kept as-is).

---

## reviewing-motoko

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.1.6 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream files:**
  - `skills/reviewing-motoko/SKILL.md`
  - `skills/reviewing-motoko/references/state-and-persistence.md → references/state-and-persistence.md`
  - `skills/reviewing-motoko/references/type-encoding.md → references/type-encoding.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** same transform as `writing-motoko` (owned `description` tuned for repo-wide trigger evals, `license: Apache-2.0`, string `compatibility` (`moc >= 1.12.0, core >= 2.6.0, mops >= 3.0.0` — raised from upstream's `>=1.11.2` for the same `M0267` reason as `writing-motoko`), `metadata.title`/`category`/`summary`/`keywords`).
  - **`## Additional resources` → `## Additional References`** (section renamed), plus an extra `- **mops tooling**: Load \`mops-cli\` …` bullet not in upstream.

---

## migrating-to-moc-2

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.1.1 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream file:** `skills/migrating-to-moc-2/SKILL.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** same transform as `writing-motoko` (owned `description`, `license: Apache-2.0`, string `compatibility`, `metadata.title`/`category`/`summary`/`keywords`). The skill moves a project to moc 2, so its `compatibility` names the moc 2 toolchain (`moc >= 2.0.0, mops >= 3.0.0`).

---

## caffeine-app

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.1.6 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream files:**
  - `skills/caffeine-app/SKILL.md`
  - `skills/caffeine-app/references/frontend-template.md → references/frontend-template.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** upstream ships `version:`, an object `compatibility:` and `caffeineai-subscription:`. We keep our schema: owned `description`, `license: Apache-2.0`, string `compatibility` (`@caffeineai/cli (the \`caffeine\` command), Node.js >= 20.19, pnpm, mops >= 3.0.0, network access + a caffeine.ai account`), and `metadata.title`/`category`/`summary`/`keywords` (`Integration`).

---

## motoko-commandments

- **Upstream:** https://github.com/caffeinelabs/skills
- **Tracking model:** commit-based (no releases/tags). Same as `writing-motoko`.
- **Commit:** 9a304708b1d2769d6e5509a73c4f48827054aece
- **Upstream version:** 0.1.2 (skill frontmatter `version:`)
- **Last synced:** 2026-12-10
- **Upstream file:** `skills/motoko-commandments/SKILL.md`
- **icskills-owned sections (do not overwrite from upstream):**
  - **Frontmatter (entire block):** same transform as `writing-motoko` (owned `description`, `license: Apache-2.0`, string `compatibility`, `metadata.title`/`category`/`summary`/`keywords`). Upstream declares no moc range; the skill requires Motoko 2.0 syntax, so its `compatibility` names the moc 2 toolchain (`moc >= 2.0.0, mops >= 3.0.0`). Body is 1:1 with upstream.

---

## static-site

- **Upstream:** https://github.com/dfinity/certified-assets
- **Tag:** v1.0.0
- **Commit:** beca5e90fb23eb2de017a82c86c669776027606b
- **Last synced:** 2026-11-18
- **Upstream files:** `docs/` — the certified-assets user documentation is the source of truth for the static-site recipe. The sync check diffs **all files** in `docs/` recursively (`scripts/sync-upstream-check.sh` uses the Git Trees API with `?recursive=1`), so nested `docs/<subdir>/` files are covered. Files today (all top-level): `overview.md`, `routing.md`, `redirects.md`, `headers.md`, `site-files.md`, `access-protection.md`, `governance.md`, `how-it-works.md`, `verifying-contents.md`.
- **Relationship:** the icskills `static-site` SKILL.md is **derived, not 1:1** — it is an agent-focused condensation of the upstream docs plus icskills-only material (legacy asset-canister reference, migration guide, cross-skill links). Treat the upstream diff as an **advisory review trigger**: when `docs/` changes, review whether the SKILL.md or its references need updating; do not mechanically overwrite.
- **icskills-owned sections (entirely icskills-authored, never overwrite from upstream):**
  - The whole `SKILL.md` body (derived/condensed; agent pitfalls, icp.yaml framing, verify commands)
  - `references/legacy-asset-canister.md` — legacy SDK asset canister (`@dfinity/asset-canister`); has no upstream equivalent in certified-assets docs
  - `references/migrating-from-asset-canister.md` — migration guide; icskills-only
  - `## Additional References` — cross-links use icskills skill names
- **Recipe version note:** the recipe is `@dfinity/static-site@<v>` from [dfinity/icp-cli-recipes](https://github.com/dfinity/icp-cli-recipes/releases?q=static-site); its version tracks the certified-assets release. Update pinned versions in code examples when bumping the tag.

---

## mops-cli

- **Upstream:** https://github.com/caffeinelabs/mops
- **Tag:** cli-v3.3.0
- **Commit:** e2affb5ece0627ffc59bb1c8dcb655423fa69f56
- **Last synced:** 2026-09-23
- **Upstream file:** `.agents/skills/mops-cli/SKILL.md`
- **icskills-owned sections:** none — body is 1:1 with upstream; only frontmatter differs
