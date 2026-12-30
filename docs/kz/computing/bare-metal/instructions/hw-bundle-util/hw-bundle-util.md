# hw-bundle-util утилитасымен диагностикалық деректерді жинау {params[number=1;position=prefix;anchor=bare-metal-instructions-hw-bundle-util]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Bare Metal серверінің диагностикалық деректерін жинау үшін [hw-bundle-util утилитасы](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util) пайдаланылады.

1. `hw-bundle-util` пайдаланатын [көмекші утилиталары](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-collect) бар жетіспейтін пакеттерді орнатыңыз:

   <tabs>
   <tablist>
   <tab>Red Hat Enterprise Linux</tab>
   <tab>Ubuntu/Debian</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo dnf install -y dmidecode ethtool bind-utils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt update && \
   sudo apt install -y dmidecode ethtool dnsutils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   </tabs>

1. Утилитасы бар архивті жүктеп алып, оны ашыңыз, содан кейін файлға орындау құқығын беріңіз. Серверіңіздің архитектурасына сәйкес команданы таңдаңыз:

   <tabs>
   <tablist>
   <tab>amd64</tab>
   <tab>arm64</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_amd64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_amd64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_arm64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_arm64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   </tabs>

1. `hw-bundle-util` утилитасын қажетті [параметрлермен](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-launch) іске қосыңыз. Қосымша параметрлерсіз іске қосқанда `hw-bundle-util` орындалатын файлының жанында `bmaas-bundle.tar.gz` архиві жасалады. Мұндай файл бұрыннан бар болса, ол қайта жазылады.

   Ең толық диагностикалық деректерді алу үшін `hw-bundle-util` утилитасын `sudo` командасы арқылы суперпайдаланушы құқықтарымен іске қосу ұсынылады:

   ```console
   sudo ./hw-bundle-util
   ```

1. `hw-bundle-util` жұмысының аяқталуын күтіңіз.
1. [Қайтару кодын](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-exit-codes) тексеріңіз:

   ```console
   echo $?
   ```

   Барлық деректер сәтті жиналса, жауапта `0` коды көрсетіледі.

1. Дайын нәтижені тексеріңіз. Ол үшін есеп архивін ашыңыз:

   ```console
   tar -xvf bmaas-bundle.tar.gz
   ```

1. Қажетті файлдарды тексеріңіз. Есеп мазмұны туралы толық ақпарат — [Есеп мазмұны](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-report) бөлімінде.
