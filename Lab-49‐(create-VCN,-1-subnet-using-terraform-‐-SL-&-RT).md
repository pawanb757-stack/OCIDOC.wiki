
1.Create vcn stack file for terraform

Create VCN from oci console
<img width="1889" height="679" alt="image" src="https://github.com/user-attachments/assets/efa389d0-2fa0-4f92-ae5b-a81549d88cb7" />

 
Stack details and download the Terraform configuration.


<img width="1542" height="532" alt="image" src="https://github.com/user-attachments/assets/5b16c732-c8c0-46bb-8d08-efd6dbb4e54c" />


Create and configure the following files inside the folder:

                terraform_network_template
                 ├── vcn.tf
                 ├── variable.tf
                  └── priv.pem

vcn.tf – Configure the OCI Virtual Cloud Network (VCN) resource by replacing all hardcoded values with input variables.

     resource "oci_core_vcn" "generated_oci_core_vcn" {
        cidr_blocks     = [var.vcn_cidr]
        compartment_id  = var.compartment_ocid
        display_name    = var.vcn_name
        dns_label       = var.dns_label
        is_ipv6enabled  = var.is_ipv6enabled
      }



variables.tf – Declare all necessary input variables for the VCN module configuration.

              variable "compartment_ocid" {
               description = "OCI Compartment OCID"
              type        = string
         }

             variable "vcn_name" {
          description = "VCN Display Name"
              type = string
       }

         variable "vcn_cidr" {
          description = "VCN CIDR Block"
          type        = string
         }

           variable "is_ipv6enabled" {
          description = "Enable IPv6"
          type        = bool
      }
      

         variable "dns_label" {
       description = "VCN DNS Label"
          type        = string
      }


priv.pem – Store the OCI API private key used for authentication.

3. Create the Root Module Folder and Configure the  create a new folder named network.

Create and configure the following files inside the folder:

                  vcn
             ├── filpkart_vcn.tf
             ├── provider.tf
             ├── variable.tf
             └── terraform.tfvars

flipkart_vcn.tf – Invoke the reusable terraform_network_template module and provide the required input variables.

  

    module "network" {
           
              source = "/home/pawanb757/terraform_network_template"
    compartment_ocid = var.compartment_ocid
    vcn_name         = var.vcn_name
    vcn_cidr         = var.vcn_cidr
    dns_label        = var.dns_label
    is_ipv6enabled   = var.is_ipv6enabled
    }


provider.tf – Configure the OCI Terraform provider.

          provider "oci" { 
    auth                = "APIKey" 
    tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
    user_ocid           = "ocid1.user.oc1..aaaaaaaa4xlohjhqtrkxoiczs3ciwonklen4t2u6vwl24qiba6by7k4f35fq"
    fingerprint         = "0f:43:4e:14:29:d0:d9:f1:46:49:f5:23:07:85:c3:46"
    private_key_path    = "~/#/priv.pem"
    region              = "eu-frankfurt-1"
   }


variables.tf – Define all input variables required by the root module.

          variable "compartment_ocid" {
       description = "OCI Compartment OCID"
       type        = string
    }

           variable "vcn_name" {
    description = "VCN Display Name"
    type        = string
   }

      variable "vcn_cidr" {
    description = "VCN CIDR Block"
    type        = string
  }

      variable "dns_label" {
    description = "VCN DNS Label"
    type        = string
      }

        variable "is_ipv6enabled" {
      description = "Enable IPv6"
      type        = bool
        }

   

terraform.tfvars – Specify the values for all input variables declared in the root module.

            vcn_cidr         = "10.0.1.0/24"
            compartment_ocid =  "ocid1.compartment.oc1..aaaaaaaaaozvb47xes2aftgfmxuddgdm2yul2h44k4wk3udhqsto6emvs6dq"
            vcn_name         = "flipkart_vcn"
            dns_label        = "flipkartvcn"
            is_ipv6enabled   = false


4. Verify the Project Structure


After completing the configuration, the project directory should be organized as follows:

       
 
          ├── terraform_network_template/
          
            │   ├── vcn.tf
            │   ├── privkey.pem
            │   └── variable.tf
            │
            └── network/
             ├── flipkart_vcn.tf
             ├── provider.tf
             ├── terraform.tfvars
             └── variable.tf

