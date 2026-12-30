# VK Капча {params[number=1;position=prefix;anchor=api-spec-captcha]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Капча API пайдаланушы тексеруден өткенін растайтын токенді валидациялауға және капча-сессиясын жасауға мүмкіндік береді.

<details>
<summary>Эндпоинт пен сервистік токенді алу</summary>


1. VK Капчаға кіру үшін `service_token` сервистік токенін алыңыз. Ол үшін [сервисті Marketplace арқылы орнатыңыз](/kz/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start).

   
   <err>

   
   Токенді ашық қолжетімді жерге жарияламаңыз және ешкімге бермеңіз, әсіресе сервисі қосқанда домендер мен IP-адрестер тізімін шектемеген болсаңыз. Оны пайдаланып, алаяқтар сервиске сіздің есебіңізден қол жеткізе алады.
   

   </err>
   

1. Эндпоинтті пайдаланыңыз: `https://api.vk.ru/method`.
</details>

<info>


JSON форматындағы бастапқы спецификацияны [сілтеме](assets/captcha-api.json "download") арқылы жүктеп алуға болады.

</info>

![{swagger}](assets/captcha-api.json)