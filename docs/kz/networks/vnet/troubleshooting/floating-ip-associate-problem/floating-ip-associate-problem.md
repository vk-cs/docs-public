# Floating IP-мекенжайын портқа байланыстыру мүмкін емес {params[number=1;position=prefix;anchor=vnet-floating-ip-associate-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Floating IP-мекенжайы жобаға қосылған, бірақ оны инстанс портына байланыстыру мүмкін емес.

Floating IP-мекенжайлары, мысалы, `ext-net` немесе `internet` сияқты [сыртқы желілерге](../../concepts/net-types#vnet-net-types-external-net) тиесілі. Floating IP-мекенжайын портқа байланыстыру үшін порт [маршрутизаторға](../../concepts/router#vnet-router) қосылған ішкі желіде болуы керек, ал маршрутизатор Floating IP-мекенжайы тиесілі сол сыртқы желіге қосылған болуы керек.

Егер ішкі желілер қосылған маршрутизатордың сыртқы желіге қолжетімділігі болмаса, оның ішкі желілеріндегі объектілерге Floating IP-мекенжайын байланыстыру мүмкін болмайды.

## Шешім {params[number=1.1;position=prefix;anchor=vnet-floating-ip-associate-problem-resolve]}

1. Порттың маршрутизаторға қосылған ішкі желіде екенін [тексеріңіз](../../instructions/ports#vnet-ports-view).
1. Осы маршрутизатордың қажетті Floating IP-мекенжайы тиесілі сыртқы желіге қосылғанын [тексеріңіз](../../instructions/router#vnet-router-view). Егер маршрутизатордың сыртқы желіге қолжетімділігі болмаса, маршрутизаторды [өңдеңіз](../../instructions/router#vnet-router-edit).
