# Управление инстансом MLflow Deploy {params[number=1;position=prefix;anchor=mlflowdeploy-instructions-manage]}

Управление инстансом MLflow Deploy доступно через личный кабинет VK Cloud. Удалить инстанс можно также с помощью библиотеки [Cloud ML Platform](../../../mlplatform-lib/lib-reference) или [MLflow Deployment Client](../../how-to-guides/manage-mlflow-client).

## Изменение типа виртуальной машины {params[number=1.1;position=prefix;anchor=mlflowdeploy-instructions-manage-change-vm-type]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Изменить тип виртуальной машины**.
1. В открывшемся окне выберите [категорию](/ru/computing/iaas/concepts/vm/flavor) виртуальных машин, чтобы отфильтровать список конфигураций ВМ.
1. В поле **Тип виртуальной машины** выберите предустановленную конфигурацию ВМ (CPU и RAM).
1. Нажмите кнопку **Сохранить**.

## Изменение размера диска {params[number=1.2;position=prefix;anchor=mlflowdeploy-instructions-manage-change-disk-size]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Изменить размер диска**.
1. В открывшемся окне измените размер диска. Минимальное значение — 50 ГБ.
1. Нажмите кнопку **Сохранить**.

## Остановка и запуск инстанса {params[number=1.3;position=prefix;anchor=mlflowdeploy-instructions-manage-pause]}

Это групповая операция: при необходимости можно остановить или запустить сразу несколько инстансов, выбрав их с помощью флажков.

Чтобы остановить инстанс:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Остановите инстанс одним из способов:

    - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Остановить**.
    - Выберите инстанс с помощью флажка, затем нажмите кнопку **Остановить**.
1. Подтвердите действие.

Чтобы запустить инстанс:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Запустите инстанс одним из способов:

    - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Запустить**.
    - Выберите инстанс с помощью флажка, затем нажмите кнопку **Запустить**.
1. Подтвердите действие.

## Перезагрузка инстанса {params[number=1.4;position=prefix;anchor=mlflowdeploy-instructions-manage-reload]}

<info>


Перезагрузка предполагает корректное завершение работы операционной системы ВМ инстанса (graceful shutdown).

</info>

Это групповая операция: при необходимости можно перезагрузить сразу несколько инстансов, выбрав их с помощью флажков.

Чтобы перезагрузить инстанс:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Перезагрузите инстанс одним из способов:

    - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Перезагрузить**.
    - Выберите инстанс с помощью флажка, затем нажмите кнопку **Перезагрузить**.
1. Подтвердите действие.

## Принудительный перезапуск инстанса {params[number=1.5;position=prefix;anchor=mlflowdeploy-instructions-manage-force-reload]}

Если инстанс не отвечает, используйте принудительный перезапуск.

<warn>



Принудительный перезапуск инстанса соответствует отключению и включению питания (power cycling). Несохраненные данные могут быть потеряны.

</warn>

Чтобы принудительно перезапустить инстанс:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Перезапустить принудительно**.
1. Подтвердите действие.

## Копирование ссылки на инстанс {params[number=1.6;position=prefix;anchor=mlflowdeploy-instructions-manage-copy-link]}

Вы можете поделиться ссылкой на инстанс с другими пользователями. По этой ссылке пользователи смогут открыть консоль инстанса и работать с ним.

Чтобы поделиться ссылкой на инстанс:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Копировать ссылку на MLflow**.

Ссылка будет скопирована в буфер обмена, она соответствует DNS-имени инстанса.

## Удаление инстанса {params[number=1.7;position=prefix;anchor=mlflowdeploy-instructions-manage-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>Библиотека Cloud ML Platform</tab>
<tab>Библиотека Deployment Client</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько инстансов, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform** → **Инстансы**.
1. Удалите инстанс одним из способов:

    - Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного инстанса и выберите пункт **Удалить**.
    - Выберите инстанс с помощью флажка, затем нажмите кнопку **Удалить**.
1. Подтвердите действие.

</tabpanel>
<tabpanel>



Используйте метод [delete_instance](../../../mlplatform-lib/lib-reference#mllib-lib-reference-delete_instance).

</tabpanel>
<tabpanel>



Используйте метод [delete_endpoint](../../how-to-guides/manage-mlflow-client#mlflowdeploy-htg-manage-ml-instance-manage-delete_deploy_server).

</tabpanel>
</tabs>
