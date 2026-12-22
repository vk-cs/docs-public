# Spark кластерін құру {params[number=1;position=prefix;anchor=terraform-cdn]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Мақалада Terraform көмегімен CDN-ресурс пен дереккөздерді құру және баптау, дереккөздің шилдингін қосу және SSL-сертификат қосудың мысалы келтірілген.

Мысалдарда пайдаланылады:

- Ресурстар (resource):

  - [vkcs_cdn_origin_group](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/resources/cdn_origin_group);
  - [vkcs_cdn_resource](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/resources/cdn_resource);
  - [vkcs_cdn_ssl_certificate](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/resources/cdn_ssl_certificate).

- Деректер көздері (data source):

  - [vkcs_cdn_origin_group](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/data-sources/cdn_origin_group);
  - [vkcs_cdn_shielding_pop](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/data-sources/cdn_shielding_pop);
  - [vkcs_cdn_shielding_pops](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/data-sources/cdn_shielding_pops);
  - [vkcs_cdn_ssl_certificate](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/data-sources/cdn_ssl_certificate).

Параметрлердің толық сипаттамасы — [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

<details>
<summary>Мысал ресурстарын құруда пайдаланылатын Terraform манифестінің толық мәтіні</summary>



```hcl
# Create an origin group
resource "vkcs_cdn_origin_group" "origin_group" {
  name = "tfexample-origin-group"
  origins = [
    {
      source = "origin1.vk.kz"
    },
    {
      source = "origin2.vk.kz",
      backup = true
    },
    {
      source = "origin3.vk.kz",
      enabled = false
    }
  ]
  use_next = true
}

# Add shielding
data "vkcs_cdn_shielding_pop" "pop" {
  city = "Moscow-Megafon"
}

# Add your own SSL-certificate
resource "vkcs_cdn_ssl_certificate" "certificate" {
  name        = "tfexample-ssl-certificate"
  certificate = file("${path.module}/certificate.pem")
  private_key = file("${path.module}/private-key.key")
}

# Create a CDN resource
resource "vkcs_cdn_resource" "resource" {
  cname        = cdn.example.com
  origin_group = vkcs_cdn_origin_group.origin_group.id
  active       = true
  options = {
    edge_cache_settings = {
      value = "10m"
    }
    forward_host_header = true
  }
  origin_protocol = "http, https"

  shielding = {
    enabled = true
    pop_id  = data.vkcs_cdn_shielding_pop.pop.id
  }

  ssl_certificate = {
    type = "own"
    id   = vkcs_cdn_ssl_certificate.certificate.id
  }
}
```
</details>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=terraform-cdn-prepare]}

