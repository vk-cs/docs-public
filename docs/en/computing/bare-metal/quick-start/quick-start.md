# Quick start {params[number=1;position=prefix;anchor=bare-metal-quick-start]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Quick start will help you get started with the Bare Metal service and explore its capabilities. Service setup will be demonstrated using a Bare Metal server with Linux OS installation and SSH connection as an example.

<info>


Windows OS is not supported.

</info>

After completing all the quick start steps, you will:

1. [Create](#bare-metal-quick-start-net-setup) a network.
1. [Rent](#bare-metal-quick-start-order) a Bare Metal server.
1. [Create](#bare-metal-quick-start-jump-host) a separate intermediate host in the form of a Linux virtual machine with an external IP address.
1. [Install the Linux OS](#bare-metal-quick-start-os-setup) on the Bare Metal server.
1. [Connect](#bare-metal-quick-start-connect) to the Bare Metal server via SSH through the previously created intermediate host.

## Preparatory steps {params[number=1.1;position=prefix;anchor=bare-metal-quick-start-preparings]}

1. [Register](../../../intro/onboarding/account#onboarding-account) on the VK Cloud platform.
1. Make sure your account balance is sufficient for:

   - Renting the desired Bare Metal server configuration.
   - Paying for a [virtual machine](../../../computing/iaas/concepts/vm#iaas-concepts-vm) with Linux in a configuration with 1 vCPU, 1 GB RAM, 1 HDD disk of 10 GB, and a public Sprut IP address.

     Prices for the specified resources are available in the [price list](https://cloud.vk.ru/pricelist/).

1. Check whether there are enough [quotas](../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) for:

   - renting one Bare Metal server;
   - creating a virtual machine with the minimum configuration: 1 vCPU, 1 GB RAM, 1 disk;
   - adding one Sprut Floating IP address.

## 1. Create a network {params[number=1.2;position=prefix;anchor=bare-metal-quick-start-net-setup]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Virtual networks** → **Networks** section.
1. Click the **Create** button.
1. Set the network parameters:

   - **Network name**: enter the value `my-net`.
   - **Internet access**: enable the option.
   - **Router**: select the `Create new` option.
    
   Leave the remaining parameters at their default values.

1. Click the **Add network** button.

## 2. Order a server {params[number=1.3;position=prefix;anchor=bare-metal-quick-start-order]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud computing** → **Bare Metal** section.
1. Click the **Rent** button.
1. Set the order parameters:

   - **Configuration**: select the desired server configuration.
   - **Number of servers**: specify the value `1`.
   - **Operating system**: select `No OS`.
   - **Private subnet**: select the `my-net` network and the subnet created by default.

1. Click the **Rent** button.

   After the order is completed, a server with the `Pending` status will appear in the list.

1. Wait until the server status in the list changes to `Active`.

## 3. Create an intermediate host {params[number=1.4;position=prefix;anchor=bare-metal-quick-start-jump-host]}

1. Generate an SSH key for the intermediate host:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows 10/11</tab>
   </tablist>
   <tabpanel>
   
   

   Run the command in the terminal:

   ```bash
   ssh-keygen -t rsa -b 2048 -f ~/.ssh/my_key -N ""
   ```

   Two files, `my_key` and `my_key.pub`, will be created in the `~/.ssh/` directory.

   
   
   </tabpanel>
   <tabpanel>
   
   

   In PowerShell, run the command:

   ```ps
   ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\.ssh\my_key" -N `"`"`"
   ```

   Two files, `my_key` and `my_key.pub`, will be created in the `%USERPROFILE%\.ssh\` directory.

   
   
   </tabpanel>
   </tabs>

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud computing** → **Virtual machines** section.
1. Click the **Create instance** or **Add** button.
1. Set the VM parameters:

   - **Virtual machine name**: enter `my-jump-host`.
   - **Virtual machine type**: select `STD2-1-1`, the minimum configuration.     
   - **Disk type**: select `HDD`. High storage performance is not required for the intermediate host.
   - **Operating system**: select `Ubuntu 24.04`.

   Leave the remaining parameters at their default values.

1. Click the **Next step** button.
1. Configure the VM connection to the network:

   - **Network**: select the `my-net` network and the subnet created by default.
   - **Virtual machine key**: select `Upload public SSH key`.

     A key import form will open. Fill in the **Key name** field and copy your public key into the **Public key** field. You can obtain it by reading the `my_key.pub` file:

     <tabs>
     <tablist>
     <tab>Linux/macOS</tab>
     <tab>Windows 10/11</tab>
     </tablist>
     <tabpanel>
     
     

     Run the command in the terminal:

     ```bash
     cat ~/.ssh/my_key.pub
     ```

     
     
     </tabpanel>
     <tabpanel>
     
     

     In PowerShell, run the command:

     ```ps
     Get-Content "$env:USERPROFILE\.ssh\my_key.pub"
     ```

     
     
     </tabpanel>
     </tabs>

   - **Firewall settings**: add the `ssh` security group.
   - **Assign external IP**: enable the option.
   - **External IP**: select `Allocate new`.

   Leave the remaining parameters at their default values.

1. Click the **Next step** button.
1. Disable the backup setting; it is not needed for the intermediate host.
1. Click the **Create instance** button.
1. Wait for the VM creation to finish and verify that an SSH connection is possible. To do this, enter the command:

   ```bash
   ssh <USERNAME>@<INTERMEDIATE_HOST_IP_ADDRESS>
   ```

   Here:

   - `<USERNAME>` — the default account name that is [used in VK Cloud images](../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account).
   - `<INTERMEDIATE_HOST_IP_ADDRESS>` — the external IP address of the intermediate host.

   When connecting via SSH for the first time, a confirmation prompt will appear:

   ```txt
   The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
   ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
   Are you sure you want to continue connecting (yes/no)?
   ```

   Enter `yes` in the terminal and press ENTER.

1. End the SSH session with the command:

   ```shell
   quit
   ```

## 4. Install the OS {params[number=1.5;position=prefix;anchor=bare-metal-quick-start-os-setup]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Cloud computing** → **Bare Metal** section.
1. In the list of Bare Metal servers, click the name of the desired server.
1. On the server page, click ![ ](../../../assets/more-icon.svg "inline") and select the **Install operating system** option.
1. Set the server parameters:

   - **Name**: enter `my-bare-metal`.
   - **Operating system**: select `Select OS` and the `Ubuntu 24.04` image.

1. Click the **Next step** button.
1. For the **Network** parameter, select the `my-net` network and the subnet created by default.
1. Click the **Install** button and confirm the action.

   The OS installation will start, and the private key file `*.pem` of your key pair will be downloaded automatically. Save it, as you will need it later to connect to the server via SSH.

   The public part of the key will be automatically added to the server.

   <err>

   
   The private key file `*.pem` cannot be restored. If it is lost, you will not be able to connect to the server using the key pair.
   

   </err>

## 5. Connect to the server {params[number=1.6;position=prefix;anchor=bare-metal-quick-start-connect]}

<tabs>
<tablist>
<tab>Linux/macOS</tab>
<tab>Windows 10/11</tab>
</tablist>
<tabpanel>



1. Open a terminal and set the access permissions for the key file:

   ```bash
   chmod 400 <KEY_FILE>
   ```

   Here `<KEY_FILE>` is the path to the `*.pem` file with the private key.

   Example for the key file `MyPrivateKey.pem` located in the `/path/to/file/` directory:

   ```bash
   chmod 400 /path/to/file/MyPrivateKey.pem
   ```

1. Connect to the Bare Metal server.

   First, you need to connect to the intermediate host via its external IP address, and then to the Bare Metal server via its internal IP address. This can be done with a single command:

   ```bash
   ssh -i <KEY_FILE> \
       -J <USERNAME>@<INTERMEDIATE_HOST_IP_ADDRESS> \
          <USERNAME>@<SERVER_INTERNAL_IP_ADDRESS>
   ```

   Here:

   - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
   - `<USERNAME>` — the default account name that is [used in VK Cloud images](../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account). For both the intermediate host and the Bare Metal server, you need to enter the username corresponding to the OS image used on them.
   - `<INTERMEDIATE_HOST_IP_ADDRESS>` — the external IP address of the intermediate host.
   - `<SERVER_INTERNAL_IP_ADDRESS>` — the internal IP address of your Bare Metal server.

   When connecting via SSH for the first time, a confirmation prompt will appear:

   ```txt
   The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
   ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
   Are you sure you want to continue connecting (yes/no)?
   ```

   Enter `yes` in the terminal and press ENTER.

</tabpanel>
<tabpanel>



1. Configure the access permissions for the private key file:

   1. Open the properties of the `.pem` private key file.
   1. Go to the **Security** tab and click the **Advanced** button. The **Advanced Security Settings** window will open.
   1. Click the **Disable inheritance** button and, in the window that opens, select **Remove all inherited permissions from this object**.
   1. In the **Advanced Security Settings** window, click the **Add** button.
   1. In the window that opens, click **Select a principal** and specify the Windows OS user on whose behalf the command line for connecting to the VM will be run.
   1. Confirm the changes by clicking **OK** in each of the opened settings windows.

1. Connect to the Bare Metal server.

   First, you need to connect to the intermediate host via its external IP address, and then to the Bare Metal server via its internal IP address. This can be done with a single command:

   ```ps
   ssh -i <KEY_FILE> `
       -J <USERNAME>@<INTERMEDIATE_HOST_IP_ADDRESS> `
          <USERNAME>@<SERVER_INTERNAL_IP_ADDRESS>
   ```

   Here:

   - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
   - `<USERNAME>` — the default account name that is [used in VK Cloud images](../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account). For both the intermediate host and the Bare Metal server, you need to enter the username corresponding to the OS image used on them.
   - `<INTERMEDIATE_HOST_IP_ADDRESS>` — the external IP address of the intermediate host.
   - `<SERVER_INTERNAL_IP_ADDRESS>` — the internal IP address of your Bare Metal server.

   When connecting via SSH for the first time, a confirmation prompt will appear:

   ```txt
   The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
   ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
   Are you sure you want to continue connecting (yes/no)?
   ```

   Enter `yes` in the terminal and press ENTER.

</tabpanel>
</tabs>

## Delete unused resources {params[number=1.7;position=prefix;anchor=bare-metal-quick-start-clean-up]}

The created resources are billed and consume computing resources. If you no longer need them:

- [Stop](../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) the intermediate host to use it later, or [delete](../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) it permanently.
- [Cancel](../../../computing/bare-metal/instructions/manage-service#bare-metal-manage-service-delete) the Bare Metal server rental.
- [Delete the Floating IP address](../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) assigned to the intermediate host. Floating IP addresses present in the project are billed even if they are not bound to any service.