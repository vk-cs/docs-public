# Тарификация {params[number=1;position=prefix;anchor=backup-backup-cost]}

## О тарификации {params[number=1.1;position=prefix;anchor=backup-tariffication]}

Стоимость [резервного копирования](/ru/storage/backups/concepts/about#backup-about) в Cloud Backup складывается из стоимости хранения временного снимка диска и последующего хранения резервной копии:

1. Для создания резервной копии система формирует временный снимок диска (snapshot), который хранится в [дисковом хранилище](/ru/computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) и тарифицируется поминутно (в среднем один час).

2. На основе снимка диска создается сжатая резервная копия, которая хранится в объектном хранилище [VK Object Storage](/ru/storage/s3/concepts/about#s3-concepts-about) в бакетах с [классом хранения](/ru/storage/s3/concepts/about#s3-concepts-about-storage-class) `BackupBucket`.

   <details>
   <summary>Как сжимаются данные в резервных копиях</summary>


   В зависимости от типа файлов на диске к ним применяется разная степень сжатия:

      - высокая: текстовые документы, базы данных;
      - низкая: уже сжатые форматы (изображения, видеозаписи, архивы).

   Точный коэффициент сжатия данных заранее неизвестен, поэтому их итоговый объем можно определить только после завершения создания резервной копии.
   
   </details>
  
Итоговая стоимость хранения резервной копии зависит от объема данных, частоты и выбранной стратегии резервного копирования. Чтобы снизить затраты на использование сервиса, воспользуйтесь [лучшими практиками по настройке резервного копирования](/ru/storage/backups/concepts/best-practices#backup-cost-manage).



Цены представлены в [настройках проекта](https://msk.cloud.vk.ru/app/project/prices) в соответствии с [прайс-листом](https://cloud.vk.ru/pricelist) или актуальными условиями договора. О том, как работают инструменты, связанные с оплатой сервисов VK Cloud, читайте в разделе [Биллинг](/ru/intro/billing#billing).





Для расчета стоимости выбранной конфигурации сервисов воспользуйтесь [калькулятором](https://cloud.vk.ru/pricing/).

## Тарифицируется {params[number=1.2;position=prefix;anchor=backup-tariffication-yes]}

- Снимки диска (snapshot) за каждый 1 ГБ дискового пространства. Цена одинакова для всех [типов диска](/ru/computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) и приведена в [прайс-листе](https://cloud.vk.ru/pricelist) в разделе **Виртуальные серверы**.
- Объем хранимых данных за каждый 1 ГБ по [тарифам](/ru/storage/s3/tariffication#s3-tariffication) VK Object Storage для класса хранения `BackupBucket`. 

## Не тарифицируется {params[number=1.3;position=prefix;anchor=backup-tariffication-no]}

- Запросы в VK Object Storage.
- Операции создания резервных копий.
- Входящий и исходящий трафик.
- Мониторинг.
