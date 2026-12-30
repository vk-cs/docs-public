# Мониторинг {params[number=1;position=prefix;anchor=bare-metal-monitoring]}

При [установке](../instructions/os-setup#bare-metal-os-setup) ОС, а также при [заказе](../instructions/manage-service#bare-metal-manage-service-order) нового сервера доступна опция **Включить мониторинг**. С ее помощью устанавливается агент мониторинга telegraf.

<info>


Агент мониторинга доступен только при установке ОС из образов VK Cloud.

</info>

Агент собирает метрики сервера Bare Metal и передает их в сервис [Cloud Monitoring](../../../monitoring-services/monitoring#monitoring). Это позволяет отслеживать загрузку процессора, использование памяти и дискового пространства, нагрузку сети и другие показатели.

Вы можете [посмотреть](../instructions/manage-server#bare-metal-server-get-info) минимальный набор метрик сервера в его карточке в личном кабинете VK Cloud или [подготовить](../../../monitoring-services/monitoring/instructions/manage-dashboards/manage-charts#monitoring-create-custom-chart) собственный дашборд с графиками.

## Метрики сервера Bare Metal {params[number=1.1;position=prefix;anchor=bare-metal-monitoring-metrics]}

Агент собирает метрики операционной системы раз в 10 секунд и передает их в [пространство имен](../../../monitoring-services/monitoring/concepts/architecture#monitoring-namespace) `mcs/baremetal`.

[Метки](../../../monitoring-services/monitoring/concepts/architecture#monitoring-label) сервиса Bare Metal в Cloud Monitoring:

- `service_id` — имеет значение `BMaaS`.
- `group_id` — имеет значение `Server`.
- `stream_id` — идентификатор сервера, который можно [узнать](../instructions/manage-server#bare-metal-server-get-info) в карточке сервера.

### Процессор {params[number=1.1.1;position=prefix;anchor=bare-metal-monitoring-metrics-cpu]}

Все метрики отображают текущее значение суммарно по всем ядрам процессора.

Метка в Cloud Monitoring — `cpu=cpu-total`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля времени, в течение которого процессор обрабатывает пользовательские процессы.

Используется для оценки нагрузки, создаваемой пользовательскими приложениями.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля времени, в течение которого процессор обрабатывает системные процессы на уровне ядра ОС.

Позволяет обнаружить аномалии в работе системы, например частые системные вызовы или активную работу с диском и сетью.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля времени простоя процессора в ожидании завершения операций ввода-вывода.

Используется для выявления задержек в работе подсистемы хранения. Причины могут быть разными: накопитель не справляется с нагрузкой; процессы конкурируют за ввод-вывод; неправильно работает драйвер или низкоуровневое ПО, неисправна шина передачи данных или сам накопитель.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_irq`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля времени, в течение которого процессор обрабатывает аппаратные прерывания.

Позволяет выявить высокую нагрузку при обработке запросов от оборудования, например от сетевых адаптеров при интенсивном трафике.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_guest`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля времени, в течение которого процессор выполняет код гостевых ОС.

Позволяет оценить утилизацию ресурсов виртуальными машинами, если на сервере используется гипервизор.

Единицы измерения: %</p></td>
</tr>
</tbody>
</table>

### Память {params[number=1.1.2;position=prefix;anchor=bare-metal-monitoring-metrics-mem]}

Все метрики отображают текущее значение. Метки Cloud Monitoring не используются.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля используемой оперативной памяти от общего объема.

Используется для оценки потребления памяти.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем используемой оперативной памяти.

Используется для оценки потребления памяти в абсолютных значениях.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доля доступной памяти от общего объема.

Позволяет оценить доступный ресурс оперативной памяти для новых пользовательских приложений.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем памяти, доступный приложениям без обращения к файлу подкачки.

Позволяет оценить доступный ресурс оперативной памяти для новых пользовательских приложений в абсолютных значениях.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_cached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем памяти, занятой кешем файловой системы.

Позволяет оценить объем оперативной памяти, используемой ОС для ускорения работы с диском.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_dirty`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем данных в памяти в очереди на запись.

Позволяет выявить задержки в работе подсистемы хранения, если значение высокое или быстро растет одновременно с `cpu_usage_iowait`. Возможные причины описаны для метрики `cpu_usage_iowait`.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем памяти, которая никак не используется.

Позволяет отличить действительно свободную память от других типов.

Единицы измерения: байты</p></td>
</tr>
</tbody>
</table>

### Файловые системы {params[number=1.1.3;position=prefix;anchor=bare-metal-monitoring-metrics-fs]}

Собирается текущее значение для каждой файловой системы.

Метки Cloud Monitoring:
- `device` — имя устройства без префикса `/dev/`;
- `path` — точка монтирования;
- `fstype` — файловая система.

Служебные файловые системы `tmpfs`, `devtmpfs`, `devfs`, `iso9660`, `overlay`, `aufs`, `squashfs` не учитываются.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Заполнение файловой системы.

Используется для отслеживания утилизации места накопителей.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем свободного места в файловой системе.

Используется для оценки доступного ресурса накопителей в абсолютных значениях.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_inodes_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество свободных индексных дескрипторов (inodes) в файловой системе.

Позволяет обнаружить нехватку индексных дескрипторов (inodes) под хранение метаданных. Их количество ограничено и, при наличии множества мелких файлов, индексные дескрипторы могут закончиться раньше, чем место на диске, что приведет к невозможности создания новых объектов.

Единицы измерения: штуки</p></td>
</tr>
</tbody>
</table>

### Дисковый ввод-вывод {params[number=1.1.4;position=prefix;anchor=bare-metal-monitoring-metrics-diskio]}

Отдельное значение собирается для каждого диска. Все метрики отображают значение счетчика с момента загрузки ОС.

В Cloud Monitoring используется метка `name` — имя устройства без префикса `/dev/`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_reads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество выполненных операций чтения.

Используется для оценки интенсивности операций на чтение (IOPS).

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_writes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество выполненных операций записи.

Используется для оценки интенсивности операций на запись (IOPS).

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем прочитанных данных.

Используется для оценки скорости чтения с диска за счет сравнения промежуточных значений.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем записанных данных.

Используется для оценки скорости записи на диск за счет сравнения промежуточных значений.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общее время выполнения операций чтения.

Позволяет выявить рост задержки при чтении за счет сравнения промежуточных значений.

Единицы измерения: миллисекунды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общее время выполнения операций записи.

Позволяет выявить рост задержки при записи за счет сравнения промежуточных значений.

Единицы измерения: миллисекунды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время, в течение которого диск был занят операциями ввода-вывода.

Позволяет выявить рост общего времени на операции ввода-вывода за счет сравнения промежуточных значений.

Единицы измерения: миллисекунды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_weighted_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время занятости диска, взвешенное по числу запросов в очереди.

Позволяет выявить перегрузку диска: значение растет быстрее, чем `diskio_io_time`, если запросы выстраиваются в очередь.

Единицы измерения: миллисекунды</p></td>
</tr>
</tbody>
</table>

### Сеть {params[number=1.1.5;position=prefix;anchor=bare-metal-monitoring-metrics-net]}

Отдельное значение собирается для каждого сетевого интерфейса. Кроме `netstat_tcp_established`, все метрики отображают значение счетчика с момента загрузки ОС. Для `netstat_tcp_established` указывается текущее значение.

В Cloud Monitoring используется метка `interface` — имя сетевого интерфейса, которое используется на уровне ядра Linux.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем отправленных данных.

Используется для оценки исходящего трафика.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем полученных данных.

Используется для оценки входящего трафика.

Единицы измерения: байты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество отправленных пакетов.

Используется для оценки интенсивности исходящего трафика в пакетах.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество полученных пакетов.

Используется для оценки интенсивности входящего трафика в пакетах.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество ошибок при приеме пакетов.

Позволяет выявить проблемы с сетевым оборудованием или каналом связи за счет увеличения количества.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество ошибок при отправке пакетов.

Позволяет выявить проблемы с сетевым оборудованием или каналом связи за счет увеличения количества.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество отброшенных входящих пакетов.

Позволяет выявить перегрузку сетевого интерфейса или ОС.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество отброшенных исходящих пакетов.

Позволяет выявить перегрузку сетевого интерфейса или ОС.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`netstat_tcp_established`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество установленных TCP-соединений.

Используется для оценки количества активных подключений к серверу.

Единицы измерения: штуки</p></td>
</tr>
</tbody>
</table>

### GPU {params[number=1.1.6;position=prefix;anchor=bare-metal-monitoring-metrics-gpu]}

Для серверов с GPU собирается отдельное значение для каждого устройства. Все метрики отображают текущее значение, запрошенное с помощью утилиты `nvidia-smi`.

В Cloud Monitoring используется метки:

- `index` — порядковый номер GPU на сервере, начиная с `0`;
- `uuid` — уникальный идентификатор GPU;
- `name` — модель GPU.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузка вычислительных ядер GPU.

Используется для оценки нагрузки на GPU.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузка шины памяти GPU.

Позволяет выявить ограничение производительности из-за скорости доступа к VRAM.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем используемой памяти GPU.

Используется для отслеживания утилизации памяти VRAM.

Единицы измерения: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объем свободной памяти GPU.

Используется для отслеживания свободного ресурса VRAM.

Единицы измерения: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_total`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Общий объем памяти GPU.

Позволяет оценить общий объем VRAM и сопоставить его с показателями `nvidia_smi_memory_used` и `nvidia_smi_memory_free`.

Единицы измерения: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_temperature_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Температура GPU.

Используется для отслеживания температуры, чтобы предотвратить снижение частоты (throttling).

Единицы измерения: °C</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_power_draw`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Потребляемая GPU мощность.

Используется для оценки энергопотребления.

Единицы измерения: Вт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_graphics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Текущая частота графического процессора.

Позволяет отследить снижение частоты (throttling) при перегреве или ограничении мощности.

Единицы измерения: МГц</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Текущая частота памяти GPU.

Позволяет отследить снижение частоты памяти при перегреве или ограничении мощности.

Единицы измерения: МГц</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_fan_speed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Скорость вращения вентилятора GPU в процентах от максимальной.

Используется для проверки работы системы охлаждения.

Единицы измерения: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_gen_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Текущее поколение интерфейса PCIe, по которому подключен GPU.

Позволяет проанализировать производительность работы GPU с учетом поколения интерфейса.

Единицы измерения: номер поколения</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_width_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Текущее количество линий PCIe, по которым подключен GPU.

Позволяет проанализировать производительность работы GPU с учетом количества линий.

Единицы измерения: количество линий</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_retired_pages_double_bit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество страниц памяти GPU, отключенных из-за неисправимых ошибок ECC.

Позволяет выявить неисправность VRAM.

Единицы измерения: штуки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_remapped_rows_uncorrectable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество строк памяти GPU, переназначенных из-за неисправимых ошибок.

Позволяет выявить неисправность VRAM.

Единицы измерения: штуки</p></td>
</tr>
</tbody>
</table>

## Графики стандартного дашборда {params[number=1.2;position=prefix;anchor=bare-metal-monitoring-dashboard]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">График</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет оценить потребление памяти.

Метрики: `mem_used_percent`.

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current IOWait</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет выявить задержки в работе подсистемы хранения. Возможные причины описаны для метрики `cpu_usage_iowait`.

Метрики: `cpu_usage_iowait`.

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет оценить общую загрузку процессора.

Метрики: сумма `cpu_usage_user`, `cpu_usage_system`, `cpu_usage_iowait`, `cpu_usage_irq`, `cpu_usage_guest`.

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет отследить утилизацию места в файловой системе.

Метрики: `disk_used_percent` (максимальное значение среди всех файловых систем).

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет проследить, как во времени меняется нагрузка от приложений и ожидание ввода-вывода.

Метрики: `cpu_usage_user` (ряд **User**), `cpu_usage_iowait` (ряд **IO wait**).

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет проследить, как во времени меняется заполнение оперативной памяти.

Метрики: `mem_used_percent` (ряд **Used**).

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk IO</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет проследить, как во времени меняется скорость чтения и записи на диски.

Метрики: `diskio_read_bytes` (ряд **Reads**), `diskio_write_bytes` (ряд **Writes**), в виде скорости изменения (`rate`), суммарно по всем дискам.

Величина: байт/с</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет проследить, как во времени меняется заполнение каждой файловой системы.

Метрики: `disk_used_percent`, по одному ряду для каждой файловой системы.

Величина: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Позволяет проследить, как во времени меняется скорость отправки и получения данных по сети.

Метрики: `net_bytes_sent` (ряд **Sent**), `net_bytes_recv` (ряд **Received**), в виде скорости изменения (`rate`), суммарно по всем сетевым интерфейсам.

Величина: байт/с</p></td>
</tr>
</tbody>
</table>
