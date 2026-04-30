# Block Volume
A block volume is like an extra hard disk attached to your instance
Used to store data (files, database, applications)

## Backup
A backup is a saved copy of your data
Used for recovery in case of failure or deletion

**So What Does This Option Do?**

“Create Block Volume with Backup” means:

You restore data from an existing backup

And create a new volume with that same data

**Example**

Imagine:

You had a disk with important files
You created a backup
Later, the disk is deleted or corrupted

Now:

You use backup to create a new disk with same data.

****OCI Example****

You had a block volume (Project Data)

You created a backup (daily backup)

Original volume got deleted

 Now:

Go to Block Storage → Backups

Select backup

Click Create Block Volume

New volume is created with same data

**Why It Is Useful?**

 Data recovery

Disaster management

 Safe data storage

Testing (duplicate environment)

Attachment + Formatting + Mounting

When you attach a Block Volume to an instance, the full process has three distinct steps:

<img width="443" height="295" alt="image" src="https://github.com/user-attachments/assets/085baeb4-5819-40c7-a5ef-69bfe046510a" />

Step 1 : Create Block volumes in OCI
<img width="1784" height="807" alt="image" src="https://github.com/user-attachments/assets/8c60ee4e-7d1e-4a86-afba-3eba5933d6aa" />

Apply the right filter i.e. Hub_compute_and_storage_compartment
<img width="1887" height="812" alt="image" src="https://github.com/user-attachments/assets/0620597f-99d4-4ff1-8c2c-ea0185b638cd" />
Fill all the required fields to create Block volume

(a) Enter Block Volume name

(b) Select compartment

(c) select Availability domain (AD must be same as instance)

(d) enter volume size
<img width="1031" height="805" alt="image" src="https://github.com/user-attachments/assets/0c454450-f74e-40b3-8236-0d550d38e1b9" />
<img width="1895" height="650" alt="image" src="https://github.com/user-attachments/assets/72b131fc-9e78-4a5d-b75b-215571d4bbdc" />

Select the right policy. Selecting the backup policy is very important.
<img width="1872" height="777" alt="image" src="https://github.com/user-attachments/assets/08a2249e-e89f-4895-8bd5-ca06cb706668" />
Next, select the Encrypt using oracle-managed keys and then hit "Create block volume"
<img width="1872" height="775" alt="image" src="https://github.com/user-attachments/assets/21eb2ba5-ec31-4861-be07-47361fbe40b0" />
<img width="1653" height="891" alt="image" src="https://github.com/user-attachments/assets/7857c146-77d0-4713-909e-d29f1c7ce246" />
<img width="1907" height="697" alt="image" src="https://github.com/user-attachments/assets/ebf13ac7-1f5c-467d-810a-24f1281c459d" />
**Now the block volume has been created.**

Attach Block volumes in OCI## 
<img width="1562" height="795" alt="image" src="https://github.com/user-attachments/assets/834a7b4b-8e9d-41dc-9c91-d80d371d2028" />

Attachment type should be iSCSI, and Access type Read/Write
<img width="1500" height="792" alt="image" src="https://github.com/user-attachments/assets/f51e5b25-cb5c-4ea7-a0c6-ff6a1083c358" />
Select the instance in which this block volume needs to be attached. Then hit Attach
<img width="1527" height="817" alt="image" src="https://github.com/user-attachments/assets/8db85e7c-4b5b-4ab5-8828-00ee09480a9a" />
<img width="1873" height="738" alt="image" src="https://github.com/user-attachments/assets/8083c9d3-fa25-4e06-87a8-7b04a08fc83e" />

**Now, Will login into putty and check the block volume**

<img width="828" height="537" alt="image" src="https://github.com/user-attachments/assets/01f61f00-8e9f-4809-80bf-2340dbfb1ef3" />
<img width="857" height="496" alt="image" src="https://github.com/user-attachments/assets/8423e130-5191-4bfe-8485-b9380117ceef" />

Attach Block Volume via Putty

Run lsblk command to check the existing volumes in the server
<img width="790" height="493" alt="image" src="https://github.com/user-attachments/assets/1919cab3-0030-463d-ba81-ebd4d8690146" />

To attach new volume,open that particular attached BV in OCI

Go to three dots

select iSCSI commands & information

<img width="1860" height="741" alt="image" src="https://github.com/user-attachments/assets/50cad406-9b1b-41f1-9f0b-0a6b1b155029" />
Copy the Attach Command and execute it on the server.
<img width="1522" height="757" alt="image" src="https://github.com/user-attachments/assets/c9b21cd3-a862-466f-aa98-3fab66e8223c" />
<img width="811" height="516" alt="image" src="https://github.com/user-attachments/assets/9f123f0d-bafb-474f-8bbb-49c99b7264d9" />
<img width="898" height="749" alt="image" src="https://github.com/user-attachments/assets/a2322ea1-49a4-4162-84ef-64b480f1b29f" />
<img width="585" height="62" alt="image" src="https://github.com/user-attachments/assets/fb3fbfc1-b08f-40eb-9647-56c64509a9b6" />
<img width="691" height="263" alt="image" src="https://github.com/user-attachments/assets/38f10496-6143-4ac4-a96d-de609f6f95db" />
<img width="604" height="85" alt="image" src="https://github.com/user-attachments/assets/8375eec1-f85a-4c99-b673-aaf911a16dfe" />
<img width="744" height="473" alt="image" src="https://github.com/user-attachments/assets/3f26e9d5-4fae-4e06-a165-46aed393d74f" />
<img width="787" height="300" alt="image" src="https://github.com/user-attachments/assets/806df0dd-4792-45d3-9a19-5ea9f8274272" />
<img width="808" height="51" alt="image" src="https://github.com/user-attachments/assets/9259b82a-dad4-4da3-afb7-3ce239e2e56f" />
<img width="486" height="32" alt="image" src="https://github.com/user-attachments/assets/b1cdb4eb-cc5f-4141-81fd-3d798fc36172" />
<img width="728" height="514" alt="image" src="https://github.com/user-attachments/assets/47b4c4a0-d43f-49fc-8869-dba80259b4fd" />
<img width="803" height="330" alt="image" src="https://github.com/user-attachments/assets/2c205472-c6e6-419d-b699-cda65ca44fa8" />
<img width="732" height="258" alt="image" src="https://github.com/user-attachments/assets/4a48fa4f-6710-4340-853c-9a8d6235a611" />
<img width="948" height="682" alt="image" src="https://github.com/user-attachments/assets/8c251834-db7d-4b4c-a4da-45499e59a16f" />
<img width="442" height="45" alt="image" src="https://github.com/user-attachments/assets/0dfd830a-250e-4722-9932-4f6e369ba9c1" />
<img width="798" height="290" alt="image" src="https://github.com/user-attachments/assets/dbf156ad-aa7e-4949-94b8-b1e5d7cda7fe" />



