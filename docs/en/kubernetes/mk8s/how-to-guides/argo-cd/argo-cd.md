# Using Argo CD {params[number=1;position=prefix;anchor=mk8s-argo-cd]}

Use the [Argo CD](../../concepts/addons-and-settings/addons#mk8s-addons-argo-cd) add-on to deploy applications to a cluster from a Git repository with the GitOps approach, based on which Argo CD monitors the repository and automatically brings the cluster to the state described in the manifests.

This guide shows how to deploy GitLab CE from the VK Cloud [Marketplace](/en/applications-and-services/marketplace/concepts/about), connect a repository to Argo CD, and create a demo application. You will also verify that Argo CD applies changes from Git to the cluster automatically. Optionally, you can open the application at a public address with Kgateway.

## Before you start {params[number=1.1;position=prefix;anchor=mk8s-argo-cd-prepare]}

1. [Install and configure](/en/kubernetes/mk8s/connect/kubectl#before_you_start) `kubectl`, if not done so already.
1. Make sure that the project has enough [quotas](/en/tools-for-using-services/account/concepts/quotasandlimits) for one cluster node and a VM with GitLab CE.
1. [Create](../../../../networks/vnet/instructions/net#vnet-net-add) a network with the **Internet access** option enabled. The cluster and GitLab CE will be located in this network. The `argocd-net` network is used as an example.
1. [Edit](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit) the subnet created for this network and specify the required settings. In this example:

   - subnet name: `argocd-subnet`
   - **Private DNS**: disabled

## 1. Create a cluster and install the Argo CD add-on {params[number=1.2;position=prefix;anchor=mk8s-argo-cd-cluster]}

1. [Create](/en/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2) a cluster with the following settings:

   - **Configuration**: the latest Kubernetes version from the list.
   - **Network**: the `argocd-net` network and the `argocd-subnet` subnet created earlier.
   - Worker node group:

     - **Node type**: the `STD3-4-8` template.
     - **Disk size**: 50 GB.
     - **Number of nodes**: 1.
     - Leave the other settings at their defaults.

1. Wait until the cluster is created.
1. [Install the Argo CD add-on](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-argo-cd) with the default settings:

   - namespace: `argocd`
   - web interface service name: `argocd-server`

1. [Connect](../../connect/kubectl#connect) to the cluster via `kubectl`.

## 2. Deploy GitLab CE {params[number=1.3;position=prefix;anchor=mk8s-argo-cd-gitlab]}

1. [Deploy the GitLab CE service](../../../../applications-and-services/marketplace/initial-configuration/gitlab-start#gitlab-start) from the Marketplace with the following server and access settings:

   1. At the **Server parameters** step, specify:

      - **Type of virtual machine**: a template with 4 vCPUs and 16 GB of RAM.
      - **Network**: the network where the cluster is located (`argocd-net` in this example).
      - **System disk**: keep the default values for **Disk size** and **Disk Type**.
      - **Data disk**:

        - **Disk Type**: any of the available types.
        - **Disk size**: 50 GB.

   1. At the **Access** step, keep the **Domain, certificate, and public address** option enabled.

      This way, GitLab CE gets a domain name and a trusted certificate. Argo CD can then connect to the repository without extra certificate setup.

1. Wait until the service status in **Marketplace** → **My services** changes to **Active**. Then you will receive an email with a one-time link to the access data.

   <info>

   
   GitLab CE takes longer to start than the VM. For the first few minutes after the service is activated, the web interface may respond with the `502` error.
   

   </info>

1. Follow the link from the email. The page that opens shows the access data:

   - `productURL`: GitLab CE web interface address.
   - `gitlabUser` and `gitlabPassword`: GitLab CE administrator username and password.

   Save this data: you will need it to sign in to GitLab CE and to connect the repository to Argo CD. If the access data is lost, [generate](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-update-access) new credentials.

1. Open `productURL` in a browser and sign in to GitLab CE with `gitlabUser` and `gitlabPassword`.

## 3. Create a repository with manifests {params[number=1.4;position=prefix;anchor=mk8s-argo-cd-repo]}

1. In GitLab CE, create a private project named `infra`.
1. In the `main` branch, add the demo application to the project with the following structure:

   ```text
   infra/
   └── apps/
       └── demo/
           ├── kustomization.yaml
           ├── configmap.yaml
           ├── deployment.yaml
           └── service.yaml
   ```

1. Create the `apps/demo/kustomization.yaml` file. It lists the manifests that Argo CD uses to build the application:

   ```yaml
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization

   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
   ```

1. Create the `apps/demo/configmap.yaml` file with the page that the application serves:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: demo-content
   data:
     index.html: |
       <!doctype html>
       <title>demo</title>
       <h1>demo v1</h1>
       <p>Deployed by Argo CD from GitLab CE.</p>
   ```

1. Create the `apps/demo/deployment.yaml` file. It describes how the application runs: two pods with the NGINX web server, with the page from the `ConfigMap` mounted into them:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: demo
     labels:
       app: demo
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: demo
     template:
       metadata:
         labels:
           app: demo
       spec:
         containers:
           - name: demo
             image: nginxinc/nginx-unprivileged:1.27-alpine
             ports:
               - containerPort: 8080
             resources:
               requests:
                 cpu: 10m
                 memory: 16Mi
               limits:
                 cpu: 100m
                 memory: 64Mi
             volumeMounts:
               - name: content
                 mountPath: /usr/share/nginx/html
         volumes:
           - name: content
             configMap:
               name: demo-content
   ```

1. Create the `apps/demo/service.yaml` file. It defines the application address inside the cluster. The service accepts traffic on port `80` and forwards it to port `8080` of the pods with the `app: demo` label:

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: demo
   spec:
     selector:
       app: demo
     ports:
       - name: http
         port: 80
         targetPort: 8080
   ```

1. Commit the manifest files to the `main` branch.

As a result, the repository describes the demo application: a `Deployment` with two replicas, a service to access it, and a `ConfigMap` with the page that the application serves.

## 4. Create a deploy token {params[number=1.5;position=prefix;anchor=mk8s-argo-cd-token]}

For Argo CD to read the private repository, create a read-only token for it:

1. In the `infra` project in GitLab CE, go to **Settings → Repository → Deploy tokens** and click **Add token**.
1. Specify the token settings:

   - **Name**: `argocd`.
   - **Username**: `argocd`.
   - **Expiration date**: leave empty.
   - **Scopes**: select only `read_repository`.

1. Click **Create deploy token** and copy the token.

   <warn>

   
   The token is shown only once. Save it to use later in this guide.
   

   </warn>

## 5. Open the Argo CD web interface {params[number=1.6;position=prefix;anchor=mk8s-argo-cd-ui]}

The commands below use the `argocd` namespace and the `argocd-server` service. If you changed these values when installing the add-on, adjust the commands.

The `argocd-server` service is of the `ClusterIP` type. It is available only inside the cluster, and the Argo CD add-on does not publish it to the Internet. To open the web interface, use `port-forward`. It forwards the service port to your computer, so the interface is available at `localhost`.

1. Open access to the Argo CD web interface:

   ```console
   kubectl -n argocd port-forward svc/argocd-server 8080:443
   ```

   <warn>

   
   Do not close this session, or access to the Argo CD web interface will be lost.
   

   </warn>

1. In a separate terminal session, get the administrator password:

   ```console
   kubectl -n argocd get secret argocd-initial-admin-secret \
     -o jsonpath='{.data.password}' | base64 -d; echo
   ```

1. Open `https://localhost:8080` in a browser and sign in to Argo CD with the `admin` username and the password you got.

   The browser warns you about the self-signed Argo CD certificate.

1. Confirm that you want to proceed to the page.

1. Change the administrator password. To do this, in the Argo CD web interface, go to **User Info** and click **Update Password**.

## 6. Connect the repository to Argo CD {params[number=1.7;position=prefix;anchor=mk8s-argo-cd-connect-repo]}

1. Connect the repository using one of the following methods:

   <tabs>
   <tablist>
   <tab>Argo CD web interface</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   

   1. In the Argo CD web interface, go to **Settings → Repositories** and click **Connect Repo**.
   1. In the **Choose your connection method** field, select `VIA HTTPS`.
   1. Specify the connection settings:

      - **Type**: `git`.
      - **Project**: `default`.
      - **Repository URL**: `<GITLAB_URL>/<GITLAB_USERNAME>/infra.git`, where `<GITLAB_URL>` and `<GITLAB_USERNAME>` are the `productURL` and `gitlabUser` values saved earlier.
      - **Username**: `argocd`.
      - **Password**: the [deploy token created earlier](#mk8s-argo-cd-token).

   1. Click **Connect**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Create a secret with the repository connection settings:

      ```console
      kubectl -n argocd create secret generic repo-infra \
        --from-literal=type=git \
        --from-literal=url=<GITLAB_URL>/<GITLAB_USERNAME>/infra.git \
        --from-literal=username=argocd \
        --from-literal=password='<DEPLOY_TOKEN>'
      ```

      Here:

      - `<GITLAB_URL>` and `<GITLAB_USERNAME>` are the `productURL` and `gitlabUser` values saved earlier.
      - `<DEPLOY_TOKEN>` is the [deploy token created earlier](#mk8s-argo-cd-token).

   1. Add a label to the secret. Argo CD uses this label to determine that the secret contains repository data:

      ```console
      kubectl -n argocd label secret repo-infra \
        argocd.argoproj.io/secret-type=repository
      ```

   
   
   </tabpanel>
   </tabs>

1. In the Argo CD web interface, go to **Settings → Repositories** and make sure that the repository has the `Successful` status.

## 7. Create an application in Argo CD {params[number=1.8;position=prefix;anchor=mk8s-argo-cd-app]}

1. Create the `application.yaml` manifest file for the `Application` object that links the repository and the cluster:

   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: demo
     namespace: argocd
   spec:
     project: default
     destination:
       server: https://kubernetes.default.svc
       namespace: demo
     source:
       repoURL: <GITLAB_URL>/<GITLAB_USERNAME>/infra.git
       path: apps/demo
       targetRevision: HEAD
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```

   Here:

   - `<GITLAB_URL>` and `<GITLAB_USERNAME>` are the `productURL` and `gitlabUser` values saved earlier.
   - `automated` is the mode of automatic synchronization of the cluster with the repository, without a manual start.
   - `prune: true` deletes objects from the cluster if they were deleted from Git.
   - `selfHeal: true` returns the cluster to the state from Git if someone changes it manually.
   - `CreateNamespace=true` automatically creates the `demo` namespace.

1. Apply the created manifest in the cluster:

   ```console
   kubectl apply -f application.yaml
   ```

As a result, Argo CD starts monitoring the `apps/demo` directory of the repository and, within a few minutes, creates the objects described there in the cluster.

## 8. Check the application {params[number=1.9;position=prefix;anchor=mk8s-argo-cd-check]}

1. Check the application status:

   ```console
   kubectl -n argocd get application demo \
     -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status
   ```

   The output must contain the `Synced` and `Healthy` statuses. Example output:

   ```text
   SYNC     HEALTH
   Synced   Healthy
   ```

1. Make sure that the application objects are created in the `demo` namespace:

   ```console
   kubectl -n demo get all
   ```

   The output must contain two pods whose names start with `demo-` and the `demo` service.

1. In a separate terminal, open access to the application via `port-forward`:

   ```console
   kubectl -n demo port-forward deploy/demo 8081:8080
   ```

   <info>

   
   Later, you will check the `prune` function, and the `demo` service will be deleted from the cluster. To keep the connection when the service is deleted, `port-forward` targets the `Deployment`, not the service.
   

   </info>

1. Open `http://localhost:8081` in a browser. The `demo v1` page must appear.

## 9. Check automatic synchronization with Git {params[number=1.10;position=prefix;anchor=mk8s-argo-cd-gitops]}

1. In GitLab CE, edit the `apps/demo/configmap.yaml` file:

   1. Replace `demo v1` with `demo v2`.
   1. Commit the changes.

   No actions in the cluster are required: Argo CD detects the change within a few minutes.

1. Check that Argo CD detected the new revision:

   ```console
   kubectl -n argocd get application demo \
     -o jsonpath='{.status.sync.revision}{"\n"}'
   ```

   The command outputs the full ID of the new commit. It must start with the short commit ID shown in GitLab CE. If the output shows the previous revision, repeat the command later.

   <info>

   
   By default, Argo CD polls the repository every three minutes. To start synchronization right after a commit, configure a webhook from GitLab CE to Argo CD. For more information, see the [official Argo CD documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/).
   

   </info>

1. Keep the `port-forward` session started earlier open and request the application page:

   ```console
   curl -s http://localhost:8081/ | grep -o 'demo v[0-9]'
   ```

   When the volume is updated, the command outputs the `demo v2` line. The volume is mounted from the `ConfigMap`, and kubelet updates such a volume with a delay. For the first few minutes after the change, the output may still contain the `demo v1` line. In this case, wait and repeat the command later.

1. Check the cluster self-healing, the `selfHeal` function. Change the number of replicas manually:

   ```console
   kubectl -n demo scale deploy/demo --replicas=5
   ```

   Argo CD sets the number of replicas back to `2`, the value from Git. It reacts to the change in the cluster, so it does not wait for repository polling.

1. Check the deletion of objects, the `prune` function:

   1. Delete the `apps/demo/service.yaml` file from the repository and the `- service.yaml` line from `apps/demo/kustomization.yaml`, then commit the changes. Within a few minutes, Argo CD deletes the `demo` service from the cluster.
   1. Return the file and the line to the repository and commit the changes. Within a few minutes, Argo CD creates the `demo` service again.

## 10. (Optional) Open the application at a public address with Kgateway {params[number=1.11;position=prefix;anchor=mk8s-argo-cd-kgateway]}

To open the application at a permanent address, install the [Kgateway](../../concepts/addons-and-settings/addons#mk8s-addons-kgateway) add-on. The `Gateway` and `HTTPRoute` objects describe the routing. You add them to the repository with the demo application, and Argo CD applies them like the other manifests.

<warn>


For the `Gateway` object, a [standard load balancer](/en/networks/balancing/concepts/about#balancing-load-balancer-types) and a [Floating IP address](../../../../networks/vnet/concepts/ips-and-inet#floating-ip) are created. You get [charged](/en/networks/vnet/tariffication) for using them.

</warn>

1. [Install the Kgateway add-on](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-kgateway), if not done so already.
1. Create the `apps/demo/gateway.yaml` file in the repository. It describes the traffic entry point: the `Gateway` object accepts HTTP requests on port `80` and allows only the routes from the same namespace:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: demo-gw
   spec:
     gatewayClassName: kgateway
     listeners:
       - name: http
         protocol: HTTP
         port: 80
         allowedRoutes:
           namespaces:
             from: Same
   ```

   For a `Gateway`, Kgateway creates a separate `Deployment` and a service with the same name. Therefore, the `Gateway` name must not match the name of an existing service in this namespace. Otherwise, Kgateway changes the type of that service to `LoadBalancer` and makes the service its child object.

1. Create the `apps/demo/httproute.yaml` file in the repository. It defines the routing rule. The `HTTPRoute` object is bound to the `Gateway` object named `demo-gw` and passes all requests to port `80` of the `demo` service:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: demo
   spec:
     parentRefs:
       - name: demo-gw
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /
         backendRefs:
           - name: demo
             port: 80
   ```

   The `hostnames` field is not set, so the route accepts requests with any `Host` value.

1. Add the new files to the `resources` list in the `apps/demo/kustomization.yaml` file so that Argo CD includes them in the application build:

   ```yaml
   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
     - gateway.yaml
     - httproute.yaml
   ```

1. Commit the changes.
1. Get the external IP address of the load balancer:

   ```console
   kubectl -n demo get svc demo-gw \
     -o jsonpath='{.status.loadBalancer.ingress[0].ip}{"\n"}'
   ```

   Argo CD applies the `Gateway` and `HTTPRoute` objects within a few minutes, and then the load balancer needs time to get an address. If the output is empty, repeat the command later.

1. Send a test request to the IP address you got:

   ```console
   curl -s http://<IP_ADDRESS>/ | grep -o 'demo v[0-9]'
   ```

   Here, `<IP_ADDRESS>` is the external IP address you got in the previous step.

   A successful response means that the application is available at the public address. It also means that Argo CD delivered all objects from Git to the cluster, including `Gateway` and `HTTPRoute`.

## Delete unused resources {params[number=1.12;position=prefix;anchor=mk8s-argo-cd-delete]}

A running cluster is charged and uses computing resources. If you no longer need the resources created to check the Argo CD add-on, delete them:

1. Delete the Argo CD application:

   ```console
   kubectl -n argocd delete application demo
   ```

1. Delete the `demo` namespace and the resources associated with it. If you completed the optional Kgateway part, the created load balancer and Floating IP address are also deleted:

   ```console
   kubectl delete namespace demo
   ```

1. [Delete](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) the GitLab CE service, if you no longer need it.


1. [Stop](/en/kubernetes/mk8s/instructions/manage-cluster#stop) the cluster you created to use it later or [delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.
1. [Delete](../../../../networks/vnet/instructions/net#vnet-net-delete) the `argocd-net` network, if you no longer need it.
