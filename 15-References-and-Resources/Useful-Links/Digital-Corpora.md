---
title: Digital Corpora
module: References and Resources
category: Useful Links
resource_type: forensic-dataset
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - digital-corpora
  - forensics
  - disk-images
  - packet-captures
  - datasets
url: https://digitalcorpora.org/
related_modules:
  - 09-Digital-Forensics/
  - 10-Malware-Analysis/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# Digital Corpora

> [!info]+ Key idea
>
> Digital Corpora is a public library of forensic test images, phone dumps, packet captures, and document collections. It is sponsored by the AWS Open Data Sponsorship Program.

## 1. Purpose and Scope

Digital Corpora is a website that provides digital corpora for forensics education and research. The official site `https://digitalcorpora.org/` returned HTTP 200 on 2026-11-27 and its full text was read during verification. The page title reported sponsorship by the AWS Open Data Sponsorship Program.

The site states that disk images, memory dumps, and network packet captures are freely available and may be used without prior authorization or institutional review board approval. It also states that a research corpus of real data acquired from around the world is available under special arrangement. That distinction is important. Most material is open for education. One research collection has extra terms.

Data is stored in an Amazon S3 bucket named `s3://digitalcorpora/`. The site recommends the AWS Command Line Interface for bulk access and warns that the JavaScript bucket browser cannot be scraped for bulk downloads. That is a practical detail a learner needs before writing a download script.

> [!note]+ Terms
>
> The site publishes a Terms of Use page. Read it before using any corpus in teaching or research. The statement about free use applies to the openly published material, not to the special arrangement research corpus.

## 2. Record

| Field | Value |
|---|---|
| Name | Digital Corpora |
| Official URL | https://digitalcorpora.org/ |
| Organization | Digital Corpora, sponsored by the AWS Open Data Sponsorship Program |
| Category | Labs Datasets and Learning |
| Purpose | Provide realistic forensic corpora for education and research |
| Main features | Cell phone dumps, disk images, file corpora, packet captures, scenarios, SQL corpus, S3 storage |
| Access requirements | Public website and public S3 bucket. AWS CLI useful for bulk downloads. No account needed for open material. |
| Free or paid status | Open corpora are free. The site states they may be used without prior authorization. |
| API availability | No custom API. Access uses standard S3 tooling. |
| Practical use cases | Disk forensics, memory analysis, packet analysis, scenario exercises |
| Limitations | Scenario solutions are restricted. Some images are large. Research corpus has special terms. |
| Related vault modules | `09-Digital-Forensics/`, `10-Malware-Analysis/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The verified page listed several top level categories. Cell phone dumps included Android versions 7, 8, 9, 10, 13, and iOS 13. Disk images included format conversion material, `nps-2010-emails`, `nps-2014-usb-nondeterministic`, and the Real Data Corpus with a FAQ. File corpora included Govdocs1, SAFEDOCS, and UNSAFE-DOCS. Network packet dumps included several named scenarios. SQL material included a SQLite Forensic Corpus.

The scenarios are especially useful. Observed names included the 2008 Nitroba University Harassment Scenario, the 2009 M57-Jean scenario, the 2009 M57-Patents scenario, the 2011 NPS Language Drives scenario, the 2012 National Gallery DC Attack scenario, and scenario sets from 2018 and 2019. Each scenario gives a learner a realistic question to answer.

The site explains that most disk images are distributed in EnCase E01 format. It also provides Digital Forensics XML files describing files in volumes, and packets in PCAP format. That makes the collection compatible with common lab tools.

The S3 bucket listing shown on the page included directories such as `bin`, `drives`, `drives_bulk_extractor`, `drives_dfxml`, `files`, `hashes`, `mobile`, `packets`, `ram`, `scenarios`, and `sql`. The site gave an example AWS CLI command to list the corpus.

Teacher solutions are restricted. The site states they are generally available to faculty at accredited non profit educational institutions and to certain government or law enforcement staff. A personal learner should not expect access.

```mermaid
flowchart TD
  A["Choose a corpus category"] --> B["Read the Terms of Use"]
  B --> C["List files with AWS CLI"]
  C --> D["Download one small image"]
  D --> E["Hash and analyse in the lab"]
  E --> F["Write a methods note"]
