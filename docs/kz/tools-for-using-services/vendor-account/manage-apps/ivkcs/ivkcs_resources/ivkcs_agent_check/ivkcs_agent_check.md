# ivkcs_agent_check ресурсы {params[number=1;position=prefix;anchor=ivkcs_agent_check]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Ресурс аргументтары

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
<th class="tableblock halign-left valign-top">Мәні өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хост атауларының тізімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Ресурста сервис инстанстарының күйін мониторингтеудің бір немесе бірнеше тәсілі көрсетіледі. Мына мониторингтеу тәсілдері қолдау көрсетіледі:

* Порттың қолжетімділігін тексеру — [port_health блогында](#port_health) сипатталған.
* Адрестің қолжетімділігін тексеру — [http_health блогында](#http_health) сипатталған.
* Скрипттерді қолдана отырып сервис инстанстарының қолжетімділігін тексеру — [script_health блогында](#script_health) сипатталған.

### port_health блогы {params[anchor=port_health]}

Әрбір порт бөлек `port_health` блогында сипатталады.

<details>
<summary>port_health блогының аргументтері</summary>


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
<th class="tableblock halign-left valign-top">Мәні өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хосттың IP-адресі немесе DNS-атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`period`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Порттың қолжетімділігін тексеру жиілігі. Мәндер мысалы:

* `1m`.
* `15s`.
* `1h`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тексерілетін порт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>
</details>

### http_health блогы {params[anchor=http_health]}

Әрбір адрес тексеруі бөлек `http_health` блогында сипатталады.

<details>
<summary>http_health блогының аргументтері</summary>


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
<th class="tableblock halign-left valign-top">Мәні өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`protocol`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұраныс протоколы. Мүмкін мәндер:

* `http`.
* `https`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`method`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұраныс әдісі. Мүмкін мәндер:

* `GET`.
* `POST`.
* `PUT`.
* `DELETE`.
* `OPTIONS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Хосттың IP-адресі немесе DNS-атауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұраныс жолы (әдістің соңғы нүктесі (endpoint))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`period`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Адрестің қолжетімділігін тексеру жиілігі. Мәндер мысалы:

* `1m`.
* `15s`.
* `1h`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тексерілетін порт</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`http_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Күтілетін жауап кодтары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, тізім элементтері — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Мыналарды қамтитын толық адрес:

* Хосттың IP-адресі немесе DNS-атауы.
* Порт.
* Сұраныс жолы (әдістің соңғы нүктесі (endpoint))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

<warn>



Егер `url` аргументі көрсетілсе, оның мәні `host`, `path` және `port` аргументтеріндегі мәндерден басым болады.

</warn>
</details>

### script_health блогы {params[anchor=script_health]}

Әрбір скрипт бөлек `script_health` блогында сипатталады.

<details>
<summary>script_health блогының аргументтері</summary>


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
<th class="tableblock halign-left valign-top">Мәні өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт тілі. Мүмкін мәндер:

* `bash`.
* `python`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`options`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скриптті орындау параметрлері</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
set, тізім аргументтері — [Скрипт опциялары](../ivkcs_agent_exec/#tab_script_options) кестесінде</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`script`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Скрипт денесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>
</details>

## Қайтарылатын параметрлер

`ivkcs_agent_check` ресурсы конфигурацияларды басқару сервисіне беру үшін мониторинг нәтижесінің хешін қамтитын `hash` атрибутын (string форматы) қайтарады.

## Ресурс сипаттамасының мысалы

```hcl
resource "ivkcs_agent_check" "check1" {
    uuid = "<UUID>"
	hosts = ["<СПИСОК_ИМЕН_ХОСТОВ>"]

	http_health {
		protocol = "http"
		method = "GET"
		host = "127.0.0.1"
		path = "status"
		period = "1m"
		port = 11012
		http_codes = [200]
	}
}
```

Мұнда:

* `<UUID>` — сервис инстансының идентификаторы.
* `<СПИСОК_ИМЕН_ХОСТОВ>` — мониторинг жүргізілетін хост атауларының тізімі. Хост атаулары Terraform конфигурацияңызда анықталған ВМ атауларына дәл сәйкес болуы керек (әдетте `vkcs_compute_instance` ресурсында).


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
