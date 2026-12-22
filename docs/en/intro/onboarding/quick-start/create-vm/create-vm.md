# Cloud Servers: create your first virtual machine {params[number=1;position=prefix;anchor=onboarding-create-vm]}



<info>


This article was translated with the help of artificial intelligence.

</info>

[Cloud Servers](../../../../computing/iaas/concepts/about#iaas-about) is a service that allows you to work with virtual machines. Virtual machines are used for deploying and running applications, databases, workstations, and any other services that operate continuously.

Start working with the [Cloud Servers](/en/computing/iaas) service in any convenient way:

- Follow the [instructions](#onboarding-create-vm-linux) and create your first Linux-based virtual machine from the `Ubuntu 22.04` image and connect to it.
- Watch the [video](#onboarding-create-vm-video), in which a virtual machine is created, disks are selected, and backup and monitoring are configured.
- Take the [free training course](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/). The theoretical part of the course explains what a virtual machine is and what types of VMs and disks there are. In the practical part of the course, you will create a virtual machine, reproduce a malfunction on it, and then resolve this malfunction by restoring the VM from a backup.

<info>

A running VM consumes computing resources and is [billed](../../../../computing/iaas/tariffication#iaas-tariffication).

</info>

## Create a Linux-based VM {params[number=1.1;position=prefix;anchor=onboarding-create-vm-linux]}

After completing all the steps in this instruction, you will create a new virtual machine from the `Ubuntu 22.04` image and connect to it via the SSH protocol.



1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. Go to the **Cloud Computing → Virtual Machines** section.
1. Click the **Create instance** or **Add** button.
1. Expand the **Configuration** block and specify the VM configuration:

   1. In the **Operating system** field, select `Ubuntu 22.04`.
   1. Leave the remaining parameter values at their defaults.

1. Expand the **Network and firewall settings** block and specify the network parameters:

   1. In the **Network** field, select `External network (internet)`.

      In the external network, the virtual machine will automatically be assigned an external IP address.

   1. In the **Virtual machine key** field, select `Create new key`.
   1. Click the **Add security group** button and select the additional `ssh` security group.
   
1. Click the **Create** button. The `.pem` key file will be automatically downloaded to your computer.

   <warn>

   
   Do not close the page until the virtual machine creation process is complete.
   

   </warn>

1. Wait for the virtual machine creation process to complete. The new VM will appear in the list in the **Virtual Machines** section.
1. Wait 10–15 minutes after the VM is successfully created. During this time, the already created VM is being prepared for operation: the operating system is being deployed on its disk, and system tools applying the selected settings to the VM are running.
1. Connect to the VM via the SSH protocol:
   


   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows 10/11</tab>
   <tab>Windows 7/8</tab>
   </tablist>
   <tabpanel>
   
   

   1. Find the downloaded `.pem` key file and copy the path to it.
   1. Make the key accessible only to the current user:

      ```console
      chmod 400 <KEY_PATH>
      ```
   1. Run the command in the terminal:
   
      ```shell
      ssh -i <KEY_PATH> ubuntu@<IP_ADDRESS>
      ```
      Here:

      - `<KEY_PATH>` — path to the `.pem` key file.
      - `<IP_ADDRESS>` — the external IP address of the VM. It can be found in the [management console](https://msk.cloud.vk.com/app/) of VK Cloud in the **Cloud Computing → Virtual Machines** section.
      
      For example:
      
      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```
      
      
      If this is the first connection, a confirmation request will appear:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Type `yes` in the command prompt and press ENTER.
      
   
   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Find the downloaded `.pem` key file and copy the path to it.
   1. Run the command in the command prompt:
   
      ```shell
      ssh -i <KEY_PATH> ubuntu@<IP_ADDRESS>
      ```
      Here:

      - `<KEY_PATH>` — path to the `.pem` key file.
      - `<IP_ADDRESS>` — the external IP address of the VM. It can be found in the [management console](https://msk.cloud.vk.com/app/) of VK Cloud in the **Cloud Computing → Virtual Machines** section.
      
      For example:
      
      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```
   
      
      If this is the first connection, a confirmation request will appear:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Type `yes` in the command prompt and press ENTER.
      
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   On Windows 7/8, use the PuTTY application to connect via SSH.
   
   1. [Install](https://www.putty.org/) PuTTY.
   1. Launch the bundled PuTTYgen application:
   
      1. In the **Conversions** menu, select **Import Key** and specify the existing `.pem` key.
      1. Click the **Save private key** button, select a directory, and specify the desired name for the `.ppk` key.
   
   1. Launch the bundled Pageant application:
   
      1. Right-click the Pageant icon in the taskbar.
      1. In the context menu, select **Add key**.
      1. Select the generated private key in `.ppk` format.
   
   1. Launch PuTTY:
   
      1. In the **Host Name (or IP address)** field, enter the external IP address of the virtual machine. Specify port `22` and connection type `SSH`.
   
         <info>

         
         The external IP address of the VM can be found in the [management console](https://msk.cloud.vk.com/app/) of VK Cloud in the **Cloud Computing → Virtual Machines** section.
         

         </info>
       
      1. In the tree on the left, go to the **Connection → SSH → Auth** category.
      1. Set the **Allow agent forwarding** flag.
      1. Open the **Auth → Credentials** item in the tree on the left.
      1. In the **Private key file for authentication** field, select the `.ppk` file with the private key.
      1. Click the **Open** button.
   
         If this is the first connection to the virtual machine, confirm it in the window that appears.
   
      1. In the terminal window that appears, enter the login `ubuntu`.
   
         If everything is configured correctly, a connection to the server will be established.
   
   
   
   </tabpanel>
   </tabs>



## Video instruction {params[number=1.2;position=prefix;anchor=onboarding-create-vm-video]}

In this video, a virtual machine is created, disks are selected, and backup and monitoring are configured through the VK Cloud management console.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_vm" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239692&hash=816c5b89636647fc&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Training course {params[number=1.3;position=prefix;anchor=onboarding-create-vm-courses]}

Take the [free training course](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/). The theoretical part of the course explains what a virtual machine is and what types of VMs and disks there are. In the practical part of the course, you will create a virtual machine, reproduce a malfunction on it, and then resolve this malfunction by restoring the VM from a backup.

## FAQ {params[number=1.4;position=prefix;anchor=onboarding-create-vm-faq]}

<details>
<summary>What operating systems are available for virtual machines in VK Cloud?</summary>


The full list of ready-made images is available in the management console in the [new virtual machine creation window](https://msk.cloud.vk.ru/app/services/infra/servers/add).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Family</th>
<th class="tableblock halign-left valign-top">License</th>
<th class="tableblock halign-left valign-top">Operating system</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Free</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Almalinux, CentOS, Debian, openSUSE, Ubuntu</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Paid</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux SE, ALT, RED OS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Paid</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows Server</p></td>
</tr>
</tbody>
</table>

If necessary, you can [import an OS image](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) yourself.
</details>

<details>
<summary>How do I scale a virtual machine?</summary>

For vertical scaling of a virtual machine:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud Computing** → **Virtual Machines** section.
1. In the list of virtual machines, click ![ ](../../../../assets/more-icon.svg "inline") for the desired VM.
1. Select the **Change VM type** action.
1. Select a new virtual machine type and click the **Save** button.

   <info>

   The VM will be restarted.

   </info>
</details>

<details>
<summary>How do I link a test VM and a production VM?</summary>


One of two methods is most commonly used:

1. Both VMs are connected to the same private subnet and linked via internal IP addresses.
1. The VMs are connected to different subnets of the same network, and the subnets are linked through a router.

Both methods require configuring [security groups](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups). For example, both VMs can be added to the `default` security group — any inbound and outbound traffic within the group itself is allowed for it.
</details>

<details>
<summary>How do I upload my own OS image?</summary>


You can [import an image](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) from a file via the management console in the [new image creation window](https://msk.cloud.vk.ru/app/services/infra/images) or using the CLI.

<warn>

 Only images in RAW format are supported. If your image is in a different format, [convert it](../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</warn>
</details>

<details>
<summary>What are the ways to connect to a VM?</summary>


Recommended ways to connect to virtual machines:

- via [SSH](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) for Linux-based VMs;
- via [RDP](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) for Windows-based VMs.

If the recommended methods do not work, or the VM has no external IP address, use the [VNC console](../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console-vnc).
</details>

<details>
<summary>How do I connect to a VM and set up an Ngnix web server?</summary>


Watch the video, which shows connecting to a virtual machine via SSH and deploying an Ngnix web server on it.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_nginx" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239333&hash=e178745de33ad86f&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>