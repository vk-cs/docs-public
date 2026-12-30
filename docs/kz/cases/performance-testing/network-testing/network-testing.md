

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Желілік интерфейстердің өнімділік көрсеткіштері өзара әрекеттесетін ВМ орналасқан [аймаққа](/kz/start/concepts/architecture#architecture-az) байланысты. Сондықтан желілік өзара әрекеттесу параметрлерін алдымен бір аймақтың ішіндегі ВМ арасында, содан кейін әртүрлі аймақтардағы ВМ арасында салыстыру қажет.

Тестілеу үшін [iPerf](https://iperf.fr/) утилитасы пайдаланылады және үш ВМ жасалады:

- негізгі тестілік ВМ — клиент;
- тестілік ВМ-мен бір қолжетімділік аймағындағы қосымша ВМ — сервер;
- басқа қолжетімділік аймағындағы қосымша ВМ — тағы бір сервер.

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


## 1. Қосымша ВМ жасаңыз

Желілік өзара әрекеттесуді тестілеу кезінде қосымша виртуалды машиналар сервер рөлін атқарады.

1. [Жасаңыз](/kz/computing/iaas/instructions/vm/vm-create) келесі параметрлері бар виртуалды машинаны:

    * **Қолжетімділік аймағы**: негізгі тестіленетін ВМ-дегімен бірдей қолжетімділік аймағын таңдаңыз.
    * **Желі**: негізгі тестіленетін ВМ-дегімен бірдей SDN Sprut таңдаңыз.

   Қалған параметрлерді негізгі тестіленетін ВМ-дегідей таңдаңыз.

1. [Жасаңыз](/kz/computing/iaas/instructions/vm/vm-create) келесі параметрлері бар тағы бір виртуалды машинаны:

    * **Қолжетімділік аймағы**: негізгі тестіленетін ВМ-дегіден басқа қолжетімділік аймағын таңдаңыз.
    * **Желі**: негізгі тестіленетін ВМ-дегімен бірдей SDN Sprut таңдаңыз.

   Қалған параметрлерді негізгі тестіленетін ВМ-дегідей таңдаңыз.

1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect/vm-connect-nix) қосымша ВМ-дерге.

## 2. Барлық ВМ-нің IP-мекенжайларын анықтаңыз

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Бұлттық есептеулер → Виртуалды машиналар** бөлімінде қажетті ВМ атауын басыңыз.
1. ВМ бетінде **Желілер** қойындысына өтіңіз.
1. Негізгі тестілік және қосымша ВМ-дердің IP-мекенжайларын жазып алыңыз. Олар сізге кейін қажет болады.

## 3. ВМ-ді тестілеуге дайындаңыз

1. Тестілік және қосымша виртуалды машиналарға iPerf утилитасын келесі команданың көмегімен орнатыңыз:

    ```console
    sudo apt install iperf3
    ```

1. Қосымша ВМ-дерде iPerf утилитасының серверлік бөлігін іске қосу үшін келесі команданы орындаңыз:

    ```console
    iperf3 -s
    ```

## 4. Бір ағынды желілік өзара әрекеттесуді тестілеуді орындаңыз

Сіз бір ағынды желілік өзара әрекеттесуді VK Cloud ұсынған дайын `iperf3_single` скриптінің көмегімен тестілей аласыз.

<details>
<summary>iperf3_single.sh</summary>


```console
#!/bin/bash

# List of values for bs
thread_values=(1)

# Output file
output_file="<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>.txt"

# Servers
sprut_vm2_AZ1=<IP_ТЕСТОВОЙ_ВМ>
sprut_vm1_AZ2=<IP_СЕРВЕРНОЙ_ВМ>

for thread in "${thread_values[@]}"
do
# Transmit from AZ1 to AZ2
echo "Executing transmit test from AZ1 to AZ2 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm2_AZ1 -P $thread -t 10 --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done

for thread in "${thread_values[@]}"
do
# Receive from AZ2 to AZ1
echo "Executing receive test from AZ2 to AZ1 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm2_AZ1 -P $thread -t 10 -R --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done
for thread in "${thread_values[@]}"
do
# Transmit from AZ1 to AZ2
echo "Executing transmit test from AZ1 to AZ2 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm1_AZ2 -P $thread -t 10 --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done

for thread in "${thread_values[@]}"
do
# Receive from AZ2 to AZ1
echo "Executing receive test from AZ2 to AZ1 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm1_AZ2 -P $thread -t 10 -R --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done
```
</details>

1. Бір аймақтың ішінде өзара әрекеттесуді тестілеңіз. Ол үшін тестілік ВМ-де `iperf3_single` скриптін іске қосып,
   скрипт кодындағы келесі параметрлерді ауыстырыңыз:

    * `<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>` — тестілеу нәтижесін сақтауға арналған файл атауы, мысалы,
      бір аймақ ішіндегі бір ағынды іске қосу үшін `test_collection_output_single1`. Әдепкі бойынша файл
      скрипт іске қосылған директорияда сақталады.
    * `<IP_ТЕСТОВОЙ_ВМ>` — скрипт іске қосылатын тестілік ВМ-нің IP-мекенжайы.
    * `<IP_СЕРВЕРНОЙ_ВМ>` — сервер рөлін атқаратын қосымша ВМ-нің (сол аймақтағы) IP-мекенжайы.

3. Әртүрлі аймақтар арасындағы өзара әрекеттесуді тестілеңіз. Ол үшін тестілік ВМ-де `iperf3_single` скриптін іске қосып,
   скрипт кодындағы келесі параметрлерді ауыстырыңыз:

    * `<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>` — тестілеу нәтижесін сақтауға арналған файл атауы, мысалы,
      әртүрлі аймақтар арасындағы бір ағынды іске қосу үшін `test_collection_output_single2`. Әдепкі бойынша файл
      скрипт іске қосылған директорияда сақталады.
    * `<IP_СЕРВЕРНОЙ_ВМ>` — сервер рөлін атқаратын қосымша ВМ-нің (басқа аймақтағы) IP-мекенжайы.

## 5. Көп ағынды желілік өзара әрекеттесуді тестілеуді орындаңыз

Сіз көп ағынды желілік өзара әрекеттесуді VK Cloud ұсынған дайын `iperf3_multi` скриптінің көмегімен тестілей аласыз.

<details>
<summary>iperf3_multi.sh</summary>


```console
#!/bin/bash

# List of values for bs
thread_values=(2 4 8 16)

# Output file
output_file="<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>.txt"

# Servers
sprut_vm2_AZ1=<IP_ТЕСТОВОЙ_ВМ>
sprut_vm1_AZ2=<IP_СЕРВЕРНОЙ_ВМ>

for thread in "${thread_values[@]}"
do
# Transmit from AZ1 to AZ2
echo "Executing transmit test from AZ1 to AZ2 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm2_AZ1 -P $thread -t 10 --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done

for thread in "${thread_values[@]}"
do
# Receive from AZ2 to AZ1
echo "Executing receive test from AZ2 to AZ1 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm2_AZ1 -P $thread -t 10 -R --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done
for thread in "${thread_values[@]}"
do
# Transmit from AZ1 to AZ2
echo "Executing transmit test from AZ1 to AZ2 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm1_AZ2 -P $thread -t 10 --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done

for thread in "${thread_values[@]}"
do
# Receive from AZ2 to AZ1
echo "Executing receive test from AZ2 to AZ1 in $thread thread(s)" >> "$output_file"
iperf3 -c $sprut_vm1_AZ2 -P $thread -t 10 -R --logfile "$output_file"
echo "#" >> "$output_file"
echo "#" >> "$output_file"
done
```
</details>

1. Бір аймақтың ішінде өзара әрекеттесуді тестілеңіз. Ол үшін тестілік ВМ-де `iperf3_multi` скриптін іске қосып,
   скрипт кодындағы келесі параметрлерді ауыстырыңыз:

    * `<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>` — тестілеу нәтижесін сақтауға арналған файл атауы, мысалы,
      бір аймақ ішіндегі көп ағынды іске қосу үшін `test_collection_output_multi1`. Әдепкі бойынша файл
      скрипт іске қосылған директорияда сақталады.
    * `<IP_ТЕСТОВОЙ_ВМ>` — скрипт іске қосылатын тестілік ВМ-нің IP-мекенжайы.
    * `<IP_СЕРВЕРНОЙ_ВМ>` — сервер рөлін атқаратын қосымша ВМ-нің (сол аймақтағы) IP-мекенжайы.

1. Әртүрлі аймақтар арасындағы көп ағынды өзара әрекеттесуді тестілеңіз. Ол үшін тестілік ВМ-де
   `iperf3_multi` скриптін іске қосып, скрипт кодындағы келесі параметрлерді ауыстырыңыз:

    * `<ИМЯ_ФАЙЛА_С_РЕЗУЛЬТАТОМ>` — тестілеу нәтижесін сақтауға арналған файл атауы, мысалы,
      әртүрлі аймақтар арасындағы көп ағынды іске қосу үшін `test_collection_output_multi2`. Әдепкі бойынша файл
      скрипт іске қосылған директорияда сақталады.
    * `<IP_СЕРВЕРНОЙ_ВМ>` — сервер рөлін атқаратын қосымша ВМ-нің (басқа аймақтағы) IP-мекенжайы.

## 6. Тестілеу нәтижелерін тіркеңіз

Алынған нәтижелерді [кестеге](../assets/network_testing.xlsx "download") енгізіңіз және бір аймақтағы және әртүрлі аймақтардағы екі ВМ арасындағы
деректерді беру жылдамдығын (`Bitrate (Gbit/s)` параметрі) салыстырыңыз.

Енді сіз бұл деректерді басқа бұлттық платформалардың өнімділігімен салыстыра аласыз.

<warn>



Өнімділікті салыстыру объективті болуы үшін, сізді қызықтыратын барлық
платформаларда бірдей тестілеу әдістемелерін пайдаланыңыз.

</warn>

## Пайдаланылмайтын ресурстарды жойыңыз

Жасалған ресурстар тарификацияланады. Егер олар енді қажет болмаса, оларды жойыңыз:

1. [Жойыңыз](/kz/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) тестілік және қосымша ВМ-дерді.
1. ВМ орналастырылған [ішкі желілерді](/kz/networks/vnet/instructions/net#vnet-net-subnet-delete)
   және [желілерді](/kz/networks/vnet/instructions/net#vnet-net-delete) жойыңыз.
