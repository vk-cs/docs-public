# Cluster migration between availability zones {params[number=1;position=prefix;anchor=k8s-az-migration]}



<info>


This article was translated with the help of artificial intelligence.

</info>

All clusters that used the [availability zone](/en/start/concepts/architecture#architecture-az) `GZ1` must be moved to another availability zone (for example `PA2`), since `GZ1` is being decommissioned.

Cluster migration between availability zones takes place in three steps:

1. Determine whether the migration will affect the [workload](https://kubernetes.io/docs/concepts/workloads/) of your clusters. To do this, check whether the availability zone is specified:

   
   
   
   
   - in the pod's [scheduling rules](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/):
      - in the `nodeAffinity`, `topologySpreadConstraints`, or `nodeSelector` parameters;
      - in the [labels](../../../reference/labels-and-taints#mk8s-labels-and-taints) `topology.kubernetes.io/zone`, `failure-domain.beta.kubernetes.io/zone`, and `topology.cinder.csi.openstack.org/zone`.
   
   - in the [storage class](../../../concepts/storage#mk8s-storage-storage-classes) (`StorageClass`) for [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) pods.
   
   If the availability zone is not specified, migrating to a different availability zone will not affect your workload in any way, and no additional migration actions will be required from you.
   
   
   
   
   
   
   
   
   
   
   

1. If the cluster workload depends on the availability zone, migrate it yourself either [before the start](/en/kubernetes/k8s/how-to-guides/workload-migration/pre-migration#k8s-pre-migration) of the cluster resource migration by VK Cloud, or [after](/en/kubernetes/k8s/how-to-guides/workload-migration/post-migration#k8s-post-migration).

   During independent migration, the workload will have to be stopped.

1. Wait until VK Cloud employees migrate the cluster resources:

   - master nodes,
   - worker node groups,
   - VMs,
   - disks,
   - load balancers.

   The cluster will remain available during the work; the migration is performed as a live migration. VK Cloud employees will notify you by email about the start and timing of the work.