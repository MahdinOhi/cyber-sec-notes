---
title: Secure Parser Config Lab
aliases:
  - Secure Parser Config Lab
tags:
  - web-security
  - lab
  - secure-coding
  - parser
  - deserialization
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Parser Config Lab

> [!info]+ Key idea
>
> A parser turns text into objects. A careless parser configuration lets that text read local files or create Python objects. This lab feeds hostile XML and YAML to two local endpoints and shows how safe parser settings block both outcomes.

## Title

Secure Parser Config Lab: Hardening XML and YAML Parsing on a Local Service. This lab builds a Flask service that parses uploaded XML and YAML. The reader observes unsafe parser behavior and then applies safe configuration.

## Objective

The reader will build two parsing endpoints. The first uses an XML parser that resolves external entities and a YAML loader that can construct arbitrary objects. The second disables entity resolution and uses the safe YAML loader. The reader will submit harmless payloads that reference a local dummy file and confirm the difference. No real file is read and no real object is created.

## Difficulty

Intermediate to advanced. The reader needs Python and basic XML and YAML knowledge. Each parser concept is explained from first principles.

## Learning Outcomes

After this lab, the reader can:

1. Define a parser and a parser configuration.
2. Explain XML external entity (XXE) processing in plain language.
3. Explain unsafe YAML deserialization and object construction.
4. Submit a controlled entity payload against a local service.
5. Disable external entity resolution and network access in lxml.
6. Use `yaml.safe_load` and explain why it is safe.
7. Explain parser differential behavior across libraries.
8. Map the flaw to A08 Software or Data Integrity Failures in OWASP Top 10 2025.

## Prerequisites

The reader should know:

- Basic XML syntax: elements, attributes, and the document type declaration.
- Basic YAML syntax.
- Python dictionaries and classes.
- The idea of a file path.

Review [[XML-External-Entity]], [[XML-Parser-Configuration]], [[YAML-Deserialization]], [[Insecure-Deserialization]], and [[Secure-Parsing]] before this lab.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app | Isolated container, loopback only |
| Python 3.11+ | Runs app and tests | No external calls |
| Flask 3.0+ | Serves parser endpoints | Local service |
| lxml 5.1+ | XML parser under test | Configured inside lab only |
| defusedxml 0.7+ | Hardened XML parser | Safe library |
| PyYAML 6.0+ | YAML parser under test | Uses safe loader in fix |
| `curl` 8+ | Sends payloads | Targets `127.0.0.1` |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- lxml 5.1.0.
- defusedxml 0.7.1.
- PyYAML 6.0.1.
- `curl` 8.6.0.

Parser defaults change between releases. Always pin versions in a lab. Check the current documentation before deploying a parser in production.

## Lab Architecture

The lab has two routes for each format: one unsafe and one safe. A dummy file inside the container is the target of the entity payload. The diagram shows the paths.

```mermaid
flowchart LR
  C["Test client curl"] --> X{"Format"}
  X -->|"XML"| UX["Unsafe lxml parser resolves entity"]
  X -->|"XML"| SX["defusedxml parser blocks entity"]
  X -->|"YAML"| UY["Unsafe yaml.load builds object tag"]
  X -->|"YAML"| SY["yaml.safe_load rejects tag"]
  UX --> F["Reads dummy file in container"]
  SX --> E1["Returns parse error"]
  UY --> O["Creates dummy Python object"]
  SY --> E2["Returns constructor error"]
```

The unsafe XML path uses a document type declaration to point at a local file. The safe XML path refuses to resolve that declaration. The unsafe YAML path uses a tag that asks the loader to build an object. The safe YAML path rejects the tag.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/parser-config && cd ~/labs/parser-config
```

The command creates and enters a dedicated folder.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3 lxml==5.1.0 defusedxml==0.7.1 PyYAML==6.0.1
COPY app.py /app/app.py
RUN printf 'DUMMY LOCAL FILE CONTENT\n' > /app/secret.txt
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The `RUN pip` line pins every library. The `RUN printf` line creates a dummy file. That file is the entity target. It contains no real secret. The container is isolated, so reading it has no consequence outside the lab.

3. Build and start the container.

```bash
docker build -t sec-parser-lab .
docker run -d --name parser-lab -p 127.0.0.1:5000:5000 sec-parser-lab
```

The port mapping binds to loopback only.

4. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> The entity payload reads only a dummy file inside your own container. Never test XXE payloads against a public service. Never point an entity at a real file.

- The dummy file contains invented text only.
- Do not add an entity that reaches the network. This lab tests local file reference only.
- Keep the container on loopback.
- Take a VM snapshot before the first hostile request.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Read the app. Find the lxml parser configured with `resolve_entities=True`.
3. Submit a normal XML document to `/xml/unsafe`. Confirm the title is returned.
4. Submit the entity payload to `/xml/unsafe`. Confirm the dummy file text appears. This proves XXE.
5. Submit the same payload to `/xml/safe`. Confirm the request is rejected.
6. Submit a normal YAML mapping to `/yaml/unsafe`. Confirm the keys are returned.
7. Submit the object tag payload to `/yaml/unsafe`. Confirm a dummy object is constructed.
8. Submit the same payload to `/yaml/safe`. Confirm a constructor error.
9. Change one parser library in a local copy and observe how behavior differs. Record the difference.
10. Complete Verification and Cleanup.

## Commands and Code

The vulnerable app comes first. Save it as `app.py`.

```python
from flask import Flask, request, jsonify
from lxml import etree
import yaml

