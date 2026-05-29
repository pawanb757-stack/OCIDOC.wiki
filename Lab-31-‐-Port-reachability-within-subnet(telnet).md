# How to create SL

1.Go to VCN and click on security list
<img width="1866" height="815" alt="image" src="https://github.com/user-attachments/assets/e07672a2-32a3-4350-a8b3-917a5d3ba091" />
<img width="1542" height="726" alt="image" src="https://github.com/user-attachments/assets/d5470a01-61e1-4c18-8f8c-f4cc9d895faa" />


2.Click on 'create security list' and give the name of SL
<img width="1897" height="786" alt="image" src="https://github.com/user-attachments/assets/34d75067-ae2b-48fe-9984-ba279a2195bc" />

3.A custom SL has been created
<img width="1562" height="768" alt="image" src="https://github.com/user-attachments/assets/be5667c7-c65e-45a3-b1bc-c27db7c6382a" />

**Now add custom SL and remove default SL from public subnet**

1.Go to the VCN and click on subnet
<img width="1593" height="706" alt="image" src="https://github.com/user-attachments/assets/67434711-5efd-40cf-ae2a-629298ceb056" />

2.Click on public subnet and go to security
<img width="1543" height="702" alt="image" src="https://github.com/user-attachments/assets/7656eeab-23f8-4da5-b735-599bfd1ff332" />

3.Click on Add security list
<img width="1586" height="647" alt="image" src="https://github.com/user-attachments/assets/b2c6e76c-8b2c-4809-9708-885c13814e28" />

4.Select the custom SL from the dropdown and hit add security list
<img width="1890" height="796" alt="image" src="https://github.com/user-attachments/assets/9d9f26f3-6e85-4579-a16a-5ccdd136776d" />

5.Custom SL has been added to the public subnet
<img width="1583" height="793" alt="image" src="https://github.com/user-attachments/assets/72af95d0-ddad-4051-960f-766bb2dc3ffd" />

6.Now remove the default SL
<img width="1586" height="697" alt="image" src="https://github.com/user-attachments/assets/b9bfa261-d301-48da-be1d-d8213531c19c" />

Default SL has been removed
<img width="1581" height="660" alt="image" src="https://github.com/user-attachments/assets/d7cc6b1a-395d-422c-949f-3cad2938f2d4" />


7.Now we will check if server is reachable
<img width="696" height="360" alt="image" src="https://github.com/user-attachments/assets/d1aac1e9-e1c2-4e08-9ffb-2c5d5fd35c48" />

8.As we can see, we are getting fatal error - connection timed out
<img width="812" height="527" alt="image" src="https://github.com/user-attachments/assets/dd4b55a7-bd6f-4330-9abe-8585c7c2517d" />

Now we will add the ingress rule. We need to add a rule for incoming traffic.

9.Go to the custom SL and add ingress rule
<img width="1550" height="591" alt="image" src="https://github.com/user-attachments/assets/4d3ae9c2-70ee-4bc7-b3c0-e297f463105d" />

10.Click on Add ingress rule
<img width="1892" height="857" alt="image" src="https://github.com/user-attachments/assets/0361661d-023c-4a02-8c88-4c2c4bdee14c" />

11.Source CIDR will be the IP address of network from which we need to allow login to server
<img width="421" height="118" alt="image" src="https://github.com/user-attachments/assets/7f4c03a5-f091-4650-b74f-3ec23ee78866" />

12.Select TCP protocol and Port will be 22 as we are using SSH connection
<img width="1881" height="749" alt="image" src="https://github.com/user-attachments/assets/15fdc2bc-c7ae-4728-a721-b82ae53b3621" />

Click on add rule and then try to login to server via puTTy
<img width="1565" height="670" alt="image" src="https://github.com/user-attachments/assets/4864c07a-0e86-4849-bb4c-b6f0c14d32f8" />

13.open putty and login
<img width="800" height="512" alt="image" src="https://github.com/user-attachments/assets/a38e6bf8-10c1-46a8-bb57-3fea5044d9ef" />

**As we see that server now can be accessed.**

# Ping command

1.Try to ping google.com, as we can see, it is not responding because there is no egress rule written in our custom SL
<img width="807" height="490" alt="image" src="https://github.com/user-attachments/assets/8fbb23ce-84db-498a-9252-ffcb3e7bf555" />

2.Go to the custom SL and add egress rule
<img width="1868" height="777" alt="image" src="https://github.com/user-attachments/assets/9683286c-460c-4360-8d69-3dfe7c122233" />

3.As soon as we added egress rule, ping started responding
<img width="602" height="242" alt="image" src="https://github.com/user-attachments/assets/1dec4749-1fb0-49e8-a94e-42b9288a60da" />

Now try to run telnet so first install telnet
<img width="782" height="392" alt="image" src="https://github.com/user-attachments/assets/6dfb1827-177c-4e11-b560-a405b27edd71" />

6.Since there is no egress rule with TCP protocol, this telnet command is unable to download files
<img width="1549" height="522" alt="image" src="https://github.com/user-attachments/assets/b6dea4e2-91a0-493d-885d-36560410f74a" />

Now try the telnet command again
<img width="802" height="515" alt="image" src="https://github.com/user-attachments/assets/03878b5c-f567-4453-b23f-794b6443cffd" />




