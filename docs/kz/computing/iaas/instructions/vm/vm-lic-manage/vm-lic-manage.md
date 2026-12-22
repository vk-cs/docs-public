# ВМ іздеу және сүзгілеу {params[number=1;position=prefix;anchor=iaas-vm-filter]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Әдепкі бойынша Windows Server ОС орнатылғаннан кейін виртуалды машинаға тек екі бір мезгілдегі қосылу қолжетімді (консоль немесе RDP). Қосылымдардың көбірек санына рұқсат беру үшін [Remote Desktop Services](/kz/computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) пайдаланыңыз.

## Клиенттік қол жеткізу лицензияларын белсендіру {params[number=1.1;position=prefix;anchor=iaas-vm-filter-activation]}

[Техникалық қолдау қызметіне](/kz/contacts) жүгініңіз және келесі мәліметтерді көрсетіңіз:

- [жоба идентификаторы (PID)](/kz/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage);
- Microsoft Windows Server бар ВМ идентификаторы;
- қажетті лицензиялар саны;
- қашықтағы жұмыс үстеліне қосылу параметрлері.

## Клиенттік қол жеткізу лицензияларының санын өзгерту {params[number=1.2;position=prefix;anchor=iaas-vm-filter-edit-licenses]}

[Техникалық қолдау қызметіне](/kz/contacts) жүгініңіз және келесі мәліметтерді көрсетіңіз:

- [жоба идентификаторы (PID)](/kz/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage);
- Microsoft Windows Server бар ВМ идентификаторы;
- лицензиялардың жаңа саны;
- қашықтағы жұмыс үстеліне қосылу параметрлері.

## Клиенттік қол жеткізу лицензиясының түрін өзгерту {params[number=1.3;position=prefix;anchor=iaas-vm-filter-edit-type]}

<warn>


[Пайдаланушыға арналған лицензиялар](/kz/computing/vm-licenses/ms-lic#vm-licenses-microsoft-rds) RDS-сервер Active Directory доменіне кірген жағдайда ғана қолжетімді.

</warn>


1. Қашықтағы жұмыс үстелдерін лицензиялау түрін конфигурациялайтын топтық саясатты өңдеңіз:

   1. RDS-серверге қосылыңыз.
   1. Топтық саясаттар редакторын ашыңыз:

      1. **Start** түймесін тінтуірдің оң жақ түймесімен басып, **Run** таңдаңыз.
      1. `gpedit.msc` енгізіп, **ОК** басыңыз.

   1. **Computer Configuration** → **Administrative Templates** → **Windows Components** → **Remote Desktop Services** → **Remote Desktop Session Host** → **Licensing** тармағына өтіңіз.
   1. **Set the Remote Desktop licensing mode** саясатын тінтуірдің оң жақ түймесімен басып, **Properties** таңдаңыз.
   1. Саясат түрін қажетті түрге өзгертіңіз: **Per Device** (құрылғыға) немесе **Per User** (пайдаланушыға).
   1. Өзгерістерді қолданыңыз.


1. Лицензия түрін өзгерту үшін [техникалық қолдау қызметіне](/kz/contacts) келесі деректерді көрсетіп жүгініңіз:

    - [жоба идентификаторы (PID)](/kz/tools-for-using-services/vk-cloud-account/instructions/project-settings/manage);
    - Microsoft Windows Server бар ВМ идентификаторы;
    - қашықтағы жұмыс үстеліне қосылу параметрлері;
    - саясат түріне сәйкес келетін қажетті лицензия түрі.

   Өтінім өңделгенше күтіңіз.

1. RDS-серверді қайта жүктеңіз.