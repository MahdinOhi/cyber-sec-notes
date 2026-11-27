---
title: NIST SP 800-63 Digital Identity Guidelines
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-63
  - digital-identity
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/63/4/final
---

# NIST SP 800-63 Digital Identity Guidelines

> [!info]+ Key idea
>
> NIST SP 800-63 Revision 4 is the current set of guidelines for digital identity proofing, authentication, and federation. It defines technical requirements and recommendations that help organizations choose identity controls based on risk.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-63-4, published July 2025. It supersedes SP 800-63-3 and its updates. The suite has three volumes: SP 800-63A-4 for identity proofing and enrollment, SP 800-63B-4 for authentication and authenticator management, and SP 800-63C-4 for federation and assertions. No later final revision was listed on NIST CSRC accessed 2026-11-27.

## Introduction

Digital identity is the set of attributes and credentials that represent a person or entity in an online system. Nearly every modern service needs some way to decide who is on the other end of a connection. Weak identity controls enable account takeover, fraud, and unauthorized access to sensitive data.

NIST SP 800-63, *Digital Identity Guidelines*, provides guidance for these decisions. The guidelines cover users such as employees, contractors, and private individuals who interact with government information systems over networks. Although written for federal use, the guidance is widely referenced in other sectors.

Revision 4 was finalized in July 2025 after nearly four years of work. NIST records two public drafts and about six thousand public comments. The result is a substantial update from Revision 3, which was published in 2017.

This note explains the structure and major themes of Revision 4. It does not reproduce the requirements text. Readers implementing a real service must consult the official volumes. Identity and access management concepts from another part of the vault are referenced by path text rather than duplicated here.

## Structure of the suite

The suite consists of an overview publication and three volumes.

SP 800-63-4 is the overview. It explains the model, the risk management approach, and how the volumes fit together.

SP 800-63A-4 covers identity proofing and enrollment. Identity proofing is the process of establishing that a claimed identity is associated with a real person or entity. Enrollment is the process of creating the account after proofing succeeds.

SP 800-63B-4 covers authentication and authenticator management. Authentication is the process of confirming that a returning subscriber controls the expected authenticator. An authenticator is the credential or mechanism used for that confirmation, such as a password, a one-time code, or a cryptographic key.

SP 800-63C-4 covers federation and assertions. Federation allows one organization to vouch for a user to another organization. An assertion is a signed statement that carries information about the authenticated subscriber.

The separation is practical. A service that only accepts federated logins does not need to perform identity proofing itself. A service that issues its own accounts needs all three volumes.

## Key changes in Revision 4

NIST published a summary of substantial changes when Revision 4 was released. The following points are drawn from that official summary and paraphrased.

The guidance updates the context for risk management and reframes the risk management process. It sets greater expectations for cross-functional engagement. Identity management is described as a team activity involving cybersecurity, privacy, usability, program integrity, mission, and business disciplines.

It adds recommended continuous evaluation metrics. Identity assurance is no longer treated as a one-time decision at enrollment.

It expands fraud requirements and recommendations for identity proofing processes. Fraud is now an explicit concern rather than an implicit one.

It restructures identity proofing controls to define roles and types of identity proofing more clearly.

It adds controls for injection attacks and forged media, including deepfakes. A deepfake is synthetic media that imitates a real person, often used to defeat visual verification.

It integrates syncable authenticators, such as synced passkeys. A passkey is a cryptographic credential that can be synchronized across a user's devices.

It represents subscriber-controlled wallets in the federation model. A wallet is a user-controlled store of credentials or attributes.

It changes password composition and rotation expectations. Readers must consult the official volume for the exact requirements rather than relying on older rules of thumb.

> [!warning]+ Do not carry over Revision 3 values blindly
>
> Revision 3 used Identity Assurance Level, Authentication Assurance Level, and Federation Assurance Level labels. Revision 4 reframes the model. Do not assume that an old level maps directly to a new requirement. Confirm every control against the current volumes.

