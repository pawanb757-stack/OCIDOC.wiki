# Step 1 : Convert file in zip

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

<img width="805" height="462" alt="image" src="https://github.com/user-attachments/assets/46f780f0-c81f-4681-8d43-83b750ee4400" />

after that create a directory

                mkdir scripts

<img width="705" height="197" alt="image" src="https://github.com/user-attachments/assets/2e5bbea0-373c-43b8-8596-62fc2a52f888" />

 go inside the directory

                cd scripts/
to create file

                  touch object_storage.txt   

<img width="797" height="187" alt="image" src="https://github.com/user-attachments/assets/20310126-da83-44ca-a584-80219ae5a1c3" />

Step 2- To convert file in zip format
 
                tar -cvf scripts06052026.tar scripts 
<img width="742" height="147" alt="image" src="https://github.com/user-attachments/assets/6ac1a843-a78b-49e4-be47-d59f9a3432f5" />

create multiple tar files
           