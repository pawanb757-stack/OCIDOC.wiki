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
<img width="1897" height="917" alt="image" src="https://github.com/user-attachments/assets/082e8d71-8935-4c0c-a3aa-403dbea4c3cf" />

**Now, Will login into putty and check the block volume**

<img width="826" height="502" alt="image" src="https://github.com/user-attachments/assets/727b7f78-b40d-4bfb-8d9b-ef2e2b71a72f" />
<img width="845" height="756" alt="image" src="https://github.com/user-attachments/assets/79742752-75e2-4901-897c-57751c82bf40" />


 # Attach Block Volume via Putty

Run lsblk command to check the existing volumes in the server
 
lsblk
<img width="846" height="512" alt="image" src="https://github.com/user-attachments/assets/9ad04c30-e00d-474e-8527-cfc156fbef3b" />

To attach new volume,open that particular attached BV in OCI

Go to three dots
<img width="1830" height="777" alt="image" src="https://github.com/user-attachments/assets/ddc27d2d-8c17-4ba1-9ff8-ef52c23a3081" />

select iSCSI commands & information
<img width="1902" height="815" alt="image" src="https://github.com/user-attachments/assets/29e984d5-8084-4deb-920f-03335293c1a7" />
<img width="1485" height="811" alt="image" src="https://github.com/user-attachments/assets/b52d1b36-7c60-42d7-b95f-73a33379e896" />

Run this commands
sudo iscsiadm -m node -o new -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260
sudo iscsiadm -m node -o update -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -n node.startup -v automatic
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260 -l

<img width="827" height="512" alt="image" src="https://github.com/user-attachments/assets/2648cd96-b085-4ad2-8737-74bc165e5b3b" />

After this

Again, run the lsblk command to check whether new volume has been created or not
<img width="831" height="497" alt="image" src="https://github.com/user-attachments/assets/4e3b71cd-44cc-4746-a61e-8e66943d8320" />

we can check , one new volume is created

We can run df –h command to check if this volume is showing or not

df -h

<img width="827" height="515" alt="image" src="https://github.com/user-attachments/assets/3dfa1c46-49f6-45f7-ab0c-f2bdcd355def" />


It is still not showing, so now we have to mount this volume to be ready to be used.

# Mounting Block Volumes for Immediate Use

<img width="1150" height="861" alt="image" src="https://github.com/user-attachments/assets/4c45ca99-38d0-4d23-bae2-375267776ef8" />

  Create a new partition Format the Disk , Run "fdisk /dev/sdb" command , and type m for help
<img width="700" height="952" alt="image" src="https://github.com/user-attachments/assets/a6345a75-7268-405e-9570-8807da417e8c" />
<img width="762" height="477" alt="image" src="https://github.com/user-attachments/assets/9fcca73d-cae9-44d7-9677-ae6dc6235e87" />

b. Type “n” to create a new partition , select default and type "w"
<img width="506" height="147" alt="image" src="https://github.com/user-attachments/assets/bce44e55-489a-4f98-855d-7cde8944c983" />
<img width="816" height="517" alt="image" src="https://github.com/user-attachments/assets/c9598159-dc7f-46d1-bcd8-b796783658df" />
<img width="797" height="536" alt="image" src="https://github.com/user-attachments/assets/eb777abf-8ae4-43e6-8871-c2fb872cfa61" />

# Create a Physical Volume
         
 pvcreate /dev/sdb1
<img width="811" height="407" alt="image" src="https://github.com/user-attachments/assets/1757d9de-62d6-45c9-bd62-686f46fac1fb" />

 # Create a Volume Group
<img width="615" height="127" alt="image" src="https://github.com/user-attachments/assets/49cee3d8-5564-47e6-91c8-0e378eadfb0e" />

Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent

          vgdisplay vg_u01

<img width="800" height="465" alt="image" src="https://github.com/user-attachments/assets/7dd7b3a6-1087-465e-a0a8-0752d75933f2" />

 # Create a logical volume and map it to our volume group

        lvcreate -l 12799 -n lv_u01 vg_u01
<img width="677" height="92" alt="image" src="https://github.com/user-attachments/assets/8aa5e2fc-a7bb-4844-8b94-0f7cb960af61" />

The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).

to check the size of created lv run lsblk

            lsblk
<img width="652" height="292" alt="image" src="https://github.com/user-attachments/assets/f8ce4e46-6e0c-4f4c-8fba-b7b9aa1948b0" />

        ls -l /dev/mapper/vg_u01-lv_u01

<img width="771" height="77" alt="image" src="https://github.com/user-attachments/assets/cd6b8c9b-c914-45e5-adec-21a82b674c23" />


# Logical volume is created inside our volume group.

 Logical volume is created inside our volume group.
       mkfs.ext4 /dev/mapper/vg_u01-lv_u01
<img width="785" height="332" alt="image" src="https://github.com/user-attachments/assets/1cdcc078-5ac8-4c72-a17e-5d329c684a3b" />


Create a Directory and mount the logical volume “mkdir /u01” , and mount ext4 file system , “mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01

                       mkdir /u01


<img width="847" height="762" alt="image" src="https://github.com/user-attachments/assets/fe7e95f5-7ffc-4f5d-9285-521eb083a57c" />

<img width="817" height="502" alt="image" src="https://github.com/user-attachments/assets/be3da081-44e9-4372-9020-b72abef80e8e" />

<img width="762" height="357" alt="image" src="https://github.com/user-attachments/assets/45a70309-0035-4aed-a7a5-5179f58f6716" />

  mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="832" height="517" alt="image" src="https://github.com/user-attachments/assets/044b16ef-2ee1-42f9-8acf-d25befce734f" />

<img width="835" height="492" alt="image" src="https://github.com/user-attachments/assets/7c727dc1-2116-4fdc-91fe-f8304e67833b" />

run mount –a command

                     mount -a

                    df -h


<img width="886" height="532" alt="image" src="https://github.com/user-attachments/assets/8abad8a9-6ce7-4f95-979e-9ebcc5821915" />

in last, reboot the server and again run df -h and check

<img width="1606" height="740" alt="image" src="https://github.com/user-attachments/assets/708fe026-e637-42b2-a7d3-3a1a8d874378" />

<img width="1536" height="840" alt="image" src="https://github.com/user-attachments/assets/7cbc8b77-9154-44f3-b88f-e1a6003d5f78" />

<img width="816" height="512" alt="image" src="https://github.com/user-attachments/assets/9974bdea-0936-4ff7-bb27-3bf604eaffdc" />


