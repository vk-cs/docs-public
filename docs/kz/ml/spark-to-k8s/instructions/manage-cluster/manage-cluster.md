# Spark кластерін басқару {params[number=1;position=prefix;anchor=mlspark-instructions-manage-cluster]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Кластерді іске қосу {params[number=1.1;position=prefix;anchor=mlspark-instructions-manage-cluster-launch]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **ML Platform** → **Spark в k8s** бөліміне өтіңіз.
1. Әрекеттердің бірін орындаңыз:
   - Қажетті кластерді жалауша арқылы таңдап, содан кейін **Запустить** батырмасын басыңыз. Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше тоқтатылған кластерді іске қосуға болады.
   - Қажетті кластер үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Запустить** тармағын таңдаңыз.
1. Операцияның орындалуын растаңыз.

</tabpanel>
</tabs>

## Кластерді тоқтату {params[number=1.2;position=prefix;anchor=mlspark-instructions-manage-cluster-stop]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **ML Platform** → **Spark в k8s** бөліміне өтіңіз.
1. Әрекеттердің бірін орындаңыз:
   - Қажетті кластерді жалауша арқылы таңдап, содан кейін **Остановить** батырмасын басыңыз. Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше белсенді кластерді тоқтатуға болады.
   - Қажетті кластер үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Остановить** тармағын таңдаңыз.
1. Операцияның орындалуын растаңыз.

</tabpanel>
</tabs>

## Кластер туралы ақпаратты алу {params[number=1.3;position=prefix;anchor=mlspark-instructions-manage-cluster-get-info]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **ML Platform** → **Spark в k8s** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.

</tabpanel>
</tabs>

## master-түйіндер үшін виртуалды машина түрін өзгерту {params[number=1.4;position=prefix;anchor=mlspark-instructions-manage-cluster-change-vmtype]}

<warn>

Виртуалды машина түрін тек кластер іске қосылған кезде ғана өзгертуге болады.

</warn>

Өзгерту процесі [Кластер түйіндерін масштабтау](/kz/kubernetes/mk8s/concepts/scale) бөлімінде толық сипатталған.

## Кластерге қосылу {params[number=1.5;position=prefix;anchor=mlspark-instructions-manage-cluster-connect]}

<warn>

Кластерге қосылу үшін kubectl конфигурация файлын және кілттік жұпты пайдаланбаңыз.

</warn>

Кластерге қосылу үшін VK Cloud жеке кабинетінде немесе Cloud ML Platform кітапханасында қолжетімділік токендерін пайдаланыңыз. Токендерді жасау процесі [Аутентификация и авторизация](/kz/ml/spark-to-k8s/ml-platform-library/authz) бөлімінде толық сипатталған.

## Кластерді жою {params[number=1.6;position=prefix;anchor=mlspark-instructions-manage-cluster-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **ML Platform** → **Spark в k8s** бөліміне өтіңіз.
1. Әрекеттердің бірін орындаңыз:
   - Қажетті кластерді жалауша арқылы таңдап, содан кейін **Удалить** батырмасын басыңыз. Бұл топтық операция: қажет болса, жалаушалар арқылы бірден бірнеше кластерді жоюға болады.
   - Қажетті кластер үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Удалить** тармағын таңдаңыз.
1. Операцияның орындалуын растаңыз.

</tabpanel>
</tabs>
