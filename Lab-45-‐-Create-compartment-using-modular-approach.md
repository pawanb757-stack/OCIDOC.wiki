1.First we new create new folder Compartment_module for the reusable Terraform configuration for creating compartment


<img width="316" height="307" alt="image" src="https://github.com/user-attachments/assets/a0344288-ae64-452f-ba0a-fe1b8451704e" />

2.create the main.tf file where the compartment code will be and also create priv.tf fifle where private key paste.

<img width="677" height="392" alt="image" src="https://github.com/user-attachments/assets/b4bde40a-9bad-4d52-a225-e0539f88e7ae" />
<img width="985" height="482" alt="image" src="https://github.com/user-attachments/assets/65c7c70e-d9f9-4822-80bf-6d6096621e89" />

3.Create the provider.tf file inside the compartment_module folder with the OCI provider configuration:

<img width="1362" height="486" alt="image" src="https://github.com/user-attachments/assets/97f0b728-e35a-416a-9363-64e30fd13f72" />

4.Create the variable.tf File

<img width="787" height="502" alt="image" src="https://github.com/user-attachments/assets/3358e71e-67e0-4d5f-9737-5dbd8ccedeca" />

## Now we create compartment "Swiggy_Compartment".      

 1.Create the Compartment Folder

<img width="332" height="222" alt="image" src="https://github.com/user-attachments/assets/30065ae7-0b8d-43d2-90e8-24bbbe4bb7cf" />

2.Create the provider.tf File

<img width="1295" height="247" alt="image" src="https://github.com/user-attachments/assets/d260e0c7-d146-4fdb-936e-e4b92fd7e8c5" />

3.Create the swiggy.tf File

in this file for module configration required some information like below given;

* module source path. 
* Parent Compartment Ocid.
* compartment name.
* compartment description.
* enable delete option.

<img width="1135" height="327" alt="image" src="https://github.com/user-attachments/assets/950a1682-9004-43fc-9e5b-7ef719c1adb2" />

now  Initialize the Terraform 
             
             terraform init

<img width="1066" height="282" alt="image" src="https://github.com/user-attachments/assets/c2ec8479-a49b-400d-b640-7ee435286f69" />

<img width="832" height="155" alt="image" src="https://github.com/user-attachments/assets/23b535d4-2019-4c11-ad2d-401a26488538" />

        
Review the Execution Plan
 
          terraform plan

<img width="1165" height="237" alt="image" src="https://github.com/user-attachments/assets/d1ac6c89-8444-4ac2-bc71-2c856f06ae6c" />
<img width="640" height="252" alt="image" src="https://github.com/user-attachments/assets/c54bf3c1-3a1b-4918-b7e6-022f5396d9b2" />

            
create compartment after below command

      terraform apply

<img width="1485" height="252" alt="image" src="https://github.com/user-attachments/assets/39be2db5-25c7-430f-8c94-c6ec0ae742b7" />

 Lets verify the swiggy Compartment

<img width="1547" height="217" alt="image" src="https://github.com/user-attachments/assets/070c3006-eb3c-4ca6-8008-ece8d9456f6c" />
<img width="1412" height="572" alt="image" src="https://github.com/user-attachments/assets/703a7c2d-40ba-4f75-a550-e28b869cd8a6" />

now create child compartment hence we create two file inside compartment folder 
 
<img width="317" height="117" alt="image" src="https://github.com/user-attachments/assets/9e68ddd1-a4bd-4441-afb5-0fcb89be5536" />

<img width="1772" height="467" alt="image" src="https://github.com/user-attachments/assets/5df87355-5abf-4b85-8460-7a14a954963b" />

<img width="1491" height="282" alt="image" src="https://github.com/user-attachments/assets/793b6c48-5da7-444f-a3a7-e31fd4ebdb19" />

now we can see it's create successfully
<img width="1517" height="482" alt="image" src="https://github.com/user-attachments/assets/5fcabca9-1f6b-412c-9da7-395d7d6a5442" />



Let's Destroy the swiggy Compartment which i have created with the help of below commands.

                    terraform destroy -target=<resource_address>

                terraform destroy -target=module.App_compartment.oci_identity_compartment.App_compartment

<img width="1512" height="259" alt="image" src="https://github.com/user-attachments/assets/b3da9cc5-c74e-4256-b388-911898da7889" />
<img width="1512" height="200" alt="image" src="https://github.com/user-attachments/assets/b4c2138e-7209-46ba-9a95-1e60ce82a0fe" />
<img width="947" height="257" alt="image" src="https://github.com/user-attachments/assets/c786e887-b45b-45e1-a099-e237a5028eb5" />
<img width="1526" height="612" alt="image" src="https://github.com/user-attachments/assets/b74407e5-f16d-4fb4-9679-ca05ec2844dd" />



