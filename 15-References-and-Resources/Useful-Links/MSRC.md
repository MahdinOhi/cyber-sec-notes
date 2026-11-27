---
title: Microsoft Security Response Center (MSRC)
module: References and Resources
category: Useful Links
resource_type: vendor-advisory
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - msrc
  - microsoft
  - advisories
  - patch-tuesday
  - update-guide
url: https://www.microsoft.com/en-us/msrc
related_modules:
  - 06-Operating-System-Security/
  - 11-Identity-and-Access-Management/
  - 12-Security-Standards-and-Frameworks/
  - 15-References-and-Resources/
---

# Microsoft Security Response Center (MSRC)

> [!info]+ Key idea
>
> MSRC is Microsoft's official security response site. Its Update Guide is the authoritative place to map a Microsoft vulnerability identifier to products, severity, and published updates.

## 1. Purpose and Scope

The Microsoft Security Response Center, abbreviated MSRC, is the team and website Microsoft uses to investigate and disclose security issues in its products. The address `https://msrc.microsoft.com/` redirected to `https://www.microsoft.com/en-us/msrc/` during verification. The current address and the Update Guide both returned HTTP 200.

The site serves two audiences. Security researchers use it to report vulnerabilities to Microsoft. Administrators and learners use it to read advisories and find updates. This note focuses on the second audience because that is the safer and more common learning use.

The Update Guide is the most practical part. It is a searchable catalogue of Microsoft vulnerabilities with fields such as the Microsoft vulnerability identifier, the CVE identifier, affected products, severity, and the published update. A Microsoft identifier has the form `CVE-YYYY-NNNN` for CVE records and a separate `MS` style identifier for older bulletins. Modern records are tied to CVE identifiers, which are described in `[[CVE-Program]]`.

> [!note]+ Vendor source
>
> MSRC is a vendor operated primary source for Microsoft products. It is not neutral. It is still the best place to confirm which Microsoft build fixes a problem.

## 2. Record

| Field | Value |
|---|---|
| Name | Microsoft Security Response Center |
| Official URL | https://www.microsoft.com/en-us/msrc |
| Organization | Microsoft Corporation |
| Category | Organizations and Advisories |
| Purpose | Publish Microsoft security advisories and map vulnerabilities to updates |
| Main features | Update Guide, advisories, research blog, vulnerability reporting programme, security updates |
| Access requirements | Public web access. No account for reading the Update Guide. |
| Free or paid status | Advisory information is free. Product licences are separate and not priced here. |
| API availability | No general MSRC public API was verified for this note. |
| Practical use cases | Patch research, Windows lab hardening, identity product study, advisory comparison |
| Limitations | Covers Microsoft products only. Older bulletin identifiers can confuse new learners. Not a substitute for testing in a lab. |
| Related vault modules | `06-Operating-System-Security/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The Update Guide at `https://msrc.microsoft.com/update-guide` is the main entry. A separate tested path, `https://msrc.microsoft.com/update-guide/vulnerability`, also returned HTTP 200. The guide lets a reader search by CVE identifier, Microsoft identifier, product, or date. The detail view shows a description, the affected products and versions, the severity rating, and the update that resolves the issue.

The advisory stream is the second feature. MSRC publishes notices about security updates on a recurring monthly cycle and out of band updates when needed. The term patch Tuesday is common in community writing. For a precise note, quote the official advisory and date rather than relying on the nickname.

The research content is the third feature. MSRC publishes posts about Microsoft's own investigations. These are useful for `06-Operating-System-Security/` because they explain design decisions and mitigation behaviour.

The reporting programme is the fourth feature. Microsoft accepts vulnerability reports from researchers. A learner should understand that reporting is a coordination process similar to the one described in `[[CERT-CC]]` and `[[FIRST]]`. Never test a live Microsoft service without authorization.

