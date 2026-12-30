# Қызмет архитектурасы {params[number=1;position=prefix;anchor=dbaas-architecture]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Қызмет архитектурасы {params[number=1.1;position=prefix;anchor=dbaas-architecture-service]}

Cloud Databases қызметінің (қызмет ретінде дерекқор) ықшамдалған түрдегі архитектурасы:

<img src="./assets/dbaas_architecture.png" alt="Cloud Databases қызметінің архитектурасы" class="pp-img--align-left pp-img-noBorder" width="30%" />

VK Cloud басқару панелінде дерекқорды басқарудың алдын ала орнатылған құралдары бар виртуалды машина немесе кластер өрістетіледі. Виртуалды машина немесе кластер жасаған кезде реплика жасау керек пе ( **Master-Replica** конфигурациясы үшін) немесе түйіндер саны ( **Кластер** конфигурациясы үшін) таңдалады.

Одан кейін клиенттік қолданбалар желілік интерфейс арқылы (IP-мекенжай, коннектор, API) дерекқормен кәдімгі жергілікті дерекқор сияқты әрекеттеседі — желілік қосылу жылдамдығына байланысты түзетулермен.

## OpenSearch кластерінің архитектурасы {params[number=1.2;position=prefix;anchor=dbaas-architecture-opensearch]}

OpenSearch кластерінде деректер `data` рөлі бар түйіндерде сақталады және өңделеді. `master` рөлі бар кластер түйіндері кластерді басқаруға және оның күйін бақылауға жауап береді.

`master` және `data` рөлдері бір түйін аясында біріктірілуі мүмкін. Осылайша, VK Cloud-та келесілерден тұратын кластер жасауға болады:

- `master` рөлін қатар атқаратын тек `data` рөлі бар түйіндерден;
- `data` рөлі бар түйіндерден және жеке бөлінген `master` рөлі бар түйіндерден.

Түйін рөлдері туралы толығырақ [OpenSearch құжаттамасында](https://opensearch.org/docs/latest/tuning-your-cluster/cluster/).

VK Cloud платформасында OpenSearch кластері үшін [OpenSearch Dashboards](https://opensearch.org/docs/latest/dashboards/quickstart-dashboards/) сервисі орналастырылатын жеке түйін жасауға болады.
