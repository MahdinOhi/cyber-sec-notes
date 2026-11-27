---
title: Review of Schneier on Security
module: References and Resources
category: Websites
resource_type: review
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - review
  - websites
  - essays
  - cryptography
  - security-policy
url: https://www.schneier.com/blog/
related_modules:
  - 04-Cryptography
  - 11-Identity-and-Access-Management
  - 12-Security-Standards-and-Frameworks
  - 13-Security-Research-and-Case-Studies
---

# Review of Schneier on Security

This review evaluates Schneier on Security as a learning source. It extends the directory entry in [[Schneier-on-Security]] with a deeper look at content areas, starting pages, the most useful technical posts, practical value, source reliability, limits, and the study tasks it fits best.

> [!info]+ Key idea
>
> This site teaches security judgment. It explains why systems fail because of incentives, economics, and policy. It does not teach tool commands or protocol fields.

## Record at a glance

| Field | Value |
|---|---|
| Name | Schneier on Security |
| Official URL | https://www.schneier.com/blog/ |
| Owner or publisher | Bruce Schneier; personal site |
| Main topics | Cryptography, privacy, resilience, security economics, policy, artificial intelligence risk |
| Content type | Essays, commentary, link posts, newsletter, books, talks, academic material |
| Technical depth | Mixed; mostly conceptual, sometimes detailed |
| Publication frequency | Several posts per week; November 2026 posts observed |
| Target audience | Practitioners, policymakers, students, general readers |
| Access | Free |
| Reliability assessment | High as expert analysis and opinion; not primary evidence for standards |
| Related vault modules | `04-Cryptography/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 by direct fetch |

## 1. Overview

Schneier on Security is the personal site of Bruce Schneier. The About text says he has written the blog since 2004 and a monthly newsletter since 1998. It describes him as a public-interest technologist and lists affiliations with Harvard's Kennedy School, the Munk School at the University of Toronto, the Electronic Frontier Foundation, and Inrupt. It also says the site expresses the opinions of none of those organizations.

That sentence defines how to use the site. The affiliations add context. They do not turn the blog into an official publication. Every argument on the site is the author's.

The site's central project is to connect technical failure to human systems. A cloud outage is not just a bug. It is a symptom of incentive structures that reward short-term profit over resilience. A chatbot harm case is not just a model error. It is a question about what counts as speech and who answers for output. That framing is rare in technical documentation and valuable for a learner.

The tone is calm and direct. Posts are dated and tagged. Many explain where an essay first appeared.

## 2. Main content areas

The navigation bar separates the site into eight areas.

Blog is the active stream. Posts are short to medium length. A typical post gives a claim, a few paragraphs of reasoning, and links. Many posts begin with a note that the essay originally appeared in a newspaper or journal.

Newsletter is the older channel, running since 1998. It is separate from the blog.

Books points to the author's published work.

Essays collects longer arguments. Featured essays observed during verification included "The Value of Encryption," "The Eternal Value of Privacy," "AI and Trust," "Four Ways AI Is Being Used to Strengthen Democracies Worldwide," "The CrowdStrike Outage and Market-Driven Brittleness," and "LLMs' Data-Control Path Insecurity."

News, Talks, and Academic point to external appearances and formal work.

About Me gives the author's position and affiliations.

The Blog also has a strong tagging system. Observed tags included cybersecurity, economics of security, resilience, AI, human rights, laws, LLM (large language model), academic papers, protocols, security analysis, Signal, phishing, history of cryptography, and squid. The tag pages are the best way into the archive.

## 3. Recommended starting pages

1. About Me. Read it first to understand whose voice you are hearing.
2. The Value of Encryption and The Eternal Value of Privacy. These essays are short and state the site's core values clearly.
3. The CrowdStrike Outage and Market-Driven Brittleness. This is the cleanest example of the economic argument.
4. Formal Verification of the Signal Protocol Using AI (November 17, 2026). This is the most technical observed post.
5. Usable Security at Luxury Hotels (November 16, 2026). This is the best short case study.
6. Humans Have Rights. Machines Do Not. (November 23, 2026). This shows the site's policy reasoning at full length.
7. The Friday squid blog. Use it as a discussion thread, not as evidence.

Read essays before news posts. The essays define the framework that later posts assume.

> [!note+] Two-track plan
>
> Track A is the argument track: essays on encryption, privacy, resilience, and policy. Track B is the technical pointer track: posts that link papers and protocols. Read both, but keep the notes in different folders.

## 4. Best technical resources on the site

The site is not a manual, but several posts have real technical value.

The Signal formal verification post is the strongest. It discussed researchers who used an AI framework called AlphaProof Code to translate Signal's security goals into formal specifications and produce machine-checked proofs in the Lean language. The post reported that no new vulnerabilities were found in the reviewed parts of the protocol. It also reported that when the method was applied to older versions with known flaws, it correctly detected that those versions could not be verified. The post linked a technical paper. Use it as an entry point to formal methods in `13-Security-Research-and-Case-Studies/`, not as the paper itself.

Opening a 400-Year-Old Cryptex (November 20, 2026) covered the use of computed tomography scanning to recover a lock combination. It is history of cryptography, not applied security, but it makes a good teaching story about physical security and key search.

Usable Security at Luxury Hotels is the best applied post. Attackers used a fake booking to reach a reservations inbox, copied legitimate refund requests, and got fraudulent ones approved. The post drew three lessons. Simple advice such as not clicking links fails when replying to strangers is the job. Splitting security among owner, operator, and brand leaves nobody accountable. Blaming staff is the easy answer. That fits directly into `11-Identity-and-Access-Management/` and awareness training.

Tracking Incidents of Hacking Using AI Tools (November 25, 2026) pointed to a third party tracking AI-enhanced hacking and the offensive tools in use. Treat it as a pointer to a dataset or project, not as the analysis itself.

Recent Outages Have Economic Causes (November 27, 2026) and We Get the Infrastructure We Pay For (November 24, 2026) are two versions of the same argument. The first is an expanded Guardian essay. The second was part of a Free Press round table. Comparing them is a useful exercise in how an author adapts a piece for different audiences.

## 5. Practical value

The site gives a learner four things that technical sources rarely give.

First, a vocabulary for institutional failure. Terms such as single point of failure, cascading failure, socialized risk, and resilience have precise meaning here. That vocabulary improves incident reports.

Second, a way to ask better questions. When you read about a breach, this site trains you to ask who had the incentive to prevent it and who paid the cost when it failed. That is a management-level question.

Third, a bridge to primary research. Many posts link papers. Following those links moves you from opinion to evidence. That transition is important in a reference library.

Fourth, historical continuity. A blog running since 2004 lets you see how arguments about encryption, privacy, and surveillance evolved. That is a research asset.

The site does not give you commands, code, or configuration. It does not replace official documentation or peer-reviewed papers. Pair it with [[USENIX-Website]] for the reviewed version of a technical claim.

## 6. Source reliability

Classify this site as expert analysis and personal opinion. That is not a criticism. It is a usage instruction.

The author is identifiable. The site says so directly. Posts are dated and tagged. When a piece was first published elsewhere, the post usually says where. Claims about research link to papers. Claims about news often link to alternate coverage. Those habits make the source traceable.

Reliability is highest for the author's own arguments. You can evaluate the reasoning directly. It is medium for summaries of other people's research, because compression loses detail. It is lowest for single-line "Interesting:" link posts, which are recommendations rather than analysis.

The republication pattern needs care. A post that says it originally appeared in The Guardian is not a separate confirmation of the same idea. It is the same argument in a second place. Do not count it twice in a literature review.

Affiliations are context, not evidence. A claim is not true because the author is a fellow at a university. It stands or falls on its reasoning and sources.

> [!note]+ Citation practice
>
> Cite the author, the post title, the date, and the URL. If the post is a republished essay, note the original venue. Do not cite the university or the nonprofit as the publisher.

## 7. Limitations

- Opinion dominates. Label it as analysis in your notes.
- No systematic coverage of current vulnerabilities or advisories.
- Technical posts are pointers to research, not full treatments.
- Political and economic claims are contested. Present them as arguments.
- Some posts are very short and rely on the reader following a link.
- The squid tradition and comment threads are informal. They are community space, not reviewed content.
- The site's long history means early posts may use examples that are now dated.

## 8. Recommended use cases

| Study task | How the site helps |
|---|---|
| Write a policy or ethics section | Essays provide structured arguments with examples. |
| Explain resilience in an incident report | Posts give vocabulary and causal framing. |
| Find research on a protocol | Technical pointer posts link papers and proof work. |
| Teach usable security | The hotel case shows why simple advice fails. |
| Compare media versions of an argument | Republished essays let you study adaptation. |
| Build a reading list | Tags, essays, and academic links supply a curriculum. |

The site is a poor fit for a lab exercise, a tool command reference, a CVE lookup, or a formal specification. Use `15-References-and-Resources/Cheat-Sheets/` and official documentation for those.

## Comparison with alternative sources

| Source | Strength | Weakness | Use with this site |
|---|---|---|---|
| [[Krebs-on-Security]] | Reported facts and documents | Little policy framing | Supply the event detail |
| [[USENIX-Website]] | Peer-reviewed methods | Hard to read for beginners | Supply the reviewed evidence |
| [[NIST-Blog]] | Official agency view | Narrow technical scope | Supply formal context |
| [[NIST-Blog]] and [[CISA-Blog]] | Government guidance | US perspective | Test the author's policy claims |

The blog answers why. The other sources answer what and how. A complete note needs both.

## Guided reading plan

1. Week one: read About Me, The Value of Encryption, and The Eternal Value of Privacy. Write one paragraph on the site's values.
2. Week two: read the two outage essays. Write a five-step argument outline for each.
3. Week three: read the Signal verification post and follow its paper link. Write a note separating the blog claim from the paper result.
4. Week four: read the hotel usability case and the AI liability essay. Put them in `11-Identity-and-Access-Management/` and `12-Security-Standards-and-Frameworks/`.
5. Week five: choose one tag and read six posts under it. Write a short synthesis in your own words.

## Worked example: separating claim from evidence

Take "Formal Verification of the Signal Protocol Using AI." Build a note with four sections. Under Claim, write what the post says the researchers achieved. Under Method, write the steps: translating goals into formal specifications, generating proofs in Lean, and reviewing a small share of the code. Under Limit, write that the analysis covered specific portions of the protocol. Under Pointer, record that the post links a technical paper.

Then open the paper and write one more paragraph on what the paper says that the post did not. Store the result in `13-Security-Research-and-Case-Studies/`. That paragraph is the difference between a reader and a researcher.

## Evaluation against the vault quality framework

| Criterion | Assessment |
|---|---|
| Authority | Strong author standing; personal site explicitly not institutional. |
| Accuracy | Reliable as argument. Compression of research reduces precision. |
| Relevance | High for policy, resilience, privacy, and usable security. |
| Technical depth | Uneven. Essays are conceptual; some posts point to deep technical work. |
| Currency | Strong. Posts are dated and frequent. |
| Transparency | Strong. Affiliations, republication venues, and links are stated. |
| Reproducibility | Medium. Follow linked papers for evidence. |

The site scores lower on reproducibility than a proceedings portal. That is expected for an opinion source.

## Common misconceptions

- That the university or nonprofit listed on the site published the post. It did not.
- That a republished essay is a second independent source. It is not.
- That an expert opinion is a formal standard. It is not.
- That a short "Interesting:" post contains a full analysis. It is a pointer.
- That the squid posts are security findings. They are community discussion.

## Frequently asked questions

Is the site authored by one person? Yes. The About text identifies Bruce Schneier and states that the site expresses the opinions of none of his affiliated organizations. Cite the author.

Are the essays peer reviewed? No. They are expert arguments. A newspaper or journal that published an essay first has its own editorial process, but that is not academic peer review.

Can I use an essay as evidence in a technical note? Use it to frame a question or to explain why a design matters. Use a standard, a specification, or a paper for the technical claim itself.

Why do two posts say almost the same thing? The author republishes essays. One post may note that an essay first appeared in a newspaper and later in a magazine. They are one argument, not two independent sources.

Is the squid blog useful? It is a discussion thread. It can surface news pointers in comments. It is not a reviewed source.

Where should a summary go? Put argument summaries in `12-Security-Standards-and-Frameworks/` or `13-Security-Research-and-Case-Studies/`. Put technical pointers into the folder of the paper they reference.

## Verification and validation

The blog address was fetched on 2026-11-27 and returned posts dated November 2026. Essay titles, tag names, author affiliations, and post dates come from the fetched page. No essay text was reproduced. No external affiliations were independently verified beyond the site's own About statement.

## References

- [Schneier on Security](https://www.schneier.com/blog/) — Bruce Schneier. Accessed 2026-11-27.
- [Schneier on Security, About and featured essays](https://www.schneier.com/blog/) — Bruce Schneier. Accessed 2026-11-27.
