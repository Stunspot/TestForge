# TestForge: validation and evidence boundary

## Run the portable verifier

1. Open a terminal at the extracted release root.
2. Run:

   ```text
   python tools/verify_release.py .
   ```

3. Require exit code `0`, `"ok": true`, and an empty findings list.
4. Compare the result with [verification-report.json](../releases/v2.0.5/verification-report.json).

The verifier checks manifest-to-Codex byte parity, Claude ZIP hashes and members, ZIP path safety, plugin metadata, the documentation set, and private-topology leakage.

## Check the canonical archive

From the unextracted staging or download directory in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 '.\TestForge-v2.0.5.zip'
Get-Content '.\TestForge-v2.0.5.zip.sha256'
```

When a detached `.sha256` file is supplied beside the archive (such as on a GitHub release), the computed digest must match it. Standalone downloads without a separate `.sha256` file do not require one; run `python tools/verify_release.py .` on the extracted bundle instead.

## What this proves

- Static source-record, Codex payload, and Claude archive parity.
- Declared exclusions and deterministic ZIP membership.
- Canonical-to-backup copy parity when the detached estate receipt records both files.

## What this does not prove

- Installation or host discovery.
- Invocation, routing quality, or healthy live tools.
- External publication or first customer value.

Record those states separately. See the [host evidence boundary](HOST-EVIDENCE-BOUNDARY.md) and [support procedure](SUPPORT.md).
