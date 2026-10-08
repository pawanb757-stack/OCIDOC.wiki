# Lab 68: Get back into an Oracle Linux server when the SSH key is lost

## What you will do

You will use OCI's browser-based serial console to open a repair screen, add a new login key, then check that you can sign in again. A serial console is a way to control the server from the OCI Console when normal SSH login does not work.

**This procedure is for Oracle Linux 7/8, Oracle Autonomous Linux 7/8, and Oracle Linux Cloud Developer 8. Do not use these boot steps for Ubuntu or another Linux version.**

> **Before you start:** Restarting the server briefly interrupts anyone using it. Make sure that is okay. Keep your new private key secret. You will paste only the public key into the server.

## Before you begin

You need access to the OCI Console and permission to restart this server. Keep this page open so you can follow it in order. The screenshots are placed next to the steps they show.

This guide uses **Cloud Shell**, which runs in your browser and is usually the simplest option. If you already use a local serial-console connection, you can use that instead; see Oracle's instructions linked at the end.

## Step 1 — Make a new login key on your Windows computer

Open **PowerShell** on your computer (not Cloud Shell). Copy this command, paste it into PowerShell, and press Enter:

    ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\oci-lab68-recovery"

If it asks for a passphrase, you may press Enter twice to leave it blank for this lab. The command creates two files in your Windows user folder:

- **oci-lab68-recovery** — private key. Keep this file secret. Do not paste or upload it.
- **oci-lab68-recovery.pub** — public key. This is the one you will add to the server.

Now copy the public key to your clipboard. In the same PowerShell window, run:

    Get-Content "$env:USERPROFILE\oci-lab68-recovery.pub" | Set-Clipboard

Leave PowerShell open. The public key is now ready to paste later. If your computer uses macOS or Linux, use ssh-keygen -t rsa -b 2048 -f ~/.ssh/oci-lab68-recovery instead, then copy the one-line text from the .pub file.

## Step 2 — Open the server's console in OCI

1. In the OCI Console, choose **Compute**, then **Instances**.
2. Click the server you need to repair.
3. Find **Console connection**. It may be under **Resources** or on the **OS Management** tab.
4. Click **Launch Cloud Shell connection**. If asked to replace an old console connection, confirm that choice. Cloud Shell opens at the bottom of the page.
5. Click inside the Cloud Shell console area and press **Enter** once. Leave this window open.

The screenshots below show the instance page and console connection controls. OCI's screen may look slightly different; look for the same labels.

<img width="1872" height="832" alt="OCI instance and console connection screen, screenshot 1" src="https://github.com/user-attachments/assets/9a94cbe1-d0ee-4138-bccf-62a20452075f" />

<img width="1535" height="615" alt="OCI console connection screen, screenshot 2" src="https://github.com/user-attachments/assets/a4844a1d-dd06-4af0-84da-402713aea75e" />

<img width="1902" height="862" alt="OCI console connection screen, screenshot 3" src="https://github.com/user-attachments/assets/a673f71c-2eb3-42ce-b52e-e66d0526dffa" />

## Step 3 — Restart the server and open the boot menu

1. Keep Cloud Shell open. Go back to the OCI instance page and click **Reboot**. Confirm the reboot.
2. Watch the Cloud Shell window while the server restarts. You need to stop the automatic start-up and open the boot menu:
   - **Oracle Linux 8 / Autonomous Linux 8 / Cloud Developer 8:** right after reboot starts, press **Esc** or **F5** repeatedly. If you see **UEFI Boot Manager**, select **UEFI Oracle BlockVolume**, press Enter, then keep pressing Esc until the boot menu appears.
   - **Oracle Linux 7 / Autonomous Linux 7:** when the boot menu appears, press an arrow key to stop the timer.
3. In the boot menu, highlight the first item and press **e**. This opens the temporary edit screen.

The following screenshots show the console during restart and the boot menu. The menu is only visible briefly; if it disappears, reboot and try again.

<img width="1892" height="427" alt="Serial console during restart, screenshot 4" src="https://github.com/user-attachments/assets/af52556e-589b-49f8-a2d3-fe11a8f68af3" />

<img width="1867" height="377" alt="Serial console boot output, screenshot 5" src="https://github.com/user-attachments/assets/1c432e98-7c44-62c4-aef9-8dd2134fae69" />

<img width="892" height="367" alt="Oracle Linux boot menu, screenshot 6" src="https://github.com/user-attachments/assets/013f0689-149d-4459-8573-552c7f9a0a4b" />

## Step 4 — Start the repair screen

