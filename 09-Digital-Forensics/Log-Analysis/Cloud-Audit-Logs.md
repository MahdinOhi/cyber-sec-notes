---
title: Cloud Audit Logs
aliases:
  - Cloud Provider Audit Logs
  - Cloud Control Plane Logs
tags:
  - digital-forensics
  - log-analysis
  - cloud
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Cloud Audit Logs

> [!info]+ Key idea
>
> Cloud audit logs record control plane actions such as sign ins, role changes, and resource creation. They show which identity called which application programming interface. They depend on provider configuration and retention.

## 1. Fundamentals

### What cloud audit logs are

A cloud provider operates a control plane that manages accounts, identities, and resources. An audit log records calls to that control plane. A call may create a virtual machine, change a permission, or read a secret. The log records the caller identity, the action, the target resource, the time, and the result.

Major providers use different names. Amazon Web Services uses CloudTrail. Microsoft Azure uses activity logs and diagnostic settings. Google Cloud uses Cloud Audit Logs. Each service has its own structure. An investigator must read the provider documentation for the service in the case.

Cloud audit logs differ from host logs. A host log records what an operating system saw. A cloud audit log records what the provider saw. The provider may be the only independent witness when an attacker controls the host.

### Why cloud audit logs matter

Cloud attacks often target identity. An attacker who obtains credentials can create users, grant roles, and launch resources. Each action appears in the control plane. The audit log may show the first malicious action even when the host evidence is gone.

Cloud audit logs also support scope. A role change may affect many resources. A new access key may be used from an unusual location. A snapshot may be shared with another account. These actions have consequences beyond one host.

### Terminology

The control plane manages resources. The data plane handles workload traffic. An identity is an account, a user, a role, or a service principal. An application programming interface call, abbreviated API call, is a request to a service. A resource identifier names an object. A region is a geographic area. A tenant or account is the boundary for a customer. A management event records a control plane action. A data event records access to data.

### A simple example

```json
{
  "time": "2026-11-27T09:14:22Z",
  "identity": "svc-deploy",
  "action": "CreateAccessKey",
  "resource": "user:backup",
  "result": "success",
  "source": "198.51.100.7"
}
```

This object says that the identity `svc-deploy` created an access key at 09:14:22 UTC. The result was success. The source address is `198.51.100.7`. The observation is a provider record. It does not prove that a person made the call. A script using a stolen key produces the same record.

> [!warning]+ Retention is short
>
> Cloud audit logs often have short default retention. Export them to durable storage at the start of an investigation. Record the export time and the retention setting.

### Common attack patterns in audit logs

Several patterns appear in cloud intrusions. A new access key followed by API calls from a new address suggests stolen credentials. A role attached to an identity suggests privilege escalation. A trail disabled or deleted suggests anti-forensics. A storage bucket shared with another account suggests data staging. A new virtual machine in an unused region suggests resource abuse.

Each pattern is a lead. A deployment pipeline may produce the same actions. Check change records and ask the owner. Keep the raw record with each lead.

### Identity classification

Classify identities as human, service, or assumed role. A human identity usually has a sign in event nearby. A service identity usually acts from a known host or range. An assumed role carries a source identity. An identity used outside its normal pattern deserves review. Document the classification in the case notes.

### Historical background

Early cloud providers offered limited logging. Compliance needs drove richer audit services. Modern providers offer management events, data events, and network logs. Coverage varies by service and by plan. An investigator must know what was enabled.

## 2. Technical Internals

### Data events in detail

A data event records access to data rather than control plane changes. Examples include reading an object from storage, invoking a function, or querying a database. These events are often disabled because they generate large volumes. An investigator who needs to prove data access must confirm that they were enabled. A management event that shows a bucket policy change does not show which objects were read.

When data events are available, group by principal and by object. A single principal reading thousands of objects is a lead. Compare with normal application behavior. Some services read many objects as part of normal operation. Ask the owner before concluding.

### Access keys and temporary credentials

