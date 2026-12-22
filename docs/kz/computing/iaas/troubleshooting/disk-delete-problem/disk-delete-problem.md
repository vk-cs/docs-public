# Дискіні жою мүмкін емес {params[number=1;position=prefix;anchor=iaas-disk-delete-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жеке кабинетте немесе OpenStack CLI көмегімен дискіні жою мүмкін емес.

Бұл диск виртуалды машинадан ажыратылмағанына немесе дискінің snapshot-тары жойылмағанына байланысты болуы мүмкін. 

### Шешім {params[anchor=iaas-disk-delete-problem-decision]}

1. Диск ВМ-нан [ажыратылғанына](../../instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) және оның snapshot-тары [жойылғанына](../../instructions/volumes/volumes-snapshots) көз жеткізіңіз.
1. Дискіні [жойып](../../instructions/volumes/volumes-manage) көріңіз.
1. Егер мәселе сақталса, [техникалық қолдауға хабарласыңыз](/kz/contacts).