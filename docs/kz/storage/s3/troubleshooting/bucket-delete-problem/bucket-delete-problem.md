# Бакетті өшіру мүмкін болмай тұр {params[number=1;position=prefix;anchor=s3-bucket-delete-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жеке кабинетте немесе AWS CLI көмегімен бакетті өшіру мүмкін болмай тұр.

Мәселе бакетте объектілер болған жағдайда орын алуы мүмкін.


<warn>


`Backup` сақтау класы бар бакетті өшіруге болмайды, бірақ Cloud Backup қызметі арқылы бакеттегі объектілерді [өшіруге болады](../../../backups/instructions/manage-backup-copy#backup-copy-delete).

</warn>

### Шешу {params[anchor=s3-bucket-delete-problem-resolve]}

1. [Көз жеткізіңіз](../../instructions/objects/object-lock#s3-instructions-object-lock), объектілерді өшіруді блоктау өшірілген.
1. Бакеттен [барлық объектілерді өшіріңіз](../../instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. Бакеттен [аяқталмаған құрама жүктеулерді өшіріңіз](../../instructions/objects/manage-object#s3-instructions-manage-object-parts-delete), болса.
1. Бакетті [өшіріңіз](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).