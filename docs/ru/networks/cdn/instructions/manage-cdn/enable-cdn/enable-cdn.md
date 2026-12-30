# Включение и отключение CDN-ресурса {params[number=1;position=prefix;anchor=cdn-enable-cdn]}

Oпция **Доступ к контенту конечным пользователям** влияет на доступность CDN-ресурса:

- Если опция отключена, то CDN-ресурс переходит в состояние `Приостановлен` и контент не доставляется [потребителям](../../../../../networks/dns/concepts/about#dns-about).
- Если опция включена, то CDN-ресурс переходит в состояние `Активен` и контент доставляется потребителям.

Чтобы включить или отключить CDN-ресурс:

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
1. В блоке **Настройка доступа и протокола** включите или отключите опцию **Доступ к контенту конечным пользователям**.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
<tabpanel>




- При создании CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `POST /projects/{project_id}/resources/`.

- Для существующего CDN-ресурса воспользуйтесь [методом](../../../../../tools-for-using-services/api/api-spec/api-cdn#api-spec-cdn) `PUT /projects/{project_id}/resources/{resources_id}`.


В теле запроса в параметре `active` пропишите значение:

- `true` — ресурс активен, контент передается;
- `false` — ресурс приостановлен, контент не передается.

Пример запроса для приостановки CDN-ресурса:

```json
curl --location --request PUT 'https://msk.cloud.vk.ru/api/cdn/api/v1/projects/examplef8f67/resources/175281'\
--header 'X-Auth-Token: example6UjMOd'\
--header 'Content-Type: application/json'\
--data '{
    "active": false
}'
```

</tabpanel>
</tabs>