 In Oracle Cloud Infrastructure (OCI), creating an instance using the modular approach means building the infrastructure in separate, reusable components instead of creating everything manually in one step.


**"We use the modular approach to make infrastructure reusable, standardized, and easy to maintain. Instead of writing the same configuration repeatedly, we create reusable modules for networking, security, storage, and compute. This reduces errors, speeds up deployments, and ensures all environments follow the same standards. It is commonly used with Terraform and OCI Resource Manager in enterprise environments."**

This approach is commonly used with **Terraform modules **         


<img width="1121" height="672" alt="image" src="https://github.com/user-attachments/assets/4b52b712-3009-4b37-a211-e181ec79d8dd" />
<img width="1056" height="187" alt="image" src="https://github.com/user-attachments/assets/86911989-ede0-496c-9131-7d800566db5c" />

This format is commonly used in enterprise OCI and Terraform projects because it promotes code reusability, consistency across environments, simpler maintenance, and environment-specific deployments.

<img width="997" height="557" alt="image" src="https://github.com/user-attachments/assets/e01d4e75-4131-4e13-bf86-cd2ce948c665" />


<img width="366" height="485" alt="image" src="https://github.com/user-attachments/assets/cb297b9a-b7df-46c8-bff3-d119970d9592" />

                 
## 1. first we create instance module folder

**Create the instance module Folder**
Create a new folder to store the Terraform configuration files. Inside the instance module folder, create the required Terraform files that will be used to provision the OCI Compute Instance.

<img width="297" height="182" alt="image" src="https://github.com/user-attachments/assets/a4fde25e-de88-4aa7-a106-76d8ea123beb" />

## 2.Create the main.tf File

Contains the main Terraform configuration used to define OCI resources,like the Compute Instance and its associated settings.
<img width="345" height="261" alt="image" src="https://github.com/user-attachments/assets/bf3a9218-e5fe-4749-9721-e6eab385cff8" />


## 3.Add the privkey.pem File
Stores the OCI API private key used by the Terraform provider for secure authentication with OCI.

<img width="345" height="142" alt="image" src="https://github.com/user-attachments/assets/139d97f4-3592-47aa-9913-fb815bdb981b" />
<img width="647" height="461" alt="image" src="https://github.com/user-attachments/assets/51d2510b-08e9-4017-b7c6-aec7e8302a10" />


## 4.Create the provider.tf File
Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.

• Tenancy OCID

• User OCID

• Fingerprint

• Private Key Path

• Region

<img width="297" height="97" alt="image" src="https://github.com/user-attachments/assets/6bdbb33f-689d-4f4d-ab06-16a8a2eb5da1" />

<img width="1047" height="187" alt="image" src="https://github.com/user-attachments/assets/8d92862c-4305-41dd-9682-8fc64451a722" />

##  5.Create the variable.tf File

Declares the input variables used throughout the Terraform configuration, making the code reusable and configurable.

Define all required input variables, their data types, and descriptions.

<img width="307" height="187" alt="image" src="https://github.com/user-attachments/assets/95663d6c-8be1-4320-8687-eabaa6dba8cf" />
<img width="665" height="417" alt="image" src="https://github.com/user-attachments/assets/de9d82a9-138a-44c7-b4fb-8518a96d40da" />

## 6.Configure the Compute Instance Resource in main.tf

Define the oci_core_instance resource. This allows the compute instance configuration to dynamically use the input values provided through variables.
<img width="682" height="430" alt="image" src="https://github.com/user-attachments/assets/2f85f138-69b4-4b28-b0da-655820ef38ae" />

**Now create development enviorment**

Create a new folder named **dev**. This folder contains the Terraform configuration for the Development environment.

<img width="315" height="257" alt="image" src="https://github.com/user-attachments/assets/1a23fff3-c46e-46d2-9e9e-b73c8070edd2" />

Create the provider.tf File inside the dev folder  for Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.

<img width="311" height="126" alt="image" src="https://github.com/user-attachments/assets/367da75c-7169-4bcf-a20c-c621f2dc4c6c" />
<img width="1135" height="255" alt="image" src="https://github.com/user-attachments/assets/1ac28f58-93d6-40be-82c4-3dd6aca6185e" />

