# Cloud Monitoring {params[number=1;position=prefix;anchor=api-spec-monitoring2]}

REST API сервиса [Cloud Monitoring](../../../../monitoring-services/monitoring#monitoring) поддерживает чтение метрик, собранных агентом мониторинга:

- получение метрик для заданного момента времени;
- получение метрик для заданного диапазона времени;
- поиск метрик по их меткам.

Запросы на чтение метрик формулируются на языке [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/).

<details>
<summary>Получение эндпоинта, авторизация и аутентификация</summary>


1. Убедитесь, что на проекте включен сервис Cloud Monitoring, при необходимости подключите его через [техническую поддержку](/ru/contacts).
1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.
1. [Включите](../../rest-api/enable-api#rest-api-enable-activate) доступ по API, если это еще не сделано.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API Endpoints**.
1. Найдите эндпоинт для сервиса Cloud Monitoring. Если его нет в списке, используйте:

   - для региона Москва — `https://cloud.vk.ru/monitoring/query/v2`;
   - для региона Казахстан — `https://kz.cloud.vk.kz/monitoring/query/v2`.

1. [Получите](../../rest-api/case-keystone-token#rest-api-keystone-token) токен доступа `X-Auth-Token`.
</details>

<info>


Исходную спецификацию в формате JSON вы можете скачать по [ссылке](assets/monitoring-api.json "download").

</info>

![{swagger}](assets/monitoring-api.json)
