In this lab, we will connect two instances over a private network

Let's create one more temporary test instance

<img width="1573" height="577" alt="image" src="https://github.com/user-attachments/assets/63d9632e-c3d1-4b2e-869d-a99075653f7c" />

2.Run the ping command for new instance private ip
<img width="802" height="505" alt="image" src="https://github.com/user-attachments/assets/ab69172c-9686-4e71-8759-5709aee1ee74" />

3.Since ping command is not responding, we will add the ingress rule first
<img width="1528" height="477" alt="image" src="https://github.com/user-attachments/assets/f9a6c961-8203-4b7d-b2a7-59110df6f04a" />

We also need a egress rule because outgoing traffic need to be allowed
ADD Egress
<img width="1175" height="68" alt="image" src="https://github.com/user-attachments/assets/34f3d62a-601c-431a-be26-8bc2b51cc55a" />

<img width="632" height="511" alt="image" src="https://github.com/user-attachments/assets/5c4fcd1e-41a0-4a48-9cf5-5bdd834e0163" />

4.Now, let's run the telnet command
<img width="817" height="122" alt="image" src="https://github.com/user-attachments/assets/281b88bd-9bb6-43f5-a8a0-e0324a68878d" />

5.Let's add ingress and egress rule
<img width="1527" height="824" alt="image" src="https://github.com/user-attachments/assets/dc9e0207-c46b-4947-a9fd-ad5122867ced" />

6.Run telnet again
<img width="766" height="178" alt="image" src="https://github.com/user-attachments/assets/fd62b6a9-367f-440c-842c-663dbfb330d0" />




