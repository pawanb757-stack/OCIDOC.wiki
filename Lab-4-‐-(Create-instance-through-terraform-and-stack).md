#  What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp that allows you to create and manage cloud resources using code instead of manually using the OCI Console


## Example

Instead of manually creating:

* VCN
* Subnet
* Compute Instance
* NSG

You write a Terraform file and Terraform creates everything automatically.

### Why do we use Terraform and Stack?

**Manual Method Problem**

Suppose you need to create:

* 20 Compute Instances
* 5 VCNs
* 10 Subnets

**Creating them manually is**

* Time-consuming
* Error-prone
* Difficult to repeat
* Terraform Solution

Write the code once


Run Terraform and the instance is created automatically.

**Benefits**

* Automation
* Consistency
* Faster deployment
* Easy rollback
* Version control

# First to Create Instance from terraform and stack
1.create instance 

2.Create stack
<img width="1641" height="635" alt="image" src="https://github.com/user-attachments/assets/304376b7-5945-4bec-9401-16ca0e3b0400" />
<img width="1647" height="352" alt="image" src="https://github.com/user-attachments/assets/b7766fe8-fdce-4adc-9a15-6405963ee719" />
<img width="1497" height="682" alt="image" src="https://github.com/user-attachments/assets/a2142680-c80a-45bc-bf3f-56773210930c" />
<img width="1237" height="592" alt="image" src="https://github.com/user-attachments/assets/16f98d74-baf2-4daf-acd7-0a0389ab4297" />
<img width="1096" height="605" alt="image" src="https://github.com/user-attachments/assets/515162e5-0e37-4811-8192-0b07421d8cc0" />

Now check and Click on Save as Stack
<img width="1881" height="676" alt="image" src="https://github.com/user-attachments/assets/a92d3f56-5512-4434-94b5-f19d769e8800" />

While create stack don't click anywhere everything by default set ,hence do not change only click on next

Only we have to check

Things to Check

1. Name of the Stack :- teraform_server

1. Compartment :- Hub_compute_and_storage_compartment

1. Terraform version :- 1.5.x (This is a Latest version of stack)
<img width="1517" height="792" alt="image" src="https://github.com/user-attachments/assets/7fb54515-b767-4482-8f67-cee941360dff" />

In final Review page we check the details of stack and click on Create

<img width="1610" height="813" alt="image" src="https://github.com/user-attachments/assets/09eb6580-8544-45fc-9ddb-9521e4be985e" />


In Review Page a option available with check box Named Run apply. we can't click on this check box because if we click on it and click on create so its create instance quicky.

In this Lab we only want scripts from stacks for our instance so we avoid to click on it. we directly click on create button.

Our Stack Create Successfully

<img width="1316" height="581" alt="image" src="https://github.com/user-attachments/assets/b653f6a4-566e-4619-9a60-4ffaaf75ff02" />

Now we Download the Terraform configuration File in our local computer drive.

<img width="1572" height="652" alt="image" src="https://github.com/user-attachments/assets/b9b16378-68e9-44f3-9ef2-9b61672cbb97" />

we can see that file name is Main.tf this is a Terraform file and its Decoded by .TF.

In terraform file we see the all the scripts for instance creation. with help of this script we will create the instance
<img width="677" height="852" alt="image" src="https://github.com/user-attachments/assets/6ce687f4-aa36-4c09-8084-a02f3b6afd27" />

3.Modify script by OCI Code editor

<img width="1860" height="831" alt="image" src="https://github.com/user-attachments/assets/be72b72f-0542-47a3-ace6-8fd6f7d918d4" />

Now Create a new file Name instance.tf
<img width="677" height="307" alt="image" src="https://github.com/user-attachments/assets/e7f9c399-0e22-40f4-be7e-87eeede49298" />
<img width="875" height="677" alt="image" src="https://github.com/user-attachments/assets/a539d430-7a46-4559-b102-d811bbe0cbcd" />

Next we copy the all the script and paste here
<img width="1000" height="527" alt="image" src="https://github.com/user-attachments/assets/2037c482-9e1f-4902-873e-9dc103974d32" />

After pasting script we edit the provider row with give details

