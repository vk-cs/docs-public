# Статикалық сайттарды хостингтеу {params[number=1;position=prefix;anchor=s3-instructions-manage-static-site]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage [бакетті](../../concepts/about#s3-concepts-about-bucket) [статикалық сайтты хостингтеу](../../concepts/static-site-hosting#s3-concepts-static-site-hosting) үшін пайдалануға мүмкіндік береді.

## Статикалық сайттың конфигурациясын алу {params[number=1.1;position=prefix;anchor=s3-instructions-manage-static-site-view]}

1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны мына команданың көмегімен алыңыз:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясын алу қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

## Статикалық сайттың жаңа конфигурациясын орнату {params[number=1.2;position=prefix;anchor=s3-instructions-manage-static-site-setup]}

<warn>



Жаңа [конфигурацияны](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) орнату бар конфигурацияны қайта жазады. Бар конфигурацияның параметрлерін өзгерту үшін оны [өңдеңіз](#s3-instructions-manage-static-site-edit).

</warn>

1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз, егер ол әлі орнатылмаған болса.
1. Жаңа бакетті [жасаңыз](../buckets/create-bucket#s3-instructions-create-bucket).
1. Егер бұрын жасалмаса, бакет үшін `public-read` ACL конфигурациясын [орнатыңыз](../access-management/acl#s3-instructions-object-acl-add-preset). Бұл нысандарға публичтік қолжетімділік үшін қажет, әйтпесе сұраныстар `403` қатесімен аяқталады.
1. Жаңа `<КОНФИГУРАЦИЯ>.json` конфигурация файлын жасаңыз.
1. Файлда статикалық сайттың [конфигурациясын](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) көрсетіңіз.
1. Жаңа конфигурацияны мына команданың көмегімен жүктеңіз:

   ```console
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясын орнату қажет бакеттің атауы.
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы статикалық сайттың конфигурация файлының атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

1. Статикалық сайттың бетіне өтіңіз:

   ```text
   https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
   ```


   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясы орнатылған бакеттің атауы;


   - `<ENDPOINT_HOSTNAME>` — VK Object Storage сервисінің хост атауы, аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions) сәйкес болуы тиіс:

     - `hb.vkcloud-storage.ru` немесе `hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     
   - `<PREFIX>` — индекстік беттің нысан кілтінің префиксі. Бос болуы мүмкін.

## Статикалық сайттың конфигурациясын өңдеу {params[number=1.3;position=prefix;anchor=s3-instructions-manage-static-site-edit]}

1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны мына команданың көмегімен локальді `<КОНФИГУРАЦИЯ>.json` файлына сақтаңыз:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --output json --endpoint-url <ENDPOINT_URL> > <КОНФИГУРАЦИЯ>.json
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясын өңдеу қажет бакеттің атауы.
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы статикалық сайттың конфигурация файлының атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

1. `<КОНФИГУРАЦИЯ>.json` файлына қажетті өзгерістерді енгізіңіз. Қажет болған жағдайда [конфигурацияның](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) басқа параметрлерін орнатыңыз.
1. Жаңа конфигурацияны орнатыңыз:

   ```shell
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясын орнату қажет бакеттің атауы.
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы статикалық сайттың конфигурация файлының атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     

## Статикалық сайттың конфигурациясын жою {params[number=1.4;position=prefix;anchor=s3-instructions-manage-static-site-delete]}

1. [AWS CLI](../../connect/s3-cli#s3-connect-cli) орнатыңыз және баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны мына команданың көмегімен жойыңыз:

   ```shell
   aws s3api delete-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — статикалық сайттың конфигурациясын жою қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     