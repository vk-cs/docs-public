# {heading(Рұқсаттарды басқару тізімдері)[id=s3-instructions-acl]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

## {heading(Бакеттің ACL-ін алу)[id=s3-instructions-bucket-acl-view]} 

{tabs}

{tab(AWS CLI)}

1. Бұрын орындалмаса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api get-bucket-acl --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL-і алу қажет бакеттің атауы.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакетінің ACL-ін шығару командасының мысалы:

   ```console
   aws s3api get-bucket-acl --output text --no-cli-pager --bucket kuber_backup --endpoint-url https://hb.vkcloud-storage.ru
   ```
   {/cut}

   `get-bucket-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-acl.html) қолжетімді.

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-get-bucket-acl)[text=REST API-нің]} `GET /?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

## {heading(Объектінің ACL-ін алу)[id=s3-instructions-object-acl-view]} 

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api get-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — жолын қоса алғанда объектінің толық атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — {linkto(../../../concepts/versioning#s3-concepts-versioning)[text=версиялауы]} бар бакеттегі объектінің {linkto(../../../concepts/versioning#s3-concepts-versioning-version-id)[text=нұсқа идентификаторы]}. Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакетіндегі `backups/keycloak/keycloak.tar.gz` объектісінің ACL-ін шығару командасының мысалы:

   ```console
   aws s3api get-object-acl --output text --no-cli-pager --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --endpoint-url https://hb.vkcloud-storage.ru
   ```
   {/cut}

   `get-object-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object-acl.html) қолжетімді.

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-get-object-acl)[text=REST API-нің]} `GET /{object}?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

## {heading(Бакет үшін ACL орнату)[id=s3-instructions-bucket-acl-add]}

{note:info}

Бакетке орнатылған ACL объектінің ACL-іне таралмайды.

{/note}

### {heading(Бакет үшін ACL конфигурациясын орнату)[id=s3-instructions-bucket-acl-add-config]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. {linkto(../../../api/acl#api-spec-s3-acl-request-body)[text=ACL конфигурациясы]} бар файлды дайындаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api put-bucket-acl --bucket <ИМЯ_БАКЕТА>  --access-control-policy file://<ИМЯ_ФАЙЛА>.json --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<ИМЯ_ФАЙЛА>` — ACL конфигурациясы бар файлдың атауы.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакеті үшін ACL орнату командасының мысалы:

   ```console
   aws s3api put-bucket-acl --output text --no-cli-pager --bucket kuber_backup --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   `AllUsers` метатобына оқу (`READ`) құқығын беру үшін JSON форматындағы ACL конфигурация файлының мысалы:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AllUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   {/cut}

   `put-bucket-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-acl.html) қолжетімді.

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-bucket-acl)[text=REST API-нің]} `PUT /?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

### {heading(Бакет үшін алдын ала анықталған ACL орнату)[id=s3-instructions-bucket-acl-add-preset]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. Команданы орындаңыз:

   ```console
   aws s3api put-bucket-acl \
       --bucket <ИМЯ_БАКЕТА> \
       --acl <ПРЕДОПРЕДЕЛЕННЫЙ_ACL> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — бакет үшін орнату қажет {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-pre-set)[text=стандартты ACL-дің]} атауы.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-bucket-acl)[text=REST API-нің]} `PUT /?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

### {heading(Бакет үшін жеке ACL рұқсаттарын орнату)[id=s3-instructions-bucket-acl-add-permission]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. Команданы орындаңыз:

   ```console
   aws s3api put-bucket-acl \
       --bucket <ИМЯ_БАКЕТА> \
       --<ВИД_РАЗРЕШЕНИЯ> <ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<ВИД_РАЗРЕШЕНИЯ>` — келесі нұсқалар қолжетімді:

     - `grant-read` — бакет үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `READ` орнатылады.
     - `grant-write` — бакет үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `WRITE` орнатылады.
     - `grant-read-acp` — бакет үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `READ_ACP` орнатылады.
     - `grant-write-acp` — бакет үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `WRITE_ACP` орнатылады.
     - `grant-full-control` — бакет үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `FULL_CONTROL` орнатылады.

   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — бакет үшін рұқсат берілетін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permittees)[text=рұқсат алушы]}:

     - `id=<ID_ПРОЕКТА>` — жобаның ID-і;
     - `emailaddress=<PID_ПРОЕКТА>` — жобаның PID-і;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — `AuthenticatedUsers` метатобы;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — `AllUsers` метатобы.

     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакеті үшін `AllUsers` метатобына оқу (`READ`) құқығын беру командасының мысалы:

   ```console
   aws s3api put-bucket-acl --bucket kuber_backup --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers --endpoint-url https://hb.vkcloud-storage.ru
   ```
   {/cut}

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-bucket-acl)[text=REST API-нің]} `PUT /?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

## {heading(Объект үшін ACL орнату)[id=s3-instructions-object-acl-add]}

