# Работа с ISO-образами {params[number=1;position=prefix;anchor=bare-metal-manage-image]}

Загрузка ISO-образов в Bare Metal позволит:

- самостоятельно устанавливать желаемую ОС;
- использовать утилиты, работающие в загрузочной среде. 

## Загрузка ISO-образа {params[number=1.1;position=prefix;anchor=bare-metal-image-upload]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Образы**.
1. Нажмите **Создать**.
1. Выберите **Файл** для параметра **Источник**.
1. В поле **Выбрать файл** нажмите на строку, откроется окно выбора файла.
1. Выберите файл ISO-образа.
1. Введите название образа.
1. Нажмите **Создать образ**.
1. Дождитесь загрузки образа.

   Во избежание ошибки не закрывайте окно до окончания загрузки.

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Загрузите ISO-образ:

   ```console
   openstack image create "<НАЗВАНИЕ_ОБРАЗА>" \
     --file <ПУТЬ_К_ФАЙЛУ> \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   Здесь:

   - `<НАЗВАНИЕ_ОБРАЗА>` — название, под которым образ будет отображаться в списке образов.
   - `<ПУТЬ_К_ФАЙЛУ>` — полный путь к ISO-файлу на устройстве, включая имя файла. Например, для файла в домашней директории: `~/ubuntu-24.04-live-server-amd64.iso` или `/home/<ИМЯ_ПОЛЬЗОВАТЕЛЯ>/ubuntu-24.04-live-server-amd64.iso`.

   <details>
   <summary>Пример команды загрузки ISO-образа</summary>


   Загрузка образа `ubuntu-24.04-live-server-amd64.iso` из текущей директории:

   ```console
   openstack image create "ubuntu-24.04-iso" \
     --file ubuntu-24.04-live-server-amd64.iso \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   
   </details>

1. Дождитесь завершения загрузки образа.

   При успешном выполнении команды в терминале появятся параметры загруженного образа.

1. Запросите список образов:

   ```console
   openstack image list
   ```

1. Убедитесь, что загруженный образ есть в списке в статусе `active`.

   Загруженный образ можно определить по идентификатору `id` из вывода команды `openstack image create` или по имени, указанному при загрузке вместо `<НАЗВАНИЕ_ОБРАЗА>`.

</tabpanel>
</tabs>