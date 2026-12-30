# Рұқсаттарды басқару тізімдері {params[number=1;position=prefix;anchor=s3-instructions-acl]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Бакеттің ACL-ін алу {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Бұрын орындалмаса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api get-bucket-acl --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL-і алу қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


   `kuber_backup` бакетінің ACL-ін шығару командасының мысалы:

   ```console
   aws s3api get-bucket-acl --output text --no-cli-pager --bucket kuber_backup --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   `get-bucket-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-acl.html) қолжетімді.

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-get-bucket-acl) `GET /?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

## Объектінің ACL-ін алу {params[number=1.2;position=prefix;anchor=s3-instructions-object-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api get-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — жолын қоса алғанда объектінің толық атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


   `kuber_backup` бакетіндегі `backups/keycloak/keycloak.tar.gz` объектісінің ACL-ін шығару командасының мысалы:

   ```console
   aws s3api get-object-acl --output text --no-cli-pager --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   `get-object-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object-acl.html) қолжетімді.

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-get-object-acl) `GET /{object}?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

## Бакет үшін ACL орнату {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-acl-add]}

<info>



Бакетке орнатылған ACL объектінің ACL-іне таралмайды.

</info>

### Бакет үшін ACL конфигурациясын орнату {params[number=1.3.1;position=prefix;anchor=s3-instructions-bucket-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
1. [ACL конфигурациясы](../../../api/acl#api-spec-s3-acl-request-body) бар файлды дайындаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api put-bucket-acl --bucket <ИМЯ_БАКЕТА>  --access-control-policy file://<ИМЯ_ФАЙЛА>.json --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<ИМЯ_ФАЙЛА>` — ACL конфигурациясы бар файлдың атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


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
   
   </details>

   `put-bucket-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-acl.html) қолжетімді.

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-bucket-acl) `PUT /?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

### Бакет үшін алдын ала анықталған ACL орнату {params[number=1.3.2;position=prefix;anchor=s3-instructions-bucket-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
1. Команданы орындаңыз:

   ```console
   aws s3api put-bucket-acl \
       --bucket <ИМЯ_БАКЕТА> \
       --acl <ПРЕДОПРЕДЕЛЕННЫЙ_ACL> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — ACL орнату қажет бакеттің атауы.
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — бакет үшін орнату қажет [стандартты ACL-дің](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set) атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-bucket-acl) `PUT /?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

### Бакет үшін жеке ACL рұқсаттарын орнату {params[number=1.3.3;position=prefix;anchor=s3-instructions-bucket-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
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

     - `grant-read` — бакет үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ` орнатылады.
     - `grant-write` — бакет үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE` орнатылады.
     - `grant-read-acp` — бакет үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ_ACP` орнатылады.
     - `grant-write-acp` — бакет үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE_ACP` орнатылады.
     - `grant-full-control` — бакет үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `FULL_CONTROL` орнатылады.

   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — бакет үшін рұқсат берілетін [рұқсат алушы](../../../concepts/access/s3-acl#s3-concepts-acl-permittees):

     - `id=<ID_ПРОЕКТА>` — жобаның ID-і;
     - `emailaddress=<PID_ПРОЕКТА>` — жобаның PID-і;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — `AuthenticatedUsers` метатобы;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — `AllUsers` метатобы.

   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


   `kuber_backup` бакеті үшін `AllUsers` метатобына оқу (`READ`) құқығын беру командасының мысалы:

   ```console
   aws s3api put-bucket-acl --bucket kuber_backup --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-bucket-acl) `PUT /?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

## Объект үшін ACL орнату {params[number=1.4;position=prefix;anchor=s3-instructions-object-acl-add]}

### Объект үшін ACL конфигурациясын орнату {params[number=1.4.1;position=prefix;anchor=s3-instructions-object-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
1. [ACL конфигурациясы](../../../api/acl#api-spec-s3-acl-request-body) бар файлды дайындаңыз.
1. Консольде команданы орындаңыз:

   ```console
   aws s3api put-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --access-control-policy file://<ИМЯ_ФАЙЛА>.json --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Мұнда:

   - `<ИМЯ_БАКЕТА>` — объект орналасқан бакеттің атауы.
   - `<КЛЮЧ_ОБЪЕКТА>` — ACL орнату қажет объектінің, жолын қоса алғанда, толық атауы.
   - `<ИМЯ_ФАЙЛА>` — ACL конфигурациясы бар файлдың атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


   `kuber_backup` бакетіндегі `backups/keycloak/keycloak.tar.gz` объектісі үшін ACL орнату командасының мысалы:

   ```console
   aws s3api put-object-acl --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   VK Object Storage VK Cloud-ның барлық жобаларындағы барлық авторизацияланған пайдаланушыларына оқу (`READ`) құқығын беру үшін JSON форматындағы ACL конфигурация файлының мысалы:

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
   
   </details>

   `put-object-acl` командасы туралы толық ақпарат [әзірлеуші сайтында](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object-acl.html) қолжетімді.

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-object-acl) `PUT /{object}?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

### Объект үшін алдын ала анықталған ACL орнату {params[number=1.4.2;position=prefix;anchor=s3-instructions-object-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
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
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — объект үшін орнату қажет [стандартты ACL-дің](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set) атауы.
   - (Міндетті емес) `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-object-acl) `PUT /{object}?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>

### Объект үшін жеке ACL рұқсаттарын орнату {params[number=1.4.3;position=prefix;anchor=s3-instructions-object-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Әлі орнатылмаған болса, [AWS CLI](../../../connect/s3-cli#s3-connect-cli)-ді орнатып, баптаңыз.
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

     - `grant-read` — объект үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ` орнатылады.
     - `grant-write` — объект үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE` орнатылады.
     - `grant-read-acp` — объект үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ_ACP` орнатылады.
     - `grant-write-acp` — объект үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE_ACP` орнатылады.
     - `grant-full-control` — объект үшін [рұқсат](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `FULL_CONTROL` орнатылады.

   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — объект үшін рұқсат берілетін [рұқсат алушы](../../../concepts/access/s3-acl#s3-concepts-acl-permittees):

     - `id=<ID_ПРОЕКТА>` — жобаның ID-і;
     - `emailaddress=<PID_ПРОЕКТА>` — жобаның PID-і;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — `AuthenticatedUsers` метатобы;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — `AllUsers` метатобы.

   - (Міндетті емес) `<ID_ВЕРСИИ>` — [версиялауы](../../../concepts/versioning#s3-concepts-versioning) бар бакеттегі объектінің [нұсқа идентификаторы](../../../concepts/versioning#s3-concepts-versioning-version-id). Егер `--version-id` параметрі көрсетілмесе, ағымдағы нұсқа қолданылады.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірі үшін;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірі үшін.
     

   <details>
   <summary>Команда мысалы</summary>


   `kuber_backup` бакетінің `keycloak.tar.gz` объектісі үшін `AllUsers` метатобына оқу (`READ`) құқығын беру командасының мысалы:

   ```console
   aws s3api put-object-acl --endpoint-url https://hb.vkcloud-storage.ru --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers
   ```
   
   </details>

</tabpanel>
<tabpanel>



Сервистің [REST API-нің](../../../api/acl#api-spec-s3-put-object-acl) `PUT /{object}?acl` әдісін пайдаланыңыз.

</tabpanel>
</tabs>