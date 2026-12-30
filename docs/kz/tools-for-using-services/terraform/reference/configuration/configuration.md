# Конфигурация файлдары {params[number=1;position=prefix;anchor=tools-terraform-config]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Ресурстарды жасау кезінде Terraform конфигурация файлдарымен жұмыс істейді. Олардың `.tf` кеңейтуі бар.

Әрбір VK Cloud жобасы үшін жеке жұмыс каталогын жасау ұсынылады. Жұмыс каталогында келесі файлдар орналасады:

- провайдердің конфигурация файлы (жобаға тән);
- сіз жасауды жоспарлап отырған ресурстардың конфигурация файлдары.


Terraform-ның дұрыс жұмыс істеуі үшін қосымша файл қажет — Terraform айнасының (mirror) конфигурация файлы.

## Terraform провайдерінің конфигурация файлы {params[number=1.1;position=prefix;anchor=terraform-provider-config]}

Файл Terraform-провайдерлері туралы ақпаратты және жобадағы пайдаланушының аутентификациясына арналған деректерді қамтиды.

Файл атауы кез келген болуы мүмкін. VK Cloud-ға қосылу негізгі баптауларының осы файлда орналасқанын атап өту үшін `provider.tf` атауын пайдалану ұсынылады.

Файл барлық Terraform жұмыс каталогтарында орналасуы тиіс.

