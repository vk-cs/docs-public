# Хранилище в кластере {params[number=1;position=prefix;anchor=mk8s-storage]}

Данные в кластере Kubernetes могут храниться несколькими способами: непосредственно в контейнере или на _томах_ (volumes). При хранении данных в контейнере возникают проблемы:

- При сбое или остановке контейнера данные теряются.
- Данные контейнера недоступны для других контейнеров, даже если все контейнеры находятся в одном [поде](../../reference/pods#mk8s-pods).

Чтобы решить эти проблемы, используются тома Kubernetes. Тома имеют разный жизненный цикл в зависимости от сценария использования:

- У _временных томов_ (ephemeral volume, EV) жизненный цикл совпадает с жизненным циклом пода. Когда под, использующий такой том, прекращает свое существование, том тоже удаляется. Временные тома могут использоваться только одним подом, поэтому объявление томов происходит непосредственно в манифесте пода.

- У _постоянных томов_ (persistent volume, PV) свой [жизненный цикл](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs), не зависящий от жизненного цикла пода. Благодаря разделению жизненных циклов такие тома можно переиспользовать позднее с другими подами. Для работы с постоянными томами поды и другие рабочие нагрузки используют Persistent Volume Claim (PVC).

В Managed Containers доступ к Persistent Volume Claim в режиме ReadWriteMany (RWX) не реализован. Это значит, что вы не можете одновременно записывать данные в один PV из нескольких подов на разных узлах.

Чтобы организовать общий доступ к данным из нескольких подов на разных узлах, [разверните NFS-сервер](../../../../computing/iaas/instructions/fs-manage#iaas-fs-manage) на отдельной виртуальной машине. NFS-сервер предоставляет общий доступ к данным по сети, позволяя нескольким подам одновременно читать и записывать данные в общий том.

Чтобы обеспечить работу с PV, в VK Cloud кластеры Kubernetes тесно интегрированы с платформой:

- Кластер [поддерживает](#mk8s-storage-supported-storage-types) хранилища, предоставляемые платформой VK Cloud. Поддержка блочных хранилищ реализована с помощью [Cinder CSI](#mk8s-storage-csi).
- В кластере доступны [преднастроенные классы хранения](#mk8s-storage-storage-classes) (storage class) для блочного хранилища, которые реализуют различные [политики освобождения постоянных томов](#mk8s-storage-reclaim-policies).

## Управление постоянными томами (PV) {params[number=1.1;position=prefix;anchor=mk8s-storage-pv-disks]}

В сервисе Managed Containers можно [управлять](../../instructions/manage-pvs#mk8s-manage-pvs) PV, созданными для кластеров Kubernetes. Такие PV находятся в [сервисном проекте](../cluster-generations#mk8s-cluster-generations-service-projects), которым управляет платформа VK Cloud. Чтобы при удалении или перемещении кластера не потерять доступ к данным, расположенным на таких PV, вы можете переместить их в свой проект из сервисного.

## Поддерживаемые типы хранилищ VK Cloud {params[number=1.2;position=prefix;anchor=mk8s-storage-supported-storage-types]}

- Блочные хранилища:

  - На базе [Ceph](https://ceph.io/en/). Для обеспечения отказоустойчивости и сохранности данных хранилище состоит из трех реплик, находящихся в разных серверных стойках. Хранилище использует SSD-диски.

  - На базе высокопроизводительных [NVMe](https://www.snia.org/education/what-is-nvme) SSD-дисков (High-IOPS SSD). Такое хранилище подключается по протоколу [iSCSI](https://www.snia.org/education/what-is-iscsi). Для обеспечения отказоусточивости и сохранности данных на уровне хранилища применяется аппаратный RAID-10.

- [Файловые хранилища](https://www.snia.org/education/what-is-nas), подключаемые по протоколам [NFS](https://www.ibm.com/docs/en/aix/7.1?topic=management-network-file-system) и [CIFS](https://learn.microsoft.com/en-us/windows/win32/fileio/microsoft-smb-protocol-and-cifs-protocol-overview).

## Работа с Container Storage Interface (CSI) {params[number=1.3;position=prefix;anchor=mk8s-storage-csi]}

В VK Cloud кластеры Kubernetes используют [OpenStack Cinder](https://docs.openstack.org/cinder/latest/) для интеграции с блочными хранилищами.

Типы хранилищ, доступные в кластере Kubernetes через Cinder CSI, соотносятся с блочными хранилищами VK Cloud следующим образом:

- Ceph SSD соответствует `ceph-ssd` в Cinder.
- High-IOPS SSD соответствует `high-iops` в Cinder.
- High-IOPS HA SSD соответствует `high-iops-ha` в Cinder.

Применение Cinder CSI позволяет:

- Статически (static provisioning) и динамически (dynamic provisioning) [подготавливать](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs-prepare) PV на основе блочных хранилищ.

  При динамической подготовке тома можно использовать преднастроенные классы хранения.

- Автоматически перемонтировать PV:

  - При сбое пода, использующего том, или worker-узла, на котором находится под (при условии, что под будет восстановлен на этом или другом узле).
  - При миграции пода, использующего том, с одного worker-узла на другой.

- Управлять хранилищем VK Cloud, которое используется PV:
  - При динамической подготовке тома будет автоматически создан соответствующий этому тому диск в VK Cloud.
  - Если для тома задана политика освобождения `Delete`, то после удалении PVC будет удален связанный с ним том и соответствующий этому тому диск в VK Cloud.

## Доступные политики освобождения постоянных томов {params[number=1.4;position=prefix;anchor=mk8s-storage-reclaim-policies]}

Для PV можно задать [политику освобождения](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs-release) (reclaim policy), которая сработает при удалении связанного с этим томом PVC:

- Оставить том (`Retain`). PV и связанное с ним хранилище VK Cloud не будут удалены.

  Такая политика применима как для блочных, так и для файловых хранилищ. Используйте ее для PV с важными данными, чтобы защитить данные при случайном удалении PVC. При необходимости можно вручную очистить и удалить PV с этой политикой и связанные с ними хранилища VK Cloud.

- Удалить том (`Delete`). PV и связанное с ним хранилище VK Cloud будут удалены.

  Такая политика применима только для блочных хранилищ.

  <warn>

  
  Используйте эту политику и реализующие ее классы хранения с осторожностью: удаление PVC повлечет за собой удаление PV и диска, соответствующего этому тому.
  

  </warn>

## Преднастроенные классы хранения {params[number=1.5;position=prefix;anchor=mk8s-storage-storage-classes]}

При использовании [динамической подготовки](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs-prepare) постоянного тома необходимо указать класс хранения. В сервисе Managed Containers для кластеров Kubernetes класс хранения по умолчанию не настроен. Можно выбрать класс по умолчанию самостоятельно, или указывать нужный класс явно при создании PVC.

В Managed Containers есть преднастроенные классы хранения, использующие Cinder CSI для блочных хранилищ. Они предоставляют разные типы хранилищ, которые вы можете использовать при динамической подготовке постоянного тома:

- Для определенного [региона](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) с указанием зоны доступности. 
- Для любого региона и зоны доступности. Такие классы хранения называются мультизональными. Подробнее о работе с ними в разделе [Использование мультизональных классов хранения](../../how-to-guides/multiaz-storage-class#mk8s-multiaz-storage-class).

Каждому классу хранения соответствует своя политика освобождения постоянных томов.

<tabs>
<tablist>
<tab>Регион: Москва</tab>
<tab>Для любого региона и зоны доступности</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Наименование класса хранения</th>
<th class="tableblock halign-left valign-top"> Тип хранилища Cinder CSI</th>
<th class="tableblock halign-left valign-top"> Зона доступности</th>
<th class="tableblock halign-left valign-top"> Reclaim Policy</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-gz1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-gz1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-pa2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-pa2-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-gz1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-gz1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
</tbody>
</table>

Все перечисленные классы хранения:

- Разрешают увеличение тома (`allowVolumeExpansion: true`).
- Используют немедленное выделение и привязку тома (`volumeBindingMode: Immediate`).

</tabpanel>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Наименование класса хранения</th>
<th class="tableblock halign-left valign-top"> Тип хранилища Cinder CSI</th>
<th class="tableblock halign-left valign-top"> Reclaim Policy</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
</tbody>
</table>

Все перечисленные классы хранения:

- Разрешают увеличение тома (`allowVolumeExpansion: true`).
- Откладывают создание и привязку тома до момента, когда будет создан первый под, использующий соответствующий [PersistentVolumeClaim](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) (`volumeBindingMode: WaitForFirstConsumer`).

</tabpanel>
</tabs>

## Смотрите также {params[number=1.6;position=prefix;anchor=mk8s-storage-see-also]}

- [Обзор сервиса Managed Containers](../about#mk8s-about).
- [Архитектура сервиса Managed Containers](../architecture#mk8s-architecture).
- [Сеть в кластере](../network#mk8s-network).