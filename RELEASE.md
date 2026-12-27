# NCAA 2.2 integrity record

The reference is the English LICENSE at the local annotated tag `NCAA-2.2` in the original OpenSource-Licenses repository. The text uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.2 |
| LICENSE SHA-256 | `FF26EFFE5EEB1CD31D9960380DB8AA2B3708C98E32F0E6339FC8F4125DC67C10` |
| Previous tag | NCAA-2.1 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.2
git diff --exit-code NCAA-2.2 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. This local release makes no claim of a public registry, remote publication or digital signature.
