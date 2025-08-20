# S3 Versioning Analysis - Lab 2

## Technical Questions and Answers

### 1. What happens to previous versions when you upload a new version of an object?

**Version Management:**
- **Previous versions preserved** with unique version IDs
- **New version becomes current** (null version ID for latest)
- **Storage costs multiply** - charged for each version separately
- **Access method changes** - previous versions require explicit version ID
- **Metadata preserved** - each version retains original metadata

### 2. How do you permanently delete a specific version of an object?

**Permanent Deletion Process:**
- **DELETE with version ID** - specify exact version in API call
- **Irreversible action** - no recovery possible once deleted
- **Permission required** - s3:DeleteObjectVersion needed
- **Delete markers vs versions** - current deletion creates marker, version deletion is permanent

### 3. Why can only the root user enable MFA Delete?

**Security Architecture Design:**
- **Root-level control** prevents privilege escalation attacks
- **Ultimate authority** - root user has final say on critical security
- **Insider threat protection** - even admin users cannot bypass
- **Compliance alignment** - meets regulatory requirements for data protection
- **Account-wide impact** - affects entire bucket security posture

## Lab Experience Analysis

### What worked as expected?
- Versioning enabled seamlessly through console
- Version IDs generated automatically for each upload
- Previous versions remained accessible with version parameter
- Delete markers created when deleting current version
- MFA Delete configuration restricted to root user as documented

### What was challenging?
- Understanding delete markers vs permanent deletion
- Configuring MFA Delete required root user access
- Managing storage costs with multiple versions
- Navigating version history in console interface
- Setting up proper IAM permissions for version operations

### Real-world application scenarios:
- **Document management**: Legal documents with audit trails
- **Code repositories**: Source code backup with version history
- **Configuration files**: System configs with rollback capability
- **Media versioning**: Creative assets with revision tracking
- **Compliance archiving**: Regulatory data with immutable history

### Cost implications observed:
- **Storage multiplication**: Each version incurs full storage cost
- **Rapid cost growth**: Active files can generate expensive version history
- **Lifecycle integration**: Older versions can transition to cheaper storage
- **Delete costs**: Permanent deletion has no additional charges
- **Monitoring costs**: Version metrics increase CloudWatch expenses