Kubernetes clusters in the Managed Containers service already have certain settings applied as listed below.

## {heading(kube-proxy operation mode)[id=mk8s-settings-kube-proxy-mode]}

The Managed Containers network proxy runs on each node, providing access to IP addresses of services and other Managed Containers resources.

This proxy can work in [several modes](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/#options), they are listed in the `--proxy-mode` setting description. In Kubernetes clusters in Managed Containers, the proxy works in the `iptables` mode. This mode of operation affects:

- [the behavior of load balancers](/en/kubernetes/mk8s/how-to-guides/load-balancer);
- [on the behavior and settings of the local caching DNS server](/en/kubernetes/mk8s/how-to-guides/dns/local-dns-cache).

## {heading(Limits settings for pods)[id=mk8s-settings-requests-and-limits]}

When working with pods [it is recommended to specify](/en/kubernetes/mk8s/reference/resource-limiting) in their configuration files `requests` and `limits` parameters for containers included in this pod.

If these parameters are not specified, clusters automatically apply the values for the corresponding containers:

- `requests`: 100m CPU and 64Mb allocated memory.
- `limits`: 500m CPU and 512Mb allocated memory.

This prevents a container running incorrectly from exhausting all of the resources of a single worker node or even the entire cluster.

## {heading(Pre-configured Gatekeeper templates and constraints)[id=mk8s-settings-templates-and-limitations]}

In the Managed Containers service, Kubernetes clusters have {linkto(../../security-policies#mk8s-security-policies-default)[text=default security policies]} that provide basic protection against several common vulnerabilities. You can {linkto(../../security-policies#mk8s-security-policies-management-console)[text=change or disable the default policies]} via the management console.

For more information about policies and recommendations for working with them, see {linkto(../../security-policies#mk8s-security-policies)[text=Security policies]}.
