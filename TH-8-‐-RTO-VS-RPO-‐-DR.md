# RTO VS RPO ‐ DR

**1. Concept Overview**

RTO and RPO are two important concepts in Disaster Recovery (DR).

Imagine an application is running in OCI and suddenly the entire server or region becomes unavailable. DR helps us recover the application and its data.

RTO — Recovery Time Objective

RTO = How much time can the business afford to be without the application?

**Example:**

RTO = 1 hour

This means the organization wants the application to be restored and available within 1 hour after a disaster.

**Simple formula:**

 **RTO = Maximum acceptable downtime**

RPO — Recovery Point Objective

RPO = How much data loss can the business afford?

Example:

RPO = 15 minutes

This means that after a disaster, the organization can tolerate losing up to 15 minutes of data.

**Simple formula:**

RPO = Maximum acceptable data loss

Easy way to remember

RTO → Time ⏱️
RPO → Data 💾

**RTO asks: "How quickly should I recover?"**
**RPO asks: "How much data can I afford to lose?"**

<img width="907" height="467" alt="image" src="https://github.com/user-attachments/assets/6a8da44c-1ba7-4e10-98b0-c853d6923669" />

**Key Components & Features in OCI**

OCI provides different services and architectures that can help organizations achieve their required RTO and RPO.

**Important OCI components**
**OCI Regions **— Separate geographic locations for disaster recovery.
**Availability Domains (ADs)** — Isolated data centers within an OCI region.
**Fault Domains (FDs) **— Further isolation of resources within an Availability Domain.
**Block Volume Backups** — Backup compute storage for recovery.
**Object Storage** — Can store backups and important data.
**Database Backups** — Protect database data.
**Block Volume** Replication — Replicate block volumes for disaster recovery.
**Oracle Data Guard** — Provides database standby and replication capabilities.
**Full Stack Disaster Recovery (FSDR) **— Helps automate recovery of complete application stacks.
**Load Balancer **— Can help redirect application traffic during a DR event.
**DNS/Traffic Management** — Can help direct users toward an available application endpoint.

**Real-World Example**

Suppose an online banking application is running in OCI.

The business requirements are:

      RTO = 30 minutes
      RPO = 5 minutes

This means:

* Application should be restored within 30 minutes.
* The business should lose no more than approximately 5 minutes of data.

**Scenario**

At 10:00 AM:

Primary Application
       |
       ↓
OCI Region A
       |
       ↓
Database


At 10:15 AM, a disaster occurs.

The DR environment is activated.

If the application becomes available at 10:35 AM:

    Recovery time = 20 minutes

So the 30-minute RTO requirement was met.

If the recovered database contains data only up to 10:12 AM:

     Potential data loss = 3 minutes

So the 5-minute RPO requirement was met.



               USERS
                    |
                    v
             DNS / Traffic
                    |
          +---------+---------+
          |                   |
          v                   v
   PRIMARY REGION        DR REGION
     Region A              Region B
          |                   |
          v                   v
    Application           Standby
      Servers             Servers
          |                   |
          v                   v
      Database  ======>   Standby DB
                    Replication
The exact architecture depends on the application's required RTO, RPO, cost, and recovery strategy.


### 1.Step-by-Step Implementation Approach in OCI

**Step 1 — Identify business requirements**

First determine:

     Required RTO = ?
     Required RPO = ?
For example:

         RTO = 30 minutes
         RPO = 5 minutes

### Step 2 — Identify critical resources

**List the components that need recovery:**

* Compute
* Database
* Block Volumes
* Object Storage
* Load Balancer
* Networking
* DNS
* Security/IAM


### Step 3 — Select a DR strategy

**Depending on RTO/RPO requirements, you might use:**

Backup-based DR
          Primary
          |
          | Backup
          v
      Object Storage
          |
          | Restore
          v
   DR Environment

  Generally simpler, but recovery can take longer.

**Replication-based DR**
   Primary Database
       |
       | Continuous/regular replication
       v
Standby Database

This can support much smaller recovery points, depending on the technology and configuration.

### Create the DR environment

Prepare resources in another OCI region or another suitable failure domain:

* **VCN**
* **Subnets**
* **Route Tables**
* **Security Rules**
* **Compute**
* **Database**
* **Load Balancer**
* **IAM**

<img width="1312" height="1199" alt="image" src="https://github.com/user-attachments/assets/479c65e1-894a-4fdf-bde3-eece998c3510" />

**. What is the difference between RTO and RPO?**

Answer:

RTO is about recovery time, while RPO is about data loss.

Example:

          RTO = 30 minutes
        → Application should recover within 30 minutes.

        RPO = 5 minutes
     → Data loss should be limited to about 5 minutes.

**One-line interview answer**

"RTO tells us how fast we need to recover, while RPO tells us how much data we can afford to lose."