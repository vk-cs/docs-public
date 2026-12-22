


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`ivkcs_cert` ресурсы виртуалды машиналарда SSL-сертификаттарды автоматты түрде жасауға және басқаруға арналған.

## Ресурс аргументтері

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 13.3333%;">
<col style="width: 13.3333%;">
<col style="width: 13.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Мән өзгергенде ресурсты қайта жасау</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">image-based қосымшаның инстансының UUID-і</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат шығарылатын доменнің FQDN-і</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`path_cert`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат пен кілт файлдары сақталатын каталогқа жол</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`renewal_hook_path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат әр жаңартылғаннан кейін орындалатын bash-скриптке жол</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert_files_owner`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат пен кілт файлдарының иесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert_files_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат пен кілт файлдарының тобы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификатты жасау тайм-ауты. Тайм-аут біткеннен кейін процесс қатеге байланысты аяқталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификатты жаңарту тайм-ауты. Тайм-аут біткеннен кейін процесс қатеге байланысты аяқталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификатты жою тайм-ауты. Пайдаланушы өз қосымша инстансын жойған сәттен бастап есептеледі. Тайм-аут біткеннен кейін процесс қатеге байланысты аяқталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

`renewal_hook_path` аргументінде көрсетілген скрипт сертификат әр жаңартылғаннан кейін орындалады:

- `cert_files_owner` аргументінде көрсетілген пайдаланушы атынан, егер бұл аргумент берілсе;
- `cert_files_owner` аргументі берілмеген жағдайда `root` пайдаланушысы атынан.

Nginx серверін қайта жүктеуге арналған скрипт мысалы:

```bash
#!/bin/bash

# /opt/scripts/reload_nginx.sh

# nginx конфигурациясын тексереміз
if nginx -t; then

# nginx-ті қайта жүктейміз
    systemctl reload nginx
    echo "$(date): Nginx reloaded successfully after certificate renewal"
else
    echo "$(date): Nginx configuration test failed, not reloading"
    exit 1
fi
```

## Қайтарылатын атрибуттар

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 60%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификаттың бірегей идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификаттың мазмұны (құпия деректер)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке кілт (құпия деректер)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
</tbody>
</table>

## Ресурсты пайдалану мысалдары

### Сертификаттың негізгі баптауы бар веб-сервер

```hcl
resource "ivkcs_cert" "website" {
  uuid              = "550e8400-e29b-41d4-a716-446655440000"
  domain            = "www.mysite.com"
  path_cert         = "/etc/nginx/ssl/"
  renewal_hook_path = "/usr/local/bin/reload_nginx.sh"
}

# nginx конфигурациясында сертификатты пайдалану
resource "ivkcs_user_data" "nginx_config" {
  uuid = ivkcs_cert.website.uuid

# ... басқа параметрлер
}
```

2-мысал. Рұқсаттар құқығын баптауы бар микросервис:

```hcl
resource "ivkcs_cert" "api_service" {
  uuid              = var.deployment_uuid
  domain            = "api.service.internal"
  path_cert         = "/opt/service/certs/"
  renewal_hook_path = "/opt/service/scripts/restart.sh"
  cert_files_owner  = "service"
  cert_files_group  = "service"

  timeouts {
    create = "45m"
  }
}
```

3-мысал. Бірнеше сертификаттар:

```hcl
variable "domains" {
  type = list(string)
  default = ["app.example.com", "api.example.com", "admin.example.com"]
}

resource "ivkcs_cert" "multi_certs" {
  for_each = toset(var.domains)

  uuid              = var.instance_uuid
  domain            = each.value
  path_cert         = "/etc/ssl/${each.value}/"
  renewal_hook_path = "/opt/scripts/reload_services.sh"
  cert_files_owner  = "www-data"
  cert_files_group  = "ssl-cert"
}
```