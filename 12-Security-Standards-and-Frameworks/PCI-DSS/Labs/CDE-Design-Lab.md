---
title: CDE Design Lab
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - lab
  - cde
  - scope
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
---

# CDE Design Lab

> [!info]+ Key idea
>
> In this lab you define a cardholder data environment boundary for a fictional merchant. You build a scope statement, a data flow diagram, and an asset classification using synthetic data only.

> [!warning]+ Copyright and scope note
>
> This lab explains PCI DSS concepts in original words. It does not reproduce standard text. Consult official PCI SSC documents for exact requirements.

## Lab Title

CDE Design Lab: defining the cardholder data environment boundary for a fictional merchant.

## Objective

By the end of this lab you will be able to identify which components belong in a cardholder data environment, write a defensible scope statement, draw a data flow diagram of a payment transaction, and classify assets as in scope, connected and in scope, or out of scope. You will practice the reasoning used in [[21-Cardholder-Data-Environment]] and [[23-Data-Flow-Diagrams]] without touching real payment systems.

## Difficulty

Intermediate. The lab requires careful reading and logical reasoning. No prior compliance experience is assumed, but basic networking vocabulary helps.

## Estimated Duration

Two to three hours. The design exercise takes about ninety minutes. The written justification and review take the remainder.

## Required Knowledge

- Basic networking terms: network, subnet, firewall, server, and client.
- The difference between storage, processing, and transmission of data.
- Familiarity with the idea of a primary account number and sensitive authentication data.
- Ability to read a simple Mermaid diagram.

## Prerequisites

- A text editor for Markdown and CSV files.
- A local copy of this vault or a blank document for your answers.
- No access to any production payment system.
- Permission to use synthetic test data only.

## Environment Setup

Create a working folder named `cde-design-lab` on your local machine. Inside it create three files: `scope.md`, `flow.csv`, and `assets.csv`. Do not use a shared drive. The exercise is entirely local and offline.

If you use Obsidian, place the folder inside a scratch vault that is not indexed by your main compliance workspace. This prevents draft scope statements from being mistaken for approved documents.

## Tools

- A Markdown editor.
- A spreadsheet or text editor for CSV files.
- A Mermaid renderer, either the vault preview or an online editor working with text you created.
- Optional: a local Python 3.9 or newer interpreter for the classification helper.

No network scanning tools are needed. No accounts or credentials are created.

## Dataset or Sample Configuration

The fictional company is called Northwind Goods. It sells products online and in two stores. Facts about its environment:

- The e-commerce site uses a hosted payment page from a certified provider. Card data goes from the customer browser directly to the provider.
- The web server embeds the provider form through an iframe and receives a token and authorization result.
- Store terminals use point-to-point encryption. Ciphertext travels to a decryption service in the data center.
- The decryption service obtains a token from a token service and writes an order record.
- The order database stores tokens, last four digits, and order details. It is backed up nightly.
- Administrators manage CDE servers through a jump host in a management zone.
- Corporate workstations can reach the order support interface but not the database.
- Guest wireless goes directly to the internet.
- A vendor supports the decryption service through a gateway with multi-factor authentication.
- Logs from all CDE components go to a central collector.

All host names and addresses are synthetic. No real card data exists in this lab.

### Additional scenario details

The company also runs a nightly job that exports order summaries to a CSV file. The file contains the token and the last four digits, not the full primary account number. A reporting analyst opens the file on a workstation in the corporate zone. The analyst cannot reach the order database directly. Decide whether the export job, the CSV file, and the analyst workstation belong in the CDE.

A second detail matters. The vendor who supports the decryption service can start a remote session from a laptop outside the company network. The session terminates at a gateway in the management zone. Record whether the vendor laptop is a connected-to component. Explain your reasoning in one sentence.

A third detail concerns backups. The order database is backed up nightly to a storage system in a separate network. The backup is encrypted with a key stored in a managed key service. Decide whether the backup storage system and the key service are in scope.

