        terraform init
<img width="1066" height="282" alt="image" src="https://github.com/user-attachments/assets/c2ec8479-a49b-400d-b640-7ee435286f69" />

<img width="832" height="155" alt="image" src="https://github.com/user-attachments/assets/23b535d4-2019-4c11-ad2d-401a26488538" />

         terraform plan

<img width="1165" height="237" alt="image" src="https://github.com/user-attachments/assets/d1ac6c89-8444-4ac2-bc71-2c856f06ae6c" />
<img width="640" height="252" alt="image" src="https://github.com/user-attachments/assets/c54bf3c1-3a1b-4918-b7e6-022f5396d9b2" />

              terraform apply

<img width="1485" height="252" alt="image" src="https://github.com/user-attachments/assets/39be2db5-25c7-430f-8c94-c6ec0ae742b7" />

 Lets verify the swiggy Compartment

<img width="1547" height="217" alt="image" src="https://github.com/user-attachments/assets/070c3006-eb3c-4ca6-8008-ece8d9456f6c" />
<img width="1412" height="572" alt="image" src="https://github.com/user-attachments/assets/703a7c2d-40ba-4f75-a550-e28b869cd8a6" />

now create child compartment 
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



