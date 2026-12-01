# {heading(Cloud Audit)[id=api-spec-audit]}

{include(/kz/_includes/_translated_by_ai.md)}

[Cloud Audit](/kz/monitoring-services/event-log) API аудит оқиғаларын оқуға мүмкіндік береді: белгілі бір кезең үшін жоба, көз, ресурс, маңыздылық деңгейі және басқа параметрлер бойынша сүзгіленген оқиғалар тізімін алу, сондай-ақ оқиғаларды TSV форматында экспорттау.

{cut(Endpoint алу, авторизация және аутентификация)}

1. [Өтіңіз](https://kz.cloud.vk.kz/app) {var(cloud)} жеке кабинетіне.
1. Егер бұл әлі жасалмаса, [екі факторлы аутентификацияны қосыңыз](/kz/access/iam/instructions/manage-2fa).
1. Егер бұл әлі жасалмаса, [API арқылы қолжетімділікті қосыңыз](/kz/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. Жеке кабинеттегі API Endpoints тізімінен қажетті endpoint-ті табыңыз. Егер ол тізімде болмаса, `https://msk.cloud.vk.com/audit/reader/v2/` мекенжайын пайдаланыңыз.
1. `X-Auth-Token` [қолжетімділік токенін алыңыз](/kz/tools-for-using-services/api/rest-api/case-keystone-token).

{/cut}

{note:info}

JSON форматындағы бастапқы спецификацияны [сілтеме](assets/audit-api-swagger.json "download") арқылы жүктеп ала аласыз.

{/note}

![{swagger}](assets/audit-api-swagger.json)
