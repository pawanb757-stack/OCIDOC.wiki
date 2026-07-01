**Create Instance through terraform and stack**

1.Create instance give the name terraform server and fill all required details and click save as stack.

<img width="1641" height="635" alt="image" src="https://github.com/user-attachments/assets/f3c391f4-37bc-45f0-8bad-d1145632b8f0" />
<img width="1881" height="673" alt="image" src="https://github.com/user-attachments/assets/596c7660-955d-4d39-a10d-50b0f6a53cab" />

**2.Create Stack**

In Stack everything by default set, so we don't want to change anything here. We press only next button here

Things to Check

Name of the Stack :- teraform_server

Compartment :- Hub_compute_and_storage_compartment

Terraform version :- 1.5.x (This is a Latest version of stack)
<img width="1518" height="786" alt="image" src="https://github.com/user-attachments/assets/5d73cd8d-6d17-479b-a072-6f2228bcbbb1" />

In final Review page we check the details of stack and click on Create
<img width="1610" height="790" alt="Screenshot 2026-06-24 123950" src="https://github.com/user-attachments/assets/1cf08c38-253c-4681-a274-6853504d24b8" />

Our Stack Create Successfully and now we Download the Terraform configuration File in our local computer drive.

<img width="1316" height="581" alt="image" src="https://github.com/user-attachments/assets/c909fe9d-130b-4186-aa13-5517724de2a5" />

We See file shows as Main.tf this is a Terraform file and its Decoded by .TF.
<img width="1292" height="227" alt="image" src="https://github.com/user-attachments/assets/1a5d674c-a1c3-460f-bc7a-1d43237ed837" />

In terraform file we see the all the scripts for instance creation. with help of this script we will create the instance
<img width="1000" height="527" alt="Screenshot 2026-06-24 130413" src="https://github.com/user-attachments/assets/55b8e0f7-f039-44c2-a246-56a41d8c237b" />

**3. Modify script by OCI Code editor**

<img width="1857" height="831" alt="Screenshot 2026-06-24 125350" src="https://github.com/user-attachments/assets/ee36c0ff-80e4-44d7-8463-9b183a4bb77d" />

Now Create  new file Name instance.tf and priv.prem 


<img width="678" height="307" alt="Screenshot 2026-06-24 125953" src="https://github.com/user-attachments/assets/a9fc4141-c5b0-454c-9846-7a43e359b7ae" />

<img width="497" height="177" alt="Screenshot 2026-06-24 132624" src="https://github.com/user-attachments/assets/5b3f44ce-1850-43db-a337-bc7bf8891d88" />

Next we copy the all the script and paste here in the instance.tf and also in the provider of the script we give some details like

**auth,tenancy_ocid,user_ocid,fingerprint,private_key_path ,region  **


                                 provider "oci" { 
                                             auth                = "APIKey" 
                                             tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
                                             user_ocid           = "ocid1.user.oc1..aaaaaaaa4xlohjhqtrkxoiczs3ciwonklen4t2u6vwl24qiba6by7k4f35fq"
                                              fingerprint         = "0f:43:4e:14:29:d0:d9:f1:46:49:f5:23:07:85:c3:46"
                                             private_key_path    = "priv.pem"
                                             region              = "eu-frankfurt-1"
                                  }


<img width="1067" height="197" alt="image" src="https://github.com/user-attachments/assets/3ec59304-1a85-42bd-9560-a9f8d1373a23" />


<img width="1000" height="527" alt="Screenshot 2026-06-24 130413" src="https://github.com/user-attachments/assets/ef00f36f-03ef-4800-8b11-4d3d6e45586f" />
<img width="1650" height="631" alt="Screenshot 2026-06-24 134421" src="https://github.com/user-attachments/assets/3e292fb1-4915-4116-9493-85dd201650e2" />

