# О сервисе {params[number=1;position=prefix;anchor=ai-space-concepts-about]}

VK AI Space — сервис доступа к генеративным [моделям](../models#ai-space-concepts-models) через API без необходимости покупать GPU и обслуживать модели самостоятельно.

## Для каких задач подходит сервис {params[number=1.1;position=prefix;anchor=ai-space-about-tasks]}

VK AI Space помогает встроить генеративные модели в продукты и рабочие процессы компании. С помощью сервиса можно:

- Создавать чат-ботов и ассистентов технической поддержки.
- Автоматизировать обработку документов: извлекать данные, пересказывать и классифицировать тексты.
- Распознавать и анализировать изображения: сканы, скриншоты и фотографии.
- Подключать модели к средам разработки (IDE), чтобы писать и проверять код.
- Решать задачи, которые требуют расчетов и рассуждений.
- Встраивать модели в интеграции и автоматические процессы: модели могут возвращать ответы в строгом формате JSON.

## Возможности сервиса {params[number=1.2;position=prefix;anchor=ai-space-about-features]}

- Единый [каталог моделей](../../instructions/models/search-and-view#ai-space-instructions-models-view) разных провайдеров. В каталоге показаны цены за 1 млн токенов, размер контекста, форматы входных и выходных данных, а также результаты бенчмарков.

- [Тестирование моделей](../../instructions/models/test#ai-space-instructions-models-test) в интерфейсе, без подключения к приложению. Один и тот же запрос можно отправить нескольким моделям и [сравнить](../../instructions/models/comparison#ai-space-instructions-models-comparison) их ответы, скорость и стоимость, чтобы выбрать модель для своей задачи.

- [Подключение моделей через API](../../instructions/models/api#ai-space-instructions-api), совместимый с API OpenAI, с готовыми примерами кода для каждой модели. Приложения, которые уже работают с API OpenAI, можно перевести в VK AI Space без переписывания кода: достаточно заменить базовый URL, API-ключ и идентификатор модели.

- Раздельный [доступ к API](../api-keys#ai-space-concepts-api-keys) для сотрудников и внешних систем. Сотрудники отправляют запросы по личным ключам, а приложения и интеграции — по ключам [виртуальных пользователей](../organization#ai-space-concepts-organization-users).

- Управление проектами и пользователями. Проекты используются для разделения работы команд, а [роли](../roles#ai-space-concepts-roles) определяют, что каждый пользователь может делать в [организации](../organization#ai-space-concepts-organization-org) и в [проекте](../organization#ai-space-concepts-organization-project).

- Контроль расходов. [Лимиты расходов](../billing#ai-space-concepts-balance-control) ограничивают сумму, которую могут потратить организация, проект, пользователь или внешняя система.

- Оплата по факту потребления токенов с [лицевого счета организации](../billing#ai-space-concepts-billing), без подписок и фиксированных пакетов.

- [Статистика потребления](../../instructions/billing/statistics#ai-space-instructions-billing-statistics) по проектам, пользователям и моделям с выгрузкой в XLSX.

## Что дальше {params[number=1.3;position=prefix;anchor=ai-space-about-next]}

- [Пройдите быстрый старт](../../quick-start#ai-space-quick-start).
- [Познакомьтесь с типами моделей](../models#ai-space-concepts-models).
- [Познакомьтесь с ролевой моделью доступа](../roles#ai-space-concepts-roles).
- [Познакомьтесь с лимитами расходов](../billing#ai-space-concepts-balance-control).
