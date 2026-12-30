# Бакет құру {params[number=1;position=prefix;anchor=s3-instructions-create-bucket]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Объекттерді сақтау орнына жүктеу үшін алдымен оларды орналастыруға арналған [бакет](../../../concepts/about#s3-concepts-about-bucket) құру қажет.

Бакетті құратын пайдаланушының тіркелгісі бакетке және объектілерге толық қолжетімділік алады. Бакетке кез келген санддағы объектілерді жүктеуге болады.


<warn>


Бакет құру [тарифтенбейді](../../../tariffication). Объекттерді сақтау және жүктеп алу үшін қаражат алынады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).

1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. **Құру** түймесін басыңыз.
1. **Конфигурация** блогында:

    1. [ұсынылатын ережелерге](../../../concepts/about#s3-concepts-about-bucket-naming) сәйкес келетін бакет атауын енгізіңіз.

        Бакет құрылғаннан кейін оның атауын өзгерту мүмкін болмайды.

    1. [сақтау сыныбын](../../../concepts/about#s3-concepts-about-storage-class) таңдаңыз. Бакет құрылғаннан кейін оны [өзгертуге](../../change-storage-class#s3-instructions-change-storage-class) болады.

    1. (Қалауыңыз бойынша) Бакеттегі барлық жаңа объекттер [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде автоматты түрде шифрланатындай етіп, **Шифровать объекты** опциясын қосыңыз. Бакет құрылғаннан кейін шифрлау параметрлерін [өзгертуге](../manage-encryption#s3-instructions-manage-encryption) болады.

1. **Версионирование и блокировка** блогында:

    1. (Қалауыңыз бойынша) Әр объектінің бірнеше [нұсқасын](../../../concepts/versioning#s3-concepts-versioning) сақтау үшін **Версионирование объектов** опциясын қосыңыз. Версиялауды кейін өшіру мүмкін емес, тек тоқтатуға болады.
    1. (Қалауыңыз бойынша) Объекттерді [жоюдан және қайта жазудан қорғау](../../../concepts/objects-lock#s3-concepts-object-lock) үшін **Блокировка объектов** опциясын қосыңыз. Объекттерді блоктауды кейін өшіру мүмкін емес, бірақ конфигурацияны [өзгертуге](../../../instructions/objects/object-lock#s3-instructions-object-lock) болады.

        <info>

        

        [Объекттерді блоктау](../../../concepts/objects-lock#s3-concepts-object-lock) қосылған кезде бакетте [объекттерді версиялау](../../../concepts/versioning#s3-concepts-versioning) автоматты түрде қосылады.

        

        </info>

    1. (Қалауыңыз бойынша) **Блокировать объекты по умолчанию** опциясын қосыңыз және қажетті параметрлерді теңшеңіз:

        - **Қорғау режимі**:

            - `Governance`: оны айналып өту мүмкіндігі бар [басқарылатын блоктау режимі](../../../concepts/objects-lock#s3-concepts-object-lock-governance).
            - `Compliance`: белгіленген мерзім бітпей оны алып тастау мүмкіндігі жоқ [қатаң блоктау режимі](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

        - **Сақтау мерзімі, күн**: блоктау әрекет ететін күндер саны.

    1. Егер бұрын **Блокировка объектов** опциясы қосылған болса, блоктауды қосуды растаңыз.

1. **Создать бакет** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Егер әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және теңшеңіз.
1. Консольді ашып, команданы орындаңыз:

    ```console
    aws s3api create-bucket \
        --bucket <ИМЯ_БАКЕТА> \
        --endpoint-url <ENDPOINT_URL> \
        --region <КОД_РЕГИОНА>
    ```

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — [ұсынылатын ережелерге](../../../concepts/about#s3-concepts-about-bucket-naming) сәйкес келетін бакет атауы.

        Бакет құрылғаннан кейін оның атауын өзгерту мүмкін болмайды.

    - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, тіркелгінің [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
    
    - `<КОД_РЕГИОНА>` — тіркелгінің аймақ коды, мысалы `ru-msk` Мәскеу аймағы үшін. Қолжетімді мәндер [VK Object Storage сервисінің API сипаттамасында](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth) келтірілген.

    Бакет құру командасының мысалы:

    ```console
    aws s3api create-bucket \
        --bucket my-bucket \
        --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
        --region ru-msk
    ```

    Жауаптың мысалы:

    ```json
    {
        "Location": "/my-bucket"
    }  
    ```

</tabpanel>
<tabpanel>



1. Егер әлі орнатылмаған болса, Go үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және теңшеңіз.
1. Өз жобаңызға кодты қосыңыз:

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

    Осы код мысалында `Hotbox` [сақтау сыныбы](../../../concepts/about#s3-concepts-about-storage-class) бар бакет құрылады.

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — [ұсынылатын ережелерге](../../../concepts/about#s3-concepts-about-bucket-naming) сәйкес келетін бакет атауы.

        Бакет құрылғаннан кейін оның атауын өзгерту мүмкін болмайды.     

    - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, тіркелгінің [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
    
    - `<КОД_РЕГИОНА>` — тіркелгінің аймақ коды, мысалы `ru-msk` Мәскеу аймағы үшін. Қолжетімді мәндер [VK Object Storage сервисінің API сипаттамасында](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth) келтірілген.

    `CreateBucket` командасы [aws-sdk-go кітапханасының ресми құжаттамасында](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.CreateBucket) толық сипатталған.

</tabpanel>
<tabpanel>



1. Егер әлі орнатылмаған болса, Python үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және теңшеңіз.
1. Өз жобаңызға кодты қосыңыз:

    ```python
    import boto3
    session = boto3.session.Session()
    s3_client = session.client(
        service_name='s3',
        endpoint_url='<ENDPOINT_URL>',
        region_name="<КОД_РЕГИОНА>"
    )

    test_bucket_name = '<ИМЯ_БАКЕТА>'
    # Бакет құру
    s3_client.create_bucket(Bucket=test_bucket_name)
    ```

    Осы код мысалында `Hotbox` [сақтау сыныбы](../../../concepts/about#s3-concepts-about-storage-class) бар бакет құрылады.

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — [ұсынылатын ережелерге](../../../concepts/about#s3-concepts-about-bucket-naming) сәйкес келетін бакет атауы.

        Бакет құрылғаннан кейін оның атауын өзгерту мүмкін болмайды.     

    - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, тіркелгінің [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
    
    - `<КОД_РЕГИОНА>` — тіркелгінің аймақ коды, мысалы `ru-msk` Мәскеу аймағы үшін. Қолжетімді мәндер [VK Object Storage сервисінің API сипаттамасында](../../../../../tools-for-using-services/api/api-spec/s3-rest-api/intro#api-spec-s3-intro-auth) келтірілген.

    `create_bucket` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.create_bucket) толық сипатталған.

</tabpanel>
</tabs>