## Step-by-Step Procedure

1. Read the scenario and list every component mentioned.
2. Mark each component as storing, processing, or transmitting card data. Use the fact table above.
3. Identify components that do not touch card data but can affect its security.
4. Write a scope statement in `scope.md` with three sections: in the CDE, connected and in scope, and out of scope.
5. Draw a level zero data flow diagram showing the cardholder, web tier, provider, terminals, decryption service, token service, database, and acquirer.
6. Add protection labels to each flow: TLS, ciphertext, token, or no card data.
7. Fill `assets.csv` with columns `asset,stores,processes,transmits,security_impacting` using yes or no.
8. Fill `flow.csv` with columns `id,source,destination,data_type,crosses_boundary` for at least eight flows.
9. Justify in writing why the guest network and corporate email are out of scope.
10. Explain what would change if the company removed point-to-point encryption and stored full primary account numbers in the order database.

## Commands and Code

Use the following Python helper to classify the assets file. It is illustrative and NOT_TESTED.

```python
import csv
from pathlib import Path

# Synthetic CDE classification helper for the lab.
ASSETS = Path("assets.csv")

def classify(row):
    if any(row[k].strip().lower() == "yes" for k in
           ("stores", "processes", "transmits")):
        return "IN_CDE"
    if row["security_impacting"].strip().lower() == "yes":
        return "CONNECTED_IN_SCOPE"
    return "OUT_OF_SCOPE"

with ASSETS.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        print(f"{row['asset']},{classify(row)}")
```

Purpose: apply a consistent rule to the asset list. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Execution: run `python classify.py` from the lab folder. Expected output: one line per asset with its classification. Error handling: a missing column raises `KeyError`; check the CSV header if this happens. Security considerations: the register describes architecture and should stay local. Limitations: the rule cannot replace assessor judgement; connected systems require human analysis. Testing method: add one synthetic row of each type and confirm the three classifications print.

## Expected Results

A correct scope statement places the web tier, decryption service, token service, order database, log collector, and backup store inside or connected to the CDE. The store terminals are in scope because they handle card data at the reader. The jump host and management zone are connected and in scope. The vendor gateway is connected and in scope because it can reach the decryption service.

Guest wireless and corporate email are out of scope because they have no path to card data and cannot affect CDE components. The corporate workstation that reaches only the order support interface is a judgement call: record your reasoning either way.

The data flow diagram should show that the merchant never receives a full primary account number from the hosted provider. Store transactions carry ciphertext until the decryption service. The database holds tokens and the last four digits.

### Expected classification of the extra details

The nightly export job processes tokenized order data and belongs in the connected and in scope group. The CSV file holds tokens and last four digits, so it does not hold account data in the full sense, but the job that creates it still supports CDE workflows. The analyst workstation does not reach the CDE directly and can be out of scope if it cannot influence CDE components. The vendor laptop is a connected-to component because it can reach the management gateway. The backup store is in scope because it holds copies of CDE data, and the key service is connected and in scope because it protects the encryption used by the CDE.

Graders should accept reasoned answers that differ from this list when the reasoning is sound. The purpose of the lab is defensible judgement, not memorization of one classification.

## Technical Explanation

### How to reason about connected systems

The CDE is a set of components, not a subnet. A component joins when it stores, processes, or transmits account data. It also joins when it can affect the security of a component that does. This second rule is why the jump host, log collector, and vendor gateway matter.

Scope reduction happens by changing what the systems do. The hosted payment page keeps full primary account numbers away from the web tier. Point-to-point encryption keeps plaintext out of the store network. Tokenization keeps the order database free of full numbers. Each choice moves risk to a provider or service rather than removing it.

A scope statement that matches the data flow is defensible. One that disagrees with the flow is not. If a diagram shows ciphertext reaching the decryption service, that service must be in scope, because it holds the key and sees plaintext briefly.

### Why the second question matters

