# Subnet Migration in OCI

## What is Subnet Migration?

Subnet migration means moving resources (servers, applications, databases, etc.) from one subnet to another subnet to meet new networking, security, or business requirements.

In OCI, you cannot directly move an existing VNIC from one subnet to another. Usually, subnet migration involves:

* Creating a new subnet.
* Creating a new VNIC in the target subnet or recreating the instance.
* Updating routes, security rules, and application configurations.


### Why is Subnet Migration Needed?

**1. Security Improvement**

Move servers from a Public Subnet to a Private Subnet for better security.

**Example:**

Initially, the application server was deployed in a public subnet. Later, the company decides it should not be accessible from the internet, so it is migrated to a private subnet.

2. Network Redesign

When the existing IP range is insufficient or the network architecture changes.

**3. Environment Separation**

Separating Development, Testing, and Production environments into different subnets.

**4. Compliance Requirements**

Some applications or databases must reside in isolated private networks.

## How is Subnet Migration Done?

**Example Scenario**

**Current Setup:**

Bastion Server → Public Subnet (10.0.1.0/24)

**Target Setup:**

App Server → Private Subnet (10.0.2.0/24)

**Steps**

* Create the new subnet.
* Configure Route Tables.
* Configure Security Lists or NSGs.
* Create a secondary VNIC in the target subnet or launch a new instance.
* Migrate application traffic and update configurations.
* Test connectivity.
* Remove old subnet dependencies.

**Common Pitfalls to Avoid**

❌ Overlapping CIDR blocks

❌ Forgetting route tables or NSGs

❌ Hardcoded IPs in applications

❌ Assuming subnet can be edited in-place