# Быстрый старт {params[number=1;position=prefix;anchor=mlflowdeploy-quickstart]}

Быстрый старт поможет вам начать работу с сервисом MLflow Deploy и познакомиться с его возможностями.

Пройдя все шаги быстрого старта, вы научитесь создавать инстанс MLflow Deploy и подключаться к нему.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mlflowdeploy-quickstart-before]}

<info>



Инстанс MLflow Deploy может быть создан только в связке с инстансом MLflow.

</info>

1. [Создайте](../../mlflow/quick-start#mlp-mlflow-quickstart-1_create_mlflow) инстанс MLflow, если это не было сделано ранее.
1. Сохраните:

    - имена инстанса MLflow и сети, к которой он подключен;
    - учетные данные администратора инстанса MLflow.

    Эти данные потребуются далее.

## 1. Создайте инстанс MLflow Deploy {params[number=1.2;position=prefix;anchor=mlflowdeploy-quickstart-1_create-instance]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform**.
1. Нажмите кнопку **Создать инстанс** в карточке **MLflow Deploy**.
1. На шаге **Конфигурация** выберите инстанс MLflow, к которому будет подключен инстанс MLflow Deploy.
1. Остальные параметры оставьте по умолчанию. Нажмите кнопку **Следующий шаг**.
1. На шаге **Выбор сети** выберите сеть, к которой подключен выбранный инстанс MLflow.
1. Нажмите кнопку **Создать инстанс**.
1. Дождитесь создания инстанса. Обычно это занимает 10–15 минут. Когда инстанс будет создан, откроется страница с его характеристиками.

## 2. Подключитесь к инстансу {params[number=1.3;position=prefix;anchor=mlflowdeploy-quickstart-2_connect-instance]}

1. Нажмите на ссылку в столбце **DNS-имя** для созданного инстанса.
1. Авторизуйтесь на инстансе MLflow Deploy, используя учетные данные администратора инстанса MLflow.

Откроется рабочий стол инстанса MLflow Deploy.

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=mlflowdeploy-quickstart-delete_unused]}

Инстансы MLflow Deploy тарифицируются. Если инстанс вам больше не нужен, [удалите](../instructions/manage#mlflowdeploy-instructions-manage-delete) его.
