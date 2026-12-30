# Квоты и лимиты {params[number=1;position=prefix;anchor=tools-account-concepts-quotasandlimits]}

В сервисах VK Cloud могут действовать два вида ограничений:

- Квоты — организационные ограничения, которые нужны для контроля потребления.

- Технические лимиты — ограничения, которые связаны с архитектурными особенностями сервиса.

## Квоты {params[number=1.1;position=prefix;anchor=account-quotasandlimits-quotas]}

Квоты — это применяемые к проекту ограничения:

- на использование виртуальных вычислительных ресурсов платформы;
- на создание [ресурсов](../resources#tools-account-concepts-resources) в конкретных сервисах.

Например, проверка доступных квот происходит при создании новой виртуальной машины. Если квоты позволяют создать еще одну виртуальную машину, и для ее создания достаточно вычислительных ресурсов (vCPU, памяти и дискового пространства), виртуальная машина успешно создается.

Квоты не делятся между несколькими проектами одного владельца и не наследуются одним проектом от другого.

Список квот различается для разных [регионов](../regions#tools-account-concepts-regions).

После активации сервисов проекту становятся доступны _базовые квоты_. Для них установлены значения по умолчанию, которые применяются для всех новых проектов региона. Эти квоты могут быть [увеличены](#account-quotasandlimits-increase) по достижении определенного уровня потребления.

Квоты можно [посмотреть](../../instructions/project-settings/quotas#project-view-quotas):

- краткий список — в личном кабинете;
- расширенный список — через OpenStack CLI.

Есть неявные квоты, которые нельзя увидеть ни одним из способов, они проявляются в виде сообщений об ошибке при попытке создать новый объект. Пример неявной квоты — [квота на количество проектов](#quotasandlimits-general), которые может создать один пользователь.

Квоты тесно связаны с [техническими лимитами](#account-quotasandlimits-tech-limits).

## Технические лимиты {params[number=1.2;position=prefix;anchor=account-quotasandlimits-tech-limits]}

Технические лимиты — это предельные значения параметров, которые задаются на уровне платформы и сервисов VK Cloud. Лимит определяет верхнюю границу, до которой можно увеличить квоту. Лимиты бывают двух видов:

- Жесткие — обусловлены особенностями архитектуры VK Cloud. Их невозможно превысить ни самостоятельно, ни по запросу.
- Нежесткие — не связаны с физическими ограничениями и базируются на эксплуатационных требованиях сервисов. Например, [сетевые ограничения](#quotasandlimits-nets) вводятся, чтобы гарантировать оптимальную производительность сетей и их стабильную работу. Такие лимиты можно превысить, но это может негативно сказаться на стабильности работы сервисов.

Для некоторых технических лимитов не существует соответствующих им квот, то есть параметры ресурсов ограничены только лимитом. Пример такого ограничения — [лимиты на количество вычислительных ресурсов](#include-quotasandlimits-vm-no-quotas-limits) у одного инстанса.

Вид лимита указан в таблицах с квотами и лимитами.

## Увеличение квот и лимитов {params[number=1.3;position=prefix;anchor=account-quotasandlimits-increase]}

Квоты можно [увеличить](../../instructions/project-settings/quotas#project-increase-quota) в пределах технических лимитов. По умолчанию увеличение квот требует согласования с менеджером по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru), но вы можете повысить базовую квоту для нового проекта или автоматически добавить до 30% от текущего значения квот при выполнении всех обязательных условий:

- Условия для быстрого увеличения:

   
   
   
   - Объем платежей по проекту превышает 5000 рублей в [регионе](/ru/tools-for-using-services/account/concepts/regions) Москва или 10000 тенге в регионе Казахстан.
   
   - Проект находится на базовом уровне с минимальными квотами.
   
   

- Условия для автоматического увеличения:

   
   
   - Выполняется одно из условий по финансовому потреблению:
   
      - Сумма потраченных средств за последние 3 месяца превышает 10000 рублей в [регионе](/ru/tools-for-using-services/account/concepts/regions) Москва или 65000 тенге в регионе Казахстан.
      - Остаток на балансе составляет от 8000 рублей в регионе Москва или от 52000 тенге в регионе Казахстан.
      
     
   - Количество заказанных в проекте ресурсов составляет: от 4 [виртуальных машин](/ru/computing/iaas/concepts/vm) или от 2 [балансировщиков нагрузки](/ru/networks/balancing/concepts/about).
   - Для проекта выделено менее 50 [Floating IP-адресов](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).
   
   
   

### Какие ограничения можно изменить {params[number=1.3.1;position=prefix;anchor=account-quotasandlimits-increase-what]}

Возможность изменить ограничение зависит от того, что именно ограничивает параметр:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Вид ограничения</th>
<th class="tableblock halign-left valign-top"> Можно ли увеличить</th>
<th class="tableblock halign-left valign-top"> Как увеличить</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квота, значение которой меньше лимита</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Да, до значения лимита</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Через личный кабинет или менеджера. От базового уровня — по достижении определенных значений потребления</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квота, значение которой уже равно жесткому лимиту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Увеличить квоту невозможно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Неявная квота</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Зависит от параметра</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Квоту не видно в личном кабинете и CLI. При появлении ошибки при создании объекта обратитесь в техническую поддержку</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нежесткий лимит</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Да, но не рекомендуется</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Через менеджера или самостоятельно, если это допускается сервисом. Стабильность работы не гарантируется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жесткий лимит</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нет</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Превысить значение невозможно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Параметр без квоты, только с лимитом</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Нет, если лимит жесткий. Да, если лимит нежесткий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Как для соответствующего вида лимита</p></td>
</tr>
</tbody>
</table>

## Общие квоты и лимиты {params[number=1.4;position=prefix;anchor=quotasandlimits-general]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота</th>
<th class="tableblock halign-left valign-top"> Базовая квота</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество проектов у пользователя</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество администраторов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 человек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 человек</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество пар SSH-ключей</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key-pairs` в CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 пар ключей</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>



## Виртуальные машины {params[number=1.5;position=prefix;anchor=include-quotasandlimits-vm]}

### Общее количество ВМ и vCPU {params[number=1.5.1;position=prefix;anchor=include-quotasandlimits-vm-vcpu]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество инстансов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Виртуальные машины**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`instances`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `cores`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем оперативной памяти в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ram`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 160 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> HEAVY агрегаты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимит на количество инстансов в проекте можно превысить, если [увеличить](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) соответствующую квоту.

<info>


В личном кабинете может отображаться не более 1000 виртуальных машин.

</info>

### Лимиты без квот {params[number=1.5.2;position=prefix;anchor=include-quotasandlimits-vm-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество High-Freq vCPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество GPU у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.

(8 шт. для [Tesla H200](/ru/computing/gpu/concepts/about#gpu-about-flavors))</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Объем RAM у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимиты на количество процессоров (vCPU и High-Freq vCPU) и оперативной памяти связаны с ограничениями стандартных гипервизоров. Если вам необходимо большее количество vCPU или High-Freq vCPU, согласуйте увеличение квот с менеджером по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru) и закажите выделенный гипервизор с нужными характеристиками.

Лимит GPU у одного инстанса связан с ограничением технологии KVM, которая не позволяет подключить к одной виртуальной машине большее количество видеокарт.

## Диски и образы {params[number=1.6;position=prefix;anchor=include-quotasandlimits-images-volumes]}

### Объем дисков {params[number=1.6.1;position=prefix;anchor=include-quotasandlimits-images-volumes-size]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер дисков**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS HA SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD в зоне - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер High-IOPS SSD в зоне Москва (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `gigabytes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 400 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1024 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

Общий объем дисков Low Latency NVMe не квотируется и не ограничивается лимитами.

Квоты на общий объем дисков в проекте учитывают диски всех типов, в том числе High-IOPS SSD. Квоты на общий объем дисков High-IOPS SSD учитывают диски, созданные в обеих зонах доступности. Если вы [запрашиваете](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) увеличение квоты, включенной в другую квоту, квота более высокого уровня будет увеличена пропорционально.

### Количество дисков {params[number=1.6.2;position=prefix;anchor=include-quotasandlimits-iv-number]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 10%;">
<col style="width: 10%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS HA SSD в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS HA SSD**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) GZ1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD в зоне - (DP1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_dp1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков High-IOPS SSD в [зоне доступности](/ru/start/concepts/architecture#architecture-az) MS1 (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Диски High-IOPS SSD в зоне Москва (MS1)**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volumes_ko1-high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

Количество дисков Low Latency NVMe не квотируется и не ограничивается лимитами.

Квоты на общее количество дисков в проекте учитывают диски всех типов, в том числе High-IOPS SSD. Квоты на общее количество дисков High-IOPS SSD учитывают диски, созданные в обеих зонах доступности. Если вы [запрашиваете](/ru/tools-for-using-services/account/instructions/project-settings/quotas#project-increase-quota) увеличение квоты, включенной в другую квоту, квота более высокого уровня будет увеличена пропорционально.

### Лимиты без квот {params[number=1.6.3;position=prefix;anchor=include-quotasandlimits-iv-no-quotas-limits]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Комментарий</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дисков у одного инстанса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">25 шт. при подключенном конфигурационном диске.

26 шт., если конфигурационный диск отключен</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит связан с ограничениями шины PCI.

Если при [создании виртуальной машины](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create) в личном кабинете включена опция **Использовать конфигурационный диск** или в OpenStack CLI задействован параметр `--use-config-drive`, то максимальное количество дисков — 25 штук. Используйте конфигурационный диск в сетях без [DHCP-сервера](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-network-addressing).

Если опция **Использовать конфигурационный диск** отключена или параметр `--use-config-drive` не задействован, то максимальное количество дисков — 26 штук</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска HDD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 ТБ через личный кабинет

100 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5 ТБ через личный кабинет

100 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска High-IOPS SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск, созданный с превышением лимита (10 ТБ), ничем не отличается по производительности, но восстановление или миграция такого диска займут значительное время и будут сопряжены с рисками. Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска High-IOPS HA SSD</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск, созданный с превышением лимита (10 ТБ), ничем не отличается по производительности, но восстановление или миграция такого диска займут значительное время и будут сопряжены с рисками. Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного диска Low Latency NVMe</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ через личный кабинет

10 ТБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит (10 ТБ) можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

В некоторых сервисах VK Cloud на размер дисков могут быть установлены собственные ограничения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного образа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 ГБ через личный кабинет.

 500 ГБ при помощи OpenStack CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит является жестким для сервиса Glance.

Если вам необходимо загрузить образ большего размера, воспользуйтесь [инструкцией](/ru/storage/s3/how-to-guides/load-large-image)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общий объем образов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общее количество снимков дисков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Лимит можно превысить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/ru/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Файловые хранилища {params[number=1.7;position=prefix;anchor=include-quotasandlimits-fs]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 22.2222%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1111%;">
<col style="width: 11.1112%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Файловые хранилища NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем всех файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем снимков файловых хранилищ в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Размер снимков файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей файловых хранилищ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети файловых хранилищ NFS/CIFS**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Размер одного файлового хранилища</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Квота на количество сетей файловых хранилищ (**Сети файловых хранилищ NFS/CIFS**) является квотой для внутреннего использования.

## Managed Containers (контейнеры Kubernetes) {params[number=1.8;position=prefix;anchor=quotasandlimits-k8s]}



<!-- Контейнеры Kubernetes -->


### Ресурсы контейнеров для одного проекта {params[number=1.8.1;position=prefix;anchor=quotasandlimits-k8s-one-project]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество кластеров Kubernetes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes кластера**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество [узлов](../../../../kubernetes/k8s/concepts/architecture#k8s-architecture-topology)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes ноды**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп worker-узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes нод-группы**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество vCPU всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes vCPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 40 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем оперативной памяти всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes RAM**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 100 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество дисков всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes диски**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем дисков всех узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Kubernetes размер дисков**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
</tr>
</tbody>
</table>

### Лимиты без квот {params[number=1.8.2;position=prefix;anchor=include-quotasandlimits-k8s-no-quotas-limits]}

Помимо указанных выше квот, использование сервиса Managed Containers также ограничивается определенными техническими лимитами.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 60%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Длина имени кластера Kubernetes и группы узлов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">24 символа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество узлов в группе</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество master-узлов в кластере</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1, 3 или 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество узлов в одной [зоне доступности](../../../../start/concepts/architecture#architecture-az)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">200 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество групп узлов в кластере</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество [подов](../../../../kubernetes/k8s/reference/pods#k8s-pods) у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество подов у узла</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">110 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество сервисов у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество пространств имен у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">5000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество объектов у кластера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100000 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем базы [etcd](https://etcd.io/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">6 ГБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем ресурсов одного типа</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">800 МБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Нежесткие лимиты можно превысить без согласования с менеджером. Рекомендации по этим и другим параметрам в [официальной документации Kubernetes](https://kubernetes.io/docs/setup/best-practices/cluster-large/). Лимит на количество узлов в группе узлов не обусловлен требованиями Kubernetes, ограничение вводится на уровне VK Cloud.

<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


## Сети {params[number=1.9;position=prefix;anchor=quotasandlimits-nets]}

Лимиты в этом разделе обусловлены требованиями эксплуатации, они применяются для обеспечения стабильной работы сетей. Не рекомендуется запрашивать через менеджера квоты, превышающие соответствующие лимиты.



<!-- Контейнеры Kubernetes -->


<!--Сети-->


Лимиты в этом разделе обусловлены требованиями эксплуатации, они применяются для обеспечения стабильной работы сетей. Не рекомендуется запрашивать через менеджера квоты, превышающие соответствующие лимиты.

### Сети, подсети и IP-адреса {params[number=1.9.1;position=prefix;anchor=quotasandlimits-nets-subnets-ips]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество подсетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Подсети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Floating IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **IP-адреса Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Anycast IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `anycastip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество сетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Сети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `network`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество подсетей в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Подсети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `subnet`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество Floating IP-адресов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **IP-адреса Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `floatingip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Даже если квота на общее количество подсетей в проекте была увеличена, не рекомендуется создавать более 20 подсетей в одной сети.


### Балансировщики {params[number=1.9.2;position=prefix;anchor=quotasandlimits-nets-balancers]}

<tabs>
<tablist>
<tab>Octavia</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
<col style="width: 12.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество балансировщиков нагрузки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Балансировщики Octavia**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `load_balancers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил балансировки на один балансировщик</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт. через ЛК, 30 шт. через CLI</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

Вы можете превысить лимит на количество правил балансировки на один балансировщик (10 шт.) без согласования с менеджером. Для этого создайте правила при помощи OpenStack CLI. Для стабильной работы не рекомендуется использовать более 30 правил на один балансировщик.

Квота **Балансировщики Neutron**, которая отображается в личном кабинете, не используется.


### Другие параметры {params[number=1.9.3;position=prefix;anchor=quotasandlimits-nets-other]}

<tabs>
<tablist>
<tab>Sprut</tab>
<tab>Neutron</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество продвинутых маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Группы безопасности Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Правила безопасности Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов с адресами во внешней сети в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты во внешней сети Sprut**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 27.2727%;">
<col style="width: 18.1818%;">
<col style="width: 18.1818%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.0909%;">
<col style="width: 9.091%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота в ЛК</th>
<th class="tableblock halign-left valign-top"> Квота в CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество продвинутых маршрутизаторов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Маршрутизаторы Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dc_router`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 3 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество групп безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Группы безопасности Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 20 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество правил безопасности в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Правила безопасности Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `security_group_rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 120 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 75 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 500 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество портов Neutron с адресами во внешней сети в проекте</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Порты во внешней сети Neutron**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `external_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 6 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>

<!--Cloud Backup-->


<!--S3-->


## Cloud Backup {params[number=1.10;position=prefix;anchor=quotasandlimits-backup]}



<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Квота из CLI</th>
<th class="tableblock halign-left valign-top"> Базовый уровень</th>
<th class="tableblock halign-left valign-top"> Повышенный уровень</th>
<th class="tableblock halign-left valign-top"> Лимит</th>
<th class="tableblock halign-left valign-top"> Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество резервных копий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 10 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Количество снимков</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 0 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 5 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Размер одной резервной копии</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 320 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Общий объем образов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 ТБ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

Лимит на размер резервной копии (320 ТБ) обусловлен лимитом на размер файла в сервисе VK Object Storage, этот сервис используется для хранения резервных копий. Этот лимит можно увеличить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).

<!--S3-->

## VK Object Storage {params[number=1.11;position=prefix;anchor=quotasandlimits-s3]}



<!-- Контейнеры Kubernetes -->


<!--Сети-->




<!--Cloud Backup-->


<!--S3-->


Для сервиса VK Object Storage квоты не предусмотрены. Использование этих сервисов ограничивается только техническими лимитами.


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 10%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Лимит</th>
<th class="tableblock halign-left valign-top">Комментарий</th>
<th class="tableblock halign-left valign-top">Жесткий</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество аккаунтов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество бакетов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество объектов в бакете</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного файла</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">32 ГБ для обычного файла, 320 ТБ для составной загрузки</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер одного бакета</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: обычные запросы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">1000 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено, максимальное известное значение среди всех проектов: 9000 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рейт-лимит: запросы на листинг</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">250 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">не ограничено, максимальное известное значение среди всех проектов: 500 запросов/с</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество lifecycle-правил</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">50 шт.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Рейт-лимиты можно увеличить, обратившись к менеджеру по электронной почте [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
