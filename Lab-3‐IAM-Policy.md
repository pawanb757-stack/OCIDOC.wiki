# IAM Policy

Mainly separate groups like what they can access and what level of services they Can access and which services they can work only. we separate that with the IAM Policy.

there are **FOUR** level of policy such as:

1-Inspect(least level of access)- for auditing.

2-Read-for monitering.

3-USe-for day to day administer.

4-Mange(highest level of access)-for L2 L3 administer or engineer.

**NOTE** Policy syntax: Allow<group>(group name) to <verb>(resource-type) in compartment(comp.name) where clause.

# How to create policy

Open VS Code and give the prompt 'Policy statement for inspect level access in OCI'
<img width="962" height="330" alt="image" src="https://github.com/user-attachments/assets/f237bb45-52a2-4dae-87d7-bf5553cd3933" />

The syntax for sharing the access is "Allow group (group name) to (verb) (resource) in (compartment name) where (condition)"
# How to give access

Step 1: Go to Identity & Security and look for 'Policies'
<img width="1788" height="817" alt="image" src="https://github.com/user-attachments/assets/e54e3f92-5b9f-410c-b0fc-374190a353c1" />

Step 2: On the Policies page, change the filter and select the compartment for which to share the access, then click Create policy
<img width="1902" height="750" alt="image" src="https://github.com/user-attachments/assets/668cf009-8da4-41a7-85bb-4becbd0e8a19" />

Step 3: Give the policy name and description, then click on 'show manual editor'
<img width="1892" height="833" alt="image" src="https://github.com/user-attachments/assets/bb8b3c59-9ea5-4aa7-935b-48b125c485a5" />

Step 4: Now, here we will write the policy statement "Allow developers-group to inspect instance-family in compartment Amazon_compute_storage_compartment" then hit Create

<img width="1868" height="777" alt="image" src="https://github.com/user-attachments/assets/a6816552-69b2-4102-9191-26c3b9638d23" />
<img width="1898" height="722" alt="image" src="https://github.com/user-attachments/assets/cf0cf99d-1e94-47b0-b169-90bb3c15360d" />

Step 5: To change the access level, click on statements, then click on 'Edit policy statement'
<img width="1905" height="851" alt="image" src="https://github.com/user-attachments/assets/c5ed0d8e-d2bc-4b27-a0e5-71a737ee72f6" />
Step 6: Now, change the access level name from inspect to read and hit Save Changes
<img width="1537" height="841" alt="image" src="https://github.com/user-attachments/assets/85da4c7a-df9d-4d9f-85c5-b42bb4e52ea0" />