provider "oci" {
    auth                = "APIKey" 
    tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
    user_ocid           = "ocid1.user.oc1..aaaaaaaa4xlohjhqtrkxoiczs3ciwonklen4t2u6vwl24qiba6by7k4f35fq"
    fingerprint         = "0f:43:4e:14:29:d0:d9:f1:46:49:f5:23:07:85:c3:46"
    private_key_path    = "priv.pem"
    region              = "eu-frankfurt-1"
}

for fingerprint, private key path and region we generate token and key from the console

<img width="1625" height="769" alt="image" src="https://github.com/user-attachments/assets/bc2eeb78-23e2-418d-9aed-0de8f90b992a" />
<img width="1517" height="787" alt="image" src="https://github.com/user-attachments/assets/c8e765af-2bf3-466a-af8b-6a71d6f93377" />
<img width="1547" height="652" alt="image" src="https://github.com/user-attachments/assets/ba1fcccc-82b7-4a78-8e33-2cf8211e990f" />
<img width="882" height="335" alt="image" src="https://github.com/user-attachments/assets/fd95e13d-9089-4948-8724-2c3ca7f3f78e" />

After generate token & key from console. we fill the details in code editor and for private key we create a new file in code editor named priv.pem and paste the downloaded key here.

And in Private key Path mention the key name as** priv.pem.**

<img width="497" height="177" alt="image" src="https://github.com/user-attachments/assets/4b1f0f9b-62b3-4fb5-a613-cc5ecc1a9dd9" />
<img width="717" height="575" alt="image" src="https://github.com/user-attachments/assets/f3ca9d92-e96e-42dd-85a5-8e6025afa766" />
<img width="1650" height="631" alt="image" src="https://github.com/user-attachments/assets/fc9d8d0c-487a-4107-9ef5-620386365814" />

4. Create Instance (VM) by Code Editor

First we open it in to the integrated Terminal

<img width="702" height="450" alt="image" src="https://github.com/user-attachments/assets/6a34213c-5ce8-4d5f-8a22-e361c7767187" />


Use command for initialization of terraform software
 
                terraform init
<img width="1067" height="162" alt="image" src="https://github.com/user-attachments/assets/f0fe5cad-8daf-4c6f-be0e-3bb1117c4b83" />

Use Command for Plan, for Showing the over all plan for instance creation

                                terraform plan

<img width="1367" height="382" alt="image" src="https://github.com/user-attachments/assets/5c88b3df-330d-4160-8dac-af736fbccb48" />
<img width="972" height="345" alt="image" src="https://github.com/user-attachments/assets/c4574764-5f00-4b3a-afc4-76bb11b944b2" />
<img width="760" height="370" alt="image" src="https://github.com/user-attachments/assets/c195d9d3-ce0b-4961-8e87-9c317770cad9" />
<img width="682" height="345" alt="image" src="https://github.com/user-attachments/assets/745fea6f-134d-49fd-bcb9-dfe62c9ef16a" />
<img width="1376" height="219" alt="image" src="https://github.com/user-attachments/assets/1db6e999-8c10-4375-a9e7-c2636b7b0f19" />

After verify all the plan with our requirement we will procced for the next step.

Use command Apply, for Create instance
 
                            terraform apply

and press "Yes"

<img width="1531" height="407" alt="image" src="https://github.com/user-attachments/assets/86eddcb1-e40d-4860-b69f-c0d14f5e4da6" />

After perform this command our instance created by terraform

<img width="1567" height="500" alt="image" src="https://github.com/user-attachments/assets/a6f5c089-c35e-40f4-9a11-2eda417fd88d" />

Now we try to log in to created server

We successfully login in to the newly created instance or server by terraform
<img width="704" height="208" alt="image" src="https://github.com/user-attachments/assets/a881657c-546e-458a-80e5-34d34d9ad01f" />

Destroy the Instance via Terraform

To Destroy the instance use command

              terraform destroy

Next Press "yes"

<img width="1502" height="352" alt="image" src="https://github.com/user-attachments/assets/de89e5b1-f879-4057-88a5-115f34ccf574" />
<img width="1534" height="385" alt="image" src="https://github.com/user-attachments/assets/af261411-7680-4d55-9fe6-d3427d9cda9e" />

<img width="1557" height="492" alt="image" src="https://github.com/user-attachments/assets/44ba7c95-4d95-4648-bf4a-3c384ba49757" />