A long lived access key appears in an audit record with a key identifier. A temporary credential carries a session identifier and an expiration. A stolen long lived key can be used from anywhere. A temporary credential has a shorter window. An investigator should record the credential type. A key created shortly before suspicious calls is a strong lead.

### Region naming and global services

Providers use region codes such as `us-east-1` or `westeurope`. A global service may record a region value such as `global`. An investigator must include global records. A call to a global identity service may not appear in a regional query. Document the query parameters used for each export.

### Log categories

Management events record control plane actions. They are often enabled by default. Data events record object access, such as reading a file from storage. They are often disabled by default because of volume. Network events record flow information. An investigator who needs data access must check whether data events were enabled.

| Category | Example | Default state | Forensic value |
|---|---|---|---|
| Management event | Create user | Often enabled | High for identity attacks |
| Data event | Read object | Often disabled | High for data theft |
| Network event | Flow record | Varies | Medium |
| Alert event | Security finding | Varies | Medium |

### Provider structures

AWS CloudTrail writes JSON files to a storage bucket. A record has an event time, a user identity, an event name, a resource, a source address, and a response element. Azure activity logs have a caller, an operation name, a target, a time, and a status. Google Cloud Audit Logs have a principal email, a method name, a resource name, and a status.

The field names differ. Build a common schema with these columns: time UTC, provider, account, identity, action, resource, source, result, and raw record. Keep the raw record. A parser may drop a field that later matters.

### Identity types

A human user signs in with a password or a federated identity. A service account or role is used by software. An assumed role is a temporary identity. An access key is a long lived credential. An investigator should classify each identity in the timeline. A human identity used at 03:00 from a new country may be suspicious. A service identity used interactively may be suspicious.

### Regions and collectors

Cloud logs are regional. A global service may write to one region. An investigator must query every relevant region. A log in the wrong region is easy to miss. Record each region queried with the case notes.

### Integrity and immutability

Some providers offer immutable log storage. When enabled, records cannot be deleted within a retention period. This improves reliability. An investigator should ask whether immutability was on. A mutable log bucket may have been altered. Compare with a separate collector.

```mermaid
flowchart TD
  I["Identity calls provider API"] --> C["Control plane records event"]
  C --> D["Provider audit log in region"]
  D --> E["Export to durable storage"]
  D --> F["SIEM collector"]
  E --> X["Parser normalizes schema"]
  F --> X
  X --> T["Correlated timeline"]
```

The diagram shows two destinations. The provider log and the export may differ. The export may be the surviving copy. Collect both.

### Export mechanics and integrity

A provider export is a derived copy. Record the account, region, service, time window, and export time. Hash the exported files. Compare record counts with the provider console if possible. A mismatch may mean a delayed delivery. Keep the export read only. Parse a second copy.

### Multi-region collection

List every region in use by the organization. Query each region for the incident window. A global service may write to a single home region. An attacker may create resources in a region the organization does not normally use. A query limited to the home region misses them. Record every region queried.

### Time and clock accuracy

Provider timestamps are usually UTC. This helps correlation. Keep the original field. Some services report an event time and a delivery time. A delay between them may indicate a backlog. Record both when present. A delay does not prove tampering.

## 3. Forensic Analysis

### Observable evidence

The investigator observes calls with identities, times, and results. Useful patterns include a new access key, a role granted to an unexpected identity, a resource created in an unusual region, a sign in from a new location, and a data read with a large byte count.

A failed call is evidence too. A run of denied calls may show an attacker testing permissions. A successful call after failures may show that a permission was granted. Read the sequence.

### Artifact creation and storage

The provider writes a record when a call is made and logging is enabled. The record goes to a service log. An export copies records to storage. A SIEM copies records to an index. Each step can lose records. Compare counts across copies.

### Recording cloud audit evidence

Record an identifier for each export. Note the provider, the account, the region, the service, the time window, the export time, and the hash of the export. Note the retention setting. Note whether immutable storage was enabled. These fields explain gaps. Keep the record with chain-of-custody material in `02-Chain-of-Custody/`.

