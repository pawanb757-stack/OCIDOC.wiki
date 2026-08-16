<img width="1368" height="661" alt="image" src="https://github.com/user-attachments/assets/c3783a88-f7c2-45af-9629-a48346ccd98f" />



Validate Hub-to-Spoke Connectivity
Log in to the Bastion Server located in the Hub Public Subnet.

        ping <private_server_ip_add>
<img width="812" height="436" alt="image" src="https://github.com/user-attachments/assets/9d5e3ed6-62c9-4fda-8761-122fe5ae38e9" />

**SSH Connectivity and Custom Image Validation**
Step 1 - While creating the private instance, add the required SSH public key under the SSH Keys, Verify that the instance is created with the required public key.

Step 2- Configure SSH Key on the Bastion Server

Store the key under:

          vi ~/.ssh/pvrivatekey.pem
Validate it

      cat vi ~/.ssh/privatekey.pem


<img width="1331" height="402" alt="image" src="https://github.com/user-attachments/assets/4cf6fcaa-61ce-4828-8fcf-d960b709fd14" />
