# Қауіпсіздік тобын жою мүмкін емес {params[number=1;position=prefix;anchor=vnet-secgroups-delete-problem]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Қауіпсіздік тобын жою кезінде қате пайда болады:

```text
Failed to delete group with name or ID 'f4ad1825-XXXX-XXXX-XXXX': ConflictException: 409:
Client Error for url: https://infra.mail.ru:9696/v2.0/security-groups/f4ad1825-XXXX-XXXX-XXXX,
Security Group f4ad1825-XXXX-XXXX-XXXX in use.
1 of 1 groups failed to delete.
```

Мәселе қауіпсіздік тобы пайдаланылып, порттарға байланып тұрған кезде туындайды.

### Шешім {params[anchor=vnet-secgroups-delete-problem-resolve]}

1. OpenStack клиенті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) көз жеткізіңіз және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. Қосымша `neutron` пакеті [орнатылғанына](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) көз жеткізіңіз.
1. Қауіпсіздік тобымен байланысты порт идентификаторларының тізімін алыңыз:

   ```console
   neutron port-list -c id -c name -c security_groups | grep <ID_ГРУППЫ_БЕЗОПАСНОСТИ> | awk '{print $2}'
   ```
   Мұнда `<ID_ГРУППЫ_БЕЗОПАСНОСТИ>` — [жою мүмкін болмаған қауіпсіздік тобының идентификаторы](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-view).

1. Қауіпсіздік тобын әрбір порттан ажыратыңыз:

   ```console
   openstack port unset --security-group <ID_ГРУППЫ_БЕЗОПАСНОСТИ> <ID_ПОРТА>
   ```
   Мұнда:

   * `<ID_ГРУППЫ_БЕЗОПАСНОСТИ>` — жою мүмкін болмаған қауіпсіздік тобының идентификаторы.
   * `<ID_ПОРТА>` — бұрын алынған тізімдегі порт идентификаторы.

1. Қауіпсіздік тобын жойыңыз:

   ```console
   openstack security group delete <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
   ```

1. Егер мәселе сақталса, [техникалық қолдау қызметіне хабарласыңыз](/kz/contacts). 
