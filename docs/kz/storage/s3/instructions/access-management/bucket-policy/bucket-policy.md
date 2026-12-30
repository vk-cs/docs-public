# Кіру саясаты {params[number=1;position=prefix;anchor=s3-instructions-bucket-policy]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage [бакетке](../../../concepts/about#s3-concepts-about-bucket) және [объектілерге](../../../concepts/about#s3-concepts-about-object) кіруді [кіру саясаты](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy) арқылы баптауға мүмкіндік береді.

<info>


Бакеттің кіру саясаттарын Terraform арқылы басқару үшін алдымен жеке кабинетте [кіру саясаттарын қосыңыз](#s3-instructions-bucket-policy-enable-and-disable).

</info>

## Кіру саясатын қосу және өшіру {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-policy-enable-and-disable]}


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Қажетті бакет үшін ![more-icon](../../../assets/more-icon.svg "inline") басып, **Баптаулар** тармағын таңдаңыз.
1. **Кіру саясаттары** қойындысына өтіңіз.
1. **Редактировать Bucket Policy** түймесін басыңыз.
1. Кіру саясаттарын қосыңыз немесе өшіріңіз.

## ACL қосу және өшіру {params[number=1.2;position=prefix;anchor=s3-instructions-bucket-acl-enable-and-disable]}


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).


1. Қажетті орналасқан жобаны таңдаңыз.
1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. Қажетті бакет үшін ![more-icon](../../../assets/more-icon.svg "inline") басып, **Баптаулар** тармағын таңдаңыз.
1. **Кіру саясаттары** қойындысына өтіңіз.
1. **Редактировать Ownership control ACL** түймесін басыңыз.
1. **Кіруді басқару тізімдері (ACL)** опциясын қосыңыз немесе өшіріңіз.

## Кіру саясатының ағымдағы конфигурациясын сұрау {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-policy-view]}

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны команданың көмегімен алыңыз:

   ```console
   aws s3api get-bucket-policy \
     --bucket <БАКЕТ_АТЫ> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қолжетімділік саясатының конфигурациясын алу қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     {/ifdef}

## Кіру саясатының жаңа конфигурациясын орнату {params[number=1.4;position=prefix;anchor=s3-instructions-bucket-policy-setup]}

<warn>



Жаңа [конфигурацияны](../../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) орнату бар конфигурацияны қайта жазады. Бұрыннан бар конфигурацияның параметрлерін өзгерту үшін оны [өңдеңіз](#s3-instructions-bucket-policy-edit).

</warn>

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Жаңа `<КОНФИГУРАЦИЯ>.json` конфигурация файлын жасаңыз.
1. Файлда кіру саясатының [конфигурациясын](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config) көрсетіңіз.
1. Жаңа конфигурацияны команданың көмегімен жүктеп салыңыз:

   ```console
   aws s3api put-bucket-policy \
     --bucket <БАКЕТ_АТЫ> \
     --policy=file://<КОНФИГУРАЦИЯ>.json
     --endpoint <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қолжетімділік саясатының конфигурациясын орнату қажет бакеттің атауы.
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы қолжетімділік саясаты конфигурациясы файлының атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     {/ifdef}

## Кіру саясатының конфигурациясын өңдеу {params[number=1.5;position=prefix;anchor=s3-instructions-bucket-policy-edit]}

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны команданың көмегімен `<КОНФИГУРАЦИЯ>.json` файлына жергілікті сақтаңыз:

   ```console
   aws s3api get-bucket-policy \
     --bucket <БАКЕТ_АТЫ> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL> \
     > <КОНФИГУРАЦИЯ>.json
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қолжетімділік саясатының конфигурациясын өңдеу қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     {/ifdef}
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы кіру саясатының конфигурация файлының атауы.

1. `<КОНФИГУРАЦИЯ>.json` файлына қажетті өзгерістер енгізіңіз. Қажет болса, [конфигурацияның](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config) басқа параметрлерін орнатыңыз.
1. Жаңа конфигурацияны орнатыңыз:

   ```shell
   aws s3api put-bucket-policy \
     --bucket <БАКЕТ_АТЫ> \
     --policy=file://<КОНФИГУРАЦИЯ>.json
     --endpoint <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қолжетімділік саясатының конфигурациясын орнату қажет бакеттің атауы.
   - `<КОНФИГУРАЦИЯ>` — JSON форматындағы қолжетімділік саясаты конфигурациясы файлының атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     {/ifdef}

## Кіру саясатының конфигурациясын жою {params[number=1.6;position=prefix;anchor=s3-instructions-bucket-policy-delete]}

1. [AWS CLI](../../../connect/s3-cli#s3-connect-cli) орнатып, баптаңыз, егер ол әлі орнатылмаған болса.
1. Конфигурацияны команданың көмегімен жойыңыз:

   ```shell
   aws s3api delete-bucket-policy \
     --bucket <БАКЕТ_АТЫ> \
     --endpoint <ENDPOINT_URL>
   ```

   Мұнда:

   - `<ИМЯ_БАКЕТА>` — қолжетімділік саясатының конфигурациясын жою қажет бакеттің атауы.
   - `<ENDPOINT_URL>` — VK Object Storage эндпойнтінің адресі. Аккаунттың [өңіріне](/kz/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) сәйкес болуы тиіс:

     - `https://hb.vkcloud-storage.ru` немесе `https://hb.ru-msk.vkcloud-storage.ru` — Мәскеу өңірінің домені;
     - `https://hb.kz-ast.vkcloud-storage.ru` — Қазақстан өңірінің домені.
     {/ifdef}