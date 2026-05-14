# Troubleshoot -Connection issue ( Recreate Security list, Gateway, Route)

Troubleshoot Recreate Security list (Firewall)

Step 1. Go to Networking - Virtual cloud networks 
<img width="1890" height="810" alt="image" src="https://github.com/user-attachments/assets/f7c74cef-bbdb-4568-91cb-1185a9e978dc" />

Step 2. Now Select Hub_Network_Compartment becuase our Virtual Network we create in Network compartment.
<img width="1911" height="747" alt="image" src="https://github.com/user-attachments/assets/742d358f-c806-4999-97d8-20abbc4db43f" />

Step 3. Now Click on Subnets after this click on Public subnet-HUB_NETWORK becuase our instance connected with the public network.
<img width="1777" height="786" alt="image" src="https://github.com/user-attachments/assets/515dcb22-0210-44de-b351-c4bcfe17aa0a" />
<img width="1611" height="689" alt="image" src="https://github.com/user-attachments/assets/fa22f9af-b854-4525-86fb-d3ab63adff71" />
<img width="1915" height="772" alt="image" src="https://github.com/user-attachments/assets/9eae2a9b-9c6b-4ad6-9fc2-ec592f1fea16" />
Step 4. Click on Default Security List for HUB_NETWORK and after this click on security rules
<img width="1515" height="777" alt="image" src="https://github.com/user-attachments/assets/d9b485a9-f69c-4a5b-96aa-9e6d5dbecabd" />
<img width="1582" height="546" alt="image" src="https://github.com/user-attachments/assets/f1c80b1e-54b7-40d5-b9b5-6ab1c11547be" />

Inside the Default Security List for HUB_NETWORK we found 2 important rules for instance connectivity.

In networking and cloud platforms like Oracle Corporation OCI, security rules control incoming and outgoing traffic of a server or network.

# 1. Ingress Rule (Incoming Traffic) “Who can ENTER my network/server?”

**Ingress = Incoming**

It controls the traffic coming inside your server, VM, or network.

**Real-Time Example**

Suppose you created a website server.

Users open your website using a browser.

Their request comes from the internet to your server.

To allow this, you create an Ingress Rule.

<img width="947" height="310" alt="image" src="https://github.com/user-attachments/assets/54d31a88-4a34-456a-8071-9f3ca53b3c09" />

# 2. Egress Rule (Outgoing Traffic) “Where can my server GO?”

**Egress = Outgoing**

It controls the traffic going outside from your server or network.

**Real-Time Example**

Your server wants to:

download updates,

connect to database,

access internet,

send email.

This traffic goes outside the server.

To allow it, you create an Egress Rule.

<img width="975" height="355" alt="image" src="https://github.com/user-attachments/assets/848743d0-f09c-4d53-b406-0a3536327885" />

Egress rules prevent instances from sending traffic to unwanted destinations.

To connect or login into putty highlighted rules compulsory.

<img width="1886" height="707" alt="image" src="https://github.com/user-attachments/assets/74e2daa8-607d-440f-b6e7-d778ebdf3a1f" />

In the highlighted area We can see "TCP traffic for ports: 22 SSH Remote Login Protocol" these rules allow us to login into the putty or server.

We login into the server successfully.
<img width="817" height="507" alt="image" src="https://github.com/user-attachments/assets/0c32f86d-db58-4837-be33-07a5896d4469" />

Step 5. Now we check when we remove these rules and check what happened next .
<img width="755" height="297" alt="image" src="https://github.com/user-attachments/assets/b2327abc-d1a0-4851-8119-2923678545d1" />

Step 6. After remove the rule we show we are not able to login and get an error.
<img width="851" height="507" alt="image" src="https://github.com/user-attachments/assets/612cb553-8f23-48d4-93fe-fafc907236a5" />

Step 7. In this step we recreate the rule Ingrees rule.

<img width="1567" height="716" alt="image" src="https://github.com/user-attachments/assets/a6f7827f-3548-4a57-9d92-648892e396e7" />
<img width="1901" height="805" alt="image" src="https://github.com/user-attachments/assets/79a06fef-417a-4556-85c8-8ac2af34f4a5" />

Add INGREES
<img width="1517" height="506" alt="image" src="https://github.com/user-attachments/assets/ab7484a5-9d25-4608-912b-d93627867e51" />

