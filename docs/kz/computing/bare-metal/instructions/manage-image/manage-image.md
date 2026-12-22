# ISO-образдармен жұмыс {params[number=1;position=prefix;anchor=bare-metal-manage-image]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Bare Metal-ға ISO-образдарды жүктеу мыналарға мүмкіндік береді:

-  қажетті ОС-ты өз бетінше орнатуға;
-  жүктеу ортасында жұмыс істейтін утилиталарды пайдалануға. 

## ISO-образды жүктеу {params[number=1.1;position=prefix;anchor=bare-metal-image-upload]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Бұлтты есептеулер** → **Образы** бөліміне өтіңіз.
1. **Создать** батырмасын басыңыз.
1. **Источник** параметрі үшін **Файл** таңдаңыз.
1. **Выбрать файл** өрісінде жолды басыңыз, файлды таңдау терезесі ашылады.
1. ISO-образ файлын таңдаңыз.
1. Образ атауын енгізіңіз.
1. **Создать образ** батырмасын басыңыз.
1. Образдың жүктелуі аяқталғанша күтіңіз.

   Қате болдырмау үшін жүктеу аяқталғанша терезені жаппаңыз.

</tabpanel>
<tabpanel>



1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. ISO-образды жүктеңіз:

   ```console
   openstack image create "<ОБРАЗ_АТАУЫ>" \
     --file <ФАЙЛҒА_ДЕЙІНГІ_ЖОЛ> \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   Мұнда:

   - `<ОБРАЗ_АТАУЫ>` — образдар тізімінде көрсетілетін образ атауы.
   - `<ФАЙЛҒА_ДЕЙІНГІ_ЖОЛ>` — құрылғыдағы ISO-файлға дейінгі толық жол, файл атауын қоса алғанда. Мысалы, үй директориясындағы файл үшін: `~/ubuntu-24.04-live-server-amd64.iso` немесе `/home/<ПАЙДАЛАНУШЫ_АТЫ>/ubuntu-24.04-live-server-amd64.iso`.

   <details>
   <summary>ISO-образды жүктеу пәрменінің мысалы</summary>


   Ағымдағы директориядан `ubuntu-24.04-live-server-amd64.iso` образын жүктеу:

   ```console
   openstack image create "ubuntu-24.04-iso" \
     --file ubuntu-24.04-live-server-amd64.iso \
     --disk-format iso \
     --container-format bare \
     --property store=s3 \
     --private
   ```

   
   </details>

1. Образдың жүктелуі аяқталғанша күтіңіз.

   Пәрмен сәтті орындалса, терминалда жүктелген образдың параметрлері пайда болады.

1. Образдар тізімін сұратыңыз:

   ```console
   openstack image list
   ```

1. Жүктелген образдың тізімде `active` күйінде екеніне көз жеткізіңіз.

   Жүктелген образды `openstack image create` пәрмені шығысындағы `id` идентификаторы бойынша немесе жүктеу кезінде `<ОБРАЗ_АТАУЫ>` орнына көрсетілген атау бойынша анықтауға болады.

</tabpanel>
</tabs>