### Worked interpretation example

A cloud audit record shows an access key created by the identity `svc-deploy` at 09:14 UTC from `198.51.100.7`. At 09:16 a role with broad permissions is attached to that identity. At 09:20 a virtual machine is created in an unused region. The observations support a chain of provider records. The interpretation is that a compromised identity escalated privileges and created resources. The assumption is that `svc-deploy` was used by the attacker. Check sign in records and ask the owner.

Alternative explanations exist. A deployment script may create keys and roles. A new region may be an approved expansion. The source address may be a corporate proxy. State these alternatives before concluding.

### Recovery method

Identify the accounts and regions in scope. Export audit logs for the incident window. Record the export time and a hash of the export. Parse into a common schema. Normalize time. Group by identity. Look for privilege changes and new credentials. Join source addresses with network evidence.

If logs are missing, check the trail configuration. Check whether the event was a data event that was not enabled. The absence of a cloud audit record does not prove that no call occurred.

### Supported and unsupported conclusions

A record supports the statement that the provider logged a call by an identity. It does not prove that the identity owner made the call. It does not prove that the call was malicious. A service account may run the same action as an attacker.

### Alternative explanations

A new access key may be part of a deployment. A role change may be a planned permission update. A sign in from a new location may be travel. Ask the owner and check change records.

### Sign in logs and federation

Cloud sign in records are a separate source from audit logs. They show interactive authentication. A federated identity provider may hold the real decision. A sign in from a new device or location is a lead. Collect both the cloud sign in log and the identity provider log. A mismatch may show a bypass.

### Resource changes and scope

A single role change can affect many resources. An investigator should list every resource touched by a suspicious identity. A resource identifier is the key. Group records by resource. A new policy on a storage account may expose data. A new network rule may open access. State the scope in the report.

### Reliability and limitations

Cloud audit logs are strong when logging is enabled and exports are durable. They are weak for data events that were not enabled. They depend on provider retention. An attacker with high privileges may disable a trail. Immutable storage helps. A provider log records an API call, not the intent behind it.

### Correlation

Join cloud audit records to identity provider sign in logs. Join to host logs by instance name. Join to network flows by source address. See `[[Event-Correlation]]`. A useful sequence is a sign in, a role change, and a new access key.

## 4. Practical Implementation

### Provider command line export

```bash
# Describe an AWS CloudTrail trail to learn its configuration
aws cloudtrail describe-trails --region us-east-1
```

The command queries trail configuration. It is read only. Expected output is JSON with trail names, storage locations, and logging settings. Interpret it to learn which events were recorded. An investigator needs credentials with permission to read the configuration.

```powershell
# List Azure activity logs for a time window in a lab subscription
Get-AzLog -StartTime (Get-Date '2026-11-27T00:00:00Z') -EndTime (Get-Date '2026-11-28T00:00:00Z') |
    Select-Object -First 20 TimeStamp, Caller, OperationName, Status
```

`Get-AzLog` reads activity logs. `Select-Object` chooses fields. Expected output is a table. It requires an authenticated session with read rights.

### Python parsing of cloud audit JSON

