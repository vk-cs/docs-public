# Использование cert-operator {params[number=1;position=prefix;anchor=mk8s-cert-operator]}

Используйте аддон [cert-operator](../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator), чтобы загружать образы из реестров контейнеров с самоподписанными сертификатами. Аддон самостоятельно обеспечивает доверие к реестру.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-cert-operator-prepare]}




1. [Создайте](/ru/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер актуальной версии, если это еще не сделано.
1. [Убедитесь](../../connect/kubectl#mk8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.
1. [Установите аддон cert-operator](../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator), если это еще не сделано.
1. Подготовьте CA-сертификат реестра в формате PEM. Если нужна цепочка, объедините несколько сертификатов подряд.

   Аддон работает только с CA-сертификатами и их цепочками. Клиентские сертификаты, приватные ключи и взаимная аутентификация TLS (mutual TLS, mTLS) не используются.

## 1. Создайте объект RegistryCertificate {params[number=1.2;position=prefix;anchor=mk8s-cert-operator-create]}

1. Создайте манифест `registry-certificate.yaml` — объект типа `RegistryCertificate`, который описывает CA-сертификат реестра:

   ```yaml
   apiVersion: crio.registry/v1alpha1
   kind: RegistryCertificate
   metadata:
     name: <ИМЯ_ОБЪЕКТА>
   spec:
     host: <АДРЕС_РЕЕСТРА>
     certificate: |
       -----BEGIN CERTIFICATE-----
       <СОДЕРЖИМОЕ_СЕРТИФИКАТА>
       -----END CERTIFICATE-----
   ```

   Здесь:

   - `<ИМЯ_ОБЪЕКТА>` — любое уникальное имя. Объект относится ко всему кластеру, пространство имен не указывается.
   - `<АДРЕС_РЕЕСТРА>` — адрес реестра в формате `host[:port]`, например `registry.example.com:5000`.

      Если для одного адреса реестра создано несколько объектов, применяется первый по алфавиту. Если адрес реестра в объекте указан некорректно, объект не применяется.

   - `<СОДЕРЖИМОЕ_СЕРТИФИКАТА>` — содержимое CA-сертификата.

      Если сертификат в объекте некорректен, он не применяется. Если для этого реестра ранее был применен CA-сертификат, он остается без изменений.

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f registry-certificate.yaml
   ```

   Аддон перенесет CA-сертификат на все worker-узлы. По умолчанию это занимает не более 30 секунд. Если позднее изменить CA-сертификат в объекте, аддон заменит прежний сертификат на узлах новым.

## 2. Проверьте работу аддона {params[number=1.3;position=prefix;anchor=mk8s-cert-operator-check]}

Убедитесь, что аддон применил CA-сертификат, выполнив команду:

```console
kubectl describe regcert <ИМЯ_ОБЪЕКТА>
```

Состояние применения CA-сертификата для каждого worker-узла указано в поле `State`:

- `Synced` — CA-сертификат применен.
- `Failed` — CA-сертификат не применен. Причина указана в поле `Message`.

Подробнее об особенностях и ограничениях применения CA-сертификатов с помощью `cert-operator` в разделе [Аддоны](../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator).

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=mk8s-cert-operator-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы Kubernetes, созданные для проверки работы аддона cert-operator, вам больше не нужны, удалите их:

1. Удалите объект `RegistryCertificate`:

   ```console
   kubectl delete regcert <ИМЯ_ОБЪЕКТА>
   ```

   Аддон удалит CA-сертификат с worker-узлов. В результате CA-сертификат перестанет применяться, а реестр перестанет быть доверенным.

1. (Опционально) [Удалите аддон](../../instructions/addons/manage-addons#mk8s-manage-addons-delete).
   
   CA-сертификаты, уже записанные на узлы, останутся, но синхронизация объектов `RegistryCertificate` прекратится. Чтобы возобновить синхронизацию, необходимо будет [установить](../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator) аддон повторно.


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.
