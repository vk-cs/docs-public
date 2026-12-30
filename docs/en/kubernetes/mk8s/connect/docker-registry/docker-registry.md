You can connect to the Docker registry if the appropriate [add-on](/en/kubernetes/mk8s/concepts/addons-and-settings/addons) is installed in the cluster.

When [installing](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-registry) an add-on, a standard load balancer with a floating IP address is created for it. Therefore, you can connect to the Docker registry from any host that has Internet access.

## Before you begin {params[anchor=mk8s-docker-registry-before-work]}

1. [Make sure](/en/kubernetes/mk8s/instructions/addons/manage-addons#viewing_addons) that the Docker registry add-on (`docker-registry`) is installed in the cluster.
1. [Make sure](/en/kubernetes/mk8s/connect/kubectl#check_connection) that you can connect to the cluster using `kubectl`.
1. [Get the data](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-registry#mk8s-install-advanced-registry-connect) to access the Docker registry.

## Connecting to the Docker Registry {params[anchor=mk8s-docker-registry-connect]}

On the host from which you plan to connect to the registry:

1. [Install Docker Engine](https://docs.docker.com/engine/install/) if not already installed. There is a choice of either Docker Desktop or a server-side version of Docker Engine without a GUI.

   Docker Engine must be installed on the host from which the registry will be used. Perform the next steps on that host.

1. Add the Docker registry to the list of trusted registries:

   1. Add the `insecure-registries` parameter with the address of the Docker registry endpoint to the Docker `daemon.json` configuration file.

      The address is specified in the format `<DOCKER_REGISTRY_IP_ADDRESS>:<DOCKER_REGISTRY_PORT>`.

      ```json
      {
        ...

        { "insecure-registries": [
          "192.0.2.2:5000"
        ],

        ...
      }
      ```

      The location of this file for different Docker Engine installations is given in [official Docker documentation](https://docs.docker.com/config/daemon/#configure-the-docker-daemon).

   1. Restart the Docker Engine.

      <tabs>
      <tablist>
      <tab>Linux</tab>
      <tab>Windows</tab>
      <tab>macOS</tab>
      </tablist>
      <tabpanel>
      
      

      - For the server version of the Docker Engine, run one of the commands to restart:

        ```console
        sudo systemd restart docker
        ```

        ```console
        sudo service docker restart
        ```

      - For Docker Desktop, use [GUI](https://docs.docker.com/desktop/settings/linux/#docker-engine).

      
      
      </tabpanel>
      <tabpanel>
      
      

      Use [GUI](https://docs.docker.com/desktop/settings/mac/#docker-engine) Docker Desktop.

      
      
      </tabpanel>
      <tabpanel>
      
      

      Use [GUI](https://docs.docker.com/desktop/settings/mac/#docker-engine) Docker Desktop.

      
      
      </tabpanel>
      </tabs>

1. Sign in into the registry:

   ```console
   docker login <DOCKER_REGISTRY_IP_ADDRESS>:<DOCKER_REGISTRY_PORT> --username <DOCKER_REGISTRY_USERNAME>
   ```

   Enter the password for the Docker registry.

Now you can do any operations with the registry, for example, to push Docker images there.

Read more about registry operations in [official Docker documentation](https://docs.docker.com/desktop/).

## Using Docker registry in Kubernetes cluster {params[anchor=mk8s-docker-registry-using]}

In order to deploy workloads in a cluster using images from the Docker registry:

1. Create the `k8s-registry-creds` secret which contains the data to access the registry:

   If the `--namespace` parameter is not provided, then the secret will be created in the default namespace (`default`).

   <warn>

   

   The secret must reside in the same namespace the workload is planned to be deployed in.

   

   </warn>

   <tabs>
   <tablist>
   <tab>Linux (bash) / macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl create secret docker-registry k8s-registry-creds \ 
     --docker-server=<DOCKER_REGISTRY_IP_ADDRESS>:5000 \
     --docker-username=<USERNAME> \
     --docker-password=<PASSWORD> \
     --namespace=<NAMESPACE>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl create secret docker-registry k8s-registry-creds ` 
     --docker-server=<DOCKER_REGISTRY_IP_ADDRESS>:5000 `
     --docker-username=<USERNAME> `
     --docker-password=<PASSWORD> `
     --namespace=<NAMESPACE>
   ```

   
   
   </tabpanel>
   </tabs>

1. Specify in the workload manifest:

   - Name of the created secret in the `imagePullSecrets` parameter.

   - Path to the image from the registry in the `containers.image` parameter.

     The path should be specified in the `<DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>` format.

   Examples of manifests:

   <tabs>
   <tablist>
   <tab>Pod</tab>
   <tab>Deployment</tab>
   <tab>ReplicaSet</tab>
   <tab>StatefulSet</tab>
   <tab>DaemonSet</tab>
   <tab>Job</tab>
   <tab>CronJob</tab>
   </tablist>
   <tabpanel>
   
   

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: my-app
   spec:
     imagePullSecrets:
     - name: k8s-registry-creds
     containers:
     - name: my-app
       image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: ReplicaSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: DaemonSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: batch/v1
   kind: Job
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: batch/v1
   kind: CronJob
   metadata:
     name: my-app
   spec:
     jobTemplate:
       spec:
         template:
           spec:
             imagePullSecrets:
             - name: k8s-registry-creds
             containers:
             - name: my-app
               image: <DOCKER_REGISTRY_IP_ADDRESS>:5000/<IMAGE_DIRECTORY>/<IMAGE_NAME>:<TAG>
   ```

   
   
   </tabpanel>
   </tabs>
