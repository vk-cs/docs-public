# Жариялы DNS аймақтарын басқару {params[number=1;position=prefix;anchor=api-spec-dns]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Жариялы DNS](../../../../../networks/dns/instructions/publicdns#dns-publicdns) REST API ресурстарды басқаруды қолдайды:

- DNS-аймақтары мен олардың жазбаларының тізімдерін көру;
- DNS-аймақтары мен олардың жазбаларын жасау;
- DNS-аймақтары мен олардың жазбаларының параметрлерін көру;
- DNS-аймақтары мен олардың жазбаларын өзгерту;
- DNS-аймақтары мен олардың жазбаларын жою.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. API арқылы қолжетімділік әлі қосылмаған болса, оны [қосыңыз](../../../rest-api/enable-api#rest-api-enable-activate).
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Настройки проекта** тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. **Сервис OpenStack** блогінен **Publicdns** эндпоинтын табыңыз.
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../../rest-api/case-keystone-token#rest-api-keystone-token). Сұраныстар жіберген кезде токенді тақырыпта пайдаланыңыз.

Сұраныс мысалы:

```curl
curl --location "https://mcs.mail.ru/public-dns/v2/dns/" \
--header "X-Auth-Token: gAAAAABlLjgzyxXXXX" \
--header "Content-Type: application/json"
```
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/public-dns-api.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/public-dns-api.json)