The exercise asks what would change if the company stored full primary account numbers in the order database. In that case the database becomes a direct card data store. The reporting export that currently holds tokens would then hold full numbers and would join the CDE. The analyst workstation would have access to card data and would join as well. The backup store would hold full numbers and need stronger protection. A single design change moves the boundary across several systems.

This demonstrates a general rule. Scope is a consequence of data handling decisions, not of organization charts. When a business asks for a new report that includes a card number, the scope changes. The change should be reviewed before deployment, not discovered during assessment.

### Validation connection

The scope statement also influences validation. A merchant that uses a hosted payment page and stores no full primary account numbers may qualify for a short self-assessment. If the same merchant begins storing full numbers, more requirements apply and the validation path may change. Validation method depends on entity role, applicable requirements, and the program level confirmed by the acquiring bank. Record this idea in your notes even though the lab does not require a validation artifact.

## Verification

Check your work against four questions.

1. Does every component that sees plaintext card data appear in the CDE list?
2. Does every system with administrative, logging, or backup access to a CDE component appear as connected and in scope?
3. Does every flow in the diagram have a protection label?
4. Can you explain each out-of-scope decision in one sentence?

If any answer is no, revise the scope statement. Ask a colleague to read your diagram and list the in-scope systems without seeing your statement. Compare the two lists. Differences point to unclear documentation.

### Self-check prompts

Write a one-paragraph justification for each of the three out-of-scope systems in the scenario. A good justification names the system, states what data it can access, and explains why it cannot affect a CDE component. A weak justification says only that the system is on a different network.

Review the flow labels. If any arrow is labelled simply "data," replace the label with the data type and the protection. This discipline reveals hidden scope. For example, labelling the store link as "ciphertext" shows why the store network itself may be outside the CDE while the decryption service is inside.

## Troubleshooting

- If the Python script raises a key error, confirm the CSV header uses the exact column names.
- If a component seems both in and out of scope, apply the rule: if it can affect a CDE component, it is in scope.
- If the diagram becomes cluttered, split it into a level zero view and a detailed view of the decryption path.
- If you are unsure about the corporate workstation, document both arguments and choose the conservative one.

## Security Considerations

Use synthetic data only. Never paste a real card number into a document, even as an example. Do not connect to a real payment gateway during this exercise. Do not run the classification script against production inventories. Treat the finished scope statement as sensitive architecture documentation and store it locally.

## Cleanup

Delete the working folder when you no longer need it, or archive it in a scratch location outside the compliance workspace. Remove any generated CSV files from shared locations. If you used an online Mermaid editor, delete the diagram from the site if the tool provides that option.

## Review Questions

Use these questions to check your understanding. Write short answers in your own words before comparing them with the expected results section.

1. Why is the web tier in scope even though it never receives a full primary account number?
2. Why is the log collector connected and in scope?
3. What changes if the company stores full primary account numbers in the order database?
4. Which component holds the highest concentration of risk, and why?
5. How would you prove that guest wireless cannot reach the CDE?
6. Why does the backup storage system belong in the CDE even when the live database is isolated?
7. What is the difference between a component that stores card data and a component that can affect the security of one?

### Model answers

The web tier is security-impacting because it controls the integration with the hosted payment form. A flaw in that integration can redirect a customer to a malicious page even though no card data is stored locally.

The log collector is connected and in scope because an attacker who controls it could hide activity or use its credentials to reach CDE systems.

Storing full primary account numbers expands the boundary to the database, the export job, the CSV file, the analyst workstation, and the backup store. Each would need protection and access control.

The highest concentration of risk is the decryption service, because it holds keys and sees plaintext briefly. A compromise there exposes the data that other controls protect. The scope statement should therefore name the decryption service as a primary in-scope component and link it to the key management evidence.

Prove guest isolation by testing from a guest client to representative CDE targets and by reviewing the routes and firewall rules that separate the networks.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Mermaid documentation](https://mermaid.js.org/) — Mermaid Project. Accessed 2026-11-27.
