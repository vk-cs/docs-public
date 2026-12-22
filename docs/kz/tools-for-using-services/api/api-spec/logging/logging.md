# Cloud Logging {params[number=1;position=prefix;anchor=api-spec-logging]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. Жобада Cloud Logging қызметі қосулы екеніне көз жеткізіңіз, қажет болса оны [техникалық қолдау көрсету](/kz/contacts) арқылы қосыңыз.
1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. Егер әлі жасалмаса, API арқылы қолжетімділікті [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. Бет тақырыбындағы пайдаланушы атын басып, **Настройки проекта** тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. Cloud Logging қызметіне арналған эндпоинтті табыңыз. Егер ол тізімде болмаса, `https://mcs.mail.ru/cloudlogs` мекенжайын қолданыңыз.
1. `service_id` мәнін анықтаңыз — ол базалық болуы мүмкін немесе [техникалық қолдау көрсету](/kz/contacts) арқылы жасалған. Базалық мәндер:

   - `default` — әдепкі мән.
   - `databases` — Cloud Databases қызметі ресурстарын логтау.
   - `containers` — Managed Containers қызметі ресурстарын логтау.
   - `vdi` — Cloud Desktop қызметі ресурстарын логтау.

1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token).
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/loggingapi-swagger.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/loggingapi-swagger.json)