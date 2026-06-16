# What is a Custom Image?

A Custom Image is a snapshot or copy of an existing compute instance that includes:

* Operating System
* Installed software/applications
* Configurations
* Security settings
* Updates and patches

You can use this image to create new instances with the same configuration. 

 ## Example

Suppose you have a Linux server with:

* Apache Web Server installed
* Java installed
* Application deployed
* Security configurations completed

Instead of configuring every new server from scratch, you create a Custom Image from this server.

When you launch a new instance using the Custom Image, all configurations are already available.

## Why is a Custom Image Important?

**1. Faster Deployment**

Instead of spending 1-2 hours configuring a server, you can launch a ready-to-use server in a few minutes.

**2. Consistency**

All servers have the same software versions, settings, and security configurations.

**3. Disaster Recovery**

If a server fails, you can quickly create a new server from the Custom Image.

**4. Standardization**

Organizations use standard images to ensure every server follows company policies.

**5. Easy Scaling**

When application traffic increases, multiple identical servers can be created quickly.


## How to create custom image

1.Install all the security software

          yum install unzip

          yum install curl
     
         yum list installed curl telnet firewalld unzip

<img width="1116" height="461" alt="image" src="https://github.com/user-attachments/assets/0b07385e-5a28-4356-9cec-36e1c6299c03" />


          yum list installed curl telnet firewalld unzip httpd


<img width="1171" height="207" alt="image" src="https://github.com/user-attachments/assets/ddae3c83-6a82-4177-ac9c-815a8782961c" />

2.Go to the console >> bastion server >> Action >> Create custom image
<img width="1517" height="780" alt="image" src="https://github.com/user-attachments/assets/d2e32885-efcc-43f8-ac8f-415aea86ac88" />

3.Give the name with the creation date and Click on custom images
<img width="1363" height="546" alt="image" src="https://github.com/user-attachments/assets/f688ea5b-d3ca-4933-a4bf-80cd5ff0cf62" />

4.As we can see it has been created with 8GB of size
<img width="1577" height="566" alt="image" src="https://github.com/user-attachments/assets/81452726-be20-46a5-b4ee-f3e38932ec6a" />


**Create instance with custom image**

1.Go to the instances and click on create instance
<img width="1705" height="552" alt="image" src="https://github.com/user-attachments/assets/eea16499-2799-40be-b2d6-e02f7e9e7972" />

2.click on change image >> My images
<img width="1447" height="712" alt="image" src="https://github.com/user-attachments/assets/c670a436-1cb9-4186-8651-354696269faa" />

3.Select the custom image and click on select image
<img width="1487" height="592" alt="image" src="https://github.com/user-attachments/assets/ecb31364-c229-42d9-9eba-1a460ae1defd" />

4.As we can see custom image has been selected
<img width="1556" height="361" alt="image" src="https://github.com/user-attachments/assets/fd4e83ab-492e-4b43-9e31-8cf4bf85d817" />

5.complete the instance creation
<img width="1510" height="776" alt="image" src="https://github.com/user-attachments/assets/f2e09937-98dd-4611-9144-5ecbbe37b38c" />

6.Now will log in to new server with custom image

<img width="807" height="502" alt="image" src="https://github.com/user-attachments/assets/cee91085-9478-47e9-8d29-cb51f6f1d072" />

7.Now we can see if the security software is present or not

            yum list installed httpd

<img width="797" height="95" alt="image" src="https://github.com/user-attachments/assets/99be1986-b406-47be-ace8-23cfe97c6714" />

** security software is present on this server.**