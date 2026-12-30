# MLflow Deploy инстансын басқару {params[number=1;position=prefix;anchor=mlflowdeploy-instructions-manage]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

MLflow Deploy инстансын басқару VK Cloud жеке кабинеті арқылы қолжетімді. Инстансты [Cloud ML Platform](../../../mlplatform-lib/lib-reference) кітапханасы немесе [MLflow Deployment Client](../../how-to-guides/manage-mlflow-client) көмегімен де жоюға болады.

## Виртуалды машина түрін өзгерту {params[number=1.1;position=prefix;anchor=mlflowdeploy-instructions-manage-change-vm-type]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Виртуалды машина түрін өзгерту** тармағын таңдаңыз.
1. Ашылған терезеде ВМ конфигурациялары тізімін сүзу үшін виртуалды машиналардың [санатын](/kz/computing/iaas/concepts/vm/flavor) таңдаңыз.
1. **Виртуалды машина түрі** өрісінде ВМ-нің алдын ала орнатылған конфигурациясын (CPU және RAM) таңдаңыз.
1. **Сақтау** батырмасын басыңыз.

## Диск өлшемін өзгерту {params[number=1.2;position=prefix;anchor=mlflowdeploy-instructions-manage-change-disk-size]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Диск өлшемін өзгерту** тармағын таңдаңыз.
1. Ашылған терезеде диск өлшемін өзгертіңіз. Ең аз мәні — 50 ГБ.
1. **Сақтау** батырмасын басыңыз.

## Инстансты тоқтату және іске қосу {params[number=1.3;position=prefix;anchor=mlflowdeploy-instructions-manage-pause]}

Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше инстансты тоқтатуға немесе іске қосуға болады.

Инстансты тоқтату үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Инстансты келесі тәсілдердің бірімен тоқтатыңыз:

    - Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Тоқтату** тармағын таңдаңыз.
    - Жалауша арқылы инстансты таңдап, содан кейін **Тоқтату** батырмасын басыңыз.
1. Әрекетті растаңыз.

Инстансты іске қосу үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Инстансты келесі тәсілдердің бірімен іске қосыңыз:

    - Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Іске қосу** тармағын таңдаңыз.
    - Жалауша арқылы инстансты таңдап, содан кейін **Іске қосу** батырмасын басыңыз.
1. Әрекетті растаңыз.

## Инстансты қайта жүктеу {params[number=1.4;position=prefix;anchor=mlflowdeploy-instructions-manage-reload]}

<info>


Қайта жүктеу инстанс ВМ-інің операциялық жүйесінің жұмысын дұрыс аяқтауды (graceful shutdown) білдіреді.

</info>

Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше инстансты қайта жүктеуге болады.

Инстансты қайта жүктеу үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Инстансты келесі тәсілдердің бірімен қайта жүктеңіз:

    - Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Қайта жүктеу** тармағын таңдаңыз.
    - Жалауша арқылы инстансты таңдап, содан кейін **Қайта жүктеу** батырмасын басыңыз.
1. Әрекетті растаңыз.

## Инстансты мәжбүрлі түрде қайта іске қосу {params[number=1.5;position=prefix;anchor=mlflowdeploy-instructions-manage-force-reload]}

Егер инстанс жауап бермесе, мәжбүрлі қайта іске қосуды пайдаланыңыз.

<warn>



Инстансты мәжбүрлі қайта іске қосу қуатты өшіру мен қайта қосуды (power cycling) білдіреді. Сақталмаған деректер жоғалуы мүмкін.

</warn>

Инстансты мәжбүрлі түрде қайта іске қосу үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Мәжбүрлі түрде қайта іске қосу** тармағын таңдаңыз.
1. Әрекетті растаңыз.

## Инстансқа сілтемені көшіру {params[number=1.6;position=prefix;anchor=mlflowdeploy-instructions-manage-copy-link]}

Сіз инстансқа сілтемені басқа пайдаланушылармен бөлісе аласыз. Осы сілтеме арқылы пайдаланушылар инстанс консолін ашып, онымен жұмыс істей алады.

Инстансқа сілтемемен бөлісу үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **MLflow-ке сілтемені көшіру** тармағын таңдаңыз.

Сілтеме алмасу буферіне көшіріледі, ол инстанстың DNS-атына сәйкес келеді.

## Инстансты жою {params[number=1.7;position=prefix;anchor=mlflowdeploy-instructions-manage-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>Cloud ML Platform кітапханасы</tab>
<tab>Deployment Client кітапханасы</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше инстансты жоюға болады.

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** → **Инстанстар** бөліміне өтіңіз.
1. Инстансты келесі тәсілдердің бірімен жойыңыз:

    - Қажетті инстанс үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдаңыз.
    - Жалауша арқылы инстансты таңдап, содан кейін **Жою** батырмасын басыңыз.
1. Әрекетті растаңыз.

</tabpanel>
<tabpanel>



[delete_instance](../../../mlplatform-lib/lib-reference#mllib-lib-reference-delete_instance) әдісін пайдаланыңыз.

</tabpanel>
<tabpanel>



[delete_endpoint](../../how-to-guides/manage-mlflow-client#mlflowdeploy-htg-manage-ml-instance-manage-delete_deploy_server) әдісін пайдаланыңыз.

</tabpanel>
</tabs>
