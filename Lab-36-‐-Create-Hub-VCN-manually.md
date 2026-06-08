## Steps to create hub vcn manually

Step 1- Navigate to Burger Menu" and click on "Networking" and click on "Virtual Cloud Network".

<img width="1252" height="792" alt="image" src="https://github.com/user-attachments/assets/d617d684-f511-44ff-aa3f-09d9c3b6727c" />

Step 2- Click on create VCN under Hub_Network_compartment and provide the required details.

<img width="1796" height="627" alt="image" src="https://github.com/user-attachments/assets/3a386926-f8e4-403e-aab1-c8c122754416" />
<img width="1892" height="785" alt="image" src="https://github.com/user-attachments/assets/e7c87818-d9a8-4a5e-8c80-39c9bf5dd148" />

### successfully create
<img width="1876" height="797" alt="image" src="https://github.com/user-attachments/assets/805d979c-7934-4ed3-9c89-6117aec03f2f" />

Step 3- Inside hub-custom-vcn navigate to gateway click on create internet gateway
<img width="1572" height="757" alt="image" src="https://github.com/user-attachments/assets/7221c18c-51b7-4405-91f5-2555ed3d2948" />
<img width="1897" height="818" alt="image" src="https://github.com/user-attachments/assets/8a525f2b-b681-40b8-ac8f-8aad9fb68386" />

###  successfully create
<img width="1542" height="560" alt="image" src="https://github.com/user-attachments/assets/8b3977ee-c38c-41fb-8dcf-c116b70da55e" />

Step 4- Inside hub-custom-vcn navigate to security list and click on create security list
<img width="1592" height="657" alt="image" src="https://github.com/user-attachments/assets/fe2475a3-d59f-4cd5-ae1c-b15463e64a14" />
<img width="1853" height="791" alt="image" src="https://github.com/user-attachments/assets/583ebfd0-7062-46a4-927d-c3af6f1b2a47" />

### successfully create
<img width="1517" height="487" alt="image" src="https://github.com/user-attachments/assets/d05369c5-f069-47a1-85cc-d5032b13297d" />

Step 5- Under security rules add ingress and egress rules
<img width="1502" height="787" alt="image" src="https://github.com/user-attachments/assets/58327725-1d0d-43d5-8032-7ef5a6b00aa3" />
<img width="1542" height="345" alt="image" src="https://github.com/user-attachments/assets/80a846b6-c927-4a5c-89ef-971facea6f50" />

<img width="1520" height="477" alt="image" src="https://github.com/user-attachments/assets/cf91202f-c7ce-4f0f-8972-0086e41c44f1" />

Step 6- click Create Route Table. Provide the required details and create the Route Table.
<img width="1567" height="499" alt="image" src="https://github.com/user-attachments/assets/cfe254d7-d104-4e75-bc70-41d34cf4aecf" />
<img width="1866" height="795" alt="image" src="https://github.com/user-attachments/assets/5a74af01-c13c-4ca8-aadb-01f1c2763d53" />

### successfully create
<img width="1547" height="405" alt="image" src="https://github.com/user-attachments/assets/9492fd35-11d8-4ddc-aea7-ea8513c7f9dc" />

Step 7- Add Custom route rules to our route table
<img width="1582" height="722" alt="image" src="https://github.com/user-attachments/assets/b03da234-96ab-48b2-b976-ed77ce3c984a" />
<img width="1880" height="780" alt="image" src="https://github.com/user-attachments/assets/d8f323d3-05dc-4aa7-8337-8335c4b4e72a" />

### successfully create
<img width="1552" height="492" alt="image" src="https://github.com/user-attachments/assets/46eb2db8-2f0e-41cb-9edf-7fec835d9da7" />

Step 8- To create a public subnet and private subnet, navigate to VCN and go to subnet tab and click on create subnet
<img width="1542" height="727" alt="image" src="https://github.com/user-attachments/assets/ab3f6050-1908-46da-afa0-e6ba8d1ea14e" />
<img width="1581" height="780" alt="image" src="https://github.com/user-attachments/assets/0ac2b43a-704d-431e-a2bc-bfadc05e8414" />
<img width="1767" height="557" alt="image" src="https://github.com/user-attachments/assets/36fa0063-4272-4d5f-b7d1-fd6f7ada3179" />
<img width="1892" height="782" alt="image" src="https://github.com/user-attachments/assets/2485ecae-2b30-4d38-bcf9-e9609497bd46" />

### public subnet successfully create
<img width="1541" height="605" alt="image" src="https://github.com/user-attachments/assets/07859c7b-30a9-4798-82c7-ee40ea7d6785" />

private subnet fill required information

<img width="1612" height="662" alt="image" src="https://github.com/user-attachments/assets/d62570c5-0623-4d63-8b56-562aad8454cd" />
<img width="1542" height="652" alt="image" src="https://github.com/user-attachments/assets/5269e712-dcaa-4e94-8944-f325fad15de5" />
<img width="1886" height="543" alt="image" src="https://github.com/user-attachments/assets/746fc8b2-d2fc-4d5d-8da8-52a587cacfb8" />

### public subnet successfully create
<img width="1562" height="647" alt="image" src="https://github.com/user-attachments/assets/008e921e-cb27-4a0c-99f5-a9ce1b8f4965" />

**now we create a new instance with using our "hub-custom-vcn".**
<img width="1571" height="787" alt="image" src="https://github.com/user-attachments/assets/e2bbb4a4-9846-49d9-97cf-01f53b1a5290" />
<img width="1472" height="732" alt="image" src="https://github.com/user-attachments/assets/ca1c19d0-895c-496f-b37b-94dce21d95c1" />

## Login into putty
<img width="797" height="505" alt="image" src="https://github.com/user-attachments/assets/9449f9a4-dfab-47c0-9c16-a2e6ad40ee6b" />





