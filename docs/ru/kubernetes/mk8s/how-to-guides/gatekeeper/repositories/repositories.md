# Настройка разрешенных репозиториев {params[number=1;position=prefix;anchor=mk8s-repositories]}

С помощью [Gatekeeper](../../../reference/gatekeeper#mk8s-gatekeeper) можно задать ограничение, которое будет требовать использования только разрешенных репозиториев для загрузки образов. Например, это ограничение может быть полезно, если политики компании требуют загружать образы только из доверенных репозиториев, чтобы операторы кластера случайно не запустили недоверенное приложение из непроверенного источника.

Для демонстрации работы Gatekeeper будут созданы:

* Шаблон ограничений и соответствующее ему ограничение. Оно будет разрешать загрузку образов только из репозитория Docker Hub.
* Несколько ресурсов Kubernetes для проверки работы ограничения.

<info>


В кластерах Kubernetes VK Cloud версий 1.23 и выше можно [создать](../../../instructions/manage-security#mk8s-manage-security-add-policy) нужную [политику безопасности](../../../concepts/security-policies#mk8s-security-policies-allowed-repos) через личный кабинет.

В этом случае работать с ресурсами Gatekeeper напрямую не обязательно.

</info>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-repositories-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.

   Параметры кластера выберите на свое усмотрение.

1. [Убедитесь](../../../connect/kubectl#mk8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.

## Создайте ограничение, проверяющее репозитории {params[number=1.2;position=prefix;anchor=mk8s-repositories-create-constraint]}

1. Создайте шаблон ограничения:

   1. Создайте манифест шаблона ограничения.

      Воспользуйтесь [содержимым этого файла](https://github.com/open-policy-agent/gatekeeper-library/blob/master/library/general/allowedrepos/template.yaml). Это уже готовый шаблон `K8sAllowedRepos` из [библиотеки Gatekeeper](https://github.com/open-policy-agent/gatekeeper-library), который проверяет, что образы загружаются только из доверенных репозиториев.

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
      kind: K8sAllowedRepos
      metadata:
        name: require-docker-hub
      spec:
        match:
          kinds:
            - apiGroups: [""]
              kinds: ["Pod"]
          namespaces:
            - "default"
        parameters:
          repos:
            - "docker.io/"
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
   NAME                                                          ENFORCEMENT-ACTION TOTAL-VIOLATIONS
   k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub  ...                ...

   NAME                                                          AGE
   constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos    ...
   ```

1. Проверьте работу ограничения, попробовав создать несколько подов:

   <tabs>
   <tablist>
   <tab>Под, удовлетворяющий ограничению</tab>
   <tab>Под, не удовлетворяющий ограничению</tab>
   </tablist>
   <tabpanel>
   
   

   1. Создайте манифест для пода:

      <details>
      <summary>example-allowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Pod
      metadata:
        name: allowed-pod
      spec:
        containers:
          - name: nginx
            image: docker.io/jitesoft/nginx:latest
      ```

      
      </details>

   1. Попытайтесь создать под на основе манифеста:

      ```yaml
      kubectl apply -f example-allowed.yaml
      ```

      Операция должна завершиться успешно.

   1. Убедитесь, что под успешно создан, выполнив команду:

      ```yaml
      kubectl get pod allowed-pod
      ```

      Должна быть выведена похожая информация:

      ```text
      NAME          READY   STATUS    RESTARTS   AGE
      allowed-pod   1/1     Running   ...        ...
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Создайте манифест для пода:

      <details>
      <summary>example-disallowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Pod
      metadata:
        name: disallowed-pod
      spec:
        containers:
          - name: nginx
            image: quay.io/jitesoft/nginx:latest
      ```

      
      </details>

   1. Попытайтесь создать под на основе манифеста:

      ```yaml
      kubectl apply -f example-disallowed.yaml
      ```

      Операция должна завершиться с ошибкой:

      ```text
      Error from server (Forbidden): error when creating "example-disallowed.yaml": admission webhook "validation.gatekeeper.sh" denied the request: [require-docker-hub] container <nginx> has an invalid image repo <quay.io/jitesoft/nginx:latest>, allowed repos are ["docker.io/"]
      ```

   1. Убедитесь, что под не был создан, выполнив команду:

      ```yaml
      kubectl get pod disallowed-pod
      ```

      Должна быть выведена похожая информация:

      ```text
      Error from server (NotFound): pods "disallowed-pod" not found
      ```

   
   
   </tabpanel>
   </tabs>

## Удалите неиспользуемые ресурсы {params[number=1.3;position=prefix;anchor=mk8s-repositories-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки работы ограничения, вам больше не нужны, удалите их:

1. Удалите созданный под `allowed-pod`, шаблон ограничения и само ограничение:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete pod allowed-pod
   kubectl delete k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete pod allowed-pod; `
   kubectl delete k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub; `
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos
   ```

   
   
   </tabpanel>
   </tabs>


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.