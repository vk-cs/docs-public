# Тарификация {params[number=1;position=prefix;anchor=s3-tariffication]}

## О тарификации {params[number=1.1;position=prefix;anchor=s3-tariffication-about]}


Тарификация производится по принципу «pay as you go»: плата взимается только за потребляемые ресурсы с точностью до минуты.





Цены представлены в [настройках проекта](https://msk.cloud.vk.ru/app/project/prices) в соответствии с [прайс-листом](https://cloud.vk.ru/pricelist) или актуальными условиями договора. О том, как работают инструменты, связанные с оплатой сервисов VK Cloud, читайте в разделе [Биллинг](/ru/intro/billing#billing).





Для расчета стоимости выбранной конфигурации сервисов воспользуйтесь [калькулятором](https://cloud.vk.ru/pricing/).

## Тарифицируется {params[number=1.2;position=prefix;anchor=s3-tariffication-list]}

Тарификация услуг в VK Object Storage зависит от [класса хранения](../concepts/about#s3-concepts-about-storage-class) данных.

В Hotbox и Icebox тарифицируется:

- Объем хранимых данных (в ГБ).
- Исходящий трафик (в ГБ).

  Исходящим трафиком считается любое скачивание информации из бакета: как по запросу из VK Cloud, например от ВМ, так и извне VK Cloud, например от ПК пользователя. В обоих случаях обращение к бакету происходит по внешнему IP-адресу.

В Backup тарифицируется только объем хранимых данных (в ГБ).

## Не тарифицируется {params[number=1.3;position=prefix;anchor=s3-tariffication-not-list]}

- Входящий трафик.
- Использование [API](../concepts/features#s3-concepts-features-s3-api).