```mermaid
flowchart TD
  A["CVE identifier from an alert"] --> B["MSRC Update Guide"]
  B --> C["Find affected Microsoft product"]
  C --> D["Find severity and update identifier"]
  D --> E["Check the lab build version"]
  E --> F["Record the source and date"]
```

The diagram shows a safe patch research path. The last step stays inside the lab. No production change is implied.

## 4. Why This Resource Is Useful

A vulnerability list is only useful when it can be matched to installed software. MSRC makes that match for Microsoft products. A learner with a Windows lab can take an identifier, confirm the affected build, and practise the reasoning needed for patch prioritisation.

The site also teaches vendor specifics. Severity language, product naming, and update numbering are vendor dependent. Reading MSRC alongside `[[NIST-NVD]]` shows how a vendor record and a national database describe the same issue from different angles.

The identity connection matters too. Many Microsoft advisories concern identity and directory services. That makes MSRC relevant to `11-Identity-and-Access-Management/` as well as operating system security.

## 5. Practical Use in Authorized Work

1. Take a Microsoft CVE identifier from a verified alert.
2. Open the Update Guide and search the identifier.
3. Record the affected products and the published date.
4. Note the severity and the update identifier.
5. Check which build is installed in your own isolated Windows lab.
6. Write a short note stating whether the lab build is in scope.
7. Compare the MSRC view with the NVD view in `[[NIST-NVD]]`.
8. Cite the Update Guide page with the verification date.

All steps are read only. Applying updates is safe on a lab machine you own. In a managed environment, follow the change control process and written authorization.

## 6. Access Requirements and Cost

The Update Guide and advisories are public. No login was required for the checked pages. Some Microsoft services require an account, but the advisory pages used in this workflow do not. Product licences and support contracts are separate commercial matters and are not described here.

Automated clients should keep request volume low and should use official feeds if a bulk need arises. This note does not claim a feed that was not verified.

## 7. API Availability

No general public MSRC API was verified during this check. The Update Guide is a web interface. A learner who needs structured data should first check the site for official download or feed options. Do not scrape the guide aggressively.

> [!warning]+ Confirm identifiers
>
> Older Microsoft bulletin identifiers and newer CVE identifiers coexist. Record both when a page shows both. Do not convert one into the other by guesswork.

## 8. Limitations and Cautions

MSRC covers Microsoft products only. A vulnerability in a third party application installed on Windows will not appear there. Use `[[NIST-NVD]]` and vendor sites for those products.

The Update Guide is a current catalogue. Old bulletin pages may be retired. A note should cite what was visible on the verification date.

Severity is vendor assessed. It may differ from a national database score. Record both and explain the difference rather than choosing one as correct.

## 9. Reliability and Source Type

Vendor primary source. Verification used direct fetches of the response center address, the Update Guide, and the vulnerability path. All returned HTTP 200, with one redirect to the canonical Microsoft domain.

## 10. Related Vault Modules and Notes

- `06-Operating-System-Security/` for Windows hardening.
- `11-Identity-and-Access-Management/` for identity product advisories.
- `12-Security-Standards-and-Frameworks/` for severity comparison.
- `[[CISA]]` for exploitation evidence.
- `[[NIST-NVD]]` for scores and CPE names.
- `[[CVE-Program]]` for identifier governance.

## 11. Verification Record

The URL `https://msrc.microsoft.com/` returned HTTP 200 on 2026-11-27 and redirected to `https://www.microsoft.com/en-us/msrc/`. The Update Guide and the vulnerability path returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner maintains a small Windows lab. An alert mentions a vulnerability in a component that the lab uses. The learner takes the CVE identifier and opens the MSRC Update Guide. The guide shows the affected products and the published update. The learner records the product name exactly as written.

The next step is to check the lab build. The learner reads the installed version from the lab machine and compares it with the affected versions in the guide. If the version is in scope, the learner writes a lab task to apply the update. The task stays in the lab. No production system is touched.

