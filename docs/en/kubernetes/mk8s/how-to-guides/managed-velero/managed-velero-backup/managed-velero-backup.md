# Manual backup {params[number=1;position=prefix;anchor=mk8s-velero-backup-managed]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Use the [Velero](../../../concepts/addons-and-settings/addons#mk8s-addons-velero) add-on to manually create backups of cluster data and restore them.

## Preparation steps {params[number=1.1;position=prefix;anchor=mk8s-velero-backup-managed-prepare]}


1. [Create](/en/kubernetes/mk8s/instructions/create-cluster) a Kubernetes cluster of the latest version, if not done so already.
1. [Make sure](../../../connect/kubectl#mk8s-kubectl) that you can connect to the cluster using `kubectl`.
1. [Install the OpenStack CLI](../../../../../tools-for-using-services/cli/openstack-cli#tools-cli-openstack), if not done yet. Make sure that you can authorize in the cloud with it.
1. [Install the Velero add-on](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero), if not done yet.

## 1. Create an application {params[number=1.2;position=prefix;anchor=mk8s-velero-backup-managed-create-app]}





To get familiar with creating a backup and restoring from it, create the `coffee` demo application. A persistent volume will be attached to this application.

1. Create a manifest file specifying the [storage class](../../../concepts/storage#k8s-storage-storage-classes) in the availability zone where your worker node group is located:

   <details>
   <summary>coffee.yaml</summary>

   ```yaml
   apiVersion: v1
   kind: Namespace
   metadata:
     name: example-app
   ---
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: coffee-pvc
     namespace: example-app
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi
     storageClassName: "<STORAGE_CLASS>"
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: coffee
     namespace: example-app
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         volumes:
           - name: coffee-volume
             persistentVolumeClaim:
               claimName: coffee-pvc
         initContainers:
           - name: write-html-for-nginx
             image: busybox
             volumeMounts:
               - name: coffee-volume
                 mountPath: /usr/share/nginx/html
             command: ["/bin/sh", "-c"]
             args:
               [
                 'echo "The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume." > /usr/share/nginx/html/index.html',
               ]
         containers:
           - name: coffee
             image: nginxdemos/nginx-hello
             volumeMounts:
               - name: coffee-volume
                 mountPath: /usr/share/nginx/html
             ports:
               - containerPort: 8080
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc
     namespace: example-app
   spec:
     type: LoadBalancer
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: coffee
   ```
   
   </details>

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f coffee.yaml
   ```

   The manifest will create all the Kubernetes resources needed for the application to work in the `example-app` namespace.

1. Make sure a disk has been created for the persistent volume:

    1. Find the persistent volume created for the application:

       ```console
       kubectl get pv -n example-app
       ```

       In the output, find the ID of the persistent volume whose `CLAIM` column shows `example-app/coffee-pvc`.
       Example command output:

       ```text
       NAME                    ...   STATUS   CLAIM                    ...
       ...                     ...   ...      ...                      ...
       <PERSISTENT_VOLUME_ID>  ...   Bound    example-app/coffee-pvc   ...
       ```

    1. Get the ID of the disk for the created persistent volume:

       ```console
       kubectl describe pv <PERSISTENT_VOLUME_ID> -n example-app
       ```

       The command output will contain the disk ID in the `VolumeHandle` parameter.
       Example output:

       ```text
       ...
       Source:
           Type:          CSI (a Container Storage Interface (CSI) volume source)
           Driver:        cinder.csi.openstack.org
           FSType:        ...
           VolumeHandle:  <DISK_ID>
           ...
       ```

    1. Get detailed information about the disk with this ID using the OpenStack CLI:

       ```console
       openstack volume show <DISK_ID> --fit-width
       ```

1. Wait until the load balancer is assigned a [floating IP address](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).

   Periodically check the load balancer status:

   ```console
   kubectl get svc -n example-app
   ```

   The floating IP address assigned to the load balancer should appear in the `EXTERNAL-IP` column.

1. Make sure NGINX responds to requests:

   ```console
   curl <FLOATING_IP_ADDRESS_OF_LOAD_BALANCER>
   ```

   Expected output:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```






## 2. Create an application backup {params[number=1.3;position=prefix;anchor=mk8s-velero-backup-managed-create]}

1. Create a `coffee-backup.yaml` manifest:

   ```yaml
   apiVersion: velero.io/v1
   kind: Backup
   metadata:
     name: coffee-backup
     namespace: velero
   spec:
     includedNamespaces:
       - example-app
   ```

1. Apply the manifest to the cluster:

   ```console
   kubectl apply -f coffee-backup.yaml
   ```

   This manifest creates a manual backup of the entire `example-app` namespace that contains the resources required for the application to run. The lifetime of the created backup is 72 hours by default. After this time expires, the backup will be deleted.

1. (Optional) [Configure](../../../how-to-guides/managed-velero/managed-backup-schedule#mk8s-backup-schedule-managed) a schedule for automatic backups.

## 3. Restore the application from a backup {params[number=1.4;position=prefix;anchor=mk8s-velero-backup-managed-restore]}

1. Simulate an application failure. To do this, delete the `example-app` namespace that contains the resources required for the application to run:

   ```console
   kubectl delete ns example-app
   ```

1. Create a `coffee-restore.yaml` manifest:

   ```yaml
   apiVersion: velero.io/v1
   kind: Restore
   metadata:
     name: coffee-restore
     namespace: velero
   spec:
     backupName: coffee-backup
   ```

1. Apply the manifest to the cluster:

   ```console
   kubectl apply -f coffee-restore.yaml
   ```

   This manifest restores resources from the backup created earlier. The data is restored to the same cluster where the backup was performed. If you need to restore the data to a new cluster:

    1. [Create](../../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) a cluster.
    1. [Install the Velero add-on](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero) to the cluster.
    1. Create and apply the `coffee-restore.yaml` manifest.

1. Remove the annotation with the load balancer identifier that remained after the backup was restored:

   ```console
   kubectl -n example-app annotate service coffee-svc loadbalancer.openstack.org/load-balancer-id-
   ```

   After that, a new load balancer will be created.

1. Wait until a [Floating IP address](../../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) is assigned to the load balancer.

   Periodically check the load balancer status:

   ```console
   kubectl get svc -n example-app
   ```

   The `EXTERNAL-IP` column should show the Floating IP address assigned to the load balancer.

1. Make sure that NGINX responds to requests:

   ```console
   curl <LOAD_BALANCER_FLOATING_IP_ADDRESS>
   ```

   Expected output:

   ```text
   The coffee pod says Hello World to everyone! This file is located on the dynamically claimed Cinder ReadWriteOnce persistent volume.
   ```

## Delete unused resources {params[number=1.5;position=prefix;anchor=mk8s-velero-backup-managed-delete]}









A running cluster is billed and consumes computing resources. If you no longer need the Kubernetes resources created to test backups with the Velero addon, delete them:

1. Delete the created `example-app` namespace and its associated resources, as well as the created backup:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   
   ```console
   kubectl delete ns example-app
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   
   ```console
   kubectl delete ns example-app; `
   ```
   
   
   </tabpanel>
   </tabs>

1. (Optional) Delete the `velero` namespace. To do this:

   1. [Delete](../../../instructions/addons/manage-addons#k8s-manage-addons-delete) the created resource instances related to the addon's Custom Resource Definitions (CRD).
   1. Run the command:

      <tabs>
      <tablist>
      <tab>Linux/macOS</tab>
      <tab>Windows</tab>
      </tablist>
      <tabpanel>
      
      
      ```console
      kubectl delete ns velero
      ```
      
      
      </tabpanel>
      <tabpanel>
      
      
      ```console
      kubectl delete ns velero; `
      ```
      
      
      </tabpanel>
      </tabs>

1. [Delete](/ru/storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete) the backups from the bucket that was used by the Velero addon.

   If necessary, also [delete the bucket itself](/ru/storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).


1. [Stop](/en/kubernetes/mk8s/instructions/manage-cluster#stop) the cluster you created to use it later or [delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.
