

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сіз VK Cloud платформасының өнімділігін VK Tech әзірлеген тестілеу әдістемелерін пайдаланып тексере аласыз. Олардың көмегімен сіз объективті деректер аласыз, содан кейін оларды басқа бұлттық платформалардың нәтижелерімен салыстыра аласыз.

Өнімділікті салыстыру объективті болуы үшін, сізді қызықтыратын барлық платформаларда бірдей тестілеу әдістемелерін пайдаланыңыз.

## Ресурсы и компоненты для тестирования {params[anchor=test_item_selection]}

VK Cloud платформасы компоненттерінің шын мәнінде неге қабілетті екенін білу үшін тестілеуге жоғары өнімді процессорларды пайдаланыңыз. VK Cloud платформасында осы мақсаттар үшін келесі ресурстар қолжетімді:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 16.6666%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Ресурс түрі</th>
<th class="tableblock halign-left valign-top">Тактілік жиілік</th>
<th class="tableblock halign-left valign-top">Қолжетімді конфигурациялар</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) процессоры бар FREQ жоғары жиілікті агрегаттары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3,4 ГГц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 vCPU дейін, 256 ГБ RAM дейін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) процессоры бар жоғары жүктемелі сервистерге арналған HEAVY агрегаттары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3 ГГц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">64 vCPU дейін, 64-тен 512 ГБ RAM дейін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake) процессоры және гипервизоры бар бөлінген хост</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">148 vCPU дейін, 2 ТБ RAM дейін</p></td>
</tr>
</tbody>
</table>

Бөлінген ресурстарда тестілеуге қолжетімді компоненттер:

* есептеу процессорлары;
* жедел жад;
* дискілік ішкі жүйе;
* желілер.

## Порядок проведения тестирования {params[anchor=test_order]}

1. Тестілеуді жүргізу үшін қажетті ресурстарды бөлу туралы сұраныспен техникалық қолдау қызметіне немесе VK CLoud клиенттерімен жұмыс істеу менеджеріне жүгініңіз.
1. VK Cloud жеке кабинетінде тестілеуге арналған инфрақұрылымды дайындаңыз (тестілік ВМ жасаңыз, желіні баптаңыз, қажетті сервистерді қосыңыз).
1. Қажетті компоненттерді тестілеңіз.
1. Кейін оларды басқа бұлттық платформалардың өнімділігімен салыстыру мүмкіндігі болуы үшін тестілеу нәтижелерін тіркеңіз.

    <warn>

    

    Өнімділікті салыстыру объективті болуы үшін, сізді қызықтыратын барлық платформаларда бірдей тестілеу әдістемелерін пайдаланыңыз.

    

    </warn>

1. Тестілеу кезінде жасалған ресурстар енді қажет болмаса, оларды жойыңыз.