app = Flask(__name__)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/xml/unsafe")
def xml_unsafe():
    parser = etree.XMLParser(resolve_entities=True, no_network=False)
    root = etree.fromstring(request.data, parser=parser)
    title = root.findtext("title")
    return jsonify({"title": title})

@app.post("/yaml/unsafe")
def yaml_unsafe():
    data = yaml.load(request.data, Loader=yaml.Loader)
    return jsonify({"keys": list(data.keys())})
```

The XML parser is built with `resolve_entities=True`. That setting tells lxml to expand entity declarations. `no_network=False` allows network retrieval. Both settings are dangerous. The YAML route uses `yaml.Loader`, which can construct Python objects from tags. That is unsafe for untrusted input.

The hardened replacement follows. Append these routes.

```python
from defusedxml import ElementTree as DET
import io

@app.post("/xml/safe")
def xml_safe():
    try:
        root = DET.fromstring(request.data)
    except Exception:
        return jsonify({"error": "invalid xml"}), 400
    title = root.findtext("title")
    return jsonify({"title": title})

@app.post("/yaml/safe")
def yaml_safe():
    try:
        data = yaml.safe_load(request.data)
    except Exception:
        return jsonify({"error": "invalid yaml"}), 400
    if not isinstance(data, dict):
        return jsonify({"error": "expected mapping"}), 400
    return jsonify({"keys": list(data.keys())})
```

The `defusedxml` library wraps the standard parser with safe defaults. It forbids entity expansion and network access. The `yaml.safe_load` function permits only simple types such as strings, numbers, lists, and dictionaries. It rejects object construction tags. The type check after parsing adds another rule. A mapping is required. A list or a string is rejected.

A manual lxml configuration is also possible if `defusedxml` is unavailable. It is shown here for comparison only.

```python
parser = etree.XMLParser(
    resolve_entities=False,
    no_network=True,
    load_dtd=False,
    huge_tree=False
)
```

The `resolve_entities=False` flag stops entity expansion. `no_network=True` blocks network fetches. `load_dtd=False` stops external document type declaration loading. `huge_tree=False` keeps limits on tree depth and size. Prefer `defusedxml` in real code. It is maintained for this purpose and removes the chance of a missed flag.

The test commands follow. Submit normal XML.

```bash
curl -s -H "Content-Type: application/xml" \
  --data '<doc><title>hello lab</title></doc>' \
  http://127.0.0.1:5000/xml/unsafe
```

Expected output is `{"title": "hello lab"}`.

Create a payload file with a local entity.

```bash
cat > xxe.xml <<'EOF'
<?xml version="1.0"?>
<!DOCTYPE doc [<!ENTITY x SYSTEM "file:///app/secret.txt">]>
<doc><title>&x;</title></doc>
EOF
```

The `DOCTYPE` declaration defines an entity named `x`. The entity points to the dummy file with a `file://` URL. The title element references `&x;`. The parser expands the reference by reading the file.

Submit the payload.

```bash
curl -s -H "Content-Type: application/xml" --data-binary @xxe.xml \
  http://127.0.0.1:5000/xml/unsafe
```

The unsafe route returns the dummy file text as the title. That is the proof.

Submit it to the safe route.

```bash
curl -s -w "\n%{http_code}\n" -H "Content-Type: application/xml" \
  --data-binary @xxe.xml http://127.0.0.1:5000/xml/safe
```

Expected status is 400 with an invalid-xml error.

Submit normal YAML.

