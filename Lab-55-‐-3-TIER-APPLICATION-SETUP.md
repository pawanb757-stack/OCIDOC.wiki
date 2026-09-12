# How Communication Works

The important point for an OCI interview is:

Users should not directly access the Application or Database Tier.

For example:

                      Internet
                        |
                        ↓
                  Load Balancer
                        |
                        ↓
                   Web Servers
                        |
                        ↓
              Application Servers
                        |
                        ↓
                    Database




# OCI Network Design

A typical OCI design could look like this

                     INTERNET
                         |
                         ↓
                Internet Gateway
                         |
                ┌───────────────┐
                │ Load Balancer │
                └───────┬───────┘
                        |
                ┌───────▼───────┐
                │  Public Subnet│
                │   Web Tier    │
                └───────┬───────┘
                        |
                        ↓
                ┌───────────────┐
                │ Private Subnet│
                │ Application   │
                │     Tier      │
                └───────┬───────┘
                        |
                        ↓
                ┌───────────────┐
                │ Private Subnet│
                │ Database Tier │
                └───────────────┘



# 3-Tier Application Architecture
Overview
This lab demonstrates the implementation of a **3-Tier Application Architecture **.

The application infrastructure is divided into three separate tiers:

**Web Tier** – Provides the public entry point through an OCI Load Balancer.

**Application Tier **– Hosts the application servers in a private subnet.

**Database Tier** – Hosts the database server in a separate private subnet.

Each tier is isolated using dedicated Subnets, Route Tables, and Security Lists.

The lab also demonstrates how to configure network routing, security rules, Load Balancer backend servers, health checks, and communication between the Application and Database tiers.

**Main OCI Components**
* Virtual Cloud Network (VCN)

* Web Subnet

* Application Subnet

* Database Subnet

* Route Tables

* Security Lists

* Internet Gateway

* NAT Gateway

* Load Balancer

* Application Servers


## Steps to set up Single-Tier Application

1. Provision an instance and login to the server

<img width="812" height="465" alt="image" src="https://github.com/user-attachments/assets/36620c61-59e0-4547-bdca-746aeaac76ed" />

2. First we need to ensure that apache software is installed.

     yum install httpd -y  
  
<img width="882" height="261" alt="image" src="https://github.com/user-attachments/assets/ce6de399-fba0-4b5f-a8bd-e6a4f42d01bb" />
<img width="817" height="522" alt="image" src="https://github.com/user-attachments/assets/a0cf5d0b-b833-42a0-aabf-4275f3a886a0" />

3.Start and Enable Apache

   
            systemctl start httpd

              systemctl enable httpd



**Verify:**

       systemctl status httpd

<img width="797" height="515" alt="image" src="https://github.com/user-attachments/assets/35d8e444-59ed-4427-a809-78417fb3ff94" />

**Step — Create the Website**

              cd /var/www/html
              
            vi index.html
Add:

:wq! → Save and exit.

<img width="805" height="127" alt="image" src="https://github.com/user-attachments/assets/af2ea606-fc14-4e0a-ae0a-068a8479aa3a" />

Now we will have to use the public ip of instance to open the application on browser

<img width="1227" height="781" alt="image" src="https://github.com/user-attachments/assets/931331be-5feb-49ef-ac38-d743e328fc16" />

Since there is an error reaching the site. we will troubleshoot the problem
let's check sl rule in public subnet(bastion server)

**source** 0.0.0.0/0
**protocol** TCP
**Destination Port** 80

<img width="1502" height="526" alt="image" src="https://github.com/user-attachments/assets/203f5e0a-b850-4759-aba1-00a7c8fc529b" />

Verify Route Table

<img width="1307" height="656" alt="image" src="https://github.com/user-attachments/assets/fd9ef7b0-f36c-4b2a-8859-4f1f1f9f1aab" />

Verify Port 80

       ss -lntp | grep :80

Port 80 should be in the LISTEN state.

<img width="777" height="320" alt="image" src="https://github.com/user-attachments/assets/aa31f7c1-84d6-49de-9796-f742c3489142" />







private subnet(amazon vcn)

<img width="1057" height="535" alt="image" src="https://github.com/user-attachments/assets/cad37841-f1da-452e-8853-22e10944a536" />

Provisioning Multi-Tier Subnets, Route Tables, and Custom Security Lists

<img width="1549" height="625" alt="image" src="https://github.com/user-attachments/assets/1ae04c85-aa12-4129-9b81-8e2fe97456e3" />


Created a dedicated route table and custom security list for each subnet and attached them to their respective subnets.

<img width="1540" height="562" alt="image" src="https://github.com/user-attachments/assets/65bb472f-e1d6-4b06-b9a5-62abaf2ee093" />

<img width="1572" height="606" alt="image" src="https://github.com/user-attachments/assets/6f22d16c-c10d-41ef-9a00-b0ad73b99ad8" />


Private subnet
a) custom SL of pvt subnet(amazon spoke vcn)


<img width="1532" height="550" alt="image" src="https://github.com/user-attachments/assets/4ac4b4d6-4de7-4fc8-aa7c-aff15732ed74" />


b) custom RT of pvt subnet

<img width="1501" height="535" alt="image" src="https://github.com/user-attachments/assets/11e19663-00db-48b8-9636-2f4c60c272ee" />


