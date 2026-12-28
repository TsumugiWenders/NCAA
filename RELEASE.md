# NCAA 2.8 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.8/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.8) | [Changes since 2.7](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.7...NCAA-2.8)

## Source disclosure and acquired tools

- Source disclosure is optional for internal use, external distribution and hosted services. Binary-only releases are permitted. Section 11 retains downstream licensing without source hosting, link repair or mirror duties. Attribution, use restrictions and compliance records still apply.
- Stop using newly restricted tools at the effective transfer of control, including older local versions. Lawful outputs completed before transfer remain usable and distributable. Their presence alone requires no removal of Git history, tags, mirrors or archives.

Earlier licenses and separate obligations do not automatically change. The complete English [license](LICENSE) governs. See the [compliance guide](COMPLIANCE.md).

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.8` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.8 |
| LICENSE SHA-256 | `66DFDEED4F1AE44E14E5DB9AB7DDF4922AFED643C7678DB168045E5E11569CE1` |
| Previous tag | NCAA-2.7 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.8
git diff --exit-code NCAA-2.8 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
