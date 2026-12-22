# Scheduled backup {params[number=1;position=prefix;anchor=mk8s-backup-schedule-managed]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Use the [Velero](../../../concepts/addons-and-settings/addons#mk8s-addons-velero) add-on to configure cluster backups on a given schedule in [cron](https://crontab.guru/every-1-minute) format and to restore a cluster based on that schedule.

## Preparation steps {params[number=1.1;position=prefix;anchor=mk8s-backup-schedule-managed-prepare]}


1. [Create](/en/kubernetes/mk8s/instructions/create-cluster) a Kubernetes cluster of the latest version, if not done so already.
1. [Make sure](../../../connect/kubectl#mk8s-kubectl) that you can connect to the cluster using `kubectl`.
1. [Install the Velero add-on](../../../instructions/addons/advanced-installation/install-advanced-velero#mk8s-install-advanced-velero), if this has not been done yet.

## 1. Create an application {params[number=1.2;position=prefix;anchor=mk8s-velero-backup-schedule-managed-create-app]}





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






## 2. Create a backup schedule {params[number=1.3;position=prefix;anchor=mk8s-backup-schedule-managed-create-schedule]}

1. Create the `coffee-schedule.yaml` manifest:

   ```bash
   apiVersion: velero.io/v1
   kind: Schedule
   metadata:
     name: coffee-schedule
     namespace: velero
   spec:
     schedule: "*/10 * * * *"
     template:
       includedNamespaces:
         - example-app
   ```

   Here:

   - `coffee-schedule` — the name of the schedule, which you will later be able to find in the list of backup schedules.
   - `velero` — the cluster namespace for which you are configuring the schedule.

      <details>
      <summary>How to use multiple namespaces in backup</summary>

   
      Specify the required namespaces in the `includedNamespaces` block. Example:
      
      ```yaml
      includedNamespaces:
        - example-app
        - another-namespace
        - logging
      ```
   
      
      </details>

      <details>
      <summary>How to exclude specific namespaces from backup</summary>

   
      Add the `excludedNamespaces` block and specify the required namespaces in it. Example:
   
      ```yaml
      excludedNamespaces:
       - example-app-test
      ```
   
      
      </details>
   
   - `schedule` — the parameter that sets the backup creation time in [cron](https://crontab.guru/every-1-minute) format, for example `*/10 * * * *` — every 10 minutes. Each character is responsible for a specific time value.
    
      <details>
      <summary>How to set the backup creation time</summary>
  
      
      ```txt
      ┌───────────── minutes (0 - 59)
      │ ┌───────────── hours (0 - 23)
      │ │ ┌───────────── day of month (1 - 31)
      │ │ │ ┌───────────── month (1 - 12)
      │ │ │ │ ┌───────────── day of week (0 - 6) — from Sunday to Saturday; 7 — also Sunday on some systems
      │ │ │ │ │                                   
      │ │ │ │ │
      │ │ │ │ │
      * * * * *
      ```
      
      </details> 

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f coffee-schedule.yaml
   ```

As a result of this schedule, backups will be created every 10 minutes. The name of each backup will be in the format `<SCHEDULE_NAME>-<TIMESTAMP>`, where `<TIMESTAMP>` is its creation time. Example name: `daily-backup-20260805070000`.

The default backup retention period is 72 hours. After this time, the backup will be deleted.

## 3. View the created schedule {params[number=1.4;position=prefix;anchor=mk8s-backup-schedule-managed-view-schedule]}

Check the parameters of the created schedule using the command:

```bash
kubectl -n velero describe schedule coffee-schedule
```

Example of the command output:

```text
Name:         coffee-schedule
Namespace:    velero
Labels:       <none>
Annotations:  <none>
API Version:  velero.io/v1
Kind:         Schedule
Metadata:
  Creation Timestamp:  2026-08-03T09:25:46Z
  Generation:          2
  Resource Version:    19702
  UID:                 b77cc369-5430-48d0-831c-df057b5e0277
Spec:
  Schedule:          */10 * * * *
  Skip Immediately:  false
  Template:
    Included Namespaces:
      example-app
Status:
  Phase:  Enabled
Events:   <none>
```

## 4. Perform data restoration from a backup created by schedule {params[number=1.5;position=prefix;anchor=mk8s-backup-schedule-managed-perform-backup]}

1. Create the `coffee-schedule-restore.yaml` manifest:

   ```yaml
   apiVersion: velero.io/v1
   kind: Restore
   metadata:
     name: coffee-schedule-restore
     namespace: velero
   spec:
     scheduleName: coffee-schedule
   ```

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f coffee-schedule-restore.yaml
   ```

## Delete unused resources {params[number=1.6;position=prefix;anchor=mk8s-backup-schedule-managed-delete]}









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