Файл жеке кабинетте, **Terraform** қойындысындағы [жүктеп алу](../../quick-start#terraform-quick-start-prepare) мүмкін болатын [Жоба баптаулары](https://kz.cloud.vk.kz/app/project/terraform) бетінде қолжетімді. Жүктеп алынған файлдың атауы `vkcs_provider.tf` және ол бір провайдердің (`vkcs`) деректерін қамтиды. Жүктеп алғаннан кейін файлды өңдеңіз — `password` параметріне сіздің тіркелгіңіздің құпиясөзін көрсетіңіз.

Файл мазмұнының мысалы:

```console
terraform {
    required_providers {
        vkcs = {
            source = "vk-cs/vkcs"
        }
    }
}

provider "vkcs" {

# Your user account.
    username = "<user_email>"

# The password of the account
    password = "<user_password>"

# The tenant token can be taken from the project Settings tab - > API keys.

# Project ID will be our token.
    project_id = "<project_ID>"

# Region name
    region = "<Region>"

    auth_url = "<auth_url>"
}
```

Файл секциялардан тұрады:

- `terraform.required_providers {}` — пайдаланылатын провайдерлер тізімі. VK Cloud-пен жұмыс істеу үшін `vkcs` провайдері, оның көзі және нұсқалары көрсетілуі тиіс. Қосымша провайдерлерді пайдалануды жоспарласаңыз, оларды осы секцияға қосыңыз.
- `provider "vkcs" {}` — жобадағы аутентификация баптаулары:

  - `password`: сіздің тіркелгіңіздің құпиясөзін көрсетіңіз;
  - `username`, `project_id`, `region`: жеке кабинет арқылы жүктеп алынған файлда көрсетілген мәндер ағымдағы жобамен жұмыс істеу үшін жарамды. Бұл мәндер **Terraform** қойындысындағы [Жоба баптаулары](https://kz.cloud.vk.kz/app/project/terraform) бетінде де көрсетілген.

Кейбір параметрлердің мәндері [аймаққа](../../../account/concepts/regions#tools-account-concepts-regions) байланысты:

- `region`:

  - Мәскеу аймағы үшін: `RegionOne`;
  - Қазақстан аймағы үшін: `kz`;

- `auth_url`:

  - Мәскеу аймағы үшін: `https://infra.mail.ru/infra/identity/v3/`;
  - Қазақстан аймағы үшін: `https://kz.infra.mail.ru/infra/identity/v3/`.

## Ресурстардың конфигурация файлдары {params[number=1.2;position=prefix;anchor=terraform-resource-config]}

Ресурстардың конфигурация файлдары Terraform көмегімен жасалатын ресурстарды, олардың баптауларын және тәуелділіктерін сипаттайды.

Конфигурация файлдарының атаулары кез келген болуы мүмкін. Осы құжаттамадағы мысалдарда мынадай атау беру принциптері пайдаланылады:

- `variables.tf` — конфигурацияда пайдаланылатын айнымалылар. Жиі өзгертілетін параметрлерді айнымалыларға шығару жаңа жоба үшін инфрақұрылым конфигурациясын оңай өзгертуге мүмкіндік береді.
- `main.tf` — сол немесе басқа [сценарийде](../../how-to-guides#terraform-how-to) жасалатын негізгі ресурс конфигурациясын қамтиды. Мысалы, [виртуалды машинасын жасау](../../how-to-guides/iaas/create#terraform-iaas-create) кезінде `main.tf` файлына ВМ конфигурациясын орналастыру ұсынылады.

Кейде файлдар ресурс түрлері бойынша аталуы мүмкін, мысалы:

- `network.tf` — бұлтты желдің сипаттамасы.
- `kubernetes.tf` — Kubernetes ресурстарының сипаттамасы.

Әдетте ресурстар конфигурациясында пайдаланылады:

- `resource "resource_type" "resource_name" {}` — жасалатын [ресурс](https://www.terraform.io/language/resources/syntax), мысалы, жел, ішкі жел, Kubernetes кластері немесе деректер қоры кластері.
- `data "data_type" "data_name" {}` — Terraform конфигурациясынан тыс көрсетілген және бұлтта немесе жергілікті жерде бар [деректерді](https://www.terraform.io/language/data-sources) пайдалануға мүмкіндік береді. Мысалы, ВМ конфигурациясы, кластердің шаблоны/нұсқасы және т.б..
- `variable "parameter" {}` — [кіріс айнымалылар](https://www.terraform.io/language/values/variables). Конфигурацияда (`variables.tf`) қолданылатын айнымалыларды жариялау үшін пайдаланылады.
- `output "parameter" {}` — [шығыс айнымалылар](https://www.terraform.io/language/values/outputs). Деректерді команда жолына шығарады.

Ресурстарды жасау ретін және олардың тәуелділіктерін анықтау үшін `depends_on` мета-аргументін пайдалануға болады. Мета-аргумент жасалатын ресурс тәуелді болатын ресурсты көрсетеді:

```console
depends_on = [
    vkcs_kubernetes_cluster.k8s-cluster,
]
```
Әуелі мета-аргумент көмегімен көрсетілген ресурс жасалады, содан кейін тәуелділік көрсетілген ресурс жасалады.

## Terraform айнасының конфигурация файлы {params[number=1.3;position=prefix;anchor=terraform-mirror-config]}

Бұл файл Terraform-ды іске қосу үшін қажет, ол VK Cloud ұсынатын Terraform айнасының мекенжайын қамтиды. Файлдың атауы Windows үшін `terraform.rc`, басқа ОС үшін `.terraformrc` болуы тиіс. Файлдың мазмұны барлық жобалар мен аймақтар үшін бірдей.

Файл жеке кабинеттің **Terraform** қойындысындағы [Жоба баптаулары](https://kz.cloud.vk.kz/app/project/terraform) бетінде [жүктеп алу](../../quick-start#terraform-quick-start-prepare) мүмкін. Жүктеп алғаннан кейін файлға қандай да бір өзгерістер енгізудің қажеті жоқ.

Файл орналасуы тиіс:

- Windows үшін — ағымдағы пайдаланушының **Application Data** каталогінде.
- Басқа ОС үшін — пайдаланушының үй каталогінде.

VK Cloud жобалары үшін файлдың мазмұны:

```yaml
provider_installation {
    network_mirror {
        url = "https://terraform-mirror.mcs.mail.ru"
        include = ["registry.terraform.io/*/*"]
    }
    direct {
        exclude = ["registry.terraform.io/*/*"]
    }
}
```