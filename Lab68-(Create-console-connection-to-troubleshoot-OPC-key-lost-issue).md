# Lab 68: Recover SSH access to an Oracle Linux instance using an OCI console connection

## Objective

Create a serial console connection to an OCI compute instance, boot Oracle Linux into a maintenance shell, add a replacement public key for the **opc** user, and verify SSH access.

## Scope and prerequisites

This procedure is for Oracle Linux 7.x/8.x, Oracle Autonomous Linux 7.x/8.x, and Oracle Linux Cloud Developer 8.x. The GRUB steps follow Oracle's documented maintenance-mode procedure. Other distributions, including Ubuntu, use different recovery steps.

You need:

- An OCI user with permission to view the instance and create/delete instance console connections.
- Access to the instance details page and permission to reboot it.
- A new SSH key pair. Keep the **private key** on your workstation and never paste it into OCI or the instance. Only the public key is added to authorized_keys.
- A way to connect to the serial console: OCI Cloud Shell (serial console only) or a local SSH client. A local serial-console connection requires an RSA key pair. For PuTTY/PowerShell on Windows, follow OCI's Windows-specific instructions.

> Rebooting interrupts the instance. Schedule recovery appropriately. The init=/bin/bash change applies to this boot only.

## 1. Create a replacement SSH key pair

On Linux or macOS, generate a key (choose a passphrase if appropriate):

    ssh-keygen -t rsa -b 2048 -f ~/.ssh/oci-lab68-recovery

Use ~/.ssh/oci-lab68-recovery.pub as the public key and ~/.ssh/oci-lab68-recovery as the private key. Keep the private key secure. If you already have a new key pair, use its .pub file instead.

The key used to authenticate the **console connection** is separate from the key you will install for the opc account. For Cloud Shell, OCI creates a temporary console key automatically. For a local connection, create/use an RSA console key and provide its public key when creating the console connection.

## 2. Create and open the serial console connection

In the OCI Console:

1. Open **Compute → Instances** and select the target instance.
2. Open **Console connection** (under **Resources**, or in the **OS Management** tab, depending on the console layout).
3. Choose one:
   - **Launch Cloud Shell connection** to create/open a serial connection in Cloud Shell; or
   - **Create local connection**, provide the public RSA console key, and create the connection. Wait for its state to become **Active**.
4. For a local connection, use the connection's **Actions** menu to copy the command for your client (Linux/macOS or Windows), then run it with the corresponding private key. Verify the server host-key fingerprint against the value shown in OCI before accepting it.
5. Keep the console session open. You should see the console connection notice. If using a local SSH session, press Enter to activate the console if needed.

## 3. Boot Oracle Linux into a maintenance shell

1. With the serial console connected, reboot the instance from the OCI Console.
2. Interrupt the boot loader:
   - **Oracle Linux / Autonomous Linux 8.x and Oracle Linux Cloud Developer 8.x:** during reboot, press **Esc** or **F5** repeatedly. If the UEFI Boot Manager appears, select **UEFI Oracle BlockVolume**, press Enter, then press Esc repeatedly until the GRUB menu appears. If boot messages have already started, reboot and try again.
   - **Oracle Linux / Autonomous Linux 7.x:** when the GRUB menu appears, press an arrow key to stop the automatic boot.
3. Highlight the top boot entry and press **e** to edit it.
4. Find the line beginning with linuxefi (Oracle Linux/Autonomous Linux 7.x or 8.x) or linux (Oracle Linux Cloud Developer 8.x). Go to the end of that line, add a space, then add:

    init=/bin/bash

5. Press **Ctrl+X** (or **F10**) to boot with the temporary change. A Bash maintenance shell should appear. This procedure is documented for Oracle Linux images; if the menu or line differs, stop and use the recovery guide for the exact image/version.

## 4. Back up and add the replacement public key

At the Bash prompt, run:

    /usr/sbin/load_policy -i
    /bin/mount -o remount,rw /
    cd ~opc/.ssh
    pwd
    ls -la

Confirm that pwd is /home/opc/.ssh (or the correct .ssh directory for the image) before changing files. Back up the current key file, then append the **single-line contents** of your new .pub file:

    cp -a authorized_keys "authorized_keys.bak.$(date +%Y%m%d-%H%M%S)"
    printf '%s\n' 'PASTE_THE_COMPLETE_PUBLIC_KEY_LINE_HERE' >> authorized_keys
    chown opc:opc authorized_keys
    chmod 700 /home/opc/.ssh
    chmod 600 authorized_keys