```bash
curl -s -H "Content-Type: text/yaml" --data-binary $'user: alice\nnote: dummy' \
  http://127.0.0.1:5000/yaml/unsafe
```

Expected output lists `user` and `note`.

Submit an object tag payload. This one uses a harmless built-in object so nothing dangerous happens.

```bash
curl -s -w "\n%{http_code}\n" -H "Content-Type: text/yaml" \
  --data-binary $'!!python/object/apply:builtins.str [hello]' \
  http://127.0.0.1:5000/yaml/unsafe
```

The tag asks the loader to call a Python built-in. The unsafe loader does it. The safe loader rejects it. Real attacks use more powerful callables. This lab deliberately uses a harmless one.

```bash
curl -s -w "\n%{http_code}\n" -H "Content-Type: text/yaml" \
  --data-binary $'!!python/object/apply:builtins.str [hello]' \
  http://127.0.0.1:5000/yaml/safe
```

Expected status is 400.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Normal XML:

```json
{"title": "hello lab"}
```

Unsafe XML with entity:

```json
{"title": "DUMMY LOCAL FILE CONTENT"}
```

Safe XML with entity:

```json
{"error": "invalid xml"}
400
```

Normal YAML:

```json
{"keys": ["user", "note"]}
```

Unsafe YAML with tag: the loader constructs a string object and the response may show an error because a string has no `keys` method. That outcome still proves the tag was honored. The safe route returns a clean error:

```json
{"error": "invalid yaml"}
400
```

The exact exception text from lxml and PyYAML differs by version. Record what you observe.

## Technical Explanation

A parser is a program that reads structured text and builds an in-memory representation. Parser configuration is the set of options that decide what the parser may do. Many parsers default to convenient behavior rather than safe behavior. Convenience includes resolving external references and constructing typed objects. Those features are dangerous with untrusted input.

An XML entity is a named piece of text defined in a document type declaration. An external entity points to a resource outside the document. A `file://` URL points to a local file. An HTTP URL points to a network resource. When a parser resolves an external entity, it fetches the resource and inserts the content. If the input is untrusted, the attacker chooses the resource. This is XML external entity processing, often shortened to XXE. The impact can include local file disclosure, network requests from the server, and denial of service through entity expansion.

The root cause is not XML itself. It is a parser that resolves entities in data from an untrusted source. The fix is configuration. Disable entity resolution. Disable external document type declaration loading. Disable network access. Set limits on tree size. The `defusedxml` library applies these settings in one maintained package. Using a maintained library is better than hand-tuning flags because future fixes flow through updates.

YAML is a data serialization format. A YAML tag can tell a loader to construct a specific Python object. The `yaml.Loader` class honors those tags. An attacker can choose a tag that calls a function. This is unsafe deserialization. The impact depends on which callables the runtime exposes. Safe loaders accept only primitive types. `yaml.safe_load` is the correct choice for configuration files and API input. If an application truly needs object tags, the input must come from a trusted source and be signed.

Parser differential behavior is a subtle issue. Two parsers may accept the same document but build different trees. A security check in one layer can be bypassed when another layer parses the same bytes differently. For example, a web application firewall may see one structure while the application parser sees another. The defense is to use one parser consistently and validate the parsed result, not the raw text.

Deserialization is the reverse process. It turns data back into objects. Any format that supports types or code execution deserves care. See `06-Operating-System-Security/` for process and memory background and `04-Cryptography/` for signing. This domain covers the web-facing side.

In OWASP Top 10 2025, unsafe deserialization maps to A08 Software or Data Integrity Failures. The 2021 release had a similar category called Software and Data Integrity Failures. The 2025 release added the word "or". XXE was folded into A05 Injection in 2025 after appearing as A04:2021. Mention both mappings carefully.

Entity expansion has a denial-of-service form. A small XML document can define nested entities that expand into a huge string when the parser resolves them. This is often called a billion laughs attack. The memory and CPU cost can crash the process. Disabling entity resolution stops it. Size and depth limits provide a second layer. A safe parser should never let input decide how much memory the process uses.

Schema validation is a separate control. A parser answers whether the text is well formed. A schema answers whether the structure is what the application expects. A document can be valid XML and still lack the fields the code needs. Validate the parsed object against a schema before use. This step also catches unexpected extra fields. Do not confuse schema validation with parser safety. A safe parser and a strict schema solve different problems.

YAML has a useful middle ground. `yaml.safe_load` accepts maps, lists, strings, numbers, booleans, and dates. That is enough for configuration files. If an application needs richer types, define a small custom loader that permits only the exact tags required. Never enable a full loader on untrusted input. The cost of a custom loader is small compared with the risk of object construction.

