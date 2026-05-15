# Step 1 : Convert file in zip

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

<img width="821" height="267" alt="image" src="https://github.com/user-attachments/assets/7d069225-90e7-4032-84a6-fff56196f5cd" />
<img width="672" height="587" alt="image" src="https://github.com/user-attachments/assets/1d4fcf7a-aeed-4988-b873-0a09feefe887" />

                 tar -cvf scripts06052026.tar scripts


# "In the screen below, you will find four tar files, which serve as backups for the scripts."
<img width="656" height="322" alt="image" src="https://github.com/user-attachments/assets/6709abb0-fa93-4e44-b258-3cdca0c1687b" />

Run this command to send file to bucket

                   oci os object put -bn Test-bucket --file scripts06052026.tar
However, we can observe an error indicating that the OCI command is not found."


<img width="796" height="106" alt="image" src="https://github.com/user-attachments/assets/09d7fccb-9946-4eaa-a46d-1511cf873776" />

# Step 2 : Download OCI cli package

Run below command to download OCI cli package

a)install Python 3 if not already installed:

           sudo dnf install python3

write y to begin the installation


<img width="832" height="530" alt="image" src="https://github.com/user-attachments/assets/38840649-a541-4c68-ba11-47ca4ab63acc" />
<img width="810" height="750" alt="image" src="https://github.com/user-attachments/assets/7d8b1f1e-3201-4040-a501-76ceb770238b" />

b)Install pip (Python package installer):

           sudo dnf install python3-pip

<img width="971" height="767" alt="image" src="https://github.com/user-attachments/assets/b459706d-c3e1-4e25-b98d-e84e9d604c9b" />

c)Install OCI CLI using pip:

                         python3 -m pip install oci-cli --upgrade

<img width="1732" height="977" alt="image" src="https://github.com/user-attachments/assets/31e868d6-3f83-4471-8dc3-c17ddfc72053" />
<img width="847" height="756" alt="image" src="https://github.com/user-attachments/assets/53b26b79-6ead-457e-9298-425d4754c27f" />

The OCI cli package has been successfully downloaded.

d)Verify the installation:

                  oci --version

<img width="760" height="110" alt="image" src="https://github.com/user-attachments/assets/725fefaf-0ed6-4715-af3d-ddbbb6648beb" />

Again Run below command to send file in bucket

                     oci os object put -bn Test-bucket --file scripts01012025.tar
<img width="807" height="272" alt="image" src="https://github.com/user-attachments/assets/36ccbb78-397b-4f2a-b9f2-d1515f93a05e" />

Say no to creating through browser.

We will create through CLI.

Always enter default location to save config file

Enter user's OCID
<img width="1095" height="777" alt="image" src="https://github.com/user-attachments/assets/3275a499-d673-47ef-a9c6-4958b7c22604" />


