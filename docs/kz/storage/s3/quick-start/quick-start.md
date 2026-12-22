# Жылдам бастау {params[number=1;position=prefix;anchor=s3-quick-start]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жылдам бастау қызметпен жұмысты бастауға және оның мүмкіндіктерімен танысуға көмектеседі.

Жылдам бастаудың барлық қадамдарын өткеннен кейін нысандарды бакетке жүктей аласыз және жүктелген нысандарға сілтеме арқылы қолжетімділік беруді үйренесіз.

<warn>


Бакетке жүктелген нысандар [тарифтеленеді](../tariffication). Жылдам бастаудан өткеннен кейін олар сізге қажет болмаса, [бұл нысандар мен бакетті өшіріңіз](#delete_unused).

</warn>


## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=preparation]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
1. [AWS CLI](../../../tools-for-using-services/cli/aws-cli#tools-cli-aws) орнатылғанына көз жеткізіңіз.
1. VK Object Storage сервисі үшін аккаунт жасаңыз:


   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. [Жобаны таңдаңыз](/kz/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. **Object Storage** → **Аккаунттар** бөліміне өтіңіз.
   1. **Аккаунт қосу** немесе **Қосу** түймесін басыңыз.
   1. Аккаунт атауын көрсетіңіз.
   1. **Жасау** түймесін басыңыз.
   1. Ашылған терезеде қол жеткізу кілтінің идентификаторын (**Access Key ID**) және құпия кілтті (**Secret Key**) көшіріп, сақтаңыз.

      <warn>

      
      Терезені жапқаннан кейін құпия кілтті қалпына келтіру мүмкін болмайды. Егер кілт жоғалса, жаңасын жасаңыз.
      

      </warn>

1. AWS CLI-ді жасалған аккаунтпен жұмыс істеуге баптаңыз:

   1. Команданы орындаңыз:

      ```console
      aws configure
      ```

   1. Қажетті баптауларды көрсетіңіз:

      1. `AWS Access Key ID`: бұрын сақталған **Access Key ID** мәнін енгізіңіз.
      1. `AWS Secret Access Key`: бұрын сақталған **Secret Key** мәнін енгізіңіз.
      1. `Default region name`: `ru-msk` енгізіңіз.
      1. `Default output format`: `json` енгізіңіз.

## 1. Бакет жасаңыз {params[number=1.2;position=prefix;anchor=create_bucket]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. **Жасау** түймесін басыңыз.
1. [ұсынылатын ережелерге](../../../storage/s3/concepts/about#s3-concepts-about-bucket-naming) сәйкес бакет атауын енгізіңіз.

   Бакет жасалғаннан кейін оның атауын өзгерту мүмкін болмайды.

1. [сақтау класын](../../../storage/s3/concepts/about#s3-concepts-about-storage-class) таңдаңыз. Кейін оны [өзгерте аласыз](../../../storage/s3/instructions/change-storage-class#s3-instructions-change-storage-class-bucket).
1. **Бакет жасау** түймесін басыңыз.

## 2. Private ACL баптауларымен объект қосып, оған қол жеткізуді беріңіз {params[number=1.3;position=prefix;anchor=create_private_object]}

1. Объект қосыңыз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. Жасалған бакет орналасқан жобаны таңдаңыз.
   1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
   1. Жасалған бакеттің атауын басыңыз.
   1. **Файл қосу** түймесін басыңыз.
   1. ACL `Private` баптауы таңдалғанына көз жеткізіңіз.
   1. **Файлдарды таңдау** түймесін басып, бакетке жүктеу керек файлды таңдаңыз.

1. Жүктелген объектіге уақытша [қолтаңбаланған сілтеме](../../../storage/s3/concepts/access/signed-url#s3-concepts-signed-url) арқылы қол жеткізуді беріңіз:

   1. Private ACL баптауларымен объектіге қол жеткізу үшін уақытша сілтемені келесі команданы орындап жасаңыз:

      ```console
      aws s3 presign s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
      ```

      Мұнда:

      - `<ИМЯ_БАКЕТА>` — файл жүктелген бакеттің атауы.
      - `<КЛЮЧ_ОБЪЕКТА>` — [объект кілті](../../../storage/s3/concepts/about#s3-concepts-about-object-key). Бұл сценарийде кілт жүктелген объектінің атауымен бірдей.

      <details>
      <summary>Мысал</summary>


      `my-cloud-bucket` бакетіне `cat_image_private_acl.png` объектісі жүктелсін.

      Онда команда мынадай болады:

      ```console
      aws s3 presign s3://my-cloud-bucket/cat_image_private_acl.png --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
      ```

      
      </details>

   1. Жасалған уақытша сілтемені сақтаңыз.

      Сілтеме келесі түрде болады:

      ```https
      https://hb.ru-msk.vkcloud-storage.ru/<ИМЯ_БАКЕТА>/...?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...%2F...%2Fru-msk%2Fs3%2Faws4_request&X-Amz-Date=...&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=...
      ```

      <info>

      
      Мұндай сілтеме шектеулі уақыт бойы жарамды (әдепкі бойынша 1 сағат). Осы уақыт өткеннен кейін объектіге жаңа сілтеме жасау қажет болады.
      

      </info>

## 3. Public ACL баптауларымен объект қосып, оған қол жеткізуді беріңіз {params[number=1.4;position=prefix;anchor=create_public_object]}

1. Объект қосыңыз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. Жасалған бакет орналасқан жобаны таңдаңыз.
   1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
   1. Жасалған бакеттің атауын басыңыз.
   1. **Файл қосу** түймесін басыңыз.
   1. ACL `Public-read` баптауын таңдаңыз.
   1. **Файлдарды таңдау** түймесін басып, бакетке жүктеу үшін кез келген файлды таңдаңыз.

1. Жүктелген объектіге тікелей сілтеме арқылы қол жеткізуді беріңіз:

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
   1. Жасалған бакет орналасқан жобаны таңдаңыз.
   1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
   1. Жасалған бакеттің атауын басыңыз.
   1. Бұрын жүктелген объект үшін ![ ](../../../assets/more-icon.svg "inline") түймесін басып, **Файлға қол жеткізу** тармағын таңдаңыз.
   1. Жасалған тікелей сілтемені сақтаңыз.

      Сілтеме келесі түрде болады:

      ```https
      https://<ИМЯ_БАКЕТА>.hb.ru-msk.vkcloud-storage.ru/...
      ```

## 4. Объектіге қол жеткізуді тексеріңіз {params[number=1.5;position=prefix;anchor=access_check]}

1. Браузерде жасалған уақытша сілтеме бойынша өтіңіз. [бұрын Private ACL баптауларымен қосылған](#create_private_object) объект жүктелуі тиіс.
1. Браузерде жасалған тікелей сілтеме бойынша өтіңіз. [бұрын Public ACL баптауларымен қосылған](#create_public_object) объект жүктелуі тиіс.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.6;position=prefix;anchor=delete_unused]}

Бакет және оған жүктелген объектілер [тарифтеледі](../../../storage/s3/tariffication#s3-tariffication). Егер олар сізге енді қажет болмаса:

1. [Объектілерді жойыңыз](../../../storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Бакетті жойыңыз](../../../storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).