You should now see several lines of text. Find the long line that starts with **linuxefi** (Oracle Linux 7/8) or **linux** (Cloud Developer 8). Use the arrow keys to go to the very end of that line. Add one space, then type:

    init=/bin/bash

Press **Ctrl+X** (or **F10**) to continue starting the server. Wait until a plain text prompt appears. This is the repair screen; it may look very different from Windows, but that is expected.

The next screenshot shows the repair prompt.

<img width="1145" height="492" alt="Oracle Linux repair shell prompt, screenshot 7" src="https://github.com/user-attachments/assets/1dd93064-bd22-49f8-86cb-a80f50093a52" />

## Step 5 — Prepare the key file

At the repair prompt, enter these commands **one at a time**, pressing Enter after each line:

    /usr/sbin/load_policy -i

    /bin/mount -o remount,rw /

    cd ~opc/.ssh

    pwd

The last command should show /home/opc/.ssh. If it shows a different location or an error, stop here and ask your OCI administrator for help. Do not continue in a folder you do not recognize.

The first two commands prepare the server so the key file can be safely updated. The screenshots below show this part of the repair.

<img width="1225" height="701" alt="Prepare the key file in the repair shell, screenshot 8" src="https://github.com/user-attachments/assets/738f204a-95a8-492a-bfa6-7e0422ee0068" />

## Step 6 — Save the old key and add the new one

First make a dated backup of the current key list. At the prompt, enter this command and press Enter:

    cp -a authorized_keys "authorized_keys.bak.$(date +%Y%m%d-%H%M%S)"

You should return to the prompt without an error. This keeps a copy of the old login keys in case you need them later.

Now add the new public key. The next command contains a placeholder. Replace **the words inside the single quotes** with the public key that you copied from PowerShell. Keep the single quotes. Paste the complete one-line key, beginning with ssh-rsa, then press Enter:

    printf '%s\n' 'PASTE_YOUR_PUBLIC_KEY_HERE' >> authorized_keys

Set the file permissions by entering these commands, one at a time:

    chown opc:opc authorized_keys

    chmod 700 /home/opc/.ssh

    chmod 600 authorized_keys

The screenshots below show the backup and key update. Your public key will be a long line of text; that is normal. **Never paste the private key.**

<img width="533" height="200" alt="Back up the existing authorized keys, screenshot 9" src="https://github.com/user-attachments/assets/91c06976-8eb6-4fe2-a751-d97997ca186f" />

<img width="892" height="437" alt="Authorized keys folder, screenshot 10" src="https://github.com/user-attachments/assets/9dca1176-2798-4f51-9d6e-be2c4ef7b0e8" />

<img width="1912" height="302" alt="Add the replacement public key, screenshot 11" src="https://github.com/user-attachments/assets/1852541e-0344-4e84-af8d-c5bd27f078a9" />

<img width="927" height="311" alt="Finish adding the replacement public key, screenshot 12" src="https://github.com/user-attachments/assets/2ce33af8-570e-498c-a655-cef91118d4a1" />

## Step 7 — Restart normally and test the new key

At the repair prompt, enter:

    /usr/sbin/reboot -f

Wait for the server to restart fully. On your Windows computer, open a **new PowerShell** window and run this command, replacing SERVER_IP with the server's public IP address from the OCI instance page:

    ssh -i "$env:USERPROFILE\oci-lab68-recovery" opc@SERVER_IP

If asked whether to trust the server, type yes and press Enter. A successful sign-in means the new key works. If you cannot connect, stop and check the server IP and network access with your OCI administrator.

The final screenshot shows an example of checking access after the reboot.

<img width="1497" height="442" alt="Check the SSH login after reboot, screenshot 13" src="https://github.com/user-attachments/assets/51057ea9-c162-4f3f-806a-5250b8335b68" />

## Step 8 — Close the console connection

When you are signed in successfully, return to the OCI instance's **Console connection** page and delete the temporary console connection. This removes the console access link; it does not delete the server. Keep your private key safe. Keep the backup file on the server unless your administrator tells you it is no longer needed.

## Help and official instructions

If the screens do not match this guide, stop before changing anything and check the instructions for your exact Linux image:

- [Oracle: Troubleshooting Instances Using Instance Console Connection](https://docs.oracle.com/en-us/iaas/Content/Compute/References/serialconsole.htm)
- [Oracle: Troubleshooting the SSH Connection](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/troubleshooting-ssh-connection.htm)
- [Oracle: Connecting to a Linux Instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/connect-to-linux-instance.htm)