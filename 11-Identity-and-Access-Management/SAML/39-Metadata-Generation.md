---
title: SAML Metadata Generation
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - metadata
  - entity-descriptor
  - key-descriptor
  - python3-saml
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Metadata Generation

> [!info]+ Key idea
>
> SAML metadata is the XML document that publishes an entity's identifier, endpoints, and certificates. Generate it with a maintained library, validate it before publication, serve it over a trusted channel, and consume partner metadata with the same care you give to a signing key.

## 1. Introduction: metadata is configuration you can exchange

Before two SAML entities can talk, each must know the other's entity ID, endpoint URLs, bindings, and public certificates. Writing these values by hand in two places is error-prone. SAML metadata solves the problem by defining a standard XML format that each entity publishes and the other imports.

Metadata is more than convenience. It is the trust anchor for SAML signatures. The IdP signing certificate usually arrives inside IdP metadata, and the SP certificate arrives inside SP metadata. If an attacker can replace a metadata document, they can replace the key used to verify assertions. Metadata generation and distribution are therefore security operations, not paperwork.

> [!warning]+ Metadata integrity is part of signature trust
>
> A correctly verified signature over a certificate the attacker supplied is not security. Deliver metadata over HTTPS, verify the source, and consider signing the metadata document itself. See [[33-Certificate-Management]] and [[10-Metadata-Exchange]].

The examples use synthetic identifiers such as `https://sp.lab.example.test/metadata` and the local lab from [[38-Local-IdP-SP-Setup]].

## 2. The structure of an entity descriptor

The root element of a metadata document is `<md:EntityDescriptor>`. It carries an `entityID` attribute that uniquely names the entity. Inside it, role descriptors describe what the entity can do.

```xml
<md:EntityDescriptor
    xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
    xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
    entityID="https://sp.lab.example.test/metadata"
    validUntil="2027-11-27T00:00:00Z"
    cacheDuration="PT604800S">

  <md:SPSSODescriptor
      protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">

    <md:KeyDescriptor use="signing">
      <ds:KeyInfo>
        <ds:X509Data>
          <ds:X509Certificate>MIIC...</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </md:KeyDescriptor>

    <md:NameIDFormat>
      urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified
    </md:NameIDFormat>

    <md:AssertionConsumerService
        Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
        Location="https://sp.lab.example.test/acs"
        index="0" isDefault="true" />

    <md:SingleLogoutService
        Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
        Location="https://sp.lab.example.test/sls" />
  </md:SPSSODescriptor>
</md:EntityDescriptor>
```

The important pieces are:

- `entityID`: a globally unique identifier, usually a URL that is used as a name and not fetched.
- `validUntil` and `cacheDuration`: freshness information for consumers.
- `<md:KeyDescriptor use="signing">` and `<md:KeyDescriptor use="encryption">`: the public certificates for each role.
- `<md:NameIDFormat>`: the identifier formats the entity accepts.
- `<md:AssertionConsumerService>`: the SP endpoint that receives responses, with a binding URI and an index.
- `<md:SingleLogoutService>`: the logout endpoint and binding.
- An IdP uses `<md:IDPSSODescriptor>` with `<md:SingleSignOnService>` instead of the SP elements.

Binding URIs are exact strings defined by the SAML Bindings specification. Common ones are HTTP-Redirect, HTTP-POST, HTTP-Artifact, and SOAP. A typo in a binding URI breaks discovery, because consumers match on the exact value. See [[06-Binding-Protocol-Profile]].

## 3. Generating SP metadata with python3-saml

The toolkit builds metadata from the SP settings and can validate it before publication. This is safer than hand-writing XML.

```python
from flask import Flask, Response
from onelogin.saml2.auth import OneLogin_Saml2_Auth
from onelogin.saml2.settings import OneLogin_Saml2_Settings

app = Flask(__name__)


def prepare_request(request):
    """Map a Flask request to the toolkit request dict."""
    return {
        "http_host": request.host,
        "script_name": request.path,
        "get_data": request.args.copy(),
        "post_data": request.form.copy(),
        "https": "on" if request.is_secure else "off",
    }


@app.route("/metadata")
def metadata():
    auth = OneLogin_Saml2_Auth(prepare_request(request))
    saml_settings = auth.get_settings()
    xml = saml_settings.get_sp_metadata()
    errors = saml_settings.validate_metadata(xml)
    if errors:
        app.logger.error("Invalid SP metadata: %s", ", ".join(errors))
        return Response("Metadata configuration error", status=500)
    return Response(xml, mimetype="application/samlmetadata+xml")
```

