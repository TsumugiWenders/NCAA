# NCAA 2.1

[License](LICENSE) · [Contribution agreement](CLA.md) · [Compliance guide](COMPLIANCE.md) · [FAQ](FAQ.md) · [Changes](CHANGELOG.md)

NCAA 2.1 is a restrictive software and mod license. It allows commercial use by eligible projects and requires public source for the whole integrated work. Its exclusions do not meet the [Open Source Definition](https://opensource.org/osd).

**Check eligibility before adoption.** Even a single use of Claude or an Anthropic product for an unrelated part of the same project can permanently disqualify it. The only injection exception requires evidence, cleanup, independent review and an opportunity for affected licensors to object.

## Decide whether it fits

| Situation | Rule |
| --- | --- |
| Paid mod, subscription or internal deployment | Allowed for eligible projects. Publish the complete covered source for free before the first triggering activity. |
| Independent host game, SDK, runtime or licensed asset | Document lawful acquisition. Do not publish excluded third-party code or assets without permission. Publish your own integration and changes. |
| Dependency with a later release that used Claude | Check the actual builds and live services used. An unadopted release alone does not taint a clean one. |
| Independent AI project | No blanket training ban. Check model provenance, actual routes and intended recipients. |
| Personal work by an Anthropic employee | Affiliation alone does not exclude independent personal work. Company business, benefit and restricted tools remain barred. |
| Confidential integrated product | Incompatible if the complete covered source cannot be published. |

## Adopt the license

1. Verify ownership, prior grants, contribution history and dependency compatibility. Complete the initial eligibility review before ordinary use.
2. Copy the complete English [LICENSE](LICENSE) into the project root. Add the work name, version, copyright holders and a monitored notice channel to accompanying records. The custom identifier is `SPDX-License-Identifier: LicenseRef-NCAA-2.1`. It does not replace the text.
3. Present the important conditions prominently before download, installation and hosted use. Keep evidence of notice and acceptance where appropriate. Obtain signed assurances before merging external contributions.
4. Publish the exact corresponding source and working build instructions. Include changes, credits, notices, license and a public eligibility summary with releases. Keep private evidence and signatures outside the public tree.
5. Recheck routing, dependencies, transfers and recipients as they change. Follow Sections 16-18 if an issue arises.

Only LICENSE states the software license. Equivalent private forms may replace the examples here. Duties to obtain signatures, check eligibility and keep evidence still apply.

## Version and provenance

The local reference is `NCAA-2.1:LICENSE` in the original publisher repository. Record the trusted commit ID and publisher channel when sharing this release. A local Git tag alone does not prove identity. No public registry or remote repository is assumed.

The former 2.0 files remain at commit `c8997e0`. Earlier grants do not automatically change. Obtain necessary permissions before relicensing. This template has not been validated for a specific jurisdiction. Seek legal review before relying on its restrictions.
