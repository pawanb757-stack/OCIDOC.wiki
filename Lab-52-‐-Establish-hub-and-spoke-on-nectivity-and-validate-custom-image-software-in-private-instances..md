# Dynamic Routing Gateway (DRG) Overview

setup:

**MANUAL_VCN** acts as the Hub VCN, hosted in the HUB_NETWORK_COMPARTMENT.

**AMAZON_VCN** acts as the Spoke VCN, hosted in the AMAZON_NETWORK_COMPARTMENT.

A Dynamic Routing Gateway (DRG) serves as the central routing component, providing transit connectivity between the Hub and Spoke networks.

A Bastion Server in the Hub VCN is used to validate connectivity to a private instance located in the Spoke VCN.


**Dynamic Routing Gateway (DRG)**
A Dynamic Routing Gateway (DRG) is a virtual router in Oracle Cloud Infrastructure (OCI) that provides a centralized connectivity point between Virtual Cloud Networks (VCNs), on-premises networks, and other supported network environments.

In a Hub-and-Spoke architecture, the DRG acts as the central connectivity point through which traffic can be routed between the Hub VCN and multiple Spoke VCNs.

The DRG uses DRG Route Tables to determine how traffic is forwarded between its attachments. VCN Route Tables determine when traffic should be sent to the DRG.

Key benefits:

• Centralized network connectivity

• Private communication between connected networks

• Scalable Hub-and-Spoke architecture

• Centralized routing management


##  Hub and Spoke Connectivity
Step 1 – Verify Existing Hub and Spoke VCNs
Verify the existing Hub and Spoke VCNs in the OCI Console.

**Hub VCN**

• VCN CIDR: 10.0.0.0/24

• Public Subnet 10.0.0.0/25

• Private Subnet: 10.0.0.128/25

**Spoke VCN**

• VCN CIDR: 10.0.1.0/24

• Private Subnet: 10.0.1.0/25

<img width="1368" height="661" alt="image" src="https://github.com/user-attachments/assets/c3783a88-f7c2-45af-9629-a48346ccd98f" />
 

Verify that the DRG is in the Available state.
<img width="1587" height="545" alt="image" src="https://github.com/user-attachments/assets/9ff6a004-506c-449a-baa4-aada39b9ae7e" />

tep 6 – Configure the Hub Security List
Navigate to the Security List associated with the Hub Public Subnet.

Add an Egress Rule:

Protocol: ICMP

Destination CIDR: 10.0.1.0/25

Step 7 – Configure the Hub Route Table
Navigate to the Route Table associated with the Hub Public Subnet.

Add:

Destination CIDR: 10.0.1.0/25

Target Type: Dynamic Routing Gateway

Target: hub_drg

Step 8 – Configure the Spoke Security List
Navigate to the Security List associated with the Spoke Private Subnet.

Add an Ingress Rule:

Protocol: ICMP

Source CIDR: 10.0.0.0/25

Step 9 – Configure the Spoke Route Table
Navigate to the Route Table associated with the Spoke Private Subnet.*

Add:

Destination CIDR: 10.0.0.0/25

Target Type: Dynamic Routing Gateway

Target: hub_drg

This provides the return path from the Spoke private subnet to the Hub subnet.

Step 10 – Validate Hub-to-Spoke Connectivity
Log in to the Bastion Server located in the Hub Public Subnet

Validate Hub-to-Spoke Connectivity
Log in to the Bastion Server located in the Hub Public Subnet.

        ping <private_server_ip_add>
<img width="812" height="436" alt="image" src="https://github.com/user-attachments/assets/9d5e3ed6-62c9-4fda-8761-122fe5ae38e9" />

**SSH Connectivity and Custom Image Validation**
Step 1 - While creating the private instance, add the required SSH public key under the SSH Keys, Verify that the instance is created with the required public key.



Step 2- Configure SSH Key on the Bastion Server

Store the key under:

          vi ~/.ssh/pvrivatekey.pem
Validate it

      cat vi ~/.ssh/privatekey.pem



SSH from Bastion Server to the Private Instance

ssh -i ~/.ssh/private.pem opc@10.0.1.2



<img width="1331" height="402" alt="image" src="https://github.com/user-attachments/assets/4cf6fcaa-61ce-4828-8fcf-d960b709fd14" />

alidate the Custom Image Software
After logging in to the private instance, verify that the required software included in the custom image is available.

           systemctl status <service-name>

<img width="821" height="485" alt="image" src="https://github.com/user-attachments/assets/51fff69d-42e3-4e80-ac7b-39283933a22e" />

