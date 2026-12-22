# Connecting to a cluster using Headlamp {params[number=1;position=prefix;anchor=mk8s-headlamp]}



<info>


This article was translated with the help of artificial intelligence.

</info>

[Headlamp](https://headlamp.dev/) is a graphical interface (GUI) for managing Kubernetes clusters in the Managed Containers service. Headlamp is a more modern and flexible alternative to Lens that allows you to view and edit cluster resources in a browser or a local application without manual `kubectl` commands.

You can install Headlamp in two ways:

- Directly in the cluster ([In-cluster](https://headlamp.dev/docs/latest/installation/in-cluster/) mode). In this mode, Headlamp is installed in the Kubernetes cluster as a single pod. Inside this pod, Headlamp works as a proxy to the Kubernetes API: the browser accesses Headlamp, which accesses the Kubernetes API server. In this mode, you can configure centralized access to the cluster for a group of users without having to install the application on each user's device.

- Locally on your computer as an application ([Desktop](https://headlamp.dev/docs/latest/installation/desktop/) mode). In this mode, when you launch Headlamp, a local Headlamp server and a web interface in the form of an application window are also started in the background. This mode offers better performance and is best suited for individual work with the cluster.

For more information, see the [official Headlamp documentation](https://headlamp.dev/docs/latest/).

## Preparatory steps {params[number=1.1;position=prefix;anchor=mk8s-headlamp-in-cluster-prep]}

<tabs>
<tablist>
<tab>In-cluster installation</tab>
<tab>Local installation</tab>
</tablist>
<tabpanel>



1. [Create](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) a cluster if you have not done so already.
1. [Make sure](../kubectl#mk8s-kubectl-check-connection) that you can connect to the cluster using `kubectl`.
1. On the host from which you plan to connect to the cluster, install `kauthproxy` if the utility is not installed yet:

    1. Download the archive of the required version from the [releases page](https://github.com/int128/kauthproxy/releases):

        * for Linux: `kauthproxy_linux_....zip`;
        * for macOS: `kauthproxy_darwin_....zip`;
        * for Windows: `kauthproxy_windows_....zip`.

    1. Extract the archive.

    1. Place the executable file in a directory that is included in the `PATH` environment variable, for example:

        * for Linux and macOS: in `/usr/local/bin`;
        * for Windows: in `C:\`.

1. On the host from which you plan to connect to the cluster, [install the Helm client](../../install-tools/helm#mk8s-helm) if you have not done so already.

</tabpanel>
<tabpanel>



1. [Create](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) a cluster if you have not done so already.
1. [Make sure](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) that API access is enabled.
1. Install the `client-keystone-auth` plugin to connect to the cluster using [Single Sign-On (SSO)](../../concepts/access-management#mk8s-access-management):

   
   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. Install the `zip` and `unzip` packages if they are not already installed:
   
      ```console
      sudo apt install zip unzip
      ```
   
   1. Run the command in the terminal:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      Installation of the `keystone-auth` utility will begin.
   
   1. If you use a shell other than `bash`, add the path to the utility to the `PATH` environment variable.
   
   1. Restart the shell or run the `source` command.
   
      A hint with the required commands will be displayed once the installation is complete.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Run the command in the terminal:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      Installation of the `keystone-auth` utility will begin.
   
   1. If you use a shell other than `zsh`, add the path to the utility to the `PATH` environment variable.
   
   1. Restart the shell or run the `source` command.
   
      A hint with the required commands will be displayed once the installation is complete.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Run the command in PowerShell:
   
      ```console
      iex (New-Object System.Net.WebClient).DownloadString( `
      'https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/windows/client-install.ps1' `
      )
   
      ```
   
      Installation of the `keystone-auth` utility will begin.
   
   1. Confirm adding the utility's directory to the `PATH` environment variable by entering `Y` in response to the prompt:
   
      ```text
      Add client-keystone-auth installation dir to your PATH? [Y/n]
      ```
   
   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Installing Headlamp {params[number=1.2;position=prefix;anchor=mk8s-headlamp-install]}

<tabs>
<tablist>
<tab>In-cluster installation</tab>
<tab>Local installation</tab>
</tablist>
<tabpanel>



1. Add the Headlamp repository:

   ```console
   helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
   helm repo update
   ```

1. Create the `headlamp` namespace and install Headlamp into it:

   ```console
   helm install my-headlamp headlamp/headlamp --namespace headlamp --create-namespace
   ```

1. Make sure that the pod where Headlamp is installed is running:

   ```console
   kubectl get pods -n headlamp
   ```

   The command output should show the pod status as `Running`.

Other ways to install Headlamp in a cluster are described in the [official documentation](https://headlamp.dev/docs/latest/installation/in-cluster/).

</tabpanel>
<tabpanel>



Install Headlamp on your device using one of the methods described in the [official documentation](https://headlamp.dev/docs/latest/installation/desktop/).

</tabpanel>
</tabs>

## Connecting to the cluster {params[number=1.3;position=prefix;anchor=mk8s-headlamp-in-cluster-connect]}

<tabs>
<tablist>
<tab>In-cluster installation</tab>
<tab>Local installation</tab>
</tablist>
<tabpanel>



1. On the host, run the command in a separate terminal session:

   ```console
   kauthproxy -n headlamp http://my-headlamp.svc
   ```

   Do not close this terminal session, otherwise access to the Headlamp web interface will be lost.

1. Enter the password for your VK Cloud management console if it is not specified in the `kubeconfig` configuration file. `kauthproxy` will periodically request this password again.

After connecting, the Headlamp web interface will open.

</tabpanel>
<tabpanel>



   

1. Specify the password for accessing the cluster in one of the following ways:

   <tabs>
   <tablist>
   <tab>kubeconfig</tab>
   <tab>Temporary environment variable</tab>
   <tab>Permanent environment variable</tab>
   </tablist>
   <tabpanel>
   
   

   This method allows you to specify the password for connecting to a specific cluster.

   Specify the password in the cluster configuration file:

    1. Open the `config.yaml` file.
    1. Uncomment the lines by removing `#`:

       ```yaml

# - name: "OS_PASSWORD"

#  value: "put your password here"
       ```
    1. Specify the password that you use to log in to your VK Cloud management console.

   
   
   </tabpanel>
   <tabpanel>
   
   

   This method allows you to specify the password in a terminal session. The password can be used to connect to multiple clusters, but only for the duration of the session.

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

   Here `<PASSWORD>` is your password for logging in to your VK Cloud management console.

   
   
   </tabpanel>
   <tabpanel>
   
   

      ```console
      export OS_PASSWORD=<PASSWORD>
      ```

   Here `<PASSWORD>` is your password for logging in to your VK Cloud management console.

   
   
   </tabpanel>
   </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   

   This method allows you to specify the password in the user's permanent environment variables. The password can be used to connect to multiple clusters, regardless of the terminal session.

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   <tab>macOS</tab>
   </tablist>
   <tabpanel>
   
   

    1. On the host from which you plan to connect to the cluster, open **Start** → **Settings**.
    1. Select **Edit environment variables for your account** in the search bar.
    1. In the **Environment Variables** window, add a new variable:

        * **Name**: `OS_PASSWORD`;
        * **Value**: your password for logging in to your VK Cloud management console.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Open the `~/.bashrc` file.
    1. Add the following line to the file:

       ```console
       export OS_PASSWORD=<PASSWORD> 
       ```

       Here `<PASSWORD>` is your password for logging in to your VK Cloud management console.

    1. Save the changes.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Open the `.bashrc` or `.zshrc` file.
    1. Add the following line to the file:

       ```console
       export OS_PASSWORD=<PASSWORD> 
       ```

       Here `<PASSWORD>` is your password for logging in to your VK Cloud management console.
   
    1. Save the changes.

   
   
   </tabpanel>
   </tabs>

   
   
   </tabpanel>
   </tabs>

1. Launch the Headlamp application. The page of the cluster whose configuration file you downloaded earlier will open automatically. If you specified more than one cluster, select the desired one manually.

</tabpanel>
</tabs>