# What is Instance?
An Instance in Oracle Cloud Infrastructure (OCI) is essentially a virtual or physical computer hosted in the cloud. Think of it as a remote server that you can rent to run applications, host websites, or process data without having to buy and maintain the physical hardware yourself.




1. Log in to your OCI Cloud Console.

2. Open the Navigation Menu select compute and click on intance
<img width="1356" height="782" alt="image" src="https://github.com/user-attachments/assets/4626b597-960a-4df7-a601-38bc3d3f6a00" />

3.Click the Create Instance button.
<img width="1861" height="538" alt="image" src="https://github.com/user-attachments/assets/8f0b90a8-e093-441a-b469-5fbb255f3e09" />

Name: Enter a name (e.g., My-First-VM).

Compartment: Choose the compartment where you want the instance to live.

Select an Availability Domain (AD)


<img width="1892" height="716" alt="image" src="https://github.com/user-attachments/assets/ddb3a9e7-a9d1-4cc0-af39-868967636f89" />

click on Advance Option and select Demand on Capacity
<img width="1642" height="595" alt="image" src="https://github.com/user-attachments/assets/2d0917af-be1e-45f3-b00d-01078a1de8c9" />

Image and Shape: Click Change Image to choose OS and Version(Oracle Linux is the default).
<img width="1547" height="780" alt="image" src="https://github.com/user-attachments/assets/e63d3cdc-e583-4e6f-98fb-cc072e5d659d" />
<img width="1462" height="796" alt="image" src="https://github.com/user-attachments/assets/6150a874-9d6b-433a-a5cd-3e6f5fc944a1" />

Click Change Shape to choose your CPU/RAM configuration.

<img width="1587" height="747" alt="image" src="https://github.com/user-attachments/assets/e6fc46e4-a811-43ab-bfa2-e2b903deba9c" />
VCN: Select the Virtual Cloud Network you created earlier.

Subnet: Select a subnet.

o Choose a Public Subnet if you want to access the instance via the internet.

o Choose a Private Subnet for internal-only databases or backend services.

<img width="1487" height="731" alt="image" src="https://github.com/user-attachments/assets/aaf963c5-217f-4cf8-a680-c13f71a460f4" />
<img width="1593" height="652" alt="image" src="https://github.com/user-attachments/assets/f2667f94-635d-4f92-a3fa-f6297601bcb0" />
Add SSH Keys: For Linux, you need a key pair to log in.

Select Generate a key pair for me. Download Private key and Public key.
<img width="942" height="461" alt="image" src="https://github.com/user-attachments/assets/856158d1-b2e5-4ca0-bf1e-c14a4178335e" />
Choose Specify a custom boot volume size and performance setting. Give Boot Volume Size. Press next.
<img width="1099" height="606" alt="image" src="https://github.com/user-attachments/assets/ac5c0705-730f-4951-a740-f296508363e7" />

Review Click Create.

<img width="760" height="646" alt="image" src="https://github.com/user-attachments/assets/36645d24-dab8-4dbd-8baf-12e2252a2ad3" />

<img width="1016" height="705" alt="image" src="https://github.com/user-attachments/assets/ee6c6eee-e733-403e-bb16-298f88755966" />
<img width="1830" height="707" alt="image" src="https://github.com/user-attachments/assets/39c3297f-dcbc-4d93-9ea0-c72b3beb47eb" />
<img width="1893" height="732" alt="image" src="https://github.com/user-attachments/assets/69289689-b453-41ce-b260-44c9c1fc7c78" />

Once it turns RUNNING (green icon), your instance is live!
<img width="1463" height="800" alt="image" src="https://github.com/user-attachments/assets/cb025ed3-8599-4ee7-9ce4-0440df6beffc" />
# Lemon_Server is Deleted
# New instance create
<img width="1867" height="823" alt="image" src="https://github.com/user-attachments/assets/c2b2daaa-107c-4d5e-8767-8911d698b7bf" />
<img width="1878" height="778" alt="image" src="https://github.com/user-attachments/assets/64be17ba-3b01-4f08-af7a-145dc8c951a5" />



