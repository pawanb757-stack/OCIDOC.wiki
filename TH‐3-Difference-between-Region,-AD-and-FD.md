# Region

A Region in Oracle Cloud Infrastructure (OCI) is a specific geographical area where cloud data centers are located.

## Example:
Mumbai Region (India)
London Region (UK)
Ashburn Region (USA)

## Key Points:
Each Region is independent from others
Data stored in one Region does not automatically move to another
Used to choose nearest location for better speed and performance
Helps in disaster recovery by using multiple Regions.

**OCI Regions are designed to improve performance, reliability, and flexibility of cloud services.**

## Availability Domain(AD)

AD is a physically separate data center inside a Region, designed to be isolated from other ADs for high availability

**Characteristics of Availability Domains**
-** Independent Infrastructure**: Each AD has separate power, cooling, and physical hardware.
- **Fault Isolation**: Failures in one AD don’t affect others in the same region.
- **Low-Latency Connectivity**: ADs within a region are connected by fast, low-latency networks.
-** High Availability**: Resources can be distributed across ADs to ensure uptime.
- **Disaster Recovery**: Applications can failover to another AD if one goes down.
-** Resource Distribution**: Compute, storage, and networking resources can be spread across ADs for resilience.
- **Encryption**: Traffic between ADs is encrypted for security.


## Fault Domain(FD)

Fault Domain (FD) is a logical grouping of hardware within an Availability Domain (AD) that helps isolate failures and improve application availability

## Characteristics of Fault Domain

**High Availability**;Distribute workloads across FDs to avoid downtime.
**Workload Protection**;Ensures critical applications keep running even if one FD goes down.

## Benefits of Using Fault Domains
- Improved uptime for critical applications
- Better fault tolerance without needing multiple regions
- Cost-effective resilience within a single AD
- Simplified disaster recovery planning

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/fce24875-23cf-4e69-8b89-0f58fb171b78" />

<img width="1402" height="1122" alt="image" src="https://github.com/user-attachments/assets/5f136335-500d-4c67-acd4-ed605fd7c795" />



