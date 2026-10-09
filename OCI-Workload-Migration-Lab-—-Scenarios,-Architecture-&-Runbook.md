# OCI Workload Migration Lab

**Lab guide | Migration scenarios, architecture patterns, and execution runbook**

> **Purpose:** Compare four common workload migration paths and use a repeatable, controlled process to plan, execute, validate, and close an OCI migration.
>
> **Audience:** Cloud architects, infrastructure engineers, database administrators, application owners, and operations teams.

## Lab objectives

By the end of this lab, you should be able to:

- Distinguish regional, inter-tenancy, inter-cloud, and on-premises migration scenarios.
- Identify the architecture, identity, networking, and data concerns for each path.
- Build a migration plan around dependencies, RTO/RPO, cutover, and rollback.
- Use the checklist and decision gates in this guide to prepare an implementation runbook.

## Scope and assumptions

This is a **planning and design lab**. It is not a step-by-step console deployment, because the exact migration commands and services depend on the source platform, workload, data size, and required availability. Replace the example region names and components with values from your environment. Validate service availability and supported migration methods in the current OCI documentation before implementation.

## Reference architecture: migration lifecycle

The diagram shows the control sequence used throughout the four scenarios. The migration team should not advance to cutover until validation passes and the rollback path is understood.


```mermaid
graph TD
  A[Discover] --> B[Assess and scope]
  B --> C[Plan and design]
  C --> D[Build target]
  D --> E[Migrate data and workloads]
  E --> F[Validate]
  F --> G{Acceptance passed?}
  G -- No --> E
  G -- Yes --> H[Cut over]
  H --> I[Monitor and stabilize]
  I --> J[Decommission source after approval]
```

## 1. Same tenancy, different OCI regions

### Scenario

Move a workload from a source OCI region to a target OCI region while retaining the same tenancy. Example regions below are illustrative.


```mermaid
graph LR
  subgraph T[Same OCI tenancy]
    subgraph A[Source region — Ashburn]
      A1[Application and data]
      A2[VCN, IAM policies, security rules]
    end
    subgraph B[Target region — Phoenix]
      B1[Replicated or rebuilt application]
      B2[Target VCN, policies, security rules]
    end
    A1 -->|Replicate data and deploy| B1
    A2 -. review and recreate as needed .-> B2
  end
  U[Users and DNS] --> A1
  U -. cut over after validation .-> B1
```

### Procedure

1. **Assess:** Inventory compute, database, storage, network, IAM, DNS, certificates, integrations, and licensing. Record dependencies, owners, data volume, recovery objectives, and current performance.
2. **Plan the target:** Confirm the target region supports the required services and shapes. Design non-overlapping CIDRs, subnets, routing, gateways, security lists or NSGs, IAM policies, keys, quotas, and observability.
3. **Build foundations:** Create and validate target tenancy resources. Recreate regional resources because not every resource or configuration is automatically available in another region.
4. **Move data and workloads:** Select a supported service-specific replication, backup/restore, export/import, or redeployment method. Keep source and target data consistent during the migration window.
5. **Test:** Verify application behavior, data integrity, performance, access controls, integrations, monitoring, and recovery procedures in the target region.
6. **Cut over:** Freeze or restrict writes as planned, complete final synchronization, switch DNS or traffic routing, and monitor the service against agreed acceptance criteria.
7. **Close:** Retain the source for the agreed rollback period. Decommission only after owner approval and retention requirements are met.

### Key considerations

- Same tenancy does not mean the entire regional environment is copied automatically; check each resource type and its regional behavior.
- Confirm region-specific service availability, quotas, encryption keys, secrets, IAM policies, and network configuration.
- A disaster-recovery design needs tested failover and failback procedures, not only a one-time copy.

**Typical use cases:** Regional expansion, data residency change, resilience improvement, or disaster-recovery relocation.

## 2. OCI tenancy to OCI tenancy

### Scenario

Move workloads between separate OCI tenancies, for example after an organization restructure or acquisition.


```mermaid
graph LR
  subgraph S[Source tenancy]
    S1[Workloads and data]
    S2[IAM, compartments, network]
  end
  subgraph D[Target tenancy]
    D1[New workload resources]
    D2[New IAM, compartments, network]
  end
  S1 -->|Approved transfer or migration method| D1
  S2 -. design and recreate .-> D2
  S1 -. temporary connectivity, if required .-> D1
```

### Procedure

1. **Assess ownership and access:** Identify tenancy administrators, resource owners, compartments, policies, identity domains, keys, secrets, DNS zones, network dependencies, and billing responsibilities.
2. **Agree the target structure:** Define target compartments, naming, tagging, IAM groups and policies, quotas, network address ranges, logging, and security standards.
3. **Establish controlled connectivity:** Where required, design temporary private connectivity between source and target. Limit routes and access to the migration scope and remove temporary access after cutover.
4. **Choose a migration method per resource:** Determine whether the resource can be transferred, cloned, backed up and restored, exported and imported, or must be rebuilt. Validate the method and prerequisites for each service.
5. **Migrate and validate:** Move data, recreate dependencies, and test identities, application connections, encryption, monitoring, backups, and operational ownership.
6. **Cut over and close:** Switch traffic using the approved plan, monitor, retain rollback capability, then remove temporary connectivity and decommission source resources after sign-off.