## Core concepts

A subscriber is the person or entity being proofed and authenticated. A credential service provider, often shortened to CSP, manages the subscriber's credentials. A relying party is the system that depends on the identity information to make an access decision.

An identity verification process establishes that the subscriber is who they claim to be. Resolution refers to binding the verified identity to a specific digital account.

Authentication factors are categories of evidence used to confirm identity. Common categories include something the subscriber knows, something the subscriber possesses, and something the subscriber is. Multifactor authentication uses more than one category.

A verifier is the component that checks an authenticator. A verifier impersonation resistant authenticator resists an attacker who tricks the subscriber into authenticating to a fake verifier. Cryptographic authenticators provide stronger protection in this regard than shared secrets.

Federation transfers authentication information between organizations. The identity provider authenticates the subscriber. The relying party consumes an assertion. This reduces password proliferation and centralizes identity management.

## Requirements and recommendations

The volumes distinguish technical requirements from informative recommendations. Requirements define what must be done to meet a given assurance expectation. Recommendations are helpful suggestions that are not mandatory for conformance.

This distinction matters in audits and contracts. A statement should not be treated as a requirement unless the publication marks it as one. Conversely, ignoring informative text can miss useful implementation advice.

The guidelines are not intended to constrain standards outside their purpose. NIST does not present them as a universal identity law. Organizations adopt them through policy, contract, or regulation.

## Risk management approach

Revision 4 treats identity risk management as a cross-functional process. A cybersecurity team cannot decide assurance levels alone. Privacy staff assess the effect of collecting personal data. Usability staff evaluate whether users can complete the flow. Program integrity staff consider fraud. Mission and business owners define the impact of error.

The process begins by assessing the risk of the digital service. The organization considers the harm from incorrect authentication, the value of the service, the sensitivity of data, and the likely fraud attempts. It then selects identity controls appropriate to that risk.

Continuous evaluation extends the process after launch. Metrics may include failed proofing rates, account takeover rates, authentication error rates, and user abandonment. These metrics show whether the chosen controls work in practice.

> [!note]+ Link to broader risk work
>
> The identity risk assessment should feed the organizational risk register described in [[20-SP-800-30-Risk-Assessments]]. Control selection can be recorded in the matrix described in [[35-Security-Control-Matrix]].

## Practical authenticator policy check

The script below checks a synthetic authenticator policy against simple rules. It demonstrates structured validation without contacting any system.

Purpose: show how policy attributes can be validated before deployment.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `auth_policy_check.py`.

```python
# auth_policy_check.py
# Illustrative authenticator policy validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

ALLOWED = {"passkey", "hardware-token", "one-time-code"}

@dataclass
class Policy:
    name: str
    methods: List[str]
    enforce_mfa: bool
    rotation_days: int

def validate(policy: Policy) -> List[str]:
    """Return a list of policy problems."""
    problems: List[str] = []
    for method in policy.methods:
        if method not in ALLOWED:
            problems.append("Unknown method: " + method)
    if not policy.enforce_mfa:
        problems.append("Multifactor authentication is not enforced")
    if policy.rotation_days < 0:
        problems.append("Rotation interval cannot be negative")
    return problems

if __name__ == "__main__":
    sample = Policy(
        name="Northwind-portal",
        methods=["passkey", "sms-code"],
        enforce_mfa=True,
        rotation_days=0,
    )
    print(sample.name, validate(sample))
```

Explanation:

- `ALLOWED` lists synthetic method names accepted by the fictional organization. It is not a NIST-approved list.
- `Policy` captures the attributes to check.
- `validate` reports unknown methods, missing multifactor enforcement, and invalid rotation values. It returns a list so that several problems can be reported at once.
- The sample includes one unknown method. The rotation value of zero represents no forced rotation in this fictional policy.

Execution: `python auth_policy_check.py`.

Expected output format: a line with the policy name and a list of problem strings. The output is illustrative and was not executed.

