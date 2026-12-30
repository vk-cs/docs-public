Quickstart will help you get started with the service and become familiar with its features.

After going through all the steps of the quickstart, you will:

1. Create a small Kubernetes cluster.
1. Learn how to connect to it.
1. Become familiar with Kubernetes and [addons for it](/en/kubernetes/mk8s/concepts/addons-and-settings/addons):
   1. Connect management and monitoring tools.
   1. Load the Docker images into the Docker registry.
   1. Deploy simple applications based on the downloaded images, with the ability to use VK Object Storage.
   1. Provide access to the deployed applications using Kgateway.
   1. Make sure that these applications actually work.

<warn>



A running Kubernetes cluster consumes computing resources.

After completing the quickstart, [stop or delete the cluster](#mk8s-quick-start-delete-resources) if you no longer need it.

</warn>

## 1. Create and configure the cluster

### 1.1. Create a cluster

1. Go to [VK Cloud management console](https://msk.cloud.vk.com/app/).
1. Select the [project](/en/tools-for-using-services/account/concepts/projects) where the cluster will be placed.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. If there are no clusters in the selected project yet, click **Create cluster**. Otherwise, click **Add**.
1. Select the **New generation** option and click the **Continue** button.

1. In the **Configuration** block, select the latest available Kubernetes version.

1. In the **Master nodes** block, click the **Set up** button and specify the following:

   1. **Cluster name**: for example, `vk-cloud-k8s-quickstart`.
   1. **Cluster type**: `Standard`.
   1. **Availability zone:** `Moscow (PA2)`.

      <info>

      

      Configuration files for creating and configuring resources in the cluster are designed to use this zone.

      If you choose another zone, adjust configuration files.

      

      </info>
   
   1. Leave the other settings unchanged.

1. In the **Network and settings** block, click the **Set up** button and specify the following:

   1. **Network:** `Create new network`.
   1. **Assign external IP:** make sure this option is selected.
   1. Leave the other settings unchanged.

1. In the **Node group** block, click the **Set up** button and specify the following:

   1. **Node type:** `STD3-4-4`.
   1. **Availability zone:** `Moscow (PA2)`.

      <info>

      

      Configuration files for creating and configuring resources in the cluster are designed to use this zone.

      If you choose another zone, adjust configuration files.

      

      </info>

   1. Leave the other settings unchanged.

1. Click the **Create** button.

Wait for the cluster to be created, this process might take a while.

### 1.2. Install add-ons in the cluster

<warn>



When installing the Docker Registry add-on, a [standard load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types) will be created for it.

Usage of the load balancer is [charged](/en/networks/vnet/tariffication).

</warn>

1. [Install](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-registry) the `docker-registry` add-on.

   Write down the data for accessing the Docker registry.

1. [Install](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring) the `kube-prometheus-stack` add-on.

   [Specify](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring-temp-password) a password for the Grafana web interface. If you don't specify a password, one will be generated automatically and you'll need to [retrieve it](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring-get-password) from the Kubernetes secret.

1. [Install](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-kgateway) the `kgateway` add-on with default parameters.

Further, the following values will be used in the commands and configuration files for the example. Replace them with the ones that are relevant to you.

| Parameter                                                   | Value                      |
| ----------------------------------------------------------- | -------------------------- |
| IP address of the load balancer<br>for Kgateway             | `192.0.2.2`              |
| URL of the Docker registry endpoint                         | `192.0.2.22:5000`          |
| Login of the Docker registry user                           | `registry`                 |
| Password of the Docker registry user                        | `registry-password-123456` |
| The password of the user `admin` for Grafana                | `grafana-password-123456`  |

### 1.3. Configure the environment to work with the cluster

Set up the host from which you will work with the cluster.
This can be a real computer or a virtual machine.

Install the following tools on the host:

- A browser.
- The `kubectl` utility. For the details, refer to [Connecting to cluster using kubectl](/en/kubernetes/mk8s/connect/kubectl) and the [official documentation](https://kubernetes.io/docs/tasks/tools/#kubectl).

  <warn>

  

  Download a version of `kubectl` that matches the version of the cluster, or differs by one minor version in any direction.

  For example, versions 1.31, 1.32, and 1.33 of `kubectl` are compatible with cluster version 1.32.1.

  

  </warn>

- The `client-keystone-auth` utility. See [Connecting to cluster using kubectl](/en/kubernetes/mk8s/connect/kubectl) for details.
- The [curl](https://curl.se/download.html) utility.
- [Docker Engine](https://docs.docker.com/engine/install/):
  - For Windows and macOS: Docker Desktop.
  - For Linux, Docker Desktop is also recommended, but you can install and use Docker from the command line.

## 2. Connect to the cluster

1. Add the **Administrator Kubernetes** role in management console for the user on whose behalf the connection to the cluster will be performed:

   1. Go to VK Cloud [management console](https://msk.cloud.vk.com/app/).
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the previously created cluster is located.
   1. Go to **Manage access**.
   1. Click ![ ](/en/assets/more-icon.svg "inline") for the required user and select **Edit**.
   1. Select the **Kubernetes Administrator** role from the drop-down list.
   1. Save your changes.

1. [Activate API access](/en/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) for this user.

1. Get kubeconfig for the cluster in [VK Cloud management console](https://msk.cloud.vk.com/app/):

   1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
   1. Find the required cluster in the list, then select **Get Kubeconfig to access the cluster** in its menu.

1. Specify the path to kubeconfig in the `$KUBECONFIG` environment variable. The variable is only active in the current terminal session.

   The commands below assume that kubeconfig has been downloaded into the `~/Downloads` directory under the name `mycluster_kubeconfig.yaml`.

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export KUBECONFIG="$HOME/Downloads/mycluster_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $env:KUBECONFIG = "$HOME\Downloads\mycluster_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   </tabs>

1. Check that `kubectl` can connect to the cluster:

   1. Run the command:

      ```console
      kubectl cluster-info
      ```

   1. Enter the user password from your VK Cloud account.

   If the cluster works properly and `kubectl` is configured to work with it, similar information will be displayed:

   ```text
   Kubernetes control plane is running at...
   CoreDNS is running at...

   To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
   ```

## 3. Get access to cluster monitoring tools

An add-on with [monitoring tools](/en/kubernetes/mk8s/monitoring) based on Prometheus and Grafana was installed in the cluster.

1. Find the Grafana service name using the following command:

   ```console
   kubectl -n prometheus-monitoring get svc -l app.kubernetes.io/name=grafana
   ```

   The command output will show the Grafana service name in the format `<APP_NAME>-grafana`. If the app name was auto-generated when installed via the management console, the service name will look like `addon-<HASH>-grafana`, for example, `addon-c01ea19419-grafana`.

1. Grant external access to Grafana via `port-forward` using the service name:

   ```console
   kubectl -n prometheus-monitoring port-forward service/<GRAFANA_SERVICE_NAME> 8001:80
   ```

   <warn>

   
   - Do not close this session or you will lose access to the Grafana web interface.
   - If port `8001` is already in use by another application, modify the command to use a free port.
   

   </warn>

1. Launch the Grafana web interface:

   1. In your browser, go to the URL `http://127.0.0.1:8001/`.
   1. Authorize with the login/password pair `admin`/`grafana-password-123456`.
   1. If a password change is requested, change it.

1. Select **Dashboards → Browse** from the side menu of any pre-configured dashboard to get information about the cluster resources.

## 4. Upload the necessary images to the Docker registry {params[anchor=mk8s-quick-start-upload-to-registry]}

The [Docker Registry add-on](/en/kubernetes/mk8s/connect/docker-registry) was installed in the cluster which will store the Docker images.

<info>



To best demonstrate the capabilities of the cluster, a special Docker image with the NGINX web server will be built next.
The image is based on the [plaintext demo image](https://github.com/nginxinc/NGINX-Demos/tree/master/nginx-hello-nonroot) from NGINX.

</info>

To put your own images in the Docker cluster registry:

1. Add the Docker registry to the list of trusted registries:

   1. Add the following parameter to the Docker `daemon.json` configuration file with the URL of the Docker registry endpoint:

      ```json
      {
        ...

        "insecure-registries": [
          "192.0.2.22:5000"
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
      
      

      Do one of the following:

      - Run one of the commands to perform restart:

        ```console
        sudo systemd restart docker
        ```

        ```console
        sudo service docker restart
        ```

      - [Restart the Docker Engine](https://docs.docker.com/desktop/settings/linux/#docker-engine) from the Docker Desktop GUI (if installed).

      
      
      </tabpanel>
      <tabpanel>
      
      

      [Restart the Docker Engine](https://docs.docker.com/desktop/settings/windows/#docker-engine) from the Docker Desktop GUI.

      
      
      </tabpanel>
      <tabpanel>
      
      

      [Restart the Docker Engine](https://docs.docker.com/desktop/settings/mac/#docker-engine) from the Docker Desktop GUI.

      
      
      </tabpanel>
      </tabs>

1. Build a Docker image:

   1. Create a directory for the files and navigate to it:

      <tabs>
      <tablist>
      <tab>Linux/macOS</tab>
      <tab>Windows</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      mkdir ~/image-build && cd ~/image-build
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      mkdir ~/image-build; cd ~/image-build
      ```

      
      
      </tabpanel>
      </tabs>

   1. Place the following files in this directory:

      <details>
      <summary>Dockerfile</summary>


      ```ini
      FROM nginx:mainline-alpine

      RUN chmod -R a+w /var/cache/nginx/ \
              && touch /var/run/nginx.pid \
              && chmod a+w /var/run/nginx.pid \
              && rm /etc/nginx/conf.d/*

      COPY nginx-config.conf /etc/nginx/conf.d/
      USER nginx
      ```

      
      </details>

      <details>
      <summary>nginx-config.conf</summary>


      ```ini
      server {
          listen 8080;

          location / {

              set $k8s_pv "not present";

              if (-d /etc/nginx/k8s_demo_pv/) {
                set $k8s_pv "present";
              }

              default_type text/plain;
              expires -1;
              return 200 'Server address: $server_addr:$server_port\nServer name: $hostname\nDate: $time_local\nURI: $request_uri\nRequest ID: $request_id\nRemote address (Kgateway): $remote_addr\nX-Forwarded-For (Request source): $http_x_forwarded_for\n\nK8S Persistent Volume status: $k8s_pv\n';
          }
      }
      ```

      
      </details>

   1. Run the build process:

      ```console
      docker build . -t 192.0.2.22:5000/nginx-k8s-demo:latest
      ```

   Wait until the image build is complete.

1. Place the built image in the Docker registry:

   1. Sign in to the registry:

      ```console
      docker login 192.0.2.22:5000 --username registry --password registry-password-123456
      ```

   1. Push the image to the registry:

      ```console
      docker push 192.0.2.22:5000/nginx-k8s-demo:latest
      ```

   1. Check that the image is in the registry:

      ```console
      curl -k -X GET -u registry:registry-password-123456 https://192.0.2.22:5000/v2/_catalog
      ```

      Output should give you the similar information:

      ```text
      {"repositories":["nginx-k8s-demo"]}
      ```

   1. Create a Kubernetes secret so you can access the uploaded image from Kubernetes:

      ```console
      kubectl create secret docker-registry k8s-registry-creds --docker-server=192.0.2.22:5000 --docker-username=registry --docker-password=registry-password-123456
      ```

## 5. Deploy demo applications

Based on the `nginx-k8s-demo` image loaded in the Docker registry, two applications will be deployed: `tea` and `coffee`.
For each of the applications the following will be created:

- [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), so that data volumes can be mounted inside the application.
- [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), in which will be set:
  - Number of replicas.
  - Volume to mount in pod.
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) to provide access to the application. Kgateway will forward incoming requests to this Service.

To deploy the applications:

1. Create a directory for the files and navigate to it:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   mkdir ~/k8s-deployments && cd ~/k8s-deployments
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   mkdir ~/k8s-deployments; cd ~/k8s-deployments
   ```

   
   
   </tabpanel>
   </tabs>

1. Place the following files in this directory:

   <details>
   <summary>deploy-coffee.yaml</summary>


   ```yaml
   kind: PersistentVolumeClaim
   apiVersion: v1
   metadata:
     name: k8s-demo-pvc-coffee
   spec:
     storageClassName: "csi-ceph-ssd-pa2"
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: coffee
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         volumes:
           - name: k8s-pv-coffee
             persistentVolumeClaim:
               claimName: k8s-demo-pvc-coffee
         imagePullSecrets:
           - name: k8s-registry-creds
         containers:
           - name: coffee
             image: 192.0.2.22:5000/nginx-k8s-demo:latest
             imagePullPolicy: Always
             ports:
               - containerPort: 8080
             volumeMounts:
               - name: k8s-pv-coffee
                 mountPath: /etc/nginx/k8s_demo_pv

   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc
   spec:
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: coffee
   ```

   
   </details>

   <details>
   <summary>deploy-tea.yaml</summary>


   ```yaml
   kind: PersistentVolumeClaim
   apiVersion: v1
   metadata:
     name: k8s-demo-pvc-tea
   spec:
     storageClassName: "csi-ceph-ssd-pa2"
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: tea
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: tea
     template:
       metadata:
         labels:
           app: tea
       spec:
         volumes:
           - name: k8s-pv-tea
             persistentVolumeClaim:
               claimName: k8s-demo-pvc-tea
         imagePullSecrets:
           - name: k8s-registry-creds
         containers:
           - name: tea
             image: 192.0.2.22:5000/nginx-k8s-demo:latest
             imagePullPolicy: Always
             ports:
               - containerPort: 8080
             volumeMounts:
               - name: k8s-pv-tea
                 mountPath: /etc/nginx/k8s_demo_pv

   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: tea-svc
   spec:
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: tea
   ```

   
   </details>

   <warn>

   

   Note that the configuration files `deploy-coffee.yaml` and `deploy-tea.yaml` for Persistent Volume Claim specify the storage class corresponding to the availability zone of the node (PA2) on which you plan to deploy applications.

   Attempting to place an application on a node in one availability zone to which a volume from another availability zone is mounted will fail.

   

   </warn>

1. Deploy the applications:

   ```console
   kubectl apply -f deploy-coffee.yaml -f deploy-tea.yaml
   ```

1. Check if the deployment is correct for:

   <tabs>
   <tablist>
   <tab>Persistent volumes</tab>
   <tab>Workloads</tab>
   <tab>Services</tab>
   </tablist>
   <tabpanel>
   
   

   Use one of the ways:

   - `kubectl`: run the command.

     ```console
     kubectl get pv
     ```

   - Grafana: open the **Kubernetes → Compute Resources → Persistent Volumes** dashboard.

   You will see information that 1GB persistent volumes, that have been created with Persistent Volume Claim for deployments `tea` and `coffee`, are present.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Use one of the ways:

   - `kubectl`: run the command.

     ```console
     kubectl get deployment
     ```

   - Grafana: open the **Kubernetes → Compute Resources → Namespace (Workloads)** dashboard.

   You will see that there is a deployment `coffee` of three pods, and a deployment `tea` of two pods.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Use one of the ways:

   In `kubectl`, run the command:

     ```console
     kubectl get svc
     ```

   You will see that there are two services `coffee-svc` and `tea-svc` of type `ClusterIP`.

   
   
   </tabpanel>
   </tabs>

## 6. Configure routing for demo applications

The [Kgateway](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-kgateway) add-on was installed in the cluster to route incoming user requests to the applications deployed in the cluster using the [Gateway API](https://gateway-api.sigs.k8s.io/).

<warn>



A [standard load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types) and a [floating IP address](/en/networks/vnet/concepts/ips-and-inet#floating-ip) will be created for the Gateway object.

Their usage is [charged](/en/networks/vnet/tariffication).

</warn>

For Kgateway to route requests to the corresponding Service resources, through which the `tea` and `coffee` demo applications were published, do the following:

1. Place the following files in the `~/k8s-deployments` directory:

   <details>
   <summary>deploy-gateway.yaml</summary>


   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: cafe-gateway
   spec:
     gatewayClassName: kgateway
     listeners:
       - name: http
         protocol: HTTP
         port: 80
   ```

   
   </details>

   <details>
   <summary>deploy-httproute.yaml</summary>


   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: cafe-route
   spec:
     parentRefs:
       - name: cafe-gateway
     hostnames:
       - cafe.example.com
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /tea
         backendRefs:
           - name: tea-svc
             port: 80
       - matches:
           - path:
               type: PathPrefix
               value: /coffee
         backendRefs:
           - name: coffee-svc
             port: 80
   ```

   
   </details>

1. Deploy the [Gateway](https://gateway-api.sigs.k8s.io/reference/api-types/gateway/) and [HTTPRoute](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/) resources:

   ```console
   kubectl apply -f deploy-gateway.yaml -f deploy-httproute.yaml
   ```

   Kgateway will create a service of the `LoadBalancer` type. VK Cloud will automatically create a standard load balancer and assign a public floating IP address to it to receive traffic.

1. Check if the deployment is correct by running the following `kubectl` commands:

   ```console
   kubectl get gateway cafe-gateway
   kubectl get httproute cafe-route
   ```

   You will see information that there are working Gateway and HTTPRoute resources.

1. Wait a few minutes until the load balancer gets an external IP address, then run the following command to get it:

   ```console
   kubectl get svc cafe-gateway
   ```

   Write down the `EXTERNAL-IP` value for the load balancer.

## 7. Check that all the created resources in the cluster are working

To verify that the example is working, run `curl` requests to the IP address `192.0.2.2` of the load balancer. Kgateway associated with the load balancer will then deliver these requests to the appropriate applications.

Requests for:

<tabs>
<tablist>
<tab>The tea application</tab>
<tab>The coffee application</tab>
</tablist>
<tabpanel>



```console
curl --resolve cafe.example.com:80:192.0.2.2 http://cafe.example.com/tea
```

Output should give you the similar information:

```text
Server address: 10.100.109.3:8080
Server name: tea-8697dc7b86-s5vgn
Date: 24/Aug/2022:09:27:34 +0000
URI: /tea
Request ID: ed83bd555afd25c103bfa05ee12cbfff
Remote address (Kgateway): <KGATEWAY_IP_ADDRESS>
X-Forwarded-For (Request source): <REQUEST_SOURCE_IP_ADDRESS>

K8S Persistent Volume status: present
```

</tabpanel>
<tabpanel>



```console
curl --resolve cafe.example.com:80:192.0.2.2 http://cafe.example.com/coffee
```

Output should give you the similar information:

```text
Server address: 10.100.109.0:8080
Server name: coffee-5f48899848-4q97z
Date: 24/Aug/2022:09:35:57 +0000
URI: /coffee
Request ID: 35e93a2538be8843c1c1fcd65b5aac4c
Remote address (Kgateway): <KGATEWAY_IP_ADDRESS>
X-Forwarded-For (Request source): <REQUEST_SOURCE_IP_ADDRESS>

K8S Persistent Volume status: present
```

</tabpanel>
</tabs>

This result demonstrates that:

1. You can run applications using Docker images from the Docker cluster registry.
1. You can mount storage to pods using Persistent Volume Claim.
1. Kgateway installed in the cluster is configured correctly because it routes requests to the appropriate applications.

## Delete unused resources {params[anchor=mk8s-quick-start-delete-resources]}

A running cluster consumes computing resources. If you no longer need it:

- [stop](/en/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-start-stop) it to use it later;
- [delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.
- [Delete](/en/networks/balancing/instructions/manage-lb#balancing-manage-lb-delete) the load balancers.

## What's next? {params[anchor=mk8s-quick-start-what-next]}

- [Get to know the usage scenarios](/en/kubernetes/mk8s/how-to-guides) of the cluster.
- [Get to know the how-to guide on working with Kgateway](/en/kubernetes/mk8s/how-to-guides/kgateway).
- [Get to know the concepts](/en/kubernetes/mk8s/concepts) of the container service.
- [Get to know the detailed instructions](/en/kubernetes/mk8s/connect) on how to connect to the cluster.
