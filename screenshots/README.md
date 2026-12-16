# Screenshot evidence

Redacted PNGs, grouped in implementation order. Number 07 is the video [in the repository root](../07-cloudtrail-iam-event-analysis-redacted.mp4). Screenshot 21 documents the temporary permissions policy; the cross-region target attachment succeeded in terminal output but no separate screenshot was supplied.

## 1. Set up CloudTrail audit logging

- [01-aws-cli-verification.png](../01-aws-cli-verification.png) — AWS CLI version, identity check and selected region.
- [02-s3-bucket-creation.png](../02-s3-bucket-creation.png) — Created the dedicated audit-log bucket.
- [03-cloudtrail-s3-bucket-policy.png](../03-cloudtrail-s3-bucket-policy.png) — CloudTrail service permissions for bucket ACL checks and log delivery.
- [04-cloudtrail-logging-verification.png](../04-cloudtrail-logging-verification.png) — Resolved the initial access-denied error and confirmed active logging.
- [05-cloudtrail-s3-log-delivery.png](../05-cloudtrail-s3-log-delivery.png) — Verified a compressed CloudTrail log object reached S3.

## 2. Investigate CloudTrail event history

- [06-cloudtrail-event-history.png](../06-cloudtrail-event-history.png) — Recent CloudTrail API activity.
- [08-cloudtrail-create-bucket-event.png](../08-cloudtrail-create-bucket-event.png) — Successful CreateBucket event and its structured metadata.

## 3. Build the automated alert pipeline

- [09-sns-topic-subscription.png](../09-sns-topic-subscription.png) — Confirmed SNS subscription after correcting the email parameter.
- [10-sns-email-confirmation.png](../10-sns-email-confirmation.png) — SNS subscription confirmation.
- [11a-sns-eventbridge-publishing-policy.png](../11a-sns-eventbridge-publishing-policy.png) — Configured EventBridge publishing permission.
- [11b-sns-eventbridge-publishing-policy.png](../11b-sns-eventbridge-publishing-policy.png) — Verified the applied SNS topic policy.
- [12-eventbridge-rule-and-target-verification.png](../12-eventbridge-rule-and-target-verification.png) — Verified the event pattern and SNS target.

## 4. Simulate and investigate a security group change

- [13-security-group-misconfiguration.png](../13-security-group-misconfiguration.png) — Successful test addition of unrestricted inbound SSH.
- [14-sns-security-alert-email.png](../14-sns-security-alert-email.png) — First matching alert email (redacted excerpts).
- [15-eventbridge-updated-rule-state.png](../15-eventbridge-updated-rule-state.png) — Revoked the initial rule and verified the expanded EventBridge state.
- [16-eventbridge-second-security-alert.png](../16-eventbridge-second-security-alert.png) — Second distinct alert after updating the rule state (redacted excerpts).

## 5. Secret Mission — IAM access key detection

- [17-cloudtrail-multi-region-configuration.png](../17-cloudtrail-multi-region-configuration.png) — Verified the multi-region trail configuration and global service events.
- [18-iam-access-key-detection-rule.png](../18-iam-access-key-detection-rule.png) — Configured the IAM CreateAccessKey detection rule in us-east-1.
- [19-iam-cross-region-relay-rule.png](../19-iam-cross-region-relay-rule.png) — Configured the receiving rule and existing SNS target in us-west-1.
- [20a-iam-cross-region-role-permissions.png](../20a-iam-cross-region-role-permissions.png) — Created the forwarding role and inline permissions policy.
- [20b-iam-cross-region-role-trust-policy.png](../20b-iam-cross-region-role-trust-policy.png) — Restricted trust to the source EventBridge rule.
- [21-temporary-iam-policy.png](../21-temporary-iam-policy.png) — Attached the temporary customer-managed access-key policy.
- [22-iam-test-access-key-creation-deletion.png](../22-iam-test-access-key-creation-deletion.png) — Created and immediately deleted the test key.
- [23-iam-access-key-security-alert.png](../23-iam-access-key-security-alert.png) — Received a CreateAccessKey email (redacted excerpts).
- [24-iam-access-key-deletion-verification.png](../24-iam-access-key-deletion-verification.png) — Verified AccessKeyMetadata was empty.

## 6. Clean up resources and review billing

- [25a-cloudtrail-and-s3-log-cleanup.png](../25a-cloudtrail-and-s3-log-cleanup.png) — Removed the remaining relay, SNS topic, trail and audit log objects.
- [25b-s3-bucket-and-security-group-deletion.png](../25b-s3-bucket-and-security-group-deletion.png) — Verified successful bucket and test security group deletion.
