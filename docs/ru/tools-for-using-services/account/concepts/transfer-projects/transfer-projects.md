# Передача ресурсов между проектами {params[number=1;position=prefix;anchor=project-concepts-object-transfer]}

Вы можете [переносить диски](/ru/computing/iaas/instructions/volumes/volumes-transfer#iaas-volumes-transfer) из проекта в проект. Это позволяет переносить между проектами виртуальные машины.

Перенос дисков возможен только в рамках одного региона. Если проекты находятся в разных регионах, [выгрузите](/ru/computing/iaas/instructions/images/images-manage#iaas-images-manage-export) локально образ диска и [загрузите](/ru/computing/iaas/instructions/images/images-manage#iaas-images-manage-import) его в новый проект.

Перенос [ресурсов](../resources#tools-account-concepts-resources) PaaS-сервисов между проектами не поддерживается. Например, виртуальная машина, на которой была развернута база данных, может быть перенесена в другой проект только как обычная виртуальная машина. Перенести такую виртуальную машину как инстанс базы данных или создать инстанс базы данных с диском, перенесенным из другого проекта, невозможно.

По обращению в [техническую поддержку](/ru/contacts) возможен перенос ресурсов:

- Floating IP-адресов;
- адреса [внешней сети](/ru/networks/vnet/concepts/net-types#vnet-net-types-external-net).