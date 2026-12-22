# Биллинг {params[number=1;position=prefix;anchor=api-spec-billing]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

**Биллинг** қызметінің API көмегімен VK Cloud жобасының [балансын](../../../../intro/billing/concepts/balance#billing-balance) біле аласыз немесе ресурстарды тұтыну туралы [гранулярлық есепті](../../../../intro/billing/concepts/balance#billing-details) ала аласыз.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. API арқылы қолжетімділік әлі қосылмаған болса, оны [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token). Сұрауларды жіберген кезде токенді заголовкта пайдаланыңыз.
1. Сұрау жолында `https://msk.cloud.vk.ru/billing/public/v1/projects/<PID_ПРОЕКТА>/balances/amount` эндпоинтін қолданыңыз, өз жобаның [идентификаторын](/kz/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage#vk-cloud-account-project-pid) (PID) көрсете отырып.

Сұрау мысалы: 

```console
curl -X GET "https://msk.cloud.vk.ru/billing/public/v1/projects/mcs1234567890/balances/amount" \
-H "X-Auth-Token: abcdef1234567890"
```
</details>

<info>


JSON пішіміндегі бастапқы спецификацияны [сілтеме](assets/api-billing.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/api-billing.json)