```

The diagram shows a careful download workflow. Reading terms comes before transfer. Hashing comes before analysis.

## 4. Why This Resource Is Useful

Digital Corpora gives realistic practice material with clear provenance. A learner in `09-Digital-Forensics/` can move from theory to an actual image without handling real personal data. That is safer and more educational.

The breadth supports several modules at once. Disk images support file system analysis. RAM images support memory analysis. PCAP files support network forensics. Scenarios support report writing. That makes the site a hub for practical labs.

The citation guidance is useful. The site asks researchers to cite the paper by Garfinkel, Farrell, Roussev, and Dinolt titled "Bringing Science to Digital Forensics with Standardized Forensic Corpora" from DFRWS 2009. A learner can record that in a research note and connect it to `[[DFRWS]]`.

## 5. Practical Use in Authorized Work

1. Open the site and read the Terms of Use.
2. Choose one small corpus, such as a single packet capture.
3. Use the documented AWS CLI approach if a directory listing is needed.
4. Download only the files required for the exercise.
5. Compute a SHA-256 hash before analysis.
6. Analyse the artifact inside your lab.
7. Record the dataset name, source URL, and download date.
8. Link the note to `09-Digital-Forensics/` or `14-Practical-Labs-and-CTFs/`.

Do not attempt to download the entire bucket. It is large and unnecessary for a first exercise. Do not request teacher solutions unless you meet the stated criteria.

## 6. Access Requirements and Cost

A browser is enough for browsing. Bulk access uses the AWS Command Line Interface against the public bucket. The site states that bulk downloads through the JavaScript browser are not possible and recommends the CLI.

No payment was shown for the open corpora. The sponsorship by AWS covers storage and transfer. The research corpus has a separate arrangement. This note does not claim a price for that arrangement.

## 7. API Availability

There is no custom application programming interface. Access uses the standard S3 interface through the AWS CLI or compatible tools. A script should read the S3 information page on the site before implementation.

> [!warning]+ Bulk download etiquette
>
> Download only what the exercise needs. Large transfers cost bandwidth for the sponsor. Do not write a crawler against the JavaScript bucket browser.

## 8. Limitations and Cautions

Scenario solutions are restricted. A self learner may not be able to check answers. That is acceptable. The value is in the method and the reasoning.

Some material is old. The site showed recent news items from 2023 and earlier. That does not reduce the educational value of the images, but a learner should not treat the operating systems as current.

The research corpus has extra terms. Do not assume that every file on the site is covered by the same open statement.

## 9. Reliability and Source Type

Primary source dataset repository with explicit terms and citation guidance. Verification used a direct fetch of the official site. The full page text was read.

## 10. Related Vault Modules and Notes

- `09-Digital-Forensics/` for analysis methods.
- `10-Malware-Analysis/` for memory and sample context.
- `14-Practical-Labs-and-CTFs/` for exercise design.
- `[[NIST-CFReDS]]` for a NIST reference source.
- `[[DFRWS]]` for the research community and citation.

## 11. Verification Record

The exact URL `https://digitalcorpora.org/` returned HTTP 200 on 2026-11-27. The page title and full content were read, including corpus categories, S3 guidance, terms statement, and citation request. Status is `MAINTAINED`.

## Extended Study Notes

### Guided Session

Choose a small corpus for the first exercise. A single packet capture is better than a large disk image. The site lists packet dumps and named scenarios. Read the category description before selecting a file.

Read the Terms of Use page before any download. The site states that openly published images, dumps, and captures may be used without prior authorization. That statement does not cover the special arrangement research corpus. A careful learner records the distinction.

List the bucket contents with the documented AWS CLI command if you need a directory view. Do not build a scraper against the JavaScript browser. The site explicitly says bulk downloads through that browser are not possible.

Download only the files needed for the exercise. Record the source path, the file name, and the download date. Compute a SHA-256 hash immediately. Keep the original file read only.

Perform one simple task, such as listing files in an image or counting packets in a capture. Write the command and the result. Add a sentence interpreting the result. That sentence is the learning step.

If using a named scenario, read the scenario description before the data. The description gives the question the corpus was designed to answer. Without it, the exercise has no direction.

Check whether the site provides ground truth for your scenario. Teacher solutions are restricted. If you do not qualify, treat the exercise as exploration and record that limitation.

Write the final note with three sections: source, method, and observation. Cite the dataset page and the download date. Add the recommended DFRWS 2009 citation if you are writing a research style note.

### Terms and Meanings

A corpus is a collection of digital artifacts prepared for study. A reference corpus has documented properties so results can be checked.

E01 is a disk image format commonly used in forensics. The site states that most of its disk images use it.

DFXML is a Digital Forensics XML description of files in a volume. The site provides such files for many images.

A packet capture is a record of network traffic, often stored in PCAP format. It supports network forensics exercises.

A scenario is a corpus with an accompanying question. It turns raw data into an exercise.

An S3 bucket is cloud storage. The corpus is stored in a public bucket named digitalcorpora.

### Review Questions

1. Why should terms be read before the first download?
2. Why does the site recommend the AWS CLI over the JavaScript browser?
3. What does hashing the original file prove?
4. Why should you read a scenario description first?
5. What should you do if teacher solutions are not available to you?
6. Which paper does the site ask researchers to cite?
## Worked Scenario and Comparison

### Scenario: A Packet Exercise

A learner chooses a packet capture scenario from the site. They read the scenario description and write the question in their notebook. They download only the capture file, record the S3 path, and compute a hash. They open the capture in a tool documented in `09-Digital-Forensics/` and answer the scenario question with one screen of evidence.

They compare the answer with the published scenario description. If ground truth is not available, they write that the exercise was exploratory. They record the tool version and the filter used. That allows a later reader to repeat the work.

A second exercise uses a disk image in E01 format. The learner hashes the image before mounting it in a read only lab configuration. They list files and compare with the supplied DFXML description. Any file present in the description but missing in the tool output becomes a question, not a conclusion.

The final note has four parts: source, hash, method, and observation. It cites the corpus page and the download date. It includes the recommended DFRWS 2009 citation if the note is used in a research context.

### Comparison Table

| Source | Type | Best use | Limitation |
|---|---|---|---|
| Digital Corpora | Dataset repository | Broad forensic corpora | Large files |
| `[[NIST-CFReDS]]` | Government portal | Reference material | Limited text verification |
| `[[DFRWS]]` | Research community | Method and citation context | Not a dataset host |
| `[[Exploit-Database]]` | Proof of concept archive | Exploit demonstration | Not forensic data |

### Common Mistakes

1. Downloading the whole bucket. Choose one small file.
2. Mounting an image read write. Preserve the original.
3. Assuming teacher solutions are available. They are restricted.
4. Ignoring the terms page. Open corpora and the research corpus differ.
## References

- [Digital Corpora home page](https://digitalcorpora.org/) — Digital Corpora. Accessed 2026-11-27.
- [DFRWS home page](https://dfrws.org/) — Digital Forensics Research Workshop, citation context. Accessed 2026-11-27.
- [CFReDS portal](https://cfreds.nist.gov/) — NIST, related dataset source. Accessed 2026-11-27.
