# Frequently asked questions {params[number=1;position=prefix;anchor=k8s-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<details>
<summary>How to increase the disk size on cluster nodes in the management console?</summary>


It is not possible to change the disk size of an already created worker node.

To increase the available disk space:

1. [Create a new worker node group](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#add_group) with the desired disk size.
1. Move the workload to the new node group. For more details, see the [official Kubernetes documentation](https://kubernetes.io/docs/home/).
1. Verify that the services are working properly.
1. [Delete the old worker node group](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#udalit_gruppu_uzlov).
</details>

<details>
<summary>Can a Kubernetes service load balancer receive client IP addresses?</summary>


Yes, it can.

Use the [ingress-nginx](../instructions/addons/advanced-installation/install-advanced-ingress#k8s-install-advanced-ingress) add-on. When the add-on is installed, this setting is enabled by default.

If you use the Ingress NGINX component without installing the ingress-nginx add-on, apply the `use-proxy-protocol` annotation in the Ingress configuration (ConfigMap):

```console
annotations:
     nginx.ingress.kubernetes.io/use-proxy-protocol: "true"
```

The `use-proxy-protocol` annotation enables the proxy protocol. This allows receiving client IP addresses passed through proxy servers and load balancers.
</details>

<details>
<summary>Can the automatic substitution of pod constraints via Limit Range be disabled?</summary>


Limit Range is a policy that is applied when creating a pod. It cannot be disabled, but you can [set](../concepts/addons-and-settings/settings#k8s-settings-requests-and-limits) your own `requests` and `limits` values in the configuration files of the containers included in the pod.
</details>

<details>
<summary>Is it possible to add nodes with Windows OS to a managed cluster?</summary>


Adding nodes based on Windows OS is not supported.
</details>

<details>
<summary>Can the size of a Kubernetes cluster be reduced?</summary>


Yes, it can. To do this, reduce the number of nodes in a group via the cluster settings. For more details, see the [Cluster node scaling](/en/kubernetes/k8s/instructions/scale) section.
</details>