Вы можете протестировать производительность дисковой подсистемы с помощью готового скрипта от VK Cloud. Этот скрипт выполняет несколько тестов с помощью инструмента [fio](https://fio.readthedocs.io/en/latest/fio_doc.html), оперируя пакетами по 10 ГБ и сохраняет результат в выходном файле.

Полученные в результате сведенья показывают характеристики производительности устройства хранения данных в различных конфигурациях.

## Подготовительные шаги


1. Обратитесь c запросом о выделении нужных [ресурсов](/ru/cases/performance-testing/concepts#test_item_selection) для проведения тестирования в [техническую поддержку](/ru/contacts) или к вашему менеджеру по работе с клиентами от VK Cloud, если не сделали этого ранее.

    Дождитесь подтверждения того, что нужные вам ресурсы выделены.

1. [Убедитесь](/ru/tools-for-using-services/account/instructions/project-settings/manage#project-sdn-view), что для вашего проекта подключена SDN Sprut. В противном случае обратитесь в [техническую поддержку](/ru/contacts) c запросом на подключение.
1. [Создайте](/ru/computing/iaas/instructions/vm/vm-create) тестовую виртуальную машину со следующими параметрами:

    * **Категория виртуальной машины**: выберите категорию в зависимости от типа запрошенного ресурса, либо `Все актуальные типы виртуальных машин`.
    * **Тип виртуальной машины**: выберите в списке `STD-3 (Ice Lake) 4 vcpu, 16 Gb RAM`, либо тип, указанный при запросе ресурса.
    * **Тип диска**: по умолчанию выбрано значение `SSD`. Для получения максимальных значений производительности выберите тип [High-IOPS](/ru/computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla-high-iops-ssd) или [Low Latency NVMe](/ru/computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla-llnvme).

       <info>

       

       Чтобы создать ВМ с типом диска Low Latency NVMe, обратитесь в [техническую поддержку](/ru/contacts) или к вашему менеджеру по работе с клиентами от VK CLoud.

       

       </info>

    * **Размер диска**: по умолчанию выбрано значение `256 ГБ`. Для получения максимальных значений производительности рекомендуется выбрать `1500 ГБ` при условии выбора в поле **Тип диска** значений `High-IOPS` или `Low Latency NVME`. Подробнее - в разделе о [производительности дисков](/ru/computing/iaas/concepts/data-storage/volume-sla).
    * **Операционная система**: выберите `Ubuntu 22.04 LTS`.
    * На шаге **Конфигурация** в поле **Сеть** выберите существующую SDN [Sprut](/ru/networks/vnet/concepts/sdn#vnet-sdn-sprut) или создайте новую сеть с типом Sprut.

    Остальные параметры оставьте на ваше усмотрение.

1. [Подключитесь](/ru/computing/iaas/instructions/vm/vm-connect) к созданной ВМ и установите все доступные обновления. Способы установки зависят от выбранной ОС.


## 1. Выполните тестирование дисковой подсистемы:

1. Установите на ВМ утилиту fio:

    ```console
    sudo apt install fio
    ```

1. Запустите скрипт `fio.sh` от VK Cloud для тестирования производительности, указав в параметре `<ИМЯ_ФАЙЛА>` файл, в котором вы хотите сохранить результат тестирования.

    <details>
    <summary>fio.sh</summary>


    ```console
    #!/bin/bash

    # List of values for bs
    bs_values=("4k" "8k" "16k" "32k" "64k" "128k" "256k")

    # List of values for iodepth
    io_values=("1" "4" "8" "16" "32" "64")

    # Output file
    output_file="<ИМЯ_ФАЙЛА>"

    # Loop through each bs value for BW tests
    for io_value in "${io_values[@]}"
    do
        for bs_value in "${bs_values[@]}"
        do
            # BW Sequental Read
            echo "BW Sequental Read (BS = $bs_value, Queue Depth = $io_value, Thread = 1)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=read --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"

            # Sequental Write
            echo "BW Sequental Write (BS = $bs_value, Queue Depth = $io_value, Thread = 1)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=write --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"
        done
    done

    # Loop through each io value for IOPS tests
    for io_value in "${io_values[@]}"
    do
        for bs_value in "${bs_values[@]}"
        do
            # IOPS Random Read
            echo "IOPS Random Read (BS = $bs_value, Thread = 1, Queue size is $io_value)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=randread --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"

            # IOPS Random Write
            echo "IOPS Random Write (BS = $bs_value, Thread = 1, Queue size is $io_value)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=randwrite --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"

            # IOPS Mixed 70% read
            echo "IOPS Mixed 70% read (BS = $bs_value, Thread = 1, Queue size is $io_value)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=randrw --rwmixread=70 --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"

            # IOPS Mixed 30% read
            echo "IOPS Mixed 30% read (BS = $bs_value, Thread = 1, Queue size is $io_value)" >> "$output_file"
            fio --bs="$bs_value" --direct=1 --buffered=0 --rw=randrw --rwmixread=30 --ioengine=libaio --iodepth="$io_value" --numjobs=1 --runtime=30 --group_reporting --name=fio --size=10g >> "$output_file"
            echo "#" >> "$output_file"
            echo "#" >> "$output_file"
        done
    done
    ```

    
    </details>

## 2. Зафиксируйте результаты тестирования

Внесите результаты тестирования из файла в [таблицу](../assets/disk_testing.xlsx "download"). Теперь вы можете сравнить эти данные с производительностью других облачных платформ.

<warn>



Чтобы сравнение производительности было объективным, используйте одинаковые методики тестирования на всех интересующих платформах.

</warn>

## Удалите неиспользуемые ресурсы

Созданные ресурсы тарифицируются. Если они вам больше не нужны, удалите их:

1. [Удалите](/ru/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) тестовую ВМ.
1. Удалите [подсеть](/ru/networks/vnet/instructions/net#vnet-net-subnet-delete) и [сеть](/ru/networks/vnet/instructions/net#vnet-net-delete), в которой была размещена ВМ.
