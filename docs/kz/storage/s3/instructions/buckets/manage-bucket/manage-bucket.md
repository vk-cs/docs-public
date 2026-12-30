# Бакетті басқару {params[number=1;position=prefix;anchor=s3-instructions-manage-bucket]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Бакеттер тізімін көру {params[number=1.1;position=prefix;anchor=s3-instructions-manage-bucket-view]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз. Жобадағы бакеттер тізімі ашылады.
1. (Қалауыңыз бойынша) Тізімді бакет аты бойынша сұрыптаңыз, сәйкес бағанның тақырыбындағы жебелерді пайдаланып.

   - Өсу реті бойынша сұрыптау тәртібі: `a`–`z` / `-` / `.` / `0`–`9`.
   - Кему реті бойынша сұрыптау тәртібі: `9`–`0` / `.` / `-` / `z`–`a`.

   <warn>

   
   Сұрыптау тізімнің толық көлеміне емес, тек экранға шығарылған бөлігіне ғана әсер етеді.
   

   </warn>

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консолда команданы орындаңыз:

   ```console
   aws s3 ls --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Бакеттер тізімін көру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 ls --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   2022-12-27 13:55:01 bucket-1
   2024-04-17 12:44:31 bucket-2
   2024-03-11 13:38:27 bucket-3
   2024-03-18 16:00:57 bucket-4
   ```

   
   </details>

