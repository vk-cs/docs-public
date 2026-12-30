# SSL-сертификатты пайдалану {params[number=1;position=prefix;anchor=cdn-ssl]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<info>


SSL-сертификаттарды басқару [тиісті бөлімде](../../../../../networks/cdn/instructions/manage-certificates#cdn-manage-certificates) толығырақ сипатталған.

</info>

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


1. **Основные настройки** қойындысына өтіңіз.
1. **SSL-сертификат** параметрінде SSL-сертификатты пайдалануға жауап беретін опцияны таңдаңыз:

    - **Не использовать** — сертификат пайдаланылмайды: дербес домендерге тек HTTP арқылы ғана жүгінуге болады.
    - **(По умолчанию) Let's Encrypt** — тегін [Let's Encrypt](https://letsencrypt.org) сертификаты пайдаланылады. Сертификат CDN-ресурсы жасалғаннан кейін, бастапқы серверлер қолжетімді болып, DNS-та дербес домендер үшін CNAME-жазбаларына қатысты өзгерістер таралған кезде жасалады. Әдетте бұл 30 минутқа дейін созылады. Бұл опцияны таңдағанда [Доступ к контенту конечным пользователям](../../../../../networks/cdn/instructions/manage-cdn/enable-cdn#cdn-enable-cdn) опциясын да қосу қажет.
    - **Свой сертификат** — ашылмалы тізімнен таңдалған сертификат пайдаланылады. Сертификат таңдауға қолжетімді болуы үшін, оны [сертификаттар қоймасына қосыңыз](../../../../../networks/cdn/instructions/manage-certificates#cdn-manage-certificates).
1. **Сохранить изменения** батырмасын басыңыз.

</tabpanel>
<tabpanel>




- CDN-ресурсын жасау кезінде [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/` пайдаланыңыз.

- Бар CDN-ресурсы үшін [әдісті](/kz/tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}` пайдаланыңыз.


Сұрау денесінде мына параметрлерді жазыңыз:

- SSL-сертификатты пайдаланбау және дербес домендерге тек HTTP арқылы жүгіну үшін `"sslEnabled": false` параметрін көрсетіңіз.
- Тегін [Let's Encrypt](https://letsencrypt.org) сертификатын пайдалану үшін `"sslEnabled": true` параметрін көрсетіп, сертификатты жаңарту параметрлерін орнатыңыз:

  - `"ssl_automated": true` — Let’s Encrypt сертификатының қолданылу мерзімі аяқталғаннан кейін ол автоматты түрде жаңартылады;
  - `"ssl_automated": false` — Let’s Encrypt сертификаты автоматты түрде жаңартылмайды.

  Let's Encrypt сертификатын жасау немесе баптау үшін **Сертификаты Let's Encrypt** бөлімінің [методтарын](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) пайдаланыңыз.

- Өз SSL-сертификатыңызды пайдалану үшін `"sslEnabled": true` параметрін көрсетіңіз, сондай-ақ `sslData` параметрінде сертификат идентификаторын жазыңыз. Өз сертификатыңызды жасау немесе баптау үшін **SSL-Сертификаты** бөлімінің [методтарын](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) пайдаланыңыз.

Өз SSL-сертификатыңызды пайдалану үшін сұрау мысалы:

```json
curl --location --request PUT 'https://kz.cloud.vk.kz/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "sslEnabled": true,
    "sslData": 42,
}'
```

</tabpanel>
</tabs>