### Key considerations

- Tenancy boundaries affect identity, policies, encryption keys, quotas, billing, and administrative ownership.
- Resource identifiers and dependencies can change. Update integrations, scripts, allowlists, monitoring, and inventory records.
- Treat cross-tenancy access as time-bound and least-privilege; validate how access is granted and revoke migration-only permissions afterward.

**Typical use cases:** Company acquisition, tenancy consolidation, business-unit separation, or ownership transfer.

## 3. Other cloud provider to OCI

### Scenario

Migrate or modernize workloads from AWS, Microsoft Azure, Google Cloud, or another provider into OCI.


```mermaid
graph LR
  subgraph C[Source cloud]
    C1[VMs, containers, applications]
    C2[Databases and object storage]
    C3[IAM, network, monitoring]
  end
  subgraph O[Oracle Cloud Infrastructure]
    O1[Compute or Container Engine]
    O2[Database and Object Storage]
    O3[VCN, IAM, Logging and Monitoring]
  end
  C1 -->|Rehost, replatform, or refactor| O1
  C2 -->|Select service-specific transfer| O2
  C3 -. map and redesign .-> O3
  C1 <-->|Temporary connectivity, when required| O1
```

### Example service mapping

| Source capability | OCI target pattern | Design check |
|---|---|---|
| Virtual machines | Compute instances | Image, shape, boot mode, drivers, licensing, and network changes |
| Virtual network | Virtual Cloud Network (VCN) | CIDR overlap, route tables, gateways, DNS, and security rules |
| Object storage | Object Storage | Transfer method, object metadata, lifecycle, encryption, and access policies |
| Block storage | Block Volume | Performance needs, consistency, backup, and attachment behavior |
| Identity and access | OCI IAM / identity domain | Map users, groups, roles, federation, and least-privilege policies |
| Load balancing | OCI Load Balancer or Network Load Balancer | Health checks, TLS certificates, listeners, and traffic behavior |
| Key management | OCI Vault | Key ownership, rotation, import/export constraints, and application integration |
| Monitoring and logs | OCI Monitoring and Logging | Recreate alerts, dashboards, retention, and operational ownership |

### Procedure

1. Discover assets, application dependencies, data flows, utilization, licenses, security controls, and cloud-specific managed services.
2. Classify each workload as **rehost**, **replatform**, **refactor**, **retain**, or **retire**.
3. Map source services to OCI capabilities. Record functional gaps, unsupported features, data transfer needs, and required code or configuration changes.
4. Design the target OCI landing zone: identity, compartments, network, security, keys, logging, backups, quotas, and cost controls.
5. Establish and test temporary connectivity if workloads must communicate during migration. Select a transfer approach suited to data volume, bandwidth, latency, and downtime constraints.
6. Migrate a representative pilot, validate functionality and performance, then execute migration waves with documented acceptance criteria.
7. Cut over traffic, monitor both application and platform signals, and retire source services only after the rollback window and approvals.

### Key considerations

- Service names may look similar while capabilities, APIs, limits, and failure behavior differ. Validate the target design rather than assuming a one-to-one replacement.
- Include data egress cost, transfer duration, bandwidth, encryption, and source-service dependencies in the plan.
- Some applications need redesign to use OCI managed services or to meet performance, availability, and security requirements.

**Typical use cases:** Cloud exit, provider consolidation, OCI adoption, or application modernization.

## 4. On-premises data center to OCI

### Scenario

Move applications and infrastructure from a private data center into OCI, either in a single migration wave or through a hybrid transition.


```mermaid
graph LR
  subgraph DC[On-premises data center]
    D1[Applications]
    D2[Databases and storage]
    D3[Identity, DNS, operations]
  end
  subgraph OCI[OCI region]
    DRG[Dynamic Routing Gateway]
    VCN[VCN and subnets]
    APP[Compute or platform services]
    DATA[Database and storage]
    DRG --> VCN
    VCN --> APP
    VCN --> DATA
  end
  D1 -->|Private connectivity| DRG
  D2 -->|Initial copy and synchronization| DATA
  D3 -. integrate and transition .-> OCI
```

### Reference image: hybrid connectivity

The following Oracle Architecture Center diagram illustrates on-premises connectivity patterns into OCI. Use it as a visual reference; adapt the topology to your network, resilience, and security requirements.

