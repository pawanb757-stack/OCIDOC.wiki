
<img width="1522" height="794" alt="image" src="https://github.com/user-attachments/assets/be435e5a-e5da-418c-ba1c-896fed3fb66e" />

Step 2: Increase Disk Size

We will receive a rescan commands that needs to be run in PuTTY to increase the size of the block volume after you select Save Changes in the Edit Size or Performance dialog, and you can copy them from that dialog.
<img width="1092" height="316" alt="image" src="https://github.com/user-attachments/assets/5ebc186e-5b26-40c3-b3ce-c4ea41a7752d" />

          lsblk
4 
<img width="722" height="723" alt="image" src="https://github.com/user-attachments/assets/dc1ba8a1-6f4b-4e34-a259-693961701ba3" />

c. and we also check the current size of the specific disk we want to increase

          lsblk -ap /dev/sdb | head -2
<img width="671" height="110" alt="image" src="https://github.com/user-attachments/assets/73d69f90-be09-4708-b432-b7a12beee3bd" />
Now, Edit the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)

          sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1


          echo "1" | sudo tee /sys/class/block/sdb/device/rescan
and then run lsblk command to check disk size is increased or not

        lsblk

         lsblk -ap /dev/sdb | head -2
here we can see disk size is increased
<img width="1020" height="512" alt="image" src="https://github.com/user-attachments/assets/f61a068a-d696-4b07-aadd-638a7e6011c3" />
But logical volume is still not increased
<img width="793" height="268" alt="image" src="https://github.com/user-attachments/assets/833d7411-0389-4130-93d8-557bd9caa0d7" />

##  Verify whether the partition exists
                 sudo parted /dev/sdb print

In the screen below, we can see that the size of the partition remains the same as before.
<img width="797" height="212" alt="image" src="https://github.com/user-attachments/assets/6eff3938-b4dd-468c-bbed-b7ef9d61477a" />

Increase the partition to new size
Now grow the partition

               sudo growpart /dev/sdb 1

below we can see old and new size of partition
<img width="923" height="112" alt="image" src="https://github.com/user-attachments/assets/e00aee2b-9453-4119-9192-5893c7bce206" />

b. Again run the partition command and check the size of part
         
                sudo parted /dev/sdb print
Now size of the partition is increased

<img width="785" height="207" alt="image" src="https://github.com/user-attachments/assets/0ad875bc-78b1-41f6-a86b-cb7e99257025" />

Run lsblk command and check size of disk and partition

        lsblk

## As we can see, the size has increased
<img width="663" height="218" alt="image" src="https://github.com/user-attachments/assets/416a0ac3-d91a-465c-a26d-041a6c33c3b6" />

 Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)

             lvdisplay -am /dev/mapper/vg_u01-lv_u01
 
The logical volume is still the same as before; it has not increased yet
<img width="812" height="409" alt="image" src="https://github.com/user-attachments/assets/796fdb73-8118-4f0a-a6ab-afff7aad184c" />

next, we Resize the Physical Volume

               pvresize /dev/sdb1

               pvdisplay /dev/sdb1
Physical volume still display the old volume in allocated PE
<img width="784" height="284" alt="image" src="https://github.com/user-attachments/assets/bb5d1ee1-af33-4b0b-8578-3f72b35e0b60" />

we can check volume group allocated PE also

            vgdisplay vg_u01
in below screen, we can see total PE,allocated PE and free PE
<img width="908" height="353" alt="image" src="https://github.com/user-attachments/assets/d0c3b503-44c7-4307-ac02-b3fb8261705d" />

As we can see below, Logical volume is still not increased

            df -h
<img width="688" height="251" alt="image" src="https://github.com/user-attachments/assets/4d545052-55bd-46a0-8f95-b365b31525b6" />
<img width="696" height="208" alt="image" src="https://github.com/user-attachments/assets/070b53eb-02b1-4bfd-96b7-7e91380a8839" />

Now, we Extend the Logical volume

                     lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

But df –h still shows the old value
<img width="893" height="233" alt="image" src="https://github.com/user-attachments/assets/d88c42bf-d8a6-486b-a19c-e02f697e4d69" />

The last step is to resize the file system to extended 10 gb with right file format
                 resize2fs /dev/mapper/vg_u01-lv_u01

<img width="1001" height="118" alt="image" src="https://github.com/user-attachments/assets/34a66c75-1d10-4678-a088-915103cfbf88" />

### Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size

<img width="908" height="252" alt="image" src="https://github.com/user-attachments/assets/515962ca-2c59-460d-a607-b3cf26c66135" />



