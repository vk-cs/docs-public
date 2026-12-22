# Сервистік тіркелгілер {params[number=1;position=prefix;anchor=api-spec-service-users]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

REST API Service Users [сервистік тіркелгілерді](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts) басқаруды қолдайды:

- сервистік тіркелгілер тізімін көру;
- сервистік тіркелгілерді көру, жасау және жою;
- авторизацияға арналған OpenStack RC-файлын жүктеу.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. API арқылы қолжетімділік әлі қосылмаған болса, оны [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate).
1. Беттің жоғарғы жағындағы пайдаланушы атауын басып, **Жобаның баптаулары** тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. **OpenStack қызметі** блогынан **Service Users** эндпоинтын тауып алыңыз. Ол тізімде болмаса, `https://msk.cloud.vk.ru/service-users/` мекенжайын пайдаланыңыз.
1. `X-Auth-Token` рұқсат токенін [алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token). Сұрауларды жіберуде токенді тақырыпта (header) пайдаланыңыз.
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/api-service-users.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/api-service-users.json)