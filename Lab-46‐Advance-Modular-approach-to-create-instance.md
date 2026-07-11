
1. we create folder instance template which store terraform configuration.

<img width="317" height="172" alt="image" src="https://github.com/user-attachments/assets/fe26fc67-1295-43cd-a353-ef1e04ff77a1" />

2.inside this folder we create provider.tf file where tenancy's required information is must.
<img width="287" height="132" alt="image" src="https://github.com/user-attachments/assets/be7cd909-1df2-4d44-93e9-e37d02a33b3e" />


           provider "oci" { 
              auth                = "APIKey" 
             tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
             user_ocid           = "ocid1.user.oc1..aaaaaaaa4xlohjhqtrkxoiczs3ciwonklen4t2u6vwl24qiba6by7k4f35fq"
             fingerprint         = "0f:43:4e:14:29:d0:d9:f1:46:49:f5:23:07:85:c3:46"
             private_key_path    = "~/instance_tampalet/priv.pem"
            region              = "eu-frankfurt-1"
           }

<img width="1131" height="241" alt="image" src="https://github.com/user-attachments/assets/41435886-98e5-4d38-8a4d-27ee1808b524" />

3. create privkey file inside folder because the Terraform provider for secure authentication with OCI.
<img width="297" height="122" alt="image" src="https://github.com/user-attachments/assets/0fdbce1e-bfa5-447d-95ec-dd1d2691c311" />


<img width="817" height="486" alt="image" src="https://github.com/user-attachments/assets/9445009b-e16e-4713-adbb-07063a2230c2" />

4.create variable.tf file where required input variables, their data types, and descriptions.

These variables will be referenced in the main.tf file to make the configuration reusable and configurable.
<img width="282" height="151" alt="image" src="https://github.com/user-attachments/assets/2911ac75-a8dd-4384-9919-007b17fab759" />

<img width="627" height="450" alt="image" src="https://github.com/user-attachments/assets/20044aed-e6fa-43b3-98d1-35f34199fd84" />

5. Create the main.tf File and Configure the OCI Compute Instance Resource Define the oci_core_instance resource in the main.tf file.
the variables declared in variables.tf using the var.<variable_name> syntax.

<img width="322" height="151" alt="image" src="https://github.com/user-attachments/assets/d80688b7-3bb5-41da-8744-ccac5fe9dc26" />

<img width="1355" height="460" alt="image" src="https://github.com/user-attachments/assets/b0a16b5d-ac53-4568-893b-ca699eff1ee4" />

6.create instance folder prod

<img width="355" height="135" alt="image" src="https://github.com/user-attachments/assets/f5eef9c3-abf5-448d-ae47-2563467fb198" />

7.Create the provider.tf File inside prod.

Note: This provider configuration is included as part of the template module. However, when implementing the Advanced Modular Approach using **for_each**, **count**, or **depends on**, the provider configuration must be defined in the root module for example, the prod folder.

<img width="320" height="102" alt="image" src="https://github.com/user-attachments/assets/a20aa95f-240e-407c-a2f4-416a1d2ce4a7" />
<img width="1132" height="271" alt="image" src="https://github.com/user-attachments/assets/d22e61bb-9cdf-4cf3-8be2-fca093c3d69d" />

NOTE; Move the provider configuration from the template module to the root module ,Remove the provider.tf file from the instance template folder.
Ensure that the root module manages and passes the provider configuration to the child modules After making these changes, run the Terraform commands to initialize and deploy the infrastructure.

8.create instance.tf file

* The module source path (instance_template)
* The compute instance display name
* The number of OCPUs
* The amount of memory (in GB)

This approach promotes code reusability and consistency by allowing the same Terraform module to be used across multiple environments while supplying different configuration values for each environment.

                 module "prod_instance" {
                      source            = "/home/pawanb757/instance_tampalet"
                       for_each          = var.inst_var
                        env_display_name  = each.value.prod_display_name
                 env_memory_in_gbs = each.value.prod_memory_in_gbs
                 env_ocpus         = each.value.prod_ocpus
         }

        for_each          = var.inst_var    #Reads each instance configuration from the terraform.tfvars file 
                                     		#and creates a compute instance for each entry