Бакеттер тізімін шығару командасының барлық параметрлерінің сипаттамасы [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html) қолжетімді.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Go үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және баптаңыз.
1. Бұрын жасалмаса, VK Object Storage қосылым деректерін [қоршаған орта айнымалыларына](../../../connect/s3-sdk#s3-connect-sdk) немесе баптау файлына қосыңыз.
1. Өз жобаңызға код қосыңыз:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion = "ru-msk"
   )

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   if res, err := svc.ListBuckets(nil); err != nil {
           log.Fatalf("Unable to list buckets, %v", err)
	   } else {
	       for _, b := range res.Buckets {
		       log.Printf("* %s created on %s \n", aws.StringValue(b.Name), aws.TimeValue(b.CreationDate))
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
   

`ListBuckets` командасы [aws-sdk-go кітапханасының ресми құжаттамасында](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.ListBuckets) толық сипатталған.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, Python үшін [SDK](../../../connect/s3-sdk#s3-connect-sdk) орнатыңыз және баптаңыз.
1. Бұрын жасалмаса, VK Object Storage қосылым деректерін [қоршаған орта айнымалыларына](../../../connect/s3-sdk#s3-connect-sdk) немесе баптау файлына қосыңыз.
1. Өз жобаңызға код қосыңыз:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   response = s3_client.list_buckets()
   print(response)

   for key in response['Buckets']:
     print(key['Name'])
   ```
   `endpoint_url` айнымалысының мәні аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   

`list_buckets` командасы [boto3 кітапханасының ресми құжаттамасында](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/list_buckets.html) толық сипатталған.

</tabpanel>
</tabs>

## Бакеттің нұсқаларын басқаруды баптау {params[number=1.2;position=prefix;anchor=s3-instructions-manage-bucket-versioning]}

VK Object Storage бакет нысандарының [нұсқаларын басқаруды](../../../concepts/versioning#s3-concepts-versioning) қосуға мүмкіндік береді, бұл өзгерістер тарихын сақтауға және кездейсоқ жою немесе қайта жазудан қорғануға мүмкіндік береді.

<warn>


Нұсқаларды басқаруды қосқаннан кейін оны өшіру мүмкін емес, тек уақытша тоқтатуға болады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет баптауларына мына тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атын басып, бакет бетінде **Настройки бакета** батырмасын басыңыз.

1. **Нұсқаларды басқару** қойындысына өтіңіз.
1. Қосқыш көмегімен нұсқаларды басқаруды қосыңыз немесе уақытша тоқтатыңыз.

   Нысандарды блоктау қосылған болса, бакеттің нұсқаларын басқаруды тоқтатуға болмайды.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольді ашып, қажетті әрекетті орындаңыз:

   <tabs>
   <tablist>
   <tab>Қосу</tab>
   <tab>Уақытша тоқтату</tab>
   <tab>Күйді білу</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api put-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --versioning-configuration Status=Enabled \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нұсқаларды басқару күйін өзгерту қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Нұсқаларды басқаруды қосу командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api put-bucket-versioning \
      --bucket my-bucket \
      --versioning-configuration Status=Enabled \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3api put-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --versioning-configuration Status=Suspended \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нұсқаларды басқару күйін өзгерту қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Нұсқаларды басқаруды уақытша тоқтату командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api put-bucket-versioning \
      --bucket my-bucket \
      --versioning-configuration Status=Suspended \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3api get-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — нұсқаларды басқару күйін білу қажет бакеттің аты.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мен жауаптың мысалы</summary>


   Команда мысалы:

   ```console
   aws s3api get-bucket-versioning \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```json
   {
       "Status": "Enabled"
   }
   ```

   Бакеттің нұсқаларын басқару ешқашан қосылмаған болса, жауапта `Status` өрісі болмайды.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Домен байланыстыру {params[number=1.3;position=prefix;anchor=s3-instructions-manage-bucket-domain]}

Доменді бакетке байланыстыру бакет нысандарына сіздің доменіңіз арқылы қол жеткізуге, сонымен қатар бакетті сайтыңыздың репозиторийі ретінде пайдалануға мүмкіндік береді.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. Бұрын жасалмаса, кез келген домендік атаулар регистраторында доменді тіркеп алыңыз. Үшінші деңгейдегі және одан жоғары домендерді ғана байланыстыруға болады, мысалы: `mysite.mycompany.ru`, `my.site.mycompany.ru`.


1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет баптауларына мына тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атын басып, бакет бетінде **Настройки бакета** батырмасын басыңыз.

1. **Домен** қойындысына өтіп, ![plus-icon](../../../assets/plus-icon.svg "inline") **Доменді байланыстыру** батырмасын басыңыз.
1. Ашылған терезеде `<ИМЯ_БАКЕТА>.<ENDPOINT_ДОМЕН>` түріндегі CNAME-жазба мәнін көшіріп алыңыз. Жазба мысалы: `mybucket.hb.ru-msk.vkcloud-storage.ru`.
1. Доменіңіздің провайдерінің жеке кабинетына өтіңіз. Доменіңіз үшін кез келген CNAME-жазбаны қосыңыз, жазба мәні ретінде көшірілген мәтінді қойыңыз.
1. Өзгерістер күшіне енгенін күтіңіз. Әдетте бұл 15–20 минутты алады.
1. VK Cloud жеке кабинетына қайта оралыңыз. **Домен** өрісінде доменіңіздің атын көрсетіңіз.

Байланыстыруғаннан кейін бакет `http://<ИМЯ_БАКЕТА>.<ИМЯ_ДОМЕНА>` түріндегі сілтеме арқылы қолжетімді болады, мысалы `http://mybucket.mysite.mycompany.ru`.

</tabpanel>
</tabs>

<warn>


Егер бакет атында нүкте болса, ол тек HTTP хаттамасын пайдаланғанда ғана қолжетімді болады. HTTPS хаттамасын пайдалану үшін SSL-сертификат орнатыңыз.

</warn>


## CDN пайдалану {params[number=1.4;position=prefix;anchor=s3-instructions-manage-bucket-cdn]}



<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. Қажетті бакет орналасқан жобаны таңдаңыз. Егер сізде әлі бакет болмаса, [оны жасаңыз](../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket).
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет баптауларына келесі тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../../../assets/more-icon.svg "inline") түймесін басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атауын басыңыз, содан кейін бакет бетінде **Бакет баптаулары** түймесін басыңыз.


1. **CDN** қойындысына өтіңіз.
1. **Осы бакет үшін CDN пайдалану** опциясын таңдаңыз.

   Бакет CDN-ресурс үшін дереккөз (origin) ретінде әрекет ете алуы үшін, осы бакетке [объектілерді қосу](../../../../../storage/s3/instructions/objects/upload-object#s3-instructions-upload-object) кезінде ACL `public-read` таңдаңыз.


1. Бір немесе бірнеше персонал доменді баптаңыз.

   1. CDN үшін пайдаланылатын домендерді көрсетіңіз. Осы домендер арқылы контент сұралғанда, контент CDN көмегімен жеткізіледі.

      **Персонал домен** өрісінде бір доменді көрсетуге болады. Доменнің толық біліктелген атауын (FQDN) пайдаланыңыз. Оған түбірлік домен атауын қоспаңыз: `cdn.example.com` түріндегі жазба рұқсат етіледі, бірақ `cdn.example.com.` емес.

      Бірнеше доменді көрсету үшін ![plus-icon](../../../../../assets/plus-icon.svg "inline") **Домен қосу** түймесін басыңыз. Қажет емес домендерді олардың жанындағы ![trash-icon](../../../../../assets/trash-icon.svg "inline") белгішесін басу арқылы жоюға болады.



      <warn>

      
      CDN-ресурс жасалғаннан кейін бұл персонал домендерді өзгерту мүмкін болмайды.
      

      </warn>

   1. Көрсетілген домендер үшін CNAME жазбасында көрсету қажет қызметтік домен атауын сақтаңыз.

      Осы ақпарат бар кеңес төменде келтірілген.

   1. Әрбір персонал домен үшін DNS-аймақ баптауларында CNAME жазбасын қосыңыз. Қызметтік домен атауын псевдоним ретінде пайдаланыңыз.

      Егер сіз VK Cloud DNS сервисін пайдалансаңыз, [нұсқаулықты](../../../../../networks/dns/instructions/publicdns/records#dns-records-add) орындаңыз.


      CNAME жазбаларын CDN-ресурс жасалғаннан кейін де қосуға болады.

1. Ашылмалы тізімнен кэштің қажетті өмір сүру уақытын таңдаңыз.

   Бұл параметр келесі HTTP статустары бар жауаптарды берілген уақыт ішінде кэштеуге мүмкіндік береді: [200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200), [201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201), [204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204), [206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206), [301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301), [302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302), [303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303), [304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304), [307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307), [308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308).

   Басқа статустары бар жауаптар кэштелмейді.

   (Міндетті емес) **Кэшлемеу** тармағын таңдау арқылы кэштеуді толық өшіруге болады.

1. **Өзгерістерді сақтау** түймесін басыңыз.
1. Бакет үшін дереккөздер тобы мен CDN-ресурс жасалғанын күтіңіз. Жасалған объектілер жеке кабинеттегі **CDN** бөлімінде қолжетімді болады.
1. Host тақырыбын `<ИМЯ_БАКЕТА>.<ДОМЕН_СЕРВИСА>` форматында [орнатыңыз](../../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-host-header).

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті контенті бар VK Object Storage бакетінің атауы.
   - `<ДОМЕН_СЕРВИСА>` — VK Object Storage сервисінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:
     - `hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

</tabpanel>
</tabs>



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жергілікті каталогты бакетпен синхрондау {params[number=1.5;position=prefix;anchor=s3-instructions-manage-bucket-sync]}

VK Object Storage бакет нысандарын жергілікті каталог файлдарымен синхрондауға мүмкіндік береді. Синхрондау кезінде VK Object Storage файлдың немесе нысанның бар-жоғын, олардың өлшемін және соңғы өзгеру күнін тексереді. Салыстыру команда немесе сұрау орындалған сәтте жүргізіледі. Командаға немесе сұрауға байланысты бакеттің немесе жергілікті каталогтың мазмұны жаңартылады.

### Жергілікті каталогты бакетке сәйкес жаңарту {params[number=1.5.1;position=prefix;anchor=s3-instructions-manage-bucket-sync-local]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консолда бакетпен синхрондау қажет жергілікті каталогқа өтіңіз.
1. Консолда [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз немесе SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Бакеттегі нысандар шифрланбаған болса немесе [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрланған болса, команданы пайдаланыңыз. Сұрауда кілтті көрсету қажет емес.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жергілікті директорияны синхрондау керек бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпоинтінің мекенжайы. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакеттегі нысандар [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрланған болса, команданы пайдаланыңыз. Сұрауда нысандарды шифрлау үшін қолданылған кілтті көрсету қажет.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жергілікті каталогты синхрондау қажет бакеттің аты.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   - `--sse-c AES256` — жүктеп алынатын нысандарды [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді. `--sse-c-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — нысандарды шифрлау үшін қолданылған шифрлау кілті. `<ФАЙЛ_КЛЮЧА>` — ұзындығы 256 бит кілті бар файлға апаратын жол.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Жергілікті каталогты бакетке сәйкес жаңарту командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 sync s3://example-bucket . --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   download: s3://example-bucket/my-object.pdf to .\my-object.pdf
   ```

   
   </details>

</tabpanel>
</tabs>

### Бакетті жергілікті каталогқа сәйкес жаңарту {params[number=1.5.2;position=prefix;anchor=s3-instructions-manage-bucket-sync-bucket]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консолда бакетпен синхрондау қажет жергілікті каталогқа өтіңіз.
1. Консолда [шифрлау режиміне](../../../concepts/encryption#s3-concepts-encryption) байланысты команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Шифрсыз</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Жүктелетін нысандарды шифрлау қажет болмаса, команданы пайдаланыңыз. Нысандар тек бакет үшін әдепкі SSE-S3 шифрлауы [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болғанда ғана шифрланады.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жергілікті каталогты синхрондау қажет бакеттің аты.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Жүктелетін нысандарды [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілттерін VK Object Storage басқарады, сондықтан кілтті көрсету қажет емес.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse AES256
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жергілікті каталогты синхрондау қажет бакеттің аты.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   - `--sse AES256` — жүктелетін нысандарды [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) шифрлау режимін көрсетеді: нысандар VK Object Storage басқаратын кілттермен шифрланады. Бакет үшін әдепкі шифрлау [қосылған](../../buckets/manage-encryption#s3-instructions-manage-encryption) болса, параметр қажет емес.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Жүктелетін нысандарды [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) режимінде шифрлау үшін команданы пайдаланыңыз. Шифрлау кілтін өзіңіз жасап, өзіңіз сақтауыңыз керек.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — жергілікті каталогты синхрондау қажет бакеттің аты.
   - `<ENDPOINT_URL>` — аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
   - `--sse-c AES256` — жүктелетін нысандарды [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) шифрлау режимін көрсетеді: нысандар сіз сұрауда беретін кілтпен шифрланады. `--sse-c-key` параметрімен бірге көрсету керек. SSE-C бар сұраулар тек HTTPS арқылы орындалады, сондықтан `https://` хаттамасы бар эндпоинтті пайдаланыңыз.

     <warn>

     
     Шифрлау кілті VK Object Storage қызметінде сақталмайды. Кілт жоғалса, деректерді қалпына келтіру мүмкін емес.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — SSE-C шифрлау кілті. `<ФАЙЛ_КЛЮЧА>` — ұзындығы 256 бит кілті бар файлға апаратын жол. AWS CLI кілтті Base64 түрінде өзі кодтайды және оның MD5 хешін береді.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Бакетті жергілікті каталогқа сәйкес жаңарту командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 sync . s3://example-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   upload: .\my-file.svg to s3://example-bucket/my-file.svg
   ```

   
   </details>

</tabpanel>
</tabs>

## Бакетті өшіру {params[number=1.6;position=prefix;anchor=s3-instructions-manage-bucket-delete]}


<warn>


Backup сақтау класы бар бакетті өшіруге болмайды. Оның құрамындағы нысандарды резервтік көшірмелеу қызметі арқылы өшіруге болады.

</warn>

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болған жағдайда бірнеше бакетті бірден өшіруге болады, оларды құсбелгілер арқылы таңдау арқылы.


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Өшіру қажет бакеттен бұрын өшілмеген болса, [нысандарды өшіріңіз](../../objects/manage-object#s3-instructions-manage-object-delete).
1. Бакетті келесі тәсілдердің бірімен өшіріңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") түймесін басып, **Өшіру** тармағын таңдаңыз.
   - Бакетті құсбелгі арқылы таңдап, содан кейін ![trash-icon](../../../assets/trash-icon.svg "inline") **Өшіру** түймесін басыңыз.

1. Өшіруді растаңыз.

</tabpanel>
<tabpanel>



1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатылмаған болса, орнатып, баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3 rb s3://<ИМЯ_БАКЕТА> --force --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - (Қалауыңыз бойынша) `force` — бакетті және оның ішіндегі барлық нысандарды өшіреді. Бұл параметрсіз бакет нысандар құрамаса ғана өшеді.
   - `<ENDPOINT_URL>` — VK Object Storage қызметінің домені, аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.

     

   <details>
   <summary>Бакетті және оның ішіндегі барлық нысандарды өшіру командасының мысалы</summary>


   Команда мысалы:

   ```console
   aws s3 rb s3://example-bucket --force --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Жауап мысалы:

   ```console
   delete: s3://example-bucket/images/picture-1.jpg
   delete: s3://example-bucket/images/picture-2.jpg
   delete: s3://example-bucket/input/
   remove_bucket: example-bucket
   ```

   
   </details>

Бакетті өшіру командасының барлық параметрлерінің сипаттамасы [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/rb.html) қолжетімді.

</tabpanel>
</tabs>