# Не получается удалить диск {params[number=1;position=prefix;anchor=iaas-disk-delete-problem]}

Не получается удалить диск в личном кабинете или с помощью OpenStack CLI.

Это может быть связано с тем, что диск не отключен от виртуальной машины или не удалены снимки диска. 

### Решение {params[anchor=iaas-disk-delete-problem-decision]}

1. Убедитесь, что диск [отключен](../../../../computing/iaas/instructions/volumes/volumes-connect#iaas-volumes-connect-dismount-disk) от ВМ и [удалены](../../../../computing/iaas/instructions/volumes/volumes-snapshots#iaas-volumes-snapshots) его снимки.
1. Попробуйте [удалить](../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage) диск.
1. Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts).