# NCAA 2.5 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.5/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.5) | [Changes since 2.4](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.4...NCAA-2.5)

## Independent developer relief

Sections 11.9 and 11.10 remove the seven-day repair deadline, mandatory fallback mirror, downtime extensions and three-year post-activity source hosting term for independent individual developers and non-corporate community teams. Donations or sales of their own work do not remove the exemption.

Publish complete matching source and maintain access during active use, distribution or service. If a previously working link breaks, pause new distribution and take reasonable steps to restore access or retire that version. Companies and work commissioned by companies keep the original deadlines. Section 14.2 evidence retention is unchanged.

## Adoption

Existing grants do not automatically change. Review the [rights undertaking](CLA.md) and [compliance guide](COMPLIANCE.md) before adopting this version. The complete English license governs.

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.5` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.5 |
| LICENSE SHA-256 | `E74684E798E51D30B745EAC44BBF8B6ACA68C045C67FF609BCA848F85CAE81CF` |
| Previous tag | NCAA-2.4 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.5
git diff --exit-code NCAA-2.5 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
