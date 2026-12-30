# AWS S3-дан VK Cloud объектілік қоймасына деректерді көшіру {params[number=1;position=prefix;anchor=aws-s3-migration]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage сервисінің көмегімен AWS S3-тан деректерді көшіруге болады, бұл сақтау шығындарын азайтады және жеткізушіге тәуелділіктен (Vendor Lock-in) құтылуды қамтамасыз етеді. Көшіру AWS CLI немесе rclone құралдарымен орындалады, содан кейін деректердің тұтастығын тексеру және қосымшаларды жаңа эндпоинтқа ауыстыру жүзеге асырылады.

Мысал ретінде кейіннен мына деректер қолданылады:

- **Дереккөз:** AWS S3-тағы `my-aws-bucket` бакеті, `us-east-1` аймағы.
- **Мақсат:** VK Object Storage-тағы `my-vk-bucket` бакеті, `ru-msk` аймағы.
- **Дереккөзге арналған AWS CLI профилі:** `aws-source`.
- **Мақсатқа арналған AWS CLI профилі:** `vk-dest`.
- **VK Object Storage эндпоинті:** `https://hb.ru-msk.vkcloud-storage.ru`.

Сынақ мәндерін өзіңіздің нақты деректеріңізбен ауыстырыңыз.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=aws-s3-migration-prepare]}

1. VK Object Storage сервисіне арналған аккаунт жасаңыз, егер бұрын жасалмаса:
   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. Жобаны таңдаңыз.
   1. **Object Storage** → **Аккаунтар** бөліміне өтіңіз.
   1. **Аккаунт қосу** немесе **Қосу** түймесін басыңыз.
   1. Аккаунт атауын енгізіңіз.
   1. **Жасау** түймесін басыңыз.
   1. Ашылған терезеде қол жеткізу кілтінің идентификаторын (**Access Key ID**) және құпия кілтті (**Secret Key**) көшіріп сақтаңыз.

      <warn>

      
      Терезе жабылғаннан кейін құпия кілтті қалпына келтіру мүмкін болмайды. Егер кілт жоғалса, жаңасын жасаңыз.
      

      </warn>

