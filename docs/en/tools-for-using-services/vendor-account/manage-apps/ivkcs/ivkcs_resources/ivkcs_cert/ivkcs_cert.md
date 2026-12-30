


<info>


This article was translated with the help of artificial intelligence.

</info>

The `ivkcs_cert` resource is designed for automatic creation and management of SSL certificates on virtual machines.

## Resource arguments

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
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Resource recreation on value change</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">UUID of the image-based application instance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">FQDN of the domain for which the certificate will be issued</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`path_cert`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the directory where the certificate and key files will be saved</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`renewal_hook_path`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the bash script that will be executed after each certificate renewal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert_files_owner`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Owner of the certificate and key files</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert_files_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Group of the certificate and key files</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certificate creation timeout. When the timeout expires, the process terminates with an error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certificate update timeout. When the timeout expires, the process terminates with an error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeouts.update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certificate deletion timeout. It is counted from the moment the user deleted their application instance. When the timeout expires, the process terminates with an error</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

The script specified in the `renewal_hook_path` argument is executed after each certificate renewal:

- on behalf of the user specified in the `cert_files_owner` argument, if this argument is set;
- on behalf of the `root` user, if the `cert_files_owner` argument is not set.

Example script for reloading the Nginx server:

```bash
#!/bin/bash

# /opt/scripts/reload_nginx.sh

# Проверяем конфигурацию nginx
if nginx -t; then

# Перезагружаем nginx
    systemctl reload nginx
    echo "$(date): Nginx reloaded successfully after certificate renewal"
else
    echo "$(date): Nginx configuration test failed, not reloading"
    exit 1
fi
```

## Returned attributes

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 60%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique certificate identifier</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cert`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Certificate contents (confidential data)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Private key (confidential data)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
</tbody>
</table>

## Examples of using the resource

### Web server with basic certificate configuration

```hcl
resource "ivkcs_cert" "website" {
  uuid              = "550e8400-e29b-41d4-a716-446655440000"
  domain            = "www.mysite.com"
  path_cert         = "/etc/nginx/ssl/"
  renewal_hook_path = "/usr/local/bin/reload_nginx.sh"
}

# Использование сертификата в конфигурации nginx
resource "ivkcs_user_data" "nginx_config" {
  uuid = ivkcs_cert.website.uuid

# ... другие параметры
}
```

Example 2. Microservice with access rights configuration:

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

Example 3. Multiple certificates:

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