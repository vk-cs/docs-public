# Использование SSL-сертификата {params[number=1;position=prefix;anchor=cdn-ssl]}

<info>


Управление SSL-сертификатами подробнее описано в [соответствующем разделе](../../../../../networks/cdn/instructions/manage-certificates#cdn-manage-certificates).

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный CDN-ресурс.
1. Перейдите в раздел **CDN → CDN-ресурсы**.
1. Нажмите на имя нужного персонального домена в списке.


1. Перейдите на вкладку **Основные настройки**.
1. Раскройте блок **Настройки шифрования** и выберите опцию, отвечающую за использование SSL-сертификата:

    - `Не использовать` — сертификат не будет использоваться: к персональным доменам можно будет обращаться только по HTTP.
    - (По умолчанию) `Let's Encrypt` — будет использоваться бесплатный сертификат [Let's Encrypt](https://letsencrypt.org/ru/). Сертификат будет создан после создания CDN-ресурса, когда станут доступны серверы-источники и в DNS будут распространены изменения, касающиеся CNAME-записей для персональных доменов. Обычно на это уходит до 30 минут. При выборе этой опции также необходимо включить опцию [Доступ к контенту конечным пользователям](../../../../../networks/cdn/instructions/manage-cdn/enable-cdn#cdn-enable-cdn).
    - `Свой сертификат` — будет использоваться выбранный из выпадающего списка сертификат. Чтобы сертификат стал доступен для выбора, [добавьте его в хранилище сертификатов](../../../../../networks/cdn/instructions/manage-certificates#cdn-manage-certificates).
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса пропишите параметры:

- Чтобы не использовать SSL-сертификат и обращаться к персональным доменам только по HTTP, укажите параметр `"sslEnabled": false`.
- Чтобы использовать бесплатный сертификат [Let's Encrypt](https://letsencrypt.org/ru/), укажите параметр `"sslEnabled": true` и задайте параметры обновления сертификата:

  - `"ssl_automated": true` — сертификат Let’s Encrypt будет обновляться автоматически по истечении срока его действия;
  - `"ssl_automated": false` — сертификат Let’s Encrypt не будет обновляться автоматически.
  
  Для создания или настройки Let's Encrypt сертификата воспользуйтесь [методами](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) раздела **Сертификаты Let's Encrypt**.

- Чтобы использовать свой SSL-сертификат, укажите параметр `"sslEnabled": true`, а также пропишите идентификатор сертификата в параметре `sslData`. Для создания или настройки своего сертификата воспользуйтесь [методами](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) раздела **SSL-Сертификаты**.

Пример запроса для использования своего SSL-сертификата:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "sslEnabled": true,
    "sslData": 42,
}'
```

</tabpanel>
</tabs>