The learner then opens `[[NIST-NVD]]` for the same identifier. The NVD description may use different product names. The learner notes the difference and keeps both. The MSRC entry is authoritative for Microsoft's update. NVD is authoritative for the enriched record.

The final note cites three things: the MSRC advisory, the NVD record, and the local build check. The local check has no external citation because it is an observation in the lab. That distinction is important. A reader can see which facts are published and which were measured.

A second example covers older bulletins. A legacy document uses an `MS` style identifier. The learner records both that identifier and the CVE identifier shown on the page. They do not convert one into the other by guesswork.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| MSRC | Vendor advisory | Microsoft updates and builds | Microsoft products only |
| `[[NIST-NVD]]` | National database | Scores and CPE names | Less vendor specific |
| `[[CISA]]` | Government advisory | Exploitation evidence | Not update mapping |
| `[[GitHub-Security-Advisories]]` | Package advisories | Open source packages | Not operating systems |

The table shows why vendor pages matter. A national database may say a product is affected. Only the vendor page reliably maps that issue to a specific update.

## Common Mistakes and Misconceptions

1. Using the nickname for a monthly update cycle as a formal citation. Quote the advisory and date instead.
2. Assuming a CVE identifier maps to one product. A record can cover several products and versions.
3. Treating a vendor severity as identical to a national score. The two may differ in wording and value.
4. Applying an update to a system without authorization. Even in a lab, keep a snapshot first.

## Practice Exercises

1. Choose a Microsoft CVE identifier from a current alert. Record the affected products from the Update Guide.
2. Compare the MSRC severity with the NVD score. Write one sentence about the difference.
3. Explain why an update identifier is more useful than a severity label for an administrator.
4. Write a lab-only patch plan with a rollback step.

## Maintenance Checklist

- Confirm that the Update Guide and vulnerability path still respond.
- Record the canonical Microsoft domain after the redirect.
- Do not quote a price or licence term from an unchecked page.
- Keep vendor facts in MSRC notes and scoring facts in NVD notes.

## Glossary and Citation Practice

An advisory is a public notice about a security issue. MSRC advisories describe Microsoft products and the available updates. A learner should cite the advisory when quoting vendor remediation advice.

The Update Guide is the searchable catalogue that maps identifiers to products and updates. It is the correct source for the question "which update fixes this issue". A national database cannot answer that as precisely.

A build is a specific version of a product. Version strings must be copied exactly. A small difference in a build number can change whether an issue applies.

An out of band update is a release outside the regular monthly cycle. It usually indicates urgency. A learner should read the advisory rather than rely on a community nickname for the release cycle.

A CVE identifier is the common name for the issue. An older bulletin identifier may also appear. Record both when a page shows both. Do not convert one into the other.

Citation practice follows the claim. Use MSRC for Microsoft products and updates. Use `[[NIST-NVD]]` for scores and CPE names. Use `[[CISA]]` for exploitation evidence. A local version check is an observation, not a published fact, and needs no external citation.

## Self-Check Questions

1. Which part of a Microsoft advisory tells you the affected build? Explain where you would find it.
2. Why is the Update Guide more useful than a generic database for patch mapping?
3. What is the difference between a published CVE record and a local version check?
4. Why should you record both an older bulletin identifier and a CVE identifier when a page shows both?
5. What authorization is needed before applying an update to a managed system?
6. How would you cite MSRC, NVD, and CISA in three separate sentences about one issue?
7. Why might a vendor severity differ from a national database score?
8. What should you record in a lab note before and after a patch exercise?
## References

- [Microsoft Security Response Center](https://www.microsoft.com/en-us/msrc) — Microsoft Corporation. Accessed 2026-11-27.
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide) — Microsoft Corporation. Accessed 2026-11-27.
- [Update Guide vulnerability search](https://msrc.microsoft.com/update-guide/vulnerability) — Microsoft Corporation. Accessed 2026-11-27.
- [NVD home page](https://nvd.nist.gov/) — NIST, comparison source. Accessed 2026-11-27.
