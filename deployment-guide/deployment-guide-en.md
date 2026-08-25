# Deployment Guide for NRP Repository Instances

This guide explains the deployment process for repository administrators and developers who will operate an InvenioRDM instance on the NRP infrastructure.

**Important:** You do not perform the deployment yourself. CESNET DevOps team handles all technical deployment. Your role is to provide requirements, validate the deployment, and operate the repository after it is running.

---

## 1. Overview: Division of Responsibilities

| Your Role (Repository Administrators) | DevOps CESNET Role |
|---|---|
| Provide requirements and timeline | Deploy all infrastructure components |
| Configure Perun VO and OIDC | Configure Kubernetes namespace |
| Validate test deployment | Set up backups and monitoring |
| Configure repository workflows | Provide S3 storage |
| Operate repository content | Handle infrastructure issues |
| Communicate with end users | Support during upgrades |

---

## 2. What You Need to Provide

### Permanent Decisions (Cannot Be Changed Later)

⚠️ **Repository Short Name**  
Examples: `fyzika`, `biosim`, `datarepo`  
This becomes the namespace prefix, database name, and S3 bucket prefix. **Cannot be changed without full migration.**

⚠️ **Domain/Hostname**  
Example: `repo.fyzika.cz`  
InvenioRDM does not support running on multiple domains. Changing the domain breaks OIDC configuration and existing links. **Cannot be changed without significant effort.**

⚠️ **User Email Addresses**  
Email is the primary user identifier in Invenio. If a user changes their email address, their account linkage breaks. **Warn users never to change their email after registration.**

### Planning Information

**Estimated Number of Records**  
This affects storage type selection:
- **Up to 100,000 records**: Network storage (easy migration)
- **100,000+ records**: Local NVMe disks (higher performance, but migration requires downtime)

**Expected Timeline**  
DevOps needs to know your project deadline early. Last-minute requests ("we need it by Friday") cannot be accommodated. **Communicate timeline at least 2 weeks in advance.**

**Workflow Type**  
- **Open repository**: Anyone can submit records
- **Closed repository**: Submissions require approval
- **Individual submitters**: Specific users can submit with auto-approval (requires Perun group configuration)

### Technical Prerequisites

Before requesting deployment, you must have:

□ **Perun VO (Virtual Organization)**  
  - One VO for test environment
  - One VO for production environment
  - Contact Perun admins to create these

□ **OIDC Client in Perun**  
  - Configured for your domain
  - Callback URL must match your domain exactly
  - Allow several days for approval

□ **S3 Storage Decision**  
  - Use NRP-provided S3 (recommended)
  - Or bring your own S3-compatible storage

---

## 3. Deployment Process

### Phase 1: Test Instance

**Purpose:** Validate workflow, test configuration, train administrators

**Timeline:** 1-2 weeks after request

**What happens:**
1. DevOps creates test namespace with full infrastructure stack
2. All components are deployed (PostgreSQL, OpenSearch, Dragonfly, RabbitMQ, Invenio)
3. You receive access credentials
4. You validate:
   - OIDC login works
   - Basic repository functions work
   - Workflow matches expectations

**Expected outcomes:**
- Confirmed requirements for production
- Trained repository administrators
- Identified issues before production deployment

### Phase 2: Production Instance

**Purpose:** Live service for end users

**Timeline:** 1-2 weeks after test validation

**Prerequisites:**
- Successful test phase
- Confirmed all requirements
- Perun VO and OIDC client ready for production

**What happens:**
1. DevOps deploys production namespace
2. Production-grade configuration applied
3. Monitoring and logging enabled
4. Backups configured
5. You receive production access credentials

### Important Timeline Note

> ⚠️ **DevOps needs to know your deadline EARLY**
>
> From a DevOps workshop: *"Potřebujeme test, potřebujeme produkci, potřebujeme to hned. Tak se to udělalo. Ale pak se diví, že to není podle jejich představ."*
>
> **Best practice:** Communicate your project timeline at the first meeting. DevOps can work with tight deadlines if they know in advance.

---

## 4. What Cannot Be Changed Later

### Repository Name
⚠️ **Permanent** - Used as primary key in all systems. Changing requires:
- Full database migration
- S3 bucket migration
- OIDC reconfiguration
- Breaking all existing links

### Domain
⚠️ **Permanent** - InvenioRDM does not support multiple domains. Changing requires:
- New OIDC client configuration
- Updating all links and integrations
- Potential data loss for existing sessions

