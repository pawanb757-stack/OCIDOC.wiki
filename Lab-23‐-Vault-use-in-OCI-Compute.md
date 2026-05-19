# In OCI, Vault is a security service used to securely store and manage,When working with OCI Compute, Vault allows you to protect sensitive information and manage encryption keys used for volumes, applications, or data stored or processed on compute instances.

such as;

Encryption keys

Passwords

Secrets

Certificates

It helps protect sensitive data in OCI Compute instances and other cloud resources.

**Simple Meaning**

Vault = A secure digital locker for important security information.

**Real-Time Example in OCI Compute**

Suppose your company has:

One OCI Compute VM (Linux server)

One application running on it

Database username and password

Instead of storing the database password directly inside the application file, you store it securely in OCI Vault.

**Process**

1.Password stored in OCI Vault

2.Compute instance requests the secret securely

3.OCI Vault sends the secret only to authorized users/apps

4.Application connects to database safely

# Why It Is Important

**Without Vault**:

Passwords may be visible in scripts or files

Hackers can steal credentials

**With Vault:**

Secrets remain encrypted and secure

Access is controlled using IAM policies

**Real-Life Analogy**

Think of Vault like:

A bank locker

Only authorized people can open it with permission


<img width="792" height="290" alt="image" src="https://github.com/user-attachments/assets/ce6d24c8-651c-4548-86af-7db9c4c2eac6" />



# **Steps to create Vault**


Step 1- Click on the Burger Menu in left side, select Identity & Security than go to the Key Management and select the option vault.

<img width="1897" height="802" alt="image" src="https://github.com/user-attachments/assets/209b3c2e-aee7-4bd8-889c-63690f91cb50" />

Step 2- Select the option create vault and provide requested information
<img width="1592" height="702" alt="image" src="https://github.com/user-attachments/assets/0cc3a25a-6a82-418c-9ba1-f574465e9fd0" />

**fill  the Name such as hub_valut & Click on create**
<img width="1907" height="782" alt="image" src="https://github.com/user-attachments/assets/beb1c703-006f-4c0e-ac65-607043ee69e6" />
<img width="1590" height="707" alt="image" src="https://github.com/user-attachments/assets/49f43bf3-20ce-4df6-a096-f05461762145" />

Step 3- Click Master Encryption Keys, then select Create Key. Enter a name, choose the protection type, and click Create.
<img width="1575" height="757" alt="image" src="https://github.com/user-attachments/assets/0462aee6-a7a2-4407-88e9-ab3f60a5be61" />
<img width="1571" height="775" alt="image" src="https://github.com/user-attachments/assets/b745b00a-08f6-4fbc-9612-09a0397dad8e" />


