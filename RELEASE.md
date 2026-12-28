# NCAA 2.6 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.6/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.6) | [Changes since 2.5](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.5...NCAA-2.6)

## First NCAA introduction

The project-wide restriction starts when a project first adopts any NCAA edition or first uses covered material, whichever comes first. Keep a dated revision and an inventory of the actual dependencies. Pre-existing work can remain without proving a negative across the entire upstream history.

Restricted tools must stop before introduction. Later processing, including automated routes and affected dependency builds, remains subject to the ban. The cutoff does not reset on a version change. Prior grants and third-party rights remain separate.

## Adoption

Existing grants do not automatically change. Review the [rights undertaking](CLA.md) and [compliance guide](COMPLIANCE.md) before adopting this version. The complete English license governs.

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.6` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.6 |
| LICENSE SHA-256 | `8788236DECB769D91837FE32B12892623FA819986BA53A6A4605B4D83B40D47E` |
| Previous tag | NCAA-2.5 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.6
git diff --exit-code NCAA-2.6 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
