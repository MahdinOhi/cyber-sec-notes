---
title: Schneier on Security
module: References and Resources
category: Websites
resource_type: website
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - websites
  - essays
  - cryptography
  - security-policy
  - opinion
url: https://www.schneier.com/blog/
related_modules:
  - 04-Cryptography
  - 11-Identity-and-Access-Management
  - 12-Security-Standards-and-Frameworks
  - 13-Security-Research-and-Case-Studies
---

# Schneier on Security

Schneier on Security is the personal website and blog of Bruce Schneier, a long-standing security author and public-interest technologist. The site publishes essays, short news commentary, links to research, and a weekly Friday tradition known as the squid blog. It is best read as expert interpretation rather than as a news wire or a documentation set. See also [[Review-Schneier-on-Security]].

> [!info]+ Key idea
>
> Use this site to understand why security fails at the level of economics, incentives, and policy. Do not use it as your only source for a technical specification or a breaking news fact.

## Record at a glance

| Field | Value |
|---|---|
| Name | Schneier on Security |
| Official URL | https://www.schneier.com/blog/ |
| Owner or publisher | Bruce Schneier; personal site |
| Main topics | Cryptography, privacy, security economics, resilience, policy, artificial intelligence risk, protocols |
| Content type | Essays, commentary, link posts, newsletter, books, talks, academic material |
| Technical depth | Mixed; conceptual essays dominate, with some detailed technical analysis |
| Publication frequency | Blog posts several times per week; monthly newsletter; observed posts dated November 2026 |
| Target audience | Security practitioners, policymakers, students, and general readers interested in technology and society |
| Access | Free |
| Reliability assessment | High as expert analysis and opinion; not a primary source for standards or product behavior |
| Related vault modules | `04-Cryptography/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 by direct fetch |

## Who owns the site and what gives it standing

The site states that Bruce Schneier is a public-interest technologist working at the intersection of security, technology, and people. The same page says he has written the blog since 2004 and a newsletter since 1998. It lists him as a fellow and lecturer at Harvard's Kennedy School and the Munk School at the University of Toronto, a board member of the Electronic Frontier Foundation (EFF, a digital rights nonprofit), and Chief of Security Architecture at Inrupt. The site explicitly says it expresses the opinions of none of those organizations.

That last sentence matters. The affiliations give context. They do not make the site an official publication of those institutions. When you cite the site, cite the author, not the university or the nonprofit.

## Main content areas

The navigation bar divides the site into Blog, Newsletter, Books, Essays, News, Talks, Academic, and About Me. Each area serves a different purpose.

The Blog is the active stream. Posts are short to medium length. Many begin with a note about where an essay first appeared. During verification, a post titled "Recent Outages Have Economic Causes" said it originally appeared in The Guardian and was an expanded version of another post. "Humans Have Rights. Machines Do Not." said it originally appeared in Tech Policy Press. "We Get the Infrastructure We Pay For" was part of a round table in The Free Press. These are republished essays. The site is often the place where the author's work is collected, not where it first appeared.

The Essays section collects longer pieces. Featured essays observed on the page include "The Value of Encryption," "The Eternal Value of Privacy," "AI and Trust," and "The CrowdStrike Outage and Market-Driven Brittleness." These are the best entry points for a new reader. They state a clear argument and support it with examples.

The Academic area points to formal work. The Talks area points to presentations. The Books area points to the author's published books. The Newsletter is a separate, older publishing channel.

## Main topics covered

The topic range is wide. Recurring themes during verification included the economics of security, infrastructure fragility, artificial intelligence (AI, software that performs tasks associated with human intelligence) liability, encryption, privacy, and usable security.

Observed posts show the pattern. "Recent Outages Have Economic Causes" (November 27, 2026) argued that recent outages at Microsoft, the FAA (United States Federal Aviation Administration), banks, an airline, and Apple were unrelated and that reliability costs are squeezed out by short-term profit incentives. "Tracking Incidents of Hacking Using AI Tools" (November 25, 2026) pointed to a third party tracking AI-enhanced hacking. "Humans Have Rights. Machines Do Not." (November 23, 2026) examined how AI companies claim speech protection for model output while denying responsibility for harm.

More technical posts also appear. "Formal Verification of the Signal Protocol Using AI" (November 17, 2026) discussed researchers who used an AI framework to produce machine-checked proofs of the Signal protocol's security goals. The post noted that no new vulnerabilities were found in the reviewed portions, and that known flaws in older versions were detected. "Opening a 400-Year-Old Cryptex" (November 20, 2026) covered the use of computed tomography scanning to recover a historical lock combination. "France Is Blaming Iran for the Fridge Cyberattack" (November 18, 2026) discussed a low-confidence intelligence assessment.

"Usable Security at Luxury Hotels" (November 16, 2026) is a good teaching example. It described attackers who used a fake booking request to reach a reservations inbox, copied genuine refund requests, and got fraudulent ones approved. The post used the case to explain why telling users not to click links fails when answering strangers is the job.

The Friday squid blog is a regular tradition. It posts an image or story about squid and invites readers to discuss security news in the comments. It looks odd in a security library. It works as a low-pressure discussion thread.

## How the site is organized

The homepage shows recent entries in reverse chronological order with dates, tags, and comment counts. Tags are numerous and specific. Examples observed include cybersecurity, economics of security, resilience, AI, human rights, laws, LLM (large language model), academic papers, protocols, security analysis, Signal, phishing, and history of cryptography. The tag list is a useful index. Click a tag to find every post on that theme.

Search is available for the blog, essays, or the whole site, powered by DuckDuckGo. An archive by month and a separate blog tag index support older material. RSS is available through the navigation.

> [!note]+ Reading order
>
> Start with About Me to understand the author's position. Read two or three featured essays next. Then use the tag index to find posts on a topic you are studying.

## How to use it in cybersecurity study

Use the site for the "why" layer of security. When you study a control, ask what incentive produced it and what incentive erodes it. This site supplies that framing better than most technical blogs.

Four practical uses stand out.

1. Pair essays with technical notes. Read "The Value of Encryption" alongside your cryptography notes in `04-Cryptography/`. Keep the argument separate from the algorithm details.
2. Use protocol posts as pointers. The Signal formal verification post names a technical paper and a proof framework. Follow those links into `13-Security-Research-and-Case-Studies/` rather than treating the blog post as the research.
3. Study usable security cases. The hotel fraud case shows how workflow and culture defeat simple advice. Use it when you write about phishing defenses.
4. Track policy arguments. Posts on AI liability and infrastructure regulation give you language for the policy sections of `12-Security-Standards-and-Frameworks/`.

## Reliability assessment

This is expert analysis and personal opinion. The site says so directly. That does not make it unreliable. It tells you how to use it.

The strong points are continuity and transparency. The author has written about security for decades. Posts are dated, tagged, and attributed. When a piece was first published elsewhere, the post usually says where. Claims about research link to papers. Claims about news often link to alternate sources.

The weak points are scope and selection. You get one perspective. Topics are chosen by the author. A post may compress a complex study into a few paragraphs. A blog post is not a peer-reviewed paper, even when it summarizes one. A short news item with an "Interesting:" label is a pointer, not a verified analysis.

Distinguish three kinds of content. An original argument is the author's claim and should be evaluated on its reasoning. A republished essay is the same argument published first in a newspaper or journal. A link post is a recommendation to read something else. Only the linked original source can support a detailed technical claim.

## Strengths

- Clear, plain writing that a beginner can follow.
- Long historical record of security thinking.
- Strong focus on incentives, economics, and policy, which most technical sites ignore.
- Excellent reading list through tags, essays, and linked papers.
- Free access with no paywall.

## Limitations and cautions

- Heavy opinion content. Label it as analysis in your notes.
- Not a news service. Breaking developments may appear late or not at all.
- Not a documentation source. Do not use it for exact configuration or protocol fields.
- Some posts are deliberately short and teasing. Follow the link before drawing a conclusion.
- The squid posts and comment threads are informal. Do not treat comments as reviewed material.
- Political and economic arguments are contested. Present them as arguments, not settled facts.

## Related vault modules

Paths below point to other modules and are written as text.

- `04-Cryptography/` for encryption and protocol arguments.
- `11-Identity-and-Access-Management/` for identity, authentication, and agent identity topics.
- `12-Security-Standards-and-Frameworks/` for policy and regulatory context.
- `13-Security-Research-and-Case-Studies/` for the papers and incidents the blog points to.

Related notes in this domain include [[Review-Schneier-on-Security]] and [[00-Website-Index]].

## Prerequisites and vocabulary

A few terms help a reader follow the arguments. Resilience is the ability of a system to keep working when something fails. Cascading failure is a failure that spreads from one component to others. Externality is a cost pushed onto people who did not choose the risk. Formal verification is the use of mathematical proofs to show a system meets a specification. A preprint is a manuscript not yet reviewed. A model is a system that generates output from inputs.

The site uses these terms precisely. Learning them once makes the essays faster to read.

## Reading an argument

An essay on this site usually has a clear shape.

1. A puzzle or failure is introduced.
2. The obvious technical explanation is considered.
3. A deeper economic or political cause is proposed.
4. Examples are listed.
5. A change in incentives is recommended.

Write those five steps in your own words after reading. If you cannot identify step three, you may have read a news link post rather than an essay.

## Classifying a post

| Form | What it is | Use |
|---|---|---|
| Original essay | Author's argument | Analyze the reasoning |
| Republished essay | Same argument in another outlet | Do not count twice |
| Short link post | A pointer with a comment | Follow the link |
| Technical pointer | Summary of a paper or proof | Read the paper for detail |
| Squid post | Community discussion | Not evidence |

The distinction between original and republished matters in a literature review. One argument appearing in two places is still one argument.

## Worked example: an argument summary

Take "Recent Outages Have Economic Causes." Write five lines. Line one names the puzzle. Line two states the technical explanation the author rejects. Line three states the economic explanation the author prefers. Line four lists three examples. Line five states the recommended change. Then read "We Get the Infrastructure We Pay For" and list the wording differences. Store the comparison in `12-Security-Standards-and-Frameworks/` as an example of how an argument is adapted for different audiences.

Do not record the author's conclusion as a verified fact. Record it as a supported argument.

## Common mistakes

- Treating a personal website as an official publication of an affiliated institution.
- Counting a republished essay as a second source.
- Reading a short link post as a full analysis.
- Using an opinion as evidence for a technical specification.
- Ignoring the date of an old essay when the technology changed.
- Copying a quoted paragraph instead of writing your own summary.

## Study exercises

1. Pick one featured essay and write the five-step outline described above.
2. Find a technical pointer post and open the linked paper. Write one sentence on the paper's actual result.
3. Compare two essays on the same theme. Note what changed between them.
4. Write a paragraph explaining why expert opinion is useful and why it is not primary evidence.

## Note maintenance guidance

Essay titles in the featured list are relatively stable. Blog posts are not. Keep the classification table and the reading method. Add new examples only after a direct check of the page.

## Verification status

The address `https://www.schneier.com/blog/` was fetched directly on 2026-11-27 and returned the blog with posts dated November 2026. Status is `ACTIVE`. Author affiliations and site history are taken from the site's own About text. No external publisher was invented.

## References

- [Schneier on Security](https://www.schneier.com/blog/) — Bruce Schneier. Accessed 2026-11-27.
- [Schneier on Security, About text](https://www.schneier.com/blog/) — Bruce Schneier. Accessed 2026-11-27.
