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
<img width="1852" height="787" alt="image" src="https://github.com/user-attachments/assets/e1dd60f6-eb86-468b-91b0-01ac7b682bae" />



4.Hit create, and the tag namespace has been created
<img width="1446" height="415" alt="image" src="https://github.com/user-attachments/assets/13f56857-2f47-4a21-96d2-83203747c9ef" />

5.Click on Flip_tags and enter the create tag key definition
<img width="1475" height="791" alt="image" src="https://github.com/user-attachments/assets/471cb4e0-5712-41fe-b46e-ab05c9a62f76" />

6.Enter tag key, description, enable cost-tracking and tag value type
<img width="1880" height="785" alt="image" src="https://github.com/user-attachments/assets/704b6328-aa5f-4eb2-aa04-af30daf1f6fc" />
7.Create one more tag key
<img width="1533" height="646" alt="image" src="https://github.com/user-attachments/assets/578c592b-e8e8-4c5a-933d-30381fadce8a" />


8. — Apply Defined Tags to Resource
Step1:Open Resource ,Compute → Instances,Open instance.Click Tags

<img width="1582" height="655" alt="image" src="https://github.com/user-attachments/assets/dc19100a-9268-47bc-8e65-e1318e0ca99e" />

9.Add Defined Tag ,Select Namespace,Select Key,Select Value,Click Add Tag

<img width="1530" height="792" alt="image" src="https://github.com/user-attachments/assets/a516faf4-f3fe-467e-aebc-8a2ffcc86ccf" />

## now we can see the tag is add in the instance.
<img width="1490" height="623" alt="image" src="https://github.com/user-attachments/assets/390df837-cfba-4ec4-aee7-a842baf9746a" />
