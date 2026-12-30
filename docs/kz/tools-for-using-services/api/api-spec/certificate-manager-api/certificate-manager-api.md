# Сертификаттар менеджері {params[number=1;position=prefix;anchor=api-spec-cm]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Сертификаттар менеджерінің](../../../../security/certificate-manager#security-certificate-manager) API сертификаттарды басқаруға мүмкіндік береді: оларды тізбекпен және жеке кілтпен бірге импорттауға, қарауға, экспорттауға және жоюға болады.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. API арқылы қолжетімділік әлі қосылмаған болса, оны [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. Сертификаттар менеджері үшін эндпоинтті табыңыз. Егер ол тізімде болмаса, `https://msk.cloud.vk.ru/kms/user/v1/` мекенжайын пайдаланыңыз.
1. `X-Auth-Token` қолжетімділік токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token).
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/certificate-manager-api.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/certificate-manager-api.json)
