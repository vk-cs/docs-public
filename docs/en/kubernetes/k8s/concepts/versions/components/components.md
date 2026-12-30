The supported versions of components and [add-ons](/en/kubernetes/k8s/concepts/addons-and-settings/addons) depend on the version of the Kubernetes cluster.

When [updating a cluster](/en/kubernetes/k8s/instructions/update), some of its components are also updated. If you delete a component that is supposed to be updated with the cluster, it will be restored during the next cluster update.

Add-ons are not updated with the cluster updates. If a new add-on version is available, you can [update](/en/kubernetes/k8s/instructions/addons/manage-addons#updating_addon_version) it manually. 

## Components

The table shows the supported component versions for different Kubernetes cluster versions.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-middle">Component</th>
<th class="tableblock halign-left valign-middle">1.36.x</th>
<th class="tableblock halign-left valign-middle">1.35.x</th>
<th class="tableblock halign-left valign-middle">1.34.x, 1.33.x</th>
<th class="tableblock halign-left valign-middle">1.32.x</th>
<th class="tableblock halign-left valign-middle">1.31.x</th>
<th class="tableblock halign-left valign-middle">1.30.x, 1.29.x</th>
<th class="tableblock halign-left valign-middle">1.28.x</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[CoreDNS](https://github.com/coredns/coredns)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.14.6-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.14.6-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.11.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.11.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.11.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.11.1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Calico](https://github.com/projectcalico/calico)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.29.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.29.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.30.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.29.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.28.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.28.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.28.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Gatekeeper](https://github.com/open-policy-agent/gatekeeper)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.2-mcs.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.2-mcs.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Helm](https://github.com/helm/helm)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.21.3-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.21.3-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.18.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes Dashboard](https://github.com/kubernetes/dashboard)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Metrics Server](https://github.com/kubernetes-sigs/metrics-server)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.9.0-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.9.0-mcs.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Shell-operator](https://github.com/flant/shell-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Previous versions</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-middle">Component</th>
<th class="tableblock halign-left valign-middle">1.27.x</th>
<th class="tableblock halign-left valign-middle">1.26.x</th>
<th class="tableblock halign-left valign-middle">1.25.x, 1.24.x</th>
<th class="tableblock halign-left valign-middle">1.22.x–1.21.4</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[CoreDNS](https://github.com/coredns/coredns)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.2.4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Calico](https://github.com/projectcalico/calico)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.26.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.26.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.25.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.20.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Gatekeeper](https://github.com/open-policy-agent/gatekeeper)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.14.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.12.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.11.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.7.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Helm](https://github.com/helm/helm)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.11.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.11.3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes Dashboard](https://github.com/kubernetes/dashboard)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.7.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.3.1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Metrics Server](https://github.com/kubernetes-sigs/metrics-server)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.6.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.6.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.6.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.5.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Shell-operator](https://github.com/flant/shell-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
</tr>
</tbody>
</table>
</details>

## Add-ons

You can separately [install](/en/kubernetes/k8s/instructions/addons/manage-addons#installing_addon) the add-ons you need in your cluster. The table shows the supported add-on versions for different Kubernetes cluster versions.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-middle">Add-on</th>
<th class="tableblock halign-left valign-middle">1.36.x</th>
<th class="tableblock halign-left valign-middle">1.35.x</th>
<th class="tableblock halign-left valign-middle">1.34.x, 1.33.x</th>
<th class="tableblock halign-left valign-middle">1.32.x</th>
<th class="tableblock halign-left valign-middle">1.31.x</th>
<th class="tableblock halign-left valign-middle">1.30.x, 1.29.x</th>
<th class="tableblock halign-left valign-middle">1.28.x</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Capsule](https://github.com/projectcapsule/capsule)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.7.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.4.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.4.6</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[cert-manager](https://github.com/cert-manager/cert-manager)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Docker Registry](https://github.com/twuni/docker-registry.helm)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit](https://github.com/fluent/fluent-bit)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit for Cloud Logging<br>(logaas-integration)](/en/kubernetes/k8s/instructions/addons/advanced-installation/install-advanced-logaas-integration-magnum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[GPU Operator](https://github.com/NVIDIA/gpu-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio](https://github.com/istio/istio)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.22.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.19.3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio Gateway](https://github.com/istio/gateway-api)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.22.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.19.3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Jaeger](https://github.com/jaegertracing/jaeger)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kiali](https://github.com/kiali/kiali)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.82.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.75.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kube Prometheus Stack](https://github.com/prometheus-operator/kube-prometheus)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.4-vk.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">4.8.0</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Previous versions</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-middle">Add-on</th>
<th class="tableblock halign-left valign-middle">1.27.x</th>
<th class="tableblock halign-left valign-middle">1.26.x, 1.25.x</th>
<th class="tableblock halign-left valign-middle">1.24.x, 1.23.x</th>
<th class="tableblock halign-left valign-middle">1.23.x–1.21.4</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Capsule](https://github.com/projectcapsule/capsule)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.4.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.4.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[cert-manager](https://github.com/cert-manager/cert-manager)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Docker Registry](https://github.com/twuni/docker-registry.helm)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit](https://github.com/fluent/fluent-bit)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit для Cloud Logging<br>(logaas-integration)](/en/kubernetes/k8s/instructions/addons/advanced-installation/install-advanced-logaas-integration-magnum)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[GPU Operator](https://github.com/NVIDIA/gpu-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio](https://github.com/istio/istio)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.19.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio Gateway](https://github.com/istio/gateway-api)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.19.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Jaeger](https://github.com/jaegertracing/jaeger)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kiali](https://github.com/kiali/kiali)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.75.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.59.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.59.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kube Prometheus Stack](https://github.com/prometheus-operator/kube-prometheus)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>
</details>

Some versions of the Kube Prometheus Stack add-on have the `vk` suffix at the end. This indicates that these versions include built-in Kubernetes cluster resource consumption forecasting based on [cluster monitoring](/en/kubernetes/k8s/monitoring) capabilities. This is a modification by VK Tech that is not available in the basic version of the add-on.

To take advantage of these capabilities, update the add-on from the basic version to the VK Tech version.
