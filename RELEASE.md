# NCAA 2.11 release notes

**Status** - Official stable edition

[License text](https://github.com/TsumugiWenders/NCAA/blob/NCAA-2.11/LICENSE) | [Tagged source](https://github.com/TsumugiWenders/NCAA/tree/NCAA-2.11) | [Changes since 2.10](https://github.com/TsumugiWenders/NCAA/compare/NCAA-2.10...NCAA-2.11)

## Recovery and record retention

- Good-faith mistakes and malicious injection suspend rights for eligible users pending recovery. Intentional prohibited use, concealment and deliberate evasion permanently disqualify the responsible party and affected project under 16.1.
- For a private noncommercial mistake confined to personal use under 17.10, stop immediately, disable the route, remove all incident content and derivatives, restore a clean copy and verify it yourself. Request deletion of any external copies. Keep a short private note of the date, mistake, cleanup and clean state. No routine notices or outside approval are required. If others were affected, follow the ordinary process.
- Independent individuals and non-corporate community teams publicly releasing their own work are exempt from the three-year and six-year retention periods under 14.7. Donations and sales of their own work are allowed. Companies and company-commissioned projects remain subject to both periods. Keep current compliance records and preserve evidence for disputes, investigations and legal holds.
- After malicious injection, each affected rights holder must review and approve the cleanup, or a representative authorized by all of them may approve once. A sole eligible owner may review their own work. Once Section 18 is satisfied, recovery takes effect with the last required approval. No outside auditor or waiting period is required.
- Section 20.3 identifies the official TsumugiWenders/NCAA repository.

Earlier licenses and separate obligations do not automatically change. The complete English [license](LICENSE) governs. See the [compliance guide](COMPLIANCE.md).

## Version and integrity

The official repository is [TsumugiWenders/NCAA](https://github.com/TsumugiWenders/NCAA). Tag `NCAA-2.11` identifies the stable edition. The license file uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.11 |
| LICENSE SHA-256 | `D91582E9980134B7A9077C9AF6A9B4AE4EC2EF2905AD77125BA81F85918ADEF8` |
| Previous tag | NCAA-2.10 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.11
git diff --exit-code NCAA-2.11 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. No digital signature is provided.