Purpose: publish validated SP metadata from the toolkit settings. Prerequisites: Flask, python3-saml, a settings directory with the SP certificate, and strict mode. Explanation: `get_sp_metadata()` builds the `EntityDescriptor` from `sp` settings. `validate_metadata()` checks the result against the toolkit's rules. Errors are logged privately and produce a 500 response. Expected output: an XML document with the SP entity ID, ACS endpoint, and signing certificate. Error handling: never publish invalid metadata; fix the settings instead. Security considerations: do not expose debugging output to the browser. Limitations: illustrative and `NOT_TESTED` here. Testing: fetch the endpoint and compare the entity ID and endpoints with the settings file.

To sign the metadata document, set `signMetadata` to true or provide a separate metadata key and certificate name. A separate metadata key is preferable so that an operational key compromise does not automatically compromise the metadata signing key. See [[33-Certificate-Management]].

## 4. Generating IdP metadata with pysaml2

The pysaml2 example IdP builds its metadata from the IdP configuration. The general pattern is to create an entity from the configuration and serialise its metadata descriptor. Consult the official pysaml2 documentation and the `example/idp2` files for the exact functions and configuration keys, because they differ across versions. Do not guess API names.

The resulting document should contain:

- The IdP entity ID.
- One or more `<md:SingleSignOnService>` endpoints with their bindings.
- Optional `<md:SingleLogoutService>` endpoints.
- A signing `<md:KeyDescriptor>` holding the public half of the key used to sign responses.
- Optional encryption `<md:KeyDescriptor>` if the SP sends encrypted requests or NameIDs.
- `<md:NameIDFormat>` values the IdP can issue.

Verify the generated file by checking that the certificate fingerprint equals the fingerprint of the local signing certificate. A mismatch means the IdP would sign with a key the SP does not trust.

```bash
# Compare the certificate in metadata with the local signing certificate.
openssl x509 -in idp/certs/idp-signing.crt -noout -fingerprint -sha256

# Extract and fingerprint the first certificate found in the metadata file.
python3 - <<'PY'
import base64
from defusedxml.ElementTree import parse
from cryptography import x509
from cryptography.hazmat.primitives import hashes

root = parse("idp/metadata/idp-metadata.xml").getroot()
ns = {"ds": "http://www.w3.org/2000/09/xmldsig#"}
node = root.find(".//ds:X509Certificate", ns)
if node is None:
    raise SystemExit("No certificate in metadata")
cert = x509.load_der_x509_certificate(base64.b64decode(node.text))
print(cert.fingerprint(hashes.SHA256()).hex().upper())
PY
```

Purpose: confirm that the published certificate matches the key that signs responses. Prerequisites: OpenSSL and the `cryptography` package. Explanation: the XML element holds a base64-encoded DER certificate. The script decodes it, loads it with `cryptography`, and prints its SHA-256 fingerprint. Expected output format: two hexadecimal fingerprints that are equal. Error handling: a parse error means the metadata is malformed. Security considerations: use only the local lab metadata. Limitations: illustrative and `NOT_TESTED` here. Testing: change the certificate in a copy of the metadata and confirm the fingerprints differ.

## 5. Time fields in metadata

`validUntil` marks the instant after which the metadata must not be used. `cacheDuration` says how long a consumer may keep a cached copy before refreshing. Both use the XML Schema dateTime format.

For a lab, a long `validUntil` avoids constant renewal. In production, choose a value that forces regular refresh, because stale metadata keeps retired certificates trusted. The python3-saml settings support `metadataValidUntil` and `metadataCacheDuration` for the SP document. Consumers that ignore these fields can continue trusting an old key after a rollover.

