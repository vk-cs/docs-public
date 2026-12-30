# Cloud Audit {params[number=1;position=prefix;anchor=api-spec-audit]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Cloud Audit](/kz/monitoring-services/event-log) API аудит оқиғаларын оқуға мүмкіндік береді: белгілі бір кезең үшін жоба, көз, ресурс, маңыздылық деңгейі және басқа параметрлер бойынша сүзгіленген оқиғалар тізімін алу, сондай-ақ оқиғаларды TSV форматында экспорттау.

<details>
<summary>Endpoint алу, авторизация және аутентификация</summary>


1. [Өтіңіз](https://kz.cloud.vk.kz/app) VK Cloud жеке кабинетіне.
1. Егер бұл әлі жасалмаса, [екі факторлы аутентификацияны қосыңыз](/kz/access/iam/instructions/manage-2fa).
1. Егер бұл әлі жасалмаса, [API арқылы қолжетімділікті қосыңыз](/kz/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. Жеке кабинеттегі API Endpoints тізімінен қажетті endpoint-ті табыңыз. Егер ол тізімде болмаса, `https://msk.cloud.vk.com/audit/reader/v2/` мекенжайын пайдаланыңыз.
1. `X-Auth-Token` [қолжетімділік токенін алыңыз](/kz/tools-for-using-services/api/rest-api/case-keystone-token).
</details>

<info>



JSON форматындағы бастапқы спецификацияны [сілтеме](assets/audit-api-swagger.json "download") арқылы жүктеп ала аласыз.

</info>

![{swagger}](assets/audit-api-swagger.json)
