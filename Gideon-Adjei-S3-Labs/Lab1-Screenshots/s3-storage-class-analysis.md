# S3 Storage Class Analysis - Lab 1

## Technical Questions and Answers

### 1. What happens to an object's cost when it transitions from Standard to Standard-IA?

**Cost Impact:**
- **Storage cost**: ~45% reduction in per-GB pricing
- **Retrieval cost**: $0.01 per GB retrieved (Standard has no retrieval fees)
- **Minimum charges**: 30-day minimum billing, 128KB minimum object size
- **Monitoring cost**: Additional charges for lifecycle transitions

**Break-even point**: Cost-effective for objects accessed less than once per month.

### 2. Can you transition directly from Standard to Glacier Deep Archive? Why/why not?

**No - AWS enforces sequential transitions.**

**Required path**: Standard → Standard-IA → Glacier Instant → Glacier Flexible → Glacier Deep Archive

**Rationale:**
- Prevents accidental transitions to 12+ hour retrieval times
- Ensures cost optimization through staged approach
- Protects against unintended access pattern changes

### 3. What's the minimum duration an object must stay in Standard-IA?

**30 days minimum billing period**

- Early deletion still incurs full 30-day Standard-IA charges
- Applies to transitions and direct uploads to Standard-IA
- Cannot be waived or reduced

## Lab Experience Analysis

### What worked as expected?
- Lifecycle rule creation through console was intuitive
- Transition timing configuration worked as documented
- Cost calculator accurately predicted storage class pricing differences
- Objects transitioned automatically based on configured rules

### What was challenging?
- Understanding minimum duration billing implications
- Calculating break-even points for different access patterns
- Configuring complex lifecycle rules with multiple transitions
- Monitoring transition status and associated costs

### Real-world application scenarios:
- **Log archival**: Application logs → Standard-IA after 30 days → Glacier after 90 days
- **Backup strategy**: Recent backups in Standard, older in IA, archives in Glacier
- **Media assets**: Frequently accessed content in Standard, older content in IA
- **Compliance data**: Active records in Standard, archived records in Glacier classes

### Cost implications observed:
- **Immediate impact**: 45% storage cost reduction moving to Standard-IA
- **Hidden costs**: Retrieval fees can exceed savings if access patterns change
- **Minimum charges**: Small files (<128KB) don't benefit from IA pricing
- **Transition costs**: $0.01 per 1,000 requests for lifecycle transitions
- **Monitoring overhead**: CloudWatch metrics add ~$0.30/month per metric