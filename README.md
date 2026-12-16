<div align="center">

# 🛡️ AWS Security Monitoring & Automated Threat Detection with EventBridge

### CloudTrail Audit Logging · Event-Driven Detection · IAM Monitoring · Multi-Region Security

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900?logo=amazonaws&logoColor=white)
![Security](https://img.shields.io/badge/Security-Detection%20Engineering-2563EB)
![Automation](https://img.shields.io/badge/Automation-EventBridge-9333EA)
![Status](https://img.shields.io/badge/Lab-Completed-16A34A)

</div>

![Project cover](assets/project-cover.svg)

**Project outcome:** I built and tested a multi-region AWS monitoring pipeline using CloudTrail, EventBridge and SNS to detect potentially risky security group changes and IAM access key creation. Three distinct email alerts demonstrated end-to-end detection, including the cross-region IAM Secret Mission.

**Author:** Kelvin Westbrook II · **Regions:** `us-west-1`, `us-east-1` · **Completed:** December 2026

**Evidence:** [Architecture](architecture/aws-eventbridge-architecture.svg) · [Screenshot index](screenshots/README.md) · [Redacted video demonstration](demos/07-cloudtrail-iam-event-analysis-redacted.mp4)

> **Screenshot evidence:** 27 redacted PNG screenshots are displayed inline beneath the corresponding implementation steps. A redacted MP4 demonstration is linked in Step 2.

## Table of contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [Results at a glance](#results-at-a-glance)
- [Implementation and evidence](#implementation-and-evidence)
- [Troubleshooting and lessons learned](#troubleshooting-and-lessons-learned)
- [Security analysis and limitations](#security-analysis-and-limitations)
- [Skills demonstrated](#skills-demonstrated)
- [Project reflection](#project-reflection)
- [References and attribution](#references-and-attribution)

## Project overview

This guided NextWork project explores how cloud audit records become actionable, near-real-time security notifications. I configured and tested two event patterns, investigated API metadata, and addressed AWS regional routing and permission errors. Testing was performed in my own controlled lab, not against third-party systems.

## Architecture

![Multi-region EventBridge architecture](architecture/aws-eventbridge-architecture.svg)

| Service | Purpose |
| --- | --- |
| CloudTrail | Record supported management events and deliver audit logs |
| Amazon S3 | Store CloudTrail logs |
| EventBridge | Match selected API events and forward IAM events across regions |
| SNS | Deliver alert emails to a confirmed subscriber |
| IAM | Restrict service-role trust and permissions |
| EC2 security groups | Controlled network configuration test |
| CloudShell / AWS CLI | Configuration, verification, troubleshooting and cleanup |

## Results at a glance

| Observation | Result |
| --- | --- |
| CloudTrail logging | IsLogging: true; S3 log delivery verified |
| Detection patterns | 2 API event types |
| EventBridge rules | 3 across 2 regions (including relay) |
| Security group alert tests | 2 distinct emails |
| IAM access key alert | 1 successful email |
| Test key cleanup | AccessKeyMetadata: [] |
| Reported billing after cleanup | $0.00 at time of review |

## Implementation and evidence

### 1. Set up CloudTrail audit logging

I used the AWS CLI already installed in CloudShell, verified my IAM identity and region, created a dedicated S3 log bucket, configured its CloudTrail resource policy, and created `security-monitor-trail`. After resolving a missing `cloudtrail:CreateTrail` permission, I started logging and verified `IsLogging: true` and delivery of compressed log files to S3.

**AWS CLI version, identity check and selected region.**

![AWS CLI version, identity check and selected region.](screenshots/01-aws-cli-verification.png)

**Created the dedicated audit-log bucket.**

![Created the dedicated audit-log bucket.](screenshots/02-s3-bucket-creation.png)

**CloudTrail service permissions for bucket ACL checks and log delivery.**

![CloudTrail service permissions for bucket ACL checks and log delivery.](screenshots/03-cloudtrail-s3-bucket-policy.png)

**Resolved the initial access-denied error and confirmed active logging.**

![Resolved the initial access-denied error and confirmed active logging.](screenshots/04-cloudtrail-logging-verification.png)

**Verified a compressed CloudTrail log object reached S3.**

![Verified a compressed CloudTrail log object reached S3.](screenshots/05-cloudtrail-s3-log-delivery.png)

**Why this matters:** The bucket policy permits the CloudTrail service to check the bucket ACL and deliver logs to the designated account prefix, with a source-trail ARN condition. The IAM identity policy is a separate authorization layer: it controls whether the lab user can create and manage the trail. The `IsLogging` status confirms logging is enabled; the S3 object listing independently confirms actual log delivery.

### 2. Investigate CloudTrail event history

I queried management events using `lookup-events` and investigated my own `CreateBucket` activity. The fields `eventName`, `userIdentity`, `sourceIPAddress`, and `eventTime` answer what happened, who initiated it, where it originated, and when it occurred.

**Recent CloudTrail API activity.**

![Recent CloudTrail API activity.](screenshots/06-cloudtrail-event-history.png)

**Successful CreateBucket event and its structured metadata.**

![Successful CreateBucket event and its structured metadata.](screenshots/08-cloudtrail-create-bucket-event.png)

**Video demonstration:** [Watch the redacted CloudTrail IAM event analysis (MP4)](demos/07-cloudtrail-iam-event-analysis-redacted.mp4). The short video demonstrates querying and inspecting a CloudTrail event.

**How I interpreted the audit evidence:** The `CreateBucket` record identifies the S3 management action, the caller, the UTC timestamp, and the request origin. The `readOnly: false` field distinguishes this write operation from read-only activity such as `GetBucketAcl`. This is the same kind of structured metadata used in EventBridge event patterns.

### 3. Build the automated alert pipeline

I created the `security-alerts` SNS topic, confirmed an email subscription and added an EventBridge publishing statement while retaining the topic's original policy. I created `sg-change-alert` on the default EventBridge bus, attached the SNS target and verified the enabled rule and zero failed target entries.

**Confirmed SNS subscription after correcting the email parameter.**

![Confirmed SNS subscription after correcting the email parameter.](screenshots/09-sns-topic-subscription.png)

**SNS subscription confirmation.**

![SNS subscription confirmation.](screenshots/10-sns-email-confirmation.png)

**Configured EventBridge publishing permission.**

![Configured EventBridge publishing permission.](screenshots/11a-sns-eventbridge-publishing-policy.png)

**Verified the applied SNS topic policy.**

![Verified the applied SNS topic policy.](screenshots/11b-sns-eventbridge-publishing-policy.png)

**Verified the event pattern and SNS target.**

![Verified the event pattern and SNS target.](screenshots/12-eventbridge-rule-and-target-verification.png)

**Security group event pattern:**

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {"eventName": ["AuthorizeSecurityGroupIngress"]}
}
```

**Why this configuration works:** EventBridge evaluates the event source, detail type and API name on the default bus. SNS is the notification destination, not the detection engine. The topic policy authorizes EventBridge to publish, and the confirmed email subscription enables delivery. A successful target attachment verifies configuration, while the later email tests verify the actual delivery path.

### 4. Simulate and investigate a security group change

I created a dedicated test security group and added an inbound TCP/22 rule from `0.0.0.0/0` as a controlled configuration test, without attaching the group to a server. The first email arrived while the rule was `ENABLED`. I revoked the test rule, updated the EventBridge state, repeated the test, received a distinct second email, and revoked the rule again. The expanded state also supports matching read-only management events; my event pattern still matched only inbound-rule additions.

**Successful test addition of unrestricted inbound SSH.**

![Successful test addition of unrestricted inbound SSH.](screenshots/13-security-group-misconfiguration.png)

**First matching alert email (redacted excerpts).**

<img src="screenshots/14-sns-security-alert-email.png" alt="First matching alert email (redacted excerpts)." width="620" />

**Revoked the initial rule and verified the expanded EventBridge state.**

![Revoked the initial rule and verified the expanded EventBridge state.](screenshots/15-eventbridge-updated-rule-state.png)

**Second distinct alert after updating the rule state (redacted excerpts).**

<img src="screenshots/16-eventbridge-second-security-alert.png" alt="Second distinct alert after updating the rule state (redacted excerpts)." width="620" />

**Alert investigation:** Both network alert emails contained `AuthorizeSecurityGroupIngress`, the EC2 service source, TCP port 22, and the IPv4 CIDR `0.0.0.0/0`. These fields identify an overly permissive inbound SSH rule in the test group. The matching rule itself is broader: it detects inbound-rule additions regardless of port or CIDR. I revoked the test ingress manually; the pipeline did not automatically block it.

**EventBridge state lesson:** The standard `ENABLED` state already matched this write operation. `ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS` additionally permits read-only management events to match when an event pattern selects them. This configuration change expands eligible events, not the event names specified by the rule.

### 5. Secret Mission — IAM access key detection

I extended the existing CloudTrail trail to multiple regions. Because global IAM events arrive in Northern Virginia while my SNS topic was in Northern California, I created a detection rule in `us-east-1`, forwarded matching events to the existing default bus in `us-west-1` using a scoped IAM execution role, and configured a receiving relay rule to publish to the same SNS topic. The forwarding target was attached successfully (`FailedEntryCount: 0`). After resolving a missing access-key permission and the IAM user's inline-policy size limit, I attached a narrowly scoped customer-managed policy. I created and immediately deleted one test access key without displaying the secret, received the IAM alert and verified that the user had no remaining permanent access keys.

**Verified the multi-region trail configuration and global service events.**

![Verified the multi-region trail configuration and global service events.](screenshots/17-cloudtrail-multi-region-configuration.png)

**Configured the IAM CreateAccessKey detection rule in us-east-1.**

![Configured the IAM CreateAccessKey detection rule in us-east-1.](screenshots/18-iam-access-key-detection-rule.png)

**Configured the receiving rule and existing SNS target in us-west-1.**

![Configured the receiving rule and existing SNS target in us-west-1.](screenshots/19-iam-cross-region-relay-rule.png)

**Created the forwarding role and inline permissions policy.**

![Created the forwarding role and inline permissions policy.](screenshots/20a-iam-cross-region-role-permissions.png)

**Restricted trust to the source EventBridge rule.**

![Restricted trust to the source EventBridge rule.](screenshots/20b-iam-cross-region-role-trust-policy.png)

**Attached the temporary customer-managed access-key policy.**

![Attached the temporary customer-managed access-key policy.](screenshots/21-temporary-iam-policy.png)

**Created and immediately deleted the test key.**

![Created and immediately deleted the test key.](screenshots/22-iam-test-access-key-creation-deletion.png)

**Received a CreateAccessKey email (redacted excerpts).**

<img src="screenshots/23-iam-access-key-security-alert.png" alt="Received a CreateAccessKey email (redacted excerpts)." width="620" />

**Verified AccessKeyMetadata was empty.**

![Verified AccessKeyMetadata was empty.](screenshots/24-iam-access-key-deletion-verification.png)

**IAM event pattern:**

```json
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {"eventName": ["CreateAccessKey"]}
}
```

The rule matches access-key creation attempts; the successful test was confirmed by the email payload and deletion output. The rule is a detection mechanism, not proof of malicious activity.

**Cross-region design:** The source rule in `us-east-1` forwards matching IAM events to the default bus in `us-west-1`; the relay rule there routes them to the original SNS topic. The execution role's trust relationship permits the EventBridge service to assume it with the source rule ARN condition, and its permissions support event forwarding to the destination bus. This avoids duplicating the notification channel. The successful target attachment returned `FailedEntryCount: 0` in the terminal; a separate screenshot of that command was not supplied.

**Credential safety:** The test used a programmatic IAM access key, not a root key. The CLI captured only its identifier in a shell variable, deleted the key immediately, then listed keys to confirm an empty `AccessKeyMetadata` array. The email records the historical creation event; its original Active status does not imply the key remained active after deletion.

### 6. Clean up resources and review billing

I removed targets and deleted all three project rules, deleted the SNS topic and subscription, stopped and deleted the CloudTrail trail, emptied and removed its S3 bucket, and deleted the test security group. I also reported removing the temporary forwarding role and access-key permissions policy. The billing dashboard showed $0.00 at the time of review; delayed charges may still appear. No local CLI uninstall was needed because I used CloudShell.

**Removed the remaining relay, SNS topic, trail and audit log objects.**

![Removed the remaining relay, SNS topic, trail and audit log objects.](screenshots/25a-cloudtrail-and-s3-log-cleanup.png)

**Verified successful bucket and test security group deletion.**

![Verified successful bucket and test security group deletion.](screenshots/25b-s3-bucket-and-security-group-deletion.png)

**Why cleanup order matters:** EventBridge targets must be removed before their rules. I stopped and deleted the lab trail before emptying its log bucket, and removed the test group and temporary IAM resources without deleting my existing IAM user. The reported billing amount is a point-in-time observation, not a guarantee against delayed charges.

## Troubleshooting and lessons learned

| Challenge | Resolution |
| --- | --- |
| CloudTrail CreateTrail access denied | Identified the missing identity-based permission and retried successfully |
| SNS invalid email parameter | Corrected the subscription endpoint and verified confirmation |
| EventBridge rule state | Observed that ENABLED matched the write event; expanded state permits read-only matches when the pattern allows |
| IAM events in a different region | Added event-bus forwarding and a restricted execution role; reused the original SNS topic |
| CreateAccessKey access denied | Granted temporary permissions scoped to the test user |
| IAM inline policy limit | Used a customer-managed policy rather than deleting existing policies |
| EventBridge rule deletion failed | Removed the remaining target before deleting its rule |

## Security analysis and limitations

The security group pattern detects inbound-rule additions, not exclusively public SSH exposure. The IAM pattern detects key creation calls, not whether a key was leaked or used maliciously. An analyst should review identity, request parameters, event source, time, outcome and approved change records before escalating.

This lab demonstrated notification and manual remediation, not automatic blocking, key rotation or guaranteed delivery. CloudTrail/EventBridge delivery is best effort. In production I would narrow detection patterns, centralize audit retention, protect log integrity, monitor failed target invocations, and enforce MFA and least privilege.

### Analyst triage and response

| Alert | Evidence to examine | Example response if unexpected |
| --- | --- | --- |
| Security group ingress change | Actor, event time, group identifier, protocol, port and source CIDR | Check change authorization, assess affected workloads, and restrict or revoke risky ingress through the approved process |
| IAM access key creation | Actor, target IAM identity, event time, key status and API result | Validate business need, review related activity, disable or delete an unauthorized key and investigate possible credential misuse |

These are recommended production response actions. Only the controlled lab tests, alert delivery, and manual removal of the test ingress and access key were demonstrated.

## Skills demonstrated

AWS cloud security · CloudTrail event investigation · EventBridge event patterns · SNS notifications · IAM policies and trust relationships · Cross-region event forwarding · Security group analysis · Detection engineering · SOC alert triage · Incident response · AWS CLI · JSON · Troubleshooting · Resource cleanup and cost awareness

## Project reflection

The project took approximately two days including breaks and troubleshooting. The most challenging part was connecting IAM activity across regions and resolving permission limitations. My next learning goal is multi-cloud security monitoring with Microsoft Sentinel.

## References and attribution

- [My completed NextWork project documentation — Security Monitoring with EventBridge](https://nextwork.ai/kelvin-wii/docs/d8dbf8df-e0e5-4435-9af0-b78d37a0d3ca?s=yyu6dzmj) — my original lab write-up and reflections.
- [NextWork — Security Monitoring with EventBridge](https://nextwork.ai/projects/d8dbf8df-e0e5-4435-9af0-b78d37a0d3ca) — guided lab and reflection reference.
- [AWS CloudTrail documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

Educational case study; resources were removed after testing. Screenshots are redacted evidence, not production telemetry.
