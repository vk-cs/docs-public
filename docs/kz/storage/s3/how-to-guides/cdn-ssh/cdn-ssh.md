# Astro-сайтын нысаналық қоймада CDN арқылы орналастыру {params[number=1;position=prefix;anchor=cdn-ssh]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Object Storage және CDN көмегімен Astro фреймворкіндегі статикалық сайтты жаһандық контент жеткізумен және төмен кешігуге ие түрде орналастыруға болады. Нысаналық қойма фронтенд үшін serverless-хостинг рөлін атқарады, ал CDN edge-серверлерде кэштеуді және контентті HTTPS арқылы жеткізуді қамтамасыз етеді.

Мысал ретінде келесі деректер қолданылады:

- Бакет атауы: `astro-site-bucket`
- Сайттың домен атауы: `astro.example.com`
- Жинақталған жобаның директориясы: `./dist`
- Қойманың эндпоинті: `https://hb.ru-msk.vkcloud-storage.ru`

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=cdn-ssh-prepare]}

1. AWS CLI [орнатылғанын және бапталғанын](../../connect/s3-cli#s3-connect-cli) тексеріңіз.
1. Келесі параметрлерімен VK Object Storage [бакет жасаңыз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket):

   - Атауы: `astro-site-bucket`. Бакет атауы [атау ережелеріне](../../concepts/about#s3-concepts-about-bucket-naming) сәйкес болуы тиіс.
   - Сақтау класы: `Hotbox` — көптеген файлдарды жылдам таратуға жарамды.

1. Егер әлі орнатылмаған болса, [Node.js](https://nodejs.org/) 18 нұсқасын немесе одан жаңалауын орнатыңыз.
1. Astro жобасын жасаңыз:

   ```console
   npm create astro@latest
   ```

1. `astro.example.com` доменінің DNS-жазбаларын басқаруға қолжетімділігіңіз бар екенін тексеріңіз.

## 1. Astro-жобасын жинаңыз {params[number=1.2;position=prefix;anchor=cdn-ssh-step1]}

1. Astro жобасының директориясына өтіңіз.
1. `astro.config.mjs` файлында статикалық шығу бапталғанын тексеріңіз:

   ```javascript
   import { defineConfig } from 'astro/config';

   export default defineConfig({
     output: 'static',
   });
   ```

1. Жобаны жинаңыз:

   ```console
   npm run build
   ```

   `./dist` директориясында сайттың статикалық файлдары пайда болады: `index.html`, қате беттері, суреттер, CSS және JavaScript файлдары.

1. `./dist` түбірінде `index.html` және `404.html` файлдары бар екенін тексеріңіз. Егер `404.html` файлы автоматты түрде жасалмаған болса, оны қолмен жасаңыз.

## 2. Статикалық сайтты хостингке арналған бакетті баптаңыз {params[number=1.3;position=prefix;anchor=cdn-ssh-step2]}

Статикалық сайт конфигурациясын [баптаңыз](../../instructions/manage-static-site#s3-instructions-manage-static-site-setup). Конфигурацияда бакет үшін индекстік құжатты және қате бетін көрсетіңіз. 
Бұл [конфигурация файлы](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) арқылы немесе бірден AWS CLI командасында жасалуы мүмкін:

```console
aws s3api put-bucket-website \
  --bucket astro-site-bucket \
  --website-configuration '{"IndexDocument":{"Suffix":"index.html"},"ErrorDocument":{"Key":"404.html"}}' \
  --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
```

Мұнда:

- `index.html` — бакет түбіріне өткенде берілетін құжат.
- `404.html` — 404 қатесі кезінде берілетін құжат.

Конфигурация бапталғаннан кейін статикалық сайт келесі мекенжай бойынша қолжетімді болады: `https://astro-site-bucket.hb-website.hb.ru-msk.vkcloud-storage.ru`

<info>


VK Object Storage қызметіндегі веб-сайттарды статикалық хостинг HTTP арқылы қолжетімді. HTTPS арқылы қолжетімділік [CDN-ресурсын баптау](#cdn-ssh-step5) кезінде орнатылады.

</info>

## 3. Қолжетімділік құқықтарын және CORS баптаңыз {params[number=1.4;position=prefix;anchor=cdn-ssh-step3]}

1. Сайт нысандарына жалпыхалықтық оқу қолжетімділігін баптаңыз. Әдістердің бірін қолданыңыз.

   <tabs>
   <tablist>
   <tab>Қолжетімділік саясаты (ұсынылады)</tab>
   <tab>ACL</tab>
   </tablist>
   <tabpanel>
   
   

   1. Нысандарды анонимді оқуға рұқсат беретін саясаты бар `policy.json` файлын жасаңыз:

      ```json
      {
      "Version": "2012-10-17",
      "Statement": [
         {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": ["arn:aws:s3:::astro-site-bucket/*"]
         }
      ]
      }
      ```

   1. Саясатты қолданыңыз:

      ```console
      aws s3api put-bucket-policy \
      --bucket astro-site-bucket \
      --policy file://policy.json \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бакет үшін `public-read` стандартты ACL орнатыңыз:

   ```console
   aws s3api put-bucket-acl \
     --bucket astro-site-bucket \
     --acl public-read \
     --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Нысандарды жүктеген кезде әр нысан оқуға қолжетімді болуы үшін `--acl public-read` жалаушасын да көрсетіңіз.
   
   
   </tabpanel>
   </tabs>

   <warn>

   
   Оқуға арналған жалпыхалықтық қолжетімділік кез келген пайдаланушыға бакеттен нысандарды жүктеп алуға мүмкіндік береді. Осы бакетке құпия деректерді жүктемеңіз. Бакетпен операциялардың төлемі оның иесіне жүктеледі.
   

   </warn>

1. Егер сайт қоймадағы ресурстарға кросс-домендік сұраныстар жасаса, бакет үшін [CORS баптаңыз](../../instructions/access-management/cors#s3-instructions-cors-add).

   CORS XML-конфигурациясының мысалы:

   ```xml
   <CORSConfiguration>
     <CORSRule>
       <AllowedOrigin>https://astro.example.com</AllowedOrigin>
       <AllowedMethod>GET</AllowedMethod>
       <AllowedMethod>HEAD</AllowedMethod>
       <AllowedHeader>*</AllowedHeader>
       <MaxAgeSeconds>3000</MaxAgeSeconds>
     </CORSRule>
   </CORSConfiguration>
   ```

   Мұнда:

   - `AllowedOrigin` — бакетке сұраныстар жасауға рұқсат етілген сайт домені.
   - `AllowedMethods` — сұраныстарда рұқсат етілген HTTP-әдістер.
   - `MaxAgeSeconds` — алдын ала сұраныс нәтижелерін браузерде кэштеу уақыты.

## 4. Сайт файлдарын бакетке жүктеңіз {params[number=1.5;position=prefix;anchor=cdn-ssh-step4]}

1. AWS CLI көмегімен `./dist` директориясының мазмұнын бакетпен синхрондаңыз:

   ```console
   aws s3 sync ./dist s3://astro-site-bucket \
     --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда тек жаңа және өзгертілген файлдарды жүктейді, бұл қайта деплойлауды жылдамдатады.

   <info>

   
   Синхрондау үшін rclone немесе [файлдық менеджерлер](../../connect/s3-file-managers#s3-connect-file-managers) (CyberDuck, WinSCP) де қолдануға болады.
   

   </info>

1. Файлдар жүктелгенін тексеріңіз:

   ```console
   aws s3 ls s3://astro-site-bucket \
     --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

## 5. CDN қосыңыз және домен байланыстырыңыз {params[number=1.6;position=prefix;anchor=cdn-ssh-step5]}

1. `astro-site-bucket` бакетінің интерфейсі арқылы CDN-ресурсын [жасаңыз](../../../../networks/cdn/instructions/create-resource#cdn-create-resource-bucket-ui). Параметрлерде көрсетіңіз:

   * **Жеке домен**:`astro.example.com`.
   * **Кэштің өмір сүру уақыты**: `4`. Статикалық сайт үшін `1`-ден `7` күнге дейінгі мәнді көрсеткен ұсынылады.

1. Әрі қарай баптау үшін **CDN** бөліміне өту үшін **CDN-ресурсіне өту** түймесін басыңыз.
1. CDN-ресурсының қызметтік домен атауын сақтаңыз (мысалы, `cl-541e19d9.service.cdn.msk.vkcs.cloud`) — ол CNAME-жазбасын жасау үшін қажет болады.
1. Соңғы пайдаланушыларға контентке қолжетімділікті [қосыңыз](../../../../networks/cdn/instructions/manage-cdn/enable-cdn#cdn-enable-cdn). Бұл кейін [Let's Encrypt](https://letsencrypt.org/ru/) SSL-сертификаты ретінде таңдау мүмкіндігі үшін қажет.
1. Пайдаланушыларға деректерді қауіпсіз жеткізу үшін CDN-ресурсы үшін дереккөзбен өзара әрекеттесу хаттамасы ретінде HTTPS [таңдаңыз](../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-protocol). Бұл Let's Encrypt SSL-сертификаты ретінде қолдану үшін де қажет.
1. CDN-ресурсының шифрлау баптауларында **Let's Encrypt** опциясын таңдаңыз — CNAME-жазбалары DNS-те таралғаннан кейін (әдетте 30 минутқа дейін) автоматты түрде жасалатын тегін SSL-сертификаты қолданылады.
SSL-сертификаттарын басқару туралы толығырақ — [SSL-сертификатын қолдану](../../../../networks/cdn/instructions/manage-cdn/ssl#cdn-ssl) бөлімінде.
1. DNS-жазбасын баптаңыз: `astro.example.com` домені үшін CNAME-жазбасын жасаңыз, псевдоним ретінде сақталған CDN-ресурсының қызметтік домен атауын көрсетіңіз. Егер VK Cloud DNS қызметі қолданылса, [DNS-жазбаларын қосу нұсқаулығын](../../../../networks/dns/instructions/publicdns/records#dns-records-add) орындаңыз.

## 6. Кэштеу ережелерін баптаңыз {params[number=1.7;position=prefix;anchor=cdn-ssh-step6]}

CDN-ресурсында кэштеуді [баптаңыз](../../../../networks/cdn/instructions/manage-cdn/caching#cdn-caching-cdn-resource). Әртүрлі контент түрлері үшін ұсынылатын TTL мәндері туралы толығырақ [Контентті кэштеу](../../../../networks/cdn/concepts/cache#cdn-cache) бөлімінде.

## 7. Контентке қолжетімділікті баптаңыз {params[number=1.8;position=prefix;anchor=cdn-ssh-step8]}

1. Басқа сайттардың сіздің ресурстарыңызды қолдануын болдырмау үшін домен бойынша қолжетімділік саясатын [баптаңыз](../../../../networks/cdn/instructions/manage-cdn/security#cdn-security-access-policy-domain).
1. Дереккөздерге географиялық белгі бойынша контентке қолжетімділікті шектеу үшін елдер бойынша қолжетімділік саясатын [баптаңыз](../../../../networks/cdn/instructions/manage-cdn/security#cdn-security-access-policy-country).

## Жұмыс істеуін тексеріңіз {params[number=1.9;position=prefix;anchor=cdn-ssh-check]}

1. Сайтты браузерде `https://astro.example.com` мекенжайы бойынша ашыңыз. Astro-сайттың басты беті көрсетілуі тиіс.

1. Қате бетін тексеріңіз — мысалы, `https://astro.example.com/nonexistent-page` сияқты жоқ URL ашыңыз. `404.html` беті көрсетілуі тиіс.

1. Жауап тақырыптарын тексеріңіз:

   ```console
   curl -I https://astro.example.com
   ```

   Келесілерді тексеріңіз:

   - `Content-Type` тақырыбында дұрыс MIME-типі көрсетілген.
   - CDN-нен кэштеу тақырыптары бар.

1. Суреттер мен басқа статикалық ресурстардың дұрыс жүктелетінін тексеріңіз.

## Қолданылмайтын ресурстарды жойыңыз {params[number=1.10;position=prefix;anchor=cdn-ssh-delete]}

Жасалған ресурстар [тарифтеленеді](../../tariffication#s3-tariffication). Егер олар сізге қажет болмаса:

1. Бакеттен [нысандарды жойыңыз](../../instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Бакетті жойыңыз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).
1. Егер қажет болмаса, [CDN-ресурсын жойыңыз](../../../../networks/cdn/instructions/delete-resource#cdn-delete-resource).