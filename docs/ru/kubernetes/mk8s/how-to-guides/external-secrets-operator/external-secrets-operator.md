# Использование External Secrets Operator {params[number=1;position=prefix;anchor=mk8s-external-secrets-operator]}

Используйте аддон [External Secrets Operator](../../concepts/addons-and-settings/addons#mk8s-addons-eso), чтобы настроить синхронизацию с секретами Kubernetes, которые хранятся в [менеджере секретов VK Cloud](../../../../security/secret-manager/concepts/about#sm-about).


## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-eso-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.
1. [Убедитесь](../../connect/kubectl#mk8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.
1. [Установите аддон External Secrets Operator](../../instructions/addons/advanced-installation/install-advanced-eso#mk8s-install-advanced-eso), если это еще не сделано.
1. [Включите доступ по API](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate), если это еще не сделано.

## 1. Создайте секрет в менеджере секретов {params[number=1.2;position=prefix;anchor=mk8s-eso-kms]}

[Создайте](../../../../security/secret-manager/instructions/manage-secret#sm-manage-create) секрет в менеджере секретов VK Cloud и добавьте в него произвольные ключи. Далее для примера используется секрет с идентификатором `external-secret`.

## 2. Создайте секрет Kubernetes {params[number=1.3;position=prefix;anchor=mk8s-eso-create]}

1. Создайте пространство имен `external-secrets-operator`, если это еще не сделано:

   ```console
   kubectl create namespace external-secrets-operator
   ```
   
1. Создайте манифест `password.yaml`, который будет хранить пароль для доступа к менеджеру секретов VK Cloud:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: password
     namespace: external-secrets-operator
   type: Opaque
   data:
     password: <ПАРОЛЬ_ОТ_ЛК>
   ```
   
   Здесь `<ПАРОЛЬ_ОТ_ЛК>` — пароль от вашего личного кабинета VK Cloud в кодировке base64. 

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f password.yaml
   ```

## 3. Создайте SecretStore {params[number=1.4;position=prefix;anchor=mk8s-eso-store]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **Доступ по API** и скопируйте следующие значения:

   - **Project ID**;
   - **User Domain Name**;
   - **Username**.

1. Создайте манифест `secretstore.yaml` — объект типа `SecretStore`, который описывает, как подключиться к менеджеру секретов VK Cloud:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: SecretStore
   metadata:
     name: secret-store
     namespace: external-secrets-operator
   spec:
     provider:
       vk:
         projectID: <PROJECT_ID>
         url: <BASE_URL>
         auth:
           domain: <USER_DOMAIN_NAME>
           username: <USERNAME>
           password:
             key: password
             name: password
      ```

   Здесь:

   - `<PROJECT_ID>`, `<USER_DOMAIN_NAME>` и `<USERNAME>` — значения, которые вы скопировали из настроек проекта. 
   - `<BASE_URL>` — адрес в зависимости от [региона](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):
      - `https://msk.cloud.vk.ru` для региона Москва;
      - `https://kz.cloud.vk.kz` для региона Казахстан.

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f secretstore.yaml
   ```

## 4. Создайте ExternalSecret {params[number=1.5;position=prefix;anchor=mk8s-eso-external]}
   
1. Создайте манифест `externalsecret.yaml` — объект типа `ExternalSecret`, который описывает, из какого `SecretStore` загружать секрет и как его обновлять:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret
       creationPolicy: Owner
     data:
       - secretKey: <ИМЯ_КЛЮЧА_В_СЕКРЕТЕ>
         remoteRef:
           key: "<ID_СЕКРЕТА>"
           property: <КЛЮЧ_СЕКРЕТА>
   ```   
   
   Здесь:

   - `<ИМЯ_КЛЮЧА_В_СЕКРЕТЕ>` — имя ключа в создаваемом секрете Kubernetes. Пример: `password`.
   - `<ID_СЕКРЕТА>` — идентификатор секрета, который вы [создали](#mk8s-eso-kms) ранее в менеджере секретов VK Cloud. Обязательно передавать в двойных кавычках: `""`.
   - `<КЛЮЧ_СЕКРЕТА>` — ключ в секрете в менеджере секретов VK Cloud, значение которого необходимо синхронизировать с секретом Kubernetes.
   
   Например, в менеджере секретов VK Cloud с идентификатором `external-secret` хранятся такие пары значений: `key1: value1`, `key2: value2`, `key3: value3`. Если вы хотите, чтобы в секрете Kubernetes обновлялось значение `value2`, в поле `property` укажите `key2`:

   ```yaml
   key: external-secret
   property: key2
   ```

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f externalsecret.yaml
   ```

В Kubernetes будет создан новый объект типа `Secret` с именем `external-secret`. Аддон будет каждые пять минут проверять значение указанного поля в секрете в менеджере секретов VK Cloud. Если значение изменится, аддон автоматически обновит его в секрете Kubernetes. 

## 5. Создайте ExternalSecret для синхронизации всех ключей секрета {params[number=1.6;position=prefix;anchor=mk8s-eso-secrets-all]}

1. Создайте манифест `externalsecretall.yaml`. С его помощью вы сможете синхронизовать все пары значений из секрета, который вы создали в менеджере секретов VK Cloud.

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret-all
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret-all
       creationPolicy: Owner
     dataFrom:
       - extract:
           key: "<ID_СЕКРЕТА>"
   ```
   
1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f externalsecretall.yaml
   ```

В Kubernetes будет создан новый объект типа `Secret` с именем `external-secret-all`. Аддон будет каждые пять минут проверять значение всех ключей секрета в менеджере секретов VK Cloud. Если их значения изменятся, аддон автоматически обновит их в секрете Kubernetes.

## 6. Проверьте работу аддона {params[number=1.7;position=prefix;anchor=mk8s-eso-check]}

1. Убедитесь, что External Secrets Operator синхронизировал секреты, выполнив команду:

   ```console
   kubectl -n external-secrets-operator get secret
   ```
   
   В выводе команды должны быть ранее созданные секреты с именами `external-secret` и `external-secret-all`:
   
   ```text
   NAME                       TYPE     DATA    AGE
   external-secret            Opaque   1       ...
   external-secret-all        Opaque   2       ...
   external-secrets-webhook   Opaque   4       ...
   password                   Opaque   1       ...
   ```
 
1. Убедитесь, что секреты содержат нужные данные:

   ```console
   kubectl -n external-secrets-operator get secret external-secret -o yaml
   kubectl -n external-secrets-operator get secret external-secret-all -o yaml
   ``` 

## Удалите неиспользуемые ресурсы {params[number=1.8;position=prefix;anchor=mk8s-eso-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки работы аддона External Secrets Operator, вам больше не нужны, удалите их:

1. Удалите пространство имен `external-secrets-operator` и связанные с ним ресурсы:

   ```console
   kubectl delete namespace external-secrets-operator
   ```


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.