![Oracle reference architecture: on-premises to OCI connectivity](https://docs.oracle.com/en/solutions/oci-best-practices-networking/img/example-connect-premise-db-oci.png)

[Open the Oracle reference architecture and networking guidance](https://docs.oracle.com/en/solutions/oci-best-practices-networking/define-workload-requirements1.html).

### Procedure

1. **Discover:** Inventory servers, databases, storage, network segments, DNS, identity, firewalls, certificates, batch jobs, and external integrations.
2. **Map dependencies:** Identify upstream and downstream systems, ports, protocols, service accounts, data owners, maintenance windows, and application criticality.
3. **Select a migration strategy:** Choose rehost, replatform, refactor, retain, or retire for each workload. Define sequencing and wave boundaries.
4. **Design hybrid connectivity:** Plan non-overlapping IP ranges, routing, DNS resolution, firewall policy, and redundant connectivity. Select OCI FastConnect, Site-to-Site VPN, or an appropriate combination based on requirements.
5. **Build the OCI landing zone:** Configure tenancy and compartments, IAM, VCNs, gateways, security controls, keys, logging, backups, monitoring, and quotas.
6. **Move and synchronize data:** Select a workload-appropriate transfer or replication method. Measure throughput and prove the final synchronization can complete within the outage window.
7. **Deploy and test applications:** Validate application and database behavior, identity, network paths, performance, backup/restore, and operations runbooks.
8. **Cut over:** Confirm change approval, pause writes if required, perform final synchronization, change DNS or traffic routing, and verify service owner acceptance.
9. **Stabilize and close:** Monitor through the agreed hypercare period, preserve rollback capability, then decommission source systems only after approval.

### Migration strategy definitions

| Strategy | Meaning | Example decision |
|---|---|---|
| **Rehost** | Move with minimal application changes | Suitable when speed is prioritized and the OS/runtime is supported |
| **Replatform** | Make limited platform changes | Use a managed database or adjust the runtime without redesigning the application |
| **Refactor** | Redesign or substantially modernize | Use when business or technical goals justify application change |
| **Retain** | Keep the workload in its current environment | Use when dependencies, policy, or economics block migration |
| **Retire** | Decommission the workload | Use when the application is obsolete or duplicated |

**Typical use cases:** Data-center exit, capacity expansion, cloud adoption, or disaster recovery.

## Common migration lifecycle

| Phase | Main activities | Exit gate |
|---|---|---|
| **1. Discover** | Inventory assets, owners, dependencies, data, and constraints | Scope and ownership agreed |
| **2. Assess** | Classify risk, readiness, compatibility, cost, RTO/RPO, and downtime | Migration approach approved |
| **3. Plan** | Sequence waves, assign owners, prepare change and rollback plans | Runbook reviewed |
| **4. Design** | Finalize target architecture, identity, network, security, and operations | Architecture approved |
| **5. Build** | Provision and secure target foundations; test connectivity | Target ready for workload |
| **6. Migrate** | Transfer data and deploy or convert workloads | Migration tasks completed |
| **7. Validate** | Test integrity, functionality, security, performance, and recovery | Business and technical acceptance |
| **8. Cut over** | Execute approved traffic and data transition steps | Service owner confirms live service |
| **9. Stabilize** | Monitor, resolve issues, and exercise rollback if needed | Hypercare exit approved |
| **10. Decommission** | Retire source after retention, approval, and rollback windows | Records and ownership updated |

## Migration readiness checklist

- [ ] Source and target owners, scope, and business impact are documented.
- [ ] Application, network, identity, data, and operational dependencies are mapped.
- [ ] Target service availability, quotas, architecture, security, and costs are confirmed.
- [ ] IP addressing, routing, DNS, firewall rules, and connectivity are tested.
- [ ] Data transfer method, encryption, integrity checks, and synchronization are defined.
- [ ] RTO, RPO, outage window, and acceptance criteria are agreed with service owners.
- [ ] Monitoring, backups, alerting, support contacts, and operational runbooks are ready.
- [ ] Change approvals, communications, responsibilities, and migration schedule are confirmed.
- [ ] Cutover steps are timed and rehearsed where practical.
- [ ] Rollback triggers, decision owner, and recovery steps are documented.
- [ ] Post-migration validation and hypercare duration are defined.
- [ ] Source decommissioning and data-retention approvals are recorded.

## Parameters to capture in the runbook

| Parameter | Definition / planning question |
|---|---|
| **RTO** | How long can the service be unavailable before recovery is required? |
| **RPO** | How much data loss, measured in time, can the business accept? |
| **Downtime window** | When may service be interrupted, and for how long? |
| **Data volume** | How much data must be transferred, and how quickly can it change? |
| **Available bandwidth** | What sustained throughput is available after accounting for other traffic? |
| **Security** | Which IAM policies, network controls, encryption keys, and audit requirements apply? |
| **Rollback** | What conditions trigger rollback, who decides, and how is source service restored? |
| **Acceptance** | Which owners approve functionality, integrity, performance, and security after cutover? |

## Sources and further reading

- [OCI networking design: workload, hybrid connectivity, and multi-region considerations](https://docs.oracle.com/en/solutions/oci-best-practices-networking/define-workload-requirements1.html)
- [OCI Architecture Diagram Toolkit](https://docs.oracle.com/en-us/iaas/Content/General/Reference/graphicsfordiagrams.htm)

---

**Document note:** Architecture figures are reference examples, not production designs. Confirm current OCI service behavior and regional availability, and obtain application-owner approval before migration.