> [!note]+ A metadata URL is a trust decision
>
> The python3-saml metadata parser does not validate the URL it is given. If an untrusted user can supply the URL, an attacker can point the parser at an internal service, creating server-side request forgery. Allowlist the URL, fetch over HTTPS, and set a timeout. See [[10-Metadata-Exchange]].

## 6. Publishing and consuming metadata

A metadata endpoint should:

- Serve a stable URL over HTTPS.
- Use the `application/samlmetadata+xml` content type.
- Return a complete entity descriptor or a well-defined entities descriptor for an aggregate.
- Keep entity IDs, endpoints, and certificates consistent with the application configuration.
- Change only through a reviewed configuration change.

A consumer should:

- Fetch only from an allowlisted source.
- Select the correct entity when the document contains many entities, using the expected entity ID.
- Validate the document structure and time fields.
- Verify a metadata signature when the federation provides one.
- Compare imported certificates with an out-of-band fingerprint for high-assurance federations.

```mermaid
flowchart TD
  A["Configure entity ID endpoints and keys"] --> B["Generate metadata with library"]
  B --> C["Validate metadata locally"]
  C --> D["Sign metadata if required"]
  D --> E["Publish over HTTPS"]
  E --> F["Partner fetches from allowlisted URL"]
  F --> G["Select entity by entityID"]
  G --> H["Validate structure and time"]
  H --> I["Import signing certificate"]
```

The diagram shows that generation is only the first half. Validation, signed delivery, and careful consumption complete the trust chain.

## 7. Security analysis

### 7.1 Assets and trust boundaries

The assets are the entity identifiers, endpoint URLs, and public certificates. The trust boundary is the metadata publication channel. An attacker who changes metadata can redirect assertions to their own endpoint or substitute a signing certificate.

### 7.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Certificate substitution | Modified metadata replaces signing key | HTTPS, signed metadata, fingerprint check |
| Stale trust | Consumer ignores validUntil | Enforce time fields, refresh on schedule |
| Server-side request forgery | Untrusted metadata URL | Allowlist URLs, timeout, HTTPS only |
| Entity confusion | Aggregate contains many entities | Select by exact entity ID |
| Binding mismatch | Typo in binding URI | Validate with toolkit, review output |
| Private key exposure | Private key pasted into metadata | Publish only public certificate bytes |

### 7.3 Residual risk

Metadata protection depends on the channel and the federation's operational discipline. A signed metadata document is stronger, but only if the metadata signing key is protected separately from the operational keys.

## 8. Common mistakes and misconceptions

- Hand-writing metadata instead of generating and validating it.
- Publishing a private key or a PEM header inside `<ds:X509Certificate>`.
- Treating an entity ID as a URL that must return content.
- Omitting `validUntil` so stale metadata never expires.
- Fetching metadata from a user-supplied URL.
- Copying a certificate from one environment into another without checking the fingerprint.
- Using inconsistent endpoint URLs between metadata and application settings.
- Forgetting to regenerate metadata after a certificate rollover.

## 9. Relation to other topics

- [[05-Metadata]] introduces the metadata standard.
- [[10-Metadata-Exchange]] covers the exchange process in detail.
- [[11-Signing-and-Encryption-Certificates]] explains the two key descriptors.
- [[33-Certificate-Management]] covers certificate generation and rollover.
- [[40-SP-Configuration]] and [[41-IdP-Configuration]] consume the generated metadata.
- [[Metadata-Exchange-Lab]] gives a hands-on exercise.

## 10. Summary

Generate SAML metadata with a maintained library and validate it before publication. Include the exact entity ID, endpoints with correct binding URIs, and separate signing and encryption certificates. Publish over HTTPS with freshness fields, and consume partner metadata from allowlisted sources with signature and fingerprint checks. Metadata is a trust anchor, so treat changes to it with the same care as key rotation.


## 8. Metadata and the deployment pipeline

Treat metadata as a build artifact. Generate it from the same settings that the running application uses, validate it in a pipeline, and publish it only if validation passes. A hand-edited XML file that drifts from the settings is a common cause of federation outages. If the pipeline cannot generate metadata, the configuration is wrong and the deployment should stop.

