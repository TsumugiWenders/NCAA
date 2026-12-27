# NCAA 2.3 integrity record

The reference is the English LICENSE at the local annotated tag `NCAA-2.3` in the original OpenSource-Licenses repository. The text uses UTF-8 without a byte order mark and LF line endings.

| Item | Value |
| --- | --- |
| Identifier | LicenseRef-NCAA-2.3 |
| LICENSE SHA-256 | `73D8E94EEEA77613BDEC4C17048E656F0E163FD5A3D3115CF45D49B00B2AED9D` |
| Previous tag | NCAA-2.2 |

From a trusted checkout, use PowerShell to inspect the tagged commit, compare the file and verify the digest.

```powershell
git rev-list -1 NCAA-2.3
git diff --exit-code NCAA-2.3 -- LICENSE
Get-FileHash -LiteralPath LICENSE -Algorithm SHA256
```

Check the full commit and digest against a trusted publisher channel before relying on a third-party copy. A digest in the same repository detects accidental changes but does not authenticate a publisher. This local release makes no claim of a public registry, remote publication or digital signature.
