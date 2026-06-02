## 1. Navigate to Networking → Virtual Cloud Networks (VCN) → Select VCN → Select Routing → Click Create Route Table.

<img width="1387" height="657" alt="image" src="https://github.com/user-attachments/assets/c7b0125a-0bfd-4849-9c26-511b4a805d61" />
<img width="1582" height="622" alt="image" src="https://github.com/user-attachments/assets/0895d43f-43e1-4a3a-a79d-74c54950ffe5" />

Inside Create Route Table Give name Select compartment Click on create
<img width="1546" height="783" alt="image" src="https://github.com/user-attachments/assets/931ab347-d838-435a-a874-0e87604e9204" />

Inside Create Route Table Give name Select compartment Click on create

<img width="1888" height="814" alt="image" src="https://github.com/user-attachments/assets/4434635a-678c-434f-bce5-bdb979ca135d" />

2. To add rule in route table, click on custom newly created route table

<img width="1563" height="628" alt="image" src="https://github.com/user-attachments/assets/dbd179dc-2aac-46de-86b4-1feb535aab14" />

Click on Route Rule then add Route Rules

• Select target type

• Destination CIDR Block: 0.0.0.0/0

• Select Target Internet Gateway compartment

• Target Type: NAT Gateway

Click Add Route Rules

<img width="1877" height="781" alt="image" src="https://github.com/user-attachments/assets/dd1c96a2-c662-4be5-aa56-26c933f91619" />
<img width="1877" height="781" alt="image" src="https://github.com/user-attachments/assets/dd1c96a2-c662-4be5-aa56-26c933f91619" />
<img width="1545" height="672" alt="image" src="https://github.com/user-attachments/assets/3da54f32-edc6-4635-9cfe-f7f02b473840" />

To attach the Route Table to subnet-

## ## ## Go to the subnet, select public subnet and attach the newly created custom route table.
<img width="1577" height="805" alt="image" src="https://github.com/user-attachments/assets/028df965-e2be-4794-bb88-f81e2f91765e" />

Click on Edit

<img width="1610" height="612" alt="image" src="https://github.com/user-attachments/assets/a0660d96-a772-4130-a83d-d41f7d65693a" />
<img width="1610" height="612" alt="image" src="https://github.com/user-attachments/assets/a0660d96-a772-4130-a83d-d41f7d65693a" />
<img width="1610" height="612" alt="image" src="https://github.com/user-attachments/assets/a0660d96-a772-4130-a83d-d41f7d65693a" />

Select Custom Route Table and Click Save Changes
<img width="1506" height="797" alt="image" src="https://github.com/user-attachments/assets/5a4f84fc-6be5-4a57-9277-048b01bf3a8c" />


### ### ### Our Custom Route Table successfully attached to public subnet
<img width="1543" height="786" alt="image" src="https://github.com/user-attachments/assets/7155ea35-b209-4849-8898-c97860d9584a" />

