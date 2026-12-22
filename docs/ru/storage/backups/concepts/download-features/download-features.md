# Перенос резервных копий дисков ВМ вне VK Cloud {params[number=1;position=prefix;anchor=backup-download-features]}

Файлы резервных копий дисков ВМ из Cloud Backup можно скачать и сохранить вне платформы VK Cloud. Это может быть полезно, если правила вашей компании требуют хранения данных вне сервиса, или если вы планируете восстановить их на другой платформе.

Скачать файлы копии можно двумя способами:

- [через личный кабинет](../../instructions/download-backup/download-backup-lk#backup-download-lk);
- [через OpenStack CLI и API](../../instructions/download-backup/download-backup-cli-api#backup-download-cli-api).

Каждый запуск резервного копирования ВМ создает точку восстановления (checkpoint). В ней хранится по одной резервной копии на каждый диск ВМ. Если у ВМ несколько дисков, у каждого диска своя копия и своя цепочка копий, а каждый диск собирается в отдельный RAW-файл.

<err>


Не удаляйте резервные копии из Cloud Backup после скачивания.

Сервис VK Object Storage, в котором хранятся резервные копии, обеспечивает [двойную репликацию данных](../../../../start/concepts/architecture#architecture-fault-tolerance). Это гарантирует их сохранность даже в случае критических сбоев в работе инфраструктуры. Используйте скачанные файлы как дополнительную страховку, но не рассматривайте их как полную замену сервису Cloud Backup.

</err>

## Из чего состоит резервная копия {params[number=1.1;position=prefix;anchor=backup-download-features-content]}

Каждая резервная копия диска — это объекты в системном [бакете](../../../../storage/s3/concepts/about#s3-concepts-about-bucket) `volumebackups-<ID_ПРОЕКТА>` с префиксом `<ID_КОПИИ>/`. Копия состоит из пяти файлов. Для сборки диска используются все пять:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Файл</th>
<th class="tableblock halign-left valign-top"> Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Данные диска: сегменты до 16 МБ, каждый из которых сжат алгоритмом LZ4. Если сжатие не уменьшает размер, сегмент хранится как есть</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `object_segments`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Карта, которая описывает, где каждый сжатый сегмент лежит в `content` (`object_offset`, `object_length`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volume_segments`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Карта, которая описывает, куда на диск записать разжатый сегмент (`volume_offset`, `volume_length`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `sha_list`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Контрольные суммы SHA-256 блоков по 64 КБ для всего диска. Используются для инкрементальных копий и проверки сборки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `volume_metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Свойства диска и копии: размер, ID</p></td>
</tr>
</tbody>
</table>

Резервные копии бывают двух типов:

- Полная копия содержит все данные диска, для сборки достаточно ее пяти файлов.
- Инкрементальная копия содержит только участки диска, измененные с момента предыдущей копии: ее файлы `object_segments` и `volume_segments` описывают эти участки. Для сборки диска нужна вся цепочка: базовая полная копия и все инкрементальные копии после нее до нужной даты включительно. Без любой копии цепочки диск собрать нельзя.

Наличие инкрементальных копий зависит от [настроек плана резервного копирования](../../instructions/create-backup-plan#backup-plan-create). [Ручные копии](../../instructions/create-backup-copy#backup-copy-create) всегда полные.

## Сохранность копий в хранилище {params[number=1.2;position=prefix;anchor=backup-download-features-lost]}

Копии хранятся в двух разных [центрах обработки данных (ЦОД)](../../../../computing/iaas/concepts/avail-zone#iaas-avail-zone), поэтому для утраты данных копии в хранилище VK Cloud оба ЦОД должны одновременно выйти из строя. Если это произошло, восстановление зависит от того, сохранена ли запись о копии в Cloud Backup:

- Запись о копии в сервисе сохранена, и у вас есть скачанные файлы. Пока запись о копии и ее метаданные не удалены, специалисты технической поддержки могут вернуть файлы в системный бакет, после чего копия восстанавливается штатно, вместе с параметрами ВМ и сетями. Для этого обратитесь в [техническую поддержку](/ru/contacts).
- Копия удалена и в сервисе, и в хранилище (например, вы удалили ее сами после скачивания). Восстановить ВМ вместе с параметрами и сетями из скачанных файлов нельзя.

## Ограничения {params[number=1.3;position=prefix;anchor=backup-download-features-limits]}

- Сборка диска из резервной копии и развертывание вне облака — ручная процедура, которая выполняется вами самостоятельно вне VK Cloud.
- Параметры ВМ (например, шаблон конфигурации, сети, ключи) в файлах копии не хранятся. При развертывании вне VK Cloud опишите их заново.
- Загрузка скачанных файлов обратно в хранилище не создает запись о копии в сервисе: в личном кабинете она не появится, и восстановить ВМ из такой копии будет нельзя.