1. [AWS CLI](../../../../tools-for-using-services/cli/aws-cli) орнатылып, жасалған VK Object Storage аккаунтымен жұмыс істеуге бапталғанына көз жеткізіңіз.
1. (Қалауыңыз бойынша) Көшіру үшін AWS CLI орнына rclone қолдануды жоспарласаңыз, [rclone](https://rclone.org/install/) орнатыңыз.

## 1. Көшіру стратегиясын таңдаңыз {params[number=1.2;position=prefix;anchor=aws-s3-migration-strategy]}

Көшірудің екі стратегиясы қолжетімді:

- **Big Bang** — деректерді бір рет өткізумен толық көшіру, содан кейін барлық қосымшаларды жаңа эндпоинтқа ауыстыру. Аз көлемдегі деректер немесе тоқтау уақытына рұқсат етілген жүйелерге жарамды. Көшіру басталғаннан кейін бастапқы бакеттегі өзгерістерді қайта көшіру қажет.
- **Кезең-кезеңмен көшіру (Dual write)** — қосымшалар деректерді екі қоймаға да параллель жазады, ал фондық процесс тарихи деректерді көшіреді. Көшіру аяқталғаннан кейін қосымшалар VK Object Storage-қа ауыстырылады. Тоқтау уақытына рұқсат етілмейтін жүйелер мен үлкен көлемдегі деректерге жарамды.

<info>


Кезең-кезеңмен көшіру кезінде қосымшалар екі қоймаға да бір мезгілде жазуды қолдауы қажет. Егер бұл мүмкін болмаса — Big Bang стратегиясын қолданыңыз.

</info>

Әрі қарай `aws s3 sync` көмегімен Big Bang стратегиясы бойынша көшіру қарастырылады. Кезең-кезеңмен көшіру үшін сол құралды қолданыңыз, бірақ қосымшалар толық ауыстырылғанша синхронизацияны қайта-қайта іске қосыңыз.

## 2. Дереккөз бен мақсат үшін AWS CLI профильдерін баптаңыз {params[number=1.3;position=prefix;anchor=aws-s3-migration-profiles]}

`aws s3 sync` көмегімен көшіру үшін екі AWS CLI профилі қажет: біреуі AWS S3-тан оқуға, екіншісі VK Object Storage-қа жазуға.

1. AWS S3-қа қолжетімділік үшін `aws-source` профилін баптаңыз, егер ол бұрын бапталмаса:

   ```console
   aws configure --profile aws-source
   ```

   Мәндерді енгізіңіз:

   - `AWS Access Key ID` — AWS S3-қа қолжетімділік кілті.
   - `AWS Secret Access Key` — AWS S3 құпия кілті.
   - `Default region name` — AWS S3 аймағы, мысалы `us-east-1`.
   - `Default output format` — `json`.

1. VK Object Storage-қа қолжетімділік үшін `vk-dest` профилін баптаңыз:

   ```console
   aws configure --profile vk-dest
   ```

   Мәндерді енгізіңіз:

   - `AWS Access Key ID` — бұрын сақталған VK Object Storage аккаунтының кілт идентификаторы (**Access Key ID**).
   - `AWS Secret Access Key` — бұрын сақталған VK Object Storage аккаунтының құпия кілті (**Secret Key**).
   - `Default region name` — `ru-msk`.
   - `Default output format` — `json`.

1. Екі қоймаға да қолжетімділікті тексеріңіз:

   ```console
   aws s3 ls --profile aws-source
   aws s3 ls --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest
   ```

   Бірінші команда AWS S3 бакеттерінің тізімін, екіншісі VK Object Storage бакеттерінің тізімін шығаруы қажет.

## 3. VK Cloud-та мақсатты бакетті жасаңыз {params[number=1.4;position=prefix;anchor=aws-s3-migration-create-bucket]}

[Бакетті жасаңыз](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) — `my-vk-bucket` VK Object Storage-та жеке кабинет арқылы немесе AWS CLI көмегімен:

```console
aws s3api create-bucket \
    --bucket my-vk-bucket \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
    --region ru-msk \
    --profile vk-dest
```

<warn>


Бакет жасалғаннан кейін оның атауын өзгерту мүмкін болмайды.

</warn>

## 4. Деректерді көшіруді орындаңыз {params[number=1.5;position=prefix;anchor=aws-s3-migration-sync]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>rclone</tab>
</tablist>
<tabpanel>



`aws s3 sync` командасы объектілерді бастапқы бакеттен мақсатты бакетке көшіреді, ETag және өлшемі сәйкес келетін бұрын көшірілген файлдарды өткізіп жібереді.

1. Синхронизацияны орындаңыз:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```

   Мұнда:

   - `s3://my-aws-bucket` — AWS S3-тың бастапқы бакеті.
   - `s3://my-vk-bucket` — VK Object Storage-тың мақсатты бакеті.
   - `--source-region us-east-1` — дереккөз аймағы.
   - `--region ru-msk` — мақсат аймағы.
   - `--endpoint-url` — VK Object Storage эндпоинті.
   - `--profile vk-dest` — VK Object Storage-қа қолжетімділік кілттері бар профиль.

   <info>

   
   `aws s3 sync` командасы екі бакетке де қолжетімділік үшін `vk-dest` профилін қолданады. AWS S3-тан оқу үшін `--profile` көрсетілмесе, әдепкі профиль қолданылады. Егер AWS S3 үшін бөлек профиль қажет болса, алдымен деректерді жергілікті түрде көшіріңіз немесе rclone қолданыңыз.
   

   </info>

1. Синхронизацияның аяқталуын күтіңіз. Үлкен көлемдегі деректер үшін процесс айтарлықтай уақыт алуы мүмкін.

</tabpanel>
<tabpanel>



1. rclone баптаңыз, конфигурация файлын жасап немесе өңдеп:

   ```console
   rclone config
   ```

1. Екі remote қосыңыз: AWS S3 үшін `aws-source` және VK Object Storage үшін `vk-dest`. Конфигурация мысалы:

   ```ini
   [aws-source]
   type = s3
   provider = AWS
   access_key_id = <AWS_ACCESS_KEY>
   secret_access_key = <AWS_SECRET_KEY>
   region = us-east-1

   [vk-dest]
   type = s3
   provider = Other
   access_key_id = <VK_ACCESS_KEY>
   secret_access_key = <VK_SECRET_KEY>
   endpoint = https://hb.ru-msk.vkcloud-storage.ru
   region = ru-msk
   ```

   Мұнда `<AWS_ACCESS_KEY>`, `<AWS_SECRET_KEY>` — AWS S3-қа қолжетімділік кілттері, `<VK_ACCESS_KEY>`, `<VK_SECRET_KEY>` — VK Object Storage-қа қолжетімділік кілттері.

1. Көшіруді орындаңыз:

   ```console
   rclone copy aws-source:my-aws-bucket vk-dest:my-vk-bucket --progress
   ```

1. Көшірудің аяқталуын күтіңіз.

</tabpanel>
</tabs>

## 5. Көшірілген деректердің тұтастығын тексеріңіз {params[number=1.6;position=prefix;anchor=aws-s3-migration-validate]}

Көшіру аяқталғаннан кейін барлық объектілер дұрыс көшірілгеніне көз жеткізіңіз.

1. Бастапқы және мақсатты бакеттердегі объектілер санын салыстырыңыз:

   ```console
   aws s3api list-objects-v2 --bucket my-aws-bucket --profile aws-source --query "KeyCount" --output text
   aws s3api list-objects-v2 --bucket my-vk-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest --query "KeyCount" --output text
   ```

   Мәндер сәйкес келуі қажет.

1. Объектілердің ETag (checksum) мәндерін салыстырыңыз. Екі бакеттен де объектілер тізімін алыңыз:

   ```console
   aws s3api list-objects-v2 --bucket my-aws-bucket --profile aws-source --query "Contents[*].[Key,ETag,Size]" --output text > aws-objects.txt
   aws s3api list-objects-v2 --bucket my-vk-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest --query "Contents[*].[Key,ETag,Size]" --output text > vk-objects.txt
   ```

1. Алынған файлдарды салыстырыңыз:

   ```console
   diff aws-objects.txt vk-objects.txt
   ```

   Егер шығу бос болса — барлық объектілер дұрыс көшірілген. Егер айырмашылықтар болса, синхронизацияны қайталап орындаңыз:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```

   <warn>

   
   Құрама жүктеумен (multipart upload) жүктелген объектілердің ETag мәні AWS S3 пен VK Object Storage арасында өзгеше болуы мүмкін. Мұндай объектілер үшін объектінің өлшемін және кілтін салыстырыңыз, ал тұтастықты толық тексеру үшін жүкті алып, бақылау сомасын жергілікті түрде есептеуді қолданыңыз.
   

   </warn>

## 6. Қосымшаларды жаңа эндпоинтқа ауыстырыңыз {params[number=1.7;position=prefix;anchor=aws-s3-migration-switch]}

1. VK Object Storage эндпоинтын қолдану үшін қосымшалардың конфигурациясын жаңартыңыз:

   - **Endpoint URL:** `https://hb.ru-msk.vkcloud-storage.ru`
   - **Region:** `ru-msk`
   - **Access Key ID** және **Secret Key** — VK Object Storage аккаунтының кілттері.
   - **Bucket name:** `my-vk-bucket`

1. Егер қосымшалар бакетке домен атауы арқылы қол жеткізсе, DNS-жазбаларды жаңартыңыз. Публикті объектілер үшін `https://<БАКЕТ_АТАУЫ>.hb.ru-msk.vkcloud-storage.ru/<ОБЪЕКТ_КІЛТІ>` форматындағы URL қолданыңыз.

1. Егер Dual write стратегиясы қолданылса, қосымшалардың VK Object Storage-пен дұрыс жұмыс істеуі расталғаннан кейін AWS S3-қа жазуды тоқтатыңыз.

1. Негізгі көшіруден кейін өзгертілген объектілерді көшіру үшін соңғы синхронизацияны орындаңыз:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```

## Қолданылмайтын ресурстарды жойыңыз {params[number=1.8;position=prefix;anchor=aws-s3-migration-delete]}

Көшіру аяқталғаннан және қосымшалардың VK Object Storage-пен дұрыс жұмыс істеуі расталғаннан кейін AWS документациясына сәйкес AWS S3-тағы деректер мен бакетті жойыңыз.

VK Object Storage-тағы бакет және оған жүктелген объектілер [тарифтеленеді](../../tariffication#s3-tariffication). Егер олар сізге қажет болмаса:

1. [Объектілерді жойыңыз](../../instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Бакетті жойыңыз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).

<warn>


Қосымшалар толық ауыстырылғанша және олардың VK Object Storage-пен жұмыс істеуі расталғанша AWS S3-тағы деректерді жоймаңыз.

</warn>