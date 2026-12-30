# Нысандарды блоктау {params[number=1;position=prefix;anchor=s3-instructions-object-lock]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Әдепкі уақытша блоктау {params[number=1.1;position=prefix;anchor=s3-instructions-object-lock-default-retention]}

Әдепкі уақытша блоктау (`DefaultRetention`) бакет деңгейінде орнатылады. Ол бакетке жүктелетін барлық жаңа нысандарға қолданылады және бұрын жүктелген нысандарға қолданылмайды.
Әдепкі блоктауды орнату міндетті емес.

<warn>


Әдепкі уақытша блоктау нысан үшін теңшелген блоктаудан төмен приоритетке ие.

</warn>

Әдепкі уақытша блоктауды басқару үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Бұрын жасалмаса, [версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакеттің баптауларына мына тәсілдердің бірімен өтіңіз:

   - Қажетті бакет үшін ![ ](../../../assets/more-icon.svg "inline") түймесін басып, **Баптаулар** тармағын таңдаңыз.
   - Қажетті бакеттің атын басып, бакет бетінде **Бакет баптаулары** түймесін басыңыз.

1. **Блоктау** қойындысына өтіңіз.
1. Бұрын жасалмаса, нысандарды блоктауды қосыңыз.
1. **Нысандарды әдепкі бойынша блоктау** опциясын қосыңыз.
1. Қорғау режимін таңдаңыз:

    - `Governance` — блоктауды айналып өту мүмкіндігі бар [басқарылатын режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
    - `Compliance` — белгіленген мерзім бітпей тұрып блоктауды алу мүмкіндігі жоқ [қатаң режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

1. Сақтау мерзімін күндермен таңдаңыз.
1. **Сақтау** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, теңшеңіз.
1. Бұрын жасалмаса, [версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Консольді ашып, блоктаумен қажетті әрекетті орындаңыз:

   <tabs>
   <tablist>
   <tab>Орнату</tab>
   <tab>Алу</tab>
   <tab>Күйін білу</tab>
   </tablist>
   <tabpanel>
   
   

   Әдепкі уақытша блоктауды орнату үшін команданы орындаңыз:

   ```console
   aws s3api put-object-lock-configuration \
     --bucket <ИМЯ_БАКЕТА> \
     --object-lock-configuration '{
       "ObjectLockEnabled": "Enabled",
       "Rule": {
         "DefaultRetention": {
           "Mode": "<РЕЖИМ_БЛОКИРОВКИ>",
           "Days": <СРОК_БЛОКИРОВКИ>
         }
       }
     }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — бакет атауы.
   - `<РЕЖИМ_БЛОКИРОВКИ>` — блоктау режимі:

     - `GOVERNANCE` — оны айналып өту мүмкіндігі бар [басқарылатын блоктау режимі](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
     - `COMPLIANCE` — белгіленген мерзім бітпей тұрып оны алу мүмкіндігі жоқ [қатаң блоктау режимі](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

   - `<СРОК_БЛОКИРОВКИ>` — нысан жүктелген сәттен бастап блоктау мерзімі күндермен (`Days`) немесе жылдармен (`Years`). `Days` және `Years` мәндерін бір мезгілде көрсетуге болмайды. Мысал: `1825` күн (5 жыл).

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-lock-configuration \
      --bucket my_bucket \
      --object-lock-configuration '{
          "ObjectLockEnabled": "Enabled",
          "Rule": {
              "DefaultRetention": {
                  "Mode": "COMPLIANCE",
                  "Days": 30
              }
          }
      }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды. `my_bucket` ішіне жүктелетін барлық жаңа нысандарға 30 күн мерзімге қатаң блоктау режимі орнатылады. `my_bucket` ішінде бұрын жүктелген нысандар үшін блоктау режимі өзгермейді.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Әдепкі уақытша блоктауды алу үшін команданы орындаңыз:

    ```console
    aws s3api put-object-lock-configuration \
      --bucket <ИМЯ_БАКЕТА> \
      --object-lock-configuration '{
          "ObjectLockEnabled": "Enabled"
          }' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — әдепкі блоктау алынатын бакеттің атауы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакет үшін әдепкі блоктаудың ағымдық конфигурациясын алу үшін команданы орындаңыз:

    ```console
    aws s3api get-object-lock-configuration \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — әдепкі блоктау конфигурациясы сұралатын бакеттің атауы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api get-object-lock-configuration \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Шығару мысалы:

   ```json
   { "ObjectLockConfiguration": {
     "ObjectLockEnabled": "Enabled",
     "Rule": {
         "DefaultRetention": {
           "Mode": "COMPLIANCE",
           "Days": 30 }}}}
   ```

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Мерзімсіз блоктау {params[number=1.2;position=prefix;anchor=s3-instructions-object-lock-legal-hold]}

Мерзімсіз бұғаттау (legal hold) объектіні бакетке жүктеу кезінде де, бакетте бұрыннан бар объект үшін де орнатылуы мүмкін. Мұндай бұғаттауды орнату және алып тастау тек [WRITE жазу құқықтары](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) бар пайдаланушыға ғана қолжетімді.

<warn>


Егер нысан үшін бір мезгілде уақытша да, мерзімсіз де блоктау орнатылса, мерзімсіз блоктау уақытшадан жоғары приоритетке ие.

</warn>

Мерзімсіз блоктауды басқару үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Бұрын жасалмаса, [версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакеттің атын басыңыз.
1. Нысанның атын басыңыз.
1. **Версиялау** қойындысына өтіңіз. Оның [қосылғанына](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) көз жеткізіңіз.
1. **Блоктау** қойындысына өтіңіз.
1. Бұрын жасалмаса, нысандарды блоктауды қосыңыз.
1. ![ ](../../../assets/settings-sliders.svg "inline") белгішесін басыңыз.
1. **Мерзімсіз блоктау** опциясын қосыңыз немесе өшіріңіз.
1. **Қолдану** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, теңшеңіз.
1. Бұрын жасалмаса, [версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Консольді ашып, блоктаумен қажетті әрекетті орындаңыз.

   <tabs>
   <tablist>
   <tab>Нысанды жүктеру кезінде орнату</tab>
   <tab>Нысан жүктелгеннен кейін орнату</tab>
   <tab>Алу</tab>
   <tab>Күйін білу</tab>
   </tablist>
   <tabpanel>
   
   

   Бакетке жүктелетін жаңа нысан үшін мерзімсіз блоктауды орнату үшін команданы орындаңыз:

    ```console
    aws s3api put-object \
      --body <ПУТЬ_К_ФАЙЛУ> \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --object-lock-legal-hold-status ON \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<ПУТЬ_К_ФАЙЛУ>` — локалды файлға жол.
    - `<ИМЯ_БАКЕТА>` — жаңа нысан жүктелетін бакеттің атауы.
    - `<КЛЮЧ_ОБЪЕКТА>` — оған дейінгі жолы бар нысанның толық атауы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object \
      --body image.png \
      --bucket my-bucket-with-lock \
      --key images/image.png \
      --object-lock-legal-hold-status ON \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```

   Жауап мысалы:

   ```json
   {
     "ETag": "\"746066bba59ef00362b139a89a0b0363\""
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакетте болып тұрған нысан үшін мерзімсіз блоктауды орнату үшін команданы орындаңыз:

   ```console
   aws s3api put-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --legal-hold Status=ON \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қажетті нысан орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — оған дейінгі жолы бар нысанның толық атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --legal-hold Status=ON \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакетте болып тұрған нысан үшін мерзімсіз блоктауды алу үшін команданы орындаңыз:

    ```console
    aws s3api put-object-legal-hold \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --legal-hold Status=OFF \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<ИМЯ_БАКЕТА>` — қажетті нысан орналасқан бакеттің атауы.
    - `<КЛЮЧ_ОБЪЕКТА>` — оған дейінгі жолы бар нысанның толық атауы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --legal-hold Status=OFF \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Нысанның мерзімсіз блоктау күйін білу үшін команданы орындаңыз:

   ```console
   aws s3api get-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — бакет атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — оған дейінгі жолы бар нысанның толық атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api get-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Жауап мысалы:

   ```json
   {
     "LegalHold": {
         "Status": "ON"
     }
   }
   ```

   
   </details>

   <info>

   
   Нысан блоктауының күйін `s3api get-object` және `s3api head-object` командаларының жауаптарынан да көруге болады. Толығырақ — [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/index.html).
   

   </info>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Уақытша құлыптау {params[number=1.3;position=prefix;anchor=s3-instructions-object-lock-retention-period]}

Уақытша құлыптауды (retention period) объектіні бакетке жүктеу кезінде де, бакетте бар объект үшін де орнатуға болады.

Уақытша құлыптауды басқару үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>




1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app).


1. Бұрын жасалмаған болса, [Версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Бакет атауын басыңыз.
1. Объект атауын басыңыз.
1. **Версиялау** қойындысына өтіңіз. Оның [қосылғанын](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) тексеріңіз.
1. **Құлыптау** қойындысына өтіңіз.
1. Бұрын жасалмаған болса, объектілерді құлыптауды қосыңыз.
1. ![ ](../../../assets/settings-sliders.svg "inline") белгішесін басыңыз.
1. **Уақытша құлыптау** опциясын қосыңыз немесе өшіріңіз.
1. **Уақытша құлыптау** опциясын қоссаңыз, қорғау режимін таңдаңыз:

    - `Governance` — құлыптауды айналып өту мүмкіндігі бар [басқарылатын режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
    - `Compliance` — белгіленген мерзім бітпейінше құлыптауды алу мүмкіндігі жоқ [қатаң режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

1. **Уақытша құлыптау** опциясын қоссаңыз, құлыптау аяқталатын күнді мен уақытты көрсетіңіз. Ең аз мән — құлыптау орнатылған сәттен бастап 24 сағат.
1. **Қолдану** түймесін басыңыз.

</tabpanel>
<tabpanel>



1. Орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Бұрын жасалмаған болса, [Версиялауды қосыңыз](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Консольді ашып, қажетті құлыптау әрекетін орындаңыз.

   <tabs>
   <tablist>
   <tab>Объект жүктелген кезде орнату</tab>
   <tab>Объект жүктелгеннен кейін орнату</tab>
   <tab>Ұзарту</tab>
   <tab>Күйін білу</tab>
   </tablist>
   <tabpanel>
   
   

   Бакетке жүктелетін жаңа объект үшін уақытша құлыптау орнату үшін команданы орындаңыз:

    ```console
    aws s3api put-object \
      --body <ФАЙЛ_ЖОЛЫ> \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --object-lock-mode <ҚҰЛЫПТАУ_РЕЖИМІ> \
      --object-lock-retain-until-date '<YYYY-MM-DD HH:MM:SS>' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<ФАЙЛ_ЖОЛЫ>` — жергілікті файлға жол.
    - `<БАКЕТ_АТАУЫ>` — жаңа объект жүктелетін бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - `<ҚҰЛЫПТАУ_РЕЖИМІ>` — құлыптау режимі:

      - `GOVERNANCE` — құлыптауды айналып өту мүмкіндігі бар [басқарылатын режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
      - `COMPLIANCE` — белгіленген мерзім бітпейінше құлыптауды алу мүмкіндігі жоқ [қатаң режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

    - `<YYYY-MM-DD HH:MM:SS>` — құлыптау аяқталатын күн мен уақыт.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object \
      --body image.png \
      --bucket my-bucket-with-lock \ 
      --key images/image2.png \
      --object-lock-mode GOVERNANCE \
      --object-lock-retain-until-date '2025-05-15 12:00:00' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```

   Жауап мысалы:

   ```json
   {
     "ETag": "\"746066bba59ef00362b139a89a0b0363\""
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакетте орналасқан объект үшін уақытша құлыптау орнату үшін команданы орындаңыз:

    ```console
    aws s3api put-object-retention \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --retention '{
        "Mode": "<ҚҰЛЫПТАУ_РЕЖИМІ>",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - `<ҚҰЛЫПТАУ_РЕЖИМІ>` — құлыптау режимі:

      - `GOVERNANCE` — құлыптауды айналып өту мүмкіндігі бар [басқарылатын режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
      - `COMPLIANCE` — белгіленген мерзім бітпейінше құлыптауды алу мүмкіндігі жоқ [қатаң режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

    - `<YYYY-MM-DD HH:MM:SS>` — құлыптау аяқталатын күн мен уақыт.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-05-15 12:00:00"
        }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

    Бакетте орналасқан объект үшін уақытша құлыптауды ұзарту үшін команданы орындаңыз:

    ```console
    aws s3api put-object-retention \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --retention '{
        "Mode": "<ҚҰЛЫПТАУ_РЕЖИМІ>",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - `<ҚҰЛЫПТАУ_РЕЖИМІ>` — құлыптау режимі:

      - `GOVERNANCE` — құлыптауды айналып өту мүмкіндігі бар [басқарылатын режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance);
      - `COMPLIANCE` — белгіленген мерзім бітпейінше құлыптауды алу мүмкіндігі жоқ [қатаң режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance).

    - `<YYYY-MM-DD HH:MM:SS>` — құлыптау аяқталатын жаңа, одан кейінгі күн мен уақыт.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-08-15 21:00:00"
        }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объектінің уақытша құлыптау күйін білу үшін команданы орындаңыз:

   ```console
   aws s3api get-object-retention \
     --bucket <БАКЕТ_АТАУЫ> \
     --key <ОБЪЕКТ_КІЛТІ> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
   - `<ОБЪЕКТ_КІЛТІ>` — объектінің атауы және бар болса, оған дейінгі каталогтарымен жолы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api get-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Жауап мысалы:

   ```json
   {
     "Retention": {
         "Mode": "COMPLIANCE",
         "RetainUntilDate": "2025-03-15T12:00:00+00:00"
     }
   }
   ```

   
   </details>

   <info>

   
   Объектінің құлыптау күйін `s3api get-object` және `s3api head-object` командаларының жауаптарынан да көруге болады. Толығырақ — [AWS CLI ресми құжаттамасында](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/index.html).
   

   </info>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Уақытша құлыптауды айналып өту {params[number=1.4;position=prefix;anchor=s3-instructions-object-lock-bypass-governance-retention]}

<warn>


Уақытша құлыптауды тек AWS CLI немесе [API](../../../api#s3-api) арқылы және тек [басқарылатын режимде](../../../concepts/objects-lock#s3-concepts-object-lock-governance) (`GOVERNANCE`) құлыпталған объектілер үшін ғана айналып өтуге болады.

[Қатаң режиммен](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) құлыптауды айналып өтуге болмайды.

</warn>

[WRITE жазу құқықтары](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) бар пайдаланушы `GOVERNANCE` режиміндегі уақытша бұғаттауды командаларда `--bypass-governance-retention` жалаушасын пайдалану арқылы айналып өте алады. Бұғаттауды айналып өтіп, ол мыналарды орындай алады:

- құлыптау мерзімі бітпейінше объектіні жою;
- уақытша құлыптауды алу;
- құлыптау мерзімін қысқарту;
- режимді `COMPLIANCE` режиміне өзгерту.

Құлыптауды айналып өтіп, әрекетті орындау үшін:

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз.
1. Консольді ашып, қажетті әрекетті орындаңыз.

   <tabs>
   <tablist>
   <tab>Объектіні жою</tab>
   <tab>Құлыптауды алу</tab>
   <tab>Мерзімді қысқарту</tab>
   <tab>Режимді өзгерту</tab>
   </tablist>
   <tabpanel>
   
   

   Басқарылатын уақытша құлыптау орнатылған объектіні жою үшін команданы орындаңыз:

    ```console
    aws s3api delete-object \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --version-id <ВЕРСИЯ_ID> \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - (Қалау бойынша) `<ВЕРСИЯ_ID>` — жойылуы тиіс объектінің құлыпталған нұсқасының [идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). `--version-id` параметрі көрсетілмесе, жоюдың орнына ағымдағы нұсқаға айналатын [жою маркері](../../../concepts/versioning#s3-concepts-versioning-delete-marker) жасалады. Алдыңғы нұсқа бакетте қалады. Толығырақ — [Объектіні немесе оның нұсқасын жою](../../../concepts/versioning#s3-concepts-versioning-objects-delete) бөлімінде.

      <warn>

      
      Көрсетілген нұсқа жалғыз болса, объект қалпына келтіру мүмкіндігіsiz, қайтарымсыз жойылады. Толығырақ — [Нысанды немесе оның нұсқасын жою](../../../concepts/versioning#s3-concepts-versioning-objects-delete) бөлімінде.
      

      </warn>

      [Жою маркері](../../../concepts/versioning#s3-concepts-versioning-delete-marker) болып табылатын объект нұсқасын көрсетсеңіз, алдыңғы нұсқа ағымдағы нұсқаға айналады.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

      - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
      - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api delete-object \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --version-id e6JxeTPO0MDl2VZOaWDHmveXbxxIkGic \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объектіден басқарылатын уақытша құлыптауды алу үшін команданы орындаңыз:

    ```console
    aws s3api put-object-retention \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --retention '{}' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{}' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект үшін басқарылатын уақытша құлыптау мерзімін қысқарту үшін команданы орындаңыз:

    ```console
    aws s3api put-object-retention \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --retention '{
        "Mode": "GOVERNANCE",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - `<YYYY-MM-DD HH:MM:SS>` — құлыптау аяқталатын жаңа, одан ерте күн мен уақыт.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{
        "Mode": "GOVERNANCE",
        "RetainUntilDate": "2025-04-10 10:00:00"
        }' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Объект үшін уақытша құлыптау режимін `COMPLIANCE` режиміне өзгерту үшін команданы орындаңыз:

    ```console
    aws s3api put-object-retention \
      --bucket <БАКЕТ_АТАУЫ> \
      --key <ОБЪЕКТ_КІЛТІ> \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Мұнда:

    - `<БАКЕТ_АТАУЫ>` — қажетті объект орналасқан бакеттің атауы.
    - `<ОБЪЕКТ_КІЛТІ>` — оған дейінгі жолымен қоса объектінің толық атауы.
    - `<YYYY-MM-DD HH:MM:SS>` — құлыптау аяқталатын күн мен уақыт.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

        - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
        - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

    


   <details>
   <summary>Команда мысалы</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-05-15 12:00:00"
        }' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```

   Команда жауап шығармайды.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>