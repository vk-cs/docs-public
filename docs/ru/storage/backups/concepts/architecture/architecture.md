# Архитектура сервиса {params[number=1;position=prefix;anchor=backup-architecture]}

Cloud Backup состоит из двух частей: *оркестратора* и *хранилища резервных копий*. Оркестратор запускает задания, следит за расписанием и применяет правила хранения. Хранилище сохраняет резервные копии отдельно от исходных ресурсов.

## Оркестратор {params[number=1.1;position=prefix;anchor=backup-architecture-orchestrator]}

Оркестратор — набор компонентов VK Cloud, который:

- принимает команды пользователя из личного кабинета и через API;
- хранит настройки планов резервного копирования и контролирует выполнение расписаний;
- запускает задания на создание копий и отслеживает их статусы;
- применяет стратегии хранения и автоматически удаляет устаревшие копии.

Если при создании копии произошла ошибка, статус задания и сведения об ошибке доступны в личном кабинете. Рекомендации по устранению проблем приведены в разделе [Устранение неполадок](../../troubleshooting#backup-troubleshooting).

## Хранилище резервных копий {params[number=1.2;position=prefix;anchor=backup-architecture-storage]}

Все резервные копии помещаются в объектное хранилище VK Object Storage в автоматически создаваемые бакеты с [классом хранения](../../../s3/concepts/about#s3-concepts-about) `BackupBucket`. Этот класс предназначен для хранения резервных копий.

План резервного копирования задает расписание и правила хранения автоматических копий. Ручные копии хранятся до удаления пользователем. Перед выгрузкой в хранилище данные сжимаются, что уменьшает объем хранения.

Стоимость хранения зависит от объема копий, на который влияют тип копий и правила хранения. Подробнее в разделе [Тарификация](../../tariffication#backup-backup-cost).

## Ручные и автоматические копии {params[number=1.3;position=prefix;anchor=backup-architecture-manual-auto]}

Резервные копии создаются вручную или автоматически в рамках плана резервного копирования. План задает расписание и правила хранения автоматических копий.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Характеристика</th>
<th class="tableblock halign-left valign-top">Ручные копии</th>
<th class="tableblock halign-left valign-top">Автоматические копии</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Как создаются</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По запросу на странице сервиса или инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По расписанию плана резервного копирования</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип копий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Всегда полные</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Полные и инкрементальные, в зависимости от настроек плана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Блокировка копий ВМ от удаления</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устанавливается при создании копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Наследуется от плана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок хранения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До удаления пользователем</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Определяется стратегией хранения плана</p></td>
</tr>
</tbody>
</table>

## Типы резервных копий {params[number=1.4;position=prefix;anchor=backup-architecture-types]}

Резервные копии бывают полными и инкрементальными. Полная копия содержит все данные, инкрементальная — только изменения, внесенные после предыдущей копии, и такая копия занимает меньше места. Срок хранения копий определяет стратегия хранения:

- [Ограничение числа копий](../forward-incremental#backup-forward-incremental). Если число полных копий превышает лимит, сервис удаляет самые старые с учетом правил хранения и защиты от удаления.
- [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son, «дед-отец-сын»). Определяет разные сроки хранения для недельных, месячных и годовых копий.

### Сравнение стратегий хранения {params[number=1.4.1;position=prefix;anchor=backup-architecture-strategies-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Характеристика</th>
<th class="tableblock halign-left valign-top">Ограничение числа копий</th>
<th class="tableblock halign-left valign-top">GFS</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Что удаляется</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Самые старые полные копии и их инкрементальные копии, когда полных копий становится больше лимита</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Копии, у которых истек срок хранения своего уровня</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инкрементальные копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хранятся вместе со своей полной копией и удаляются вместе с ней</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Есть только среди недельных копий и хранятся вместе со своей полной копией. Месячные и годовые копии всегда полные</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Долгосрочное хранение</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Да. Месячные и годовые полные копии</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Блокировка от удаления</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Можно включить</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Нельзя включить вместе с GFS</p></td>
</tr>
</tbody>
</table>

## Создание резервной копии {params[number=1.5;position=prefix;anchor=backup-architecture-creation]}

Порядок создания копии зависит от типа ресурса:

- [Виртуальная машина (ВМ)](#backup-architecture-creation-vm) — копия создается из снимка дисков с участием гостевого агента QEMU.
- [Инстанс базы данных](#backup-architecture-creation-db) или аналитической базы данных — копия создается штатными средствами СУБД, без снимка диска.

### Виртуальная машина {params[number=1.5.1;position=prefix;anchor=backup-architecture-creation-vm]}

Сервис создает снимки выбранных дисков ВМ и затем на их основе формирует резервную копию. Обработка и загрузка данных в хранилище выполняются в фоновом режиме.

В зависимости от настроек плана создается полная или инкрементальная резервная копия. Из снимка считываются данные дисков и метаданные ВМ, данные сжимаются и загружаются в хранилище. После этого применяются настроенные для копии правила хранения.

Набор подключенных дисков, которые сохраняются в резервной копии, определяется при настройке резервного копирования. Если исключить часть дисков, например большие data-диски, сократятся время резервного копирования и размер копии. Выбор дисков доступен и в ручном, и в автоматическом режиме.

### Инстанс базы данных {params[number=1.5.2;position=prefix;anchor=backup-architecture-creation-db]}

Для инстансов БД и аналитических БД резервное копирование также запускает оркестратор, но копия создается штатными средствами СУБД через сервис управляемых баз данных — без снимка диска и без участия гостевого агента QEMU. Согласованность данных обеспечивается на уровне СУБД. Готовая копия загружается в хранилище так же, как и копия ВМ.

## Метрики RPO и RTO {params[number=1.6;position=prefix;anchor=backup-architecture-rpo-rto]}

При планировании резервного копирования используются две метрики:

- *RPO* (Recovery Point Objective, целевая точка восстановления) — допустимый период потери данных при сбое. Например, RPO 15 минут означает, что допустимо потерять изменения за последние 15 минут.
- *RTO* (Recovery Time Objective, целевое время восстановления) — допустимое время восстановления работы сервиса после сбоя.

Выбор значений RPO и RTO для разных категорий данных приведен в разделе [Лучшие практики по настройке резервного копирования](../best-practices#backup-categorization).

### Факторы, влияющие на RPO {params[number=1.6.1;position=prefix;anchor=backup-architecture-rpo]}

На глубину возможной потери данных влияют частота резервного копирования, время создания копий и неуспешные запуски.

Интервал между запусками резервного копирования задается настройками плана:

- Если полная копия создается раз в сутки, интервал между запусками составляет 24 часа.
- Для инстанса БД при выборе расписания **Каждые 3 часа** или **Каждые 12 часов** интервал между запусками составляет 3 или 12 часов соответственно.
  
- Для СУБД PostgreSQL при использовании [PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr) глубина потери данных определяется интервалом резервного копирования журналов СУБД.
  

При одинаковой частоте создания доступных точек восстановления тип копии сам по себе не меняет глубину возможной потери данных.

### Факторы, влияющие на RTO {params[number=1.6.2;position=prefix;anchor=backup-architecture-rto]}

Время восстановления зависит от следующих факторов:

- Тип резервной копии — восстановление из инкрементальной копии занимает больше времени, так как при этом сначала восстанавливаются данные из полной копии, а затем последовательно добавляются изменения из более поздних инкрементальных копий.
- Объем данных — чем больше суммарный размер дисков, тем дольше идет восстановление.
- [Производительность диска](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla) целевой ВМ — чем она выше, тем быстрее идет восстановление.
- Тип восстановления — восстановление в исходную ВМ занимает меньше времени, чем создание новой.

Точное время восстановления заранее не фиксировано: оно зависит от сочетания этих факторов. Оценить длительность поможет статистика предыдущих восстановлений в проекте. Подробнее в разделе [Восстановление из резервной копии](../../instructions/restore-from-backup#backup-restore).

## Безопасность {params[number=1.7;position=prefix;anchor=backup-architecture-security]}

Целостность и безопасность резервных копий обеспечивают следующие механизмы:

- Защита от удаления — настраиваемая [блокировка](../blocked-backup#backup-blocked) резервных копий ВМ, которая запрещает удалять и перезаписывать копии. Срок защиты и возможность ее снятия зависят от выбранного типа и режима.
- Изоляция данных — резервные копии каждого проекта хранятся в отдельных бакетах и недоступны из других проектов.
- Управление доступом — операции резервного копирования доступны владельцу и суперадминистратору проекта.

## Доступность и надежность {params[number=1.8;position=prefix;anchor=backup-architecture-availability]}

Оркестратор Cloud Backup работает в составе VK Cloud и не требует от вас дополнительных действий для обеспечения доступности.

Копии в хранилище VK Object Storage хранятся в двух разных центрах обработки данных (ЦОД) с двойной репликацией, что повышает устойчивость хранения.