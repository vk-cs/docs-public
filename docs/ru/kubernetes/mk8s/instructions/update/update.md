# Обновление кластера {params[number=1;position=prefix;anchor=mk8s-update]}

Если кластер использует не самую актуальную версию Kubernetes из [поддерживаемых](../../concepts/versions/version-support#mk8s-version-support), то его можно обновить. При этом будет также [обновлена](../../concepts/update#mk8s-update) часть его компонентов.

<warn>


- Если [обновляемый вместе с кластером](../../concepts/update#mk8s-update) компонент был удален, он восстановится при обновлении кластера.

- При обновлении кластера текущий [Corefile](https://coredns.io/2017/07/23/corefile-explained/) CoreDNS перезаписывается на новый с настройками по умолчанию.

  Если Corefile был изменен (в том числе по обращению в {ifndef(v1-cloud)}[техническую поддержку](/ru/contacts)), создайте его резервную копию перед обновлением кластера.
{/ifndef}

</warn>

При обновлении нельзя понизить версию Kubernetes.

Аддоны не обновляются вместе с кластером. При необходимости [обновите аддоны самостоятельно](../addons/manage-addons#mk8s-manage-addons-update) после завершения обновления кластера.

## Перед обновлением {params[number=1.1;position=prefix;anchor=mk8s-update-prepare]}

1. Ознакомьтесь с [особенностями обновления кластера](../../concepts/update#mk8s-update).
1. Выполните резервное копирование кластера, который планируете обновить, например, с помощью [аддона Velero](../../how-to-guides/managed-velero/managed-velero-backup#mk8s-velero-backup-managed).
1. Разверните из резервной копии такой же кластер, как и тот, который планируется обновить. Выполните для него обновление и проверьте, что все данные и приложения кластера остаются доступны, приложения ведут себя так, как ожидается.
1. В кластере, который вы планируете обновить, обеспечьте [запас узлов](../../concepts/update#mk8s-update-unavailable-nodes), на которые Managed Containers сможет перераспределить нагрузку на время обновления. Иначе для приложений, расположенных на обновляемых узлах, не будет доступных ресурсов.
1. [Настройте порог](../manage-node-group#mk8s-manage-node-group-configure-node-update) количества недоступных worker-узлов в группах.

## 1. Выполните обновление {params[number=1.2;position=prefix;anchor=mk8s-update-update]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Нажмите ![](../../../../assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Обновить версию**.
1. В появившемся окне выберите нужную версию.
1. Ознакомьтесь с изменениями в версии.
1. Нажмите кнопку **Изменить версию**.

</tabpanel>
</tabs>

## 2. (Опционально) Перенастройте IP-адреса узлов для файловых хранилищ {params[number=1.3;position=prefix;anchor=mk8s-update-reconfiguration-ip]}

После обновления кластера IP-адреса его узлов изменяются, что может привести к проблемам с доступом к [файловым хранилищам](../../../../computing/iaas/concepts/data-storage/file-share#iaas-file-share), если вы их использовали.

Чтобы это исправить: 

1. Узнайте новые IP-адреса узлов. Они доступны в [личном кабинете](https://msk.cloud.vk.ru/app/) VK Cloud в разделе **Облачные вычисления → Виртуальные машины** в блоке **Инстансы Kubernetes**.
1. [Добавьте](../../../../computing/iaas/instructions/fs-manage/fs-access-rules#iaas-fs-access-rules-adding) эти IP-адреса в правила доступа к файловому хранилищу.