Step 8. After adding the rules we try to login again into the putty and we show that we are now able to login into the putty successfully without any error.

<img width="857" height="516" alt="image" src="https://github.com/user-attachments/assets/a6b1c36c-dc0f-4969-b41f-c9977e23ca80" />

**Troubleshooting Route & Gateway**

Step 1. Inside public subnet-HUB_NETWORK we will see the route table- default route table for HUB_NETWORK click on this.
<img width="1567" height="792" alt="image" src="https://github.com/user-attachments/assets/ed920a0f-6ddf-411c-859b-1c9bbebe31cb" />
<img width="692" height="239" alt="image" src="https://github.com/user-attachments/assets/076b4779-45a9-483d-9ee0-89f5ee2f8ef0" />

This Highlighted Internet Gateway rule able to us connect with the server. if we remove this rule so we can't login into the server.
<img width="1576" height="642" alt="image" src="https://github.com/user-attachments/assets/21e90a90-a87c-4794-96ae-b03603da32db" />
<img width="740" height="277" alt="image" src="https://github.com/user-attachments/assets/e5c16026-0140-49e7-a840-3effb04b6614" />

After removing this rule we try to login into putty, but we can't login and getting a error.
<img width="807" height="506" alt="image" src="https://github.com/user-attachments/assets/c0a6010c-c17c-44b3-b162-70f2d48f7dd1" />

Step 2. Go to HUB_NETWORK and click on Gateway after we terminate the internet gateway and try to login into the putty application.
<img width="1560" height="737" alt="image" src="https://github.com/user-attachments/assets/6fce54b9-6fa3-404f-bb2a-9694290f5921" />
<img width="1582" height="545" alt="image" src="https://github.com/user-attachments/assets/9f87a0d1-781c-4458-bf2a-f19b008a9014" />
<img width="1577" height="787" alt="image" src="https://github.com/user-attachments/assets/a2dcf4f4-b5fa-4774-8199-e0909f3a4c35" />
<img width="1467" height="612" alt="image" src="https://github.com/user-attachments/assets/815ef539-3afc-4614-9c0d-e8ddf02ee565" />

After removing this internet gateway rule we try to login into putty, but we can't login and getting a error.
<img width="807" height="506" alt="Screenshot 2026-05-14 111045" src="https://github.com/user-attachments/assets/7ae9007d-fefe-48d8-b794-ec0502b43db1" />

# Step 3 Now recreate route

<img width="1580" height="742" alt="image" src="https://github.com/user-attachments/assets/739b79b6-5f66-4554-ba49-6756ff181c56" />
<img width="916" height="687" alt="image" src="https://github.com/user-attachments/assets/0a084442-5451-48ad-ac23-9928021cf151" />
<img width="1882" height="770" alt="image" src="https://github.com/user-attachments/assets/c23ce11d-e752-4303-a18e-0f9b94572a81" />
We see that here is not gateway found. so we can't create a rout without a gateway so now first we create gateway and after this we create rout.

# Step 4. Create Internet Gateway
<img width="1515" height="437" alt="image" src="https://github.com/user-attachments/assets/907fda27-4a5e-44b4-bf0e-7cf5ede77abc" />
<img width="1887" height="769" alt="image" src="https://github.com/user-attachments/assets/1dc8f6df-d14e-4373-9f89-9bea2489534e" />
<img width="1537" height="576" alt="image" src="https://github.com/user-attachments/assets/7c5f1830-4df5-47ea-9de8-3874045076cc" />

# Step 5. Now we create Route

<img width="1562" height="676" alt="image" src="https://github.com/user-attachments/assets/7e011ace-7546-41ab-9f07-c9503515194e" />
<img width="1576" height="710" alt="image" src="https://github.com/user-attachments/assets/66414deb-a89e-4aaa-ad21-51456a2f1c30" />
<img width="1892" height="792" alt="image" src="https://github.com/user-attachments/assets/a559be46-adf3-477b-8fd1-c200f5ac2dc1" />
<img width="1577" height="707" alt="image" src="https://github.com/user-attachments/assets/73545c44-8520-46be-915c-38b9cde5b73b" />


Step 6. now we again try to login in putty and we see that now we can login successfully into the putty.
<img width="805" height="507" alt="image" src="https://github.com/user-attachments/assets/238638f6-bdd1-4a29-8385-7395110cba77" />







