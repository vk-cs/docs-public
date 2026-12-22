# Кілттер менеджері {params[number=1;position=prefix;anchor=api-spec-km]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Кілттер менеджерінің](../../../../security/key-manager#security-key-manager) API шифрлау кілттерін және олардың нұсқаларын басқаруға мүмкіндік береді.

<details>
<summary>Эндпоинтті алу, авторизация және аутентификация</summary>


1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app).
1. Егер бұрын жасалмаса, [қосыңыз](../../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) екі факторлы аутентификацияны.
1. Егер бұрын жасалмаса, [қосыңыз](../../rest-api/enable-api#rest-api-enable-activate) API арқылы қолжетімділікті.
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API Endpoints** қойындысына өтіңіз.
1. Кілттер менеджеріне арналған эндпоинтті табыңыз. Егер ол тізімде болмаса, `https://msk.cloud.vk.ru/kms/user/v1/` мекенжайын пайдаланыңыз.
1. [Алыңыз](../../rest-api/case-keystone-token#rest-api-keystone-token) `X-Auth-Token` қолжетімділік токенін.
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/key-manager-api.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/key-manager-api.json)