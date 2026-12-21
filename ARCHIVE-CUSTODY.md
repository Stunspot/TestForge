# TestForge archive custody

TestForge v2.0.5 is the current two-skill distribution family. The maintained package is `testforge/`; the Codex plugin is `plugins/testforge/`. Current standalone uploads are `claude-ai/software-verification-v2.0.5.zip` and `claude-ai/verification-reviewer-v2.0.5.zip`. The current accepted customer kit is `releases/v2.0.5/TestForge-v2.0.5.zip`, identified by `verification/estate-root-review/CURRENT-RELEASE.json`; its adjacent checksum binds the final bytes when supplied beside the archive (such as on a GitHub Release), while extracted bundles verify directly via `python tools/verify_release.py .`. The v2.0.5 GitHub release download is maintained at these accepted bytes. `releases/v2.0.0/`, `releases/estate-completion-20261010/`, and `releases/v2.0.1/` retain earlier frozen kits. Delivery sidecars are versioned under `delivery/`.

## Historical release repair

The original published v1.1.7 assets are restored from verified pre-maintenance backups. The original complete ZIP has SHA-256 `65507bef84f1726e639aff77d4c6379e40b80197664514665060f8b82403377e`. Its source tag remains unchanged. The September 5 same-version replacement is superseded by the distinct 2.0.0 release; it must not be represented as the original 1.1.7 bytes.

Earlier release directories and tags retain their own history. The latest retained OpenAI skills-only portal packet remains `release-assets/v1.1.4/Plugin-TestForge-v1.1.4-OpenAI-Submission.zip`, with its separately governed custody record. No new portal submission is claimed.

## Evidence boundary

Source presence, static verification, archive construction, remote readback, installation, discovery, invocation, and healthy behavior are separate evidence states. Release receipts establish only their recorded scope. A new release does not retroactively change an earlier assessment.

Rebuild only the new current derivative from maintained source. Preserve old tags and verified original release assets. Download published assets and compare them with the governed local objects before treating remote custody as complete.
