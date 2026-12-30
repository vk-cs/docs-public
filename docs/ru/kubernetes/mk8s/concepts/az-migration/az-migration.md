# Миграция кластеров между зонами доступности {params[number=1;position=prefix;anchor=mk8s-az-migration]}

Миграция кластера между зонами доступности происходит в три шага:

1. Определите, повлияет ли миграция на рабочую нагрузку ([workload](https://kubernetes.io/docs/concepts/workloads/)) ваших кластеров. Для этого проверьте, указана ли зона доступности:

   
   
   
   
   - в [правилах планирования](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) пода:
      - в параметрах `nodeAffinity`, `topologySpreadConstraints` или `nodeSelector`;
        
      - в [метках](/ru/kubernetes/mk8s/reference/labels-and-taints#mk8s-labels-and-taints) `topology.kubernetes.io/zone`,`failure-domain.beta.kubernetes.io/zone` и `topology.cinder.csi.openstack.org/zone`.
   
   - в [классе хранения](/ru/kubernetes/mk8s/concepts/storage#mk8s-storage-storage-classes) (`StorageClass`) для подов [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).
     
   Если зона доступности не указана, миграция на другую зону доступности никак не повлияет на вашу рабочую нагрузку и дополнительных действий по переносу от вас не потребуется.
   
   
   
   
   
   
   
   
   
   

1. Если рабочая нагрузка кластера зависит от зоны доступности, перенесите ее самостоятельно либо [до начала работ](../../how-to-guides/workload-migration/pre-migration#mk8s-pre-migration) по миграции ресурсов кластера со стороны VK Cloud, либо [после](../../how-to-guides/workload-migration/post-migration#mk8s-post-migration).

   Во время самостоятельного переноса рабочую нагрузку придется остановить.

1. Дождитесь, пока сотрудники VK Cloud перенесут ресурсы кластера:

   - master-узлы,
   - группы worker-узлов,
   - ВМ,
   - диски,
   - балансировщики нагрузки.

   Кластер будет доступен на время работ, миграция происходит в формате live migration. Сотрудники VK Cloud сообщат вам на почту о начале и сроке проведения работ.