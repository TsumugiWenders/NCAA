# NCAA 2.9 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.9/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.9) | [Changes since 2.8](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.8...NCAA-2.9)

## Personal and commercial use

Players and individual developers may use and modify software privately for their own noncommercial purposes without formal audits or recordkeeping. Compliant commercial use is permitted. The ban on Claude and other Restricted Products applies in both cases from first NCAA introduction.

## Who decides whether to share source code?

Section 11.1 clarifies that authors and rights holders decide within their authority whether to publish source code, share it selectively or keep it private. The choice does not change downstream licensing, attribution or restrictions on Claude and Anthropic.

Earlier licenses and separate obligations do not automatically change. The complete English [license](LICENSE) governs. See the [compliance guide](COMPLIANCE.md).

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.9` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.9 |
| LICENSE SHA-256 | `A69D4C4DB2F5CAB661102E261796B8769577DD8CAD639E64DFBCB2D292B772EB` |
| Previous tag | NCAA-2.8 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.9
git diff --exit-code NCAA-2.9 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
