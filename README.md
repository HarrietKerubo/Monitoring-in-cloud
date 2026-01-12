# Security monitoring in cloud


![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_reghtjy)


This project demonstrates how to proactively monitor and get alerts when sensitive data is accessed in a cloud environment.

### Tools and concepts

The services that I used in this lab were:
- Secrets Manager
- S3
- Amazon GuardDuty
- CloudWatch
- Simple Notifiction Service (SNS)

Key concepts I learnt include;
- Monitoring events on key AWS resources
- Filtering logs to minimize noise and false positives
- Setting alarms and sending alerts on email

## Create a Secret

Secrets Manager is an AWS service in which you can store sensitive credentals such as API keys and database passwords. You could use Secrets Manager to store and retrieve credentials, and rotate the credentials regularly; reducing the risk of compromised credentials.

To set up for my project, I created a secret called TopSecretInfo that contains dummy data which acts as our sensitive data.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_o5p6q7r8)

---

## Set Up CloudTrail

CloudTrail is like a CCTV camera in your building. It monitors who did what, when and from where. I set up a trail to "tell' CloudTrail to monitor activities on Secrets  Manager and store the logs in an S3 bucket.

CloudTrail events include types like
- management events
- data events
- insight event
- network activity events

CloudTrail also monitors Read and Write API activities. 

### Read vs Write Activity

Read API activity involves operaions that only access resources but doesn't modify anything e.g. Listing S3 buckets. Write API activity involves operations that modify resources i.e creating, updating and deleting. For this project, we need both Read and  Write API activities logged. This is because, for Secrets Manage,  operations (like ListSecrets and DescribeSecret) that only access metadata about secrets are classified as "Read" operations, while those that access the actual sensitive values or modify secrets are classified as "Write" operations.


---

## Verifying CloudTrail

I retrieved the secret in two ways: First through the console by clicking on "Retrieve secret". Second using cloudshell by running:
" aws secretsmanager get-secret-value --secret-id "TopSecretInfo" --region us-east-2"

To analyze my CloudTrail events, I visited the Event History page on CloudTrail. I found two events with the name 'GetSecretValue'.  This tells me that CloudTrail recorded the two instances that I retrieved the secret value.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_s8t9u0v1)

---

## CloudWatch Metrics

CloudWatch Logs is an AWS service that helps you consolidate your logs from different AWS services, including CloudTrail, for visibility, troubleshooting, and analysis.
It's important for monitoring because you can set it up to receive real-time alerts on certain activities.

CloudTrail's Event History is useful for quick analysis of recent activities while CloudWatch Logs are better for sendng alerts, detailed analysis, and retaining logs for longer than 90 days.

A CloudWatch metric is a filter that checks for specific patterns within your cloudwatch logs.. When setting up a metric, the metric value represents the value that gets recorded when the metric filter gets a match. Default value is used when the metric filter doen't find a match.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_a9b0c1d2)

---

## CloudWatch Alarm

A CloudWatch alarm is an alert that is triggered when a metric exceeds a certain threshold. I set my CloudWatch alarm threshold to 1 so the alarm will trigger whenever the secret value is accessed.

I created an SNS topic along the way. An SNS topic is a broadcast channel for your notifications. All notifications pass through the topic to be forwarded to all subscribers of that topic. My SNS topic is set up to send an email alert whenever a secret in Secret Manager is accessed.

AWS requires email confirmation because all notifications related to a topic will be sent to the email.  Email confirmation helps prevent unauthoized subscrption and spamming.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

To test my monitoring system, I accessed the secret. At first I did not get notifications even after 5 minutes.

When troubleshooting the notification issues I;

1. Verified that CloudTrail recorded the GetSecretValue event and  was sending logs to CloudWatch.

2. Verified that CloudWatch's metric filter was filtering logs correctly.

3. Noted that CloudWatch's Alarm wasn't triggering an action. So I changed the conigurations to trigger action.

4. Verified that SNS was delivering emails .

I initially didn't receive an email before because I had set   the alam to be triggered based on an average value of metric values rather than the sum. This meant that the average value remained at 1, not meeting the threshold of >1 to trigger an alarm. The key solution was to use the sum of metric values.

---

## Success!

To validate that the monitoring system worked, I retrieved the secret value and I received an email alert.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-monitoring_ageraergearge)

## Conclusion

This project demonstrates how to move from passive logging to active security monitoring in an AWS environment. It implements end-to-end visibility over access to sensitive data by combining AWS Secrets Manager, CloudTrail, CloudWatch Logs, and SNS. The focus is on detecting high-risk actions and triggering real-time alerts when they occur.

In real-world environments, logs often exist but are rarely reviewed until after an incident. This setup addresses that gap by filtering the right CloudTrail events, converting them into actionable metrics, and alerting immediately when sensitive data is accessed. The result is a practical monitoring pattern that supports early detection, faster response, and reduced attacker dwell time in the cloud.
