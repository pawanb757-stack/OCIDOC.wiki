# What is Tag
In Oracle Corporation OCI, a Tag is a label or metadata that you attach to cloud resources to organize, identify, track, and manage them easily.

Think of tags like name stickers on office files — they help you identify resources quickly.


**Tag Namespace: **A container for a set of tags ensuring name uniqueness across OCI. For example, Operations or Finance.

**Tag Key:** The attribute name you want to assign to a resource, like Environment or Project.

**Tag Value:** The specific value associated with the key, such as Production,Staging,Dev and Test.

### Types of Tags in OCI

Free-form Tags: Simple key-value pairs without strict governance, used for flexible labeling.

Defined Tags: Predefined key-value pairs within a tag namespace, often enforced by policies or standards to maintain consistency across your organization.

# Steps to Tag Namespaces

Step 1- Navigate to Governance & Administration and select the option [Tag Namespaces]
<img width="1901" height="818" alt="image" src="https://github.com/user-attachments/assets/80ffa6a1-26f6-42e2-9687-0cefe75a172e" />

2.Click on Tag Namespace and select the compartment as Root compartment (We need to place the tag on the very top of every app and service for governance)
<img width="1896" height="608" alt="image" src="https://github.com/user-attachments/assets/c4586ecb-fe0c-4ec3-b44a-1ef06c4386d6" />

3.Click on Create tag namespace and fill in the required details
<img width="1872" height="870" alt="image" src="https://github.com/user-attachments/assets/05191da6-ce53-421a-804f-40610086062e" />

4.Hit create, and the tag namespace has been created
<img width="1907" height="547" alt="image" src="https://github.com/user-attachments/assets/3ef743d5-967a-4dd3-bef3-7c7f3a922d95" />

5.Click on Flip_tags and enter the create tag key definition
<img width="1896" height="873" alt="image" src="https://github.com/user-attachments/assets/15556509-8cb2-46a2-ad75-2c46a89c9c50" />

6.Enter tag key, description, enable cost-tracking and tag value type
<img width="1907" height="872" alt="image" src="https://github.com/user-attachments/assets/8be08c09-d338-462d-bb36-38fc91c88a0c" />

7.Create one more tag key
<img width="1892" height="796" alt="image" src="https://github.com/user-attachments/assets/fda1fd5b-ea1e-4a6b-a423-a42fc4e33762" />
<img width="1528" height="457" alt="image" src="https://github.com/user-attachments/assets/d46a39fd-e819-42ad-b5b2-02ddace891fa" />

8. — Apply Defined Tags to Resource
Step1:Open Resource ,Compute → Instances,Open instance.Click Tags

<img width="1582" height="655" alt="image" src="https://github.com/user-attachments/assets/dc19100a-9268-47bc-8e65-e1318e0ca99e" />

9.Add Defined Tag ,Select Namespace,Select Key,Select Value,Click Add Tag

<img width="1533" height="802" alt="image" src="https://github.com/user-attachments/assets/fabb89c8-6baf-411b-b4aa-d461b87b124c" />

## now we can see the tag is add in the instance.
<img width="1597" height="636" alt="image" src="https://github.com/user-attachments/assets/64559953-459c-413e-ad8e-9758370be7ec" />





