# Бакеттегі нысандарды басқару {params[number=1;position=prefix;anchor=s3-instructions-manage-object]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Нысандар тізімін қарау {params[number=1.1;position=prefix;anchor=s3-instructions-manage-object-list]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз. Бакеттегі нысандар тізімі ашылады.
1. (Қалауыңыз бойынша) Тізімді нысан атауы бойынша сұрыптаңыз, ол үшін тиісті баған тақырыбындағы көрсеткілерді пайдаланыңыз.

   - Өсу ретімен сұрыптау тәртібі: `A`–`Z` / `a`–`z` / `A`–`Я` / `а`–`я` / ASCII мәндерінің өсу реті бойынша арнайы таңбалар / `0`–`9`.
   - Кему ретімен сұрыптау тәртібі: `9`–`0` / ASCII мәндерінің кему реті бойынша арнайы таңбалар / `я`–`а` / `Я`–`А` / `z`–`a` / `Z`–`A`.

   <warn>

   
   Сұрыптау тізімнің бүкілін емес, тек экранға шығарылған бөлігін ғана қамтиды.
   

   </warn>

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3 ls s3://<ИМЯ_БАКЕТА>/<ПУТЬ>/ --recursive --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — мақсатты бакеттің атауы.
   - `<ПУТЬ>` — каталогқа дейінгі жол. Белгілі бір каталогта орналасқан нысандар тізімін шығару үшін жолды көрсетіңіз. Мысалы: сізде тек белгілі бір каталогта орналасқан нысандарға қол жеткізу мүмкіндігі бар болса.
   - `--recursive` — пайдаланған кезде команда бакетте немесе көрсетілген каталогта орналасқан барлық нысандарға орындалатын параметр.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

  <details>
  <summary>Нысандар тізімін қарау командасының мысалы</summary>


  Команда мысалы:

  ```console
  aws s3 ls s3://my-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
  ```

  Жауап мысалы:

  ```console
                                PRE folder/
  2023-09-27 11:45:05     421326 picture-1.jpg
  2023-09-27 11:47:37       2713 picture-2.png
  2023-09-27 11:48:37       2662 picture-3.png
  2023-09-27 10:31:02      48314 picture-4.png
  2023-09-27 11:48:56        361 delete-picture.png
  ```

  
  </details>

Нысандар тізімін қарау командасының қолжетімді параметрлерінің сипаттамасы — [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html).

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Go үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және баптаңыз.
1. Бұрын жасалмаған болса, VK Object Storage үшін [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе баптау файлына қосыңыз.
1. Өз жобаңызға кодты қосыңыз:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
   )

   const vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"

   const defaultRegion = "ru-msk"

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   bucket := "gobucket"
	   // получение списка объектов в бакете
	   result, err := svc.ListObjectsV2(&s3.ListObjectsV2Input{
		   Bucket: aws.String(bucket),
	   })
	   if err != nil {
		   log.Fatalf("Unable to list items in bucket %q, %v", bucket, err)
	   } else {
         // итерирование по объектам
		   for _, item := range result.Contents {
			log.Printf("Object: %s, size: %d\n", aws.StringValue(item.Key), aws.Int64Value(item.Size))
		   }
	   }
   }
   ```
   `vkCloudHotboxEndpoint` және `defaultRegion` айнымалыларының мәндері аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   - `defaultRegion`:

      - `ru-msk` — Мәскеу өңірі үшін;
      - `kz-ast` — Қазақстан өңірі үшін.
   

   `ListObjectsV2` командасы [aws-sdk-go кітапханасының ресми құжаттамасында](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.ListObjectsV2) толық сипатталған.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Python үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және баптаңыз.
1. Бұрын жасалмаған болса, VK Object Storage үшін [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе баптау файлына қосыңыз.
1. Өз жобаңызға кодты қосыңыз:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3',endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   test_bucket_name = 'boto3-test-bucket-name'

   for key in s3_client.list_objects(Bucket=test_bucket_name) ['Contents']:
   print(key['Key'])
   ```
   `endpoint_url` айнымалысының мәні аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   

   `list_object` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.list_objects) толық сипатталған.

</tabpanel>
</tabs>

## Нысандар нұсқаларын қарау {params[number=1.2;position=prefix;anchor=s3-instructions-manage-object-list-versions]}

