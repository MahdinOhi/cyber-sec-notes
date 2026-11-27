---
title: NIST Computer Forensics Reference Data Sets (CFReDS)
module: References and Resources
category: Useful Links
resource_type: forensic-dataset
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - nist
  - cfreds
  - forensics
  - datasets
  - disk-images
url: https://cfreds.nist.gov/
related_modules:
  - 09-Digital-Forensics/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# NIST Computer Forensics Reference Data Sets (CFReDS)

> [!info]+ Key idea
>
> CFReDS is a NIST portal for computer forensics reference data. It provides test images and data sets so students can practise forensic methods on known material.

## 1. Purpose and Scope

The Computer Forensics Reference Data Sets portal, abbreviated CFReDS, is operated by the National Institute of Standards and Technology. The URL `https://cfreds.nist.gov/` returned HTTP 200 on 2026-11-27. The page title reported by the fetch was "CFReDS Portal".

The fetch returned only a short text body. That suggests the portal relies on scripts or embedded content that a simple text fetch did not expose. This note therefore confirms that the portal is reachable and titled correctly, but it does not claim details about current dataset names or download links. A human should open the portal in a browser before planning an exercise.

The purpose of a reference data set is reproducibility. A forensic student needs an image with known properties. That allows the student to compare tools and verify that a method produces the expected result. Without a reference set, a learner cannot tell whether a mistake came from the method or from the evidence.

> [!note]+ Verification limitation
>
> Only the portal landing page was verified. Individual dataset pages and download terms were not confirmed by the automated check and are not described here.

## 2. Record

| Field | Value |
|---|---|
| Name | NIST Computer Forensics Reference Data Sets |
| Official URL | https://cfreds.nist.gov/ |
| Organization | National Institute of Standards and Technology |
| Category | Labs Datasets and Learning |
| Purpose | Provide reference data for digital forensics education and tool testing |
| Main features | Forensic reference images and data sets, NIST hosted portal |
| Access requirements | Public portal. Specific download conditions must be read on the portal. |
| Free or paid status | NIST public resource. No price was observed. Individual dataset terms were not verified. |
| API availability | No public API was verified. |
| Practical use cases | Tool testing, forensic method practice, classroom exercises |
| Limitations | Portal content was not exposed to the automated check. Dataset availability changes over time. |
| Related vault modules | `09-Digital-Forensics/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The confirmed feature is the portal itself. It is a NIST hosted entry point for forensic reference data. In a learning workflow, the portal is where a student starts when a lab needs a known image.

Reference data sets support three activities. The first is tool validation. A student runs two tools against the same image and compares results. The second is method practice. A student follows a documented procedure and checks the outcome against known ground truth. The third is teaching. An instructor can give the same image to every learner.

CFReDS complements `[[Digital-Corpora]]`. Digital Corpora publishes a large catalogue with cloud storage and clear terms. CFReDS is a NIST portal. A learner can use both and cite each separately.

```mermaid
flowchart TD
  A["Choose a forensic learning goal"] --> B["Open the CFReDS portal"]
  B --> C["Select a reference data set"]
  C --> D["Record acquisition details"]
  D --> E["Run the lab method"]
  E --> F["Compare with known properties"]
```

The diagram shows the reference set workflow. The final comparison is what makes the exercise educational.

## 4. Why This Resource Is Useful

NIST is a trusted publisher. A resource from NIST carries clear provenance. That matters in forensics, where the chain of custody and the origin of evidence are central ideas.

The dataset approach teaches measurement. A learner can test whether a hashing tool produces the same value on two runs, or whether a carving tool finds all expected files. That is better than practising on an unknown image with no answer key.

The portal also supports `14-Practical-Labs-and-CTFs/` by supplying material for self contained exercises. A student can build a lab without collecting real data from real systems.

## 5. Practical Use in Authorized Work

1. Open the portal in a browser and confirm the available datasets.
2. Read the terms shown for any dataset before downloading.
3. Choose one small image suitable for a first exercise.
4. Record the source URL, the dataset name, and the download date.
5. Compute a hash of the downloaded file in your lab.
6. Perform a simple forensic task, such as listing files.
7. Compare the result with the expected properties if the portal provides them.
8. Write a note in `09-Digital-Forensics/` with sources.

Use a dedicated lab directory. Do not mount evidence images on a production host. Keep the original download read only after hashing.

## 6. Access Requirements and Cost

The portal is public and returned HTTP 200. Specific download conditions were not verified. A learner should read the portal text before using a dataset. This note does not assume a login model.

No price was observed. NIST materials are generally public, but this note states only what was checked.

## 7. API Availability

No public API was verified. The portal is a website. A script should not scrape it. Use the browser interface and record manual downloads.

> [!important]+ Ground truth
>
> A reference dataset is useful only when its expected properties are documented. If the portal does not state them for a dataset, treat the exercise as exploration rather than validation.

## 8. Limitations and Cautions

Automated verification saw only a minimal page body. That limits the strength of this note. It confirms the portal address, not the full catalogue.

Dataset availability can change. A file that existed when this note was written may be replaced. Cite the portal and the access date.

Forensic practice must stay within authorized boundaries. Reference images are intended for education. Do not use real personal data from any source.

## 9. Reliability and Source Type

Official government portal. Verification used a direct fetch of the exact URL. The response was HTTP 200 with title "CFReDS Portal" and a short text body.

## 10. Related Vault Modules and Notes

- `09-Digital-Forensics/` for analysis methods.
- `14-Practical-Labs-and-CTFs/` for exercise design.
- `[[Digital-Corpora]]` for a second dataset source.
- `[[DFRWS]]` for the research community behind forensic methods.

## 11. Verification Record

The exact URL `https://cfreds.nist.gov/` returned HTTP 200 on 2026-11-27. The title was "CFReDS Portal". Deeper content was not exposed to the text fetch. Status is `ACTIVE` with a stated verification limitation.

