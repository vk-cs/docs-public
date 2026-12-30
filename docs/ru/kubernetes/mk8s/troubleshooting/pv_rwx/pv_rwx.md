# Не работает режим RWX {params[number=1;position=prefix;anchor=mk8s-pv-rwx]}

Режим доступа к тому ReadWriteMany (RWX) не работает: у узлов кластера нет доступа к диску.

Это может быть связано с теми, что в Managed Containers доступ к PVC в режиме RWX не реализован.

### Решение {params[anchor=mk8s-pv-rwx-solution]}

Чтобы организовать общий доступ к данным из нескольких подов на разных узлах, разверните [NFS-сервер](../../../../computing/iaas/instructions/fs-manage#iaas-fs-manage) на отдельной виртуальной машине.