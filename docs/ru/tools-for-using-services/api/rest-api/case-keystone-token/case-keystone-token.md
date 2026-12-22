# Получение токена доступа Keystone {params[number=1;position=prefix;anchor=rest-api-keystone-token]}

Токен Keystone необходим для работы с некоторыми сервисами и компонентами VK Cloud через их API — например, с сервисом виртуальных сетей (Neutron) и подсистемой резервного копирования (Karboii) в сервисе Cloud Servers.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=rest-api-keystone-token-prepare]}



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
{ifdef(public)}
1. Убедитесь, что [активирован](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) доступ по API.
1. В шапке страницы личного кабинета выберите проект, в котором планируете использовать токен.



{/ifdef}

## Генерация токена {params[number=1.2;position=prefix;anchor=rest-api-keystone-token-gen]}




<warn>

Сгенерированный токен действителен в течение одного часа. Все выпущенные токены остаются действительными до конца их срока жизни.

</warn>

Получите токен:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
<tab>cURL</tab>
</tablist>
<tabpanel>


1. Нажмите на имя пользователя в шапке страницы и выберите пункт **Настройки проекта**.
1. Перейдите на вкладку **Доступ по API**.
   При открытии страницы будет автоматически сгенерирован новый токен. Если страница остается открытой, раз в час генерируется новый токен.
   
   
1. В нижней части страницы найдите параметр **Токен для доступа к API** и нажмите на значок ![Копировать](../../../../assets/copy-icon.svg "inline") рядом с ним. Токен будет скопирован.
   
   Срок действия токена отображается при наведении мыши на значок ![Копировать](../../../../assets/copy-icon.svg "inline"). Если токен скоро просрочится, воспользуйтесь кнопкой **Перевыпустить**.
   

