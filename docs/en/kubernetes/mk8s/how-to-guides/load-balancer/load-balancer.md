For all Kubernetes services of the `spec.type: LoadBalancer` type, the VK Cloud platform can automatically create an appropriate TCP load balancer with the specified behavior. The load balancer can:

- Have a public IP address that is accessible from the Internet, or have a private IP address that is not accessible from the Internet. The IP address can be assigned to the balancer manually or automatically.

- Use different algorithms for balancing connections between application instances:

  - Selecting random replica (default).

    The balancer behaves this way because `kube-proxy` in Kubernetes clusters in Managed Containers [works](/en/kubernetes/mk8s/concepts/addons-and-settings/settings#mk8s-settings-kube-proxy-mode) in `iptables` mode.
    See [official Kubernetes documentation](https://kubernetes.io/docs/concepts/services-networking/service/#proxy-mode-iptables) for details.

  - Bounding a replica to a specific IP address.

    In this case, the balancer will assign a specific application replica to the IP address from which the first request came. As long as that replica remains available, all requests from that address will be forwarded to it.

- Allow access only from specific IP addresses.

- Work in several [availability zones](/en/start/concepts/architecture#architecture-az) at once using a [regional load balancer](/en/kubernetes/mk8s/concepts/network#mk8s-network-regional-loadbalancer).

## Before you begin {params[anchor=mk8s-load-balancer-prepare]}


1. [Create](/en/kubernetes/mk8s/instructions/create-cluster) a Kubernetes cluster of the latest version, if not done so already.

   Select the cluster parameters at your own discretion.

1. Make sure you can connect to the cluster with `kubectl`.

## 1. Create application {params[anchor=mk8s-load-balancer-create-app]}

Requests to this application will be served by the load balancer. To demonstrate the behavior of the load balancer, the application will be deployed as a StatefulSet of two replicas. In this case, all the sub-applications will be numbered, and it will be easy to determine which replica the load balancer will send the request to.

To create such an application:

1. Create a manifest file:

   <details>
   <summary>coffee.yaml</summary>


   ```yaml
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: coffee
   spec:
     serviceName: coffee
     replicas: 2
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         containers:
         - name: coffee
           image: nginxdemos/nginx-hello:plain-text
           ports:
           - containerPort: 8080
   ```

   
   </details>

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f coffee.yaml
   ```

## 2. Create load balancers {params[anchor=mk8s-load-balancer-create-balancer]}

Create several load balancers with different behaviors that serve the deployed `coffee` application.

The tabs below describe different scenarios for creating load balancers:

- Scenario 1 — manual assignment of a static public address with random replica selection.
- Scenario 2 — automatic assignment of a dynamic public address with replica pinning.
- Scenario 3 — automatic assignment of a dynamic public address, random replica selection, access limiting.
- Scenario 4 — automatic assignment of a dynamic private address with random replica selection.
- Scenario 5 — using [regional load balancers](/en/kubernetes/mk8s/concepts/network#mk8s-network-regional-loadbalancer) (that is, load balancers in several availability zones).

<tabs>
<tablist>
<tab>Scenario 1</tab>
<tab>Scenario 2</tab>
<tab>Scenario 3</tab>
<tab>Scenario 4</tab>
<tab>Scenario 5</tab>
</tablist>
<tabpanel>



1. Select the public IP address you want to assign to the balancer or create a new one. You can do this in [VK Cloud management console](/en/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add).

   There should be no internal IP address attached to the IP address.

1. Create the `lb-static-public-ip.yaml` manifest file.

   In the `spec.loadBalancerIP` parameter, specify the selected IP address.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-public-static-ip
   spec:
     type: LoadBalancer
     loadBalancerIP: <SELECTED_IP_ADDRESS>
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f lb-static-public-ip.yaml
   ```

1. Periodically check the status of the service with the command:

   ```console
   kubectl get svc coffee-svc-public-static-ip
   ```

   Wait for the service to be assigned a static public IP address that was set manually earlier: in the `EXTERNAL-IP` table column, an IP address will appear instead of `<pending>`.

</tabpanel>
<tabpanel>



1. Create the `lb-session-affinity.yaml` manifest file.

   In the `spec.sessionAffinity` parameter, specify the value `ClientIP`. It is responsible for assigning a user session to a specific replica.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-session-affinity
   spec:
     type: LoadBalancer
     sessionAffinity: ClientIP
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f lb-session-affinity.yaml
   ```

1. Periodically check the status of the service with the command:

   ```console
   kubectl get svc coffee-svc-session-affinity
   ```

   Wait for the service to be assigned a dynamic public IP address: in the `EXTERNAL-IP` table column, an IP address will appear instead of `<pending>`.

</tabpanel>
<tabpanel>



1. Find a public IP address of the host that should be allowed access to the application.

   For example, run the command:

   ```console
   curl icanhazip.com
   ```

1. Create the `lb-restrict-access-by-ip.yaml` manifest file.

   In the `spec.loadBalancerSourceRanges` parameter, specify the list of IP addresses from which access is allowed in `IP address/prefix` format. Access from other IP addresses will be denied.

   Specify the IP address obtained in the previous step:

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-restrict-access-by-ip
   spec:
     type: LoadBalancer
     loadBalancerSourceRanges:
       - <PUBLIC_IP_ADDRESS>/32
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f lb-restrict-access-by-ip.yaml
   ```

1. Periodically check the status of the service with the command:

   ```console
   kubectl get svc coffee-svc-restrict-access-by-ip
   ```

   Wait for the service to be assigned a dynamic public IP address: in the `EXTERNAL-IP` table column, an IP address will appear instead of `<pending>`.

</tabpanel>
<tabpanel>



1. Create the `lb-private-ip.yaml` manifest file.

   In the service metadata, specify the `service.beta.kubernetes.io/openstack-internal-load-balancer: "true"` annotation. This annotation is responsible for creating a load balancer with a private IP address.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-private-ip
     annotations:
       service.beta.kubernetes.io/openstack-internal-load-balancer: "true"
   spec:
     type: LoadBalancer
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f lb-private-ip.yaml
   ```

1. Periodically check the status of the service with the command:

   ```console
   kubectl get svc coffee-svc-private-ip
   ```

   Wait for the service to be assigned a private IP address: in the `EXTERNAL-IP` table column, an IP address will appear instead of `<pending>`.

</tabpanel>
<tabpanel>



<warn>


A regional load balancer works only in [Sprut SDN](/en/networks/vnet/concepts/sdn#vnet-sdn-sprut).

</warn>

1. Create the `lb-regional.yaml` manifest file.

   In the service metadata, specify the `loadbalancer.openstack.org/availability-zones` annotation with a comma-separated list of the [availability zones](/en/start/concepts/architecture#architecture-az) you need (at least 2, at most 3).

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-regional
     annotations:
       loadbalancer.openstack.org/availability-zones: <AVAILABILITY_ZONE_1>,<AVAILABILITY_ZONE_2>
   spec:
     type: LoadBalancer
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Create the Kubernetes resource based on the manifest:

   ```console
   kubectl apply -f lb-regional.yaml
   ```

   As a result, [regional load balancers](/en/kubernetes/mk8s/concepts/network#mk8s-network-regional-loadbalancer) will be created, one in each specified availability zone. They keep the application available even if one of the zones becomes unavailable.

1. Periodically check the status of the service with the command:

   ```console
   kubectl get svc coffee-svc-regional
   ```

   Wait for the service to be automatically assigned an [anycast IP address](/en/networks/vnet/concepts/ips-and-inet#anycast-ip): in the `EXTERNAL-IP` table column, an IP address will appear instead of `<pending>`.

</tabpanel>
</tabs>

Read more about services and load balancers in [official Kubernetes documentation](https://kubernetes.io/docs/concepts/services-networking/).

## 3. Check the operation of the load balancers {params[anchor=mk8s-load-balancer-check]}

The tabs below describe different scenarios for testing load balancers:

- Scenario 1 — load balancer with manual assignment of static public address, random replica.
- Scenario 2 — load balancer with automatic assignment of dynamic public address, bounded replica.
- Scenario 3 — load balancer with automatic assignment of dynamic public address, random replica, access limiting.
- Scenario 4 — load balancer with automatic assignment of dynamic public address, random replica.
- Scenario 5 — [regional load balancers](/en/kubernetes/mk8s/concepts/network#mk8s-network-regional-loadbalancer) (that is, load balancers in several availability zones).

<tabs>
<tablist>
<tab>Scenario 1</tab>
<tab>Scenario 2</tab>
<tab>Scenario 3</tab>
<tab>Scenario 4</tab>
<tab>Scenario 5</tab>
</tablist>
<tabpanel>



1. Get the IP address assigned to the load balancer:

   ```console
   kubectl get svc coffee-svc-public-static-ip
   ```

   The required address is contained in the `EXTERNAL-IP` column of the table.

1. Request the application several times via the load balancer:

   ```console
   curl http://<load balancer IP address>
   ```

   Different pods may respond: both `coffee-0` and `coffee-1`. This behavior means that the load balancer is sending requests to random replicas of the application.

</tabpanel>
<tabpanel>



1. Get the IP address assigned to the load balancer:

   ```console
   kubectl get svc coffee-svc-session-affinity
   ```

   The required address is contained in the `EXTERNAL-IP` column of the table.

1. Request the application several times via the load balancer:

   ```console
   curl http://<load balancer IP address>
   ```

   All requests will be answered by a single selected pod: `coffee-0` or `coffee-1`. This behavior means that the balancer sends requests from a specific IP address to the same application replica.

</tabpanel>
<tabpanel>



1. Get the IP address assigned to the load balancer:

   ```console
   kubectl get svc coffee-svc-restrict-access-by-ip
   ```

   The required address is contained in the `EXTERNAL-IP` column of the table.

1. Request the application several times via the load balancer (from the allowed IP address):

   ```console
   curl http://<load balancer IP address>
   ```

   Different pods may respond: both `coffee-0` and `coffee-1`. This behavior means that the load balancer is sending requests to random replicas of the application.

1. Try to make the same request from a host with a different IP address. The request will fail.

</tabpanel>
<tabpanel>



1. Get the IP address assigned to the load balancer:

   ```console
   kubectl get svc coffee-svc-private-ip
   ```

   The required address is contained in the `EXTERNAL-IP` column of the table.

1. [Create Linux virtual machine](/en/computing/iaas/instructions/vm/vm-create) in the same subnet where the balancer IP address resides.

1. [Connect to this virtual machine](/en/computing/iaas/instructions/vm/vm-connect/vm-connect-nix) via SSH.

1. Request the application several times via the load balancer:

   ```console
   curl http://<load balancer IP address>
   ```

   Different pods may respond: both `coffee-0` and `coffee-1`. This behavior means that the load balancer is sending requests to random replicas of the application.

</tabpanel>
<tabpanel>



1. Get the IP address assigned to the load balancer:

   ```console
   kubectl get svc coffee-svc-regional
   ```

   The required address is contained in the `EXTERNAL-IP` column of the table.

1. Request the application several times via the load balancer:

   ```console
   curl http://<LOAD_BALANCER_IP_ADDRESS>
   ```

   Different pods may respond: both `coffee-0` and `coffee-1`. This behavior means that the load balancer is sending requests to random replicas of the application.

   The application is available at the same anycast IP address that is assigned to the regional load balancer. If one of the selected zones becomes unavailable, traffic is automatically redirected to the other zones, and the application keeps responding. For details, see [Regional load balancers](/en/kubernetes/mk8s/concepts/network#mk8s-network-regional-loadbalancer).

</tabpanel>
</tabs>

## Delete unused resources {params[anchor=mk8s-load-balancer-delete]}


A running cluster consumes computing resources and is charged accordingly. If you no longer need the Kubernetes resources you created to test load balancers, delete them:

1. Delete the created services and StatefulSet:

   <warn>

   

   Along with the services, their respective balancers will be deleted. This process might take a long time.

   

   </warn>

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete svc coffee-svc-public-static-ip
   kubectl delete svc coffee-svc-session-affinity
   kubectl delete svc coffee-svc-restrict-access-by-ip
   kubectl delete svc coffee-svc-private-ip
   kubectl delete svc coffee-svc-regional
   kubectl delete statefulset coffee

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete svc coffee-svc-public-static-ip; `
   kubectl delete svc coffee-svc-session-affinity; `
   kubectl delete svc coffee-svc-restrict-access-by-ip; `
   kubectl delete svc coffee-svc-private-ip; `
   kubectl delete svc coffee-svc-regional; `
   kubectl delete statefulset coffee
   ```

   
   
   </tabpanel>
   </tabs>

1. Delete the static public IP address that was assigned to the `coffee-svc-public-static-ip` service.

1. [Delete](/en/networks/vnet/instructions/ip/anycast-ip#delete) the anycast IP address that was assigned to the `coffee-svc-regional` service.


1. [Stop](/en/kubernetes/mk8s/instructions/manage-cluster#stop) the cluster you created to use it later or [delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.
