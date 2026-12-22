# Замена root-диска ВМ {params[number=1;position=prefix;anchor=iaas-vm-root-replace]}

<warn>


Новый [root-диск](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-root-boot) должен содержать компоненты и системные файлы, необходимые для запуска и работы операционной системы виртуальной машины. Их отсутствие приведет к неработоспособности ВМ.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Остановите ВМ](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart), root-диск которой нужно заменить.
1. [Отключите от ВМ](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) диск, который будет использован для замены root-диска.
1. При необходимости [клонируйте](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-clone-volume) целевой диск.
1. Откройте страницу с нужным списком дисков.

   - Все диски: перейдите в раздел **Облачные вычисления** → **Диски**.
   - Диски определенной виртуальной машины:

     1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
     1. В списке виртуальных машин нажмите на имя ВМ, root-диск которой нужно заменить.
     1. На странице ВМ перейдите на вкладку **Диски**.

1. Используйте один из способов, чтобы открыть окно замены диска.

   - Через контекстное меню диска:

     1. В списке дисков нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного диска.
     1. Выберите пункт **Заменить root-диск**.

   - На странице диска:

     1. Нажмите на имя диска, который нужно заменить.
     1. На странице диска перейдите на вкладку **Общая информация**.
     1. Над списком дисков нажмите кнопку **Еще** и выберите **Заменить root-диск**.

1. В открывшемся окне выберите **Новый root-диск** и нажмите кнопку **Заменить**.

   <info>

   
   Если нужного диска нет в списке, проверьте, что он [отключен от ВМ](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk).
   

   </info>

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Получите [токен доступа](../../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token).
1. Просмотрите список виртуальных машин и скопируйте ID виртуальной машины, root-диск которой нужно заменить:

   ```console
   openstack server list
   ```
1. [Остановите](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) эту ВМ.
1. Просмотрите список дисков:

   ```console
   openstack volume list --long
   ```

1. Проверьте параметры диска, который выбран на замену root-диска:

   - Диск отключен от ВМ (`Status`: `available`). Если нет, [отключите диск](../../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk).
   - Диск является загрузочным (`Bootable`: `true`). Если нет, [сделайте загрузочным](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-changing-bootable-attribute).

1. Скопируйте идентификатор выбранного диска.
1. Замените root-диск:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   Выполните команду:

   ```console
   curl -g -i -X POST https://infra.mail.ru:8774/v2.1/servers/<ID_ВИРТУАЛЬНОЙ_МАШИНЫ>/action \
        -H "Accept: application/json" \
        -H "Content-Type: application/json" \
        -H "User-Agent: python-cinderclient" \
        -H "X-Auth-Token: <ТОКЕН>" \
        -d '{"replaceRoot": {"volume_id": "<ID_ЗАМЕНЯЮЩЕГО_ДИСКА>"}}'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   В PowerShell выполните команду:

   ```console
   curl.exe -g -i -X POST "https://infra.mail.ru:8774/v2.1/servers/<ID_ВИРТУАЛЬНОЙ_МАШИНЫ>/action" `
            -H "Accept: application/json" `
            -H "Content-Type: application/json" `
            -H "User-Agent: python-cinderclient" `
            -H "X-Auth-Token: <ТОКЕН>" `
            -d "{\"replaceRoot\": {\"volume_id\": \"<ID_ЗАМЕНЯЮЩЕГО_ДИСКА>\"}}"
   ```

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>