Error handling: the function validates input values and returns problems rather than raising for policy issues. A production version should raise on malformed types.

Security considerations: the script uses no credentials and no network access. Do not store real user data in policy files.

Limitations: the rules are illustrative. Exact conformance requires reading the official volumes.

Testing method: test an empty method list, a policy with all allowed methods, and a policy with multifactor disabled.

## Common mistakes

The first mistake is relying on password complexity and frequent rotation as the main defense. Revision 4 changed expectations in this area. Organizations should prioritize stronger authenticators and resistance to common attacks.

The second mistake is treating identity proofing as a marketing question. Proofing requires evidence and a documented process. Self-asserted attributes provide little assurance.

The third mistake is ignoring federation. Users reuse credentials across services. A well-designed federation arrangement reduces that risk and centralizes control.

The fourth mistake is designing a flow without usability testing. A secure flow that users cannot complete will be bypassed.

The fifth mistake is assuming that a passed authentication proves ongoing authorization. Authentication establishes an identity at a point in time. Authorization and session management are separate concerns.

## Advanced considerations

### Syncable authenticators

Syncable authenticators such as passkeys improve usability because credentials follow the user across devices. They also introduce questions about device security and account recovery. Organizations should define recovery procedures carefully because recovery paths are a common attack target.

### Subscriber-controlled wallets

A subscriber-controlled wallet gives the user control over stored credentials or attributes. In federation, this changes the data flow. The relying party may receive information directly from the user's wallet with cryptographic proof. Privacy implications should be reviewed.

### Injection attacks and forged media

Revision 4 adds controls for injection attacks and forged media. Injection attacks can manipulate data used during proofing. Forged media can imitate a person during remote verification. Controls should include input validation, liveness checks where appropriate, and human review for high-risk cases.

### Continuous evaluation

Metrics turn a static policy into a managed program. Define metrics before launch, set thresholds, and assign owners. A metric with no owner and no threshold will not drive action.

## From Revision 3 to Revision 4: practical implications

Organizations that built identity services against Revision 3 need a structured migration. A version label change is not enough.

Revision 3 organized its guidance around assurance levels for identity proofing, authentication, and federation. Many systems were designed so that a level could be selected and then implemented as a fixed set of controls. Revision 4 reframes the risk management process and introduces continuous evaluation. A design that assumes a one-time level decision should be reviewed.

The official change summary lists several areas that need attention. Risk management now expects greater cross-functional engagement. Identity proofing controls were restructured to define roles and types more clearly. Fraud requirements were expanded. Controls were added for injection attacks and forged media. Syncable authenticators were integrated. Subscriber-controlled wallets were added to the federation model. Password composition and rotation expectations changed.

A migration plan should therefore cover more than technology. It should bring privacy, usability, fraud, and mission representatives into the decision process. It should review proofing workflows for forged media risk. It should decide whether synced passkeys are acceptable for the organization's risk profile. It should update password policies from the official volume rather than from older guidance.

NIST established an implementation resource hub for Revision 4. Such resources can contain material that is more current than a static document. Readers should check it when implementing.

> [!note]+ Exact requirements
>
> This note does not state exact password rules, assurance levels, or proofing requirements. Those belong in the official volumes. Guesswork in this area produces nonconforming systems.

## Identity proofing in depth

Identity proofing answers a difficult question. How does a service know that a person is who they claim to be? The answer has two parts.

Resolution establishes that the claimed identity refers to a real person or entity. Evidence may include government records, utility documents, or other authoritative sources. The strength of the evidence and the method of validation matter.

Binding connects the resolved identity to a specific digital account. The organization must decide how to confirm that the person enrolling is the same person whose evidence was validated. Remote proofing introduces additional risk because the organization cannot see the person directly.

Revision 4 adds controls for forged media. A deepfake or a manipulated document image can defeat a naive remote check. Organizations should consider liveness checks, multiple evidence sources, and human review for high-risk cases.

