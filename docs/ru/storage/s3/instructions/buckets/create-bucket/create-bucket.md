# Создание бакета {params[number=1;position=prefix;anchor=s3-instructions-create-bucket]}

Чтобы загружать объекты в хранилище, предварительно нужно создать [бакет](../../../concepts/about#s3-concepts-about-bucket) для их размещения.

Учетная запись пользователя, который создает бакет, получает полные права доступа к бакету и объектам. В бакет может быть загружено любое количество объектов.


<warn>


Создание бакета не [тарифицируется](../../../tariffication). Средства списываются за хранение и скачивание объектов.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите кнопку **Создать**.
1. В блоке **Конфигурация**:

    1. Введите имя бакета, соответствующее [рекомендуемым правилам](../../../concepts/about#s3-concepts-about-bucket-naming).

        После создания бакета изменить его имя будет невозможно.

    1. Выберите [класс хранения](../../../concepts/about#s3-concepts-about-storage-class). Вы сможете [изменить](../../change-storage-class#s3-instructions-change-storage-class) его после создания бакета.

    1. (Опционально) Включите опцию **Шифровать объекты**, чтобы все новые объекты в бакете автоматически шифровались в режиме [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3). Вы сможете [изменить](../manage-encryption#s3-instructions-manage-encryption) настройки шифрования после создания бакета.

1. В блоке **Версионирование и блокировка**:

    1. (Опционально) Включите опцию **Версионирование объектов**, чтобы хранить несколько [версий](../../../concepts/versioning#s3-concepts-versioning) каждого объекта. Отключить версионирование позже — нельзя, только приостановить.
    1. (Опционально) Включите опцию **Блокировка объектов** для [защиты объектов от удаления и перезаписи](../../../concepts/objects-lock#s3-concepts-object-lock). Отключить блокировку объектов позже — нельзя, но можно [изменить](../../../instructions/objects/object-lock#s3-instructions-object-lock) конфигурацию.

        <info>

        

        При включении [блокировки объектов](../../../concepts/objects-lock#s3-concepts-object-lock) автоматически будет подключено [версионирование объектов](../../../concepts/versioning#s3-concepts-versioning) в бакете.

        

        </info>

    1. (Опционально) Включите опцию **Блокировать объекты по умолчанию** и настройте необходимые параметры:

        - **Режим защиты**:

            - `Governance`: [управляемый режим блокировки](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью ее обхода.
            - `Compliance`: [строгий режим блокировки](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности ее снятия до истечения установленного срока.

        - **Срок хранения, дни**: количество дней, которое действует блокировка.

    1. Подтвердите включение блокировки, если ранее была включена опция **Блокировка объектов**.

1. Нажмите кнопку **Создать бакет**.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Откройте консоль и выполните команду:

    ```console
    aws s3api create-bucket \
        --bucket <ИМЯ_БАКЕТА> \
        --endpoint-url <ENDPOINT_URL> \
        --region <КОД_РЕГИОНА>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, соответствующее [рекомендуемым правилам](../../../concepts/about#s3-concepts-about-bucket-naming).

        После создания бакета изменить его имя будет невозможно.

    - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

        - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
        - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
    
    - `<КОД_РЕГИОНА>` — код региона аккаунта , например `ru-msk` для региона Москва. Доступные значения приведены в [описании API сервиса VK Object Storage](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth).

    Пример команды создания бакета:

    ```console
    aws s3api create-bucket \
        --bucket my-bucket \
        --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
        --region ru-msk
    ```
   

    Пример ответа:

    ```json
    {
        "Location": "/my-bucket"
    }  
    ```

</tabpanel>
<tabpanel>



1. Установите и настройте [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Go, если он еще не установлен.
1. Добавьте код в свой проект:

    ```go
    package main

    import (
        "github.com/aws/aws-sdk-go/aws"
        "github.com/aws/aws-sdk-go/aws/session"
        "github.com/aws/aws-sdk-go/service/s3"
        "log"
    )

    const (
        vkCloudHotboxEndpoint = "<ENDPOINT_URL>"
        defaultRegion         = "<КОД_РЕГИОНА>"
    )

    func main() {
        // Создание сессии
        sess, _ := session.NewSession()

        // Подключение к сервису S3
        svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

        // Создание бакета
        bucket := "<ИМЯ_БАКЕТА>"

        if _, err := svc.CreateBucket(&s3.CreateBucketInput{
            Bucket: aws.String(bucket),
        }); err != nil {
            log.Fatalf("Unable to create bucket %q, %v", bucket, err)
        } else {
            log.Printf("Bucket with name %q created", bucket)
        }
    }
    ```

    В этом примере кода создается бакет с [классом хранения](../../../concepts/about#s3-concepts-about-storage-class) `Hotbox`.

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, соответствующее [рекомендуемым правилам](../../../concepts/about#s3-concepts-about-bucket-naming).

        После создания бакета изменить его имя будет невозможно.     

    - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

        - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
        - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
    
    - `<КОД_РЕГИОНА>` — код региона аккаунта, например `ru-msk` для региона Москва. Доступные значения приведены в [описании API сервиса VK Object Storage](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth).

    Команда `CreateBucket` подробно описана в [официальной документации к библиотеке aws-sdk-go](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.CreateBucket).

</tabpanel>
<tabpanel>



1. Установите и настройте [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Python, если он еще не установлен.
1. Добавьте код в свой проект:

    ```python
    import boto3
    session = boto3.session.Session()
    s3_client = session.client(
        service_name='s3',
        endpoint_url='<ENDPOINT_URL>',
        region_name="<КОД_РЕГИОНА>"
    )

    test_bucket_name = '<ИМЯ_БАКЕТА>'
    # Создание бакета
    s3_client.create_bucket(Bucket=test_bucket_name)
    ```

    В этом примере кода создается бакет с [классом хранения](../../../concepts/about#s3-concepts-about-storage-class) `Hotbox`.

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, соответствующее [рекомендуемым правилам](../../../concepts/about#s3-concepts-about-bucket-naming).

        После создания бакета изменить его имя будет невозможно.     

    - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

        - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
        - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
    
    - `<КОД_РЕГИОНА>` — код региона аккаунта, например `ru-msk` для региона Москва. Доступные значения приведены в [описании API сервиса VK Object Storage](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth).

    Команда `create_bucket` подробно описана в [официальной документации к библиотеке boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.create_bucket).

</tabpanel>
</tabs>
