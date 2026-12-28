# NCAA 2.10 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.10/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.10) | [Changes since 2.9](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.9...NCAA-2.10)

## Recovery after accidental use

For a good-faith mistake, stop affected operations immediately, disable the route, notify affected parties and remove all content and derivatives attributable to the incident. Keep lawful earlier work. Verify the cleanup and record the clean revision and recovery time. Eligible projects resume automatically without third-party approval under Sections 17.5-17.9.

This covers mistakes such as model misselection or unexpected routing. Deliberate use, concealment and continued use after discovery do not qualify. Independent review still applies to malicious injection. See the [incident checklist](COMPLIANCE.md) for a record template.

Earlier licenses and separate obligations do not automatically change. The complete English [license](LICENSE) governs. See the [compliance guide](COMPLIANCE.md).

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.10` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.10 |
| LICENSE SHA-256 | `F867945004EB85839366B32D7CB85596A4024948DC71129D32A846BBAE291836` |
| Previous tag | NCAA-2.9 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.10
git diff --exit-code NCAA-2.10 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
