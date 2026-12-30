Чтобы добавить ваше image-based приложение в сервис Marketplace выполните [подготовительные шаги](#preparatory_steps). Затем:

1. [Создайте основу для файловой структуры сервисного пакета](#service_pack_structure).
1. [Опишите конфигурацию сервиса (тарифные планы, опции)](#service_config).
1. [Создайте манифесты Terraform с описанием конфигурации инфраструктуры для вашего сервиса](#service_infrastructure).
1. (Опционально) [Проверьте корректность указания существующих ресурсов в манифестах Terraform](#check_existing_resources).
1. (Опционально) [Протестируйте манифесты Terraform локально](#test_manifest_locally).
1. (Опционально) [Протестируйте манифесты Terraform с системой развертывания](#test_manifest_with_deploy_system).
1. (Опционально) [Просмотрите логи и результаты работы агента Marketplace](#agent_log).
1. [Загрузите сервисный пакет на Marketplace](#upload_package).
1. [Протестируйте загруженный сервис до публикации](#upload_test).
1. [Опубликуйте образ сервиса](#publish_service_image).
1. [Опубликуйте сервис в Marketplace](#publish_service).

## Подготовительные шаги {params[anchor=preparatory_steps]}

1. Убедитесь, что ваше приложение удовлетворяет [требованиям сервиса Marketplace](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/image_based).
1. [Создайте и загрузите](../create-ib-app-image) в VK Cloud образ image-based приложения.
1. Определитесь с [типом тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/billing) для вашего приложения, разработайте тарифные [планы](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) и [опции](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types).
1. [Подключитесь](../../../connect) к кабинету поставщика.

## 1. Создайте основу для файловой структуры сервисного пакета {params[anchor=service_pack_structure]}

Вся информация, необходимая для загрузки image-based приложения в Marketplace, подготавливается в виде сервисного пакета с определенной файловой структурой.

<details>
<summary>Пример файловой структуры сервисного пакета</summary>


```text
image_based_service
├── images
│   └── icon.png
├── parameters
│   ├── api_requests_daily_limit.yaml
│   ├── checklists_per_product.yaml
│   ├── export_issues.yaml
│   ├── groups.yaml
│   ├── members.yaml
│   └── report_notifications.yaml
├── plans
│   ├── advanced
│   ├── basic
│   └── free
│       └── deployment
│           ├── deploy.tf
│           ├── settings.yaml
│       ├── display.yaml
│       └── plan.yaml
├── full_description.md
├── service.yaml
└── version.yaml
```
</details>

<warn>


Для имен файлов и директорий сервисного пакета используйте только латинские буквы и знаки `_`.

</warn>

Чтобы подготовить файловую структуру:

1. Создайте директорию сервиса с именем `<ИМЯ_СЕРВИСА>`.
1. В директории сервиса создайте файл `version.yaml`. В файле укажите:

   ```yaml
   version: 0.0.1
   ```

1. В директории `<ИМЯ_СЕРВИСА>` создайте директории `images`, `parameters` и `plans`.
1. В директорию `images` поместите файл с иконкой сервиса в формате `.png` или `.svg`. Размер файла — не более 1 МБ. Разрешение изображения — не менее 62 × 62 пикселей.

   Иконка сервиса будет отображаться в карточке сервиса:

   - в каталоге Marketplace;
   - на вкладке **Описание сервиса** на странице сервиса.

## 2. Опишите конфигурацию сервиса (тарифные планы, опции) {params[anchor=service_config]}

Конфигурация сервиса описывается с помощью файлов формата `.yaml` и `.md`.

1. В директории `<ИМЯ_СЕРВИСА>` создайте файл `service.yaml` и заполните его.

   Файл `service.yaml` содержит:
   - общие параметры сервиса;
   - имена тарифных планов (далее — `<ИМЯ_ПЛАНА>`) в виде массива `plans`;
   - имена тарифных опций (далее — `<ИМЯ_ОПЦИИ>`) в виде массива `parameters` в секции `preview`.
   
   `<ИМЯ_ПЛАНА>` и `<ИМЯ_ОПЦИИ>` используются только внутри сервисного пакета и не отображаются в интерфейсе Marketplace.

   Структура файла:

   ```yaml
   # Общие параметры сервиса
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <ИМЯ_СЕРВИСА>
   short_description: <КОРОТКОЕ_ОПИСАНИЕ>
   singleton: <ФЛАГ>                        # true | false
   auto_bind: <ФЛАГ>                        # true | false
   icon: <ФАЙЛ>                             # Имя файла с иконкой сервиса
   help: <URL>                              # Ссылка на документацию сервиса
   bindable: <ФЛАГ>                         # true | false
   plan_updateable: <ФЛАГ>                  # true | false
   deactivatable: <ФЛАГ>                    # true | false
   bindings_retrievable: <ФЛАГ>             # true | false
   instances_retrievable: <ФЛАГ>            # true | false

   # Массив plans
   plans:
   - name: <ИМЯ_ПЛАНА_1>
   - name: <ИМЯ_ПЛАНА_2>

   # Секция preview
   preview:
   parameters:
   - name: <ИМЯ_ОПЦИИ_1>
   - name: <ИМЯ_ОПЦИИ_2>
   - name: <ИМЯ_ОПЦИИ_3>
   ```

   <details>
   <summary>Общие параметры сервиса</summary>


   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 20%;">
   <col style="width: 40%;">
   <col style="width: 20%;">
   <col style="width: 20%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор сервиса UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string (UUID4)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Ревизия сервиса. Сочетание ревизии и ID сервиса определяет его уникальность в Marketplace. Остальные параметры описывают характеристики конкретной ревизии сервиса</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя сервиса</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, до 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`short_description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Краткое описание сервиса, которое будет отображаться в его карточке:
   
   * в каталоге Marketplace;
   * на вкладке **Описание сервиса** на странице сервиса.
   
   Полное описание сервиса содержится в [файле full_description.md](/ru/tools-for-using-services/vendor-account/reference/ib-apps-full-description)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, до 120 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`singleton`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, есть ли ограничение в один инстанс сервиса на один проект облачной платформы</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`auto_bind`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли после развертывания сервиса автоматически создавать сервисную привязку</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`icon`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя файла с иконкой сервиса, находящегося в директории `images` [сервисного пакета](../../../instructions/manage-ib-apps/ib-add#service_pack_structure)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`help`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">URL документации сервиса</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">string, до 512 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, можно ли создавать сервисные привязки для этого сервиса. Значение должно быть `true`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plan_updateable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, может ли пользователь переходить с одного тарифного плана на другой без удаления сервиса.
   
   Значение параметра применяется для всех планов сервиса.
   
   Для image-based приложений значение должно быть `false`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`deactivatable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, можно ли временно приостановить использование сервиса</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`bindings_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли повторять попытку создания сервисной привязки в течение определенного времени, если предыдущая попытка не удалась</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`instances_retrievable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, нужно ли повторять попытку создания инстанса сервиса в течение определенного времени, если предыдущая попытка не удалась</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">boolean</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`plans`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Содержит [имена тарифных планов](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#ib-apps-param-service-plans) приложения</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`preview`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Содержит [имена тарифных опций](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/ib-apps-param#service_options_for_matrix) для матрицы тарифных планов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   <warn>

   
   
   Сочетание параметров `id` и `revision` должно быть уникальным в рамках Marketplace. Если приложение с такими же идентификатором и ревизией уже существует в Marketplace, то сервисный пакет не будет обновлен.
   
   

   </warn>
   
   На основании тарифных планов и опций, указанных в массивах `plans` и `preview`, формируется [матрица тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix).
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Массив plans</summary>


   
   
   В массиве `plans` с помощью ключей `name` перечисляются имена тарифных планов (`<ИМЯ_ПЛАНА>`), которые будут доступны пользователю Marketplace.
   
   Пример массива `plans`:
   
   ```yaml
   plans:
       - name: free
       - name: basic
   ```
   
   В этом примере перечислены тарифные планы `free` и `basic`. Их конфигурации должны быть описаны в директориях `plans/free` и `plans/basic` соответственно. В матрице тарифных планов эти планы будут отображаться с именами, заданными в параметре `description` файлов `plans/free/plan.yaml` и `plans/basic/plan.yaml`.
   
   <warn>

   
   
   Тарифные планы, не указанные в массиве `plans`, не отображаются в [матрице тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) в Marketplace.
   
   

   </warn>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Секция preview</summary>


   
   
   
   Секция `preview` содержит массив `parameters`. В этом массиве с помощью ключей `name` перечисляются имена тарифных опций (`<ИМЯ_ОПЦИИ>`), которые будут доступны пользователю Marketplace. Массив может быть пустым.
   
   Пример секции `preview`:
   
   ```yaml
   preview:
     parameters:
     - name: groups
     - name: products
   ```
   
   В этом примере перечислены тарифные опции `groups` и `products`. Они должны быть описаны в директории `parameters` в файлах `groups.yaml` и `products.yaml` соответственно. В матрице тарифных планов опции будут отображаться с именами, заданными в параметре `description` указанных YAML-файлов.
   
   <warn>

   
   
   Тарифные опции, не указанные в секции `preview`, не отображаются в [матрице тарифных планов](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix) в Marketplace.
   
   

   </warn>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Пример файла service.yaml</summary>


   
   
   
   
   ```yaml
   id: 72b70199-1823-40c8-aa7e-f43a23ddf380
   revision: v. 1.0
   name: VK Testers
   short_description: Программа крауд-тестирования с многотысячным коммьюнити бета-тестировщиков и собственной платформой для работы с данными
   singleton: false
   auto_bind: true
   icon: icon.png
   help: http://vk.cc/vktesters_po_faq
   bindable: true
   plan_updateable: false
   deactivatable: false
   bindings_retrievable: true
   instances_retrievable: true
   
   plans:
   - name: free
   - name: basic
   
   preview:
     parameters:
     - name: api_requests_daily_limit
     - name: groups
     - name: products
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. В директории `<ИМЯ_СЕРВИСА>` создайте файл `full_description.md` и заполните его описанием сервиса в формате Markdown. Содержание файла будет отображаться на его странице в Marketplace.

   Структура файла:

    ```md
   <!--Небольшое общее описание сервиса в 2-3 предложениях-->

   <!--Наименование поставщика-->

   ## Решаемые задачи

   <!--Для решения каких задач можно использовать сервис-->

   ## Характеристики сервиса:
   
   <!--Технические характеристики, желательно в форме таблицы-->

   <!--Требования к инфраструктуре, какие ресурсы могут быть использованы-->
   
   # Правила тарификации

   <!--По какой модели тарифицируется сервис, какие есть тарифные планы-->

   # Полезные ссылки

   <!--Ссылка на раздел Marketplace в документации VK Cloud + ссылка на документацию на портале поставщика-->

   # Техническая поддержка

   <!--Информация о технической поддержке сервиса, технической поддержки VK Cloud, контакты технической поддержки сервиса-->

   # Лицензионное соглашение
   <!--Ссылка на юридические документы VK Cloud и сервиса поставщика-->
    ```

   <details>
   <summary>Информация о сервисе</summary>


   
   
   
   
   
   В разделе указывается следующая информация:
   
   * Краткий обзор сервиса: что представляет собой сервис, какие задачи помогает решать (основные сценарии использования).
   * Кто является поставщиком:
   
     * Вендор.
     * Дистрибьютор.
     * VK.
   
      <info>

      
   
      Для opensource-решений поставщиком является VK.
   
      

      </info>
   * Информация о поставщике (опционально).
   
      <info>

      
   
      Для opensource-решений информация о поставщике не указывается.
   
      

      </info>
   * Характеристики сервиса, желательно в форме таблицы.
   
     * Тип сервиса: Image-based.
   
     * Версия сервиса (при наличии). Например, Usergate 7.01.
   
         <info>

         
   
         Версия сервиса не является ревизией сервиса, указанной в его конфигурации.
   
         

         </info>
     * Версия ОС. Например, Ubuntu 22.04.
     * Категория сервиса. Примеры:
   
       * Аналитика.
       * Базы данных.
       * Безопасность.
       * Инструменты для разработки.
       * VPN.
   
   * Варианты развертывания сервиса:
   
     * Одна ВМ.
     * Кластер.
   
   * Какая инфраструктура облачной платформы используется. Например, ВМ, виртуальные сети, DNS.
   * Требования к сети:
   
     * ВМ должна иметь доступ во внешнюю сеть.
     * В настройках подсети приватный DNS должен быть выключен.
   
   * (Опционально) Схемы сервиса и скриншоты интерфейса.
   
   <details>
   <summary>Пример заполнения раздела с информацией о сервисе (формат Markdown)</summary>

   
   ```markdown
   UserGate NGFW содержит все функции решений класса UTM (Unified Threat Management), обеспечивая безопасность от всевозможных интернет-угроз и управление интернет-доступом. UserGate NGFW осуществляет защиту от атак, управление трафиком, аутентификацию интернет-пользователей, а также обеспечивает безопасность посещения сотрудниками интернет-ресурсов, ограждает их от загрузки опасного и вредоносного содержимого.
   
   Поставщик сервиса: компания UserGate.
   
   ## Решаемые задачи
   
   ### Как межсетевой экран
   
   * Разграничение внешнего интернет-пространства от внутренней или корпоративной сети на физической границе.
   * VPN-шлюз для организации доступа и аутентификации конкретных удаленных пользователей к конкретным информационным системам.
   * Организация гибридной среды типа локальная инфраструктура-облако посредством Site-to-Site VPN L2TP IPSec и объединения филиалов с центром и облаком VK Cloud.
   
   ## Характеристики сервиса:
   |                      |                  |
   |----------------------|------------------|
   | Тип сервиса          |       Image-based|
   | ОС                   |              UGOS|
   | Версия сервиса       |     Usergate 7.01|
   | Категория сервиса    |      Безопасность|
   
   > Image-based — тип сервиса, который развертывается на основе образов виртуальных машин на инфраструктуре VK Cloud.
   <br>Для функционирования данного продукта используются:
   > * Виртуальная машина.
   > * Виртуальные сети.
   > * Floating IP-адреса.
   
   **Минимальные требования к инфраструктуре**
   Виртуальные машины:
   * vCPU: 2.
   * RAM: 8 ГБ.
   * Размер дисков: не менее 100 ГБ.
   * Сеть:
       * ВМ должна иметь доступ во внешнюю сеть.
       * В настройках подсети приватный DNS должен быть **выключен**.
   ```
   
   
   </details>
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Правила тарификации</summary>


   
   
   
   
   
   
   
   Правила тарификации описываются в свободной форме. Рекомендуется:
   
   * Указать [тип тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing).
   * Указать, где можно ознакомиться с тарифными планами, если их несколько. Пример: «С правилами тарификации можно ознакомиться в матрице тарифных планов на странице сервиса».
   * Упомянуть, что платные тарифные опции, если они есть, тарифицируются дополнительно к стоимости тарифного плана.
   * Описать тарифные планы с договорной ценой, если они есть.
   * Объяснить, что стоимость инфраструктуры облачной платформы тарифицируется отдельно.
   
   <warn>

   
   
   Если image-based приложение использует инфраструктуру облачной платформы, объем и стоимость которой невозможно определить на момент подключения сервиса (например, хранение накапливаемой по мере работы информации — бекапы), необходимо сообщить об этом в описании правил тарификации.
   
   

   </warn>
   
   Пример заполнения подраздела с правилами тарификации (формат Markdown):
   
   ```markdown
   # Правила тарификации
   Сервис предоставляется по модели Bring Your Own License. Тарификация осуществляется только за потребляемую инфраструктуру VK Cloud. Ее стоимость можно оценить в блоке **Детализация** в мастере конфигурации тарифного плана. Итоговая стоимость будет отображена на последней странице мастера конфигурации тарифного плана.
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Полезные ссылки</summary>


   
   
   
   
   
   
   
   
   
   * Ссылка на краткую документацию, описывающую начало работы с сервисом — ссылка на статью [Настройка сервисов магазина приложений](/ru/applications-and-services/marketplace/initial-configuration).
   * Ссылка на полную документацию, опубликованную разработчиком сервиса.
   
   Пример заполнения раздела с полезными ссылками (формат Markdown):
   
   ```markdown
   # Полезные ссылки
   - [Документация c первыми шагами](<ССЫЛКА_НА_ПОРТАЛ_ДОКУМЕНТАЦИИ_VK_CLOUD> "На портале документации VK Cloud") — инструкции по получению доступа, первоначальной настройке и началу использования сервиса после развертывания инстанса.
   - [Полная документация сервиса](<ССЫЛКА_НА_ДОКУМЕНТАЦИЮ_РАЗРАБОТЧИКА> "На сайте поставщика").
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Техническая поддержка</summary>


   
   
   
   
   
   
   
   
   
   
   В разделе приводятся:
   
   * Правила получения технической поддержки сервиса.
   * Правила получения технической поддержки по инфраструктуре облачной платформы.
   * Контакты технической поддержки.
   
   Пример заполнения раздела о технической поддержке (формат Markdown):
   
   ```markdown
   # Техническая поддержка
   Услуга по технической поддержке UserGate NGFW приобретается вместе с лицензией на продукт. Поддержка осуществляется поставщиком на [Портале технической поддержки](https://support.usergate.com/ru) в соответствии с [Регламентом технической поддержки](https://support.usergate.com/ru/technical-support-regulations).
   По запросу [команда Professional Services](https://cloud.vk.ru/professional-services/) VK Cloud осуществляет расширенную техническую поддержку UserGate NGFW.
   
   Команда VK Cloud осуществляет техническую поддержку по вопросам функционирования инфраструктуры VK Cloud. Информация об условиях оказания техподдержки и способах обращения находится на странице [Условия оказания поддержки](/ru/start/support/support-info).
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Лицензионное соглашение</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   В разделе указываются:
   
   * Ссылки:
   
     * На [Пользовательское соглашение магазина приложений](/ru/start/legal/offer/private-special-conditions/policy-marketplace)
     * На пользовательское соглашение сервиса.
   
   * Для Open Source-решений — дисклеймер о лицензиях Open Source.
   
   Пример заполнения раздела о лицензионном соглашении (формат Markdown):
   
   ```markdown
   # Лицензионное соглашение
   Используя сервис UserGate NGFW, вы соглашаетесь с:
   - [Пользовательским соглашением магазина приложений](https://cloud.vk.ru/docs/ru/start/legal/offer/private-special-conditions/policy-marketplace).
   - [Лицензионным соглашением на использование UserGate NGFW](https://www.usergate.com/ru/usergate-eula).
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. В директории `parameters` для каждой [тарифной опции](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_option_types) создайте файл `<ИМЯ_ОПЦИИ>.yaml` и заполните его согласно [примерам](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options-examples).

   Для платных тарифных опций на период тестирования укажите минимальную стоимость сервиса, чтобы не допустить лишнего потребления средств.

1. В директории `plans` для каждого тарифного плана cоздайте директорию `<ИМЯ_ПЛАНА>`. В каждой директории `<ИМЯ_ПЛАНА>` создайте и заполните файл `plan.yaml`:

   Структура файла:

   ```yaml
   # Общие параметры тарифного плана
   id: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
   revision: v. X.X
   name: <ИМЯ_ПЛАНА>
   description: <КОРОТКОЕ_ОПИСАНИЕ>
   free: <ФЛАГ> # true | false

   # Секция billing
   billing:
   cost: <СТОИМОСТЬ>
   refundable: <ФЛАГ> # true | false
   billing_cycle_flat: <ДЛИНА_ОТЧЕТНОГО_ПЕРИОДА>

   # Секция parameters_patch
   parameters_patch:
   users:
      schema.const: 5000
   volume_data_size:
      schema.default: 550
      schema.minimum: 550
   ```

   <details>
   <summary>Общие параметры тарифного плана</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top"> Имя</th>
   <th class="tableblock halign-left valign-top"> Описание</th>
   <th class="tableblock halign-left valign-top"> Формат</th>
   <th class="tableblock halign-left valign-top"> Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `id`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Идентификатор тарифного плана UUID4 (ID), сформированный с помощью генератора UUID4</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string (UUID4)`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `revision`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Ревизия тарифного плана. Сочетание ревизии и ID тарифного плана определяет его уникальность в сервисе. Остальные параметры описывают характеристики конкретной ревизии тарифного плана.
   
   <warn>

   
   
   Если тарифный план с такими же идентификатором и ревизией уже существует в этом сервисе, план не будет обновлен
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Техническое имя тарифного плана, которое не отображается в интерфейсе Marketplace. Может содержать только латинские буквы и символ `_`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Имя тарифного плана, которое отображается в интерфейсе Marketplace</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `string`, до 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `free`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Определяет, является ли тарифный план бесплатным</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `billing`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> [Секция billing тарифного плана](#plan_billing), определяет стоимость тарифного плана без учета платных тарифных опций</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `parameters_patch`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> [Секция parameters_patch](#plan_options), выборочно переопределяет параметры тарифных опций для конкретного плана</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> `resource_usages`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Список постоплатных тарифных опций.
   
   <warn>

   
   
   Нельзя указать для тарифного плана с предоплатными тарифными опциями
   
   

   </warn></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> Да — для плана с постоплатными опциями</p></td>
   </tr>
   </tbody>
   </table>
   
   
   
   
   
   
   
   
   
   
   
   
   
   

   (Опционально) Если тарифный план бесплатный, в [секции resource_usage](../../../reference/ib-apps-reference/ib-plan#plan_parameters) перечислите постоплатные тарифные опции.

      В рамках одного тарифного плана допускаются только опции одного типа [тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing): тарифный план с предоплатными опциями или тарифный план с постоплатными опциями.

   
   </details>

   <details>
   <summary>Секция billing тарифного плана</summary>

   
   Укажите стоимость тарифного плана за отчетный период без учета платных тарифных опций.

   Ненулевую стоимость тарифного плана можно указать только для предоплатного типа [тарификации](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing). Чтобы эффективно использовать [выделенные бонусные средства](#preparatory_steps), укажите тестовую стоимость для тарифного плана на период тестирования сервиса в Marketplace.

   <warn>

   

   Стоимость использования вычислительных ресурсов платформы VK Cloud не входит в стоимость тарифного плана сервиса.

   

   </warn>

   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Параметры секции:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 23.0769%;">
   <col style="width: 38.4615%;">
   <col style="width: 15.3846%;">
   <col style="width: 7.6923%;">
   <col style="width: 15.3847%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный</th>
   <th class="tableblock halign-left valign-top">Значение по умолчанию
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Стоимость тарифного плана за отчетный период без учета платных тарифных опций. Задается в валюте страны, где развернут Marketplace.
   
   Для бесплатного тарифного плана — `0`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`float`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`refundable`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Определяет, возвращать или нет на бонусный счет проекта денежные средства за оставшиеся дни расчетного периода, если пользователь изменил тарифный план или удалил инстанс сервиса.
   
   Параметр влияет на дату списания оплаты за сервис, когда пользователь изменяет тарифный план (редактирует тарифные опции или переходит на новый):
   
   - Если `true`, дата не изменяется.
   - Если `false`, дата обновляется до даты изменения тарифного плана
   </p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`true`
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`billing_cycle_flat`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Длительность отчетного периода для тарификации.
   
   Формат записи: `<КОЛИЧЕСТВО_МЕСЯЦЕВ> mons <КОЛИЧЕСТВО_ДНЕЙ> days`. Например, `1 mons 15 days`, `30 days`.
   
   <info>

   
   
   Количество дней в месяце `mons` рассчитывается на основе календарного значения, поэтому периоды `1 mons 0 days` и `0 mons 31 days` не равны между собой.
   
   

   </info></p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`1 mons 0 days`</p></td>
   </tr>
   </tbody>
   </table>
   
   Пример заполнения секции `billing`:
   
   ```yaml
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons 0 days
   ```
   
   
   
   
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Секция parameters_patch</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   В секции выборочно переопределяются параметры тарифных опций для тарифного плана: отдельные параметры или целые секции описания тарифной опции.
   
   <tabs>
   <tablist>
   <tab>Переопределение отдельных параметров тарифных опций</tab>
   <tab>Переопределение секции тарифной опции целиком</tab>
   </tablist>
   <tabpanel>
   
   
   
   Для каждого переопределяемого параметра указывается его имя с путем до корневой секции. Имя параметра и имена его родительских секций разделяются точками.
   
   Пример переопределения параметров тарифных опций:
   
   ```yaml
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   В этом примере новые значения получают:
   
   - параметр `cost` в секции `schema` тарифной опции `users`;
   - параметры `default` и `minimum` в секции `schema` тарифной опции `volume_data_size`.
   
   Возможные параметры в зависимости от типа тарифной опции приведены в разделе [YAML-файл тарифной опции](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tariff-options).
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Переопределяемая секция тарифной опции указывается в том же формате, что и в YAML-файле тарифной опции.
   
   Пример переопределения секции `billing` тарифной опции:
   
   ```yaml
   parameters_patch:
     assemblies_size:
       billing:
         base: 25
         cost: 0
         unit:
           size: 100
   ```
   
   В этом примере секция `billing` тарифной опции `assemblies_size` целиком заменяется на новую.
   
   
   
   </tabpanel>
   </tabs>
   
   <warn>

   
   Одновременное переопределение секции целиком и отдельного параметра из этой секции запрещено.
   

   </warn>
   
   Значения параметров, указанные в секции `parameters_patch`, имеют приоритет над значениями из YAML-файлов тарифных опций.
   
   Если в тарифных планах используются опции, которые сильно отличаются друг от друга:
   
   - Рекомендуется описать каждую опцию отдельным YAML-файлом в директории `parameters`.
   - Не рекомендуется описывать одну тарифную опцию для всех тарифных планов и переопределять большинство ее параметров в разных тарифных планах.
   
   
   
   
   
   
   
   
   
   
   
   

   (Опционально) В [секции parameters_patch](../../../reference/ib-apps-reference/ib-plan#plan_options) переопределите нужные параметры тарифных опций для тарифного плана `<ИМЯ_ПЛАНА>`.

   
   </details>

   <details>
   <summary>Пример файла plan.yaml</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   ```yaml
   id: b2b42648-XXXX-b4cddbf010b2
   revision: v. 1.0
   name: basic
   description: Базовый
   free: false
   
   billing:
     cost: 2000
     refundable: true
     billing_cycle_flat: 1 mons
   
   parameters_patch:
     users:
       schema.const: 5000
     volume_data_size:
       schema.default: 550
       schema.minimum: 550
   ```
   
   
   
   
   
   
   
   
   
   

   
   </details>

1. В директории `<ИМЯ_ПЛАНА>` создайте и заполните файл `display.yaml` с описанием мастера конфигурации тарифного плана. Мастер конфигурации тарифного плана будет отображаться в Marketplace при подключении сервиса или обновлении тарифного плана.

   <details>
   <summary>Массив pages</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Массив описывает страницы мастера конфигурации для тарифного плана. На каждой странице отображается одна или несколько групп тарифных опций. Максимальное количество страниц — 5.
   
   <warn>

   
   
   Каждая тарифная опция плана должна входить в одну и только одну группу.
   
   

   </warn>
   
   Параметры массива `pages`:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя страницы мастера конфигурации, не более 32 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Группы тарифных опций, отображаемые на конкретной странице мастера конфигурации</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя группы тарифных опций, не более 255 символов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Список имен тарифных опций, входящих в группу.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Список, элемент списка — `string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters.name`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции, совпадающее с именем YAML-файла этой опции: `<ИМЯ_ОПЦИИ>`.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   По умолчанию в мастере конфигурации тарифного плана отображаются все группы тарифных опций (`groups`), указанные в массиве `pages`. Для отображения или скрытия групп в зависимости от заданных условий используется [конструкция when](#when_construction).
   
   
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Массив entities</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Массив описывает элементы инфраструктуры VK Cloud, которые будут тарифицироваться в рамках тарифного плана.
   
   <warn>

   
   
   [Манифесты Terraform](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) должны содержать описание элементов инфраструктуры из `entities`.
   
   

   </warn>
   
   По умолчанию в мастере конфигурации тарифного плана указывается стоимость всех элементов инфраструктуры, описанных в массиве `entities`. Для отображения или скрытия стоимости инфраструктуры в зависимости от заданных условий используется [конструкция when](#when_construction).
   
   Общие параметры массива `entities`:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`entity`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тип элемента инфраструктуры:
   
   * `vm` — ВМ.
   * `load_balancing` — балансировщик нагрузки.
   * `floating_ip` — внешний IP-адрес.</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Описание элемента инфраструктуры</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
   </tr>
   </tbody>
   </table>
   
   Пример описания страницы **Настройки сервиса** в мастере конфигурации тарифного плана:
   
   ```yaml
   pages:
   - name: Настройки сервиса # Имя страницы
     groups:
     - name: Сервер # Имя группы тарифных опций
       parameters:
       - name: network # Имя тарифной опции
       - name: vm
       - name: az
   
     - name: Системный диск
       parameters:
       - name: volume_size
       - name: volume_type
   ```
   
   
   
   
   
   
   
   

   <details>
   <summary>ВМ</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Параметры массива `entities` для ВМ:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество ВМ, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество ВМ</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество ВМ</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тип ВМ, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">[ID шаблона конфигурации ВМ](/ru/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), описывающей тип ВМ: `datasource.type` = `flavor`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Диски ВМ. Каждый диск описывается секциями `type` и `size`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline"), если в массиве `pages` указана опция типа `datasource.type` = `volume_type`
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска.
   
   Возможные значения:
   
   * `ceph-ssd` — диск типа SSD.
   * `ceph-hdd` — диск типа HDD.
   * `high-iops` — диск типа High-IOPS SSD (SSD с повышенной производительностью).</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), описывающей тип диска: `datasource.type` = `volume_type`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет размер диска</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   <warn>

   
   
   Массив `disks` в описании ВМ является обязательным, если в массиве `pages` тарифного плана используется тарифная опция типа `datasource`, описывающая тип диска.
   
   

   </warn>
   
   Пример описания ВМ для мастера конфигурации тарифного плана:
   
   ```yaml
   entities:
     - entity: vm
       description: Виртуальная машина
       count:
         const: 1
       flavor:
         param: ds-flavor # Имя тарифной опции
       disks:
         - type:
             param: root_type
           size:
             param: root_size
         - type:
             param: data_type
           size:
             param: data_size
   ```
   
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Балансировщик нагрузки</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Параметры массива `entities` для балансировщика нагрузки:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество балансировщиков нагрузки, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество балансировщиков</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество балансировщиков</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   Пример описания балансировщика нагрузки для мастера конфигурации тарифного плана:
   
   ```yaml
   entities:
     - entity: load_balancing
       count:
         param: number_balancing # Имя тарифной опции
   ```
   
   
   
   
   
   

   
   </details>

   <details>
   <summary>Внешний IP-адрес</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Параметры массива `entities` для внешнего IP-адреса:
   
   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 18.1818%;">
   <col style="width: 45.4545%;">
   <col style="width: 18.1818%;">
   <col style="width: 18.1819%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Имя</th>
   <th class="tableblock halign-left valign-top">Описание</th>
   <th class="tableblock halign-left valign-top">Формат</th>
   <th class="tableblock halign-left valign-top">Обязательный
   </th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество внешних IP-адресов, задается параметром `const` или `param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Количество внешних IP-адресов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —
   </p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Имя тарифной опции (`<ИМЯ_ОПЦИИ>`), значение которой определяет количество внешних IP-адресов</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
   </tr>
   </tbody>
   </table>
   
   Пример описания внешнего IP-адреса для мастера конфигурации тарифного плана:
   
   ```yaml
   entities:
     - entity: floating_ip
       count:
         const: 1
   ```
   
   
   
   
   

   
   </details>

   
   </details>

   <details>
   <summary>Конструкция when</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   Конструкция `when` управляет условным ветвлением при отображении мастера тарифного плана. Она содержит:
   
   * Тип условия:
   
     * `when.in` — проверка равенства значений, заданных параметрами `key` и `values`. Условие выполнено, если значение `key` равно хотя бы одному из значений `values`.
     * `when.not_in` — проверка неравенства значений, заданных параметрами `key` и `values`. Условие выполнено, если значение `key` не равно ни одному из значений `values`.
   
   * Критерии. Задаются параметрами `key` и `values` одним из способов:
   
     * Через параметр `param` — чтобы использовать значение конкретной тарифной опции.
     * Через параметр `const` — чтобы использовать фиксированное значение.
   
     В `key` можно задать одно значение, в `values` — одно или несколько.
   
   Структура `when` в формате YAML:
   
   ```yaml
   when:
     in: # или not_in
       key:
         param: <ИМЯ_ОПЦИИ> # или const: <ЗНАЧЕНИЕ>
       values:
         - const: <ЗНАЧЕНИЕ>
         - param: <ИМЯ_ОПЦИИ>
         ...
   ```
   Здесь:
   
   * `<ИМЯ_ОПЦИИ>` — имя тарифной опции, совпадающее с именем YAML-файла этой опции.
   * `<ЗНАЧЕНИЕ>` — фиксированное значение.
   
   <warn>

   
   
   Ресурсы в [манифестах Terraform](/ru/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) должны быть описаны с учетом условий, заданных в конструкциях `when`.
   
   

   </warn>
   
   
   
   

   <details>
   <summary>Конструкция when в массиве pages</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   В массиве `pages` конструкция `when` используется, чтобы задать условие, которое определяет, нужно ли в мастере конфигурации тарифного плана отображать группу тарифных опций.
   
   <warn>

   
   
   Поддерживается только первый уровень иерархии в условиях отображения групп. Если в группе опций указана конструкция `when`, тарифные опции из этой группы, перечисленные в массиве `parameters`, нельзя использовать в конструкции `when` в других группах.
   
   

   </warn>
   
   Одна и та же тарифная опция может использоваться в конструкциях `when` в разных группах. В зависимости от значения тарифной опции в мастере конфигурации будут отображаться те или иные группы.
   
   При использовании конструкции `when` страница с группами тарифных опций будет скрыта, если одновременно выполняются следующие условия:
   
   * В рамках одной страницы все группы имеют конструкцию `when`.
   * В мастере конфигурации тарифного плана заданы такие значения тарифных опций, что условия во всех группах на этой странице не выполняются.
   
   Пример использования конструкции `when` в массиве `pages`:
   
   ```yaml
   pages:
   - name: Настройки бекапа # Имя страницы
     groups:
     - name: High-frequency бекап # Имя группы тарифных опций
       parameters:
       - name: frequency_per_day # Имя тарифной опции
       when:
         in:
           key:
             param: backup_method # Имя тарифной опции
           values:
             - const: high-frequency
   ```
   
   В этом примере группа `High-frequency бекап` с тарифной опцией `frequency_per_day` отобразится, если в мастере конфигурации пользователь выбрал значение `high-frequency` для тарифной опции `backup_method`. Далее пользователь сможет выбрать частоту создания бекапов.
   
   Тарифная опция `backup_method`:
   
   * может использоваться в конструкции `when` в других группах;
   * должна быть указана в массиве `parameters` в другой группе.
   
   Тарифная опция `frequency_per_day` не может использоваться в других группах:
   
   * в конструкции `when` — потому что поддерживается только один уровень иерархии условий;
   * в `parameters` — потому что одна тарифная опция может быть указана только в одной группе.
   
   
   

   
   </details>

   <details>
   <summary>Конструкция when в массиве entities</summary>


   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   
   В массиве `entities` конструкция `when` используется, чтобы задать условие, которое определяет, нужно ли в мастере конфигурации тарифного плана отображать стоимость элемента инфраструктуры, описанного в массиве `entities`.
   
   Пример использования конструкции `when` в массиве `entities`:
   
   ```yaml
   entities:
     - entity: vm
       description: alkair_software
       when:
         in:
           key:
             param: need_install_alkair_software # Имя тарифной опции
           values:
             - const: true
       flavor:
         const: 6a7a0690-943a-4921-936e-2849970ccfba # Тип ВМ (CPU, RAM). В этом примере ВМ с 2 CPU и 3 ГБ RAM
       count:
         const: 1
       disks:
         - type:
             const: high-iops # Тип диска
           size:
             const: 500 # Размер диска
   ```
   
   В этом примере приведена настройка отображения стоимости ВМ для ПО Алькаир. Если пользователь выберет для тарифной опции `need_install_alkair_software` значение `true`, в мастере конфигурации тарифного плана будет отображена стоимость ВМ, описанной в элементе `entities.entity`.
   
   

   
   </details>

   
   </details>

## 3. Создайте манифесты Terraform с описанием конфигурации инфраструктуры для сервиса {params[anchor=service_infrastructure]}

   1. В директории `plans/<ИМЯ_ПЛАНА>` создайте директорию `deployment`.
   1. В директории `deployment` создайте и заполните:

      - Файл `deploy.tf` с [манифестом Terraform](../../../reference/ib-apps-reference/tf-manifest), описывающим инфраструктуру и процесс развертывания в Marketplace тарифного плана `<ИМЯ_ПЛАНА>`.

         <info>

         

         Также поддерживается работа с несколькими манифестами.

         

         </info>

      - (Опционально) [Файл settings.yaml](../../../reference/ib-apps-reference/tfmanifest_settings) с настройками выполнения манифеста. Если в сервисном пакете нет файла `settings.yaml`, к манифестам Terraform будут применены значения параметров по умолчанию.

## 4. (Опционально) Проверьте корректность указания существующих ресурсов в манифестах Terraform {params[anchor=check_existing_resources]}

Чтобы сократить время тестирования манифестов Terraform и исключить попытки создания ресурсов с некорректной конфигурацией, перед тестированием манифестов рекомендуется проверить, что в них верно указаны параметры уже существующих ресурсов VK Cloud, например: тип ВМ, образ сервиса и т.д.

1. [Установите Terraform и настройте окружение](/ru/tools-for-using-services/terraform/quick-start), если это не сделано ранее.
1. В рабочей директории выполните команду:

   ```console
   terraform init
   ```

1. В рабочей директории создайте файл `main.tf`.
1. Поместите в файл `main.tf` обращения к нужным [источникам данных провайдера VK CS](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources).

   Пример обращения к источнику данных [vkcs_compute_flavor](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs/data-sources):

   ```hcl
   data "vkcs_compute_flavor" "compute" {
   flavor_id = "4e115a9b-XXXX-95cf130d63c7"
   }
   ```

   В этом примере проверяется, что тип ВМ с ID `4e115a9b-XXXX-95cf130d63c7` существует в VK Cloud.

1. В рабочей директории выполните команду:

   ```console
   terraform apply
   ```

   При запросе подтверждения введите `yes`.

1. Дождитесь завершения операции. Убедитесь, что при обращении к источникам данных не возникло ошибок.

## 5. (Опционально) Протестируйте манифесты Terraform локально {params[anchor=test_manifest_locally]}

Протестируйте локально манифесты Terraform `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` для каждого тарифного плана вашего приложения, используя [инструкцию](../local-tfmanifest-testing).

## 6. (Опционально) Протестируйте манифесты Terraform с системой развертывания {params[anchor=test_manifest_with_deploy_system]}

Перед загрузкой сервисного пакета на Marketplace протестируйте каждый манифест Terraform `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf`для каждого плана вашего приложения с помощью API системы развертывания:

1. [Активируйте](/ru/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) доступ по API, если это не было сделано ранее.
1. [Получите](/ru/tools-for-using-services/api/rest-api/case-keystone-token#rest-api-keystone-token-gen) токен доступа к API.
1. [Загрузите](../../../reference/ib-apps-reference/test-tfmanifest#upload_terraform_manifest) один из манифестов `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` в систему развертывания.
1. [Проверьте](../../../reference/ib-apps-reference/test-tfmanifest#check_terraform_configuration) текущую конфигурацию загруженного манифеста.
1. [Создайте](../../../reference/ib-apps-reference/test-tfmanifest#create_service_instance) инстанс сервиса.
1. В процессе создания и после создания инстанса [проверьте](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status) его статус. Если статус `failed`, [найдите](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log) описание ошибки в логах инстанса.
1. [Удалите](../../../reference/ib-apps-reference/test-tfmanifest#delete_service_instance) инстанс сервиса.
1. [Проверьте](../../../reference/ib-apps-reference/test-tfmanifest#check_instance_status) статус удаленного инстанса сервиса. Если статус `failed`, [найдите](../../../reference/ib-apps-reference/test-tfmanifest#deploysystemtest_log) описание ошибки в логах инстанса.

Аналогичным образом протестируйте манифесты для остальных тарифных планов вашего приложения.

## 7. (Опционально) Просмотрите логи и результаты работы агента Marketplace {params[anchor=agent_log]}

Вы можете выявить ошибки при развертывании инстанса сервиса, просмотрев логи и результаты работы агента Marketplace. Они доступны, если при развертывании вашего приложения используются [скрипты](../../../reference/ib-apps-reference/tfmanifest_script), которые выполняются с помощью ресурса [ivkcs_agent_exec](/ru/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_exec).

Чтобы посмотреть логи и результаты работы агента:

1. [Подключитесь к ВМ](/ru/computing/iaas/instructions/vm/vm-connect), на которой установлен агент, по протоколу удаленного доступа или с помощью VNC-консоли в личном кабинете VK Cloud.

   Имя ВМ, на которой был установлен агент, задано в ресурсе `ivkcs_agent_init` или `ivkcs_user_data` в манифесте `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf`.

1. Чтобы просмотреть логи, выполните команду `journalctl -u sower`.
1. Чтобы просмотреть результаты, перейдите в директорию `/etc/sower/result`.

## 8. Загрузите сервисный пакет на Marketplace {params[anchor=upload_package]}

1. Запакуйте сервисный пакет, т.е. директорию `<ИМЯ_СЕРВИСА>` с конфигурационными файлами сервиса и манифестами Terraform, в zip-архив. Размер архива должен быть не более 30 МБ.
1. Загрузите архив на Marketplace одним из следующих способов:

   <tabs>
   <tablist>
   <tab>Кабинет поставщика</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. В разделе **Магазин приложений** нажмите кнопку **Перейти в кабинет поставщика**.
   1. На вкладке **Управление сервисами** нажмите кнопку **Добавить сервис**.
   1. Выберите zip-архив на своем устройстве для загрузки в систему.
   1. Нажмите кнопку **Добавить**.

   После этого добавленный сервис появится в списке сервисов в статусе `Скрыто`. Файл загруженного архива будет отправлен на валидацию.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Выполните запрос к сервису Infra API со следующими параметрами:

   - Метод запроса: `POST`.
   - Путь запроса: `https://<ХОСТ_VK_CLOUD>/marketplace/api/infra-api/api/v1-public/product`.

      Здесь `<ХОСТ_VK_CLOUD>` — доменное имя платформы VK CLOUD `https://cloud.vk.ru`.

   - Тело запроса: zip-архив.
   - `x-service-token`: `<СЕРВИСНЫЙ_КЛЮЧ>` — сервисный ключ, полученный от Marketplace на [этапе подготовки](#preparatory_steps).

   Пример запроса на загрузку сервисного пакета на Marketplace:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product \
   -H 'x-service-token: <SERVICE_TOKEN>' \
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product ^
   -H "x-service-token: <SERVICE_TOKEN>" ^
   -F "upload=@/home/VKservice.zip"
   ```

   
   
   </tabpanel>
   </tabs>

   HTTP-коды ответа:

      - `204` — сервисный пакет загружен.
      - `400`, `404`, `500` — ошибка выполнения запроса.
      - `401` — ошибка авторизации.

   Конфигурационные файлы, описывающие тарифные планы и опции сервиса, будут переданы image-based брокеру, манифесты Terraform — системе развертывания.

   
   
   </tabpanel>
   </tabs>

   Сервисный пакет, загруженный на Marketplace, сначала попадет в тестовое пространство имен, после публикации — в открытое.

1. После окончания загрузки сервиса зайдите в личный кабинет VK Cloud и убедитесь, что сервис отображается в Marketplace. Загруженный сервис будет доступен только пользователям тестовых пространств имен Marketplace, указанных в [сервисном ключе](#preparatory_steps).

   Если после загрузки сервис не отображается в Marketplace, выйдите из личного кабинета и войдите заново.

## 9. Протестируйте загруженный сервис до публикации {params[anchor=upload_test]}

<info>


Для тестирования сервиса используйте бонусы, полученные от Marketplace на [этапе подготовки](#preparatory_steps).

</info>

Чтобы проверить, как сервис будет функционировать в тестовом пространстве имен Marketplace:

1. [Перейдите](https://msk.cloud.vk.ru/app/services/marketplace) в раздел **Магазин приложений** личного кабинета VK Cloud.
1. Нажмите кнопку **Все решения**.
1. Нажмите на карточку вашего сервиса и перейдите на вкладку **Тарифные планы**.
1. Убедитесь, что мастер конфигурации каждого тарифного плана отображается корректно.
1. Подключите сервис. Убедитесь, что развертывание инстанса сервиса выполнено успешно.

   Если при развертывании инстанса сервиса не удалось создать ресурс, описанный в манифесте, система развертывания запустит процесс развертывания сервиса повторно. Повторные попытки могут занимать до 1,5 ч и могут быть отключены в [файле settings.yaml](../../../reference/ib-apps-reference/tfmanifest_settings).

   <warn>

   

   При каждой новой попытке развернуть сервис все существующие ресурсы удаляются и создаются заново.

   

   </warn>

1. Если при подключении сервиса возникла ошибка, посмотрите логи, воспользовавшись [инструкцией](../service-logs).
1. Обновите инстанс сервиса:

   1. Поменяйте значения тарифных опций текущего тарифного плана.
   1. Перейдите на новый тарифный план.

   Изменение параметров ресурсов, описанных в манифесте, запустит процесс переустановки инстанса сервиса.

   <warn>

   

   При обновлении конфигурации инстанса сервиса система развертывания обновляет только измененные ресурсы.

   

   </warn>

   Если система развертывания не сможет обновить ресурсы, она будет пробовать сделать это повторно. Процесс обновления конфигурации инстанса сервиса с учетом повторных попыток может занимать до 1,5 ч. Повторные попытки можно отключить в [файле settings.yaml](../../../reference/ib-apps-reference/tfmanifest_settings).

1. Проверьте основные пользовательские сценарии сервиса.
1. [Удалите](/ru/applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) инстанс сервиса.
1. (Опционально) [Обновите](/ru/tools-for-using-services/vendor-account/instructions/manage-ib-apps/update-ib-app) конфигурацию сервиса.

   1. Измените конфигурацию сервиса, если в результате тестирования возникла такая необходимость.
   1. Если в конфигурации сервиса на время тестирования и отладки были заданы тестовые значения для стоимости сервиса, отредактируйте их.

   <warn>

   

   Если вы обновили сервисный пакет, убедитесь, что ревизия сервиса ([параметр revision](../../../reference/ib-apps-reference/ib-apps-param)) также обновлена.

   

   </warn>

## 10. Опубликуйте образ сервиса {params[anchor=publish_service_image]}

1. Отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com).

   В письме укажите ID образа сервиса.

   Указанный образ будет опубликован и доступен всем пользователям облачной платформы. В ответном письме будет выслан ID публичного образа сервиса.

1. В [манифестах Terraform](../../../reference/ib-apps-reference/tf-manifest) `plans/<ИМЯ_ПЛАНА>/deployment/deploy.tf` поменяйте ID образа сервиса на ID публичного образа сервиса.
1. В [файле service.yaml](../../../reference/ib-apps-reference/ib-apps-param) укажите новую ревизию сервиса.
1. [Загрузите](#upload_package) сервисный пакет с ID публичного образа сервиса на Marketplace через кабинет поставщика или с помощью запроса к сервису Infra API.

## 11. Опубликуйте сервис в Marketplace {params[anchor=publish_service]}

Отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). В письме укажите ID сервиса и его ревизию.

Будет проведено модерирование сервисного пакета. После этого сервис будет опубликован на Marketplace.

Публикуемая ревизия сервиса будет перемещена из тестового пространства имен Marketplace в открытое, указанное в [сервисном ключе](#preparatory_steps). Сервис станет доступен всем пользователям, у которых есть доступ в это открытое пространство имен.

<warn>



В открытых пространствах имен доступна только последняя опубликованная ревизия сервиса.

</warn>
