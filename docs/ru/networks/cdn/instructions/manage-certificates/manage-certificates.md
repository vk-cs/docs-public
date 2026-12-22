# Управление SSL-сертификатами {params[number=1;position=prefix;anchor=cdn-manage-certificates]}

## Создание SSL-сертификата {params[number=1.1;position=prefix;anchor=cdn-manage-certificates-add]}

<info>


Чтобы настроить использование SSL-сертификата на CDN-ресурсе, [воспользуйтесь инструкцией](../../../../networks/cdn/instructions/manage-cdn/ssl#cdn-ssl).

</info>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **CDN** → **SSL-сертификаты**.
1. Нажмите кнопку **Создать SSL-сертификат** или **Добавить**.
1. В открывшемся окне укажите:

   - **Имя SSL-сертификата**: имя создаваемого сертификата.
   - **Certificate**: публичная часть сертификата в формате PEM.
   - **Private key**: приватный ключ сертификата в формате PEM.

1. Нажмите кнопку **Добавить SSL-сертификат**.

</tabpanel>
</tabs>

## Редактирование SSL-сертификата {params[number=1.2;position=prefix;anchor=cdn-manage-certificates-edit]}

<warn>


Можно редактировать только имя сертификата. Чтобы изменить публичную часть сертификата или приватный ключ, создайте новый сертификат.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **CDN** → **SSL-сертификаты**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного сертификата и выберите пункт **Настройки сертификата**.
1. В поле **Имя SSL-сертификата** скорректируйте название сертификата.
1. Нажмите кнопку **Сохранить изменения**.

</tabpanel>
</tabs>

## Удаление SSL-сертификата {params[number=1.3;position=prefix;anchor=cdn-manage-certificates-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **CDN** → **SSL-сертификаты**.
1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужного сертификата и выберите пункт **Удалить сертификат**.
1. Подтвердите удаление.

</tabpanel>
</tabs>
