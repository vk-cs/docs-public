# Системные компоненты кластеров {params[number=1;position=prefix;anchor=mk8s-system-components]}

Системные компоненты — это служебные приложения кластера Kubernetes, которые обеспечивают его работу. Они расположены в [изолированной части кластера](../cluster-generations#mk8s-cluster-generations), которой управляет сервис Managed Containers. У вас есть доступ к части параметров системных компонентов и вы можете самостоятельно [управлять ими](../../instructions/manage-system-components#mk8s-manage-system-components) в личном кабинете. Список настраиваемых компонентов и параметров будет расширяться.

Системные компоненты находятся в управляемой части кластера, поэтому изменить их конфигурацию напрямую через `kubectl` нельзя. Часть параметров можно изменить через личный кабинет. Для каждого системного компонента заранее определено, какие параметры безопасно менять. Остальные настройки изменить нельзя. При этом кластер не выводится из управляемого режима, и control plane остается под управлением VK Cloud.

Перед применением пользовательских настроек VK Cloud проверяет новую конфигурацию, и системный компонент переходит в один из статусов, которые вы можете [просмотреть](../../instructions/manage-system-components#mk8s-manage-system-components-view) в личном кабинете:


- `Ожидает` — настройки приняты. После успешного применения компонент переходит в статус `Работает`.
- `Работает` — системный компонент настроен корректно и работает в кластере.
- `Ошибка` — не удалось применить настройки, или примененные настройки привели к неработоспособности компонента. Вы получите сообщение об ошибке с причиной. Managed Containers вернет последнюю рабочую конфигурацию системного компонента автоматически в течение нескольких минут.

<warn>


Управление системными компонентами доступно для кластеров [версии 1.33](../versions/version-support#mk8s-version-support) и выше. Для уже существующих кластеров функциональность появится только после [обновления](../../instructions/update#mk8s-update) версии кластера.

</warn>

## Доступные системные компоненты {params[number=1.1;position=prefix;anchor=mk8s-system-components-available]}

### Cluster Autoscaler {params[number=1.1.1;position=prefix;anchor=mk8s-system-components-cluster-autoscaler]}

<tabs>
<tablist>
<tab>Описание</tab>
<tab>Параметры</tab>
</tablist>
<tabpanel>



[Cluster Autoscaler](../cluster-autoscaler#mk8s-cluster-autoscaler) отслеживает нагрузку на узлы кластера и автоматически добавляет узлы в группы, когда подам не хватает ресурсов, и наоборот, удаляет узлы, которые больше не нужны.

Cluster Autoscaler предустановлен во всех кластерах Kubernetes, которые вы создаете в сервисе Managed Containers, но по умолчанию не включен. Автоматическое масштабирование worker-узлов нужно включать для каждой группы worker-узлов вручную при [определении ее настроек](../../instructions/manage-node-group#mk8s-manage-node-group). 

Значение каждого параметра для Cluster Autoscaler выбирайте в зависимости от специфики своих рабочих нагрузок. Значения параметров по умолчанию для разных версий кластера могут различаться. Актуальные значения по умолчанию для вашего кластера отображаются в личном кабинете в строке с параметром.

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 27.2727%;">
<col style="width: 54.5455%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Группа в UI</th>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Что определяет</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Сканирование и создание нод**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scan-interval`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Как часто Cluster Autoscaler проверяет состояние кластера</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-node-provision-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Максимальное время ожидания, в течение которого Cluster Autoscaler ждет появления и регистрации нового узла в кластере</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Когда удалять ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-utilization-threshold`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Порог загрузки узла, ниже которого он может быть удален. Загрузка считается по запросам (`requests`) подов: берется большее из значений для CPU и памяти. Чем порог выше, тем агрессивнее удаление</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unneeded-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько узел должен простаивать, прежде чем будет удален</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="3"><div class="content"><div class="paragraph">
<p>**Задержки перед удалением**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-add`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько ждать после добавления нового узла, прежде чем начинать удаление прежних узлов</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-delete`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько ждать после удаления одного узла, прежде чем начать удалять следующий</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-delay-after-failure`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько ждать после неудачной попытки удалить узел, прежде чем повторить попытку или попробовать удалить другой узел</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><div class="content"><div class="paragraph">
<p>**Как удалять ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-scale-down-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько узлов можно удалять одновременно, включая пустые и требующие освобождения от подов</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-graceful-termination-sec`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько секунд ждать корректного завершения подов при освобождении узла</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Недоступные ноды**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-enabled`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Разрешено ли удалять узлы в состоянии `NotReady`</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-down-unready-time`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько времени узел в состоянии `NotReady` должен оставаться ненужным, прежде чем он будет удален. Ненужным считается узел, поды которого можно без потерь и нарушения ограничений переместить на другие узлы кластера</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-total-unready-percentage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Максимальный процент узлов в состоянии `NotReady`, при превышении которого Cluster Autoscaler приостанавливает свою работу</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--ok-total-unready-count`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Допустимое количество узлов в состоянии `NotReady` независимо от процента</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><div class="content"><div class="paragraph">
<p>**Стратегия и балансировка**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--expander`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Какая группа узлов выбирается для масштабирования вверх:

- `least-waste` — группа узлов, в которой после масштабирования останется меньше всего неиспользуемых ресурсов. Подходит, если в кластере есть узлы разных классов, например с большим объемом CPU или памяти, и их нужно добавлять только когда есть поды, которым требуется много определенных ресурсов.
- `most-pods` — группа узлов, в которой при масштабировании можно будет разместить наибольшее количество подов. 
- `random` — случайная группа узлов</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--balance-similar-node-groups`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Нужно ли балансировать похожие группы узлов между собой. Актуально, когда группы узлов находятся в нескольких зонах доступности</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-local-storage`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Нужно ли пропускать при удалении узлы с подами, которые используют локальное хранилище. Если параметр включен, такие узлы не удаляются</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--skip-nodes-with-system-pods`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Нужно ли пропускать при удалении узлы с системными подами из пространства имен `kube-system`. Если параметр включен, такие узлы не удаляются</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="5"><div class="content"><div class="paragraph">
<p>**Прочее**</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--max-drain-parallelism`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Сколько узлов с подами можно освобождать одновременно</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--new-pod-scale-up-delay`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Через сколько после появления пода нужно учитывать его при масштабировании вверх</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--scale-up-from-zero`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Можно ли масштабировать группу узлов с нуля узлов. Полезно для специализированных групп узлов, например с GPU, и для экономии ресурсов. Для этого у группы узлов должны быть корректные метки (labels), ограничения (taints) и шаблоны (templates)</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-empty-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Будут ли поды `DaemonSet` корректно вытеснены с пустых узлов перед их удалением</p>
</div></div></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>`--daemonset-eviction-for-occupied-nodes`</p>
</div></div></td>
<td class="tableblock halign-left valign-top"><div class="content"><div class="paragraph">
<p>Можно ли вытеснять поды `DaemonSet` с занятых узлов</p>
</div></div></td>
</tr>
</tbody>
</table>

Подробнее о параметрах Cluster Autoscaler в [официальной документации](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#what-are-the-parameters-to-ca).

</tabpanel>
</tabs>
