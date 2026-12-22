# CDN-ресурсын қосу және өшіру {params[number=1;position=prefix;anchor=cdn-enable-cdn]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

**Контентке соңғы пайдаланушылардың қол жеткізуі** опциясы CDN-ресурсының қолжетімділігіне әсер етеді:

- Егер опция өшірілсе, CDN-ресурсы `Приостановлен` күйіне өтеді және контент [тұтынушыларға](../../../../../networks/dns/concepts#cdn-about) жеткізілмейді.
- Егер опция қосылса, CDN-ресурсы `Активен` күйіне өтеді және контент тұтынушыларға жеткізіледі.

CDN-ресурсын қосу үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Өтіңіз](https://mcs.mail.ru/app/) в VK Cloud жеке кабинетіне.
1. Қажетті CDN-ресурс орналасқан жобаны таңдаңыз.
1. **CDN → CDN-ресурсы** бөліміне өтіңіз.
1. Тізімнен қажетті дербес доменнің атауын басыңыз.


1. **Негізгі баптаулар** қойындысына өтіңіз.
1. **Контентке соңғы пайдаланушылардың қол жеткізуі** опциясын қосыңыз.
1. **Өзгерістерді сақтау** батырмасын басыңыз.

</tabpanel>
<tabpanel>




- CDN-ресурсын жасау кезінде [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/` пайдаланыңыз.

- Бар CDN-ресурсы үшін [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}` пайдаланыңыз.


Сұрау денесінде `active` параметрінде мына мәнді көрсетіңіз:

- `true` — ресурс белсенді, контент беріледі;
- `false` — ресурс уақытша тоқтатылған, контент берілмейді.

CDN-ресурсын уақытша тоқтатуға арналған сұрау мысалы:

```json
curl --location --request PUT 'https://kz.cloud.vk.kz/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "active": false
}'
```

</tabpanel>
</tabs>