[Lens](https://k8slens.dev/) is a platform for visualizing and monitoring Kubernetes clusters. It provides a convenient interface for viewing the state of resources, events, metrics, and other data related to the cluster.

## Before you start

1. [Create](/en/kubernetes/mk8s/instructions/create-cluster) a Kubernetes cluster to connect to, or select the cluster from the list in your [management console](https://msk.cloud.vk.com/app/) in the **Kubernetes Clusters → Kubernetes Clusters** section.
1. On the host from which you plan to connect to the cluster, [install Lens](https://docs.lenshq.io/k8slens/getting-started/install-lens/), if you have not done it already.
1. Make sure that [API access is enabled](/en/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. Install the `client-keystone-auth` plugin to connect to the cluster using [Single Sign-On (SSO)](/en/kubernetes/mk8s/concepts/access-management):

   
   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. Install the `zip` and `unzip` packages if they are not installed:
   
      ```console
      sudo apt install zip unzip
      ```
   
   1. In the terminal, run the command:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      The installation of the `keystone-auth` utility will begin.
   
   1. If you are using a command shell other than `bash`, manually add the path to the utility to the `PATH` environment variable.
   
   1. Restart the command shell or run the `source` command.
   
      A prompt with the necessary commands will be displayed once the installation is complete.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. In the terminal, run the command:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      The installation of the `keystone-auth` utility will begin.
   
   1. If you are using a command shell other than `zsh`, manually add the path to the utility to the `PATH` environment variable.
   
   1. Restart the command shell or run the `source` command.
   
      A prompt with the necessary commands will be displayed once the installation is complete.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. In PowerShell, run the command:
   
      ```console
      iex (New-Object System.Net.WebClient).DownloadString( `
      'https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/windows/client-install.ps1' `
      )
   
      ```
   
      The installation of the `keystone-auth` utility will begin.
   
   1. Confirm adding the directory with the utility to the `PATH` environment variable by entering `Y` in response to the prompt:
   
      ```text
      Add client-keystone-auth installation dir to your PATH? [Y/n]
      ```
   
   
   
   </tabpanel>
   </tabs>

## Connecting to cluster


Follow the steps on the host from which you plan to connect to the cluster:

1. Upload the cluster configuration file:

    1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console under the account of the user who will connect to the cluster.
    1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the cluster you need is located.
    1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
    1. Click ![ ](/en/assets/more-icon.svg "inline") for the cluster and select **Get Kubeconfig to access the cluster**.

   The configuration file is automatically created for each new cluster and has a name in the format of `<cluster name>_kubeconfig.yaml`. 

   Let the downloaded file is named `kubernetes-cluster-1234_kubeconfig.yaml` and is located in the `C:\Users\user\.kube` (for Windows) or `/home/user/.kube` (for Linux and macOS) directory. Edit the commands below if needed.

1. The configuration file contains sensitive information that should not be accessible to other users. So restrict access rights to this file:

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo chmod 0600 /home/user/.kube/kubernetes-cluster-1234_kubeconfig.yaml
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   icacls.exe 'C:\Users\user\.kube\kubernetes-cluster-1234_kubeconfig.yaml' `
     /c /t `
     /Inheritance:d `
     /Remove:g BUILTIN\Administrators Everyone Users `
     /Grant:r ${env:UserName}:RW
   ```
   
   
   
   </tabpanel>
   </tabs>   

1. Specify the password for accessing the cluster in one of the following ways:

   <tabs>
   <tablist>
   <tab>kubeconfig</tab>
   <tab>Temporary environment variable</tab>
   <tab>Permanent environment variable</tab>
   </tablist>
   <tabpanel>
   
   

   This method allows you to specify a password for connecting to a specific cluster.

   Specify the password in the cluster configuration file:

    1. Open the `kubernetes-cluster-1234_kubeconfig.yaml` file.
    1. Uncomment the lines:

       ```yaml
       #- name: "OS_PASSWORD"
       #  value: "put your password here"
       ```
    1. Specify your password for authorization in your VK Cloud management console.

   
   
   </tabpanel>
   <tabpanel>
   
   

   This method allows you to specify a password in a terminal session. The password can be used for several clusters, but only for the duration of the session.

   Open a terminal session and specify the password in the console:

      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      $env:OS_PASSWORD = "<PASSWORD>"
      ```

      Here `<PASSWORD>` is your password for authorization in your VK Cloud management console.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      export OS_PASSWORD=<PASSWORD>
      ```

      Here `<PASSWORD>` is your password for authorization in your VK Cloud management console.

      
      
      </tabpanel>
      </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   

   This method allows you to specify the password in constant user variables. The password can be used to connect to multiple clusters, regardless of the terminal session.

      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      <tab>MacOS</tab>
      </tablist>
      <tabpanel>
      
      

      1. On the host from which you plan to connect to the cluster, open **Start** → **Settings**.
      1. Select **Edit current user environment variables** in the search bar.
      1. In the **User environment variables** window, add a new variable:

         - **Name**: `OS_PASSWORD`.
         - **Value**: your password for authorization in your VK Cloud management console.
         
      
      
      </tabpanel>
      <tabpanel>
      
      

      1. Open the `~/.bashrc` file.
      1. Add the following line to the file:

         ```console
         export OS_PASSWORD=<PASSWORD> 
         ```

         Here `<PASSWORD>` is your password for authorization in your VK Cloud management console. 

      1. Save the changes.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. Open the `.bashrc` or `.zshrc` file.
      1. Add the following line to the file:

         ```console
         export OS_PASSWORD=<PASSWORD> 
         ```

         Here `<PASSWORD>` is your password for authorization in your VK Cloud management console.
      
      
      
      </tabpanel>
      </tabs>

   
   
   </tabpanel>
   </tabs>

1. Launch Lens and go to the **Catalog** section.

    <warn>

    

    If you have added a password to temporary environment variables, you need to launch Lens from the same terminal session with the command `lens-desktop`.

    

    </warn>

1. Connect to the cluster in one of the following ways:

   - If you have configured synchronization with the directory of kubeconfig, the cluster is automatically added to the list.
   - If you have not configured the synchronization, start synchronization with kubeconfig and select the file previously downloaded from your VK Cloud management console.

After connecting, the cluster page will open.
