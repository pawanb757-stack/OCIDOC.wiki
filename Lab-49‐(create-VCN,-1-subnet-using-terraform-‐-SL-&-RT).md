
1.Create vcn stack file for terraform

Create VCN from oci console
<img width="1889" height="679" alt="image" src="https://github.com/user-attachments/assets/efa389d0-2fa0-4f92-ae5b-a81549d88cb7" />

   ##hard code from console     provider "oci" {}

resource "oci_core_vcn" "generated_oci_core_vcn" {
	cidr_blocks = ["10.0.0.0/16"]
	compartment_id = "ocid1.compartment.oc1..aaaaaaaabqasxh5mr5l3qp7on3caypjpb6rlr4wh36rekb2h7my3iz6svmeq"
	display_name = "terraform_vcn"
	dns_label = "terraformvcn"
	is_ipv6enabled = "false"
}###ocid ocid1.ormstack.oc1.eu-frankfurt-1.amaaaaaabjoaylqapewrtwnrqiwk3po74wgmbgfd6rthibdd4xdd2qygk6hq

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


    
