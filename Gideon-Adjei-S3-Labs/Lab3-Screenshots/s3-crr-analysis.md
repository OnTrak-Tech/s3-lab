# S3 Cross-Region Replication Analysis - Lab 3

## Technical Questions and Answers

### 1. What are the prerequisites for setting up CRR?

**Prerequisites for Cross-Region Replication:**
- **Versioning enabled** on both source and destination buckets
- **Different AWS regions** for source and destination
- **IAM service role** with replication permissions
- **Bucket policies** allowing cross-account access (if applicable)
- **Required permissions**:
  - s3:GetObjectVersionForReplication (source)
  - s3:GetObjectVersionAcl (source)
  - s3:ReplicateObject and s3:ReplicateDelete (destination)

### 2. Do delete markers get replicated by default?

**No - delete markers require explicit configuration.**

**Behavior:**
- **Default**: Delete markers NOT replicated
- **Optional**: Enable "Delete marker replication" in rules
- **Permanent deletions**: Never replicated (security feature)
- **Protection**: Prevents accidental cross-region data loss

### 3. Can you replicate to a bucket in the same region?

**No - use Same-Region Replication (SRR) instead.**

**Distinction:**
- **CRR**: Cross-region disaster recovery, compliance
- **SRR**: Same-region backup, log aggregation
- **Configuration**: Similar setup, different region requirements

## Lab Experience Analysis

### What worked as expected?
- IAM role creation through console was straightforward
- Replication rules applied immediately to new objects
- Cross-region replication occurred within minutes
- Destination bucket received objects with preserved metadata
- Replication metrics appeared in CloudWatch as expected

### What was challenging?
- Understanding IAM role trust relationships for replication
- Configuring cross-account bucket policies correctly
- Monitoring replication status and failure reasons
- Managing replication costs across regions
- Troubleshooting failed replications due to permission issues

### Real-world application scenarios:
- **Disaster recovery**: Critical data replicated to different region
- **Compliance**: Data residency requirements across jurisdictions
- **Performance**: Content closer to global users
- **Analytics**: Centralized data lake from multiple regions
- **Backup strategy**: Geographic distribution of important assets

### Cost implications observed:
- **Replication charges**: $0.015 per GB replicated
- **Cross-region transfer**: Data transfer costs between regions
- **Storage duplication**: Full storage costs in both regions
- **Request costs**: PUT/COPY requests for each replicated object
- **Monitoring overhead**: CloudWatch metrics for replication status
- **Failed replication costs**: Charges apply even for failed attempts