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

<img width="1420" height="637" alt="image" src="https://github.com/user-attachments/assets/c8b5857d-2e6b-456b-ad4d-80150e05f6cd" />

Give Destination IP (app-server) Private IP

<img width="1732" height="607" alt="image" src="https://github.com/user-attachments/assets/764b2dfe-ac22-4204-ba2c-89ee9676f897" />

then choose the option bi-directional and then run the analysis.

<img width="1838" height="803" alt="image" src="https://github.com/user-attachments/assets/bfa91ace-29aa-4fb2-a1bd-6d4c8cef0eea" />
<img width="872" height="660" alt="image" src="https://github.com/user-attachments/assets/3c956899-a7cf-4dde-a7ef-4dd08a627f1b" />


after apply all above approach you will get this reachability.

Example
<img width="1843" height="562" alt="image" src="https://github.com/user-attachments/assets/7bf0afa4-988d-42d0-a4e0-d754c54f15f2" />




