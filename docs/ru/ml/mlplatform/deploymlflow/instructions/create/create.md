# Создание инстанса MLflow Deploy {params[number=1;position=prefix;anchor=mlflowdeploy-instructions-create]}

В статье описано, как создать инстанс MLflow Deploy через личный кабинет VK Cloud.

Создать инстанс можно также с помощью следующих инструментов:

- [Terraform](/ru/tools-for-using-services/terraform/how-to-guides/mlplatform/deploymlflow);
- библиотека Cloud ML Platform, метод [create_deploy](../../../mlplatform-lib/lib-reference#mllib-lib-reference-create_deploy);
- [библиотека MLflow Deployment Client](../../how-to-guides/manage-mlflow-client).

Инстанс MLflow Deploy может быть создан только в связке с инстансом MLflow. В свою очередь, инстанс MLflow может работать в двух режимах: [совместно с JupyterHub](../../../concepts/mlflow-modes#mlplatform-with_jh) или отдельно, в [режиме Standalone](../../../concepts/mlflow-modes#mlplatform-standalone).

Прежде чем приступить к созданию инстанса MLflow Deploy, подготовьте необходимую инфраструктуру:

1. Если вам нужен инстанс MLflow, работающий совместно с JupyterHub, и инстанс JupyterHub еще не создан, [создайте](../../../jupyterhub/instructions/create) его.
1. [Создайте](../../../mlflow/instructions/create) инстанс MLflow или MLflow Standalone, если это еще не сделано.

Чтобы создать инстанс MLflow Deploy:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **ML Platform**.
1. Нажмите кнопку **Создать инстанс** на карточке **MLflow Deploy**.
1. На шаге **Конфигурация** укажите параметры инстанса:

    - **Имя инстанса**: задайте имя инстанса, оно также будет именем хоста (hostname) в ОС. Имя может содержать только латинские буквы, цифры и спецсимволы `-`, `_` и `.`.
    - **Категория виртуальной машины**: выберите [категорию](/ru/computing/iaas/concepts/vm/flavor) предустановленных конфигураций ВМ.
    - **Тип виртуальной машины**: выберите предустановленную конфигурацию ВМ.
    - **Зона доступности**: выберите [дата-центр](/ru/start/concepts/architecture#architecture-az), где будет запущен инстанс.
    - **Размер диска**: задайте размер диска ВМ в ГБ.
    - **Тип диска**: укажите [тип](/ru/computing/iaas/concepts/data-storage/disk-types#iaas-disk-types-list) создаваемого диска.
    - **Инстанс MLflow**: выберите инстанс MLflow или [MLflow Standalone](../../../concepts/mlflow-modes), к которому будет подключен инстанс MLflow Deploy.

1. Нажмите кнопку **Следующий шаг**.
1. На шаге **Выбор сети** выберите сеть, к которой подключен выбранный инстанс MLflow или [MLflow Standalone](../../../concepts/mlflow-modes).
1. Нажмите кнопку **Создать инстанс**.

Создание инстанса обычно занимает 10–15 минут. За это время на диске инстанса будет развернута операционная система и ВМ инстанса будет настроена в соответствии с выбранными параметрами.

Когда инстанс будет создан, откроется страница с его характеристиками.