for fingerprint, private key path and region we generate token and key from the console
<img width="1607" height="756" alt="Screenshot 2026-06-24 131117" src="https://github.com/user-attachments/assets/9d27d0d1-eed3-4d47-ab01-1bbe968f71b9" />
download API keys
<img width="1517" height="782" alt="Screenshot 2026-06-24 131308" src="https://github.com/user-attachments/assets/89994b85-2807-4285-bb0e-67d92d8b9ffd" />

<img width="1547" height="653" alt="image" src="https://github.com/user-attachments/assets/969c4abe-a2ff-44e5-8259-e124fe61b133" />

<img width="1491" height="573" alt="Screenshot 2026-06-24 131503" src="https://github.com/user-attachments/assets/4a1270cb-aabd-47eb-a878-1168fa952d45" />

After generate token & key from console. we fill the details in code editor and for private key we already create a new file in code editor named priv.pem and paste the downloaded key here.

<img width="717" height="575" alt="Screenshot 2026-06-24 132930" src="https://github.com/user-attachments/assets/23e91e26-7806-4db7-9ce5-1f987b45b150" />

Ones all the details filled than we go for next step

<img width="1650" height="631" alt="image" src="https://github.com/user-attachments/assets/1c5b9f33-7c0f-4853-ae6e-160f5bd0b6d0" />

**4. Create Instance (VM) by Code Editor**

<img width="1207" height="197" alt="image" src="https://github.com/user-attachments/assets/a8ed0832-4180-4a4f-ab7d-e55eba21302e" />

First we open it in to the integrated Terminal

<img width="702" height="450" alt="Screenshot 2026-06-24 134515" src="https://github.com/user-attachments/assets/99df4f61-7b68-4058-aa8f-cdd8e5b0237c" />

### First command for initialization of terraform software                  
                            

                          terraform init

<img width="1068" height="163" alt="Screenshot 2026-06-24 135142" src="https://github.com/user-attachments/assets/b4602bc9-20e1-476c-aac1-9de761f999ee" />

### Second Command for Plan, for Showing the over all plan for instance creation

                        terraform plan

<img width="1402" height="485" alt="image" src="https://github.com/user-attachments/assets/5bdcc799-0e61-432d-91f1-af5c3a07e564" />
<img width="1377" height="606" alt="image" src="https://github.com/user-attachments/assets/bc09e02e-462e-4dc1-b914-facbd52702cf" />
<img width="1247" height="537" alt="image" src="https://github.com/user-attachments/assets/ecb147d2-0893-4451-924c-6e081db0f171" />
<img width="1372" height="215" alt="Screenshot 2026-06-24 135946" src="https://github.com/user-attachments/assets/06bf3c30-ac3e-462c-a9c7-6ad4c8a3e0f8" />

### third command Apply, for Create instance

                        terraform apply
and press "Yes"

<img width="1523" height="407" alt="Screenshot 2026-06-24 140415" src="https://github.com/user-attachments/assets/d073f06e-3b15-4a88-91fa-2141f51d4c1b" />

After  this command our instance created by terraform

<img width="1568" height="500" alt="Screenshot 2026-06-24 140507" src="https://github.com/user-attachments/assets/7a2249d5-44ad-4d4f-9715-852a66a96cc7" />

We successfully login in to the newly created instance or server by terraform

<img width="775" height="245" alt="image" src="https://github.com/user-attachments/assets/1b27753b-ef29-42bf-87d1-6f318c81f76b" />

 ## Destroy the Instance via Terraform

###  To Destroy the instance use command

                             terraform destroy
   
Next Press "yes"

<img width="1502" height="353" alt="Screenshot 2026-06-24 141452" src="https://github.com/user-attachments/assets/743f261d-6721-4e30-9497-ffc30f0afc08" />
<img width="1530" height="382" alt="Screenshot 2026-06-24 141537" src="https://github.com/user-attachments/assets/785d4856-14d6-49da-9009-f6e86eb6d44f" />
<img width="1558" height="493" alt="Screenshot 2026-06-24 141338" src="https://github.com/user-attachments/assets/c82a51e9-1590-433a-bcf5-5ea82a4030f8" />


