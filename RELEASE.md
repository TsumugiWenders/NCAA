# NCAA 2.4 integrity record

The reference is the English LICENSE at the local annotated tag `NCAA-2.4` in the original OpenSource-Licenses repository. The text uses UTF-8 without a byte order mark and LF line endings.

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

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. This local release makes no claim of a public registry, remote publication or digital signature.
