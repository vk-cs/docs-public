# Ресурс ivkcs_user_data {params[number=1;position=prefix;anchor=ivkcs_user_data]}

<warn>



Чтобы использовать ресурс, образ сервиса должен содержать программный пакет [cloud-init](https://cloudinit.readthedocs.io/en/latest).

</warn>

Аргументы ресурса `ivkcs_user_data` приведены в [таблице 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Аргументы ресурса ivkcs_user_data</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
<th class="tableblock halign-left valign-top">Пересоздание ресурса при изменении значения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Идентификатор развертывания сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Список имен хостов для инициализации агента</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, элементы списка — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`target_os`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Целевая ОС (подробнее — в разделе [Аргумент target_os](#target_os))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Закрытый ключ в формате `RSA` для идентификации хоста. Используется вместе с аргументом `ssh_public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_public_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Открытый ключ в формате `RSA` для идентификации хоста. Используется вместе с аргументом `ssh_private_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ssh_authorized_keys`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ключи для аутентификации пользователя по SSH. Прописываются пользователю по умолчанию</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, элементы списка — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`ca_certificates`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Список корневых сертификатов, которые должны быть установлены в ОС как доверенные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, элементы списка — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_install`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, устанавливать агент или нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`agent_memory_limit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Ограничение оперативной памяти, используемой для агента, МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`512`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`packages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Определяет, какие пакеты должны быть установлены (подробнее — в разделе [Аргумент packages](#packages))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">set</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user_script`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скрипты, запускаемые через Cloud-init</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь к файлу для записи токена доступа к Marketplace API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_rotate`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, включить ротацию токена или нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `false`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_owner`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь, назначаемый владельцем файла с токеном</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_file_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Группа, назначаемая файлу с токеном</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<info>



При установке агента используйте аргумент `agent_memory_limit`, чтобы ограничить оперативную память.

</info>

Ресурс `ivkcs_user_data` возвращает атрибут `user_data` в формате списка строк. Индекс в списке соответствует индексу хоста, переданного в аргументе `hosts`. Значением является cloud-config конфигурация в формате MIME-архива. Используйте полученное значение в аргументе `user_data` ресурса `vkcs_compute_instance`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример использования ресурса `ivkcs_user_data`</div>
<div class="pp-caption-block__content">

```hcl
# Создание ключевой пары
resource "ivkcs_ssh_keypair" "test" {}

# Создание cloud-config конфигурации. Получение данных для инициализации агента на хосте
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
  # Применение cloud-config конфигурации для настройки ВМ. Установка агента
  # В [] укажите номер хоста. Если сервис развертывается на одной ВМ, значение должно быть 0
  user_data = ivkcs_user_data.test.user_data[0]
  ...
}
```

</div>
</div>

## Аргумент target_os {params[number=1.1;position=prefix;anchor=target_os]}

Возможные значения аргумента `target_os` приведены в [таблице 2](#tab_target_os). Каждое значение соответствует конкретному базовому образу облачной платформы и определенной его конфигурации (сочетание ОС и версии Cloud-init).

Создание корректной cloud-config конфигурации гарантируется для базовых образов из таблицы.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_target_os" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Возможные значения аргумента target_os</div>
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
<th class="tableblock halign-left valign-top">Значение</th>
<th class="tableblock halign-left valign-top">ОС</th>
<th class="tableblock halign-left valign-top">Версия Cloud-init</th>
<th class="tableblock halign-left valign-top">Базовая ОС</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`freebsd132`

<warn>



Не поддерживается установка агента.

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

Если в таблице нет необходимой ОС, используйте значение для ближайшей по родству ОС или ближайшей базовой ОС. Например, ближайшая ОС к Ubuntu 21.10 по родству — Ubuntu 22.04, тогда укажите значение `ubuntu2204`.

<info>



Если для работы сервиса требуется только агент и SSH-ключи для доступа к ВМ `ssh_authorized_keys`, используйте любое значение аргумента `target_os`.

</info>

ID базового образа в VK Cloud, который соответствует значению `target_os`, можно узнать, выполнив в [OpenStack CLI](/ru/tools-for-using-services/cli/openstack-cli) команду `openstack image list`. Команда выводит список всех доступных в проекте образов ВМ. Для каждого образа отображается его ID, значение `target_os` и статус.

## Аргумент packages {params[number=1.2;position=prefix;anchor=packages]}

Аргументы `packages` приведены в [таблице 3](#tab_packages).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_packages" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Аргументы packages</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Обязательный</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Версия пакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Для ОС Альт Сервер требуется указать имя и версию пакета в специальном формате.

</warn>

Чтобы указать имя и версию пакета для ОС Альт Сервер, используйте формат:

```txt
name: "<NAME>=<VERSION_PART_1>"
version: "<VERSION_PART_2>"
```

Здесь:

* `<NAME>` — имя пакета.
* `<VERSION_PART_1>` — значение версии пакета до первого символа `-`.
* `<VERSION_PART_2>` — значение версии пакета после первого символа `-`.

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример записи пакета с именем mc и версией 4.8.28-alt1:p10+299225.100.2.1</div>
<div class="pp-caption-block__content">

```hcl
name: "mc=4.8.28"
version: "alt1:p10+299225.100.2.1"
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ресурса `ivkcs_user_data` с установкой пакетов</div>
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

## Аргумент user_script {params[number=1.3;position=prefix;anchor=user_script]}

Аргументы `user_script` приведены в [таблице 4](#tab_userscript).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_userscript" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 4 — Аргументы user_script</div>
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
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Формат</th>
<th class="tableblock halign-left valign-top">Значение по умолчанию</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя скрипта. Выполнение скриптов выполняется в алфавитном порядке</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип скрипта. Определяет, когда скрипт будет выполнен. Возможные значения:

  - `text/x-shellscript-per-boot`;
  - `text/x-shellscript-per-instance`;
  - `text/x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тело скрипта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Порядок выполнения скриптов приведен в [таблице 5](#tab_scripttype).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scripttype" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 5 — Типы скриптов</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Очередность выполнения</th>
<th class="tableblock halign-left valign-top">Тип скрипта</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-boot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняются в алфавитном порядке каждый раз при загрузке системы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-instance`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняются в алфавитном порядке при первом запуске нового инстанса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">3</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-shellscript-per-once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выполняются в алфавитном порядке один раз. Не запускается повторно при изменении инстанса</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример ресурса `ivkcs_user_data` с `user_script`</div>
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

Дополнительная информация:

- [Scripts Per Boot](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-boot);
- [Scripts Per Instance](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-instance);
- [Scripts Per Once](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-per-once);
- [Scripts User](https://cloudinit.readthedocs.io/en/latest/reference/modules.html#scripts-user).
