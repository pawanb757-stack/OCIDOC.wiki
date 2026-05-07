# What is OCI Object Storage

OCI object storage is a highly scalable, durable, and low-cost storage service designed to store large volumes of unstructured data (such as videos, logs, and backups) in a flat, non-hierarchical structure.

# Core Components

1.Objects: The basic unit of storage, consisting of the data itself, its metadata (descriptive information), and a unique identifier.

2.Buckets: Logical containers used to organize and group objects within a region.

3.Namespace: A top-level container assigned to each tenancy that spans all compartments within a region, ensuring unique bucket names within that namespace

# Key Features

Scalability & Durability: Offers virtually unlimited capacity and "11 nines" (99.999999999%) of data durability by redundantly storing objects across 

multiple servers and domains.

Storage Tiers:

1.Standard (Hot): For data requiring frequent and immediate access.

2.Archive (Cold): A cost-effective option for rarely accessed data that must be preserved long-term.

**Accessibility**: Accessible via the OCI Console, CLI, SDKs, and REST APIs.

Security: Data is encrypted by default both at rest and in transit, with fine-grained access control managed through IAM policies.

Advanced Management: Supports lifecycle management (automated archiving/deletion), object versioning (protection against accidental overwrites), and pre-authenticated requests (sharing data without user credentials).

# Steps to configure object storage
1.Click on the Burger Menu on the left side, select storage, then go to the object storage & archive storage

<img width="1822" height="677" alt="image" src="https://github.com/user-attachments/assets/186f8ff5-8134-48a9-9495-757b3559438b" />
<img width="1890" height="546" alt="image" src="https://github.com/user-attachments/assets/d38faf1e-c66e-48bf-b1aa-87d83d7cff77" />

2.Click on Create Bucket, fill in all the details required to create a bucket
<img width="1877" height="771" alt="image" src="https://github.com/user-attachments/assets/911fe3a0-5906-409c-ba2e-37b5640d8073" />

3.Next, enable auto tiering and select Encrypt using Oracle managed keys.
<img width="1872" height="782" alt="image" src="https://github.com/user-attachments/assets/ccc8c3aa-aced-4a64-a2c0-8ad88de77382" />

4.Hit the create bucket
<img width="1885" height="782" alt="image" src="https://github.com/user-attachments/assets/47087ceb-16d2-4be9-aee2-ddea42c43ff9" />


