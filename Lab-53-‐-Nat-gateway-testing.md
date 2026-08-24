## NAT Gateway

### What is NAT Gateway?
NAT Gateway (Network Address Translation Gateway) is a managed OCI gateway that provides outbound Internet connectivity to resources in a private subnet without assigning public IP addresses to those resources.

       Private VM
       10.0.1.10
          ↓
          ↓   Outbound Traffic
          ↓
     NAT Gateway
          ↓
          ↓
      Internet


### Check the Security List / NSG
Now we will verify whether the Security List or NSG associated with the Private Subnet allows outbound traffic.

In OCI Console:

****VCN → Private Subnet → Security****

Under Egress Rules, verify whether there is a rule allowing outbound traffic.

For example:

        Destination: 0.0.0.0/0
        Protocol: All
        Action: Allow


<img width="1547" height="609" alt="image" src="https://github.com/user-attachments/assets/de8c7feb-d43c-474d-ba6d-895917a011a4" />




### Create the NAT Gateway
Now that we have checked the current connectivity, Route Table, and Security List/NSG, we will create the NAT Gateway.

In OCI Console:

**VCN → Resources → NAT Gateways → Create NAT Gateway**

Click Create NAT Gateway.

<img width="1522" height="419" alt="image" src="https://github.com/user-attachments/assets/c6a2791e-6fb5-4156-b7a4-176557a29470" />


## Configure the Route Table
Now we need to tell the Private Subnet to send Internet-bound traffic through the NAT Gateway.

Go to:

**VCN → Private Subnet → Route Table → Route Rules → Add Route Rules**

Add the following rule:

          Destination Type: CIDR
          Destination CIDR Block: 0.0.0.0/0
          Target Type: NAT Gateway
          Target: nat_gw
        
Click Add Route Rules.

<img width="1565" height="702" alt="image" src="https://github.com/user-attachments/assets/87f5d9e3-bd6d-4d9c-8db2-73cffe0ca6b7" />



# Verify Internet Connectivity
After adding the NAT Gateway and the 0.0.0.0/0 route, test the Internet connectivity again from the Private Instance:

          ping google.com
<img width="745" height="322" alt="image" src="https://github.com/user-attachments/assets/6692a165-a24a-4d94-bc26-63aa2f3cc56e" />

The ping is now successful, and we receive replies from google.com

<img width="827" height="517" alt="image" src="https://github.com/user-attachments/assets/cd9c65ab-1661-4b61-9ef3-4e3eea622322" />