Бакет үшін [нұсқаларды басқару](../../../concepts/versioning#s3-concepts-versioning) қосылған болса, [өшіру маркерлерін](../../../concepts/versioning#s3-concepts-versioning-delete-marker) қоса алғанда, нысандардың барлық нұсқаларын қарауыңызға болады.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. **Нысандар нұсқаларын көрсету** опциясын қосыңыз.

   Нысандар тізімінде нысандардың барлық нұсқалары пайда болады, ал **Нұсқа ID** бағанында оның [идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id) көрсетіледі.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api list-object-versions \
      --bucket <ИМЯ_БАКЕТА> \
      --prefix <ПУТЬ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нысандардың нұсқаларын қарау қажет бакеттің атауы.
   - (Қалауыңыз бойынша) `--prefix` — нысандарды сүзгілеу қажет кілт префиксі. Мысалы: `image/`, `pre/`, `image/photo`.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мен жауаптың мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api list-object-versions \
      --bucket my-bucket \
      --prefix folder/ \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```json
   {
       "Versions": [
           {
               "ETag": "\"ab5083fd8cd77246da821f42f90a5761\"",
               "Size": 13204976,
               "StorageClass": "STANDARD",
               "Key": "folder/my-object.exe",
               "VersionId": "e6JxeTPO0MDl2VZOaWDHmveXbxxIkGic",
               "IsLatest": true,
               "LastModified": "2023-10-05T14:38:16+00:00"
           },
           {
               "ETag": "\"1efbf0a935e6f74ba1ca884a53194b46\"",
               "Size": 12984512,
               "StorageClass": "STANDARD",
               "Key": "folder/my-object.exe",
               "VersionId": "QUpfdndhfd8438MNFDNvssklpaTBGxxE",
               "IsLatest": false,
               "LastModified": "2023-09-27T11:48:56+00:00"
           }
       ],
       "DeleteMarkers": []
   }
   ```

   
   </details>

`list-object-versions` командасының барлық параметрлерінің сипаттамасы [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/list-object-versions.html) қолжетімді.

</tabpanel>
</tabs>

## Нысан қасиеттерін қарау {params[number=1.3;position=prefix;anchor=s3-instructions-manage-object-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. Нысан атауын басыңыз. Оның қасиеттері беті ашылады:

   - **Атауы** — нысанның атауы.
   - **Өлшемі** — нысанның өлшемі.
   - **Нысан иесі** — нысан тиесілі [жобаның идентификаторы](../../../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view).
   - **Шифрлау** — нысанды [шифрлау](../../../concepts/encryption#s3-concepts-encryption) режимі: SSE-S3 немесе SSE-C. Нысан шифрланған болса көрсетіледі.
   - **Сақтау класы** — [нысанның сақтау класы](../../../concepts/about#s3-concepts-about-storage-class).
   - **Жасалған күні** — нысанның бакетке қосылған күні мен уақыты.
   - **Өзгертілген күні** — нысанның соңғы өзгертілген күні мен уақыты.
   - **Нысанға сілтеме** — нысанды жүктеу сілтемесі. Сілтемені оның оң жағындағы ![Копировать](assets/copy-icon.svg "inline") белгішесін басу арқылы көшіруге болады.
   - **ETag** — [құрамдас жүктеу](../../../concepts/features#s3-concepts-features-object-uploading)} кезінде оның тұтастығын тексеру үшін пайдаланылатын нысанның бақылау сомасы. Бақылау сомасын оның оң жағындағы ![Копировать](assets/copy-icon.svg "inline") белгішесін басу арқылы көшіруге болады.
   - **Файлға қол жеткізу** — нысанға тағайындалған [қол жеткізуді басқару тізімі (ACL)](../../../concepts/access/s3-acl#s3-concepts-acl).

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольде [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз немесе SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объект шифрланбаған болса немесе [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрланған болса, команданы пайдаланыңыз: сұрауда кілтті көрсету қажет емес.

   ```console
   aws s3api head-object \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --version-id <ID_ВЕРСИИ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нысан орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — нысанға дейінгі жолды қоса алғанда, нысанның толық атауы.
   - (Қалауыңыз бойынша) `<ID_ВЕРСИИ>` — [нұсқаларды басқаруы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі нысанның [нұсқаның идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа пайдаланылады.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрланған болса, команданы пайдаланыңыз: сұрауда оны шифрлау үшін қолданылған кілтті көрсету қажет.

   ```console
   aws s3api head-object \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --version-id <ID_ВЕРСИИ> \
      --endpoint-url <ENDPOINT_URL> \
      --sse-customer-algorithm AES256 \
      --sse-customer-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нысан орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — нысанға дейінгі жолды қоса алғанда, нысанның толық атауы.
   - (Қалауыңыз бойынша) `<ID_ВЕРСИИ>` — [нұсқаларды басқаруы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі нысанның [нұсқаның идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа пайдаланылады.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     
   - `--sse-customer-algorithm AES256` — қасиеттерін алу қажет объекттің [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-customer-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.
   - `--sse-customer-key fileb://<ФАЙЛ_КЛЮЧА>` — объектті шифрлау үшін қолданылған шифрлау кілті. `<ФАЙЛ_КЛЮЧА>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Команда мен жауаптың мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api head-object \
      --bucket my-bucket \
      --key folder/my-object.exe \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```json
   {
     "LastModified": "2023-10-05T14:38:16+00:00",
     "ContentLength": 13204976,
     "ETag": "\"ab5083fd8cd77246da821f42f90a5761\"",
     "VersionId": "e6JxeTPO0MDl2VZOaWDHmveXbxxIkGic",
     "ContentType": "application/x-msdownload",
     "Metadata": {}
   }
   ```

   
   </details>

`head-object` командасының барлық параметрлерінің сипаттамасы [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/head-object.html) қолжетімді.

</tabpanel>
</tabs>

## Объектті жүктеп алу {params[number=1.4;position=prefix;anchor=s3-instructions-manage-object-download]}

<warn>


[SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрланған объектті тек AWS CLI және API арқылы жүктеп алуға болады.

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


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. Келесі әрекеттердің бірін орындаңыз:

   - Флажок арқылы объектіні таңдап, **Жүктеп алу** түймесін басыңыз.
   - Объект үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Файлды жүктеп алу** тармағын таңдаңыз.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз.
1. Консоль ашып, объектіні жүктеп алу қажет каталогке өтіңіз.
1. [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз немесе SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объект шифрланбаған болса немесе [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрланған болса, команданы пайдаланыңыз: сұрауда кілтті көрсету қажет емес.

   ```console
   aws s3api get-object \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --version-id <ID_ВЕРСИИ> \
     <ИМЯ_ФАЙЛА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — объектінің атауы және оған дейінгі жол, каталогтар болса, оларды қоса.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — версиялауы бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ИМЯ_ФАЙЛА>` — жүктеп алынған файлға берілетін атау.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрланған болса, команданы пайдаланыңыз: сұрауда оны шифрлау үшін қолданылған кілтті көрсету қажет.

   ```console
   aws s3api get-object \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --version-id <ID_ВЕРСИИ> \
     <ИМЯ_ФАЙЛА> \
     --endpoint-url <ENDPOINT_URL> \
     --sse-customer-algorithm AES256 \
     --sse-customer-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — объектінің атауы және оған дейінгі жол, каталогтар болса, оларды қоса.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — версиялауы бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ИМЯ_ФАЙЛА>` — жүктеп алынған файлға берілетін атау.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     
   - `--sse-customer-algorithm AES256` — жүктеп алу қажет объекттің [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-customer-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-customer-key fileb://<ФАЙЛ_КЛЮЧА>` — объектті шифрлау үшін қолданылған шифрлау кілті. `<ФАЙЛ_КЛЮЧА>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Объектті жүктеп алу командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api get-object \
      --bucket my-bucket \
      --key folder/my-object.exe \
        uploaded-file.exe \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```json
   {
     "LastModified": "2023-10-05T14:38:16+00:00",
     "ContentLength": 13204976,
     "ETag": "\"ab5083fd8cd77246da821f42f90a5761\"",
     "ContentType": "application/x-msdownload",
     "Metadata": {}
     }
   ```
   
   </details>

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Go үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатып, баптаңыз.
1. Бұрын жасалмаған болса, VK Object Storage үшін [қосылу деректерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе конфигурациялық файлға қосыңыз.
1. Өз жобаңызға кодты қосыңыз:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
	   "strings"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion         = "ru-msk"
   )

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   bucket := "gobucket"
	   key := "test_string.txt"

	   // Извлечение объекта из бакета
	   if result, err := svc.GetObject(&s3.GetObjectInput{
		   Bucket: aws.String(bucket),
		   Key:    aws.String(key),
	   }); err != nil {
		   log.Fatalf("Unable to get object %q from bucket %q, %v\n", key, bucket, err)
	   } else {
		   data := make([]byte, *result.ContentLength)
		   result.Body.Read(data)
		   log.Printf("File with data %q downloaded from bucket %q", data, bucket)
	   }
   }

   ```
   `vkCloudHotboxEndpoint` және `defaultRegion` айнымалыларының мәндері аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   - `defaultRegion`:

      - `ru-msk` — Мәскеу өңірі үшін;
      - `kz-ast` — Қазақстан өңірі үшін.
   

   `GetObject` командасы [aws-sdk-go кітапханасының ресми құжаттамасында](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.GetObject) толық сипатталған.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Python үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатып, баптаңыз.
1. Бұрын жасалмаған болса, VK Object Storage үшін [қосылу деректерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе конфигурациялық файлға қосыңыз.
1. Өз жобаңызға кодты қосыңыз:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   response = s3_client.get_object(Bucket='boto3-bucket-name-test', Key='object_name.txt')
   print(response)
   print(response['Body'].read())
   ```
   `endpoint_url` айнымалысының мәні аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   

   `get_object` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.get_objects) толық сипатталған.

</tabpanel>
</tabs>

## Объектке қолжетімділік деңгейін өзгерту {params[number=1.5;position=prefix;anchor=s3-instructions-manage-object-access]}

Бакетке жүктелген объектілер әдепкі бойынша `private` қолжетімділік деңгейіне ие, яғни оларды тек келесі жағдайларда жүктеп алуға болады:

- VK Cloud жеке кабинетінде;
- бакетке немесе аккаунтқа [қолжетімділік кілттері](../../../concepts/access/account-and-keys#s3-concepts-account-and-keys) болса, CLI, API, SDK және файлдық менеджерлер арқылы.

Объектті үшінші тарап пайдаланушыларына қолжетімді ету үшін оның қолжетімділік деңгейін өзгертуге болады. Қолжетімділік деңгейлері [стандартты ACL-ге](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set) сәйкес келеді. Әдепкі бойынша келесі деңгейлерді орнатуға болады:

- `private` — [бакетке немесе аккаунтқа қолжетімділік кілттері](../../../concepts/access/account-and-keys#s3-concepts-account-and-keys) болған жағдайда толық құқықтар, қалғандарға объект қолжетімсіз;
- `public-read` — кілттер болған жағдайда толық құқықтар, VK Object Storage қалған пайдаланушыларына және үшінші тарап пайдаланушыларына объект тек оқу үшін қолжетімді;
- `authenticated-read` — кілттер болған жағдайда толық құқықтар, VK Object Storage қалған пайдаланушыларына объект тек оқу үшін қолжетімді, үшінші тарап пайдаланушыларына объект қолжетімсіз.

Объектке қолжетімділік деңгейін өзгерту үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. Келесі әрекеттердің бірін орындаңыз:

   - Объекттерді немесе каталогтарды флажоктар арқылы таңдап, **Қолжетімділік** түймесін басыңыз.
   - Объект үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Файлға қолжетімділік** тармағын таңдаңыз.
   - Каталог үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Қалтадағы файлдарға қолжетімділік** тармағын таңдаңыз.

1. **ACL баптау** өрісінде қолжетімділік баптауын таңдап, **Өзгерістерді сақтау** басыңыз. `public-read` немесе `authenticated-read` таңдалған жағдайда өзгерістер сақталғаннан кейін объектке қолжетімділік сілтемесі пайда болады.
1. Сілтемені көшіріп, қолжетімділікті баптау терезесін жабыңыз.
1. Объектке тікелей қолжетімділік үшін сілтемені пайдаланушыларға жіберіңіз немесе үшінші тарап ресурсында орналастырыңыз.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз.
1. Консольда қолжетімділік деңгейін өзгерту командасын орындаңыз:

   <tabs>
   <tablist>
   <tab>Бір объектке</tab>
   <tab>Бакеттегі немесе оның каталогындағы барлық объектілерге</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api put-object-acl \
      --acl <НАСТРОЙКА_ACL> \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<НАСТРОЙКА_ACL>` — ACL қолжетімділік деңгейі. Көрсетілген қолжетімділік деңгейі жобада бапталмаған болса, объектке `private` қолжетімділік деңгейі беріледі.
   - `<ИМЯ_БАКЕТА>` — қажетті объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — объектінің толық атауы, оған дейінгі жолды қоса.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Объектке қолжетімділікті баптау командасының мысалы</summary>


   ```console
   aws s3api put-object-acl \
      --acl public-read \
      --bucket my-bucket \
      --key picture.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   
   </details>

   Объекттің ACL-ін өзгерту операциясының толық сипаттамасы [AWS CLI ресми құжаттамасында](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object-acl.html) қолжетімді.

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3 cp s3://<ИМЯ_БАКЕТА>/<ПУТЬ>  s3://<ИМЯ_БАКЕТА>/<ПУТЬ> \
      --acl <НАСТРОЙКА_ACL> \
      --recursive \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — объектілеріне қолжетімділікті өзгерту қажет бакеттің атауы.
   - `<ПУТЬ>` — объектілеріне қолжетімділікті өзгерту қажет каталогқа дейінгі жол.
   - `<НАСТРОЙКА_ACL>` — ACL қолжетімділік деңгейі. Көрсетілген қолжетімділік деңгейі жобада бапталмаған болса, объектке `private` қолжетімділік деңгейі беріледі.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   Объекттердің модификациялау уақыты жаңартылады. Объекттердің өмірлік циклін (lifecycle) басқару кезінде және шартты сұрауларды (`if-modified-since`) қолданғанда мұны ескеріңіз.

   <details>
   <summary>Объектке қолжетімділікті баптау командасының мысалы</summary>


  ```console
  aws s3 cp s3://my-bucket s3://my-bucket \
    --acl public-read \
    --recursive \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
  ```

  
   </details>

  
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Объекттерді көшіру {params[number=1.6;position=prefix;anchor=s3-instructions-manage-object-copy]}

Нұсқаулық бір бакеттің ішінде немесе бір жобаның бакеттері арасында объекттерді көшіруге арналған.

Көшіру операциясы тек құрама емес объекттерге орындалады, сондықтан көшірілетін объекттің максималды өлшемі 32 ГБ-пен шектелген.

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>



1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.

1. Консольде [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объект көшірмесін шифрлау қажет болмаса, команданы пайдаланыңыз. Көшірме тек мақсатты бакет үшін әдепкі SSE-S3 шифрлауы [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болғанда ғана шифрланады.

   ```console
   aws s3 cp --recursive s3://<ҚАЗНА_ДЕРЕККӨЗ>/<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ> s3://<ҚАЗНА_ҚАБЫЛДАҒЫШ>/<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ> \
      --endpoint-url <ENDPOINT_URL> \
      --sse-c-copy-source AES256 \
      --sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `--recursive` — пайдаланылған кезде команда бакетте немесе көрсетілген каталогта орналасқан барлық объекттерге орындалатын параметр.
   - `<ҚАЗНА_ДЕРЕККӨЗ>` — объект көшірілетін бакеттің атауы.
   - `<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ>` — көшірілетін объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ҚАЗНА_ҚАБЫЛДАҒЫШ>` — объект көшірілетін бакеттің атауы. Егер атаулар сәйкес келсе, объект сол бакетке көшіріледі.
   - `<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ>` — объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   - (Қалауыңыз бойынша) `--sse-c-copy-source AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-c-copy-source-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілттерін VK Object Storage басқарады, сондықтан кілтті көрсету қажет емес.

   ```console
   aws s3 cp --recursive s3://<ҚАЗНА_ДЕРЕККӨЗ>/<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ> s3://<ҚАЗНА_ҚАБЫЛДАҒЫШ>/<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ> \
      --endpoint-url <ENDPOINT_URL> \
      --sse AES256 \
      --sse-c-copy-source AES256 \
      --sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `--recursive` — пайдаланылған кезде команда бакетте немесе көрсетілген каталогта орналасқан барлық объекттерге орындалатын параметр.
   - `<ҚАЗНА_ДЕРЕККӨЗ>` — объект көшірілетін бакеттің атауы.
   - `<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ>` — көшірілетін объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ҚАЗНА_ҚАБЫЛДАҒЫШ>` — объект көшірілетін бакеттің атауы. Егер атаулар сәйкес келсе, объект сол бакетке көшіріледі.
   - `<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ>` — объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     
   - `--sse AES256` — көшірмені [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлау режимін көрсетеді: көшірме VK Object Storage басқаратын кілттермен шифрланады. Мақсатты бакет үшін әдепкі шифрлау [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болса, параметр қажет емес.
   - (Қалауыңыз бойынша) `--sse-c-copy-source AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-c-copy-source-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілтін өзіңіз жасап, өзіңіз сақтауыңыз керек.

   ```console
   aws s3 cp --recursive s3://<ҚАЗНА_ДЕРЕККӨЗ>/<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ> s3://<ҚАЗНА_ҚАБЫЛДАҒЫШ>/<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ> \
      --endpoint-url <ENDPOINT_URL> \
      --sse-c AES256 \
      --sse-c-key fileb://<КІЛТ_ФАЙЛЫ> \
      --sse-c-copy-source AES256 \
      --sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `--recursive` — пайдаланылған кезде команда бакетте немесе көрсетілген каталогта орналасқан барлық объекттерге орындалатын параметр.
   - `<ҚАЗНА_ДЕРЕККӨЗ>` — объект көшірілетін бакеттің атауы.
   - `<ОБЪЕКТ_ДЕРЕККӨЗ_КІЛТІ>` — көшірілетін объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ҚАЗНА_ҚАБЫЛДАҒЫШ>` — объект көшірілетін бакеттің атауы. Егер атаулар сәйкес келсе, объект сол бакетке көшіріледі.
   - `<ОБЪЕКТ_ҚАБЫЛДАҒЫШ_КІЛТІ>` — объекттің немесе объекттер көшірілетін каталогтың толық атауы, соның ішінде оған дейінгі жол.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   - `--sse-c AES256` — көшірмені [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді: көшірме сіз сұрауда беретін кілтпен шифрланады. `--sse-c-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-c-key fileb://<КІЛТ_ФАЙЛЫ>` — SSE-C үшін көшірмені шифрлау кілті. `<КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.
   - (Қалауыңыз бойынша) `--sse-c-copy-source AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-c-copy-source-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--sse-c-copy-source-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Бір объектті басқа бакетке көшіру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 cp s3://my-bucket/my-picture.png s3://my-another-bucket/my-picture.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   copy: s3://my-bucket/my-picture.png to s3://my-another-bucket/my-picture.png
   ```

   
   </details>

   <details>
   <summary>Бакеттің барлық объекттерін басқа бакетке көшіру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 cp --recursive s3://my-bucket s3://my-another-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   copy: s3://my-bucket/video.mp4 to s3://my-another-bucket/video.mp4
   copy: s3://my-bucket/pre/scheme.svg to s3://my-another-bucket/pre/scheme.svg
   copy: s3://my-bucket/picture.png to s3://my-another-bucket/picture.png
   copy: s3://my-bucket/example.txt to s3://my-another-bucket/example.txt
   ```

   
   </details>

Объекттерді көшіру командасының қолжетімді параметрлерінің сипаттамасы — [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/cp.html).

</tabpanel>
<tabpanel>



1. Go үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Бұрын жасалмаса, VK Object Storage қызметінің [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе баптау файлына қосыңыз.
1. Өз жобаңызға код қосыңыз:

   ```go
   package main

   import (
	   "fmt"
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
	   "strings"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion         = "ru-msk"
   )

   func main() {
	   // Сессия жасау
	   sess, _ := session.NewSession()

	   // VK Object Storage қызметіне қосылу
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   // Объектті бір бакеттен екіншісіне көшіру

	   sourceBucket := "gobucket"
	   sourceKey := "test_string.txt"
	   destBucket := "gobucket2"
	   destKey := "test_string.txt"

	   if _, err := svc.CopyObject(&s3.CopyObjectInput{
		   Bucket:     aws.String(destBucket),
		   Key:        aws.String(destKey),
		   CopySource: aws.String(fmt.Sprintf("%s/%s", sourceBucket, sourceKey)),
	   }); err != nil {
		   log.Fatalf("Объектті %q ішінен %q ішіне көшіру мүмкін болмады, %v\n", sourceBucket, destBucket, err)
	   } else {
		   fmt.Printf("Объект %q ішінен %q ішіне көшірілді\n", sourceBucket, destBucket)
	   }
   }
   ```
   `vkCloudHotboxEndpoint` және `defaultRegion` айнымалыларының мәндері аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   - `defaultRegion`:

      - `ru-msk` — Мәскеу өңірі үшін;
      - `kz-ast` — Қазақстан өңірі үшін.
   

   `CopyObject` командасы [aws-sdk-go кітапханасының ресми құжаттамасында](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.CopyObjecty) толық сипатталған.

</tabpanel>
<tabpanel>



1. Python үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Бұрын жасалмаса, VK Object Storage қызметінің [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе баптау файлына қосыңыз.
1. Өз жобаңызға код қосыңыз:

   ```python

   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   source_bucket_name = 'boto3-source-bucket-name'
   source_path = 'object_key1.txt'
   target_bucket_name = 'boto3-target-bucket-name'
   target_path = 'backup/copy_object_key1.txt'

   copy_source = {
      'Bucket': source_bucket_name,
      'Key': source_path
   }

   s3_client.copy(copy_source, target_bucket_name, target_path)
   ```
   `endpoint_url` айнымаласының мәні аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   

   `copy` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.copy) толық сипатталған.

</tabpanel>
</tabs>

## Объекттерді тегтермен белгілеу {params[number=1.7;position=prefix;anchor=s3-instructions-manage-object-tagging]}

### Объект тегтерін көру {params[number=1.7.1;position=prefix;anchor=s3-instructions-manage-object-tagging-view]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Объект тегтерін тексеру үшін `get-object-tagging` командасын орындаңыз.

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api get-object-tagging \
      --bucket <ҚАЗНА_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --version-id <НҰСҚА_ID> \
      --endpoint-url=<ENDPOINT_URL>
   ```

   Мұнда:

   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

   Жауап мысалы:

   ```console
   {
       "TagSet": [
           {
               "Key": "key-object1",
               "Value": "value-object1"
           },
           {
               "Key": "key-object2",
               "Value": "value-object2"
           }
       ]
   }
   ```

</tabpanel>
</tabs>

### Объектті тегтерін сақтай отырып көшіру {params[number=1.7.2;position=prefix;anchor=s3-instructions-manage-object-tagging-copy]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Объектті көшіру кезінде тегтерді сақтау үшін `--tagging-directive COPY` опциясымен `copy-object` командасын орындаңыз.

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объект көшірмесін шифрлау қажет болмаса, команданы пайдаланыңыз. Көшірме тек мақсатты бакет үшін әдепкі SSE-S3 шифрлауы [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болғанда ғана шифрланады.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive COPY \
      --endpoint-url <ENDPOINT_URL> \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілттерін VK Object Storage басқарады, сондықтан кілтті көрсету қажет емес.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive COPY \
      --endpoint-url <ENDPOINT_URL> \
      --server-side-encryption AES256 \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     
   - `--server-side-encryption AES256` — көшірмені [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлау режимін көрсетеді: көшірме VK Object Storage басқаратын кілттермен шифрланады. Мақсатты бакет үшін әдепкі шифрлау [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болса, параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілтін өзіңіз жасап, өзіңіз сақтауыңыз керек.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive COPY \
      --endpoint-url <ENDPOINT_URL> \
      --sse-customer-algorithm AES256 \
      --sse-customer-key fileb://<КІЛТ_ФАЙЛЫ> \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - `--sse-customer-algorithm AES256` — көшірмені [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді: көшірме сіз сұрауда беретін кілтпен шифрланады. `--sse-customer-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-customer-key fileb://<КІЛТ_ФАЙЛЫ>` — SSE-C үшін көшірмені шифрлау кілті. `<КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

### Объектті тегтерін ауыстырып көшіру {params[number=1.7.3;position=prefix;anchor=s3-instructions-manage-object-tagging-replace]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Объектті көшіру кезінде тегтерді ауыстыру үшін `--tagging-directive REPLACE` опциясымен `copy-object` командасын орындаңыз.

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объект көшірмесін шифрлау қажет болмаса, команданы пайдаланыңыз. Көшірме тек мақсатты бакет үшін әдепкі SSE-S3 шифрлауы [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болғанда ғана шифрланады.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive REPLACE \
      --tagging "<ТЕГТЕР>" \
      --endpoint-url <ENDPOINT_URL> \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілттерін VK Object Storage басқарады, сондықтан кілтті көрсету қажет емес.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive REPLACE \
      --tagging "<ТЕГТЕР>" \
      --endpoint-url <ENDPOINT_URL> \
      --server-side-encryption AES256 \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - `--server-side-encryption AES256` — көшірмені [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлау режимін көрсетеді: көшірме VK Object Storage басқаратын кілттермен шифрланады. Мақсатты бакет үшін әдепкі шифрлау [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болса, параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект көшірмесін [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілтін өзіңіз жасап, өзіңіз сақтауыңыз керек.

   ```console
   aws s3api copy-object \
      --copy-source <ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>/<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>?versionId=<НҰСҚА_ID> \
      --bucket <МАҚСАТТЫ_ҚАЗНА_АТАУЫ> \
      --key <МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ> \
      --tagging-directive REPLACE \
      --tagging "<ТЕГТЕР>" \
      --endpoint-url <ENDPOINT_URL> \
      --sse-customer-algorithm AES256 \
      --sse-customer-key fileb://<КІЛТ_ФАЙЛЫ> \
      --copy-source-sse-customer-algorithm AES256 \
      --copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ДЕРЕККӨЗ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<ДЕРЕККӨЗ_ОБЪЕКТ_КІЛТІ>` — көшірілетін объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `?versionId=<НҰСҚА_ID>` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<МАҚСАТТЫ_ҚАЗНА_АТАУЫ>` — объект көшірілетін бакеттің атауы.
   - `<МАҚСАТТЫ_ОБЪЕКТ_КІЛТІ>` — объект көшірмесінің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     
   - `--sse-customer-algorithm AES256` — көшірмені [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді: көшірме сіз сұрауда беретін кілтпен шифрланады. `--sse-customer-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-customer-key fileb://<КІЛТ_ФАЙЛЫ>` — SSE-C үшін көшірмені шифрлау кілті. `<КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-algorithm AES256` — бастапқы объект шифрланған болса, [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--copy-source-sse-customer-key` параметрімен бірге көрсету керек. Шифрланбаған бастапқы объект үшін және SSE-S3 үшін параметр қажет емес.
   - (Қалауыңыз бойынша) `--copy-source-sse-customer-key fileb://<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — бастапқы объектті шифрлау кілті. `<ДЕРЕККӨЗ_КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

### Жүктеп салу кезінде тег қосу {params[number=1.7.4;position=prefix;anchor=s3-instructions-manage-object-upload-tagging]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Жаңа объектті жүктеп салған кезде оған тег қосу үшін `--tagging` опциясымен `put-object` командасын орындаңыз.

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Объектті шифрлау қажет болмаса, команданы пайдаланыңыз. Объект тек бакет үшін әдепкі SSE-S3 шифрлауы [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болғанда ғана шифрланады.

   ```console
   aws s3api put-object --endpoint-url <ENDPOINT_URL> --bucket <ҚАЗНА_АТАУЫ> --key <ОБЪЕКТ_КІЛТІ> --body <ФАЙЛ_ЖОЛЫ> --tagging "<ТЕГТЕР>"
   ```

   Мұнда:

   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ФАЙЛ_ЖОЛЫ>` — жергілікті файлға дейінгі жол.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объектті [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілттерін VK Object Storage басқарады, сондықтан кілтті көрсету қажет емес.

   ```console
   aws s3api put-object --endpoint-url <ENDPOINT_URL> --bucket <ҚАЗНА_АТАУЫ> --key <ОБЪЕКТ_КІЛТІ> --body <ФАЙЛ_ЖОЛЫ> --tagging "<ТЕГТЕР>" --server-side-encryption AES256
   ```

   Мұнда:

   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ФАЙЛ_ЖОЛЫ>` — жергілікті файлға дейінгі жол.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.
   - `--server-side-encryption AES256` — объектті [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлау режимін көрсетеді: объект VK Object Storage басқаратын кілттермен шифрланады. Бакет үшін әдепкі шифрлау [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болса, параметр қажет емес.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объектті [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілтін өзіңіз жасап, өзіңіз сақтауыңыз керек.

   ```console
   aws s3api put-object --endpoint-url <ENDPOINT_URL> --bucket <ҚАЗНА_АТАУЫ> --key <ОБЪЕКТ_КІЛТІ> --body <ФАЙЛ_ЖОЛЫ> --tagging "<ТЕГТЕР>" --sse-customer-algorithm AES256 --sse-customer-key fileb://<КІЛТ_ФАЙЛЫ>
   ```

   Мұнда:

   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     
   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол. Атауларды таңдау кезінде [ұсыныстарды](../../../concepts/about#s3-concepts-about-object-key-rules) орындаңыз.
   - `<ФАЙЛ_ЖОЛЫ>` — жергілікті файлға дейінгі жол.
   - `<ТЕГТЕР>` — `<КІЛТ_1>=<МӘН_1>&...<КІЛТ_N>=<МӘН_N>` форматындағы тегтер. Мысалы: `Key1=Value1&Key2=Value2`.
   - `--sse-customer-algorithm AES256` — объектті [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді: объект сіз сұрауда беретін кілтпен шифрланады. `--sse-customer-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-customer-key fileb://<КІЛТ_ФАЙЛЫ>` — SSE-C шифрлау кілті. `<КІЛТ_ФАЙЛЫ>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

### Бар объектке тег қосу {params[number=1.7.5;position=prefix;anchor=s3-instructions-manage-object-existing-tagging]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Бар объектке тег қосу үшін `--tagging` опциясымен және JSON форматындағы кілт/мән жұптарының тізімімен `put-object-tagging` командасын орындаңыз.

<warn>


`put-object-tagging` операциясы бұрын орнатылған болса, объекттің ағымдағы тегтерін қайта жазады. Бар тегтерді сақтау үшін тегтердің ағымдағы баптауын [сұратыңыз](#s3-instructions-manage-object-tagging-view) және оны `put-object-tagging` командасына қосыңыз.

</warn>

<details>
<summary>Тегтер тізімінің құрылымы</summary>


```txt
{
  "TagSet": [
    {
      "Key": "<ТЕГ_КІЛТІ_1>",
      "Value": "<ТЕГ_МӘНІ_1>"
    },
    ...
    {
      "Key": "<ТЕГ_КІЛТІ_N>",
      "Value": "<ТЕГ_МӘНІ_N>"
    }
  ]
}
```
</details>

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде, мысалы, екі тегті орнатыңыз, команданы орындай отырып:

   ```console
   aws s3api put-object-tagging \
      --bucket <ҚАЗНА_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --tagging '{
         "TagSet": [
            {
              "Key": "<ТЕГ_КІЛТІ_1>",
              "Value": "<ТЕГ_МӘНІ_1>"
            },
            {
               "Key": "<ТЕГ_КІЛТІ_2>",
               "Value": "<ТЕГ_МӘНІ_2>"
            }
         ]
      }' \
      --version-id <НҰСҚА_ID> \
      --endpoint-url=<ENDPOINT_URL>
   ```

   Мұнда:

   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол.
   - `<ТЕГ_КІЛТІ_1>`, `<ТЕГ_МӘНІ_1>` және `<ТЕГ_КІЛТІ_2>`, `<ТЕГ_МӘНІ_2>` — объект тегтерінің кілт/мән жұптары.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

</tabpanel>
</tabs>

### Объект тегтерін жою {params[number=1.7.6;position=prefix;anchor=s3-instructions-manage-object-tagging-delete]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Объект тегтерін тексеру үшін `get-object-tagging` командасын орындаңыз.

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api delete-object-tagging \
      --bucket <ҚАЗНА_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --version-id <НҰСҚА_ID> \
      --endpoint-url=<ENDPOINT_URL>
   ```

   Мұнда:

   - `<ҚАЗНА_АТАУЫ>` — жасалған кезде бакетке берілген атау.
   - `<ОБЪЕКТ_КІЛТІ>` — объекттің толық атауы, соның ішінде оған дейінгі жол.
   - (Қалауыңыз бойынша) `<НҰСҚА_ID>` — [нұсқалар басқарылатын](../../../concepts/versioning#s3-concepts-versioning) бакеттегі объекттің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

</tabpanel>
</tabs>

## Нысандарды жою {params[number=1.8;position=prefix;anchor=s3-instructions-manage-object-delete]}

Бұл бөлімде жоюға және қайта жазуға тыйым салынған блоктауы орнатылмаған нысандарды қалай жою керектігі сипатталған. Блоктауды алу және айналып өту туралы — [Нысандарды жоюға блоктау](../object-lock#s3-instructions-object-lock) бөлімінде.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>



Нысандарды жою үшін:


1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. Мына әрекеттердің бірін орындаңыз:

   - Нысандарды немесе директорияларды жалаушалар арқылы таңдап, **Удалить** батырмасын басыңыз.
   - Нысан үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Удалить файл** тармағын таңдаңыз.
   - Директория үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Удалить папку** тармағын таңдаңыз.

1. Жоюды растаңыз.

</tabpanel>
<tabpanel>



1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Консольде командаларды орындаңыз:

   <tabs>
   <tablist>
   <tab>Бір нысанды жою</tab>
   <tab>Бірнеше нысанды жою</tab>
   <tab>Нысан нұсқасын жою</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api delete-object \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --version-id <ID_ВЕРСИИ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нысан орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — нысанның толық атауы, соның ішінде оған дейінгі жол.
   - `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі нысанның [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id).

      <warn>

      
      Егер көрсетілген нұсқа — жалғыз болса, нысан қалпына келтіру мүмкіндігі жоқ түрде, біржола жойылады. Толығырақ — [Нысанды немесе оның нұсқасын жою](../../../concepts/versioning#s3-concepts-versioning-objects-delete) бөлімінде.
      

      </warn>

   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
     

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Қандай файлдар жойылатынын тексеріңіз:

      ```console
      aws s3 rm s3://<ИМЯ_БАКЕТА>/<ПРЕФИКС> --recursive --dryrun --endpoint-url <ENDPOINT_URL>
      ```

   1. Егер жойылатын файлдар тізімі дұрыс болса, жоюды орындаңыз:

      ```console
      aws s3 rm s3://<ИМЯ_БАКЕТА>/<ПРЕФИКС> --recursive --endpoint-url <ENDPOINT_URL>
      ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті нысан орналасқан бакеттің атауы.
   - `<ПРЕФИКС>` — жою қажет барлық нысан кілттерінің жалпы префиксі. Бос префикс көрсетілген жағдайда бакеттегі барлық нысандар жойылады.
   - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
     

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3api delete-object \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --version-id <ID_ВЕРСИИ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нысан орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — нысанның толық атауы, соның ішінде оған дейінгі жол.
   - `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі нысанның [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id).

      <warn>

      
      Егер көрсетілген нұсқа — жалғыз болса, нысан қалпына келтіру мүмкіндігі жоқ түрде, біржола жойылады. Толығырақ — [Нысанды немесе оның нұсқасын жою](../../../concepts/versioning#s3-concepts-versioning-objects-delete) бөлімінде.
      

      </warn>

      Егер нысанның [жою маркері](../../../concepts/versioning#s3-concepts-versioning-delete-marker) болып табылатын нұсқасын көрсетсеңіз, ағымдағы нұсқа алдыңғы нұсқаға айналады.

   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
     

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Бір нысанды жою командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 rm s3://my-bucket/my-picture.png --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   delete: s3://my-bucket/my-picture.png
   ```

   
   </details>

   <details>
   <summary>Бірнеше нысанды жою командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 rm --recursive s3://my-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   delete: s3://my-bucket/video.mp4
   delete: s3://my-bucket/pre/scheme.svg
   delete: s3://my-bucket/picture.png
   delete: s3://my-bucket/example.txt
   ```

   
   </details>

Нысандарды жою командасының қолжетімді параметрлерінің сипаттамасы — [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/rm.html).

</tabpanel>
<tabpanel>



1. [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Go орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Егер бұрын жасалмаса, VK Object Storage қызметіне [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе конфигурациялық файлға қосыңыз.
1. Өз жобаның кодын қосыңыз:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
	   "strings"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion = "ru-msk"
   )

   func main() {
	   // Создание сессии
	   sess, err := session.NewSession()
	   if err != nil {
		   log.Fatalf("Unable to create session, %v", err)
	   }
	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   // Удаление объекта из бакета
      bucket := "gobucket"
	   key := "test_string.txt"

	   if _, err := svc.DeleteObject(&s3.DeleteObjectInput{
		   Bucket: aws.String(bucket),
		   Key:    aws.String(key),
	   }); err != nil {
		   log.Fatalf("Unable to delete object %q from bucket %q, %v\n", key, bucket, err)
	   } else {
		   log.Printf("Object %q deleted from bucket %q\n", key, bucket)
	   }

      // Удаление множества объектов
	   if _, err := svc.DeleteObjects(&s3.DeleteObjectsInput{
		   Bucket: aws.String(bucket),
		   Delete: &s3.Delete{
			   Objects: []*s3.ObjectIdentifier{
				   {
					   Key: aws.String("test_string1.txt"),
				   },
				   {
					   Key: aws.String("test_string2.txt"),
				   },
			   },
		   },
	   }); err != nil {
		   log.Fatalf("Unable to delete objects from bucket %q, %v\n", bucket, err)
	   } else {
		   log.Printf("Objects deleted from bucket %q\n", bucket)
	   }
   }
   ```
   `vkCloudHotboxEndpoint` және `defaultRegion` айнымалыларының мәндері аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.

   - `defaultRegion`:

      - `ru-msk` — Мәскеу аймағы үшін;
      - `kz-ast` — Қазақстан аймағы үшін.
   

   [DeleteObject](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.DeleteObject) және [DeleteObjects](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.DeleteObjects) командалары aws-sdk-go кітапханасының ресми құжаттамасында толық сипатталған.

</tabpanel>
<tabpanel>



1. [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Python орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Егер бұрын жасалмаса, VK Object Storage қызметіне [қосылу деректемелерін](../../../connect/s3-sdk#s3-connect-sdk) орта айнымалыларына немесе конфигурациялық файлға қосыңыз.
1. Өз жобаның кодын қосыңыз:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   test_bucket_name = 'boto3-test-bucket-name'

   #Удаление одного объекта
   s3_client.delete_object(Bucket='boto3-bucket-name-test', Key='object_name.txt',)

   #Удаление множества объектов
   object_to_delete = [{'Key':'objectkey1.txt'}, {'Key':'objectkey2.txt'}]
   s3_client.delete_objects(Bucket=test_bucket_name, Delete={'Objects': object_to_delete})
   ```
   `endpoint_url` айнымаласының мәні аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағының домені;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағының домені.
   

   `delete_objects` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.delete_objects) толық сипатталған.

</tabpanel>
</tabs>

## Жүктелген нысанның бөліктерін жою {params[number=1.9;position=prefix;anchor=s3-instructions-manage-object-parts-delete]}

Егер [құрамдас жүктеу](../../../concepts/features#s3-concepts-features-object-uploading) аяқталмаса, нысан жасалмайды және қолданыла алмайды, бірақ жүктелген бөліктерді сақтау [тарифтеленеді](../../../tariffication#s3-tariffication). Қаражат шығыны болмауы үшін аяқталмайтын құрамдас жүктеулерді жойыңыз.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Сізде аяқталмаған құрамдас жүктеулер бар-жоғын білу үшін:


1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Қажетті бакеттің атауын басып, **Multipart** қойындысына өтіңіз.

</tabpanel>
<tabpanel>



1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса. Шығу форматын JSON немесе YAML етіп орнатыңыз, себебі мәтіндік форматтар құрамдас жүктеу немесе жою командаларын орындағанда танылмайды.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api list-multipart-uploads \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — аяқталмаған жүктеулерді жою қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
     

   <details>
   <summary>Аяқталмаған жүктеулерді көру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api list-multipart-uploads \
      --bucket mybucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```json
   {
      "Uploads": [
      {
         "UploadId": "example5kqtRsMpLxb1eZoHh8y9wmpjgfGA6mgDRRag",
         "Key": "inupload.avi",
         "Initiated": "2023-10-27T11:54:45.984000+00:00",
         "StorageClass": "STANDARD",
         "Owner": {
             "DisplayName": "project",
             "ID": "XXXXrs3jZaLwhimPAbVEiny"
         },
         "Initiator": {
             "ID": "XXXXrs3jZaLwhimPAbVEiny",
             "DisplayName": "project"
         }
      }
      ],
      "RequestCharged": null
   }
   ```

   
   </details>

</tabpanel>
</tabs>

Аяқталмаған жүктеулерді жою үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болған жағдайда жалаушалар арқылы таңдап, бірден бірнеше бөлікті жоюға болады.


1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Қажетті бакеттің атауын басып, **Multipart** қойындысына өтіңіз.
1. Қажетті бөлік үшін мына әрекеттердің бірін орындаңыз:

   - Бөлікті жалауша арқылы таңдап, кестенің үстіндегі **Удалить** батырмасын басыңыз.
   - Жою қажет бөлікті таңдап, оң жақтағы ![Удалить](assets/delete-icon.svg "inline") белгішесін басыңыз.

1. Жоюды растаңыз.

</tabpanel>
<tabpanel>



1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса. Шығу форматын JSON немесе YAML етіп орнатыңыз, себебі мәтіндік форматтар құрамдас жүктеу немесе жою командаларын орындағанда танылмайды.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api abort-multipart-upload \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --upload-id <ID_ЗАГРУЗКИ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — аяқталмаған жүктеулерді жою қажет бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — жеке кабинеттегі **Multipart** қойындысындағы **Название** өрісіндегі мән немесе AWS CLI жауабындағы `Key` параметрінің мәні.
   - `<ID_ЗАГРУЗКИ>` — жеке кабинеттегі **Multipart** қойындысындағы **ID** өрісіндегі мән немесе AWS CLI жауабындағы `UploadId` параметрінің мәні.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [аймағына](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу аймағы үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан аймағы үшін.
     

   Команданы орындау мысалы:

   ```console
   aws s3api abort-multipart-upload \
      --bucket mybucket \
      --key inupload.avi \
      --upload-id \example3K1xj3g1KUb2pKeDAfeT2zP6K74XiyJtceMeXH \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

Нәтижесінде барлық аяқталмаған жүктеулер тоқтатылып, жүктелген бөліктер жойылады.

</tabpanel>
</tabs>