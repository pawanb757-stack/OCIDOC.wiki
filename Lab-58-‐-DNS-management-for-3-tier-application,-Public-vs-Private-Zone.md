# DNS Management for 3-Tier Application

## Verify the OCI Load Balancer

* Log in to the OCI Console.

* Navigate to: Navigation Menu → Networking → Load Balancers → Load Balancers

* Open your existing Public Load Balancer.

* Verify:

* State: Active

* Visibility: Public

* Public IP Address: 130.162.53.215

* Backend Set is configured

* Backend server is Healthy


<img width="1905" height="786" alt="image" src="https://github.com/user-attachments/assets/e867a142-0f1a-4eae-956a-f9f1538d0c08" />

Verify the Website Using the Load Balancer IP
Open a browser and access:

      http://130.162.53.215

Verify that the website is accessible.

If the website loads successfully, the Load Balancer → Private Web Instance path is working.

<img width="1896" height="712" alt="image" src="https://github.com/user-attachments/assets/87598006-03c9-4706-9966-6db17555c50e" />

Open GoDaddy DNS Management
1. Log in to GoDaddy.

1. Open your domain.

1. Navigate to: Domain → DNS → DNS Records

1. Click Add New Record.

<img width="1072" height="115" alt="image" src="https://github.com/user-attachments/assets/21bece8a-c4a3-43a3-8a3e-a3824e39b963" />


Test DNS Resolution
Open Command Prompt on your local system or SSH into the private web/application instance.

Run:

        nslookup tickettool.pawanbauri.website



Verify that the domain resolves to the OCI Load Balancer public IP:

<img width="780" height="522" alt="image" src="https://github.com/user-attachments/assets/d6d76d43-b362-4563-a795-1a4d6df94e27" />

Test the Website Using the Domain
Open a browser and enter:

      http://tickettool.pawanbauri.website/

<img width="1821" height="867" alt="image" src="https://github.com/user-attachments/assets/80cd7d7b-7b80-4380-a70d-3916585261c5" />