## Extended Study Notes

### Guided Session

Open the portal in a browser rather than relying only on a text fetch. The automated check returned a title and little body text. A human view may show navigation, dataset names, and download rules. Write down what you see and the date. That observation is the first part of a verification note.

Read any terms or usage statements shown on the portal before selecting a dataset. A government portal may separate open educational material from material with extra conditions. Record the difference. A learner should not assume that everything on a government site is automatically free to redistribute.

Choose a small reference image for a first exercise. A large disk image teaches patience rather than forensics. Record the dataset name, the file name, and the download time. Compute a hash before any analysis. Keep the original read only.

Write down the expected properties of the dataset. If the portal states ground truth, copy it into your notebook with the source. If it does not, state that your exercise is exploratory. That distinction is essential in a lab report.

Run one simple tool against a copy. List files, count entries, or verify a hash. Write the command and the output in your note. Add one sentence interpreting the result. A command without interpretation is not learning.

Compare your result with the expected properties where they exist. If they differ, list possible causes before blaming the tool. Different versions and different configurations explain many differences.

Finish with a source table. Cite the portal for the dataset description and the access date. Cite `[[Digital-Corpora]]` if you use it as a second source. Cite your lab log as a local observation.

### Terms and Meanings

A reference data set is a collection with documented properties used to test methods and tools. It is the forensic equivalent of a control sample.

Ground truth is the known correct answer for a dataset. It allows a learner to measure whether a method worked.

An evidence image is a file that represents a storage device. Working on a copy preserves the original.

A tool validation exercise checks whether a tool produces the expected result on known data. It is different from learning a new tool interface.

A chain of custody documents who handled evidence and when. Even in a lab, recording hashes and times builds the habit.

### Comparison Table

| Source | Type | Best use | Limitation |
|---|---|---|---|
| CFReDS | Government portal | Reference forensic data | Content not exposed to text fetch |
| `[[Digital-Corpora]]` | Public repository | Broad corpora and clear terms | Large files |
| `[[DFRWS]]` | Research community | Method and citation context | Not a dataset host |
| `[[NIST-NVD]]` | Government database | Vulnerability records | Not forensic images |

### Common Mistakes

1. Treating the minimal text fetch as proof the portal is empty. It may rely on scripts.
2. Assuming every dataset is open for redistribution. Read the stated conditions.
3. Analysing the original download. Use a copy.
4. Treating a mismatch as proof of a tool bug. Check the configuration first.
## Additional Exercises and FAQ

### Exercises

1. Write a verification record for the portal with the exact address, the result, and the limitation of the text fetch. Include the date.
2. Create a table with four columns for a chosen dataset: name, download date, hash, and intended exercise.
3. Explain why a reference image is more useful for tool validation than an unknown image found online.
4. List three questions you would ask before redistributing a dataset to a class.
5. Compare the portal with `[[Digital-Corpora]]`. State which source you would use first and why.

### Frequently Asked Questions

What did the fetch actually confirm? It confirmed a 200 response, the title "CFReDS Portal", and a short text body. It did not confirm dataset names or download links.

Why is the status ACTIVE rather than MAINTAINED? The portal responded, but the automated check could not see recent update information. ACTIVE is the honest label.

Can I cite a dataset from this note? No. The note does not name one. Open the portal and record the exact dataset page yourself.

Is this a substitute for Digital Corpora? No. It is a second entry point. Each source has its own terms and provenance.

Why hash the download? A hash records which bytes you analysed. It supports repeatability and detects accidental changes.

What should I do if the portal is empty in my browser? Record that observation. Do not assume the resource is gone. Check the canonical address and try again later.
## Final Review Notes

A learner should treat this note as a verified address rather than a full catalogue. The portal responded, but the automated check did not expose its contents. That is why the record section names only the portal itself. A reader who needs a specific dataset must open the site and record what is visible.

The verification limitation also explains the status choice. ACTIVE means the address responded. MAINTAINED would require evidence of recent updates. No such evidence was available from the text fetch. The honest status is ACTIVE with a stated caveat.

For a lab report, the recommended structure is short. State the portal address and the access date. State what the browser showed. State which dataset you chose and why. Record the hash of the download. Describe one method and one observation. That is enough for a reproducible exercise.

For a research report, add the provenance paragraph. A government portal carries institutional provenance. That does not remove the need to cite the specific dataset page. Provenance and citation are separate ideas.
## References

- [CFReDS portal](https://cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST home page](https://www.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
