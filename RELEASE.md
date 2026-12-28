# NCAA 2.7 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.7/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.7) | [Changes since 2.6](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.6...NCAA-2.7)

## Contribution by informed submission

NCAA 2.7 removes the separate contributor license agreement and mandatory signatures for adoption or contribution. A contributor who intentionally submits work for inclusion after notice accepts the applicable terms within their authority. Founding owners can adopt by affirmative designation.

Keep the version, notice, submission and rights evidence. If prior notice or intent is unclear, request an affirmative reply or resubmission before merging. See the [compliance guide](COMPLIANCE.md).

The restrictions on Claude and Anthropic from first NCAA introduction, parallel grants and copyright transfers remain. Earlier agreements and licenses do not automatically change. The complete English license governs.

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.7` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.7 |
| LICENSE SHA-256 | `9C0FAC682EE1B286095AC33720E2EA2BCB8305E926872C91A1939AFB5B57DE2C` |
| Previous tag | NCAA-2.6 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.7
git diff --exit-code NCAA-2.7 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
