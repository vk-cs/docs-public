# Настройка обязательных меток {params[number=1;position=prefix;anchor=mk8s-labels]}

С помощью [Gatekeeper](../../../reference/gatekeeper#mk8s-gatekeeper) можно задать ограничение, которое будет требовать наличие определенной метки у создаваемых ресурсов Kubernetes. Например, это ограничение может быть полезно, если политики компании требуют указывать имя создателя любых ресурсов Kubernetes, чтобы облегчить аудит и разбор потенциальных инцидентов.

Для демонстрации работы Gatekeeper будут созданы:

* Шаблон ограничений и соответствующее ему ограничение. Оно будет требовать наличия метки (label) `creator-name` в ресурсах Kubernetes, которые создаются в любых пространствах имен (кроме системных)
* Несколько ресурсов Kubernetes для проверки работы ограничения.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-labels-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.

   Параметры кластера выберите на свое усмотрение.

1. [Убедитесь](../../../connect/kubectl#mk8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.

## Создайте ограничение, проверяющее метки {params[number=1.2;position=prefix;anchor=mk8s-labels-create-constraint]}

1. Создайте шаблон ограничения:

   1. Создайте манифест шаблона ограничения.

      Воспользуйтесь [содержимым этого файла](https://github.com/open-policy-agent/gatekeeper-library/blob/master/library/general/requiredlabels/template.yaml). Это уже готовый шаблон `K8sRequiredLabels` из [библиотеки Gatekeeper](https://github.com/open-policy-agent/gatekeeper-library), который проверяет наличие указанных меток у ресурса Kubernetes.

   1. Создайте шаблон ограничения на основе манифеста шаблона:

      ```yaml
      kubectl apply -f template.yaml
      ```

1. Создайте ограничение:

   1. Создайте манифест ограничения на основе шаблона, созданного ранее:

      <details>
      <summary>constraint.yaml</summary>


      ```yaml
      apiVersion: constraints.gatekeeper.sh/v1beta1
      kind: K8sRequiredLabels
      metadata:
        name: require-creator-label
      spec:
        match:
          kinds:
            - apiGroups: [""]
              kinds: ["Namespace"]
          excludedNamespaces: ["kube-system"]
        parameters:
          labels:
            - key: creator-name
              allowedRegex: "(([A-Za-z0-9][-A-Za-z0-9_.]*)?[A-Za-z0-9])?"
      ```

      
      </details>

   1. Создайте ограничение на основе манифеста ограничения:

      ```yaml
      kubectl apply -f constraint.yaml
      ```

1. Убедитесь, что шаблон ограничения и ограничение успешно созданы, выполнив команду:

   ```yaml
   kubectl get constraints,constrainttemplates
   ```

   Должна быть выведена похожая информация:

   ```text
   NAME                                                              ENFORCEMENT-ACTION TOTAL-VIOLATIONS
   k8srequiredlabels.constraints.gatekeeper.sh/require-creator-label ...                ... 

   NAME                                                              AGE
   ...
   constrainttemplate.templates.gatekeeper.sh/k8srequiredlabels      ...
   ```

1. Проверьте работу ограничения, попробовав создать несколько пространств имен (namespaces):

   <tabs>
   <tablist>
   <tab>Пространство, удовлетворяющее ограничению</tab>
   <tab>Пространство, не удовлетворяющее ограничению</tab>
   </tablist>
   <tabpanel>
   
   

   1. Создайте манифест пространства имен:

      <details>
      <summary>example-allowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Namespace
      metadata:
        name: allowed-namespace
        labels:
          creator-name: john.doe
      ```

      
      </details>

   1. Попытайтесь создать пространство имен на основе манифеста:

      ```yaml
      kubectl apply -f example-allowed.yaml
      ```

      Операция должна завершиться успешно.

   1. Убедитесь, что пространство имен успешно создано, выполнив команду:

      ```yaml
      kubectl get ns allowed-namespace
      ```

      Должна быть выведена похожая информация:

      ```text
      NAME                STATUS   AGE
      allowed-namespace   Active   ...
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Создайте манифест пространства имен:

      <details>
      <summary>example-disallowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Namespace
      metadata:
        name: disallowed-namespace
        labels:
          my-label: sample
      ```

      
      </details>

   1. Попытайтесь создать пространство имен на основе манифеста:

      ```yaml
      kubectl apply -f example-disallowed.yaml
      ```

      Операция должна завершиться с ошибкой:

      ```text
      Error from server (Forbidden): error when creating ".\\example-disallowed.yaml": admission webhook "validation.gatekeeper.sh" denied the request: [require-creator-label] you must provide labels: {"creator-name"}
      ```

   1. Убедитесь, что пространство имен не было создано, выполнив команду:

      ```yaml
      kubectl get ns disallowed-namespace
      ```

      Должна быть выведена похожая информация:

      ```text
      Error from server (NotFound): namespaces "disallowed-namespace" not found
      ```

   
   
   </tabpanel>
   </tabs>

## Удалите неиспользуемые ресурсы {params[number=1.3;position=prefix;anchor=mk8s-labels-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки работы ограничения, вам больше не нужны, удалите их:

1. Удалите созданное пространство имен `allowed-namespace` и связанные с ним ресурсы, а также шаблон ограничения и само ограничение:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete ns allowed-namespace
   kubectl delete k8srequiredlabels.constraints.gatekeeper.sh/require-creator-label
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8srequiredlabels

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete ns allowed-namespace; `
   kubectl delete k8srequiredlabels.constraints.gatekeeper.sh/require-creator-label; `
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8srequiredlabels
   ```

   
   
   </tabpanel>
   </tabs>


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.