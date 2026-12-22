# CDN {params[number=1;position=prefix;anchor=api-spec-cdn]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[CDN](../../../../networks/cdn#cdn) REST API CDN-ресурстарының жұмысын басқаруды және мониторингті қолдайды:

- ағымдағы аккаунттың канондық домендік жазбасын (CNAME) көру;
- дереккөздер топтарын жасау және басқару;
- CDN-ресурстарды жасау және басқару;
- [Let's Encrypt](https://letsencrypt.org/ru/) сертификатын алу және қайтару;
- SSL-сертификаттарды көру, қосу, өзгерту, жою;
- файлдарды CDN-серверге алдын ала жүктеу;
- CDN-сервердің кешін тазарту;
- CDN-ресурстардың жұмыс қабілеттілігін мониторингтеу.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. API арқылы қолжетімділік әлі қосылмаған болса, оны [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. Бет тақырыбындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API арқылы қолжетімділік** қойындысына өтіңіз.
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token). Сұрауларды жіберген кезде токенді тақырыпта пайдаланыңыз.
1. Сұрау жолында `https://msk.cloud.vk.ru/api/cdn/api/v1/` эндпоинтін пайдаланыңыз.

Сұрау мысалы:

```curl
curl --location "https://msk.cloud.vk.ru/api/cdn/api/v1/projects/example4ef0547e5b222f/resources" \
--header "X-Auth-Token: gAAAAABlcqk9GAzdp-XXXX"
```
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/api-cdn.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/api-cdn.json)