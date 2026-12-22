# Migrating workload before resource migration {params[number=1;position=prefix;anchor=k8s-pre-migration]}



<info>


This article was translated with the help of artificial intelligence.

</info>

This guide will help you prepare in advance for the [migration](/en/kubernetes/k8s/concepts/az-migration-magnum#k8s-az-migration) of cluster resources between [availability zones](/en/start/concepts/architecture#architecture-az), which will be performed by VK Cloud staff. You will perform the following steps:

1. Determine whether your workload depends on the current availability zone.
1. Create a new worker node group in the availability zone to which the migration will take place, and move your workload there.
1. Move your [stateful workload](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) to new [PVCs](/en/kubernetes/k8s/reference/pvs-and-pvcs#k8s-pvs-and-pvcs). 
1. Wait for the resource migration work by VK Cloud to be completed.
1. If the availability zone binding was set in Helm charts or when configuring add-ons, update these values to the new availability zone. 



<warn>


Perform the migration on a stopped workload to avoid data loss. If necessary, stop and start the workload in stages in accordance with the migration steps.

</warn>












## Preparatory steps {params[number=1.1;position=prefix;anchor=k8s-pre-migration-prepare]}

1. Determine which Kubernetes cluster needs to be moved to a new availability zone.



1. [Install and configure](../../../connect/kubectl#mk8s-kubectl) `kubectl`, if you have not already done so.
1. [Connect](../../../connect/kubectl#mk8s-kubectl-check-connection) to the cluster using `kubectl`.
1. (Optional) [Install](https://github.com/stackitcloud/rename-pvc) the `rename-pvc` utility for renaming PVCs.











## 1. Determine whether the workload depends on the availability zone {params[number=1.2;position=prefix;anchor=k8s-pre-migration-check]}

Determine whether the migration will affect the [workload](https://kubernetes.io/docs/concepts/workloads/) of your clusters. To do this, find out whether the availability zone is specified:





- in the pod's [scheduling rules](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/):
   - in the `nodeAffinity`, `topologySpreadConstraints`, or `nodeSelector` parameters;
   - in the [labels](../../../reference/labels-and-taints#mk8s-labels-and-taints) `topology.kubernetes.io/zone`, `failure-domain.beta.kubernetes.io/zone`, and `topology.cinder.csi.openstack.org/zone`.

- in the [storage class](../../../concepts/storage#mk8s-storage-storage-classes) (`StorageClass`) for [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) pods.

If the availability zone is not specified, migrating to a different availability zone will not affect your workload in any way, and no additional migration actions will be required from you.










## 2. Move the workload to new node groups {params[number=1.3;position=prefix;anchor=k8s-workload-migration-new-node-groups]}

1. [Add](/en/kubernetes/k8s/instructions/manage-node-group#k8s-manage-node-group-add-group) a worker node group and specify the availability zone to which the migration is being performed for it.
1. Sequentially move your workload to this node group. For more details, see the [official Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/).
1. [Delete](/en/kubernetes/k8s/instructions/manage-node-group#k8s-manage-node-group-delete-node-group) the node group with the old availability zone or [reduce](/en/kubernetes/k8s/instructions/scale#k8s-instructions-scale-horizontal-worker-nodes) the number of nodes in it to zero so that you can use it later.

## 3. Move the stateful workload to a new PVC {params[number=1.4;position=prefix;anchor=k8s-pre-migration-stateful]}

Since the cluster resources have not been moved yet, the PVC used by the stateful workload is physically and metadata-wise located in the old availability zone.

To move the stateful workload to a PVC in the new availability zone:

1. [Prepare the PVC](#k8s-pre-migration-pvc-check).
1. [Move the workload using one of the proposed methods](#k8s-pre-migration-pvc).

### 3.1. Prepare the PVC for migration {params[number=1.4.1;position=prefix;anchor=k8s-pre-migration-pvc-check]}






To prevent accidental deletion of data from the PVC when migrating the workload:

1. Change the PV's [reclaim policy](../../../concepts/storage#mk8s-storage-reclaim-policies) to `Retain`:

   ```console
   pv_name=$(kubectl get pvc <PVC_NAME> -n <PVC_NAMESPACE> -o jsonpath='{.spec.volumeName}') 
   kubectl patch pv "$pv_name" -n <PVC_NAMESPACE> -p '{"spec": {"persistentVolumeReclaimPolicy": "Retain"}}'
   ```

   Here:

    - `<PVC_NAME>` — the name of the PVC you want to migrate.
    - `<PVC_NAMESPACE>` — the namespace the PVC is located in.

1. [Clone](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-clone-volume) the disk associated with the PVC.

1. (Optional) Keep the old PVC until the migration work is complete by renaming it to `<PVC_NAME>-old`, so that you can revert to it if needed.

   When you create the new PVC, use `<PVC_NAME>` — this way it will receive the name of the original migrated one.

   You can rename the PVC manually or using the `rename-pvc` utility. Example command for `rename-pvc`:

   ```console
   rename-pvc -n <PVC_NAMESPACE> <OLD_PVC_NAME> <NEW_PVC_NAME>
   ```









### 3.2. Choose a migration method {params[number=1.4.2;position=prefix;anchor=k8s-pre-migration-pvc]}

Several methods are available for migrating a PVC: 

- using a disk snapshot (via the VK Cloud management console or via the Cinder CSI plugin);
- using the `pv-migrate` utility.

<tabs>
<tablist>
<tab>Disk snapshot (management console)</tab>
<tab>Disk snapshot (Cinder CSI plugin)</tab>
<tab>pv-migrate</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Create a disk snapshot](../../../../../computing/iaas/instructions/volumes/volumes-snapshots#iaas-volumes-snapshots-create) associated with the PVC.
1. [Create a new disk](../../../../../computing/iaas/instructions/volumes/volumes-create#iaas-volumes-create) based on this snapshot, specifying the following parameters:
    - **Source**: the disk snapshot created in the previous step;
    - **Availability zone**: the availability zone you are migrating to.
    - Specify the remaining parameters as you prefer.
1. Wait for the disk to be created and remember its ID.
1. [Create](../../../instructions/manage-resources#mk8s-manage-resources-create-resources) a PV referencing the ID of the disk created from the snapshot, and a PVC based on it:

   <details>
   <summary>Example PV manifest</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolume
   metadata:
     name: <PV_NAME> 
   spec:
     accessModes:
     - ReadWriteOnce 
     capacity:
       storage: <STORAGE_SIZE>
     claimRef:
       kind: PersistentVolumeClaim
       namespace: <PVC_NAMESPACE>
       name: <PVC_NAME>
     csi:
       driver: cinder.csi.openstack.org
       volumeHandle: <DISK_ID>
     nodeAffinity:
       required:
         nodeSelectorTerms:
         - matchExpressions:
           - key: topology.cinder.csi.openstack.org/zone
             operator: In
             values:
             - <DISK_AVAILABILITY_ZONE>
     persistentVolumeReclaimPolicy: Retain
     storageClassName: <STORAGE_CLASS_NAME>
     volumeMode: Filesystem
   ```

   Here:

    - `<PV_NAME>` — the name of the PV the PVC will be created from.
    - `<STORAGE_SIZE>` — the amount of storage this PV provides. It must match the size of the disk.
    - `<PVC_NAMESPACE>` — the namespace the PVC will be located in.
    - `<PVC_NAME>` — the name of the PVC to be created based on this PV.
    - `<DISK_ID>` — the ID of the disk created from the snapshot.
    - `<DISK_AVAILABILITY_ZONE>` — the availability zone you selected when creating the disk from the snapshot.
    - `persistentVolumeReclaimPolicy` — the PV's reclaim policy, defined in its storage class.
    - `<STORAGE_CLASS_NAME>` — the name of the storage class (StorageClass) for the PV.

   
   </details>

   <details>
   <summary>Example PVC manifest</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_NAME> 
     namespace: <PVC_NAMESPACE>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <STORAGE_SIZE> 
     storageClassName: <STORAGE_CLASS_NAME> 
   ```

   The parameter values must be the same for both manifests.

   
   </details>

1. Wait for the created PV to reach the `Bound` status.


1. Migrate the corresponding workload to the new PVC.

1. Start the workload and make sure it works correctly after the migration.

</tabpanel>
<tabpanel>



1. [Install](https://github.com/kubernetes-csi/external-snapshotter) the `external-snapshotter` utility for creating PV snapshots:

   ```console
   git clone https://github.com/kubernetes-csi/external-snapshotter.git
   cd external-snapshotter
   kubectl kustomize client/config/crd | kubectl create -f -
   kubectl -n kube-system kustomize deploy/kubernetes/snapshot-controller | kubectl create -f -
   ```
1. Make sure all `snapshot-controller` pods in the `kube-system` namespace are in the `Ready` status, using the command:

   ```console
   kubectl get pods -n kube-system | grep snapshot-controller
   ```

1. Check whether `csi-snapshotter-role` has `patch` permissions:

   ```console
   kubectl get clusterrole csi-snapshotter-role -o yaml
   ```

   If it does, they will be listed in the `rules` section:

   ```console
   - apiGroups: ["snapshot.storage.k8s.io"]
   resources: ["volumesnapshotcontents"]
   verbs: ["get", "list", "watch", "patch"]
   ```

   If not, add them:

   <details>
   <summary>Example manifest</summary>

   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: csi-snapshotter-role
   spec: {}
   rules:
     ...
     - verbs:
         - create
         - get
         - list
         - watch
         - update
         - delete
         - patch 
       apiGroups:
         - snapshot.storage.k8s.io
       resources:
         - volumesnapshotcontents
      ...
   ```
   
   </details>

1. Create a disk snapshot:

    1. Create a `VolumeSnapshotClass` resource:

       <details>
       <summary>Example manifest</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshotClass
       metadata:
          name: <SNAPSHOT_CLASS_NAME>
       driver: cinder.csi.openstack.org
       deletionPolicy: Retain 
       parameters:
          force-create: "false"
       ```
       
       </details>

    1. Create a `VolumeSnapshot` resource:

       <details>
       <summary>Example manifest</summary>


       ```yaml
       apiVersion: snapshot.storage.k8s.io/v1
       kind: VolumeSnapshot
       metadata:
         name: <DISK_SNAPSHOT_NAME>
       spec:
         source:
           persistentVolumeClaimName: <PVC_NAME> 
         volumeSnapshotClassName: <SNAPSHOT_CLASS_NAME>
       ```
       
       </details>

    1. Make sure the disk was created correctly by running the command:

       ```console
       kubectl get volumesnapshot
       ``` 

       The command output for the disk must show `readyToUse: true`.

1. Create a new PVC from the disk snapshot:

   <details>
   <summary>Example manifest</summary>


   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_NAME>
   spec:
     storageClassName: <STORAGE_CLASS_NAME>>
     dataSource:
       name: <DISK_SNAPSHOT_NAME>
       kind: VolumeSnapshot
       apiGroup: snapshot.storage.k8s.io
     accessModes:
       - ReadWriteOnce 
     resources:
       requests:
         storage: 1Gi 
   ```

   Here:

    - `<PVC_NAME>` — the name of the PVC to be created from the snapshot.
    - `<STORAGE_CLASS_NAME>` — the name of the storage class in the availability zone you are migrating to.
    - `<DISK_SNAPSHOT_NAME>` — the name of the created disk snapshot.

   
   </details>


1. Migrate the corresponding workload to the new PVC.

1. Start the workload and make sure it works correctly after the migration.

</tabpanel>
<tabpanel>



1. Make sure both availability zones have suitable worker node groups, or {../../../instructions/manage-node-group#mk8s-manage-node-group-add-group)[text=add]} them. This is needed in order to run the pods of the `pv-migrate` utility on them, since the PVC from the old zone will be bound to one of them, and the PVC from the new zone to the other.
1. [Install](https://github.com/utkuozdemir/pv-migrate/blob/main/docs/install.md) the `pv-migrate` utility.
1. Create the PVC the workload will be migrated to, in the new availability zone:

   <details>
   <summary>Example manifest</summary>

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <PVC_NAME>
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: <STORAGE_SIZE>
     storageClassName: <STORAGE_CLASS_NAME>
   ```
   Here:
   - `<PVC_NAME>` — the name of the PVC being migrated to.
   - `<STORAGE_SIZE>`  — the size of the PVC's storage. It must be no smaller than the size of the PVC being migrated.
   - `<STORAGE_CLASS_NAME>` — the name of the storage class in the availability zone you are migrating to.

   
   </details>

1. Run the `pv-migrate` utility:
   ```console
   pv-migrate migrate -n <SOURCE_PVC_NAMESPACE> -N <TARGET_PVC_NAMESPACE> <SOURCE_PVC_NAME> <TARGET_PVC_NAME>
   ```
   
1. Wait for the migration to complete.

   <details>
   <summary>Example of the utility's output</summary>


   ```console
   Dec 10 13:59:08.537 INF 🚀 Starting migration
   Dec 10 13:59:08.886 INF 💭 Attempting migration source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 strategies=mnt2,svc,lbsvc
   Dec 10 13:59:08.887 INF 🚁 Attempt using strategy source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:09.989 INF 🧹 Cleaning up source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:10.766 INF ✨ Cleanup done source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2
   Dec 10 14:01:10.767 WRN 🔶 Migration failed with this strategy, will try with the remaining strategies source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=bdcbb strategy=mnt2 error="failed to wait for job completion: failed to wait for pod: timed out waiting for the condition"
   Dec 10 14:01:10.769 INF 🚁 Attempt using strategy source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:10.769 INF 🔑 Generating SSH key pair source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc algorithm=ed25519
   Dec 10 14:01:29.504 INF 🧹 Cleaning up source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:30.767 INF ✨ Cleanup done source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc
   Dec 10 14:01:30.769 INF ✅ Migration succeeded source=default/my-pvc-one dest=default/my-pvc-one-new-bo1 attempt_id=dedab strategy=svc 
   ```
   
   </details>


1. Migrate the corresponding workload to the new PVC.

1. Start the workload and make sure it works correctly after the migration.

</tabpanel>
</tabs>

## 4. Complete the resource migration {params[number=1.5;position=prefix;anchor=k8s-pre-migration-finish]}

1. Wait for the [resource migration work](/en/kubernetes/k8s/concepts/az-migration-magnum#k8s-az-migration) by VK Cloud to be completed.
1. Start the workload and make sure that it works correctly after the migration.

## 5. Update Helm charts and add-on settings {params[number=1.6;position=prefix;anchor=k8s-pre-migration-helm-addons]}










1. Check whether the binding to availability zones was additionally set through Helm charts or when [editing the addon code](../../../instructions/addons/manage-addons#mk8s-manage-addons-edit-code) in the VK Cloud management console. 
1. If so, manually specify the availability zone the migration was performed to for them. This is needed so that the migration results are not overwritten the next time the manifests are updated.

   <tabs>
   <tablist>
   <tab>Helm charts</tab>
   <tab>Addons</tab>
   </tablist>
   <tabpanel>
   
   

   1. Specify the availability zone the migration was performed to in `values.yaml`:
  
      ```yaml
      topology:
        zone: <AVAILABILITY_ZONE>
      ```

   1. Apply the update. For more information, see the [official Helm documentation](https://helm.sh/docs/). 

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
   1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) the desired cluster is located in.
   1. Go to **Kubernetes clusters → Kubernetes clusters**.
   1. Click the name of the desired cluster.
   1. Go to the **Addons** tab.
   1. Click ![ ](/ru/assets/more-icon.svg "inline") for the addon whose code you need to edit, and select **Edit**.
   1. Make the necessary changes and click **Change settings**.

   
   
   </tabpanel>
   </tabs>





## 6. (Optional) Synchronize Terraform State {params[number=1.7;position=prefix;anchor=mk8s-pre-migration-tf]}











If you manage cluster resources through Terraform, synchronize the Terraform State with the actual infrastructure after migrating the cluster:

1. Add a `lifecycle` block to the `vkcs_kubernetes_cluster` cluster resource:

   ```console
   lifecycle {
     prevent_destroy = true
   }
   ```

   This will prevent the cluster from being recreated or deleted if unsynchronized fields remain in the configuration file or the Terraform State.

1. Bind the cluster to the `vkcs_kubernetes_cluster` resource, using the data from the Terraform configuration file:

   ```console
   terraform import vkcs_kubernetes_cluster.<RESOURCE_NAME> <CLUSTER_ID>
   ```
   
1. Bind each node group to the `vkcs_kubernetes_node_group` resource:

   ```console
   terraform import vkcs_kubernetes_node_group.<RESOURCE_NAME> <NODE_GROUP_ID>
   ```

1. Check which parameters appeared on the new resources, and add them to the Terraform configuration file:

   ```console
   terraform state show <RESOURCE>.<RESOURCE_NAME>
   ```

1. If autoscaling is enabled for the node group, the value of the `node_count` parameter in the Terraform file may differ from the actually used number of nodes. Add a `lifecycle` block to the node group resource:

   ```console
   lifecycle {
     ignore_changes = [node_count]
   }
   ```   

   This way Terraform will not track changes to the `node_count` parameter, which changes automatically due to autoscaling.

1. Generate a changes file and make sure it does not contain any instructions to recreate resources:

   ```console
   terraform plan
   ```

   If the command output shows `No changes`, the configuration file and the Terraform State are fully synchronized. If the output still shows changes, continue synchronizing until the command output shows `No changes`.

   <warn>

   
   Do not apply changes if the output of the `terraform plan` command indicates resource recreation (`replace`, `-/+`, `destroy and then create` operations), especially for the `availability_zone` and `availability_zones` fields.

   Running `terraform apply` will destroy the existing cluster and launch a new one, instead of updating the configuration after migrating between availability zones.
   

   </warn>

   If the command output suggests resource recreation operations for the `availability_zone` or `availability_zones` fields:

   1. Find out the current value of the field in the configuration using the command:

      ```console
      terraform state show <RESOURCE>.<RESOURCE_NAME>
      ```
   1. Update the value in the Terraform configuration file.

1. Remove the previously added `lifecycle` block with the `prevent_destroy = true` parameter from the cluster resource.

For more information, see the [Using Terraform](../../../instructions/helpers/terraform-howto#k8s-terraform-howto-features) section and the [Terraform provider documentation](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).




## Delete unused resources {params[number=1.8;position=prefix;anchor=k8s-pre-migration-delete]}













Running resources in the cluster are charged for and consume compute resources. If you do not plan to use the PVCs and disk snapshots left after the migration, or the availability zone itself, delete them and their associated resources:

1. Delete the [old PVC](../../../concepts/storage#mk8s-storage-reclaim-policies) and the [disk snapshots](../../../../../computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-delete).

1. Delete the storage class (StorageClass) of the old availability zone:

   ```console
   kubectl get sc -o name | grep <OLD_AVAILABILITY_ZONE> | xargs -I {} kubectl delete {}
   ```

   Here `<OLD_AVAILABILITY_ZONE>` — the name of the availability zone the migration was performed from, specified in lowercase.
