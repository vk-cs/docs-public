# Мониторинг портов коммутаторов {params[number=1;position=prefix;anchor=directconnect-port-monitoring]}

## Просмотр состояния портов коммутаторов {params[number=1.1;position=prefix;anchor=directconnect-port-state]}

Вы можете получить параметры портов коммутаторов, через которые происходит подключение к сервису Cloud Direct Connect, в личном кабинете или с помощью запроса к API.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Direct Connect**.

   Отобразится список портов коммутаторов Direct Connect, их статусы и информация о них.

1. Нажмите на имя нужного порта.

   На вкладке **Общая информация** отобразятся параметры порта:

   - имя физического коммутатора, на котором находится порт;
   - статус порта: `Up` или `Down`;
   - скорость входящего и исходящего трафика в битах в секунду;
   - скорость входящего и исходящего трафика в пакетах в секунду;
   - оптическая мощность входящего и исходящего сигнала.

</tabpanel>
<tabpanel>



1. [Активируйте](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) доступ по API.
1. Установите утилиты [cURL](https://curl.se) и [jq](https://jqlang.org/), если они еще не установлены.
1. [Получите](../../../../tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
1. Получите список всех соединений:

   ```console
    curl -X GET -H "X-Auth-Token: <ТОКЕН>" https://msk.cloud.vk.ru/junp/v1/connections/
    ```

    Здесь `<ТОКЕН>` — токен доступа к API.

1. Запишите значение параметра `uuid` из полученного ответа.

   <details>
   <summary>Пример ответа</summary>


   ```json

    [
      {
        "created_at": "2025-05-07T08:39:10.897867Z",
        "error_message": "string",
        "network_was_created": true,
        "status": "creating",
        "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "vni": 0,
        "availability_zone": "string",
        "network_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "project_id": "c0f86ff27eed95ede364764d37d5bf58",
        "noc": {
          "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
          "client_name": "",
          "switch": "string",
          "port": "string",
          "port_description": "eJ3t-GEdnh6VrRJy3bPqzURcDu12un3t",
          "native_vlan": true,
          "vlan": 3999,
          "vni": 0,
          "import_route_target": [
            "string"
          ],
          "export_route_target": [
            "string"
          ],
          "status": "string",
          "link_status": "string"
        }
      }
    ]

   ```

   
   </details>

1. Получите подробные данные о порте:

   ```console
   curl -X GET -H "X-Auth-Token: <ТОКЕН>" https://msk.cloud.vk.ru/junp/v1/connections/{connectionUuid}
   ```

   Здесь `connectionUuid` — значение параметра `uuid`, полученное при запросе списка соединений.

   <details>
   <summary>Пример ответа</summary>


   ```json
   {
      "created_at": "2025-05-07T08:39:10.897867Z",
      "error_message": "string",
      "network_was_created": true,
      "status": "creating",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "vni": 0,
      "availability_zone": "string",
      "network_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "project_id": "73d1f21eca4f6975e4f9e6a4c1c5871f",
      "noc": {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "client_name": "X4V3eauTi8B4P7ulM3pQLRpgUg",
        "switch": "string",
        "port": "string",
        "port_description": "7rVCLOt7XALCXK_u4F",
        "native_vlan": true,
        "vlan": 3999,
        "vni": 0,
        "import_route_target": [
          "string"
        ],
        "export_route_target": [
          "string"
        ],
        "status": "string",
        "link_status": "string",
        "last_flapped": "2024-12-19 10:30:45",
        "ingress_packets_rate": 0,
        "ingress_bits_rate": 0,
        "egress_packets_rate": 0,
        "egress_bits_rate": 0,
        "rx_power": [
          0
        ],
        "tx_power": [
          0
        ]
      }
    }
   ```

   Здесь:

   - `link_status` — статус порта: `Up` или `Down`;
   - `last_flapped` — время последнего изменения статуса;
   - `ingress_packets_rate` — скорость входящего трафика в пакетах в секунду;
   - `ingress_bits_rate` — скорость входящего трафика в битах в секунду;
   - `egress_packets_rate` — скорость исходящего трафика в пакетах в секунду;
   - `egress_bits_rate` — скорость исходящего трафика в битах в секунду;
   - `rx_power` — оптическая мощность входящего сигнала;
   - `tx_power` — оптическая мощность исходящего сигнала.

   
   </details>

</tabpanel>
</tabs>

<info>


Оптическая мощность может не отображаться, если коммутатор не поддерживает передачу этого параметра.

</info>

## Просмотр графиков состояния {params[number=1.2;position=prefix;anchor=directconnect-port-dashboards]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Direct Connect**.

   Отобразится список портов коммутаторов Direct Connect, их статусы и информация о них.

1. Нажмите на имя нужного порта.
1. Перейдите на вкладку **Мониторинг**.
1. Настройте период, за который будут отображены данные на графике.

   За выбранный период будут отображены графики состояния, собранные по следующим метрикам:

   - статус порта (`Up` или `Down`) и время последнего изменения статуса;
   - скорость входящего и исходящего трафика в битах в секунду;
   - скорость входящего и исходящего трафика в пакетах в секунду;
   - оптическая мощность входящего и исходящего сигнала.

</tabpanel>
</tabs>

<info>


Изменения статуса порта также записываются в [журнал событий](../../../../monitoring-services/event-log/instructions/view-event-log#event-log-manage) сервиса Cloud Audit.

</info>
