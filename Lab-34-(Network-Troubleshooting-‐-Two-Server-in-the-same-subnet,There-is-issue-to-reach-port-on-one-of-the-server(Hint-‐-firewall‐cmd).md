# Scenario :

* Both Server A and Server B reside in the same subnet.

* Basic network connectivity is confirmed, as ping tests between the servers succeed.

* OCI Security Lists and NSG configurations are already properly set up.

* However, attempts to connect on specific ports (such as 22 for SSH, 80 for HTTP, and 443 for HTTPS) fail.

* The root cause is likely related to the host-level firewall on the target Linux server (e.g., firewalld), which may be blocking access to these ports.

## Troubleshooting Steps

From Server

              ping <Server_Private_IP>
               
                      ping 10.0.0.2

If ping works, network connectivity is fine. Our ping works fine.

<img width="780" height="522" alt="image" src="https://github.com/user-attachments/assets/3da69f31-188f-4abf-a7f0-b15f7f0d7a98" />



2. Check Port Connectivity
From Source Server:

        telnet <Server_Private_IP> <Port_Number>
Example:

         telnet 10.0.108 80
<img width="600" height="85" alt="image" src="https://github.com/user-attachments/assets/601854b3-d0bb-4585-8071-d879cd9b52f5" />
Our connection fails, so we have to continue troubleshooting.

3.. Check firewalld Status
         
        systemctl status firewalld
Output:

    running

      If firewalld is running, check firewall rules. Our firewall is active(running).

<img width="842" height="521" alt="image" src="https://github.com/user-attachments/assets/a50f4d03-91bf-4b1a-8e4a-04f2b9efb02c" />

4. Check Allowed Ports
          
           firewall-cmd --list-ports
Example Output:

       80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall

<img width="886" height="92" alt="image" src="https://github.com/user-attachments/assets/dc4c3a0d-ee07-4793-96f1-af6d8469d360" />

5. Add Required Port

Example for port 80:

            firewall-cmd --permanent --zone=public --add-port=80/tcp

<img width="807" height="95" alt="image" src="https://github.com/user-attachments/assets/5159f972-e385-4e66-8295-c5d43fb0af1a" />

Reload firewall:

        firewall-cmd –reload

<img width="502" height="71" alt="image" src="https://github.com/user-attachments/assets/8ecf532b-b536-4b05-a5cd-25263281ac2c" />

Verify:

         firewall-cmd --list-ports
Expected:

80/tcp

<img width="792" height="62" alt="image" src="https://github.com/user-attachments/assets/071316c8-14f6-481f-897c-c725e866d788" />

Now see finaly our port added into firewall port list and showing.

