# CDN-ресурсын жою {params[number=1;position=prefix;anchor=cdn-delete-resource]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

CDN-ресурсын екі тәсілмен жоюға болады:

- [CDN сервисінің интерфейсі арқылы](#cdn-delete-resource-cdn-interface).

- [VK Object Storage](/kz/storage/s3) сервисіндегі [бакет интерфейсі арқылы](#cdn-delete-resource-bucket-interface).

  Бұл тәсіл, егер CDN-ресурсы [бакет интерфейсі арқылы құрылған болса](../../../../networks/cdn/instructions/create-resource#cdn-create-resource-bucket-ui), қолданылады.

## CDN сервисінің интерфейсі арқылы жою {params[number=1.1;position=prefix;anchor=cdn-delete-resource-cdn-interface]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, бірден бірнеше CDN-ресурсын жалаушалар арқылы таңдап жоюға болады.

CDN-ресурсын жою үшін:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті CDN-ресурсы орналасқан жобаны таңдаңыз.
1. **CDN → CDN-ресурстары** бөліміне өтіңіз.
1. Қажетті CDN-ресурсы үшін келесі әрекеттердің бірін орындаңыз:

   - Ресурсты жалаушамен таңдап, кейін **Жою** батырмасын басыңыз.
   - Ресурс үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдаңыз.

1. Жоюды растаңыз.

</tabpanel>
</tabs>

## Бакет интерфейсі арқылы жою {params[number=1.2;position=prefix;anchor=cdn-delete-resource-bucket-interface]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті бакет орналасқан жобаны таңдаңыз.
1. **Объектілік қойма → Бакеттер** бөліміне өтіңіз.
1. Қажетті бакет атауын басыңыз.
1. **CDN** қойындысына өтіңіз.
1. **Осы бакет үшін CDN пайдалану** опциясын өшіріңіз.
1. **Өзгерістерді сақтау** батырмасын басыңыз.
1. Пайда болған терезеде **Байланыстырылған CDN-ресурсын жою** опциясын таңдаңыз.
1. **CDN-ді өшіру** батырмасын басыңыз.

</tabpanel>
</tabs>
