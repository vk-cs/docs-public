# Тарификация {params[number=1;position=prefix;anchor=s3-tariffication]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Тарификация туралы {params[number=1.1;position=prefix;anchor=s3-tariffication-about]}


Тарифтеу «pay as you go» қағидаты бойынша жүзеге асырылады: төлем тек тұтынылған ресурстар үшін минутына дейінгі дәлдікпен алынады.





Бағалар [жобаның баптауларында](https://kz.cloud.vk.kz/app/project/prices) [бағалар тізіміне](https://cloud.vk.ru/pricelist) немесе шарттың өзекті шарттарына сәйкес ұсынылған. VK Cloud сервистерін төлеумен байланысты құралдардың қалай жұмыс істейтіні туралы [Биллинг](/kz/intro/billing#billing) бөлімінен оқыңыз.





Таңдалған сервистер конфигурациясының құнын есептеу үшін [калькуляторды](https://cloud.vk.ru/pricing/) пайдаланыңыз.

## Тарификацияланады {params[number=1.2;position=prefix;anchor=s3-tariffication-list]}

VK Object Storage қызметтерінің тарификациясы деректердің [сақтау класына](../concepts/about#s3-concepts-about-storage-class) байланысты.

Hotbox және Icebox ішінде тарификацияланады:

- Сақталатын деректердің көлемі (ГБ).
- Шығатын трафик (ГБ).

  Шығатын трафикке бакеттен ақпаратты жүктеп алудың кез келген түрі жатады: VK Cloud ішінен жасалған сұраулар да (мысалы, ВМ-ден), сонымен қатар VK Cloud сыртынан да (мысалы, пайдаланушының ПК-ден). Екі жағдайда да бакетке өту сыртқы IP-мекенжайы арқылы жүзеге асады.

Backup ішінде тек сақталатын деректердің көлемі (ГБ) ғана тарификацияланады.

## Тарификацияланбайды {params[number=1.3;position=prefix;anchor=s3-tariffication-not-list]}

- Кіретін трафик.
- [API](../concepts/features#s3-concepts-features-s3-api). пайдалану