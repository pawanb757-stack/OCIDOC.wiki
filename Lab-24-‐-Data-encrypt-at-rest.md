 # What is “Data Encryption at Rest” in OCI?

 In Oracle Corporation OCI (Oracle Cloud Infrastructure), Encryption at Rest means:

 Data is automatically converted into a secret coded format while it is stored inside cloud storage, disks, databases, or backups.

If someone steals the storage disk or accesses raw storage illegally, they cannot read the data without the encryption key.

****Simple Real-Time Example****

****Imagine****:

Your company stores employee salary data in OCI Database.

A hacker somehow accesses the physical storage disk.

****Without encryption:****

Hacker can directly read all data.

****With encryption at rest:****

Data looks like random unreadable text.

****Example:****

****Original Data****;   Employee Salary = 50000

****Encrypted Data**** ;  X8#kP@92Lm!Q

Only authorized systems with the correct key can decrypt and read it.


<img width="812" height="422" alt="image" src="https://github.com/user-attachments/assets/c54dff0a-bc93-40ec-8df2-bd2cb8d8d762" />

<img width="696" height="487" alt="image" src="https://github.com/user-attachments/assets/fc0d0d9c-06b7-49ea-a598-9d8a2692aa9c" />

# # Types of Encryption at Rest in OCI

### ### 1. Oracle-Managed Keys (Default)

****OCI automatically creates and manages encryption keys.****

****Features****

Easy to use

No manual key management

Best for beginners

**** Example****

A small company storing website files securely without managing keys manually.

 ## ## 2. Customer-Managed Keys (Vault Service)

****You create and control your own encryption keys using OCI Vault.****

****Features****

Full control

Key rotation possible

Higher security

Real-Time Example

A bank storing financial records where company policy requires control over encryption keys.

### ### OCI Vault and Encryption

****OCI uses Vault Service to:****

Create keys

Store keys securely

Rotate keys

Manage access

<img width="1001" height="312" alt="image" src="https://github.com/user-attachments/assets/f10e9bfd-b6c8-4eb0-920c-4a4cbacab6f9" />
<img width="1001" height="312" alt="image" src="https://github.com/user-attachments/assets/f10e9bfd-b6c8-4eb0-920c-4a4cbacab6f9" />

