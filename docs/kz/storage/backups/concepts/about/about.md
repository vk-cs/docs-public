# Резервті көшіру қызметі туралы {params[number=1;position=prefix;anchor=backup-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Backup бұлттық ресурстардың резервтік көшірмелерін жасауға және оларды жасалған көшірмелерден қалпына келтіруге мүмкіндік береді. Резервтік көшіру мыналар үшін қолжетімді:

- виртуалды машиналар (ВМ);
- аналитикалық деректер қорларының инстанстары;
- деректер қорларының инстанстары.

Резервтік көшірмелерді мына тәсілдермен жасауға болады:

- [қолмен](../../instructions/create-backup-copy#backup-copy-create), мысалы, деректерді жоғалту қаупі бар операциялардың алдында;
- [автоматты түрде](../../instructions/create-backup-plan#backup-plan-create) алдын ала баптастырылған кесте бойынша.

   Кесте бойынша көшіру үшін мынадай сақтау стратегиялары қолжетімді: [толық көшірмелер санын шектеу](../forward-incremental#backup-forward-incremental) немесе [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son, «ата-әке-бала»).

Қолмен және автоматты көшірмелердің айырмашылықтары мен сақтау стратегияларын салыстыру туралы толығырақ [Сервис архитектурасы](../architecture#backup-architecture-manual-auto) бөлімінде.

ВМ резервтік көшірмелерін жоюдан қорғау үшін [блоктауды](../blocked-backup#backup-blocked) баптаңыз. Жоюдан блоктау GFS сақтау стратегиясымен үйлеспейді.

PostgreSQL СУБД үшін сондай-ақ үздіксіз мұрағаттау және уақыттың белгілі бір сәтіне қалпына келтіру механизмі ([Point-in-Time Recovery, PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr)) қолдау көрсетіледі.

Операциялардың бір бөлігін автоматтандыру үшін Terraform пайдалануға болады. Толығырақ [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/backup_plan.md).

## Әрі қарай не істеу керек {params[number=1.1;position=prefix;anchor=backup-about-next-steps]}

- [Сервис архитектурасымен танысыңыз](../architecture#backup-architecture).
- [Резервтік көшірмені қолмен жасаңыз](../../instructions/create-backup-copy#backup-copy-create).
- [Резервтік көшіру жоспарын жасаңыз](../../instructions/create-backup-plan#backup-plan-create).
- [Резервтік көшіруді баптау жөніндегі ұсынымдарды зерттеңіз](../best-practices#backup-best-practices).
- [Сервис квоталары мен лимиттері туралы біліңіз](../quotasandlimits#backup-concepts-quotasandlimits).
- [Сервистің қалай тарификацияланатынын біліңіз](../../tariffication#backup-backup-cost).
