# Tarantool {params[number=1;position=prefix;anchor=dbaas-concepts-tarantool]}

[Tarantool](https://www.tarantool.io/ru/) — это платформа in-memory вычислений, включающая в себя СУБД NoSQL-типа и встроенный Lua-сервер приложений.

Основные преимущества Tarantool:

- толерантность к нагрузке на запись;
- предсказуемая задержка запроса;
- кеширование с отложенной записью.

Tarantool хорошо подходит для задач создания:

- высоконагруженных систем и OLTP-систем;
- кеширующего прокси для данных;
- быстрого брокера очередей.

Доступны следующие конфигурации:

- Single.
- Кластер.
- Enterprise (по запросу): кластер с дополнительными проприетарными модулями и официальной поддержкой.
- Data Grid (по запросу): кластер, предназначенный для построения систем хранения и аналитики сложных бизнес-объектов.

Для конфигураций Single и Кластер используется редакция Tarantool с открытым исходным кодом — [Community Edition](https://www.tarantool.io/ru/doc/latest/).

Для конфигурации Enterprise используется [Tarantool Enterprise Edition](https://www.tarantool.io/ru/enterprise_doc/), для конфигурации Data Grid — система интеграции данных [Tarantool Data Grid](https://www.tarantool.io/ru/datagrid/).

## Что дальше {params[number=1.1;position=prefix;anchor=dbaas-concepts-tarantool-whats-next]}

- [Создайте](../../../instructions/create#dbaas-create) инстанс СУБД.
- [Подключитесь](../../../connect#dbaas-connect) к СУБД.