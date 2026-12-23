# AWS S3 Cross-Region Replication Lab

## Overview

In this guided NETC-3302 lab, I configured Amazon S3 cross-Region replication between a source bucket in US East (N. Virginia) and a destination bucket in US West (Oregon). The goal was to explore how geographically separate copies can support a disaster recovery plan.

## What I practiced

- Created source and destination S3 buckets in different AWS Regions.
- Configured a replication rule with an IAM role and the destination bucket.
- Checked that the rule was enabled and reviewed the objects and versions visible in the destination bucket.

## Lab evidence

### Buckets in two Regions

![S3 bucket list showing two Regions](two-regions.png)

### Replication rule

![Enabled replication rule and successful configuration message](replication-rule.png)

### Destination bucket objects

![Object versions visible in the destination bucket](backup-objects.png)

The destination view shows object versions. To verify replication of a particular object, I would also check its replication status in the source bucket.

## Troubleshooting and lessons

A replication rule needs appropriate permissions and versioning on both buckets. Live replication applies to eligible objects written after configuration. For objects that already existed, I would review S3 Batch Replication. Replication can also incur storage and data transfer charges.

## Skills demonstrated

Amazon S3, cross-Region replication, IAM permissions, object versioning, and disaster recovery concepts.

This was a guided educational lab. Screenshots were cropped and redacted to remove account, bucket, and object version identifiers.

## References

- [AWS S3 replication guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [AWS Batch Replication for existing objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-batch-replication-existing-config.html)
