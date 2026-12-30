# ivkcs_user_data ресурсы {params[number=1;position=prefix;anchor=ivkcs_user_data]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>



Ресурсті пайдалану үшін сервис бейнесінде [cloud-init](https://cloudinit.readthedocs.io/en/latest) бағдарламалық пакеті болуы керек.

</warn>

`ivkcs_user_data` ресурсының аргументтері [1 кестеде](#tab_arguments) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — ivkcs_user_data ресурсының аргументтері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 23.5294%;">
<col style="width: 29.4117%;">
<col style="width: 11.7647%;">
<col style="width: 11.7647%;">
<col style="width: 11.7647%;">
<col style="width: 11.7648%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисді орналастыру идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Агентті инициализациялау үшін хост атауларының тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`target_os`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Мақсатты ОҚ (мұқияттырақ — [target_os аргументі](#target_os) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хостты идентификациялау үшін `RSA` форматындағы жабық кілт. `ssh_public_key` аргументімен бірге пайдаланылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хостты идентификациялау үшін `RSA` форматындағы ашық кілт. `ssh_private_key` аргументімен бірге пайдаланылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_authorized_keys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушыны SSH арқылы аутентификациялау кілттері. Әдепкі бойынша пайдаланушыға жазылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ca_certificates`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
ОҚ-ға сенімді ретінде орнатылуы тиіс түбірткі сертификаттардың тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_install`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Агентті орнату керек пе, жоқ па соны анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_memory_limit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Агент үшін пайдаланылатын жедел жады шектеуі, МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`512`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`packages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Қандай пакеттер орнатылуы тиіс соны анықтайды (мұқияттырақ — [packages аргументі](#packages) бөлімінде)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">set</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user_script`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud-init арқылы іске қосылатын скрипттер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Marketplace API қолжетімділік токенін жазу үшін файл жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_rotate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Токен ротациясын қосу керек пе, жоқ па соны анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_owner`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Токені бар файлдың иесі болып тағайындалатын пайдаланушы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Токені бар файлға тағайындалатын топ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<info>



Агентті орнатқанда жедел жадыны шектеу үшін `agent_memory_limit` аргументін пайдаланыңыз.

</info>

`ivkcs_user_data` ресурсы `user_data` атрибутын жолдар тізімі форматында қайтарады. Тізімдегі индекс `hosts` аргументінде берілген хосттың индексіне сәйкес келеді. Мәні MIME-архив форматындағы cloud-config конфигурациясы болып табылады. Алынған мәнді `vkcs_compute_instance` ресурсының `user_data` аргументінде пайдаланыңыз.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`ivkcs_user_data` ресурсын пайдалану мысалы</div>
<div class="pp-caption-block__content">

```hcl

# Кілттік жұп жасау
resource "ivkcs_ssh_keypair" "test" {}

# cloud-config конфигурациясын жасау. Хостта агентті инициализациялау үшін деректерді алу
resource "ivkcs_user_data" "test" {
  uuid                = var.instance_uuid
  hosts               = ["host1"]
  target_os           = "almalinux9"

  ssh_authorized_keys = [
    ivkcs_ssh_keypair.test.public_key,
  ]
}

resource "vkcs_compute_instance" "single" {
  name              = "host1"
  ...

# ВМ баптау үшін cloud-config конфигурациясын қолдану. Агентті орнату

# [] ішінде хост нөмірін көрсетіңіз. Егер сервис бір ВМ-ге орналастырылса, мән 0 болуы тиіс
  user_data = ivkcs_user_data.test.user_data[0]
  ...
}
```

</div>
</div>

## target_os аргументі {params[number=1.1;position=prefix;anchor=target_os]}

`target_os` аргументінің мүмкін мәндері [2 кестеде](#tab_target_os) келтірілген. Әрбір мән бұлтты платформаның нақты бір базалық бейнесіне және оның белгілі бір конфигурациясына (ОҚ және Cloud-init нұсқасының тіркесімі) сәйкес келеді.

Дұрыс cloud-config конфигурациясының жасалуы кестедегі базалық бейнелер үшін кепілдендірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_target_os" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — target_os аргументінің мүмкін мәндері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 22.2222%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Мәні</th>
<th class="tableblock halign-left valign-top">ОҚ</th>
<th class="tableblock halign-left valign-top">Cloud-init нұсқасы</th>
<th class="tableblock halign-left valign-top">Базалық ОҚ</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`freebsd132`

<warn>



Агентті орнатуға қолдау көрсетілмейді.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD 13.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">23.1.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">FreeBSD</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`debian114`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian 11.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.4.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ubuntu2204`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ubuntu 22.04</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`redos73`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RedOS 7.3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">21.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`centos84`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CentOS 8.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">19.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RHEL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`altserver10`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Альт Сервер 10</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.3.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`astralinux17`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux SE 1.7 «Воронеж»</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Debian</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`almalinux9`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">AlmaLinux 9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RHEL</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Кестеде қажетті ОҚ болмаса, туыстығы жағынан ең жақын ОҚ үшін немесе ең жақын базалық ОҚ үшін мәнді пайдаланыңыз. Мысалы, Ubuntu 21.10-ға туыстық жағынан ең жақын ОҚ — Ubuntu 22.04, сондықтан `ubuntu2204` мәнін көрсетіңіз.

<info>



Егер сервис жұмысы үшін тек агент және ВМ-ге қолжетімділік үшін SSH-кілттер `ssh_authorized_keys` қажет болса, `target_os` аргументінің кез келген мәнін пайдаланыңыз.

</info>

`target_os` мәніне сәйкес келетін VK Cloud-тағы базалық бейненің ID-сын [OpenStack CLI](/kz/tools-for-using-services/cli/openstack-cli)-де `openstack image list` командасын орындап білуге болады. Команда жобада қолжетімді барлық ВМ бейнелерінің тізімін шығарады. Әрбір бейне үшін оның ID-сы, `target_os` мәні және күйі көрсетіледі.

## packages аргументі {params[number=1.2;position=prefix;anchor=packages]}

`packages` аргументтері [3 кестеде](#tab_packages) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_packages" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">3 кесте — packages аргументтері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакет атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакет нұсқасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Альт Сервер ОҚ үшін пакет атауы мен нұсқасын арнайы форматта көрсету қажет.

</warn>

Альт Сервер ОҚ үшін пакет атауы мен нұсқасын көрсету үшін мына форматты пайдаланыңыз:

```txt
name: "<NAME>=<VERSION_PART_1>"
version: "<VERSION_PART_2>"
```

Мұнда:

* `<NAME>` — пакет атауы.
* `<VERSION_PART_1>` — пакет нұсқасының алғашқы `-` таңбасына дейінгі мәні.
* `<VERSION_PART_2>` — пакет нұсқасының алғашқы `-` таңбасынан кейінгі мәні.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">mc атаулы және 4.8.28-alt1:p10+299225.100.2.1 нұсқалы пакетті жазу мысалы</div>
<div class="pp-caption-block__content">

```hcl
name: "mc=4.8.28"
version: "alt1:p10+299225.100.2.1"
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пакеттерді орнатумен `ivkcs_user_data` ресурсының мысалы</div>
<div class="pp-caption-block__content">

```hcl
resource "ivkcs_user_data" "user_data" {
  uuid      = var.instance_uuid
  hosts     = ["host1"]
  target_os = "almalinux9"

  packages {
    name    = "mc"
    version = "4.8.30"
  }

  packages {
    name    = "tmux"
    version = "3.3a"
  }
}
```

</div>
</div>

## user_script аргументі {params[number=1.3;position=prefix;anchor=user_script]}

`user_script` аргументтері [4 кестеде](#tab_userscript) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_userscript" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">4 кесте — user_script аргументтері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 42.8571%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт атауы. Скрипттерді орындау алфавиттік ретпен жүзеге асырылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт түрі. Скрипт қашан орындалатынын анықтайды. Мүмкін мәндері:

  - `text/x-shellscript-per-boot`;
  - `text/x-shellscript-per-instance`;
  - `text/x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипт денесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Скрипттердің орындалу реті [5 кестеде](#tab_scripttype) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scripttype" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">5 кесте — Скрипт түрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Орындалу реті</th>
<th class="tableblock halign-left valign-top">Скрипт түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-boot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе әрбір жүктелген сайын алфавиттік ретпен орындалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жаңа инстанс алғаш рет іске қосылғанда алфавиттік ретпен орындалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алфавиттік ретпен бір рет орындалады. Инстанс өзгергенде қайта іске қосылмайды</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`user_script` бар `ivkcs_user_data` ресурсының мысалы</div>
<div class="pp-caption-block__content">

```hcl

resource "ivkcs_user_data" "init" {
  uuid      = var.instance_uuid
  hosts     = [local.hosts_name]
  target_os = "almalinux9"

  ssh_authorized_keys = [
    ivkcs_ssh_keypair.keypair.public_key,
  ]

  user_script {
    name = "script1"
    content_type = "text/x-shellscript-per-once"
    content =<<-EOT
#!/bin/bash

echo "script1"
EOT
  }

  user_script {
    name = "script2"
    content_type = "text/x-shellscript-per-instance"
    content =<<-EOT
#!/bin/bash

echo "script2"
EOT
  }
}
```

</div>
</div>

Қосымша ақпарат:

- [Scripts Per Boot](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-boot);
- [Scripts Per Instance](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-instance);
- [Scripts Per Once](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-once);
- [Scripts User](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-user).