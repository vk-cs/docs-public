# Типы хранилищ данных {params[number=1;position=prefix;anchor=iaas-concepts-storage-types]}

VK Cloud поддерживает следующие типы хранилищ:

- _Блочное (block-based)_. Хранит данные в виде логических блоков, аналогично жестким дискам. Блочное хранилище подходит для хранения данных ВМ и контейнеров, а также снимков дисков. В VK Cloud тип представлен подключаемыми к ВМ дисками и [дисками в кластерах Kubernetes](../../../../../kubernetes/k8s/concepts/storage#k8s-storage).

  Блочные диски в VK Cloud могут быть сетевыми и локальными, различаться надежностью хранения, количеством копий реплицируемых данных и параметрами [производительности](../../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla). Подробнее — в разделе о [дисках блочного хранения](../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types).

- _Объектное (object-based)_. Хранит данные в виде независимых объектов с метаданными. Подходит для хранения данных большого объема (резервные копии, BigData, большие медиафайлы и т.п.), к которым не нужно часто обращаться. В VK Cloud тип представлен хранилищем [VK Object Storage](../../../../../storage/s3#s3-main) с поддержкой S3 API.
- _Файловое (file-based)_. Виртуальная файловая система, которую можно подключить к нескольким виртуальным машинам. Реализует централизованный обмен файлами между клиентами, находящимися внутри приватной сети облака. Подходит для регулярных задач, требующих минимальной задержки при обращении к данным. Подробнее — в разделе о [файловом хранилище](../../../../../computing/iaas/concepts/data-storage/file-share#iaas-file-share).

У каждого из типов хранилищ есть свои преимущества и недостатки. Выбор типа зависит от потребностей приложения, а также требований к производительности, масштабируемости и управлению данными.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 10%;">
<col style="width: 30%;">
<col style="width: 30%;">
<col style="width: 30%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Интерфейс</th>
<th class="tableblock halign-left valign-top">Преимущества</th>
<th class="tableblock halign-left valign-top">Особенности</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Блочное</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоставляет интерфейс для чтения и записи блоков данных.

Замена для Amazon EBS, Google Persistent Disk, Microsoft Azure Managed Disks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Высокая производительность для операций ввода-вывода.

Простота интеграции с виртуальными машинами и контейнерами</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Низкая масштабируемость.

Для доступа к данным требуется подключить хранилище к ВМ или контейнеру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объектное</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоставляет интерфейс для доступа и управления объектами.

Замена для Amazon S3, Google Object Storage, Microsoft Azure Blob Storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Низкая стоимость.

Бесконечная масштабируемость и высокая доступность.

Простота интеграции с приложениями</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Относительно низкая производительность. Менее других типов подходит для работы с частыми изменениями данных.

Требует поддержки протокола S3 со стороны приложения.

Относительно высокая стоимость трафика для подключения к S3</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файловое</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоставляет интерфейс для работы с файлами, по аналогии с файловыми системами. Оптимизировано для работы с файлами по протоколу NFS, SMB или CIFS.

Замена для Amazon EFS, Google Cloud Filestore, Microsoft Azure Files</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Привычный для пользователей интерфейс работы с файлами.

Поддержка сложной иерархии директорий.

Возможность быстрого доступа и изменения данных.

Интеграция с широким спектром приложений</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Более сложная настройка и администрирование по сравнению с другими типами.

Подключается в рамках только одной зоны доступности. Репликация в другие зоны доступности не предусмотрена</p></td>
</tr>
</tbody>
</table>
