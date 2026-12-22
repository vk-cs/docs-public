# Velero орнату {params[number=1;position=prefix;anchor=k8s-velero]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Velero — Kubernetes кластері ресурстарының резервтік көшірмесін жасауға және оларды қалпына келтіруге арналған клиент-серверлік утилита.

## Орнату {params[number=1.1;position=prefix;anchor=k8s-velero-install]}

1. Мынадарға көз жеткізіңіз:

   - worker-түйіндер топтарында кемінде 2 бос vCPU бар;
   - немесе [автоматты масштабтау қосылған](../../instructions/scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).


1. [`kubectl` көмегімен кластерге қосыла алатыныңызға көз жеткізіңіз](../../connect/kubectl#k8s-kubectl-check-connection).

1. Әлі орнатылмаған болса, OpenStack CLI [орнатыңыз](../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack). Оның көмегімен бұлтта авторизациялана алатыныңызға [көз жеткізіңіз](../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack).
1. [VK Object Storage](../../../../storage/s3) қызметінде резервтік көшірмелерді сақтау үшін [hotbox-бакет құрыңыз](../../../../storage/s3/instructions/buckets/create-bucket).
1. [VK Object Storage](../../../../storage/s3) қызметінде [аккаунт құрыңыз](../../../../storage/s3/instructions/access-management/access-keys).

   Шыққан кілт идентификаторын және құпиясөзді `s3_creds` файлына сақтаңыз:

   ```text
   [default]
   aws_access_key_id=<ACCESS_KEY_ID_КІЛТІНІҢ_ИДЕНТИФИКАТОРЫ>
   aws_secret_access_key=<SECRET_KEY_ҚҰПИЯСӨЗІ>
   ```


1. Velero орнатылатын Kubernetes кластерінің нұсқасымен [үйлесімді Velero нұсқасын](https://github.com/vmware-tanzu/velero#velero-compatibility-matrix) анықтаңыз.

1. Velero клиентінің қажетті нұсқасын [жүктеп алыңыз](https://github.com/vmware-tanzu/velero/releases).


1. Пайдаланылатын Velero нұсқасына [сәйкес](https://github.com/vmware-tanzu/velero-plugin-for-aws#compatibility) AWS плагинінің нұсқасын анықтаңыз.


1. Клиент жолын орта айнымалысына қосыңыз:

   - Windows үшін `Path`.
   - Linux/macOS үшін `PATH`.

1. Velero серверлік бөлігін Kubernetes кластеріне орнатыңыз.
   Командада Velero үшін құрылған бакет атауын және аккаунт деректері бар `s3_creds` файлына жолды көрсетіңіз:
   

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   velero install \
   --plugins \
     velero/velero-plugin-for-aws:v<AWS_НҰСҚАСЫ>,registry.infra.mail.ru:5010/velero/velero-plugin-mcs:v1.2.5 \
   --provider aws \
   --bucket <VELERO_БАКЕТІНІҢ_АТАУЫ> \
   --secret-file <S3_CREDS_ФАЙЛЫНА_ЖОЛ> \
   --use-volume-snapshots=false \
   --backup-location-config \
     region=ru-msk,s3ForcePathStyle="true",checksumAlgorithm="",s3Url=<ДОМЕН>
   ```
   


   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   velero install `
   --plugins `
     velero/velero-plugin-for-aws:v<AWS_НҰСҚАСЫ>,registry.infra.mail.ru:5010/velero/velero-plugin-mcs:v1.2.5 `
   --provider aws `
   --bucket <VELERO_БАКЕТІНІҢ_АТАУЫ> `
   --secret-file <S3_CREDS_ФАЙЛЫНА_ЖОЛ> `
   --use-volume-snapshots=false `
   --backup-location-config `
     region=ru-msk,s3ForcePathStyle="true",checksumAlgorithm="",s3Url=<ДОМЕН>
   ```
   


   
   
   </tabpanel>
   </tabs>

   Мұнда `<ДОМЕН>` — аккаунт аймағына сәйкес VK Object Storage қызметінің домені:

   - `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені.
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
   


   Орнату аяқталғаннан кейін мына хабарлама шығады:

   ```text
   Velero is installed! ⛵ Use 'kubectl logs deployment/velero -n velero' to view the status.
   ```

1. VK Cloud ішінде Velero серверлік бөлігінің авторизациясы үшін Kubernetes құпиясын (secret) құрыңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl -n velero create secret generic openstack-cloud-credentials \
     --from-literal OS_PROJECT_ID=$OS_PROJECT_ID \
     --from-literal OS_REGION_NAME=$OS_REGION_NAME \
     --from-literal OS_IDENTITY_API_VERSION=$OS_IDENTITY_API_VERSION \
     --from-literal OS_PASSWORD=$OS_PASSWORD \
     --from-literal OS_AUTH_URL=$OS_AUTH_URL \
     --from-literal OS_USERNAME=$OS_USERNAME \
     --from-literal OS_INTERFACE=$OS_INTERFACE \
     --from-literal OS_FILE_OPERATION_TIMEOUT=$OS_FILE_OPERATION_TIMEOUT \
     --from-literal OS_DOMAIN_NAME=$OS_USER_DOMAIN_NAME \
     -o yaml
   ```
   


   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl -n velero create secret generic openstack-cloud-credentials `
     --from-literal OS_PROJECT_ID=$env:OS_PROJECT_ID `
     --from-literal OS_REGION_NAME=$env:OS_REGION_NAME `
     --from-literal OS_IDENTITY_API_VERSION=$env:OS_IDENTITY_API_VERSION `
     --from-literal OS_PASSWORD=$env:OS_PASSWORD `
     --from-literal OS_AUTH_URL=$env:OS_AUTH_URL `
     --from-literal OS_USERNAME=$env:OS_USERNAME `
     --from-literal OS_INTERFACE=$env:OS_INTERFACE `
     --from-literal OS_FILE_OPERATION_TIMEOUT=$env:OS_FILE_OPERATION_TIMEOUT `
     --from-literal OS_DOMAIN_NAME=$env:OS_USER_DOMAIN_NAME `
     -o yaml
   ```
   


   
   
   </tabpanel>
   </tabs>

   Ұқсас ақпарат шығуы тиіс:

   ```yaml
   apiVersion: v1
   data:
     OS_AUTH_URL: ...
     OS_DOMAIN_NAME: ...
     ...
   kind: Secret
   metadata:
     creationTimestamp: ...
     name: openstack-cloud-credentials
     namespace: velero
     resourceVersion: ...
     selfLink: ...
     uid: ...
   type: Opaque
   ```

1. Кластердегі Velero deployment-жорамалын патчтеу, ойда мыналар:

   - AWS және VK Cloud плагиндерінің ресурс тұтынуын шектеу;
   - VK Cloud ішінде авторизациялануға арналған айнымалылары бар құпияны (secret) көрсету.

   Velero deployment-жорамалын патчтеу үшін:

   1. Патч файлын құрыңыз:

      <details>
      <summary>velero-patch.yaml</summary>

      ```yaml
      spec:
        template:
          spec:
            containers:
              - name: velero
                envFrom:
                  - secretRef:
                      name: openstack-cloud-credentials
            initContainers:
              - name: velero-velero-plugin-for-aws
                resources:
                  limits:
                    cpu: "1"
                    memory: 512Mi
                  requests:
                    cpu: 500m
                    memory: 256Mi
              - name: velero-velero-plugin-mcs
                resources:
                  limits:
                    cpu: "1"
                    memory: 512Mi
                  requests:
                    cpu: 500m
                    memory: 256Mi
      ```
      
      </details>

   1. Патчті Velero deployment-жорамалына қолданыңыз:

      ```console
      kubectl patch deployment velero -n velero --patch-file velero-patch.yaml
      ```

      Velero deployment-жорамалы патчтеліп, қайта іске қосылады.

1. Суреттер үшін әдепкі орналасқан жерді орнатыңыз:

   ```console
   velero snapshot-location create default --provider openstack --config region=ru-msk
   ```

## Жұмысқа қабілеттілігін тексеру {params[number=1.2;position=prefix;anchor=k8s-velero-check]}

1. Бапталған плагиндерді тексеру үшін команданы орындаңыз:

   ```console
   velero plugin get
   ```

   Команда шығысында келесі плагиндер болуы керек:

   ```text
   NAME                                        KIND
   ...                                         ...
   velero.io/aws                               VolumeSnapshotter
   velero.io/openstack                         VolumeSnapshotter
   ```

1. Бапталған резервтік көшірме орналасуларын тексеру үшін команданы орындаңыз:

   ```console
   velero backup-location get
   ```

   Ұқсас ақпарат шығуы керек:

   ```text
   NAME      PROVIDER   BUCKET/PREFIX   PHASE       LAST VALIDATED                  ACCESS MODE   DEFAULT
   default   aws        ...             Available   ...                             ReadWrite     true
   ```

1. Бапталған snapshot орналасуларын тексеру үшін команданы орындаңыз:

   ```console
   velero snapshot-location get
   ```

   Ұқсас ақпарат шығуы керек:

   ```text
   NAME      PROVIDER
   default   openstack
   ```

## Жою {params[number=1.3;position=prefix;anchor=k8s-velero-delete]}

Команданы орындаңыз:

```console
velero uninstall
```