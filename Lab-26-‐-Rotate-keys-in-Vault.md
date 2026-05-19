## In OCI Vault, Key Rotation means replacing an old encryption key with a new encryption key regularly for better security.

### Simple Meaning

Old key → Retired
New key → Active

This process is called Rotate Keys.

### Why Key Rotation Is Needed

**Suppose:**

Your company uses one encryption key for 2 years.

If a hacker somehow gets that key, all encrypted data becomes unsafe.

**By rotating keys regularly:**

Security increases

Risk decreases

Compliance requirements are fulfilled

### Banking Application Example

A bank stores customer data in OCI Database.

Database data is encrypted using a Vault key.Every 3 months, security policy says:
“Create a new encryption key.”

### Rotation does NOT delete old data.

**OCI safely manages:**

Old key versions

New active key version

### Example with Compute Instance

**Suppose:**

One OCI Compute VM stores sensitive files

Block Volume encryption uses Vault key

**After rotation:**

New files use the new encryption key

Old files remain accessible securely

### Types of Rotation
**1.Manual Rotation**

Admin rotates key manually

**2.Automatic Rotation**

OCI rotates keys automatically after a fixed time

# **Steps to rotate key**


Step 1- Open the key that we have created in our vault by selecting the right compartment

<img width="1535" height="752" alt="image" src="https://github.com/user-attachments/assets/01f11864-3d9a-4316-9d45-083e34aa2ee1" />

Step 2- Inside the key select the option Rotate Key
<img width="1566" height="721" alt="image" src="https://github.com/user-attachments/assets/c223e354-e868-4f28-8d6b-fdaa873b8040" />
<img width="1523" height="797" alt="image" src="https://github.com/user-attachments/assets/e1eee793-5503-4c3c-90ec-6147196e4669" />
<img width="781" height="307" alt="image" src="https://github.com/user-attachments/assets/57ecd847-fd05-4abe-89c1-5aff8175cbd7" />
<img width="1567" height="757" alt="image" src="https://github.com/user-attachments/assets/8c4bfdb0-0a6e-4c58-b411-96232ddd9cf8" />

