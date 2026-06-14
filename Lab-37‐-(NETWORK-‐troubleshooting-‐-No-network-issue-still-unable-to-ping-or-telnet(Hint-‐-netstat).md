 # we will troubleshoot the complete connectivity issue between two servers

we have two servers in running status.

<img width="1546" height="366" alt="image" src="https://github.com/user-attachments/assets/3226c17c-a782-46d8-b75b-fa9f7e000632" />


1.Login both the servers using puTTY.
<img width="1612" height="517" alt="image" src="https://github.com/user-attachments/assets/0a7e25c8-e77e-4fc1-b0a0-939e02031386" />


2.ping the bastion server from bastion source server
                 
             ping 10.0.0.108

<img width="807" height="527" alt="image" src="https://github.com/user-attachments/assets/ec7ac48a-6c79-4187-88ef-beea3c04c9dd" />

3.Next we will telnet on port 80

        telnet 10.0.0.108 80

<img width="637" height="87" alt="image" src="https://github.com/user-attachments/assets/33338f17-0163-4fc2-a9e8-cecd0aa32569" />

            
We Check Both Ingress and Egress Rules.

4.It says connection refused so next we will check the allowed ports in the SL
<img width="1542" height="516" alt="image" src="https://github.com/user-attachments/assets/78ac6dc2-c2aa-4e14-a850-77cd798f5207" />
<img width="1535" height="529" alt="image" src="https://github.com/user-attachments/assets/93005e37-158c-46af-8728-2a7ea40d8bf1" />

5.Now, port 80 is allowed in egress rule for destination so we will again check the telnet

                   telnet 10.0.0.108 80 

<img width="607" height="112" alt="image" src="https://github.com/user-attachments/assets/a5d4c53b-28cd-491c-9fe2-f4d34d3ef0f3" />

6.Again, the same error, now we will check the server-level firewall status and allowed ports
       
                 systemctl status firewall

<img width="792" height="142" alt="image" src="https://github.com/user-attachments/assets/e8228da8-56b8-4937-acd4-b66a702e1772" />

7.Still unable to connect to port 80

<img width="681" height="80" alt="image" src="https://github.com/user-attachments/assets/0129a525-19cd-473c-97a8-a8f598e7d17a" />

Since the connection is refusing, it means no application is running on the server, so we'll start the application on the server.

1.execute this command

           netstat -plan | grep -i 22
          
<img width="806" height="366" alt="image" src="https://github.com/user-attachments/assets/33faf756-f49e-4da7-849f-0d256f7cc6ed" />

                 netstat -plan | grep -i 80

<img width="765" height="912" alt="image" src="https://github.com/user-attachments/assets/81aaf443-ed5a-45be-861e-ead633a633f4" />

2.Now we will install httpd
          
            yum install httpd


<img width="971" height="410" alt="image" src="https://github.com/user-attachments/assets/f59fc746-3bea-4a1b-a82f-7f01d70a18f5" />

3.httpd has been installed so now we will check the status first
        
                 systemctl start httpd

<img width="786" height="92" alt="image" src="https://github.com/user-attachments/assets/4fc79249-784f-4b52-90ea-b7cee3288748" />

4.As we can see, httpd is dead, let's start it
         
              systemctl status httpd

<img width="786" height="516" alt="image" src="https://github.com/user-attachments/assets/296e91bc-4c4c-474a-b4ad-1e8bf3ff89b5" />

5.As we can see that this application is listening on port 80, now telnet on port 80

            telnet 10.0.0.108 80 

<img width="642" height="116" alt="Screenshot 2026-06-12 084622" src="https://github.com/user-attachments/assets/400fe493-15de-472d-8757-f5d0212443aa" />