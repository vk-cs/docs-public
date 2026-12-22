# Working with Managed Spark clusters {params[number=1;position=prefix;anchor=mlspark-library-reference-clusters]}



<info>


This article was translated with the help of artificial intelligence.

</info>

These methods allow you to manage the Managed Spark clusters available in the project.

## get_clusters {params[number=1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters]}

Get a list of all available Managed Spark clusters.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-arguments]}

No arguments.

### Return value {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-result]}

A list of `K8sClusterInfo` class objects with information about the available Managed Spark clusters.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-sinature]}

<details>
<summary>Method signature</summary>


```python
get_clusters(**kwargs
            ) -> List[mlplatform_client.serializers.spark_proxy.K8sClusterInfo]

```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not done yet.
1. Run the Python script:

   ```python
      from mlplatform_client import MLPlatform

      REFRESH_TOKEN = '<access token value>'

      mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
      clusters = mlp.get_clusters()

      print(clusters)
   ```
</details>

## get_cluster_info {params[number=1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info]}

Get detailed information about a Managed Spark cluster by its identifier.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-result]}

A `K8sClusterInfo` class object with information about the cluster.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-signature]}

<details>
<summary>Method signature</summary>


```python
get_cluster_info(cluster_id: str,
                 **kwargs
                ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster_info = mlp.get_cluster_info(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')

   print(cluster_info)
   ```

   If successful, the cluster information will be printed.
</details>

## set_cluster_delete_time {params[number=1.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time]}

Set the cluster idle time after which the cluster will be automatically deleted.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier.

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Maximum cluster idle time in minutes</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-result]}

A `K8sClusterInfo` class object. If successful, the `delete_after_inactive_min` field of the object will contain the specified maximum cluster idle time.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-signature]}

<details>
<summary>Method signature</summary>


```python
set_cluster_delete_time(cluster_id: str,
                        minutes: int,
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.set_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=1440)

   print(cluster.delete_after_inactive_min)
   ```
   If successful, the number `1440` will be printed.
</details>

## remove_cluster_delete_time {params[number=1.4;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time]}

Remove the maximum cluster idle time after which the cluster will be automatically deleted.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier.

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-result]}

A `K8sClusterInfo` class object. If successful, the `delete_after_inactive_min` field of the object will contain the value `None`.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-signature]}

<details>
<summary>Method signature</summary>


```python
remove_cluster_delete_time(cluster_id: str,
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.remove_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   
   print(cluster.delete_after_inactive_min)
   ```

   If successful, the value `None` will be printed.
</details>

## set_cluster_suspend_time {params[number=1.5;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time]}

Set the cluster idle time after which the cluster will be automatically stopped.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.5.1;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier.

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Maximum cluster idle time in minutes</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.5.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-result]}

A `K8sClusterInfo` class object. If successful, the `suspend_after_inactive_min` field of the object will contain the specified maximum cluster idle time.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.5.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-signature]}

<details>
<summary>Method signature</summary>


```python
set_cluster_suspend_time(cluster_id: str,
                         minutes: int,
                         **kwargs
                        ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.set_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=120)
   
   print(cluster.suspend_after_inactive_min)
   ```

   If successful, the number `120` will be printed.
</details>

## remove_cluster_suspend_time {params[number=1.6;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time]}

Remove the maximum cluster idle time after which the cluster will be automatically stopped.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.6.1;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier.

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.6.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-result]}

A `K8sClusterInfo` class object. If successful, the `suspend_after_inactive_min` field of the object will contain the value `None`.


<details>
<summary>Description of the fields of K8sClusterInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique identifier of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique name of the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the Kubernetes cluster linked to the Managed Spark cluster. It can be found in the management console in the **Kubernetes clusters → Kubernetes clusters** section.

`None` if the cluster is not linked (for example, in the first seconds after requesting cluster creation)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Status of the Managed Spark cluster. Accepted values:

- `CREATING` — cluster creation;
- `CREATING_REGISTRY` — cluster preparation;
- `INSTALL_SPARK_OPERATOR` — cluster preparation;
- `PROVISIONING` — cluster preparation;
- `RECONCILING` — cluster preparation;
- `CREATE_FAILED` — cluster creation failed with an error;
- `ERROR` — error;
- `STARTING` — cluster startup;
- `RUNNING` — the cluster is running;
- `FREEZING` — cluster stopping;
- `SHUTOFF` — the cluster is stopped;
- `DELETING` — cluster deletion</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Information about the reason the Managed Spark cluster transitioned to the current status, for example, a description of the error if `status == CREATE_FAILED`.

`None` if there were no errors throughout the cluster's operation</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the [bucket](/en/storage/s3/concepts/about#s3-concepts-about-bucket) linked to the Managed Spark cluster. It can be found in the management console in the **Object Storage → Buckets** section.

`None` if a bucket has not yet been created for the cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the DockerRegistry instance linked to the Managed Spark cluster. It can be found in the management console in the **ML Platform → Instances** section</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL of the Spark History Server.

`None` if the server has not yet been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes since the last active task finished</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster goes into sleep mode if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Time in minutes after which the cluster is deleted if it is not used.

`None` if the cluster's maximum inactivity time is not set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Detailed information about the VM linked to the DockerRegistry instance of the Managed Spark cluster.

`None` if the DockerRegistry instance has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of VmDetailInfo objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">List of disks attached to the VM</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Description of the fields of MLPlatformVolumeIn objects</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Field</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk size</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to the disk image</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM availability zone. Accepted values: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Identifier of the attached disk. It can be found in the management console in the **Cloud Computing → Disks** section.

`None` if the disk has not yet been created</p></td>
</tr>
</tbody>
</table>
</details>


### Method signature and usage example {params[number=1.6.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-signature]}

<details>
<summary>Method signature</summary>


```python
remove_cluster_suspend_time(cluster_id: str,
                            **kwargs
                           ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.remove_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   
   print(cluster.suspend_after_inactive_min)
   ```

   If successful, the value `None` will be printed.
</details>

## stop {params[number=1.7;position=prefix;anchor=mlspark-library-reference-clusters-stop]}

Terminate all current connections to the cluster.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

<info>



The cluster is not stopped when this method is executed.

</info>

### Method arguments {params[number=1.7.1;position=prefix;anchor=mlspark-library-reference-clusters-stop-arguments]}

No arguments.

### Return value {params[number=1.7.2;position=prefix;anchor=mlspark-library-reference-clusters-stop-result]}

No return value.

### Method signature and usage example {params[number=1.7.3;position=prefix;anchor=mlspark-library-reference-clusters-stop-signature]}

<details>
<summary>Method signature</summary>


```python
stop() 
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.stop()
   ```
</details>

## wake_up_cluster {params[number=1.8;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster]}

Activate the cluster.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

<warn>



Only a stopped cluster can be activated.

</warn>

### Method arguments {params[number=1.8.1;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Argument</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster identifier.

The list of Managed Spark clusters and their identifiers can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.8.2;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-result]}

No return value.

### Method signature and usage example {params[number=1.8.3;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-signature]}

<details>
<summary>Method signature</summary>


```python
wake_up_cluster(cluster_id: str,
                **kwargs
               )
```
</details>

<details>
<summary>Example of method usage</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not done yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not done yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.wake_up_cluster(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   ```

   The cluster will start launching.
</details>