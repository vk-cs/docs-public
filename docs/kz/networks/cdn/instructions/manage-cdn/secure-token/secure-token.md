# Qauipsiz token қосуды орнату {params[number=1;position=prefix;anchor=cdn-secure-token]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Secure token](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token) опциясы CDN-ресурсының файлдарын қалаусыз жүктеп алудан қорғауға мүмкіндік береді.

## Qauipsiz token қосуды орнату {params[number=1.1;position=prefix;anchor=cdn-secure-token-connect]}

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


1. **Безопасность** қойындысына өтіңіз.
1. **Активировать Secure Token** опциясын қосыңыз.
1. Құпия кілтті енгізіңіз — ұзындығы 6-дан 32 таңбаға дейінгі кездейсоқ таңбалар жиынтығы. Енгізілген құпия кілтті қауіпсіз жерде сақтаңыз.
1. (Опционалды) Белгілі бір IP-мекенжайдан ғана қол жеткізуге рұқсат беру үшін **Добавить IP-адрес к токену** опциясын қосыңыз. IP-мекенжай CDN-ресурсынан тыс, контент көзі орналасқан сайтта [скриптті](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token-ipscripts) орналастыру арқылы беріледі.
1. **Сохранить изменения** батырмасын басыңыз.

</tabpanel>
<tabpanel>



- CDN-ресурсын жасау кезінде [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/` пайдаланыңыз.

- Бар CDN-ресурсы үшін [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}` пайдаланыңыз.

Сұрау денесіндегі `options` блогында `secure_key` параметрлерін орнатыңыз:

- Опцияны қосу үшін `"enabled": true`, өшіру үшін — `"enabled": false` мәнін көрсетіңіз.
- Құпия кілтті орнату үшін `key` параметріне ұзындығы 6-дан 32 таңбаға дейінгі таңбалар жиынтығын енгізіңіз. Мысал: `"key": "examplesecurekey"`.
- Токенге IP-мекенжай қосуды қосу үшін `type` параметріне `2` мәнін енгізіңіз. IP-мекенжай қосуды өшіру үшін `0` мәнін енгізіңіз. Мысалдар: `"type": 2`, `"type": 0`.

Сұрау мысалы:

```json
curl --location --request PUT 'https://kz.cloud.vk.kz/api/cdn/api/v1/projects/examplef8f67/resources/175281' \
--header 'X-Auth-Token: example6UjMOd' \
--header 'Content-Type: application/json' \
--data '{
    "originGroup": 267760,
    "originGroup_name": "exampleorigin",
    "secondaryHostnames": [],
    "options": {
        "secure_key": {
            "enabled": true, 
            "key": "examplesecurekey",
            "type": 2
        }
    }
}'
```

</tabpanel>
</tabs>

<info>


Secure token қосуды орнатқаннан кейін CDN-ресурсының контентіне қол қойылмаған сілтемелер арқылы қол жеткізу мүмкін болмайды.
Контенттің бір бөлігіне кәдімгі сілтемелер арқылы қол жеткізуді ұйымдастыру үшін, ол үшін бөлек [источнигі](../../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups) бар тағы бір ресурс [жасаңыз](../../../../../networks/cdn/instructions/create-resource#cdn-create-resource).

</info>

## Қол қойылған сілтемелер арқылы қол жеткізуді баптау {params[number=1.2;position=prefix;anchor=cdn-secure-token-signed-links-access]}

Баптау пайдаланушылар контентке қол жеткізетін ресурста орындалады:

1. Қол қойылған сілтемені генерациялау үшін ресурсыңызға қажетті [скриптті](../../../../../networks/cdn/concepts/secure-token#cdn-secure-token-scripts) қосыңыз. Скриптті таңдау **Добавить IP-адрес к токену** опциясын қосқаныңызға байланысты.
1. Пайдаланушылар қажетті файлдарға тек қол қойылған сілтемелер арқылы қол жеткізетіндей етіп ресурсыңызды ұйымдастырыңыз. Бұл ретте CDN VK Cloud сервисі бастапқы серверге жүгінген кезде, құпия кілттің бар-жоғына қарамастан, контентке қол жеткізуі тиіс.
