# Th 12 ‐ Document different scenario & steps for migration

**Lab overview:** A concise guide to planning workload moves into or across Oracle Cloud Infrastructure (OCI). Use the steps as a planning checklist; select migration tools for the specific source service and workload.

## Migration lifecycle

```mermaid
graph LR
  A[Discover] --> B[Assess] --> C[Design] --> D[Build] --> E[Migrate] --> F[Test] --> G[Cut over] --> H[Monitor]
```

## 1. Same tenancy, different OCI regions

Move a workload between regions within one tenancy. Recreate or verify regional networking, IAM policies, keys, quotas, and service availability.

```mermaid
graph LR
  subgraph T[Same tenancy]
    A[Source region
Application and data] -->|Replicate and deploy| B[Target region
Application and data]
  end
```

**Steps:** Assess dependencies → plan the target VCN and security → replicate data and deploy → test → switch DNS or traffic → monitor and retain rollback.

## 2. OCI tenancy to OCI tenancy

Move workloads between separate tenancies. Plan target IAM, compartments, networking, keys, ownership, and a service-specific transfer or rebuild method.

```mermaid
graph LR
  A[Source tenancy
Workloads and data] -->|Approved migration method| B[Target tenancy
Recreated resources]
```

**Steps:** Inventory resources and owners → prepare target tenancy → set up limited connectivity if needed → migrate and validate → cut over → remove temporary access.

## 3. Other cloud to OCI

Map source capabilities to OCI and check feature gaps, data-transfer time, network requirements, licensing, security, and cost.

| Source | OCI example |
|---|---|
| Virtual machines | Compute |
| Virtual network | VCN |
| Object / block storage | Object Storage / Block Volume |
| IAM and keys | OCI IAM / Vault |
| Load balancer and monitoring | OCI Load Balancer / Monitoring |

**Steps:** Discover and map → choose rehost, replatform, refactor, retain, or retire → build the OCI landing zone → pilot → migrate in waves → test and cut over.

## 4. On-premises to OCI

Move from a data center to OCI, with hybrid connectivity during transition where required.

```mermaid
graph LR
  A[Data center
Apps and data] -->|VPN or FastConnect| B[DRG and VCN] --> C[OCI compute and data services]
```

![Oracle reference architecture for on-premises connectivity to OCI](https://docs.oracle.com/en/solutions/oci-best-practices-networking/img/example-connect-premise-db-oci.png)

**Steps:** Discover assets and dependencies → select migration strategy → design IP, routing, DNS, and connectivity → build OCI foundations → transfer and synchronize data → test → cut over → monitor before decommissioning the source.

## Readiness checklist

- [ ] Owners, scope, dependencies, and target architecture are agreed.
- [ ] IAM, network, security, data transfer, backups, and monitoring are ready.
- [ ] RTO, RPO, downtime window, and acceptance criteria are recorded.
- [ ] Cutover, rollback triggers, and post-migration checks are documented.
- [ ] Decommission only after validation, approval, and the rollback period.

**Terms:** RTO = recovery time objective; RPO = recovery point objective.

**Reference:** [OCI hybrid and multicloud networking guidance](https://docs.oracle.com/en/solutions/oci-best-practices-networking/define-workload-requirements1.html).