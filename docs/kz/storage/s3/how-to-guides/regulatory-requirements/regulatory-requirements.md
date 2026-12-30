# Сақтау қоймасын нормативтік талаптарға сай баптау {params[number=1;position=prefix;anchor=s3-regulatory-requirements]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage нысандарды [олардың жойылуын немесе қайта жазылуын блоктау арқылы](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock) қорғауға мүмкіндік береді. Нысандарды блоктауды нормативтік немесе заңнамалық талаптарға сәйкес белгіленген мерзім ішінде өзгеріссіз сақтауды және одан кейін жойылуды қажет ететін маңызды деректер үшін (мысалы, жеке деректер) пайдаланыңыз. Бұл аудитті және заңды маңыздылықты қамтамасыз етуге көмектеседі.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=s3-regulatory-requirements-prepare]}

AWS CLI [орнатылғанын және бапталғанын](../../connect/s3-cli#s3-connect-cli) тексеріңіз.

## 1. Бакетті дайындаңыз {params[number=1.2;position=prefix;anchor=s3-regulatory-requirements-bucket-create]}

1. Жаңа бакет жасаңыз:

   ```console
   aws s3api create-bucket \
       --bucket <БАКЕТ_АТЫ> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<БАКЕТ_АТЫ>` — [ұсынылған ережелерге](../../concepts/about#s3-concepts-about-bucket-naming) сәйкес бакет атауы.

     Бакет жасалғаннан кейін оның атауын өзгерту мүмкін болмайды.

   - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.

1. [Нұсқаларды сақтауды](../../concepts/versioning#s3-concepts-versioning) (versioning) қосыңыз:

   ```console
   aws s3api put-bucket-versioning \
     --bucket <БАКЕТ_АТЫ> \
     --versioning-configuration Status=Enabled \
     --endpoint-url <ENDPOINT_URL>  
   ```

   Мұнда:

   - `<БАКЕТ_АТЫ>` — бакет атауы.
   - `<ENDPOINT_URL>` — VK Object Storage сервисінің домені, аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.

1. [Нысандарды блоктауды](../../concepts/objects-lock#s3-concepts-object-lock) қосыңыз:

   ```console
   aws s3api put-object-lock-configuration \
     --bucket <БАКЕТ_АТЫ> \
     --object-lock-configuration '{
       "ObjectLockEnabled": "Enabled"
       }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<БАКЕТ_АТЫ>` — бакет атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

## 2. Бакет үшін әдепкі сақтау саясатын баптаңыз {params[number=1.3;position=prefix;anchor=s3-regulatory-requirements-policy-settings]}

Бакет үшін [қатаң режимдегі](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) уақытша блоктау орнатыңыз және деректерді сақтаудың нақты мерзімін көрсетіңіз:

```console
aws s3api put-object-lock-configuration \
  --bucket <БАКЕТ_АТЫ> \
  --object-lock-configuration '{
    "ObjectLockEnabled": "Enabled",
    "Rule": {
      "DefaultRetention": {
        "Mode": "<БЛОКТАУ_РЕЖИМІ>",
        "Days": <БЛОКТАУ_МЕРЗІМІ>
      }
    }
  }' \
  --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<БАКЕТ_АТЫ>` — бакет атауы.
- `<БЛОКТАУ_РЕЖИМІ>` — блоктау режимі:
  - `GOVERNANCE` — оны айналып өту мүмкіндігі бар [басқарылатын блоктау режимі](../../concepts/objects-lock#s3-concepts-object-lock-governance);
  - `COMPLIANCE` — белгіленген мерзім бітпей тұрып оны алу мүмкіндігі жоқ [қатаң блоктау режимі](../../concepts/objects-lock#s3-concepts-object-lock-compliance).
- `<БЛОКТАУ_МЕРЗІМІ>` — нысан жүктелген сәттен бастап блоктау мерзімі күндермен (`Days`) немесе жылдармен (`Years`). `Days` және `Years` мәндерін бір мезгілде көрсетуge болмайды. Мысал: `1825` күн (5 жыл).
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

<err>


`COMPLIANCE` режимі орнатылғаннан кейін оны жеңілдетуге немесе өшіруге болмайды, бірақ деректерді сақтау мерзімін ұзартуға болады.

</err>

## 3. (Қалау бойынша) Нысан үшін жеке сақтау мерзімін орнатыңыз {params[number=1.4;position=prefix;anchor=s3-regulatory-requirements-shelf-life]}

Жеке сақтау мерзімін әртүрлі категорияларға жататын және сақтау мерзімі әртүрлі нысандар үшін орнатуға болады.

Нысанды жүктеген кезде блоктауды орнатыңыз:

```console
aws s3api put-object \
  --body <ЖОЛ> \
  --bucket <БАКЕТ_АТЫ> \
  --key <НЫСАН_КІЛТІ> \
  --object-lock-mode COMPLIANCE \
  --object-lock-retain-until-date "<БЛОКТАУ_МЕРЗІМІ>" \
  --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<ЖОЛ>` — нысандардағы сақтау мерзімін өзгерту қажет каталогқа дейінгі жол.
- `<БАКЕТ_АТЫ>` — бакет атауы.
- `<НЫСАН_КІЛТІ>` — оған дейінгі жолды қоса алғанда нысанның толық атауы.
- `<БЛОКТАУ_МЕРЗІМІ>` — блоктау аяқталуының күні мен уақыты [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) форматында. Мысал: `2030-01-01T00:00:00.000Z`.
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

## 4. Блоктау күйін тексеріңіз {params[number=1.5;position=prefix;anchor=s3-regulatory-requirements-status-block]}

Нысанның уақытша блоктау күйін білу үшін команданы орындаңыз:

```console
aws s3api get-object-retention \
  --bucket <БАКЕТ_АТЫ> \
  --key <НЫСАН_КІЛТІ> \
  --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<БАКЕТ_АТЫ>` — қажетті нысан орналасқан бакеттің атауы.
- `<НЫСАН_КІЛТІ>` — бар болса, каталогтарды қоса алғанда нысанның атауы және оған дейінгі жол.
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

<details>
<summary>Команда нәтижесінің мысалы</summary>


```json
{
  "Retention": {
    "Mode": "COMPLIANCE",
    "RetainUntilDate": "2030-01-01T00:00:00+00:00"
  }
}
```
</details>

## 5. (Қалау бойынша) Мерзімсіз блоктауды орнатыңыз {params[number=1.6;position=prefix;anchor=s3-regulatory-requirements-legal-hold-lock]}

Деректерді белгісіз мерзімге сақтау туралы ресми сұрау түскен жағдайда [мерзімсіз блоктауды](../../concepts/objects-lock#s3-concepts-object-lock-legal-hold) (legal hold) пайдаланыңыз. Ол кез келген сақтау мерзімдерінен жоғары басымдыққа ие және ол айқын алынғанға дейін нысанды жоюды немесе өзгертуді мерзімсіз тыйым салады.

1. Блоктауды орнатыңыз:

   ```console
   aws s3api put-object-legal-hold \
     --bucket <БАКЕТ_АТЫ> \
     --key <НЫСАН_КІЛТІ> \
     --legal-hold Status=ON \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<БАКЕТ_АТЫ>` — қажетті нысан орналасқан бакеттің атауы.
   - `<НЫСАН_КІЛТІ>` — оған дейінгі жолды қоса алғанда нысанның толық атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

1. Блоктау күйін тексеріңіз:

   ```console
   aws s3api get-object-legal-hold \
     --bucket <БАКЕТ_АТЫ> \
     --key <НЫСАН_КІЛТІ> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<БАКЕТ_АТЫ>` — бакет атауы.
   - `<НЫСАН_КІЛТІ>` — оған дейінгі жолды қоса алғанда нысанның толық атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

   <details>
   <summary>Команда нәтижесінің мысалы</summary>


   ```json
   {
     "LegalHold": {
       "Status": "ON"
     }
   }
   ```

   
   </details>

<warn>


[Блоктауды алу](../../instructions/objects/object-lock#s3-instructions-object-lock-legal-hold) тек сәйкес құқықтар болған жағдайда ғана мүмкін және `Status=OFF` параметрі бар командамен орындалады.

</warn>