```python
import csv
import json
from datetime import datetime, timezone


FIELDS = ['time_utc', 'provider', 'identity', 'action',
          'resource', 'source', 'result', 'raw']


def normalize(record, provider):
    raw = json.dumps(record, sort_keys=True)
    if provider == 'aws':
        time_value = record.get('eventTime', '')
        identity = record.get('userIdentity', {}).get('arn', '')
        action = record.get('eventName', '')
        source = record.get('sourceIPAddress', '')
        result = record.get('errorCode', '') or 'success'
        resource = ','.join(
            item.get('ARN', '') for item in record.get('resources', []))
    else:
        time_value = record.get('time', record.get('TimeGenerated', ''))
        identity = record.get('identity', record.get('Caller', ''))
        action = record.get('action', record.get('OperationName', ''))
        source = record.get('source', record.get('CallerIpAddress', ''))
        result = record.get('result', record.get('Status', ''))
        resource = record.get('resource', record.get('TargetResource', ''))
    try:
        stamp = datetime.fromisoformat(
            str(time_value).replace('Z', '+00:00')).astimezone(
            timezone.utc).isoformat()
    except ValueError:
        stamp = ''
    return {
        'time_utc': stamp, 'provider': provider, 'identity': identity,
        'action': action, 'resource': resource, 'source': source,
        'result': result, 'raw': raw,
    }


def build_csv(paths, provider, output_path):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                line = line.strip()
                if not line:
                    continue
                try:
                    record = json.loads(line)
                except json.JSONDecodeError:
                    continue
                rows.append(normalize(record, provider))
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=FIELDS)
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    print(f'Wrote {build_csv(["audit.jsonl"], "aws", "cloud_timeline.csv")} rows')
```

Objective: normalize cloud audit records from different providers into one CSV. Dependencies: Python 3 standard library. Installation: none. Structure: `normalize` maps provider fields to a common schema. `build_csv` reads JSON Lines and writes CSV. Execution: export records to JSON Lines in a working directory and run the script. Expected output: a row count. Interpretation: an empty time means a parse failure. The `raw` column preserves the original record. Limitations: providers add fields over time. Extend the mapping after reading a sample. Validation status: NOT_TESTED.

### Grouping by identity and source

```python
from collections import defaultdict

def actions_by_identity(rows):
    result = defaultdict(list)
    for row in rows:
        result[row['identity']].append(row['action'])
    return dict(result)


def new_sources(rows, known):
    seen = set()
    for row in rows:
        seen.add(row['source'])
    return seen - set(known)
```

`actions_by_identity` groups actions. `new_sources` returns addresses not in a known list. `defaultdict` avoids a key check. A new source is a lead. It may be a new office or a travel event. Verify before calling it malicious. Validation status: NOT_TESTED.

### Finding privileged actions

```python
PRIVILEGED = ('CreateUser', 'CreateAccessKey', 'AttachRolePolicy',
              'PutUserPolicy', 'AssumeRole', 'DeleteTrail')

def privileged_actions(rows):
    return [r for r in rows if r['action'] in PRIVILEGED]
```

The function selects high value actions. Extend the list for the provider in the case. A match is a lead. Read the raw record for context. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps the raw record inside each row. Index the output. Keep source exports separate.

## 5. Advanced Topics

### Multi-account and multi-cloud cases

An attacker may move between accounts. An investigator must query every account in scope. Record each account identifier. A role assumed from another account names the source. Preserve that field. A multi-cloud case needs a common schema more than ever.

### Data events and exfiltration

Management events do not show object reads. To study data theft, collect data events. They are often off by default. Ask for the configuration. A large read from a storage bucket may show exfiltration. Join with network evidence.

### Anti-forensic indicators

Indicators include a trail disabled, a bucket deleted, an access key created before the deletion, and a gap in exported records. An attacker with high privileges may alter logs. Immutable storage and a separate collector reduce this risk. See `[[Log-Tampering-Indicators]]`.

### Attack path reconstruction

A cloud attack often follows steps. Credentials are obtained. A sign in occurs. A privilege is added. A new credential is created. Resources are changed. Data is accessed. Evidence may be removed. An investigator should place each observed record on this path. Mark steps with no record as unknown. Do not fill gaps with assumptions. See `[[Incident-Reconstruction]]`.

### Automation and alerting

Alert on new access keys, policy changes, and log configuration changes. Keep rules versioned. A legitimate deployment produces the same actions. Combine with change records. A high number of alerts without context leads to fatigue. Track alerts by identity and by source. A quiet account that suddenly acts deserves review.

### Evidence from deleted resources

An attacker may delete the trail bucket and the resources. Audit records exported before deletion survive. A provider may keep a record of the deletion itself. Ask for provider support records if the audit log is gone. Document what was requested and what was returned. Absence of a record does not prove absence of an action.

### Research and validation

