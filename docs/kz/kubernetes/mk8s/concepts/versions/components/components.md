# Kubernetes компоненттерінің нұсқалары {params[number=1;position=prefix;anchor=mk8s-components]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Managed Containers ішіндегі Kubernetes кластерінің нұсқасына қарай компоненттердің және [аддондардың](../../addons-and-settings/addons#mk8s-addons) қолдау көрсетілетін нұсқалары тәуелді болады.

Кластерді [жаңарту](../../update#mk8s-update) кезінде компоненттердің бір бөлігі де жаңартылады. Егер кластермен бірге жаңартылатын компонент жойылған болса, кластер жаңартылған кезде ол қайта қалпына келтіріледі.

Аддондар кластермен бірге жаңартылмайды. Егер аддон үшін жаңа нұсқа қолжетімді болса, оларды [өз бетіңізше жаңарта аласыз](../../../instructions/addons/manage-addons#mk8s-manage-addons-update).

## Компоненттер {params[number=1.1;position=prefix;anchor=mk8s-components-supported-versions]}

Кестеде Kubernetes кластерлерінің әртүрлі нұсқалары үшін компоненттердің қолдау көрсетілетін нұсқалары берілген.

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
<th class="tableblock halign-left valign-middle">Компонент</th>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.9</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Алдыңғы нұсқалар</summary>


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
<th class="tableblock halign-left valign-middle">Компонент</th>
<th class="tableblock halign-left valign-middle">1.27.x</th>
<th class="tableblock halign-left valign-middle">1.26.x</th>
<th class="tableblock halign-left valign-middle">1.25.x, 1.24.x</th>
<th class="tableblock halign-left valign-middle">1.22.x–1.21.4</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Calico](https://github.com/projectcalico/calico)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.26.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.26.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.25.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">3.20.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[CoreDNS](https://github.com/coredns/coredns)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.2.4</p></td>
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

## Аддондар {params[number=1.2;position=prefix;anchor=mk8s-components-addons]}

Қажетті аддондар кластерге бөлек [орнатылуы](../../../instructions/addons/manage-addons#mk8s-manage-addons-install) мүмкін. Кестеде Kubernetes кластерлерінің әртүрлі нұсқалары үшін аддондардың қолдау көрсетілетін нұсқалары берілген.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-middle">Аддон</th>
<th class="tableblock halign-left valign-middle">1.36.x</th>
<th class="tableblock halign-left valign-middle">1.35.x</th>
<th class="tableblock halign-left valign-middle">1.34.x</th>
<th class="tableblock halign-left valign-middle">1.33.x</th>
<th class="tableblock halign-left valign-middle">1.32.x</th>
<th class="tableblock halign-left valign-middle">1.31.x</th>
<th class="tableblock halign-left valign-middle">1.30.x, 1.29.x</th>
<th class="tableblock halign-left valign-middle">1.28.x</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Argo CD](https://github.com/argoproj/argo-cd)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">9.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[cert-manager](https://github.com/cert-manager/cert-manager)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">cert-operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.0.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[DRA Driver for NVIDIA GPUs](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[External Secrets Operator](https://github.com/external-secrets/external-secrets)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.5.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit](https://github.com/fluent/fluent-bit)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.48.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Fluent Bit для Cloud Logging (logaas-integration)](../../../instructions/addons/advanced-installation/install-advanced-logaas-integration-mk8s#mk8s-install-advanced-logaas-integration-gen-2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[GPU Operator](https://github.com/NVIDIA/gpu-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0/25.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0/25.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0/25.10.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[HAMi](https://github.com/Project-HAMi/HAMi)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.10.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.10.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.10.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.10.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio](https://github.com/istio/istio)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.2</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">3.4.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kgateway](https://github.com/kgateway-dev/kgateway)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kube Prometheus Stack](https://github.com/prometheus-operator/kube-prometheus)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">68.3.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[S3-CSI](https://github.com/yandex-cloud/k8s-csi-s3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.43.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Velero](https://github.com/vmware-tanzu/velero)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.18.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Алдыңғы нұсқалар</summary>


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
<th class="tableblock halign-left valign-middle">Аддон</th>
<th class="tableblock halign-left valign-middle">1.27.x</th>
<th class="tableblock halign-left valign-middle">1.26.x, 1.25.x</th>
<th class="tableblock halign-left valign-middle">1.24.x, 1.23.x</th>
<th class="tableblock halign-left valign-middle">1.23.x–1.21.4</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[cert-manager](https://github.com/cert-manager/cert-manager)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2/1.14.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.12.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Cloud Logging үшін Fluent Bit (logaas-integration)](../../../instructions/addons/advanced-installation/install-advanced-logaas-integration-mk8s#mk8s-install-advanced-logaas-integration-gen-2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[GPU Operator](https://github.com/NVIDIA/gpu-operator)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24.9.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Istio](https://github.com/istio/istio)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.19.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.16.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Jaeger](https://github.com/jaegertracing/jaeger)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">0.71.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kube Prometheus Stack](https://github.com/prometheus-operator/kube-prometheus)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">54.2.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">36.2.0</p></td>
</tr>
</tbody>
</table>
</details>

Kube Prometheus Stack аддонының `68.3.3` нұсқасында [Kubernetes кластері ресурстарын тұтынуды болжау](../../../monitoring#mk8s-monitoring-forecast-consumption) кірістірілген.