### S3 Bucket
⚠️ **Difficult to change** - Migration is possible but requires:
- Downtime during migration
- Manual file transfer
- Configuration updates in multiple places

### User Email Addresses
⚠️ **Cannot be changed by users** - Email is the primary identifier. If a user changes their email:
- Their account linkage breaks
- Their submissions become orphaned
- **Action:** Warn users during onboarding never to change their email

---

## 5. What You Get

### Infrastructure Provided

**Kubernetes Cluster:**
- All components deployed and configured
- High availability for critical components
- Automatic restart and healing

**Components Included:**
| Component | Purpose | HA Configuration |
|---|---|---|
| PostgreSQL | Main database | Master/slave replication |
| OpenSearch | Search index | 1-2 replicas per index |
| Dragonfly | Cache and sessions | Clustered |
| RabbitMQ | Message queue | Clustered, no data loss |
| Invenio | Application | Web + worker pods |

### Data Protection

**Backups:**
- Daily full database backup
- WAL archiving for point-in-time recovery
- Retention: ~9 days for point-in-time
- Logical dumps: daily, weekly, monthly (unlimited retention)
- OpenSearch snapshots to S3

**High Availability:**
- PostgreSQL: Master/slave replication
- OpenSearch: Index replicas
- Dragonfly and RabbitMQ: Clustered
- Automatic failover for critical components

### Monitoring and Support

**Central Logging (GreyLog):**
- All component logs collected
- Access via Perun group membership
- Searchable interface
- Planned: Dashboards for web vs. worker logs

**Error Tracking (Glitchtip):**
- Frontend errors (JavaScript)
- Backend errors (Python)
- Recommended for production instances
- Note: Can generate high volume on test instances

**Support:**
- DevOps team handles infrastructure issues
- Access to logs and dashboards
- Planned migration support
- Upgrade coordination with developers

### S3 Storage

**Three Bucket Types:**
| Bucket | Purpose | Access |
|---|---|---|
| Data | User files | Invenio application |
| Backup | Database snapshots | DevOps backup system |
| AAI | Perun synchronization | Perun + Invenio |

**Recommendation:** Direct client-to-S3 communication for uploads (offload from application server).

---

## 6. Pre-deployment Checklist

Use this checklist before requesting deployment:

### Permanent Decisions
□ Repository short name decided (cannot change)
□ Domain/hostname registered (cannot change)

### Planning
□ Estimated record count provided
□ Project timeline communicated to DevOps
□ Workflow type decided (open vs. closed)
□ Submitter approval process decided (auto vs. manual)

### Technical Prerequisites
□ Perun VO created (test + production)
□ OIDC client configured in Perun
□ Callback URL matches your domain
□ S3 storage decision made (NRP or custom)

### People and Process
□ Responsible persons identified (repository administrators)
□ Users warned about email changes
□ Optional services decided (Glitchtip, logging, DOI, ORCID)

### Timeline
□ Test instance request submitted (2+ weeks before needed)
□ Production instance timeline planned (2+ weeks after test)
□ Stakeholders informed of deployment phases

---

## 7. Common Mistakes to Avoid

### From the Workshop Experience

| Mistake | Consequence | Prevention |
|---|---|---|
| Changing name/domain after deployment | Full migration required, broken links | Decide carefully before deployment |
| Last-minute production requests | Rushed deployment, unmet expectations | Communicate timeline early |
| Skipping test phase | Production issues, user frustration | Always validate on test first |
| Underestimating record count | Expensive storage migration | Provide honest estimates |
| Not preparing Perun VO | OIDC won't work, login fails | Start Perun process early |
| Allowing email changes | Broken account linkage | Warn users during onboarding |
| Requesting production without test | Configuration errors in production | Complete test phase first |


---

## 8. Further Resources

### Documentation
- **NRP Documentation**: https://docs.nrp.eosc.cz/
- **InvenioRDM Documentation**: https://inveniordm.docs.cern.ch/
- **Perun Documentation**: https://perun.aai.cesnet.cz/

### Contacts
- **DevOps Team**: [Contact information to be added]
- **Perun Admins**: [Contact information to be added]
- **Methodici**: [Contact information to be added]

### Related Documents
- Repository Administrator Guide (content management)
- Workflow Configuration Guide
- Migration and Upgrade Process

---

**Document Version:** 1.0  
**Based on:** Workshop 2026-07-15  
**Target Audience:** Repository administrators and developers
