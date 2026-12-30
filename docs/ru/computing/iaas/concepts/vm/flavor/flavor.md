# Шаблоны конфигурации ВМ {params[number=1;position=prefix;anchor=iaas-flavor]}

В VK Cloud количество процессоров и объем оперативной памяти ВМ задаются с помощью шаблонов конфигурации.

## Категории виртуальных машин {params[number=1.1;position=prefix;anchor=iaas-flavor-vm-categories]}

В личном кабинете шаблоны ВМ сгруппированы по категориям:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Категория</th>
<th class="tableblock halign-left valign-top">Описание</th>
<th class="tableblock halign-left valign-top">Условие отображения</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake (Intel Xeon Gen 2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ на серверах с CPU Intel Cascade Lake</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступны по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake (Intel Xeon Gen 3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ на серверах с CPU Intel Ice Lake</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступны по умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архивные типы ВМ (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Старые шаблоны конфигурации ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">При фильтрации по умолчанию не отображаются</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Высокопроизводительные CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ на [серверах](../../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) с увеличенной тактовой частотой CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отображаются при заказе соответствующих типов ВМ через [техническую поддержку](/ru/contacts)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Виртуальные машины с GPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с выделенным [графическим ускорителем](../../../../../computing/gpu/concepts/about#gpu-about)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отображаются при заказе соответствующих типов ВМ через сервис [Cloud GPU](https://cloud.vk.ru/cloud-gpu/)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Виртуальные машины с vGPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с [графическим ускорителем](../../../../../computing/gpu/concepts/about#gpu-about) на базе [технологии vGPU](../../../../../computing/gpu/concepts/vgpu#gpu-vgpu)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отображаются при заказе соответствующих типов ВМ через сервис [Cloud GPU](https://cloud.vk.ru/cloud-gpu/)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с локальными дисками</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с возможностью использования локальных дисков гипервизора</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отображаются при заказе соответствующих типов ВМ через [техническую поддержку](/ru/contacts)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ на выделенных серверах</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ на гипервизорах, выделенных под нужды одного клиента</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отображаются при заказе соответствующих типов ВМ через вашего менеджера</p></td>
</tr>
</tbody>
</table>

По умолчанию отображаются только актуальные шаблоны конфигурации: на серверах с CPU Intel Cascade Lake и Intel Ice Lake, а также ВМ с подключенной графической картой, на высокопроизводительных или выделенных серверах, если они были добавлены в проект.

Чтобы добавить в список индивидуальные конфигурации ВМ, включая ВМ с объемом ресурсов более 16 vCPU и 64 ГБ RAM, обратитесь в [техническую поддержку](/ru/contacts).

Старые шаблоны конфигурации ВМ доступны при выборе категории **Архивные (legacy) типы ВМ**. Сервер для создания ВМ старой конфигурации выбирается случайным образом: Intel Cascade Lake или Intel Ice Lake. В случае недоступности сервера (например, при профилактических работах) эти ВМ могут переехать на сервер другого поколения.

<details>
<summary>Архивные типы ВМ</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название</th>
<th class="tableblock halign-left valign-top">Параметры конфигурации</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Basic</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До 2 vCPU <br/> До 4 ГБ RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Базовые конфигурации для создания ВМ с невысокой производительностью</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От 2 до 4 vCPU <br/> От 4 ГБ до 16 ГБ RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурации с увеличенным количеством CPU и объемом RAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Advanced</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От 8 до 16 vCPU <br/> От 16 ГБ до 64 ГБ RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурации для создания высокопроизводительных ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Heavy</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">От 16 vCPU <br/> От 64 ГБ RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Индивидуальные конфигурации для создания высокопроизводительных ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Custom</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не ограничено</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Индивидуальные конфигурации</p></td>
</tr>
</tbody>
</table>
</details>

Для создания дополнительных шаблонов ВМ (например, с большим объемом ресурсов) обратитесь в [техническую поддержку](/ru/contacts). Стоимость ВМ в этом случае рассчитывается индивидуально для каждого запроса.

<info>


Количество и тип CPU, а также объем RAM уже созданной виртуальной машины можно изменить через смену шаблона ВМ. Этот процесс потребует перезагрузки ВМ.

</info>

## Название шаблонов конфигурации ВМ {params[number=1.2;position=prefix;anchor=iaas-flavor-vm-names]}

Структура названия шаблона конфигурации различается в зависимости от категории ВМ, но имеет общий вид:

```plaintext
<КАТЕГОРИЯ_ВМ>-<ЧИСЛО_CPU>-<ОБЪЕМ_RAM>-...
```

Если есть дополнительные параметры, специфичные для определенных категорий ВМ, то они указываются в конце.

Примеры:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название шаблона ВМ</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">STD2-2-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с процессором Intel Cascade Lake, 2 vCPU и 4 ГБ оперативной памяти</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">STD3-4-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с процессором Intel Ice Lake, 4 vCPU и 8 ГБ оперативной памяти</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU1A-32-96-A100-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ с процессором AMD EPYC 7662 и одной подключенной графической картой Nvidia Tesla A10040GB</p></td>
</tr>
</tbody>
</table>

## Прерываемые ВМ {params[number=1.3;position=prefix;anchor=iaas-flavor-preemptible]}

Прерываемая ВМ — виртуальная машина с меньшей стоимостью, которая может быть остановлена со стороны VK Cloud в любой момент. Максимальный срок работы прерываемой ВМ — 24 часа, после чего она выключается. Такие ВМ подходят для задач, которые допускают остановку и ручной перезапуск: CI/CD, пакетная обработка данных, обучение моделей с сохранением промежуточных состояний, среды разработки и тестирования, фоновые задачи, которые можно масштабировать. Так как остановка ВМ может произойти в любой момент, рекомендуется регулярно выгружать результаты работы в другие системы хранения, например [файловое хранилище](../../data-storage/file-share#iaas-file-share) или [VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about).

Не рекомендуется использовать прерываемые ВМ для сервисов, которым нужна постоянная доступность: базы данных, критичные бизнес-системы. [Соглашение об уровне обслуживания (SLA)](/ru/start/legal/offer/service-level-agreement) на прерываемые ВМ не распространяется.

Режим прерывамой ВМ выбирается при ее [создании](../../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create), после чего ее нельзя сделать обычной, и наоборот, обычную ВМ нельзя сделать прерываемой. [Шаблоны конфигурации](#iaas-flavor-vm-categories) с локальными дисками и GPU не поддерживают работу в режиме прерываемой ВМ.

В случайный момент времени или по истечении 24 часов прерываемая ВМ выключается. Сначала выполняется попытка завершить работу операционной системы (graceful shutdown). Если попытка неуспешна, ВМ выключается принудительно (power off). Данные на дисках, сетевые порты, IP-адреса и MAC-адреса сохраняются.

Автоматического перезапуска нет, как и уведомления об остановке. Для продолжения работы ВМ необходимо [запустить](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) самостоятельно. При этом повторный запуск не гарантирован: если в облаке нет свободных ресурсов, попытка запуска завершится ошибкой.

Также для прерываемой ВМ:

- Недоступно резервное копирование с помощью сервиса Cloud Backup.
- Доступные операции ограничены запуском, остановкой, перезагрузкой, удалением, а также подключением и отключением дисков и сетевых интерфейсов.

Для [тарификации](../../../../../computing/iaas/tariffication#iaas-tariffication-preemptible) прерываемых ВМ действуют собственные правила.
