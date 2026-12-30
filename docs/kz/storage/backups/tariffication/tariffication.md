# Тарификация {params[number=1;position=prefix;anchor=backup-backup-cost]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Тарификация туралы {params[number=1.1;position=prefix;anchor=backup-tariffication]}

Cloud Backup-тағы [резервтік көшірмелеу](/kz/storage/backups/concepts/about#backup-about) құны дискінің уақытша суретін (snapshot) сақтау және одан кейінгі резервтік көшірмені сақтау құнынан құралады:

1. Резервтік көшірме жасау үшін жүйе дискінің уақытша суретін (snapshot) құрады, ол [дискілік жадта](/kz/computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) сақталады және минут сайын тарифицирленеді (орташа есеппен бір сағат).

2. Диск суреті негізінде сығылған резервтік көшірме жасалады, ол [VK Object Storage](/kz/storage/s3/concepts/about#s3-concepts-about) объектілік жадында `BackupBucket` [сақтау класы](/kz/storage/s3/concepts/about#s3-concepts-about-storage-class) бар бакеттерде сақталады.

   <details>
   <summary>Резервтік көшірмелердегі деректер қалай сығылады</summary>


   Дискідегі файлдардың түріне байланысты оларға әртүрлі сығу дәрежесі қолданылады:

      - жоғары: мәтіндік құжаттар, дерекқорлар;
      - төмен: бұрыннан сығылған форматтар (суреттер, бейне жазбалар, архивтер).

   Деректерді сығудың нақты коэффициенті алдын ала белгісіз, сондықтан олардың қорытынды көлемін резервтік көшірмені жасау аяқталғаннан кейін ғана анықтауға болады.
   
   </details>

Резервтік көшірмені сақтаудың қорытынды құны деректер көлеміне, жиілікке және таңдалған резервтік көшірмелеу стратегиясына байланысты. Сервисді пайдалану шығындарын азайту үшін [резервтік көшірмелеуді баптаудың үздік тәжірибелерін](/kz/storage/backups/concepts/best-practices#backup-cost-manage) пайдаланыңыз.



Бағалар [жобаның баптауларында](https://kz.cloud.vk.kz/app/project/prices) [бағалар тізіміне](https://cloud.vk.ru/pricelist) немесе шарттың өзекті шарттарына сәйкес ұсынылған. VK Cloud сервистерін төлеумен байланысты құралдардың қалай жұмыс істейтіні туралы [Биллинг](/kz/intro/billing#billing) бөлімінен оқыңыз.





Таңдалған сервистер конфигурациясының құнын есептеу үшін [калькуляторды](https://cloud.vk.ru/pricing/) пайдаланыңыз.

## Тарифицирленеді {params[number=1.2;position=prefix;anchor=backup-tariffication-yes]}

- Диск суреттері (snapshot) дискілік кеңістіктің әрбір 1 ГБ үшін. Баға барлық [диск түрі](/kz/computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) үшін бірдей және **Виртуалды серверлер** бөліміндегі [бағалық тізімде](https://cloud.vk.ru/pricelist) көрсетілген.
- Сақталатын деректер көлемі әрбір 1 ГБ үшін `BackupBucket` сақтау класы бойынша VK Object Storage [тарифтері](/kz/storage/s3/tariffication#s3-tariffication) бойынша.

## Тарифицирленбейді {params[number=1.3;position=prefix;anchor=backup-tariffication-no]}

- VK Object Storage сұраулары.
- Резервтік көшірмелер жасау операциялары.
- Кіріс және шығыс трафик.
- Мониторинг.