Create the instance.tf file inside the dev folder.

Use the module block to reference the reusable Terraform module located in the **module_instance **folder and provide the required input values for the Development environment. in the the instance.tf file The module configuration includes Module source path, Display name, OCPUs ,Memory.

<img width="332" height="126" alt="image" src="https://github.com/user-attachments/assets/27206f43-7d0a-4fcd-8bb5-8ed91a6770f2" />

<img width="752" height="282" alt="image" src="https://github.com/user-attachments/assets/e0749712-cac2-40e5-ad2e-d7fc8c39cf26" />
 
now right click on dev file and click on Integrated Terminal and then run the following command to initialize the Terraform working directory.


                   terraform init

<img width="1115" height="287" alt="image" src="https://github.com/user-attachments/assets/119d7173-3f76-4f84-8b1a-f77f7330b58a" />
 
      terraform plan

This command displays the resources that Terraform will create without making any changes.


<img width="1452" height="266" alt="image" src="https://github.com/user-attachments/assets/299ff6c0-f100-47d9-b01d-2ae9b456e438" />

<img width="932" height="300" alt="image" src="https://github.com/user-attachments/assets/89fbed54-1904-47c2-9c50-fd7cfd9456d2" />
<img width="1142" height="285" alt="image" src="https://github.com/user-attachments/assets/6580c170-d3f4-4053-96ec-6e18eb17de39" />
<img width="1372" height="217" alt="image" src="https://github.com/user-attachments/assets/a0ff0999-9eb3-41d3-8fc9-8be848190f18" />
         
 the Terraform configuration to create the OCI Compute Instance.
                  
           terraform apply

type:      yes

<img width="1390" height="89" alt="image" src="https://github.com/user-attachments/assets/205bf137-1b6d-49f6-9145-0df007c392d2" />


After the terraform apply now instance create successfully.

<img width="1547" height="482" alt="image" src="https://github.com/user-attachments/assets/cbf80d28-250b-4e08-813e-721849eabf45" />

          

 **only the Compute Instance without affecting other Terraform-managed resources, run the following command  and destroy the instance**

                terraform destroy -target=module.dev_instance.oci_core_instance.generated_oci_core_instance

<img width="1225" height="312" alt="image" src="https://github.com/user-attachments/assets/fa954a81-9cdf-40e2-87e9-8858b72e0ff8" />
<img width="1051" height="287" alt="image" src="https://github.com/user-attachments/assets/21bc5f1a-17ec-4552-aee5-60f0fd4a633b" />

<img width="1517" height="480" alt="image" src="https://github.com/user-attachments/assets/b4c39299-7a5d-4786-b088-b5dde96c84cf" />

                                  
**The same steps used to create a Compute Instance in the Development (Dev) environment can also be used for the Test, UAT, and Production (Prod) environments.**

**The reusable Instance module  does not need to be modified. Instead, you only provide different input values—such as the instance name, shape, OCPU, memory, subnet, and other environment-specific settings—for each environment.**

**This approach allows you to use a single, reusable module to deploy Compute Instances across multiple environments while maintaining consistency, reducing code duplication, and simplifying infrastructure management.**

**The following examples show how the same Terraform module can be called with different input values for the Dev, Test, UAT, and Prod environments.**




                                                 module "dev_instance" {

                                              source = "/home/pawanb757/instance_module"

                                          env_display_name  = "dev_instance"
                                          env_memory_in_gbs = 12
                                          env_ocpus         = 1
                                       }

                                               module "test_instance" {

                                               source = "/home/pawanb757/instance_module"

                                                  env_display_name  = "test_instance"
                                                  env_memory_in_gbs = 12
                                                  env_ocpus         = 1
                                                }

                                 

                                                module "uat_instance" {

                                                 source = "/home/pawanb757/instance_module"

                                         env_display_name  = "uat_instance"
                                         env_memory_in_gbs = 12
                                         env_ocpus         = 1
                                         }



                                             module "prod_instance" {

                                                 source = "/home/pawanb757/instance_module"

                                              env_display_name  = "prod_instance"
                                              env_memory_in_gbs = 16
                                                env_ocpus         = 2
                                             }

