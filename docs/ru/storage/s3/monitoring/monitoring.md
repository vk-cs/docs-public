# Мониторинг {params[number=1;position=prefix;anchor=s3-monitoring]}

VK Object Storage поддерживает сервис мониторинга [Cloud Audit](../../../monitoring-services/event-log/concepts/about#event-log-about), предназначенный для аудита событий безопасности. С помощью сервиса можно отслеживать, кто и когда обращался к бакетам, объектам и их настройкам.

Типичные сценарии использования аудита для VK Object Storage:

- расследование инцидентов — определить, кто и когда удалил бакет или объект, изменил политику доступа или список доступа (ACL);
- анализ обращений к данным — отследить, кто читал и загружал объекты, создавал и удалял ключи доступа;
- отслеживание изменений конфигурации бакетов — правил жизненного цикла, CORS, уведомлений, публикации статического сайта.

Полный список событий VK Object Storage и методов, которыми они регистрируются, приведен на странице [События VK Object Storage](../../../monitoring-services/event-log/concepts/logged-events/s3-events#event-log-s3).

[Просматривать и искать](../../../monitoring-services/event-log/instructions/view-event-log#event-log-manage) события VK Object Storage можно через API Cloud Audit. Чтобы отобразить в журнале только события VK Object Storage, используйте `source_id=s3`. Хранятся записи событий за последние 7 дней.

Полный список параметров API приведен в [спецификации API](../../../tools-for-using-services/api/api-spec/audit-api#api-spec-audit) Cloud Audit.