1. Қызметтің жұмыс істеу қағидаттарымен танысу үшін [VK Cloud CDN құжаттамасы](../../../../networks/cdn/concepts#cdn-concepts)мен танысыңыз.

1. [Квоталарды](../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) тексеріңіз. Таңдалған [өңірде](../../../account/concepts/regions#tools-account-concepts-regions) CDN-ресурсын құруға жеткілікті ресурс бар екеніне көз жеткізіңіз. Әртүрлі өңірлерде әртүрлі квоталар бапталуы мүмкін.

   Қажет болған жағдайда квоталарды [арттырыңыз](../../../account/instructions/project-settings/quotas#project-increase-quota).

1. Егер әлі жасалмаса, [Terraform орнатыңыз және провайдерді баптаңыз](../../quick-start#terraform-quick-start).

## 1. Дереккөздер тобының сипаттамасы бар файлды құрыңыз {params[number=1.2;position=prefix;anchor=terraform-cdn-file]}

Дереккөздер тобы контентті орналастыруға және жеткізуге жауап беретін ішкі серверлерді басқарады. CDN-ресурсі үшін топ құрып, оған кемінде бір дереккөз қосу қажет. Сенімділік пен ақауға төзімділікті арттыру үшін топқа бірнеше дереккөз қосыңыз.

Terraform конфигурация файлын `cdn.tf` құрып, оған мына мазмұнды қосыңыз:


```hcl
# Create an origin group
resource "vkcs_cdn_origin_group" "origin_group" {
  name = "tfexample-origin-group"
  origins = [
    {
      source = "origin1.vk.kz"
    },
    {
      source = "origin2.vk.kz",
      backup = true
    },
    {
      source = "origin3.vk.kz",
      enabled = false
    }
  ]
  use_next = true
}



```

Мұнда:

- `name` — дереккөздер тобының атауы. Міндетті параметр.
- `origins` — дереккөздердің тізімі.
- `source` — дереккөздің IP-мекенжайы немесе домені және порт (пайдаланушы порты қолданылған жағдайда). Міндетті параметр.
- `enabled` — дереккөздің қолжетімділігі:

  - `enabled = true` немесе параметр көрсетілмеген — дереккөз қосулы;
  - `enabled = false` — дереккөз өшірулі.

- `backup` — резервтік [дереккөз түрі](../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups) белгісі (дереккөз деңгейінде орнатылады):

  - `backup = true` — дереккөз резервтік болып табылады;
  - `backup = false` немесе параметр көрсетілмеген — дереккөз белсенді болып табылады.

- `use_next` — [тізімдегі келесі дереккөзді](../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups) пайдалану (бүкіл топ деңгейінде орнатылады):

  - `use_next = true` — CDN-сервер контентті бірінші белсенді дереккөзден сұрайды. 4XX немесе 5XX диапазонындағы HTTP-статусымен жауап алған жағдайда CDN-сервер тізім бойымен төмен қарай жылжып, қалған дереккөздерден контентті сұрайды, олардың түріне қарамастан.
  - `use_next = false` немесе параметр көрсетілмеген — CDN-сервер алдымен белсенді дереккөздердің бірінен контентті сұрайды. Белсенді дереккөзден 5XX диапазонындағы HTTP-статусымен жауап келсе, CDN-сервер резервтік дереккөздердің бірінен контентті сұрайды. Белсенді немесе резервтік дереккөзден 4XX диапазонындағы HTTP-статусымен жауап келген жағдайда CDN-сервер тұтынушыға қатені қайтарады.

## 2. (Міндетті емес) Жобаға шилдингті қосыңыз {params[number=1.3;position=prefix;anchor=terraform-cdn-shielding]}

Дереккөздің шилдингі дереккөзді жоғары жүктемелерден қорғауға мүмкіндік береді. Бұл үшін пайдаланушылардың барлық сұрауларын жинайтын және қажетті контент өзінің кешінде болмаса, оларды дереккөзге біртіндеп жіберетін прекеш-сервер қолданылады.

Егер шилдингті пайдалануды жоспарламасаңыз, [SSL-сертификат қосуға](#terraform-cdn-ssl) өтіңіз.

CDN-ресурсінің конфигурациясына шилдингті қосу үшін қолжетімді прекеш-серверлердің тізімін алып, контент тұтынушыларына жақынын таңдаңыз.

1. Terraform конфигурация файлын `shieldings.tf` құрып, оған мына мазмұнды қосыңыз:

   ```hcl

   data "vkcs_cdn_shielding_pops" "pops" {}

   output "shielding_locations" {
       value = data.vkcs_cdn_shielding_pops.pops.shielding_pops
   }
   ```

1. Terraform конфигурация файлдарын бір директорияға орналастырыңыз:

   - `vkcs_provider.tf`;
   - `shieldings.tf`.

1. Осы директорияға өтіңіз.
1. Өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

   Жауапта қолжетімді прекеш-серверлер туралы ақпарат қайтарады.

   Жауап мысалы:

   ```hcl
   shielding_locations = tolist([
     {
       "city" = "Moscow-Megafon"
       "country" = "Russia"
       "datacenter" = "mgf"
       "id" = 138
     },
   ])
   ```

   Мұнда:

   - `city`, `country` — прекеш-сервердің қатысу нүктелері орналасқан қала мен ел.
   - `datacenter` — прекеш-сервер орналасқан ДК (дата-центр).
   - `id` — қатысу нүктесінің идентификаторы.

1. Прекеш-сервердің қатысу нүктесін таңдап, оның деректерін CDN-ресурсінің конфигурация файлына қосыңыз. Бұл үшін `cdn.tf` файлын ашып, оған мына мазмұнды қосыңыз:

   
   ```hcl
   
   # Add shielding
   data "vkcs_cdn_shielding_pop" "pop" {
     city = "Moscow-Megafon"
   }
   
   
   
   ```

## 3. (Міндетті емес) Жобаға SSL-сертификатты қосыңыз {params[number=1.4;position=prefix;anchor=terraform-cdn-ssl]}

HTTPS протоколы арқылы контент жеткізгенде SSL-сертификаттар қолданылады. Өз SSL-сертификатыңызды қоса аласыз, [Let's Encrypt](https://letsencrypt.org/ru/) тегін сертификатын пайдалана аласыз немесе SSL-сертификатын мүлде пайдаланбасаңыз, контент HTTP протоколы арқылы жеткізіледі.

Егер Let's Encrypt сертификатын пайдалануды немесе SSL-сертификатын мүлде пайдаланбауды жоспарласаңыз, [CDN-ресурсін қосуға](#terraform-cdn-cdn) өтіңіз.

1. `certificate.pem` ашық бөлімі және `private-key.key` жабық бөлімі бар SSL-сертификатыңыздың файлдарын ресурстарды құратын директорияға орналастырыңыз.
1. Файлдарда сертификаттың барлық жолдары бар екенін тексеріңіз.
1. `cdn.tf` файлын ашып, оған мына мазмұнды қосыңыз:

   
   ```hcl
   
   
   # Add your own SSL-certificate
   resource "vkcs_cdn_ssl_certificate" "certificate" {
     name        = "tfexample-ssl-certificate"
     certificate = file("${path.module}/certificate.pem")
     private_key = file("${path.module}/private-key.key")
   }
   
   
   ```

   Мұнда:

   - `name` — SSL-сертификатының атауы.
   - `certificate` — сертификаттың ашық бөлімі бар файлдың жолы. Сертификаттың ашық бөлімінің барлық жолдары файлда болуы тиіс.
   - `private_key` — сертификаттың жабық бөлімі бар файлдың жолы. Сертификаттың жабық бөлімінің барлық жолдары файлда болуы тиіс.

   Үш параметрдің бәрі міндетті.

## 4. CDN-ресурсінің сипаттамасын қосыңыз {params[number=1.5;position=prefix;anchor=terraform-cdn-cdn]}

`cdn.tf` файлын ашып, оған мына мазмұнды қосыңыз:


```hcl



# Create a CDN resource
resource "vkcs_cdn_resource" "resource" {
  cname        = cdn.example.com
  origin_group = vkcs_cdn_origin_group.origin_group.id
  active       = true
  options = {
    edge_cache_settings = {
      value = "10m"
    }
    forward_host_header = true
  }
  origin_protocol = "http, https"

  shielding = {
    enabled = true
    pop_id  = data.vkcs_cdn_shielding_pop.pop.id
  }

  ssl_certificate = {
    type = "own"
    id   = vkcs_cdn_ssl_certificate.certificate.id
  }
}
```

Мұнда:

- `cname` — контент CDN көмегімен жеткізілетін доменнің FQDN-і. Міндетті параметр.

  FQDN-ге түбірлік домен атауын қоспаңыз: `cdn.example.com` түріндегі жазба рұқсат етіледі, бірақ `cdn.example.com.` — рұқсат етілмейді. CDN үшін қосымша домендерді қосу үшін оларды `secondary_hostnames` параметрінде көрсетіңіз.

- `origin_group` — CDN-ресурсі үшін дереккөздер тобының идентификаторы. Идентификаторды конфигурациялық файлда көрсетуге, деректер көзінен немесе ресурс ішінен алуға болады. Міндетті параметр.

  <details>
  <summary>Мысалдар</summary>


    - `origin_group = vkcs_cdn_origin_group.origin_group.id`: дереккөздер тобының идентификаторы `vkcs_cdn_origin_group` ресурсы құрылғаннан кейін алынады.
    - `origin_group = data.vkcs_cdn_origin_group.origin_group.id`: топтың идентификаторы `vkcs_cdn_origin_group` деректер көзінен алынады.
    - `origin_group = "266524"`: VK Cloud жеке кабинетіндегі [дереккөздер тобының тізімінен](../../../../networks/cdn/instructions/manage-origin-groups#cdn-manage-origin-groups-list) алынған идентификатор көрсетілген.

  
  </details>

- `active` — ресурстің қолжетімділігі:

  - `active = true` немесе параметр көрсетілмеген — CDN-ресурсі `Белсенді` күйіне өтеді, контент тұтынушыларға жеткізіледі;
  - `active = false` — CDN-ресурсі `Тықылдатылған` күйіне өтеді, контент тұтынушыларға жеткізілмейді.

- `options` — CDN-ресурсінің баптаулары. Қолжетімді барлық баптаулардың сипаттамасы [VKCS-провайдерінің құжаттамасында](https://docs.comcloud.xyz/providers/vk-cs/vkcs/latest/docs/resources/cdn_resource) келтірілген.
- `origin_protocol` — дереккөзбен өзара іс-қимыл протоколы:

  - `"http"` немесе параметр көрсетілмеген — дереккөздегі контент тек HTTP арқылы (80 порт) қолжетімді немесе дереккөз HTTPS-тен HTTP-ға қайта бағыттауды қолдайды.
  - `"https"` — дереккөздегі контент тек HTTPS арқылы (443 порт) қолжетімді немесе дереккөз HTTP-дан HTTPS-ке қайта бағыттауды қолдайды.
  - `"http, https"` — дереккөздегі контент HTTP және HTTPS арқылы қолжетімді. Бұл жағдайда CDN-ресурсінен дереккөзге сұрауда соңғы пайдаланушының сұрау протоколы сақталады. Сонымен қатар CDN-ресурсінің кешінде әр протокол үшін файлдың екі нұсқасы сақталады.

- `shielding` — CDN-ресурсі үшін дереккөздің шилдингін қосу. 

  - `enabled` — шилдингті қосу: `true` (қосулы) немесе `false` (өшірулі).
  - `pop_id` — шилдингтің қатысу нүктесінің идентификаторы. Осы мысалда идентификатор `vkcs_cdn_shielding_pop` деректер көзінен алынады. Оны тікелей конфигурацияда да көрсетуге болады. Мысал: `pop_id = 138`.

    Егер дереккөздің шилдингін қоспасаңыз, параметрлер блогын конфигурациядан өшіріңіз.

- `ssl_certificate` — HTTPS протоколы арқылы контент жеткізуге арналған SSL-сертификаты:

  - `type` — SSL-сертификатының түрі. Қолжетімді мәндер:

    - `"not_used"` — SSL-сертификаты пайдаланылмайды.
    - `"own"` — пайдаланушы сертификаты қосылады.
    - `"lets_encrypt"` — [Let's Encrypt](https://letsencrypt.org/ru/) тегін сертификаты қосылады. Сертификат шығару үшін CDN-ресурсі белсенді болуы тиіс (`active = true`). Сертификат CDN-ресурсі құрылғаннан кейін, сервер-дереккөздер қолжетімді болып, жеке домендерге арналған CNAME-жазбаларына қатысты өзгерістер DNS-те таралғанда жасалады. Әдетте бұған 30 минутқа дейін уақыт кетеді.

  - `id` — CDN-ресурсіне байланыстырылған SSL-сертификатының идентификаторы. Идентификатор `type = "own"` болған жағдайда көрсетілуі тиіс. Келтірілген `cdn.tf` файлында идентификатор бұрын қосылған `vkcs_cdn_ssl_certificate` ресурсынан алынады.

## 5. Қажетті ресурстарды Terraform көмегімен құрыңыз {params[number=1.6;position=prefix;anchor=terraform-cdn-resource]}

1. Terraform конфигурация файлдарын SSL-сертификатының файлдарымен бір директорияға орналастырыңыз:

   - `vkcs_provider.tf`;
   - `cdn.tf`.

1. Осы директорияға өтіңіз.
1. Конфигурациялық файлдар дұрыс және қажетті өзгерістер бар екеніне көз жеткізіңіз:

   ```console
   terraform validate && terraform plan
   ```

1. Өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.

## Конфигурацияның қолданылуын тексеріңіз {params[number=1.7;position=prefix;anchor=terraform-cdn-check]}

Ресурстар сәтті құрылғанына көз жеткізіңіз:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **CDN** → **CDN-ресурстары** бөліміне өтіңіз. CDN-ресурсі құрылғанына көз жеткізіңіз.
1. **CDN** → **Дереккөздер топтары** бөліміне өтіңіз. Дереккөздер топтары құрылғанына көз жеткізіңіз.
1. **CDN** → **SSL-сертификаттар** бөліміне өтіңіз. SSL-сертификаты жобаға қосылғанына көз жеткізіңіз.

## Пайдаланылмайтын ресурстарды өшіріңіз {params[number=1.8;position=prefix;anchor=terraform-cdn-delete]}

Егер Terraform көмегімен құрылған ресурстар енді қажет болмаса, оларды өшіріңіз:

1. Terraform конфигурация файлдары бар директорияға өтіңіз.
1. Команданы орындаңыз:

   ```console
   terraform destroy
   ```

   Растау сұралғанда `yes` енгізіңіз.

1. Операцияның аяқталуын күтіңіз.