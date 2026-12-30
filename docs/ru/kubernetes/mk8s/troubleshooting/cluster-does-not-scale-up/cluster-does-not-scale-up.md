# Не добавляются новые узлы при автоматическом масштабировании {params[number=1;position=prefix;anchor=mk8s-cluster-does-not-scale-up]}

Новые узлы не добавляются, несмотря на работу [агента автоматического масштабирования (Cluster Autoscaler)](../../concepts/cluster-autoscaler#mk8s-cluster-autoscaler), и поды находятся в состоянии `Pending`. 

У такого поведения может быть несколько причин. Последовательно выполните шаги, переходя от одного решения к другому, пока проблема не будет устранена. 

<details>
<summary>У подов не заданы запросы на желаемые вычислительные ресурсы</summary>


1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
1. Выведите манифест пода, в котором наблюдается проблема, с помощью команды:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```
1. Если в манифесте пода отсутствует блок `resources.requests`, добавьте его и укажите в нем запрашиваемые вычислительные ресурсы. Пример: 
   
   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: frontend
   spec:
     containers:
     - name: app
       image: images.my-company.example/app:v4
       resources:
         requests:
           memory: "64Mi"
           cpu: "250m"
         limits:
           memory: "128Mi"
           cpu: "500m"
     - name: log-aggregator
       image: images.my-company.example/log-aggregator:v6
       resources:
         requests:
           memory: "64Mi"
           cpu: "250m"
         limits:
           memory: "128Mi"
         cpu: "500m"
   ```
   
Подробнее о ресурсах в разделе [Ограничение использования ресурсов](../../reference/resource-limiting#mk8s-resource-limiting) и [официальной документации Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/). 
</details>

<details>
<summary>Целевая группа узлов уже имеет максимальное количество узлов</summary>


1. Просмотрите количество узлов в группе узлов. 

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Найдите нужный кластер и группу узлов в нем.
   1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужной группы узлов, выберите пункт **Настройки масштабирования** и включите опцию **Включить автомасштабирование**.
   1. В появившемся окне сравните значения полей **Максимальное количество узлов** и **Количество узлов**. Если они одинаковы, значит, в группе достигнуто максимальное количество узлов.
   
   
   </tabpanel>
   <tabpanel>
   
   
   1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
   1. Проверьте, есть ли в [логах агента автоматического масштабирования](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) предупреждения, содержащие `max size reached`. Если есть, то в группе достигнуто максимальное количество узлов.
   
   
   </tabpanel>
   </tabs>

1. [Увеличьте](../../instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes) максимальное количество узлов до нужного значения.

Подробнее в разделе [Управление группой worker-узлов](../../instructions/manage-node-group#mk8s-manage-node-group). 
</details>

<details>
<summary>В проекте VK Cloud закончились квоты на vCPU, RAM или виртуальные машины</summary>


1. Просмотрите квоты на vCPU, RAM и виртуальные машины.

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   
   
   1. Нажмите на имя пользователя в шапке страницы личного кабинета, из выпадающего списка выберите пункт **Управление квотами**. Откроется страница квот.
   
      Эта же страница доступна, если выбрать пункт **Настройки проекта** и перейти на вкладку **Квоты**.
   
   1. Нажмите на значок ![Информация](../../../../assets/info-icon.svg "inline") справа от нужной квоты. Отобразится информация о том, какими объектами и в каких сервисах расходуется квота.
   
   
   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
   1. Проверьте, есть ли в [логах агента автоматического масштабирования](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) предупреждения, содержащие `quota exceeded`. Если есть, то в проекте закончились квоты на соответствующие ресурсы.
   
   
   
   </tabpanel>
   </tabs>

1. Если квоты исчерпаны и проекту требуются дополнительные, выберите один из вариантов:

   - Удалите неиспользуемые ресурсы, чтобы освободить квоты.
   - [Увеличьте](../../../../tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) квоты. 

Подробнее о квотах в статье [Квоты и лимиты](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits).
</details>

<details>
<summary>Ограничения планировщика: у пода указаны требования и правила, которым не удовлетворяет ни один существующий или потенциальный новый узел</summary>


1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
1. Проверьте, есть ли в [логах агента автоматического масштабирования](../../how-to-guides/autoscaler-logs#mk8s-autoscaler-logs) предупреждения, содержащие `predicate failed`. Если есть, то проблема в правилах планирования.
1. Выведите манифест пода, в котором наблюдается проблема, с помощью команды:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```

1. В выводе манифеста просмотрите правила планирования. Они могут быть заданы с помощью селектора узлов (`nodeSelector`), правил размещения узлов (`affinity`) или исключений (`tolerations`). Если существующие или потенциальные новые узлы не удовлетворяют ни одним из существующих правил планирования, выберите один из вариантов:

   - [Cогласуйте](../../instructions/manage-node-group#mk8s-manage-node-group-labels-taints) правила пода с указанными правилами и требованиями.
   - [Добавьте](../../instructions/manage-node-group#mk8s-manage-node-group) новую группу узлов, соответствующую указанным требованиям. 
   
Подробнее о метках, ограничениях и исключениях в разделе [Метки и ограничения](../../reference/labels-and-taints#mk8s-labels-and-taints).
</details>

<details>
<summary>Под привязан к постоянному тому в другой зоне доступности, что вызывает конфликт</summary>


1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
1. Выведите манифест пода, в котором наблюдается конфликт, с помощью команды:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```
   
1. В выводе манифеста ищите предупреждения, которые начинаются с `volume node affinity conflict`. Такие предупреждения указывают на то, что под привязан к тому в другой зоне доступности и не может быть запланирован на узел, где этот том доступен.

   Если такие предупреждения есть: 
   1. Измените значение `volumeBindingMode` в манифесте класса хранения (StorageClass) вашего кластера на `WaitForFirstConsumer`. С этим параметром Kubernetes сначала дождется, пока первый под будет запланирован, и затем привяжет том к конкретному узлу. 
   1. Примените изменения в манифесте класса хранения кластера:

      ```console
      kubectl apply -f <ИМЯ_ФАЙЛА_МАНИФЕСТА_КЛАССА_ХРАНЕНИЯ>
      ```

Подробнее о томах в разделе [Постоянные тома и PVC](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs).
</details>

<details>
<summary>Под запрашивает больше ресурсов, чем может предоставить любой тип виртуальной машины в доступных группах узлов</summary>


1. [Подключитесь к кластеру](../../connect/kubectl#mk8s-kubectl) с помощью `kubectl`.
1. Выведите манифест пода, в котором наблюдается проблема, с помощью команды:

   ```console
   kubectl describe pod <ИМЯ_ПОДА>
   ```
   
1. Сравните ресурсы, указанные в блоке `resources.requests`, с характеристиками виртуальных машин в соответствующих [группах узлов](../../instructions/manage-node-group#mk8s-manage-node-group-add-group).

1. Если ресурсов недостаточно, [создайте](../../instructions/manage-node-group#mk8s-manage-node-group-add-group) новую группу узлов с [шаблоном виртуальной машины](../../concepts/flavors#mk8s-flavors-vm-flavor), подходящим по количеству ресурсов.

Подробнее о ресурсах в разделе [Ограничение использования ресурсов](../../reference/resource-limiting#mk8s-resource-limiting) и [официальной документации Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).
</details>

Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts).
