# ivkcs_agent_init ресурсы {params[number=1;position=prefix;anchor=ivkcs_agent_init]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Ресурстің аргументтері

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 15.3846%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агентті инициализациялау үшін хост атауларының тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`options`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Агентті инициализациялау опциялары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">set, тізім аргументтері — [кестеде](#agent_init_options).</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

### Агентті инициализациялау опциялары {params[anchor=agent_init_options]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">
`memory_limit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Агентке пайдаланылатын жедел жад шектеуі, МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">256</p></td>
</tr>
</tbody>
</table>

<info>



Агентке арналған жедел жадты шектеу үшін `options.memory_limit` опциясын пайдаланыңыз.

</info>

## Қайтарылатын параметрлер

`ivkcs_agent_init` ресурсы жолдар тізімі форматында `agent` атрибутын қайтарады. Тізімдегі индекс `hosts` аргументінде берілген хосттың индексіне сәйкес келеді. Мәні — bash-скрипт. Bash-скрипттің функциялары:

* Конфигурацияларды басқару сервисінен агентті сұрайды.
* Агентті жүктеп алып, оны хосттарға орнатады.
* Хосттарға конфигурацияларды басқару сервисіне кіру кілттерін береді.

## Ресурсті сипаттау мысалы

```hcl
resource "ivkcs_agent_init" "init" {
	uuid = "<UUID>"
	hosts = ["<СПИСОК_ИМЕН_ХОСТОВ>"]
	options {
		memory_limit = 512
	}
}
```

Мұнда:

* `<UUID>` — сервис инстансының идентификаторы.
* `<СПИСОК_ИМЕН_ХОСТОВ>` — мониторинг орындалатын хост атауларының тізімі. Хост атаулары Terraform конфигурацияңызда анықталған ВМ атауларына дәл сәйкес келуі тиіс (әдетте `vkcs_compute_instance` ресурсында).


### Хост атауларын көрсету мысалдары {params[anchor=if-hosts-names-examples]}

- Жергілікті айнымалы арқылы көрсету (ұсынылатын тәсіл):

    ```hcl
    locals {
    hosts_name = "${substr(var.instance_uuid, 0, 8)}-myapp"
    }

    resource "ivkcs_agent_check" "health" {
    hosts = [local.hosts_name]  # Используем значение из locals
    uuid  = var.instance_uuid
    # ...
    }
    ```

- Хост атауын тікелей көрсету:

    ```hcl
    resource "ivkcs_agent_check" "health" {
    hosts = ["myapp-production-server"]  # Указываем фиксированное имя хоста
    uuid  = var.instance_uuid
    # ...
    }
    ```

- `vkcs_compute_instance` ресурсындағы айнымалы арқылы хост атауын көрсету:

    ```hcl
    resource "vkcs_compute_instance" "app_server" {
    name = "app-production-vm"  # Определяем переменную, содержащую имя хоста
    # ...
    }

    resource "ivkcs_agent_check" "health" {
    hosts = [vkcs_compute_instance.app_server.name]  # Используем значение переменной с именем хоста
    uuid  = var.instance_uuid
    # ...
    }
    ```