## Security Analysis

The threat model has an unauthenticated client who controls request bodies. The assets are local files readable by the server process and the integrity of server-side objects.

The attack surface is every route that parses structured input. This lab has two formats and four routes.

The root cause of the found issues is permissive parser configuration. The prerequisite is untrusted input reaching those parsers. The mechanism for XXE is entity resolution. The mechanism for YAML is tag-driven object construction. The impact in this lab is reading a dummy file and constructing a harmless object. In a real system the impact could be secret disclosure, internal network access, or code execution.

Detection starts with a controlled payload. For XML, send a document with a local entity and look for file text in the response. For YAML, send a harmless object tag and observe whether it is honored. Error messages also help. A parser that reports "entity defined but not used" may still be processing declarations.

Prevention uses safe parser defaults. Prefer hardened libraries. Disable entity resolution and network access. Use safe loaders. Validate the parsed structure with a schema. Enforce size and depth limits. Run the service with a low-privilege account so file disclosure has limited value.

Mitigation after discovery follows a clear order. Change the parser configuration. Deploy. Add regression tests with the payloads from this lab. Rotate any secret that may have been exposed. Review other parser call sites. Add output filtering only as a last layer.

Limitations matter. Disabling XXE does not stop all XML attacks. Large nested documents can still consume resources. Schema validation is a separate control. Safe YAML loaders do not validate business meaning. They only block object construction.

Residual risk remains. A future developer may switch back to a convenience loader. Dependency updates may change defaults. Pin versions and review changes. Automated scanning can catch obvious cases but not every parser configuration.

## Verification

Perform these checks before finishing.

1. Submit normal XML to both routes. Confirm status 200 and the title.
2. Submit the entity payload to `/xml/unsafe`. Confirm the dummy text appears.
3. Submit the entity payload to `/xml/safe`. Confirm status 400 and no dummy text.
4. Submit normal YAML to both routes. Confirm status 200.
5. Submit the object tag to `/yaml/unsafe`. Confirm the tag was honored.
6. Submit the object tag to `/yaml/safe`. Confirm status 400.
7. Create a payload that references a nonexistent file. Confirm the safe route still rejects it.
8. Inspect the container with `docker exec parser-lab cat /app/secret.txt`. Confirm the dummy content matches what the unsafe route returned.

Record each result with the exact payload and status.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Record your own observed responses and label them as captured.

## Troubleshooting

Problem: The entity payload returns an empty title.
Solution: Confirm the file path inside the container. Use `docker exec parser-lab ls /app`. Confirm the entity declaration uses the exact same path.

Problem: lxml refuses to parse the document at all.
Solution: Recent releases changed some defaults. Pin the version from this lab. Read the lxml changelog for your version.

Problem: `yaml.safe_load` accepts the object tag.
Solution: Check the installed PyYAML version. Confirm you call `safe_load` and not `load` with a custom loader.

Problem: The safe routes return 500 instead of 400.
Solution: An exception escaped the handler. Confirm the `try` block covers the parse call. Log the exception type in a local copy for learning, then hide it in the response.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop parser-lab
docker rm parser-lab
docker rmi sec-parser-lab
rm -f xxe.xml
rm -rf ~/labs/parser-config
```

These commands stop and remove the container and image, delete the payload file, and remove the working directory. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. What is a parser configuration, and why does it matter?
2. Explain XXE in your own words. What makes it possible?
3. Which four flags make an lxml parser safer?
4. Why is `defusedxml` preferred over hand-set flags?
5. What does `yaml.safe_load` allow, and what does it reject?
6. What is parser differential behavior? Give an example from this lab.
7. Why validate the parsed structure instead of the raw text?
8. Which OWASP Top 10 2025 category covers unsafe deserialization? Which category covers XXE?

## References

- [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [defusedxml Documentation](https://defusedxml.readthedocs.io/en/latest/) — defusedxml contributors. Accessed 2026-11-26.
- [lxml Documentation: XMLParser](https://lxml.de/api/lxml.etree.XMLParser-class.html) — lxml contributors. Accessed 2026-11-26.
- [PyYAML Documentation: yaml.safe_load](https://pyyaml.org/wiki/PyYAMLDocumentation) — PyYAML contributors. Accessed 2026-11-26.
- [W3C: Extensible Markup Language XML 1.0](https://www.w3.org/TR/xml/) — W3C. Accessed 2026-11-26.
- [OWASP Top 10 2025: A08 Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Accessed 2026-11-26.
