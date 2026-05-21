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

2.Click on Create Bucket, fill in all the details required to create a bucket(## bucket name;# Test_bucket-20260510)

<img width="1382" height="590" alt="image" src="https://github.com/user-attachments/assets/bce65e94-0633-475d-98c8-0a0fed70b1c2" />
3.Next, enable auto tiering and select Encrypt using Oracle managed keys.
<img width="1872" height="782" alt="image" src="https://github.com/user-attachments/assets/ccc8c3aa-aced-4a64-a2c0-8ad88de77382" />

4.Hit the create bucket
<img width="1885" height="782" alt="image" src="https://github.com/user-attachments/assets/47087ceb-16d2-4be9-aee2-ddea42c43ff9" />

<img width="1530" height="761" alt="image" src="https://github.com/user-attachments/assets/bbab5011-c0ca-481b-81dc-72ec7ded8209" />

5.In the Objects , select your files by clicking the select files link or by dragging and dropping them.
<img width="1617" height="587" alt="image" src="https://github.com/user-attachments/assets/012f380e-519a-4897-b2c1-eb13f220a587" />
<img width="497" height="290" alt="image" src="https://github.com/user-attachments/assets/bbc6fe6e-5ee4-4d70-acdb-a6a96183b4f7" />
<img width="1787" height="723" alt="Screenshot 2026-05-11 124227" src="https://github.com/user-attachments/assets/6001f0a6-4c69-4e29-bbbd-6fc7e60c05f8" />

<img width="1901" height="712" alt="Screenshot 2026-05-11 124505" src="https://github.com/user-attachments/assets/d5699fe4-6843-4ae7-8f45-291030f20b61" />

# How to give PAR request
step 1: select your bucket.
<img width="1857" height="527" alt="Screenshot 2026-05-11 125111" src="https://github.com/user-attachments/assets/1ff6b422-40e4-4cf9-b1d9-5ad559b796d7" />

step 2: click Management under Resources and click create Pre-Authenticated Request.
<img width="1701" height="760" alt="image" src="https://github.com/user-attachments/assets/88abc62f-58dd-4e31-b84a-5733dd397d80" />

3. Choose the Access Type and the Permitted Actions.
Object Name : It should be exactly same as the object uploaded.
<img width="1872" height="762" alt="Screenshot 2026-05-12 111458" src="https://github.com/user-attachments/assets/a4bd2837-67f9-49fe-a4ab-8a1d22ff83d5" />
step 4: After clicking on Create Pre-Authenticated Request, Copy the URL immediately from the dialog box, as it will not be shown again after you close it.
<img width="1506" height="757" alt="image" src="https://github.com/user-attachments/assets/a9d37e99-a224-431c-9474-13b39e8e7b2b" />
<img width="1562" height="670" alt="image" src="https://github.com/user-attachments/assets/15b07ebd-66c5-4663-b5cf-2bbc5b55d60f" />
Just share this URL with the person you want to give access to for that particular object. They only need to copy that address and paste it into Google to open the object. They can execute read/write actions depending on the access type given to them

 # Lifecycle Rule

A lifecycle rule in a bucket (like in Oracle Cloud Infrastructure) is a way to automatically manage your files over time — kind of like setting up a cleaning schedule for your digital storage.

This could be:

Move to archive (for long-term, cheaper storage)
Delete (to free up space)
Move to infrequent access (if you don’t use the file often)
In the screen below, you can see that Auto-Tiering is enabled
<img width="1582" height="777" alt="image" src="https://github.com/user-attachments/assets/8228f9d9-661c-4f38-bf8b-23b1e44058dd" />
<img width="1572" height="717" alt="image" src="https://github.com/user-attachments/assets/07c7fc3d-c5e4-40cc-9bd3-66e435fd64c4" />
<img width="1886" height="767" alt="image" src="https://github.com/user-attachments/assets/a682fe51-dc56-46bb-9085-5cca8a547710" />

## write number of days, enabled state and click on create

<img width="1837" height="757" alt="image" src="https://github.com/user-attachments/assets/9274852d-f1ad-4237-b72f-638f08c1d6e8" />

Lifecycle policy rule is created
<img width="1607" height="715" alt="image" src="https://github.com/user-attachments/assets/c8ba1c61-f2fb-4ba4-94a2-a3910716a7e1" />

# Step 5 : Create Retention rule

A retention rule in an OCI bucket is like putting a “do not delete or change” sticker on your files — for a set amount of time.

During that time, nobody can delete or change those files — not even admins.

You can choose between: (a) Time-bound rules (e.g. keep for 90 days) (b) Indefinite rules (keep forever until you remove the rule) And if you lock the rule, it becomes permanent — even Oracle Support can’t undo it. So it’s powerful, but you’ve got to use it carefully.

Under Resources, select Retention rule, and then click Create rule. fill all the details and click create

<img width="1522" height="717" alt="image" src="https://github.com/user-attachments/assets/5c7dc330-d70d-491f-9bd5-83a6b9519aa8" />

<img width="1887" height="790" alt="image" src="https://github.com/user-attachments/assets/33f34073-90b1-4a4a-aa5d-bff8f0a6cdb1" />

# Retention rule is created

<img width="1537" height="442" alt="image" src="https://github.com/user-attachments/assets/cfe0962f-0030-46cf-a343-d0422e57b431" />


