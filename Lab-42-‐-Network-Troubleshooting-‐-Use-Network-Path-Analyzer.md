## What is Network Path Analyzer?

Network Path Analyzer is a network troubleshooting tool in Oracle Corporation Cloud Infrastructure (OCI) that analyzes the network path between a source and a destination resource.

It checks whether traffic can travel successfully and identifies where it is blocked.

### Why do we use Network Path Analyzer?

When there is a connectivity issue between two resources, manually checking Security Lists, NSGs, Route Tables, and Gateways can take a lot of time.

Network Path Analyzer helps by:

* Finding the exact point where traffic is blocked.
* Validating network configurations.
* Reducing troubleshooting time.
* Providing a visual network path.
* Helping administrators quickly identify misconfigurations.

**With Network Path Analyzer**
1. Open OCI Console.
1. Navigate to Network Path Analyzer.
1. Select:
1. Source: bastion_server Server
1. Destination: app_ Server
1. Protocol: TCP
1. Port: 22
1. Run the analysis.

**Steps to Use Network Path Analyzer**

<img width="1587" height="542" alt="image" src="https://github.com/user-attachments/assets/58ebf360-2ed5-4cbd-bf29-6aaf72f7abad" />

Network Path Analyzer via Networking > Network Command Center > Network Path Analyzer

<img width="1834" height="695" alt="image" src="https://github.com/user-attachments/assets/be45e642-bf4f-48f7-8f0d-cd1946b581f3" />
<img width="1592" height="552" alt="image" src="https://github.com/user-attachments/assets/618fd8e1-8dcc-4305-9653-69bff142b0c7" />
<img width="1737" height="625" alt="image" src="https://github.com/user-attachments/assets/2d66464e-4905-4a99-ae34-3398c15da658" />

Give Source Ip (bastion-server) private IP 

<img width="1712" height="688" alt="Screenshot 2026-06-20 212738" src="https://github.com/user-attachments/assets/39268d6f-5e4f-4da1-b69b-184a9519ca80" />
Give Destination IP (app-server) Private IP

<img width="1287" height="612" alt="Screenshot 2026-06-20 212805" src="https://github.com/user-attachments/assets/3a3ea97b-c0e0-4eb4-b765-ed97a44b07c8" />

then choose the option bi-directional and then run the analysis.

<img width="1837" height="763" alt="Screenshot 2026-06-19 200906" src="https://github.com/user-attachments/assets/d6609ed1-d36b-4d11-8333-0fddfb2668d8" />


<img width="1472" height="592" alt="image" src="https://github.com/user-attachments/assets/f3c4caca-e054-4089-8338-1449140fa001" />

<img width="590" height="555" alt="image" src="https://github.com/user-attachments/assets/bceabbaa-e346-4876-931b-a65199d5ded1" />

<img width="1722" height="435" alt="image" src="https://github.com/user-attachments/assets/7307347b-a4ff-439f-9344-197726aa3aaf" />

<img width="1482" height="377" alt="image" src="https://github.com/user-attachments/assets/1636b43f-141b-4e37-b0dd-a7a49fb5edc6" />

<img width="1617" height="372" alt="image" src="https://github.com/user-attachments/assets/46726857-820f-425a-bd02-65a5e8a46049" />