Fraud is now an explicit concern. A proofing flow can be secure against account takeover and still be vulnerable to synthetic identity fraud. The organization should define the fraud scenarios it cares about and design controls accordingly.

Privacy matters because proofing collects personal data. Collect only what is needed, define retention, and restrict access. The cross-functional model in Revision 4 exists partly because these trade-offs cannot be settled by security staff alone.

## Authentication and federation decisions

Authentication decisions center on the authenticator. A password is a shared secret and can be phished. A one-time code improves matters but can still be intercepted. A cryptographic authenticator that is bound to a verifier offers stronger resistance to impersonation.

Syncable authenticators such as passkeys improve usability. They also move credentials across devices through a vendor service. The organization should understand the recovery process and the security of that service before accepting them for sensitive applications.

Federation shifts authentication to an identity provider. The relying party consumes an assertion. This reduces the number of passwords a user must manage and gives the organization a central place to enforce policy.

Assertions should be validated. A relying party must check the issuer, the audience, the time window, and the signature. Accepting an assertion without these checks allows an attacker to forge identity information.

Subscriber-controlled wallets change the federation model. The user holds credentials or attributes and presents them with proof. This can improve privacy because the identity provider does not need to be involved in every transaction. It also requires new validation logic.

## Questions a reviewer is likely to ask

A reviewer examining a digital identity implementation will ask the following questions.

Which version of SP 800-63 is the design based on? The answer should name Revision 4 and the specific volumes.

Who approved the identity risk decision? The answer should show cross-functional involvement.

How does the proofing flow resist forged media? The answer should name specific controls.

How are authenticators protected and recovered? The answer should address both security and usability.

How are federation assertions validated? The answer should list issuer, audience, time, and signature checks.

How are continuous evaluation metrics collected? The answer should name metrics and owners.

These questions show that identity is an operational program rather than a login page.

## A synthetic implementation decision

Northwind Labs wants to modernize login for its customer portal. The team must decide how to handle proofing, authentication, and federation. The following discussion is synthetic and does not state conformance requirements.

### Define the service risk

The portal exposes order history and invoices. Account takeover would harm customers and the organization. The team therefore treats authentication as a significant risk decision. Customer experience staff warn that a complex login causes abandonment.

### Choose an authentication approach

The team compares three options. Passwords alone are simple but vulnerable to phishing. One-time codes add a factor but remain susceptible to interception. Passkeys offer phishing resistance and better usability but require account recovery planning.

The team selects passkeys for new customers and retains a secondary method for recovery. Recovery requires identity proofing rather than a simple email link. The team documents why the recovery path is stronger than the primary path in some respects.

### Handle identity proofing

New customers provide contact details during account creation. The team decides that low-risk self-asserted data is sufficient for order viewing. Access to saved payment instruments requires additional proofing. The cross-functional group reviews this decision because it affects fraud and privacy.

The team adds checks for manipulated document images because the portal accepts uploaded identity evidence for the higher tier. A human review step is added for unusual cases.

### Consider federation

Some customers use an employer identity provider. The team accepts federated login for those users. The relying party validates the issuer, audience, time window, and signature of each assertion. The team records which identity providers are trusted and how trust is reviewed.

### Add continuous evaluation

The team defines metrics. Failed proofing rate, account takeover reports, authentication error rate, and abandonment rate are collected monthly. Each metric has an owner and a threshold. A rising abandonment rate triggers a usability review. A rising takeover count triggers a security review.

### Document the decision

The team writes a decision record. It names the risk, the options considered, the choice, the contributors, and the review date. It states that the design is based on SP 800-63-4 and that exact requirements were taken from the official volumes.

This scenario shows the cross-functional nature of Revision 4. Security, privacy, usability, fraud, and business staff all contributed. A decision made by security alone would have missed at least two of those perspectives.

## Common misconceptions about digital identity

Several misunderstandings recur when teams adopt the digital identity guidelines.