<img width="307" height="292" alt="image" src="https://github.com/user-attachments/assets/ce427762-f934-42f2-8d6e-8c680b391d84" />

Now open code editor Right-click the network folder in the Explorer pane Select Open in Integrated Terminal.

               Initialize Terraform

 Initialize the Terraform working directory. This command downloads the required provider plugins and prepares the project for deployment.

       
            terraform init


Review the Terraform Execution Plan
Before creating any resources, review the execution plan to validate the changes Terraform will make.

          terraform plan

Verify the following:

Terraform plans to create the Virtual Cloud Network (VCN).
The VCN name, CIDR block, and compartment details match your configuration.
No unexpected resources are listed for creation, modification, or deletion.
 

Create the VCN

Apply the Terraform configuration to provision the OCI resources.

         terraform apply
When prompted, type:

yes
Terraform will begin creating the Virtual Cloud Network (VCN) and any associated resources defined in the configuration.

Expected Result:

Terraform provisions the resources successfully.

A message similar to the following is displayed:

<img width="1592" height="607" alt="image" src="https://github.com/user-attachments/assets/338f2949-d920-4c63-ab26-cd9a32e0b80f" />

**Extend the Terraform Network and Root Modules**

 Create Additional Resource Files in the Template Module
Navigate to the existing terraform_network_template module folder.

Create and configure the following Terraform resource files to define additional network components such as Security Lists, Route Tables, and Subnets.

Module Folder Structure:

              terraform_network_template/
                ├── security_list.tf
                ├── route_table.tf
                └── subnet.tf


 security_list.tf – Configure the OCI Security List resource.

                        resource "oci_core_security_list" "flipkart_security_list" {

                        compartment_id = var.compartment_ocid

                                vcn_id = oci_core_vcn.generated_oci_core_vcn.id

                          display_name = var.security_list_name

                          defined_tags = var.defined_tags

  
                         # Ingress Rule - SSH from Hub VCN
  
                       ingress_security_rules {

                         protocol = "6"

                           source = var.ssh_source_1

                       source_type = "CIDR_BLOCK"

                             tcp_options {

                                min = 22
    
                              max = 22

                       }

                     }

 
 Ingress Rule - Allow Internal VCN Communication


                    ingress_security_rules {

               protocol = "6"

               source = var.ssh_source_2

           source_type = "CIDR_BLOCK"

                  tcp_options {
                min = 22
             max = 22
            }

            }
  
  # Egress Rule - Allow All Outbound Traffic


             egress_security_rules {

              protocol = "all"

              destination = "0.0.0.0/0"

           destination_type = "CIDR_BLOCK"

        }

    }


 route_table.tf – Configure the OCI Route Table resource.

       resource "oci_core_route_table" "flipkart_route_table" {

       compartment_id = var.compartment_ocid

               vcn_id = oci_core_vcn.generated_oci_core_vcn.id

         display_name = var.route_table_name

      }
 

subnet.tf – Configure the OCI Private Subnet resource.

       

        resource "oci_core_subnet" "flipkart_private_subnet" {

                         for_each  = var.subnets

                   compartment_id = var.compartment_ocid

                          vcn_id  = oci_core_vcn.generated_oci_core_vcn.id

                     display_name = each.value.display_name

                       cidr_block = each.value.cidr_block

                         dns_label = each.value.dns_label

        prohibit_public_ip_on_vnic = each.value.prohibit_public_ip_on_vnic

                   route_table_id = oci_core_route_table.flipkar_route_table.id

                security_list_ids  = [
                
             oci_core_security_list.flipkart_security_list.id
      ]

    }


Important Note: existing vcn.tf, variable.tf, and privkey.pem files will remain unchanged.


**Update the Template Module Variables**
Update the existing terraform_network_template/variable.tf file.

The existing VCN variables remain unchanged.

Add the following variables.

           variable "security_list_name" {
             description = "Security List Name"
             type        = string
              }

          variable "route_table_name" {
            description = "Route Table Name"
            type        = string
             }

          variable "ssh_source_1" {
           description = "First SSH Source CIDR"
           type        = string
            }

          variable "ssh_source_2" {
          description = "Second SSH Source CIDR"
          type        = string
          }

           variable "subnets" {
         description = "Subnet Configuration"
        }
    
 **Update the Root Module**
