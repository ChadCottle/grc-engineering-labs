# AWS detective controls: record  

Build: AWS detective controls: logs, drift, alarms and threat detection, GRC Playground
Folder: 04-detection-aws in grc-engineering-labs  

## The answer for Sam  
An email to a person within minutes, usually 5 to 15, naming the alarm, the control and the reason, with the alarm's own history to prove when it fired. A root sign-in is watched by the same kind of alarm, using the CIS Benchmark pattern, and GuardDuty records its own root finding as a second layer.  

## Calls  
- Layers: You placed five events on the layers that would raise them, including the root sign-in that two layers watch.  
- The route: You followed one security group change through six lines of logging.tf and alarms.tf to your inbox.  
- The plan: You found your account number and email in the plan before it went public, and scrubbed every evidence file of both.  
- The email: You confirmed the subscription, knowing every alarm went nowhere until you did.  
- Drift: You called the verdicts before making the bucket: versioning fails, public read passes. Then you broke it, fixed it and proved the fix.  
- Sam's question: A real security group change reached your inbox in minutes, and the alarm history shows when.  
- Root: You tested the root alarm's path without root, and said which links that proves, which the security group change proved, and which rests on the CIS pattern.  
- GuardDuty: You claimed what sample findings show, that the detector is on and reporting, and nothing more.  
- Teardown: You deleted what Terraform didn't know about, destroyed the rest and checked nothing was left running, the same day.  

## Control mapping  
- AU-2 Event Logging: A multi-region CloudTrail records management API activity in every region, including global services like IAM (AU-12 too).  
- AU-9 Protection of Audit Information: Logs land in an encrypted, versioned, non-public, HTTPS-only bucket, and log file validation makes tampering detectable.  
- AU-6 Audit Record Review, Analysis, and Reporting: CloudWatch metric filters watch the trail for root use, security group changes and console logins without MFA.  
- SI-4(5) System-Generated Alerts: Each alarm sends an email through SNS, so a suspicious event reaches a person within minutes.  
- CM-6 Configuration Settings: AWS Config records every S3 bucket change and flags the ones that break the baseline settings.  
- CA-7 Continuous Monitoring: Config re-evaluates buckets whenever they change, and the drift and fix are both on record.  
- SI-4 System Monitoring: GuardDuty analyses account activity for known threat patterns, and the security group alarm watches for network exposure.  

## Evidence
- 04-detection-aws/evidence/01-terraform-plan.txt: All 25 resources as reviewed before they existed.  
- 04-detection-aws/evidence/02-config-drift-detected.json: A hand-made bucket without versioning flagged NON_COMPLIANT by AWS Config.  
- 04-detection-aws/evidence/03-config-drift-remediated.json: The same bucket re-evaluated as COMPLIANT after the fix, alongside the log bucket.  
- 04-detection-aws/evidence/04-alarm-security-group-change.json: A real security group change moved the alarm to ALARM.  
- 04-detection-aws/evidence/05-alarm-root-path-test.json: The root-usage alarm's path from alarm to email, tested by setting the alarm state, without using root. The metric filter itself is proven by the real security group change.  
- 04-detection-aws/evidence/06-guardduty-findings.json: GuardDuty sample findings, showing the detector is on and reporting.  

## What I built  
- I built three detection layers in AWS with Terraform: a multi-region CloudTrail into an encrypted, versioned, HTTPS-only bucket with log file validation and CloudWatch alarms on it, AWS Config rules for S3, and GuardDuty.  
- I exercised each one on purpose: a hand-made unversioned bucket went NON_COMPLIANT and then COMPLIANT after the fix, and a real security group change reached my inbox within minutes, which is the evidence for AU-6, SI-4(5), CM-6 and CA-7.  
- For root usage I tested the alert path by setting the alarm state by hand instead of signing in as root, and I documented exactly what that test does and doesn't prove.  
- I kept the evidence scrubbed of account IDs and email, and tore everything down the same day, because Config and GuardDuty keep charging if you leave them on.  
