# NCAA 2.4 release notes

**Status** — Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.4/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.4) | [Changes since 2.3](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.3...NCAA-2.4)

NCAA 2.4 allows players to make private, noncommercial changes to games and mods without publishing their edits. The project-wide restrictions on Claude and Anthropic remain in effect.

## What changed

- **Private play.** Local patches, translations, texture edits and builds may stay private. Before sharing modified files, even with a friend, meet the ordinary licensing and source publication requirements.
- **Gameplay media.** Ordinary screenshots, recordings, saves and logs are not automatically treated as Final Outputs. Protected code and assets remain subject to their own restrictions.
- **Distribution platforms.** Limited permission covers necessary hosting, delivery and compatibility operations. Check the [platform requirements](PLATFORMS.md) before uploading. No platform is automatically approved.
- **Commercial delivery.** Controlled delivery of Final Outputs requires written restrictions on onward supply to Anthropic, including for end customers and hosted services.

## Adoption

Existing grants do not automatically change. Review the [rights undertaking](CLA.md) and [compliance guide](COMPLIANCE.md) before adopting this version. The complete English license governs.

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.4` identifies commit [`f879af9`](https://github.com/TsumugiWenders/NCAA/commit/f879af97e0a6494c5d1bb2e89f092e95ebdc6978). The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.4 |
| LICENSE SHA-256 | `1264CBEA0D44E97B58C978199C2B8FD9C11CCBFDA9F301CB4699F3B1C3CFBDED` |
| Previous tag | NCAA-2.3 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.4
git diff --exit-code NCAA-2.4 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