The first misconception is that a strong password policy solves authentication. Passwords are shared secrets. They can be phished, reused, and stolen from servers. Revision 4 changed composition and rotation expectations because those rules did little against common attacks. Organizations should prioritize authenticators that resist verifier impersonation.

The second misconception is that identity proofing and authentication are the same. Proofing establishes that a person is who they claim to be at enrollment. Authentication confirms that a returning subscriber controls the expected authenticator. A service can have strong authentication built on weak proofing. The account then belongs to the wrong person from the start.

The third misconception is that federation removes risk. Federation moves the authentication decision to another organization. That can be beneficial, but the relying party must still validate assertions and decide whether the asserted identity is sufficient for its purpose.

The fourth misconception is that a digital identity solution is purely technical. Revision 4 explicitly treats identity management as a cross-functional process. Privacy, usability, fraud, mission, and business staff all affect the outcome. A technically sound flow that customers abandon is not a success.

The fifth misconception is that conformance is permanent. Services change. New authenticators are added. New fraud patterns appear. Continuous evaluation exists because a one-time decision does not remain valid.

The sixth misconception is that level labels from Revision 3 can be copied directly into Revision 4 designs. The model was reframed. Readers should consult the current volumes rather than translating old labels.

> [!note]+ Practical rule
>
> When in doubt, describe the control in plain language. If a team cannot explain what evidence it accepts during proofing or how an authenticator resists phishing, it does not yet understand its own design.

## Study path and next steps

The Govern function in [[04-CSF-Govern-Function]] explains how risk decisions are owned. The Protect function in [[06-CSF-Protect-Function]] covers access outcomes. Identity and access management material is in the `11-Identity-and-Access-Management/` directory and is referenced by path text rather than duplicated here.

Risk decisions should be recorded in a register. See [[20-SP-800-30-Risk-Assessments]]. Controls that support identity should be tracked in [[35-Security-Control-Matrix]]. Zero trust depends on reliable identity, as described in [[30-SP-800-207-Zero-Trust]].

A useful self-check is to explain the difference between proofing and authentication without using the words identity or credential. The answer should describe establishing a real-world identity at enrollment and confirming control of an authenticator later.

A second check is to list three signals a federation relying party should validate in an assertion. The answer should include issuer, audience, time window, and signature.

A third check is to explain why usability belongs in an identity decision. The answer should mention abandonment and workarounds.

Finally, name one change in Revision 4 that affects password policy and explain why a reader must consult the official volume rather than a summary. The answer should mention that exact requirements are not reproduced here.

## Summary

SP 800-63-4 is the current NIST digital identity guidance. It is organized into an overview and three volumes covering identity proofing, authentication, and federation. Revision 4 reframes identity risk management as a cross-functional activity, adds continuous evaluation metrics, expands fraud controls, addresses injection attacks and forged media, integrates syncable authenticators, and supports subscriber-controlled wallets. Exact requirements must be read in the official volumes.

## References

- [NIST SP 800-63-4, Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/4/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-63A-4, Identity Proofing and Enrollment](https://csrc.nist.gov/pubs/sp/800/63/a/4/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-63B-4, Authentication and Authenticator Management](https://csrc.nist.gov/pubs/sp/800/63/b/4/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-63C-4, Federation and Assertions](https://csrc.nist.gov/pubs/sp/800/63/c/4/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Insights blog, Let's get Digital! Updated Digital Identity Guidelines are Here](https://www.nist.gov/blogs/cybersecurity-insights/lets-get-digital-updated-digital-identity-guidelines-are-here) — NIST. Accessed 2026-11-27.
- [NIST Digital Identity Guidelines project](https://www.nist.gov/identity-access-management/nist-special-publication-800-63-digital-identity-guidelines) — NIST. Accessed 2026-11-27.
- [SP 800-63-4 Implementation Resource Hub](https://pages.nist.gov/800-63-4-Implementation-Resources/) — NIST. Accessed 2026-11-27.