### {heading(Объект үшін ACL конфигурациясын орнату)[id=s3-instructions-object-acl-add-config]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. {linkto(../../../api/acl#api-spec-s3-acl-request-body)[text=ACL конфигурациясы]} бар файлды дайындаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api put-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --access-control-policy file://<ИМЯ_ФАЙЛА>.json --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — ACL орнату қажет объектінің, жолын қоса алғанда, толық атауы.
   - `<ИМЯ_ФАЙЛА>` — ACL конфигурациясы бар файлдың атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — {linkto(../../../concepts/versioning#s3-concepts-versioning)[text=версиялауы]} бар бакеттегі объектінің {linkto(../../../concepts/versioning#s3-concepts-versioning-version-id)[text=нұсқа идентификаторы]}. Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакетіндегі `backups/keycloak/keycloak.tar.gz` объектісі үшін ACL орнату командасының мысалы:

   ```console
   aws s3api put-object-acl --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   {var(s3)} {ifdef(public)}{var(cloud)}-ның барлық жобаларындағы{/ifdef}{ifdef(s3,s3-pdf)}инсталляциясының{/ifdef} барлық авторизацияланған пайдаланушыларына оқу (`READ`) құқығын беру үшін JSON форматындағы ACL конфигурация файлының мысалы:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AuthenticatedUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   {/cut}

   `put-object-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object-acl.html) қолжетімді.

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-object-acl)[text=REST API-нің]} `PUT /{object}?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

### {heading(Объект үшін алдын ала анықталған ACL орнату)[id=s3-instructions-object-acl-add-preset]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. Команданы орындаңыз:

   ```console
   aws s3api put-object-acl \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --acl <ПРЕДОПРЕДЕЛЕННЫЙ_ACL> \
     --version-id <ID_ВЕРСИИ> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — ACL орнату қажет объектінің, жолын қоса алғанда, толық атауы.
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — объект үшін орнату қажет {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-pre-set)[text=стандартты ACL-дің]} атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — {linkto(../../../concepts/versioning#s3-concepts-versioning)[text=версиялауы]} бар бакеттегі объектінің {linkto(../../../concepts/versioning#s3-concepts-versioning-version-id)[text=нұсқа идентификаторы]}. Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-object-acl)[text=REST API-нің]} `PUT /{object}?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}

### {heading(Объект үшін жеке ACL рұқсаттарын орнату)[id=s3-instructions-object-acl-add-permission]}

{tabs}

{tab(AWS CLI)}

1. Әлі орнатылмаған болса, {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}-ді орнатып, баптаңыз.
1. Команданы орындаңыз:

   ```console
   aws s3api put-object-acl \
     --endpoint-url <ENDPOINT_URL> \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --version-id <ID_ВЕРСИИ> \
     <ВИД_РАЗРЕШЕНИЯ> <ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — ACL орнату қажет объектінің, жолын қоса алғанда, толық атауы.
   - `<ВИД_РАЗРЕШЕНИЯ>` — келесі нұсқалар қолжетімді:

     - `grant-read` — объект үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `READ` орнатылады.
     - `grant-write` — объект үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `WRITE` орнатылады.
     - `grant-read-acp` — объект үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `READ_ACP` орнатылады.
     - `grant-write-acp` — объект үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `WRITE_ACP` орнатылады.
     - `grant-full-control` — объект үшін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permissions)[text=рұқсат]} `FULL_CONTROL` орнатылады.

   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — объект үшін рұқсат берілетін {linkto(../../../concepts/access/s3-acl#s3-concepts-acl-permittees)[text=рұқсат алушы]}:

     - `id=<ID_ПРОЕКТА>` — жобаның ID-і;
     - `emailaddress=<PID_ПРОЕКТА>` — жобаның PID-і;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — `AuthenticatedUsers` метатобы;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — `AllUsers` метатобы.

   - (Міндетті емес) `<ID_ВЕРСИИ>` — {linkto(../../../concepts/versioning#s3-concepts-versioning)[text=версиялауы]} бар бакеттегі объектінің {linkto(../../../concepts/versioning#s3-concepts-versioning-version-id)[text=нұсқа идентификаторы]}. Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — {var(s3)} эндпойнтінің адресі. Аккаунттың {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=өңіріне]} сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — {var(s3)} инсталляциясыңызда қолданылатын домендік атауы бар эндпойнт адресі. Атау форматы өзгеше болуы мүмкін. Сілтеменің дәл форматын білу үшін әкімшіңізге хабарласыңыз.
     {/ifdef}

   {cut(Команда мысалы)}

   `kuber_backup` бакетінің `keycloak.tar.gz` объектісі үшін `AllUsers` метатобына оқу (`READ`) құқығын беру командасының мысалы:

   ```console
   aws s3api put-object-acl --endpoint-url https://hb.vkcloud-storage.ru --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers
   ```
   {/cut}

{/tab}

{tab(API)}

Сервистің {linkto(../../../api/acl#api-spec-s3-put-object-acl)[text=REST API-нің]} `PUT /{object}?acl` әдісін пайдаланыңыз.

{/tab}

{/tabs}