Provider services change. Read the current documentation for each service in the case. Test the parser on exported samples. Record field mappings and validation results. An unvalidated mapping may drop the identity field. Label output as preliminary until checked.

## Common mistakes to avoid

Do not query only one region. Do not assume data events were enabled. Do not treat a service identity as a person. Do not ignore failed calls. Do not export logs without recording the export time. Do not delete the raw record during normalization.

## Summary

Cloud audit logs record control plane calls by identities. Providers differ in field names and defaults. Check configuration and retention first. Export records from every region, normalize into a common schema, and group by identity. Join with identity and network evidence. Treat a service identity as software, not a person. Absence of a cloud audit record does not prove that no call occurred.

### Practical checks before reporting

A cloud finding needs five checks. First, confirm that the log type was enabled. A management event is often on by default. A data event often is not. Second, confirm that every relevant region and the global scope were queried. A resource created in an unused region is invisible to a home region query. Third, confirm that the identity type is understood. A service principal acts as software, not as a person. Fourth, confirm whether immutable storage protected the records. A mutable bucket may have been altered. Fifth, confirm that the export was requested early enough to beat retention.

Record the result of each check in the case notes. A reader should see the limits of the export. A gap that matches the configuration is a limitation. A gap that contradicts it needs explanation.

### Derived cloud timelines

A normalized cloud timeline is derived evidence. Keep the provider, account, region, and raw record in every row. A parser that maps fields to a common schema loses provider detail. The raw record preserves it. Record the parser version and the field mapping. Test the mapping on a sample from each provider in the case. A mapping validated for one provider may misread another.

### Cloud identity caveats

An identity record names a principal, not a person. A human may use a role. A service principal may be used by a stolen key. A federated sign in may hide the original user behind a session assertion. An investigator should join identity provider logs with cloud audit logs before attributing an action. A conclusion that stops at the principal name is usually the right level of certainty.

### Retention and provider requests

Provider retention is short and configurable. Request logs at the start of the case. Record the request ticket and the delivery time. A delivery delay does not prove tampering. It may reflect a large query. A cloud provider may keep audit records beyond the console window. Ask for them explicitly. Document what was requested and what was returned. Absence of a record does not prove absence of an action.

### Reporting cloud findings

A cloud finding should name the provider, account, region, identity, action, resource, and result. It should state whether the log type was enabled. It should state whether immutable storage was active. It should list a benign explanation such as a deployment. A control plane record supports a statement about an API call. It does not identify the person who caused the call.

When a role or policy changed, describe the effect on resources. A broad role may affect an entire account. A narrow role may affect one service. Scope is as important as the action itself. List every resource in the finding. A reader needs to know what the change made possible.

Keep the export request ticket in the report. It shows when logs were requested and what was delivered. A delayed delivery is common. It is not proof of tampering. A gap that matches retention is a limitation.

A multi account investigation needs one inventory row per account and region. Record the query used for each export. A query that omits a region leaves a blind spot.

A final reminder about scope. A cloud audit record names one account and one region. An organization may operate many accounts. A finding that covers one account does not cover the whole tenant. Record every account identifier in the case inventory. A suspicious identity in one account may also have acted in another. Query each account with the same time window and the same action filter before writing a scope statement.

An investigator should also record the provider service name for each record. A cloud account writes different log shapes for identity, storage, compute, and network services. A single normalizer rarely fits all of them. Keep the service name in every timeline row and validate the field mapping per service. A mapping that works for an identity log may drop the resource field in a storage log. Label unvalidated output as preliminary.

A final integrity reminder: a hash supports the integrity of an export. It does not prove that the provider recorded an event correctly. State that limit in the report. Keep the export request identifier with the evidence inventory so another analyst can repeat the query.

## References

- [AWS CloudTrail user guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/) — Amazon Web Services. Accessed 2026-11-27.
- [Azure activity log documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-logs-overview) — Microsoft. Accessed 2026-11-27.
- [Google Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit) — Google. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python json module documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
