# Тарификация {params[number=1;position=prefix;anchor=mk8s-tariffication]}


Тарификация производится по принципу «pay as you go»: плата взимается только за потребляемые ресурсы с точностью до минуты.





Цены представлены в [настройках проекта](https://msk.cloud.vk.ru/app/project/prices) в соответствии с [прайс-листом](https://cloud.vk.ru/pricelist) или актуальными условиями договора. О том, как работают инструменты, связанные с оплатой сервисов VK Cloud, читайте в разделе [Биллинг](/ru/intro/billing#billing).





Для расчета стоимости выбранной конфигурации сервисов воспользуйтесь [калькулятором](https://cloud.vk.ru/pricing/).

Детализация расходов отображается отдельно для master-узлов и worker-узлов. 

Особенности тарификации:

- Тарификация нового кластера начинается, когда он переходит в статус `ready`.
- При запуске кластера тарификация каждого узла начинается, когда узел переходит в статус `ready`.
- При остановке кластера тарификация каждого узла прекращается, когда узел останавливается.
- Тарификация кластера прекращается, когда начинается его удаление.

## Тарифицируется {params[number=1.1;position=prefix;anchor=mk8s-tariffication-yes]}

- CPU (vCPU) — за каждое ядро. 1 vCPU соответствует 1 физическому ядру сервера виртуализации.
- Оперативная память (RAM) — за каждый 1 ГБ оперативной памяти.
- Диски — за каждый 1 ГБ дискового пространства, цена зависит от [типа диска](../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types) (SSD, HDD, High-IOPS, Low Latency NVMe).
- [Постоянные тома (PV)](../concepts/storage#mk8s-storage-pv-disks).
- [Сервисные балансировщики нагрузки](../../../networks/balancing/concepts/about#balancing-load-balancer-types).
- [Floating IP-адреса](../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).

## Не тарифицируется {params[number=1.2;position=prefix;anchor=mk8s-tariffication-no]}

- Входящий и исходящий трафик.
- Мониторинг.