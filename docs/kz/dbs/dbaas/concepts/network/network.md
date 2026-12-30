# Желімен жұмыс {params[number=1;position=prefix;anchor=dbaas-network]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жүктеме теңгергішін пайдалану {params[number=1.1;position=prefix;anchor=dbaas-network-using]}

Әрбір PG/MySQL кластері үшін 3 порты бар TCP-теңгергіш жасалады. Олар келесілерге көрсетеді:

- мастерге;
- синхронды репликаға;
- асинхронды репликаға.

## Қауіпсіздік топтарын баптау {params[number=1.2;position=prefix;anchor=dbaas-network-sg-settings]}

Қауіпсіздік топтарын ДҚ инстансын [жасау](../../instructions/create#dbaas-create) кезінде де, оны өрістеткеннен кейін де [Виртуалды желілер](../../../../networks/vnet/instructions/secgroups#vnet-secgroups) → **Firewall баптаулары** бөлімі арқылы баптай аласыз.