Replace the placeholder with the entire line from oci-lab68-recovery.pub (it starts with a key type such as ssh-rsa). Do not paste the private key. Appending preserves existing authorized keys; the timestamped backup gives you a rollback copy.

If authorized_keys does not exist, or cp reports an error, stop and inspect the user home directory and image documentation rather than continuing blindly. The home path can vary by image.

## 5. Reboot and verify access

1. Reboot from the maintenance shell:

       /usr/sbin/reboot -f

2. Let the instance complete boot. From your workstation, test SSH using the matching private key and the instance's reachable IP address:

       ssh -i ~/.ssh/oci-lab68-recovery opc@INSTANCE_IP

Replace INSTANCE_IP with the instance's public IP, or use the appropriate private network path. Successful login as opc confirms the new key works. If SSH still fails, verify the username, IP/network path, key pair, and file ownership/permissions before making further changes.

## 6. Close and clean up

- Exit the serial-console session (~. on a local SSH serial session, entered at the start of a new line; or exit in Cloud Shell).
- In the instance's **Console connection** page, delete the temporary console connection when finished. This removes the console access resource; it does not delete the compute instance.
- Keep the private key securely. Retain or remove the timestamped authorized_keys backup according to your recovery policy.

## References

- [Oracle: Troubleshooting Instances Using Instance Console Connection](https://docs.oracle.com/en-us/iaas/Content/Compute/References/serialconsole.htm)
- [Oracle: Troubleshooting the SSH Connection](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/troubleshooting-ssh-connection.htm)
- [Oracle: Connecting to a Linux Instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/connect-to-linux-instance.htm)

## Existing walkthrough screenshots

The screenshots below are retained from the original lab for visual reference. Follow the written steps above if a screenshot does not match your OCI Console or image version.

<img width="1872" height="832" alt="OCI console connection setup" src="https://github.com/user-attachments/assets/9a94cbe1-d0ee-4138-bccf-62a20452075f" />
<img width="1535" height="615" alt="OCI console connection setup" src="https://github.com/user-attachments/assets/a4844a1d-dd06-4af0-84da-402713aea75e" />
<img width="1902" height="862" alt="OCI console connection setup" src="https://github.com/user-attachments/assets/a673f71c-2eb3-42ce-b52e-e66d0526dffa" />
<img width="1892" height="427" alt="OCI serial console" src="https://github.com/user-attachments/assets/af52556e-589b-49f8-a2d3-fe11a8f68af3" />
<img width="1867" height="377" alt="OCI serial console" src="https://github.com/user-attachments/assets/1c432e98-7c44-62c4-aef9-8dd2134fae69" />
<img width="892" height="367" alt="GRUB boot menu" src="https://github.com/user-attachments/assets/013f0689-149d-4459-8573-552c7f9a0a4b" />
<img width="1145" height="492" alt="Oracle Linux maintenance shell" src="https://github.com/user-attachments/assets/1dd93064-bd22-49f8-86cb-a80f50093a52" />
<img width="1225" height="701" alt="Remount root filesystem" src="https://github.com/user-attachments/assets/738f204a-95a8-492a-bfa6-7e0422ee0068" />
<img width="533" height="200" alt="Back up authorized keys" src="https://github.com/user-attachments/assets/91c06976-8eb6-4fe2-a751-d97997ca186f" />
<img width="892" height="437" alt="Authorized keys directory" src="https://github.com/user-attachments/assets/9dca1176-2798-4f51-9d6e-be2c4ef7b0e8" />
<img width="1912" height="302" alt="Add the replacement public key" src="https://github.com/user-attachments/assets/1852541e-0344-4e84-af8d-c5bd27f078a9" />
<img width="927" height="311" alt="Add the replacement public key" src="https://github.com/user-attachments/assets/2ce33af8-570e-498c-a655-cef91118d4a1" />
<img width="1497" height="442" alt="Verify SSH connection" src="https://github.com/user-attachments/assets/51057ea9-c162-4f3f-806a-5250b8335b68" />