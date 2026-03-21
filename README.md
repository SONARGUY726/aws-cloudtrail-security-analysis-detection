# AWS CloudTrail Security Analysis and Detection

## Overview
This project demonstrates how to use AWS CloudTrail for security monitoring, activity analysis, and basic detection engineering. It focuses on tracking AWS API calls and identifying sensitive or suspicious actions that may require investigation.

## Objectives
- Enable CloudTrail logging
- Store logs securely in S3
- Generate and analyze AWS API activity
- Detect high-risk events using EventBridge
- Send notifications using SNS

## AWS Services Used
- AWS CloudTrail
- Amazon S3
- Amazon EventBridge
- Amazon SNS
- Optional: Athena or CloudTrail Lake

## Project Steps
1. Enable CloudTrail
2. Configure S3 log storage
3. Generate sample AWS API activity
4. Review CloudTrail Event History
5. Analyze event details
6. Create alert rules for sensitive events
7. Send alerts to SNS
8. Document findings and detections

## Example High-Value Events
- Root account usage
- IAM policy changes
- Security group modifications
- CloudTrail logging disabled
- Console login failures

## Skills Demonstrated
- Security monitoring
- Auditing AWS activity
- Log-based detection
- Event-driven alerting

## Screenshots to Include
- CloudTrail dashboard
- Event History results
- Specific API event details
- EventBridge detection rule
- SNS email alert

## What I Learned
This project taught me how AWS records control-plane activity and how that information supports security investigations, governance, and operational monitoring.

## Exam Relevance
### AWS Cloud Practitioner
- Basic logging and compliance concepts
- Security and governance services

### AWS Solutions Architect Associate
- Monitoring design
- Centralized logging strategy
- Security best practices for auditing

## Future Improvements
- Add Athena queries
- Add Lambda-based automated remediation
- Expand detections for IAM abuse and network misconfigurations

## Author
Charles Thomas  
GitHub: [SONARGUY726](https://github.com/SONARGUY726)