<img width="305" height="135" alt="image" src="https://github.com/user-attachments/assets/adedc3b2-834c-4079-b08a-6f119e2b3cff" />

<img width="716" height="232" alt="image" src="https://github.com/user-attachments/assets/7f2cf922-9e7b-4d68-9464-3874dce76711" />

9.create variable.tf file inside prod

<img width="227" height="141" alt="image" src="https://github.com/user-attachments/assets/d7b208fa-d4a5-4987-a428-e64aece149dc" />

<img width="542" height="357" alt="image" src="https://github.com/user-attachments/assets/4ce42fd5-b344-4a16-a146-399b536047a8" />


type = map(object({		#Defines the structure of each compute instance.
map is a Terraform collection type that stores data .

   
 variable "inst_var" {
        type = map(object({
            prod_display_name  = string
            prod_memory_in_gbs = string
            prod_ocpus         = string
   })
  )
}
Note; Declare all the variables referenced in the terraform.tfvars file and use them to pass values to the reusable Terraform module.

10.create terraform.tfvars file
 
This file is used to define values for Terraform input variables, allowing environment-specific configurations to be managed separately from the Terraform code.



<img width="310" height="172" alt="image" src="https://github.com/user-attachments/assets/e499962d-5207-455a-a516-e5e22fcc62cd" />




          inst_var = {
        
                
               instance1 = {
            
                     prod_display_name  = "prod_instance"
             
                      prod_memory_in_gbs = "12"
           
                            prod_ocpus         = "1"
                   
                      }

       

                   instance2 = {
            
                        prod_display_name  = "prod2_instance"
           
                        prod_memory_in_gbs = "24"
            
                        prod_ocpus         = "2"
                  
                 }
    }






11.Remove the provider.tf File from the instance-template .


<img width="1190" height="407" alt="image" src="https://github.com/user-attachments/assets/77b7b7d6-384a-4757-a089-2a3dc1d3dbc0" />

Note:


Keep the provider.tf file only inside the env folder. Remove it from the instance_template folder before running Terraform commands.



12.Initialize the Terraform Working Directory

            terraform init


<img width="1470" height="277" alt="image" src="https://github.com/user-attachments/assets/ddba3fe5-8613-4fc0-8b91-61697df2370c" />



13.Review the Execution Plan

          terraform plan


<img width="1372" height="255" alt="image" src="https://github.com/user-attachments/assets/606c24f4-0b2a-4d23-b16d-2f66902b38a0" />


<img width="1432" height="285" alt="image" src="https://github.com/user-attachments/assets/9a8f452c-5395-486f-9dc6-3f383fb0f49b" />


<img width="701" height="306" alt="image" src="https://github.com/user-attachments/assets/f587c677-201c-4145-9f66-afb29fb5ce9d" />


<img width="1382" height="337" alt="image" src="https://github.com/user-attachments/assets/a385571c-15f5-423d-841f-387a1d30b38c" />


<img width="820" height="292" alt="image" src="https://github.com/user-attachments/assets/710533eb-05c7-4a55-a948-550f1f955b5d" />


<img width="1370" height="217" alt="image" src="https://github.com/user-attachments/assets/d596abea-1cdc-4149-b20d-da9813bca6ec" />

   
14.        terraform apply


<img width="1515" height="322" alt="image" src="https://github.com/user-attachments/assets/1006c03b-dd67-485c-9e99-629408320a97" />


<img width="1491" height="317" alt="image" src="https://github.com/user-attachments/assets/e425c676-edc7-499b-847c-ce7bbd24fbe3" />

15. verify instance

<img width="1532" height="312" alt="image" src="https://github.com/user-attachments/assets/9a8761ae-4472-4a87-b06f-875c33b93131" />


16.Destroy the instance

   terraform destroy


<img width="1502" height="262" alt="image" src="https://github.com/user-attachments/assets/029671f2-fae0-4a94-a275-42ffdf27f934" />


<img width="1487" height="316" alt="image" src="https://github.com/user-attachments/assets/961037d7-d3f3-4b04-aab7-ffef3055dedf" />


17.Let's  verify instance terminate from consol.

<img width="1547" height="301" alt="image" src="https://github.com/user-attachments/assets/2db57b55-7b26-4eb9-bc57-8d26a138cb03" />








