# What is Point-to-Point Connectivity?

### Point-to-Point Connectivity means:

Communication between two systems/resources where one resource directly connects to another resource through proper network rules and routing.

In OCI, successful connectivity mainly depends on:

* Security List (SL)
* Route Table (RT)
* Firewall Rules

## Example

Suppose:

* VM1 = Web Server
* IP: 10.0.1.10
* VM2 = Database Server
* IP: 10.0.2.20

Requirement:

Web Server should connect to Database Server.

For connectivity, we check three things.

**1. Security List (SL)**

Security Lists control:

Who can enter or leave the server/network

Example:

Allow Web Server to access DB port 3306:
<img width="1037" height="156" alt="image" src="https://github.com/user-attachments/assets/ac700cbf-07b6-455a-809f-867b5ee5dd78" />

**Purpose:**

* Allows incoming DB traffic
* Controls allowed communication

 **2. Route Table (RT)**

Route Table controls:

Where packets should travel

Example:

          Destination: 10.0.2.0/24
          Target: Local Route
**Purpose:**

* Provides network path
* Sends packets correctly

Without route:

Traffic cannot reach destination.

**3. Firewall**

Firewall controls:

OS-level traffic permission

Example Linux firewall:

        sudo firewall-cmd --add-port=3306/tcp

**Purpose:**

* Allows traffic inside server OS
* Extra security layer

<img width="1002" height="392" alt="image" src="https://github.com/user-attachments/assets/4a9d8dc0-235e-4ce5-8784-2114ba52ceba" />

### Troubleshooting Method

If connection fails:

**Step 1:**

Check Security List

**Step 2:**

Check Route Table

**Step 3:**

Check Firewall

**Step 4**:

Test connectivity

         ping IP_Address
         telnet IP_Address Port
## Connectivity = **SL + RT + Firewall + Open Service**