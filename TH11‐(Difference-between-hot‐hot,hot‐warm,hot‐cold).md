<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/35306720-6f1e-4861-9ea9-10b528b03149" />


# Interview Questions & Answers
**Q1: What is the fundamental difference between Hot-Hot, Hot-Warm, and Hot-Cold architectures?**


**Answer:**
The main difference lies in the operational readiness of the secondary site, which dictates cost, Recovery Time Objective (RTO), and Recovery Point Objective (RPO):

* Hot-Hot: Both environments actively process live production traffic together. If one fails, the other absorbs the full load instantly.

* Hot-Warm: The primary environment handles all traffic, while the secondary environment is live and synchronized but scaled down. Upon failure, the secondary site scales up to take over production.

* Hot-Cold: The primary environment is active, while the secondary site consists of backups, images, or minimal infrastructure that must be provisioned and restored after a disaster occurs.



**Q2: If a business requires zero downtime (RTO ≈ 0) and zero data loss (RPO ≈ 0), which approach should you recommend and why?**
**Answer:**
A Hot-Hot (Active-Active) architecture is required. Because both sites continuously receive write and read operations and synchronize data synchronously in real time, a Global Server Load Balancer (GSLB) or DNS traffic router can immediately drop a failing site without dropping active user sessions or suffering data loss.


**Q3: What is the primary technical challenge when implementing a Hot-Hot (Active-Active) system?**

Answer:
The biggest technical challenges are data consistency, write conflicts, and latency across geographical regions:

Dual-region active writes can lead to race conditions or write conflicts (requiring multi-master databases or conflict-free replicated data types like CRDTs).

Synchronous data replication over distance introduces network latency, impacting application speed.

Split-Brain scenarios can occur if network connectivity between the two active regions breaks, leading to data divergence.

Q4: How does failover work in a Hot-Warm disaster recovery setup?
**Answer:**
In a Hot-Warm setup:

* Replication: The database runs continuous asynchronous replication (e.g., read-replica) from primary to secondary.

* Detection: Automated health checks detect that the primary site is unresponsive.

* Failover Execution: The secondary database is promoted to primary mode (read-write).

* Auto-scaling: Compute resources (e.g., Kubernetes nodes or Auto Scaling Groups) scale up to handle full traffic volume.

* Traffic Redirection: DNS/Load Balancer targets are updated to point to the secondary environment.



**Q5: Under what scenarios would a company choose a Hot-Cold architecture despite high downtime?**
**Answer:**
A company chooses Hot-Cold when:

* Cost constraints are significant, as keeping duplicate running infrastructure in the cloud or secondary data centers is too expensive.

* The application is non-critical (e.g., internal reporting, historical archives, non-production environments) where a downtime of 24–48 hours has minimal business impact.