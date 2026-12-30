# Сыни маңызды деректерді қорғау {params[number=1;position=prefix;anchor=s3-critical-backups-protect]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage нысандарды [жоюды немесе қайта жазуды блоктау арқылы](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock) қорғауға мүмкіндік береді. Нысандарды блоктауды сыни маңызды деректер үшін, мысалы, резервтік көшірмелер немесе аудитті қамтамасыз ету және заңды маңыздылық үшін белгіленген мерзім ішінде өзгермейтін түрде сақтау қажет деректер үшін пайдаланыңыз.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=s3-critical-backups-protect-prepare]}

AWS CLI [орнатылған және бапталғанына](../../connect/s3-cli#s3-connect-cli) көз жеткізіңіз.

## 1. Бакетті дайындаңыз {params[number=1.2;position=prefix;anchor=s3-critical-backups-protect-create]}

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

1. [Версиялауды](../../concepts/versioning#s3-concepts-versioning) қосыңыз:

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

## 2. Нысанды жүктеңіз және оған блоктау орнатыңыз {params[number=1.3;position=prefix;anchor=s3-critical-backups-protect-download]}

1. Нысан жасаңыз:

   ```console
   echo "CRITICAL_DATA" > <НЫСАН_АТЫ> \
   gzip <НЫСАН_АТЫ>
   ```

1. Нысанды [қатаң режимде](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) уақытша блоктау орнатумен жүктеңіз:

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

   - `<ЖОЛ>` — нысандардағы сақтау мерзімін өзгерту қажет директорияға дейінгі жол.
   - `<БАКЕТ_АТЫ>` — бакет атауы.
   - `<НЫСАН_КІЛТІ>` — нысанның толық атауы, оған дейінгі жолды қоса.
   - `<БЛОКТАУ_МЕРЗІМІ>` — блоктау аяқталу күні мен уақыты [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) форматында. Мысал: `2030-01-01T00:00:00.000Z`.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

## 3. Блоктау қолданылғанына көз жеткізіңіз {params[number=1.4;position=prefix;anchor=s3-critical-backups-protect-block-on]}

Нысанның уақытша блоктау күйін білу үшін команданы орындаңыз:

```console
aws s3api get-object-retention \
  --bucket <БАКЕТ_АТЫ> \
  --key <НЫСАН_КІЛТІ> \
  --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<БАКЕТ_АТЫ>` — қажетті нысан орналасқан бакеттің атауы.
- `<НЫСАН_КІЛТІ>` — нысанның атауы және оған дейінгі жол, бар болса директорияларды қоса.
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

Жауапта блоктау режимі мен аяқталу күнін растайтын JSON-құрылым болуы тиіс.

## 4. Нысанды жою мүмкін еместігіне көз жеткізіңіз {params[number=1.5;position=prefix;anchor=s3-critical-backups-protect-not-delete]}

Нысанды жоюға тырысыңыз:

```console
aws s3api delete-object \
   --bucket <БАКЕТ_АТЫ> \
   --key <НЫСАН_КІЛТІ> \
   --version-id <ВЕРСИЯ_ID> \
   --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<БАКЕТ_АТЫ>` — нысан орналасқан бакеттің атауы.
- `<НЫСАН_КІЛТІ>` — нысанның толық атауы, оған дейінгі жолды қоса.
- `<ВЕРСИЯ_ID>` — [версиялауы бар](../../concepts/versioning#s3-concepts-versioning) бакеттегі нысанның [версия идентификаторы](../../concepts/versioning#s3-concepts-versioning-version-id).
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

   - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
   - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

Жауап ретінде `Access Denied` қатесі келуі тиіс. Бұл белсенді WORM-қорғанысты растайды.

## 5. Нысанға қолжетімділікті тексеріңіз {params[number=1.6;position=prefix;anchor=s3-critical-backups-protect-access]}

Нысанды жүктеп алыңыз:

```console
aws s3api get-object \
  --bucket <БАКЕТ_АТЫ> \
  --key <НЫСАН_КІЛТІ> \
  --version-id <ВЕРСИЯ_ID> \
  <ФАЙЛ_АТЫ> \
  --endpoint-url <ENDPOINT_URL>
```

Мұнда:

- `<БАКЕТ_АТЫ>` — қажетті нысан орналасқан бакеттің атауы.
- `<НЫСАН_КІЛТІ>` — нысанның атауы және оған дейінгі жол, бар болса директорияларды қоса.
- `<ВЕРСИЯ_ID>` — версиялауы бар бакеттегі нысанның [версия идентификаторы](../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы версия қолданылады.
- `<ФАЙЛ_АТЫ>` — жүктеп алынған файлға берілетін атау.
- `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

  - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
  - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.

Нысан оқуға және жүктеп алуға қолжетімді күйінде қалады, бұл оны қалпына келтіру үшін пайдалануға мүмкіндік береді.