Navigate to the existing network directory and update the following Terraform configuration files to incorporate the new network resources and variable definitions:

    vcn_network/
    ├── flipkart_network.tf
    ├── variable.tf
    └── terraform.tfvars


**Update flipkart_network.tf**
Modify the amazon_network.tf file to extend the reusable terraform_network_template module.

Add the following input variables to support the creation and configuration of the Security List, Route Table, and Private Subnet resources.

            security_list_name = var.security_list_name
            route_table_name   = var.route_table_name

             ssh_source_1       = var.ssh_source_1
             ssh_source_2       = var.ssh_source_2

                        subnets = var.subnets

These variables enable the module to provision and manage the additional networking components in a reusable and configurable manner.



**Update the Root Module Variables**
Update the existing network/variable.tf file to define the input variables required for the newly added networking resources.

The existing VCN-related variables remain unchanged.

Add the following variable definitions to support the configuration of the Security List, Route Table, and Private Subnet resources in the root module. These variables will be passed to the reusable terraform_network_template module during deployment.

         variable "security_list_name" {
          description = "Security List Name"
           type        = string
           }

        variable "route_table_name" {
         description = "Route Table Name"
         type        = string
        }

        variable "ssh_source_1" {
        description = "First SSH Source CIDR"
        type        = string
      }

       variable "ssh_source_2" {
       description = "Second SSH Source CIDR"
       type        = string
      }

       variable "subnets" {
       description = "Subnet Configuration"
     }




**Update terraform.tfvars**
Update the existing terraform.tfvars file to provide values for the newly added input variables.

The existing VCN configuration remains unchanged.

Add the following configuration values to define the Security List, Route Table, and Private Subnet settings that will be used during the Terraform deployment.

           security_list_name = "flipkart_sl"

           route_table_name = "flipkart_rt"

              ssh_source_1 = "10.0.0.0/24"

           ssh_source_2 = "10.0.1.0/24"

     subnets = {
              app = {
            display_name               = "flipkart_pvt_subnet"
            cidr_block                 = "10.0.1.0/25"
            dns_label                  = "flipkartpvt"
            prohibit_public_ip_on_vnic = true
         }
  }


Verify the Updated Project Structure
After completing the configuration, the project structure should look like this.

            ├── terraform_network_template/
                │   ├── vcn.tf
                │   ├── security_list.tf
                │   ├── route_table.tf
                │   ├── subnet.tf
                │   ├── variable.tf
                │   └── priv.pem
                     │
                     └── network/
                      ├── asus_network.tf
                      ├── provider.tf
                      ├── terraform.tfvars
                      └── variable.tf


<img width="301" height="446" alt="image" src="https://github.com/user-attachments/assets/e4485400-49bf-4d82-bddd-50a34479befd" />


Open the Integrated Terminal
In Oci Code editor, right-click the network folder and select Open in Integrated Terminal.

      Initialize Terraform
Since new Terraform resources and input variables have been added to the existing project, reinitialize the Terraform working directory to download any required providers and update the module configuration.

         terrraform init
Verify that the initialization completes successfully before proceeding.

Review the Execution Plan
Review the execution plan to validate the changes before provisioning the additional networking resources.

          terraform plan
Confirm that Terraform plans to create the following resources:

Security List
Route Table
Private Subnet
Note: The existing flipkart_vcn should remain unchanged and must not be recreated.

Step 11. Create the Remaining Network Resources
Apply the Terraform configuration to provision the remaining network resources.

         terraform apply
When prompted for confirmation, enter:

```yes``

Terraform will create the following resources and associate them with the existing flipkart_vcn:

<img width="1530" height="597" alt="image" src="https://github.com/user-attachments/assets/4d9ae875-b66b-46f6-a348-834d78e987f1" />

<img width="1552" height="631" alt="image" src="https://github.com/user-attachments/assets/b5d71b8e-879e-40cf-beb0-2034436a6d61" />

<img width="1541" height="617" alt="image" src="https://github.com/user-attachments/assets/cb33c5c2-3521-44a3-883a-d2acee1e6b36" />

<img width="1482" height="440" alt="image" src="https://github.com/user-attachments/assets/cca6dcdc-e66e-4749-bdfa-f9c3eb3336e8" />

<img width="1545" height="400" alt="image" src="https://github.com/user-attachments/assets/10b13977-c0db-46d8-8575-919d47ec74c4" />

