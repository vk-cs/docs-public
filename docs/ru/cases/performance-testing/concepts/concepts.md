Вы можете протестировать производительность платформы VK Cloud, используя разработанные методики по тестированию от VK Tech. С их помощью вы получите объективные данные, которые затем сможете сравнить с результатами других облачных платформ.

Чтобы сравнение производительности было объективным, используйте одинаковые методики тестирования на всех интересующих платформах.

## Ресурсы и компоненты для тестирования {params[anchor=test_item_selection]}

Чтобы узнать, на что действительно способны компоненты платформы VK Cloud, используйте для тестирования высокопроизводительные процессоры. На платформе VK Cloud для этих целей доступны следующие ресурсы:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 16.6666%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип ресурса</th>
<th class="tableblock halign-left valign-top">Тактовая частота</th>
<th class="tableblock halign-left valign-top">Возможные конфигурации</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">FREQ высокочастотные агрегаты с процессором Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3,4 ГГц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">до 24 vCPU, до 256 ГБ RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">HEAVY агрегаты для высоконагруженных сервисов с процессором Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">\~3 ГГц</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">до 64 vCPU, от 64 до 512 ГБ RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Выделенный хост с гипервизором и процессором Intel(R) Xeon(R) Platinum 8380 CPU (Intel Ice Lake)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">до 148 vCPU, до 2 ТБ RAM</p></td>
</tr>
</tbody>
</table>

Компоненты, доступные для тестирования на выделенных ресурсах:

* вычислительные процессоры;
* оперативная память;
* дисковая подсистема;
* сети.

## Порядок проведения тестирования {params[anchor=test_order]}

1. Обратиться c запросом о выделении нужных ресурсов для проведения тестирования в техническую поддержку или к менеджеру по работе с клиентами от VK CLoud.
1. Подготовить инфраструктуру для тестирования в личном кабинете VK Cloud (создать тестовую ВМ, настроить сеть, подключить нужные сервисы).
1. Выполнить тестирование нужных компонентов.
1. Зафиксировать результаты тестирования, чтобы иметь возможность затем сравнить их с производительностью других облачных платформ.

    <warn>

    

    Чтобы сравнение производительности было объективным, используйте одинаковые методики тестирования на всех интересующих платформах.

    

    </warn>

1. Удалить созданные во время тестирования ресурсы, если они больше не нужны.
