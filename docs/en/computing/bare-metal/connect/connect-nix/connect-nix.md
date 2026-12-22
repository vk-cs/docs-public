# Connecting to a Bare Metal server with Linux OS {params[number=1;position=prefix;anchor=bare-metal-connect-nix]}



<info>


This article was translated with the help of artificial intelligence.

</info>

SSH is the most common and secure way to connect to a server with a Linux OS. It supports two main authentication methods:

- By password: disabled by default in VK Cloud images for security reasons.
- Using an SSH key: the most secure connection method. Used by default in VK Cloud images.

## Preparatory steps {params[number=1.1;position=prefix;anchor=bare-metal-connect-server-preparatory-steps]}

1. Make sure you have the private key file `*.pem`, which is downloaded when [installing the OS](../../../../computing/bare-metal/instructions/os-setup#bare-metal-os-setup) from VK Cloud images.
1. Make sure the Bare Metal server is running and the OS boot process has completed, for example, via the [VNC console](../../../../computing/bare-metal/connect/console#bare-metal-console).
1. If network filtering tools are used on the server (`ufw`, `nftables`, `iptables`, etc.), add a rule to allow access via the SSH protocol (TCP port `22`).
1. Make sure the SSH service on the Bare Metal server is started and running. You can check the service status using the command:

   ```shell
   sudo service sshd status
   ```

<warn>



If connecting to the virtual machine via SSH is impossible or unavailable, use the [VNC console](../../../../computing/bare-metal/connect/console#bare-metal-console).

</warn>

## Connecting to a Bare Metal server {params[number=1.2;position=prefix;anchor=bare-metal-connect-server]}

<tabs>
<tablist>
<tab>Linux/macOS</tab>
<tab>Windows 10/11</tab>
</tablist>
<tabpanel>



1. Open a terminal and set the permissions for the key file:

   ```bash
   chmod 400 <KEY_FILE>
   ```

   Here `<KEY_FILE>` is the path to the `*.pem` file with the private key.

   Example for the key file `MyPrivateKey.pem` located in the `/path/to/file/` directory:

   ```bash
   chmod 400 /path/to/file/MyPrivateKey.pem
   ```

1. Connect to the server:

   <tabs>
   <tablist>
   <tab>By external IP address</tab>
   <tab>By internal IP address</tab>
   </tablist>
   <tabpanel>
   
   

   If your server is configured for connection via an external IP address (for example, through an advanced router), run the command:

   ```bash
   ssh -i <KEY_FILE> \
          <USERNAME>@<SERVER_EXTERNAL_IP_ADDRESS>
   ```

   Here:

   - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
   - `<USERNAME>` — the default account name, which [is used in VK Cloud images](../../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account).
   - `<SERVER_EXTERNAL_IP_ADDRESS>` — the IP address configured for connecting to the server from outside.

   
   If this is the first connection, a confirmation request will appear:
   
   ```txt
   The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
   ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
   Are you sure you want to continue connecting (yes/no)?
   ```
   
   Type `yes` in the command prompt and press ENTER.
   

   
   
   </tabpanel>
   <tabpanel>
   
   

   If your Bare Metal server does not have an external IP address, connect to it through an intermediate server:
   
   1. Set up the intermediate server if it has not been set up yet. The intermediate server can be, for example, a [virtual machine](../../../../computing/iaas/concepts/vm#iaas-concepts-vm) that:

      - is in the same network as the Bare Metal server;
      - has an external IP address.

      If you do not have a VM that meets these requirements:

      1. [Find out](../../../../computing/bare-metal/instructions/manage-server#bare-metal-server-get-info) which network your Bare Metal server is connected to and its internal IP address.
      1. [Create a new](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) or [connect an existing](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net) VM with the following parameters:

         - **Network**: select the same network to which the Bare Metal server is connected.
         - **Assign an external IP address**: enable this option. A [Floating IP address](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) will be assigned to the VM.

      1. Make sure that the connection to the intermediate server via the external IP address works.
   
   1. Connect to the Bare Metal server.

      First, you need to connect to the intermediate server via its external IP, and then to the Bare Metal server via its internal IP. This can be done with a single command:

      ```bash
      ssh -i <KEY_FILE> \
          -J <USERNAME>@<INTERMEDIATE_SERVER_IP_ADDRESS> \
             <USERNAME>@<SERVER_INTERNAL_IP_ADDRESS>
      ```

      Here:

      - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
      - `<USERNAME>` — the default account name, which [is used in VK Cloud images](../../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account). For both the intermediate server and the Bare Metal server, you need to enter the user name corresponding to the OS image used on each of them.
      - `<INTERMEDIATE_SERVER_IP_ADDRESS>` — the external IP address of the intermediate server.
      - `<SERVER_INTERNAL_IP_ADDRESS>` — the internal IP address of your Bare Metal server.

      
      If this is the first connection, a confirmation request will appear:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Type `yes` in the command prompt and press ENTER.
      

   
   
   </tabpanel>
   </tabs>

</tabpanel>
<tabpanel>



1. Set the permissions for the private key file:

   1. Open the properties of the `.pem` private key file.
   1. Go to the **Security** tab and click the **Advanced** button. The **Advanced Security Settings** window will open.
   1. Click the **Disable inheritance** button and in the window that opens select **Remove all inherited permissions from this object**.
   1. In the **Advanced Security Settings** window, click the **Add** button.
   1. In the window that opens, click **Select a principal** and specify the Windows OS user under which the command prompt for connecting to the VM will be run.
   1. Confirm the changes by clicking **OK** in the open settings windows one by one.

1. Connect to the server:

   <tabs>
   <tablist>
   <tab>By external IP address</tab>
   <tab>By internal IP address</tab>
   </tablist>
   <tabpanel>
   
   

   If your server is configured for connection via an external IP address (for example, through an advanced router), run the command:

   ```ps
   ssh -i <KEY_FILE> `
          <USERNAME>@<SERVER_EXTERNAL_IP_ADDRESS>
   ```

   Here:

   - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
   - `<USERNAME>` — the default account name, which [is used in VK Cloud images](../../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account).
   - `<SERVER_EXTERNAL_IP_ADDRESS>` — the IP address configured for connecting to the server from outside.

   
   If this is the first connection, a confirmation request will appear:
   
   ```txt
   The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
   ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
   Are you sure you want to continue connecting (yes/no)?
   ```
   
   Type `yes` in the command prompt and press ENTER.
   

   
   
   </tabpanel>
   <tabpanel>
   
   

   If your Bare Metal server does not have an external IP address, connect to it through an intermediate server:
   
   1. Set up the intermediate server if it has not been set up yet. The intermediate server can be, for example, a [virtual machine](../../../../computing/iaas/concepts/vm#iaas-concepts-vm) that:
      
      - is in the same network as the Bare Metal server;
      - has an external IP address.

      If you do not have a VM that meets these requirements:

      1. [Find out](../../../../computing/bare-metal/instructions/manage-server#bare-metal-server-get-info) which network your Bare Metal server is connected to and its internal IP address.
      1. [Create a new](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) or [connect an existing](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net) VM with the following parameters:

         - **Network**: select the same network to which the Bare Metal server is connected.
         - **Assign an external IP address**: enable this option. A [Floating IP address](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) will be assigned to the VM.

      1. [Make sure](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix-os) that the connection to the intermediate server via the external IP works.
   
   1. Connect to the Bare Metal server.

      First, you need to connect to the intermediate server via its external IP, and then to the Bare Metal server via its internal IP. This can be done with a single command:

      ```ps
      ssh -i <KEY_FILE> `
          -J <USERNAME>@<INTERMEDIATE_SERVER_IP_ADDRESS> `
             <USERNAME>@<SERVER_INTERNAL_IP_ADDRESS>
      ```

      Here:

      - `<KEY_FILE>` — the path to the `*.pem` file with the private key.
      - `<USERNAME>` — the default account name, which [is used in VK Cloud images](../../../../computing/iaas/concepts/oper-system#iaas-oper-system-default-account). For both the intermediate server and the Bare Metal server, you need to enter the user name corresponding to the OS image used on each of them.
      - `<INTERMEDIATE_SERVER_IP_ADDRESS>` — the external IP address of the intermediate server.
      - `<SERVER_INTERNAL_IP_ADDRESS>` — the internal IP address of your Bare Metal server.

      
      If this is the first connection, a confirmation request will appear:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Type `yes` in the command prompt and press ENTER.
      

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>