Sign metadata in production when the federation supports it. A separate metadata signing key should be stored with stricter controls than the operational signing key, because it authenticates the distribution of the other keys. Consumers must know the metadata signing key in advance; a signed document from an unknown key is not useful. Record the trusted metadata signing certificate in the same inventory as the operational certificates.

Aggregates deserve special handling. A federation may publish one document containing many entity descriptors. The consumer must select the intended entity by exact entity ID and ignore the rest. Accepting the first entity in an aggregate is unsafe, because an attacker who can reorder the document can choose which entity the consumer trusts. The python3-saml metadata parser accepts an `entity_id` parameter for this purpose.

Caching policy affects both availability and security. A short cache duration causes frequent fetches and depends on the metadata endpoint. A long duration leaves stale certificates trusted after a rollover. Choose a duration that is short relative to the rotation schedule and long enough to survive a brief outage. Enforce `validUntil` regardless of the cache setting; an expired document must not be used.

## 9. Validating signed metadata

When consuming signed metadata, verify the signature with the trusted metadata signing key before reading any entity descriptor or certificate. This ordering matters as much as it does for assertions. A consumer that extracts certificates first and verifies later has already loaded attacker-controlled keys into its trust store.

Use a library that performs signature verification and structural parsing together. Do not verify the signature in one script and parse the document in another, because the two may resolve nodes differently. Check the reference URI and transforms if the library exposes them, and reject external references. The W3C XML Signature Best Practices apply here just as they do to assertion signatures.

After verification, confirm that the document is still within its validity period and that the selected entity ID is the one expected. Copy the signing certificate into the configuration or trust store, record its fingerprint in the inventory, and note the source and time of the update. These records make later incidents traceable.

## 10. Practical review checklist

1. Confirm metadata is generated, not hand-written.
2. Confirm the validator reports no errors.
3. Confirm the entity ID matches the application configuration exactly.
4. Confirm endpoint URLs and binding URIs match the endpoints actually served.
5. Confirm signing and encryption certificates are separate and correctly marked.
6. Confirm private keys and PEM markers are absent from the XML.
7. Confirm `validUntil` and `cacheDuration` are present and appropriate.
8. Confirm the publication channel is HTTPS and the source is allowlisted.
9. Confirm consumers select entities by exact entity ID.
10. Confirm signature verification happens before certificate extraction when metadata is signed.

Run the checklist after generation and again after import. The two sides are independent: valid metadata published incorrectly is just as useless as invalid metadata published correctly.

## 11. Common errors after a rollover

After a key rollover, the most frequent problem is stale metadata at one partner. The IdP publishes a new certificate, but the SP still holds the old document. Signatures fail until the SP refreshes. A second problem is the reverse: the SP refreshes but the IdP has already removed the old certificate before all partners updated. An overlap window prevents both.

A third problem is a mismatch between the certificate used for signing and the one marked with `use="signing"` in metadata. Some IdPs publish one certificate for both roles. If the SP imports only the encryption descriptor, it will use the wrong key. Check the `use` attribute explicitly during import.

Finally, remember that metadata is not a secret. It can be published freely, but its integrity must be protected. Confidentiality is not the goal; tamper evidence is. This distinction helps when deciding where to host a metadata endpoint and who may read it.


## 12. Metadata in a multi-environment setup

A typical organisation runs development, test, and production federations. Each needs its own entity IDs, certificates, and metadata. Reusing a production entity ID in a test environment is tempting because it simplifies configuration, but it creates confusion and can cause a test message to be accepted in production if the environments ever share a trust anchor. Give each environment a distinct identifier, such as `sp.lab.example.test` versus `sp.example.test`, and keep the keys separate.

Store metadata documents with names that include the environment and the generation date. A file called `idp-metadata-prod-2026-11-27.xml` is easier to audit than `metadata-final.xml`. Record the source URL, the person or process that fetched it, and the fingerprint of the signing certificate it contains. These details turn a future incident into a short investigation instead of a long search.

When promoting a configuration from test to production, regenerate metadata rather than copying it. The generation step applies the production settings and validates the result. A copied document may contain test endpoints or test certificates that happen to look plausible. This is one of the few places where a fresh build is safer than a reuse.

## 13. Metadata and federation governance

