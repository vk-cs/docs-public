# PostgreSQL {params[number=1;position=prefix;anchor=dbaas-concepts-postgresql]}

PostgreSQL — это объектно-реляционная СУБД с открытым исходным кодом. Она может хранить большие объемы данных, поддерживает множество типов данных и предоставляет возможность создания собственных типов.

Основные преимущества PostgreSQL:

- сохранение целостности данных (близкое к стандарту ANSI-SQL:2008);
- возможность создания сложных выборок (представления, правила, подзапросы);
- управление параллельным доступом посредством многоверсионности (MVCC).

Подробнее в [официальной документации PostgreSQL](https://www.postgresql.org/docs/).

Список версий PostgreSQL, которые поддерживаются в VK Cloud, доступен при [создании](../../../instructions/create#dbaas-create) инстанса этой базы данных.

В [регионе](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва для PostgreSQL версий 16 и 18 вы можете создать геораспределенные конфигурации с хостами в разных [зонах доступности](../../../../../start/concepts/architecture#architecture-az), чтобы дополнительно повысить отказоустойчивость.

## Что дальше? {params[number=1.1;position=prefix;anchor=dbaas-concepts-postgresql-whats-next]}

- [Создайте](../../../instructions/create#dbaas-create) инстанс базы данных.
- [Подключитесь](../../../connect#dbaas-connect) к базе данных.
- [Ознакомьтесь](../../extensions#dbaas-concepts-extensions) с доступными расширениями баз данных.