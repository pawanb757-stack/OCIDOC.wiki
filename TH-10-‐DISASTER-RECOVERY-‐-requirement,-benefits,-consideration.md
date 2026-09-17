# What is Disaster Recovery?


**Disaster Recovery (DR)** is a plan and set of technologies used to **restore applications**, **infrastructure**, and **data** after a major **failure** or # **disaster**.

### A disaster could be:

* Data center failure
* OCI Availability Domain failure
* Region-level failure
* Network failure
* Accidental deletion
* Ransomware or data corruption
* Application failure
* Database failure

Suppose your application is running in:
     
         OCI Region A
            |
         +-- Compute
         +-- Database
         +-- Storage

If Region A becomes unavailable, you need a way to recover the application in another location:


               DISASTER
                    ↓
             Region A DOWN
                    |
                    ↓
              DR PROCESS
                    |
                    ↓
               Region B
                    |
          +---------+---------+
          |         |         |
       Compute   Database   Storage

**in simple words:**

Disaster Recovery means preparing a backup environment and recovery process so that business services can continue after a disaster.

### Why is DR Required?

The main purpose of DR is business continuity.

Without DR:

       Disaster
           ↓
    Application DOWN
           ↓
    Business stops
           ↓
    Revenue loss
           ↓
     Customer impact

  With DR:

           Disaster
               ↓
         Detect failure
               ↓
         Activate DR
               ↓
      Recover application
               ↓
       Redirect traffic
               ↓
      Business continues

DR Requirements in OCI

Before designing DR, first identify the business requirements.

**1. RTO — Recovery Time Objective**

RTO tells us how quickly the application must be recovered.

**Example:**

      RTO = 30 minutes

Meaning:

The business wants the application to be restored within 30 minutes.

**RPO — Recovery Point Objective**

RPO tells us how much data loss is acceptable.

Example:

    RPO = 5 minutes

Meaning:

The business can tolerate approximately 5 minutes of data loss.
Remember:
      RTO → Recovery Time
      RPO → Data Loss

**Identify Critical Applications**

Not every application has the same DR requirement.

For example:

     Banking Application     → Critical
    Email                   → Important
   Development Environment → Less Critical

Critical applications normally require stronger DR planning.

**Define Recovery Location**

You need to decide where the application will be recovered.

Possible options include:

* Another Availability Domain
* Another Fault Domain
* Another OCI Region

For protection against a regional disaster, a different OCI region may be required.

**Data Protection Requirement**

You need to determine how application data will be protected.

OCI options can include:

* Block Volume Backups
* Block Volume Replication
* Object Storage
* Database Backups
* Oracle Data Guard
* Application-level replication

**Benefits of Disaster Recovery**

**1. Business Continuity**

The organization can continue important operations after a disaster.
    

             Failure
               ↓
             Recovery
               ↓
      Application available
               ↓
      Business continues


**2.Reduced Downtime**

A properly designed DR solution can reduce application downtime.

This is particularly important for applications that need high availability.

**3. Reduced Data Loss**

Data replication and frequent backups can reduce the amount of data lost during recovery.

This is directly related to RPO.

**4. Improved Availability**

A properly designed architecture can provide alternative infrastructure when the primary environment becomes unavailable.


**5. Protection Against Regional Failures**

Using another OCI region can help protect against a major regional outage.

Example:

      Primary Region
        Germany
           |
           | Replication
           ↓
       DR Region
       Netherlands

The actual regions should be selected according to business, regulatory, latency, and service-availability requirements.

**6. Better Business Confidence**

A tested DR plan gives an organization a defined process for responding to major failures.

### OCI Components Used for DR

Important OCI services and concepts include:

**Compute**

Provides the application servers that need to be recovered.

**Block Volume**

Provides persistent storage for Compute instances.

Features such as backups and replication can support DR strategies.

**Object Storage**

Can be used to store backups and other recovery data.

**Database**

Database backup, standby, and replication technologies can be used depending on the database type.

**Oracle Data Guard**

Used for database replication and standby database configurations for supported Oracle Database deployments.

**DRG**

**Dynamic Routing Gateway **connects a VCN with external networks and can be part of a DR network design.

**DNS / Traffic Management**

Can help direct users toward an available application environment.

**Load Balancer**

Can distribute traffic across available application servers.


### Simple OCI DR Architecture

                           USERS
                   |
                   v
            DNS / Traffic
                   |
           +-------+-------+
           |               |
           v               v
      PRIMARY REGION     DR REGION
           |               |
       +---+---+       +---+---+
       |       |       |       |
    Compute  DB     Compute  DB
       |       |       |       |
       +-------+-------+-------+
               |
          Data Replication


**One-line interview answer:**

"In OCI, Disaster Recovery is the planned process of protecting applications and data and recovering them in an alternate environment after a failure, based on defined RTO and RPO requirements."



                            DISASTER RECOVERY
                       |
       +---------------+---------------+
       |               |               |
      RTO             RPO          RECOVERY
       |               |               |
    Time             Data          Process
       |               |               |
  How fast?       How much?       How to recover?
       |
       +-------------------------------+
                       |
                 OCI DR DESIGN
                       |
       +---------------+---------------+
       |               |               |
    Compute         Database        Network
       |               |               |
    Storage        Replication       DNS
       |               |               |
       +---------------+---------------+
                       |
                 DR Testing
                       |
                 Business Continuity


