# Не получается удалить бакет {params[number=1;position=prefix;anchor=s3-bucket-delete-problem]}

Не получается удалить бакет в личном кабинете или с помощью AWS CLI.

Проблема может возникать, если бакет содержит объекты.


<warn>


Бакет с классом хранения `Backup` удалить нельзя, но через сервис Cloud Backup можно [удалить содержащиеся в бакете объекты](../../../backups/instructions/manage-backup-copy#backup-copy-delete).

</warn>

### Решение {params[anchor=s3-bucket-delete-problem-resolve]}

1. [Убедитесь](../../instructions/objects/object-lock#s3-instructions-object-lock), что отключена блокировка удаления объектов.
1. [Удалите все объекты](../../instructions/objects/manage-object#s3-instructions-manage-object-delete) из бакета.
1. [Удалите незавершенные составные загрузки](../../instructions/objects/manage-object#s3-instructions-manage-object-parts-delete) из бакета, если они есть.
1. [Удалите](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete) бакет.