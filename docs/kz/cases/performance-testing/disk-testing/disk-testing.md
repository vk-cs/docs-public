

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сіз дискілік ішкі жүйенің өнімділігін VK Cloud дайын скриптінің көмегімен тестілей аласыз. Бұл скрипт [fio](https://fio.readthedocs.io/en/latest/fio_doc.html) құралының көмегімен бірнеше тестті орындайды, 10 ГБ пакеттермен жұмыс істейді және нәтижені шығыс файлында сақтайды.

Нәтижесінде алынған мәліметтер әртүрлі конфигурациялардағы деректерді сақтау құрылғысының өнімділік сипаттамаларын көрсетеді.

## Дайындық қадамдары


1. Егер мұны бұрын жасамаған болсаңыз, тестілеуді жүргізу үшін қажетті [ресурстарды](/kz/cases/performance-testing/concepts#test_item_selection) бөлу туралы сұрау салумен [техникалық қолдауға](/kz/contacts) немесе VK Cloud тарапынан клиенттермен жұмыс жөніндегі менеджеріңізге хабарласыңыз.

    Қажетті ресурстардың бөлінгені туралы растауды күтіңіз.

1. Жобаңыз үшін SDN Sprut қосылғанына [көз жеткізіңіз](/kz/tools-for-using-services/account/instructions/project-settings/manage#sdn_view). Әйтпесе, қосу туралы сұрау салумен [техникалық қолдауға](/kz/contacts) хабарласыңыз.
1. Келесі параметрлері бар тестілік виртуалды машинаны [жасаңыз](/kz/computing/iaas/instructions/vm/vm-create):

    * **Виртуалды машина санаты**: сұралған ресурс түріне байланысты санатты немесе `Все актуальные типы виртуальных машин` таңдаңыз.
    * **Виртуалды машина түрі**: тізімнен `STD-3 (Ice Lake) 4 vcpu, 16 Gb RAM` немесе ресурсқа сұрау салу кезінде көрсетілген түрді таңдаңыз.
    * **Диск түрі**: әдепкі бойынша `SSD` мәні таңдалған. Өнімділіктің ең жоғары мәндерін алу үшін [High-IOPS](/kz/computing/iaas/concepts/data-storage/volume-sla#high_iops_ssd) немесе [Low Latency NVMe](/kz/computing/iaas/concepts/data-storage/volume-sla#low_latency_nvme) түрін таңдаңыз.

       <info>

       

       Low Latency NVMe диск түрі бар ВМ жасау үшін [техникалық қолдауға](/kz/contacts) немесе VK CLoud тарапынан клиенттермен жұмыс жөніндегі менеджеріңізге хабарласыңыз.

       

       </info>

    * **Диск өлшемі**: әдепкі бойынша `256 ГБ` мәні таңдалған. Өнімділіктің ең жоғары мәндерін алу үшін **Диск түрі** өрісінде `High-IOPS` немесе `Low Latency NVME` мәндері таңдалған жағдайда `1500 ГБ` таңдау ұсынылады. Толығырақ [дискілердің өнімділігі](/kz/computing/iaas/concepts/data-storage/volume-sla) бөлімінде қараңыз.
    * **Операциялық жүйе**: `Ubuntu 22.04 LTS` таңдаңыз.
    * **Конфигурация** қадамындағы **Желі** өрісінде бар SDN [Sprut](/kz/networks/vnet/concepts/sdn#sprut) желісін таңдаңыз немесе Sprut түріндегі жаңа желі жасаңыз.

    Қалған параметрлерді өз қалауыңыз бойынша қалдырыңыз.

1. Жасалған ВМ-ге [қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) және барлық қолжетімді жаңартуларды орнатыңыз. Орнату тәсілдері таңдалған ОС-ке байланысты.


## 1. Дискілік ішкі жүйені тестілеуді орындаңыз:

1. ВМ-ге fio утилитасын орнатыңыз:

    ```console
    sudo apt install fio
    ```

1. VK Cloud ұсынған `fio.sh` скриптін өнімділікті тестілеу үшін іске қосыңыз, `<ИМЯ_ФАЙЛА>` параметрінде тестілеу нәтижесін сақтағыңыз келетін файлды көрсетіңіз.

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

## 2. Тестілеу нәтижелерін тіркеңіз

Тестілеу нәтижелерін файлдан [кестеге](../assets/disk_testing.xlsx "download") енгізіңіз. Енді сіз бұл деректерді басқа бұлттық платформалардың өнімділігімен салыстыра аласыз.

<warn>



Өнімділікті салыстыру объективті болуы үшін, сізді қызықтыратын барлық платформаларда бірдей тестілеу әдістемелерін пайдаланыңыз.

</warn>

## Пайдаланылмайтын ресурстарды жойыңыз

Жасалған ресурстар тарификацияланады. Егер олар енді қажет болмаса, оларды жойыңыз:

1. [Жойыңыз](/kz/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) тестілік ВМ-ді.
1. ВМ орналастырылған [ішкі желіні](/kz/networks/vnet/instructions/net#udalenie_podseti) және [желіні](/kz/networks/vnet/instructions/net#vnet-net-delete) жойыңыз.
