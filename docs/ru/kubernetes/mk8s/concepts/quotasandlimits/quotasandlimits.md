# Квоты и лимиты {params[number=1;position=prefix;anchor=mk8s-concepts-quotasandlimits]}


Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание объектов в конкретных сервисах.

Технические лимиты — это ограничения, обусловленные особенностями архитектуры VK Cloud, которые невозможно превысить.

Подробнее о том, что такое квоты и лимиты в проекте и как их увеличить, — в разделе [Квоты и лимиты](/ru/tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта.

<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Ниже приведен список квот и лимитов ресурсов контейнеров для одного проекта.



<!-- Контейнеры Kubernetes -->


## Ресурсы контейнеров для одного проекта {params[number=1.1;position=prefix;anchor=quotasandlimits-k8s-one-project]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество кластеров Kubernetes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes кластера**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество [узлов](../../../../kubernetes/k8s/concepts/architecture#k8s-architecture-topology)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes ноды**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп worker-узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes нод-группы**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем оперативной памяти всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes диски**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes размер дисков**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

## Лимиты без квот {params[number=1.2;position=prefix;anchor=include-quotasandlimits-k8s-no-quotas-limits]}

Помимо указанных выше квот, использование сервиса Managed Containers также ограничивается определенными техническими лимитами.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 60%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Длина имени кластера Kubernetes и группы узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 символа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество узлов в группе</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество master-узлов в кластере</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3 или 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество узлов в одной [зоне доступности](../../../../start/concepts/architecture#architecture-az)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество групп узлов в кластере</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество [подов](../../../../kubernetes/k8s/reference/pods#k8s-pods) у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество подов у узла</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество сервисов у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество пространств имен у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество объектов у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем базы [etcd](https://etcd.io/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем ресурсов одного типа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Нежесткие лимиты можно превысить без согласования с менеджером. Рекомендации по этим и другим параметрам в [официальной документации Kubernetes](https://kubernetes.io/docs/setup/best-practices/cluster-large/). Лимит на количество узлов в группе узлов не обусловлен требованиями Kubernetes, ограничение вводится на уровне VK Cloud.

<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


