# TestForge v2.0.5

TestForge v2.0.5 brings the public GitHub repository, Codex plugin, Claude archives, project site, customer documentation, release manifests, and package receipts into complete version alignment while consolidating all v2.0.3 and v2.0.4 verification upgrades under one distinct release identity.

## What changed in v2.0.5

- **Mandatory verification reflex (from v2.0.3, public-cleaned):** `software-verification/SKILL.md` fires by reflex across nontrivial code changes, Augment/skill builds, complex multi-file or schema-crossing deliverables, and repository pushes or releases—never opt-in—while keeping the exact metered-verification preflight and no-premature-sealing contracts intact.
- **Producer-driven & populated-state oracles (from v2.0.4):** `software-verification/SKILL.md`, `references/core/oracle-design.md`, `verification-reviewer/SKILL.md`, and `verification-reviewer/adversarial-checks.md` explicitly reject empty-store tests and author-invented fixtures that mirror a reader's own guessed schema, requiring real producer output or populated state so silent empty or zero returns cannot pass.
- **Unified v2.0.5 version custody across every surface:** Synchronized `plugins/testforge/`, `testforge/`, `claude-ai/`, `releases/v2.0.5/`, `release-docs/`, `docs/index.html`, `README.md`, `ARCHIVE-CUSTODY.md`, `delivery/`, and both source-tree `release-manifest.json` inventories to `2.0.5` (`2026-12-21`), repairing all stale `2.0.0`/`2.0.1`/`2.0.3` doc links and version pins.
- **Non-blocking standalone validation guidance:** `release-docs/VALIDATION.md` clarifies that a detached `.sha256` file is checked when supplied beside the archive (such as on GitHub Releases) and is not required when verifying an extracted archive via `python tools/verify_release.py .`.
- **Full repository test restoration:** Updated version-identity, public-distribution, host-packaging, and documentation-currency suites to `2.0.5` and resolved the `release-docs/ROOT-README.md` local link check without weakening any assertion.

## Evidence boundary

This release preserves all 114 runtime skill files byte-identical across Codex plugin source, standalone package mirror, and flat Claude upload archives. Static package verification, deterministic tool/eval/distribution/documentation suites, and independent fresh-context `$verification-reviewer` review verify the frozen candidate; live host installation, discovery, and external model behavior remain separate observations. Previous release tags (`v2.0.0`, `v2.0.1`, `v2.0.3`) and published shelf versions (`v2.0.4`) remain untouched under immutable-version custody.
