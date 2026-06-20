# Connect Application Instance in Private Subnet from Jump Server (Public Instance)
 
## Why is it Needed?

Suppose a company has:

**Public Subnet**

* Jump Server (Bastion Host)
* Public IP Available

**Private Subnet**

* Application Server
* Database Server
* No Public IP

**Architecture**

<img width="912" height="316" alt="Screenshot 2026-06-18 194917" src="https://github.com/user-attachments/assets/02c14d31-28f7-4533-bb0f-70e877fa8532" />


## What is a Jump Server?

A Jump Server (Bastion Host) is a server placed in a public subnet that acts as a secure entry point to access servers in private subnets.

Instead of exposing all servers to the internet, only the Jump Server is exposed.

## When is it Used?

**1. Security Requirements**

Private servers should not have public IP addresses.

**2. Compliance**

Organizations require controlled access.

**3. Production Environment**

Application and Database servers are usually placed in private subnets.

**4. Centralized Access**

All administrators use one secure entry point.

**Follow to connect app instance with jump server**

**Prerequisites**

1. A VCN must be available.

2. One Public Subnet for the Jump Server.

3. One Private Subnet for the Application Instance.

4. A Jump Server instance deployed in the Public Subnet with:

* Public IP Address

* Private IP Address

5. An Application Instance deployed in the Private Subnet with:

* Private IP Address

**1. let's Configure Ingress Rules on the Private Subnet**

To allow communication from the Jump Server to the Application Instance, add the Ingress Rules in the Security List associated with the Private Subnet.

**Allow ICMP traffic from the Public Subnet CIDR for Ping validation.**

**Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.**

<img width="1577" height="502" alt="image" src="https://github.com/user-attachments/assets/adb540c4-b801-4ce3-9792-6f12c7f45184" />

**2.Configure Egress Rules on the Public Subnet**

To allow outbound communication from the Jump Server to the Application Instance, add the Egress Rule in the Security List associated with the Public Subnet.

** To Allow ICMP traffic to the Private Subnet CIDR for Ping connectivity**

**To Allow TCP Port 22 (SSH) to the Private Subnet CIDR for SSH connectivity.**


<img width="1487" height="501" alt="image" src="https://github.com/user-attachments/assets/1760b69e-53aa-448d-b3e3-59780368a7d4" />


Login to Jump Server via putty.


 Ping App Server from Jump Server to check connectivity.

         ping 10.0.0.178


 Perform telent to App server from Jump Server at port 22 to check the port availbiliyt and connectivity

         telnet 10.0.0.178 22

               Connected 10.0.0.178.



All three steps working properly



<img width="546" height="357" alt="image" src="https://github.com/user-attachments/assets/98b7e15d-756d-43b6-894c-fd361e67d031" />




<img width="652" height="172" alt="image" src="https://github.com/user-attachments/assets/ccd519b7-008c-4db2-8634-80cec4d13591" />



Create one folder KEY in Jump server and store the dowloanded raw (.pem) key inside it.

        

                            mkdir KEY


<img width="552" height="87" alt="image" src="https://github.com/user-attachments/assets/1ce7445b-ac42-480b-ab1c-ab5de3355119" />



Now we go into directory key

         cd keys




<img width="392" height="50" alt="image" src="https://github.com/user-attachments/assets/54902674-d1df-4374-8eac-1bf07beb1385" />



Next we create file in keys directory

                  vi privkey.pem
 

Here we use original private key in .pem formate because server does not understand the .ppk formate.



<img width="672" height="552" alt="Screenshot 2026-06-19 091125" src="https://github.com/user-attachments/assets/8f1ea8cb-b015-4a7f-8163-d24080b697c0" />


we save the key and exit from the vi editor.


Now Check key and its permission

         
                  ls - lrth



<img width="542" height="112" alt="image" src="https://github.com/user-attachments/assets/8123026c-57b3-4dc3-b829-26bf794ed7c7" />



Now we have to change the permission of the Private key and give permission only to the owner

                 chmod 600 privkey.pem

                  ls - lrth


<img width="590" height="141" alt="image" src="https://github.com/user-attachments/assets/5a36618d-863a-4841-84e5-0c6fbf309362" />


Here we check the our present working directory

          pwd


<img width="387" height="97" alt="image" src="https://github.com/user-attachments/assets/f885bb07-b588-4f95-830a-8fbe0c04a23b" />


**Login in Private Subnet**

               ssh -i /root/keys/privkey.pem opc@10.0.0.192


**Type Yes**

Now we successfully login into the Applicaiton server



<img width="732" height="22" alt="image" src="https://github.com/user-attachments/assets/f4e10e5e-95db-47a6-a069-e7b48d2d7148" />




<img width="790" height="52" alt="image" src="https://github.com/user-attachments/assets/d1671b1d-c998-4f35-956b-80d33cb86eb7" />

             

                  pwd



<img width="282" height="82" alt="image" src="https://github.com/user-attachments/assets/112fa5de-800e-488c-986f-c0441ee735e7" />