Metadata is the technical record of a federation agreement. Governance processes decide who may change it, how changes are approved, and how partners are notified. The technical controls described here enforce those decisions but cannot replace them. An organisation that lets any administrator edit metadata has a governance problem that no XML signature will fix.

Define roles. The IdP operator owns its metadata and the signing key it publishes. The SP operator owns its metadata and imports the IdP's document. A federation administrator may publish an aggregate and sign it. Each role needs a clear approval path for key rotation and endpoint changes. Record the path in the runbook so an emergency rotation does not become an ad hoc process.

Review metadata on a schedule, even when nothing appears broken. Compare the published document with the running configuration and the inventory. Look for expired documents, retired certificates that were never removed, endpoints that no longer exist, and contacts that are no longer valid. Metadata tends to accumulate stale information because editing it is a low-frequency task.

## 14. Troubleshooting import failures

When a consumer rejects metadata, the error usually names a specific problem. A schema error means an element is missing or misplaced. A validation error from the toolkit may point to a binding URI or an endpoint. A signature error means the metadata signing key is not trusted or the document changed after signing. Read the named field instead of regenerating blindly.

A common import failure occurs when an aggregate contains several entities and the consumer picks the wrong one. Select by exact entity ID. Another occurs when the consumer treats an entity ID as a URL and tries to fetch it; entity IDs are names, not locations. A third occurs when a certificate is pasted with PEM markers or line breaks that the parser does not accept. Compare the raw element content with the certificate file.

After a successful import, confirm the result with a login. Metadata can be structurally valid and semantically wrong: correct XML describing the wrong endpoint. The response will fail the destination check at runtime. [[28-Signature-Validation-Errors]] covers that diagnosis.

## 15. Closing summary

Metadata generation is the mechanical part; metadata trust is the security part. Generate with a library, validate before publishing, include correct endpoints and separate role certificates, publish over a trusted channel with freshness fields, and consume from allowlisted sources with signature and entity selection checks. Treat changes to metadata as changes to the trust configuration, and verify the result with a real login.

## 16. Final verification

Before moving on, confirm five properties of each metadata document. It validates without errors. Its entity ID matches the running application. Its endpoints match the URLs the application actually serves. Its signing certificate fingerprint matches the local key. Its freshness fields are present and sensible. Then import it at the partner, restart or refresh the consumer, and complete a login. Metadata that passes a validator but fails a login is still wrong; the login is the final test.

Record the generation date, source, and fingerprint in the inventory. If the document is signed, record the metadata signing certificate as well. These notes make a later rollover a routine procedure rather than an investigation.

### Further reading path

The OASIS SAML 2.0 Metadata specification defines the elements described here. The python3-saml documentation shows the exact settings keys for generating and signing SP metadata. The pysaml2 documentation explains how its entity configuration produces IdP metadata. Read the specification when a field is unclear and the library documentation when an option name is needed. Do not guess either.

### Final checklist recap

Generate from settings, validate locally, publish over HTTPS, consume from allowlisted sources, select entities by exact identifier, verify signatures before extracting keys, enforce freshness, and record the source and fingerprint of every update. These eight habits cover the practical security of metadata. A federation that follows them can rotate keys and add partners without losing track of what it trusts.

### Closing reminder

A metadata document is a small XML file with a large security role. It decides which keys an entity trusts and where it sends its messages. Generate it from settings, validate it, protect its delivery, and refresh it on a schedule. A federation that treats metadata as a casual configuration file will eventually trust a key it should have retired.

### Final checklist expansion

When reviewing a generated document, also confirm that the contact information is accurate, that the organization name is correct, and that the `protocolSupportEnumeration` contains the SAML 2.0 protocol URI. These fields are not security controls in themselves, but incorrect values indicate that the generation settings were not reviewed. A metadata document is a public statement about an entity; it should describe the entity accurately in every field.

Keep a copy of each published version with its generation date. If an incident reveals that a wrong certificate was published for a period, the archived documents tell you exactly when the error was introduced and which partners were affected. Versioned metadata is cheap to store and invaluable during an investigation.
## References

- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [pysaml2 project](https://github.com/IdentityPython/pysaml2) — IdentityPython. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
