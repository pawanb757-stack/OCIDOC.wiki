# Connect Application Instance in Private Subnet from Jump Server (Public Instance)
 
## Why is it Needed?

Suppose a company has:

**Public Subnet**

* Jump Server (Bastion Host)
* Public IP Available

**Private Subnet**

* Application Server
* Database Server
* No Public IP

**Architecture**

<img width="912" height="316" alt="image" src="https://github.com/user-attachments/assets/7b170fff-ca9b-4e9e-b5d0-59ee3be2f53a" />

## What is a Jump Server?

A Jump Server (Bastion Host) is a server placed in a public subnet that acts as a secure entry point to access servers in private subnets.

Instead of exposing all servers to the internet, only the Jump Server is exposed.

## When is it Used?

**1. Security Requirements**

Private servers should not have public IP addresses.

**2. Compliance**

Organizations require controlled access.

**3. Production Environment**

Application and Database servers are usually placed in private subnets.

**4. Centralized Access**

All administrators use one secure entry point.


2.here we do console level setup for connection

<img width="1555" height="550" alt="image" src="https://github.com/user-attachments/assets/e83e1cfd-be5c-44ba-80f2-20efa8be3ece" />

click on hub-custom-vcn and then click on subnet

<img width="1541" height="671" alt="image" src="https://github.com/user-attachments/assets/5d348a9c-505d-42b0-9c22-89d9b6d23836" />

check the security list and configure the Public subnet and Pvt Subnet Security Rules for connectivity

**Add Rules in Public subnet**

We add here Egress Rules for Traffic go outside

CIDR Range 10.0.1.0/24 (IP CIDR Of Private Subnet)

Protocol - ICMP

We add this because here we try to connect with pvt subnet and our traffic want to go out from the public subnet to pvt subnet.

<img width="1887" height="803" alt="image" src="https://github.com/user-attachments/assets/3912f050-82c5-4552-bd06-36f387604488" />
<img width="1476" height="697" alt="image" src="https://github.com/user-attachments/assets/a6979d9c-53a3-4d49-b121-2214de27d40c" />

**Add Rules in Private Subnet**

<img width="1506" height="682" alt="image" src="https://github.com/user-attachments/assets/61ae4d82-7b62-421a-a71c-4fd2ae42dc37" />

we select CIDR Rang 10.0.0.0/24 (Public Subnet)

Protocol - ICMP

<img width="1886" height="780" alt="image" src="https://github.com/user-attachments/assets/176d5a06-5139-41dc-99a8-8e8b74b16cbf" />

CIDR Rang 10.0.0.0/24 (Public Subnet)

Protocol - TCP

Destination Port - 22

<img width="1690" height="645" alt="image" src="https://github.com/user-attachments/assets/be6f8d1c-7356-47bb-8ec3-36f6c92b2391" />
<img width="1471" height="695" alt="image" src="https://github.com/user-attachments/assets/136939e6-df78-4b1f-a138-a280d790cd72" />

we can see Both the security list configure 

### Now Login in to Public subnet and try to ping Pvt Instance IP

ping 10.0.0.192
As we seen that ping command successfully work here and communication with public subnet.


Update port
Now we Update port in our security list.

To Update Port we first go to the public subnet and update the port 22 in egress rules.

Public Subnet Egress Rules
Destination CIDR - 10.0.1.0/24 (Pvt subnet)

IP Protocol - TCP

Destination Port Range - 22

<img width="1890" height="757" alt="image" src="https://github.com/user-attachments/assets/4ff6ce0b-dbd8-4568-a60d-33709faf6eca" />
<img width="1455" height="612" alt="image" src="https://github.com/user-attachments/assets/8e60b92f-9288-4588-9f94-52cb44a60132" />

Now we update Ingress Rules of Private subnet

Private Subnet Ingress Rules
CIDR Rang 10.0.0.0/24 (Public Subnet)

Protocol - TCP

Destination Port - 22

<img width="1877" height="762" alt="image" src="https://github.com/user-attachments/assets/bbf030e3-d4a9-4054-a4c5-2faa5f710744" />
<img width="1056" height="666" alt="image" src="https://github.com/user-attachments/assets/80e4124b-9eb0-4163-97b6-8a8a1bb1f733" />

adding both Public and Private subnet. We Try to check port Connectivity by the telnet Command in Public Subnet








