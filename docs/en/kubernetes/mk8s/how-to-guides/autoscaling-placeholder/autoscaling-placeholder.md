
When the cluster runs out of resources, the [autoscaler](/en/kubernetes/mk8s/concepts/cluster-autoscaler) creates a new node and adds it to the cluster. This takes 4–7 minutes, during which time your application may be overloaded with traffic.

To reduce scaling time, set up overprovisioning. This will reserve resources on nodes to be available for high-priority tasks.

<details>
<summary>Overprovisioning mechanism</summary>


1. A [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) is created with a low priority.
1. Standby pods are automatically started, using the resources on the nodes.
1. When high-priority pods appear, they evict low-priority pods from the nodes.
1. The autoscaler requests additional nodes to handle the evicted low-priority pods.
</details>


This article will show how to set up overprovisioning resources for cluster scaling to the cluster configuration. In this example, the setting will be described in a separate file and applied using `kubectl`.

<info>



If you use Helm, Kustomize or other configuration managers, the sequence of actions and commands for applying the settings will be different.

</info>

## Before you start  {params[anchor=prepare]}


1. [Create](/en/kubernetes/mk8s/instructions/create-cluster) a Kubernetes cluster of the latest version, if not done so already.
1. [Install and configure](/en/kubernetes/mk8s/connect/kubectl) `kubectl`, if you have not done it already.
1. [Connect](/en/kubernetes/mk8s/connect/kubectl#check_connection) to the cluster using `kubectl`.
1. Prepare the CPU and RAM data of the scaling node:

    1. In the terminal with a session connected to the cluster, run the command:

       ```console
       kubectl get nodes -o wide
       ```

       The response will return a list of cluster nodes. Save the name of the worker node.

    1. Get a detailed description of the worker node. Run the command:

       ```console
       kubectl describe node <WORKER_NODE_NAME>
       ```

       The response will return a detailed description of the node. In the `Allocatable` parameter, find the values of `cpu` and `memory`. Save these values. This example uses `cpu: 940m` and `memory: 1454740Ki`.

## 1. Configure adding empty pod to cluster {params[anchor=set]}

1. Create a `placeholder.yaml` file on your computer.
1. Add the following content to it and save:

   ```yaml

   apiVersion: scheduling.k8s.io/v1
   kind: PriorityClass
   metadata:
     name: overprovisioning
   value: -10
   globalDefault: false
   description: "Priority class used by overprovisioning."

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: overprovisioning
     namespace: default
   spec:
     replicas: 1
     selector:
       matchLabels:
         run: overprovisioning
     template:
       metadata:
         labels:
           run: overprovisioning
       spec:
         priorityClassName: overprovisioning
         terminationGracePeriodSeconds: 0
         containers:
           - name: reserve-resources
             image: registry.k8s.io/pause:3.9
             resources:
               requests:
                 cpu: 940m
                 memory: 1454740Ki
               limits:
                 cpu: 940m
                 memory: 1454740Ki
   ```

   Here:

    - `PriorityClass` defines the priority of pods. `value: -10` assigns a low priority to the added pod. When higher priority pods become available, they will be placed on the nodes, displacing lower priority pods.
    - `Deployment` provides deployment of pods that create reserve resources.
    - `cpu`: in this parameter for the `requests` and `limits` blocks, specify the same CPU values for the worker node template that you got earlier. In this example, `940m`.
    - `memory`: in this parameter for the `requests` and `limits` blocks, specify the same RAM values for the worker node template that you got earlier. In this example, `1454740Ki`.

1. Open a terminal and navigate to the directory where you saved the `placeholder.yaml` file.
1. Run the command:

   ```console
   kubectl apply -f placeholder.yaml
   ```

   If the command is successful, the response will confirm the creation of `PriorityClass` and `Deployment`.

## 2. Check settings are applied {params[anchor=check]}

1. [Go to](https://msk.cloud.vk.com/app/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the cluster you need is located.
1. Go to the **Kubernetes Clusters → Kubernetes Clusters** section.
1. Click the name of the cluster you need.
1. Go to the **Cluster resources** tab.
1. Expand the **Pods** list and make sure that the `overprovisioning` pod with the `Running` status is added to the list.

## Delete unused resources {params[anchor=delete]}


A running cluster consumes computing resources and is charged accordingly. If you created it for testing purposes and no longer need it:

- [Stop](/en/kubernetes/mk8s/instructions/manage-cluster#stop) it to use it later.
- [Delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.