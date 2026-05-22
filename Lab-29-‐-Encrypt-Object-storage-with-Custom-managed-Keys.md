# Encrypt Object Storage with Customer Managed Keys

Encrypting Object Storage with Customer Managed Keys means securing files and objects stored in Oracle OCI Object Storage using encryption keys that are created, managed, and controlled by the customer through OCI Vault.

Instead of using Oracle Managed Keys, the customer uses their own encryption key from OCI Vault to protect the stored data.

### Motive

Protect files and objects stored in Object Storage
 
Give customers full control over encryption keys

Improve data security and regulatory compliance

Manage encryption centrally using OCI Vault

Secure sensitive business and customer information

### Advantages

Full customer control over encryption keys

Enhanced security and compliance

Better protection for stored objects and files

Centralized key management through OCI Vault

Supports key rotation for improved security

Reduces the risk of unauthorized data access



Whenever the object is accessed, OCI securely retrieves the encryption key from OCI Vault and decrypts the data for authorized users.

**Real-Time Example**

Suppose a bank uploads customer documents and financial reports to OCI Object Storage.

Instead of allowing Oracle to manage the encryption keys, the bank creates and controls its own encryption keys using OCI Vault. This ensures that only authorized systems and users can access the files securely.

Even if someone gains unauthorized access to the storage, the data remains unreadable without the correct encryption key.

Step 1: Open Storage → Object Storage → Buckets

<img width="1897" height="792" alt="image" src="https://github.com/user-attachments/assets/193bdfdc-a213-4891-b301-9dfd9bbfc258" />

Step 2: Create a new bucket or open an existing bucket.

<img width="1890" height="522" alt="image" src="https://github.com/user-attachments/assets/38ba291e-a682-44fc-8a2b-f12e619ab3b9" />

Step 3: Check for Encryption key and Click on Assign.

<img width="1582" height="802" alt="image" src="https://github.com/user-attachments/assets/0b26791a-82d5-443a-a951-b8fda2b69166" />

Step 4: Inside Assign master encryption key

select : Vault , Encryption Key

and here we get policy error

<img width="1527" height="802" alt="image" src="https://github.com/user-attachments/assets/86931ade-2455-420b-bb02-5f48d4cbed95" />

Step 5: Assign policy

Create new policy or click on the existing policy. Here we have policy for vault service. So wee add policy statement only.

Click on create Policy Statements
<img width="1875" height="756" alt="image" src="https://github.com/user-attachments/assets/50560977-f568-4281-bc6f-845dd69318d9" />
<img width="1487" height="807" alt="image" src="https://github.com/user-attachments/assets/14990ef1-47dc-457d-96eb-bf908943a510" />

### Now, assign vault key existing bucket

<img width="1587" height="792" alt="image" src="https://github.com/user-attachments/assets/801a3ca1-1aa9-47d6-b357-24a1d9396ad0" />