</tabpanel>
<tabpanel>


   
1. [Установите](../../../cli/openstack-cli#tools-cli-openstack) клиент OpenStack и пройдите аутентификацию в проекте.
   
1. Выполните команду:

   ```console
   openstack token issue -c id -f value
   ```

   Значение токена будет выведено в консоль.

</tabpanel>
<tabpanel>



1. Установите утилиту [cURL](https://github.com/curl/curl/blob/master/docs/INSTALL.md), если она еще не установлена.
1. [Пройдите аутентификацию](../../../cli/openstack-cli#openstack-authorize) в проекте. Для работы с клиентом OpenStack и с утилитой cURL процедура аутентификации одинакова.
1. Выполните команду. Команда зависит от вашей операционной системы. Доступно на выбор два метода аутентификации: 

   - `password` — генерация нового токена по паролю; 
   - `token` — генерация нового токена по существующему токену.

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
     
   Пример команды для метода `password`:

   ```console
   curl -X POST \
   -H "Content-Type: application/json" \
   -d '{
       "auth": {
           "identity": {
               "methods": [
                   "password"
               ],
               "password": {
                   "user": {
                       "domain": {
                           "name": "'$OS_USER_DOMAIN_NAME'"
                       },
                       "name": "'$OS_USERNAME'",
                       "password": "'$OS_PASSWORD'"
                   }
               }
           },
           "scope": {
               "project": {
                   "id": "'$OS_PROJECT_ID'"
               }
           }
       }
   }' \
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | grep -i '^x-subject-token'| cut -d ':' -f 1,2
   ```

   Пример команды для метода `token`:   

   ```console
   curl -X POST \
   -H "Content-Type: application/json" \
   -d '{
       "auth": {
           "identity": {
               "methods": [
                   "token"
               ],
               "token": {
                  "id": "'$OS_TOKEN'"
               }
           },
           "scope": {
               "project": {
                   "id": "'$OS_PROJECT_ID'"
               }
           }
       }
   }' \
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | grep -i '^x-subject-token'| cut -d ':' -f 1,2
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   Пример команды для метода `password`:

   ```console
   curl -X POST ^
   -H "Content-Type: application/json" ^
   -d "{\"auth\": {\"identity\": {\"methods\": [\"password\"], \"password\": {\"user\": {\"domain\": {\"name\": \"%OS_USER_DOMAIN_NAME%\"}, \"name\": \"%OS_USERNAME%\",\"password\": \"%OS_PASSWORD%\"}}}, \"scope\": {\"project\": {\"id\": \"%OS_PROJECT_ID%\"}}}}" ^
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | findstr /B x-subject-token | findstr x-subject-token
   ```

   Пример команды для метода `token`:

   ```console
   curl -X POST ^
   -H "Content-Type: application/json" ^
   -d "{\"auth\": {\"identity\": {\"methods\": [\"token\"], \"token\": {\"id\": \"%$OS_TOKEN%\"}}, \"scope\": {\"project\": {\"id\": \"%OS_PROJECT_ID%\"}}}}" ^
   -i "https://infra.mail.ru/infra/identity/v3/auth/tokens" | findstr /B x-subject-token | findstr x-subject-token
   ```
   
   
   
   </tabpanel>
   </tabs>

Значение токена будет выведено в параметре `x-subject-token`.

<details>
<summary>Примеры ответов на запрос получения токена</summary>


<tabs>
<tablist>
<tab>Linux</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 27038  100 26470  100   568  99259   2129 --:--:-- --:--:-- --:--:-- 99138
x-subject-token: <ЗНАЧЕНИЕ_ТОКЕНА>
```

</tabpanel>
<tabpanel>



```console
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   230    0     0  100   230      0    920 --:--:-- --:--:-- --:--:--   923FINDSTR: Слишком длинная строка 12.
FINDSTR: Слишком длинная строка 12.
100 26700  100 26470  100   230  49114    426 --:--:-- --:--:-- --:--:-- 49628
FINDSTR: Слишком длинная строка 12.
x-subject-token: <ЗНАЧЕНИЕ_ТОКЕНА>
```

</tabpanel>
</tabs>
</details>

</tabpanel>
</tabs>




## Пример использования токена {params[number=1.3;position=prefix;anchor=rest-api-keystone-token-example]}






Задача: получить список сетей через REST API (сервис Neutron).

1. В личном кабинете [посмотрите](https://msk.cloud.vk.ru/app/project/endpoints) эндпоинт, по которому выполняется запрос к сервису Neutron. В этом примере: `https://infra.mail.ru:9696`.
1. [Получите токен](#rest-api-keystone-token-gen): сгенерируйте новый токен или скопируйте значение действующего токена.
1. Выполните команду с помощью утилиты cURL:

   ```console
   curl https://infra.mail.ru:9696/v2.0/networks -H "Accept: application/json" -H "X-Auth-Token: <токен, полученный на предыдущем шаге>"
   ```

   <details>
   <summary>Пример результата</summary>


   ```json
   {
       "networks": [
           {
               "ipv6_address_scope": null,
               "dns_domain": null,
               "revision_number": 6,
               "port_security_enabled": true,
               "id": "0e4d7c1e-ba20-0000-0000-7623648487a6",
               "router:external": false,
               "availability_zone_hints": [],
               "availability_zones": [
                   "nova"
               ],
               "ipv4_address_scope": null,
               "shared": false,
               "project_id": "b5b7ffd4ef0547e5b222f44500000000",
               "status": "ACTIVE",
               "subnets": [
                   "5ab0164b-2528-0000-0000-b2a8d5e62661"
               ],
               "private_dns_domain": "mcs.local.",
               "description": "",
               "tags": [],
               "updated_at": "2022-11-22T07:24:53Z",
               "name": "demoNet2",
               "admin_state_up": true,
               "tenant_id": "b5b7ffd4ef0547e5b222f44500000000",
               "created_at": "2022-11-22T07:24:51Z",
               "mtu": 1500,
               "sdn": "neutron"
           }
       ]
   }
   ```

   
   </details>

Другие примеры использования токена:

- [просмотр логов](../../api-spec/logging#api-spec-logging) в сервисе Cloud Logging;
- [работа](../../api-spec/network-api/api-dns#api-spec-dns) с публичным DNS.

