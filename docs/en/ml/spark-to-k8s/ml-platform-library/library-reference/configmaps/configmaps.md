# Working with ConfigMaps {params[number=1;position=prefix;anchor=mlspark-library-reference-configmaps]}



<info>


This article was translated with the help of artificial intelligence.

</info>

These methods allow you to work with [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) (configuration maps) of a Kubernetes cluster in the Managed Containers service, which provides the operation of the Managed Spark cluster. They are used to store configuration data: environment variables, command-line arguments, or configuration files. Using a ConfigMap allows you to separate the configuration of environment-specific data from the application code. This makes it easier to move your Spark applications between code runtime environments.

<warn>



The ConfigMap class does not provide secrecy or encryption of the stored data. To work with confidential data, use the [methods for working with secrets](../secrets#mlspark-library-reference-secrets) or third-party tools.

</warn>

## create_configmap_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml]}

Create a ConfigMap in the specified namespace based on the provided manifest. The manifest must be in YAML format.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">The ID of the Managed Spark cluster.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_yaml_path`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the YAML file with the manifest to be passed to the Managed Spark cluster</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace in which to create the ConfigMap. The namespace must exist, otherwise the ConfigMap will not be created.

If the argument is omitted, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-result]}

An object of the `K8sConfigmap` class with information about the created ConfigMap.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap data as `key: value` pairs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the ConfigMap</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace in which the ConfigMap is created</p></td>
</tr>
</tbody>
</table>

### Method signature, manifest examples, and example of using the method {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-signature]}

<details>
<summary>Method signature</summary>


```python
create_configmap_from_yaml(cluster_id: str,
                           configmap_yaml_path: str,
                           namespace: str = 'default',
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Example of a manifest with application code for a Managed Spark cluster</summary>


```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-job-py
  namespace: default
data:
  custom_job.py: |
    import sys
    import os

    from random import random
    from operator import add

    from pyspark.sql import SparkSession

    """
        Usage: pi [partitions]
    """
    spark = SparkSession\
        .builder\
        .appName("PythonPi")\
        .getOrCreate()
    spark.sparkContext.setLogLevel('DEBUG')

    partitions = int(sys.argv[1]) if len(sys.argv) > 1 else 2
    n = 100000 * partitions

    def f(_: int) -> float:
        x = random() * 2 - 1
        y = random() * 2 - 1
        return 1 if x ** 2 + y ** 2 <= 1 else 0

    count = spark.sparkContext.parallelize(range(1, n + 1), partitions).map(f).reduce(add)
    print("Pi is roughly %f" % (4.0 * count / n))

    spark.stop()
```
</details>

<details>
<summary>Example of a manifest with settings for accessing a MongoDB database instance (mongodb_configmap.yaml)</summary>


```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: example-configmap
data:

# Configuration values can be set as key-value properties
  database: mongodb
  database_uri: mongodb://localhost:27017

# Or set as complete file contents (even JSON!)
  keys: | 
    image.public.key=771 
    rsa.public.key=42
```
</details>

<details>
<summary>Example of using the method with the mongodb_configmap.yaml manifest</summary>


<err>



For simplicity, the access token value is specified in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret vaults, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if you have not done so yet.
1. Run the Python script:

```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<access token value>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap = mlp.create_configmap_from_yaml(
               cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
               configmap_yaml_path='/home/user/mongodb_configmap.yaml',
               namespace='default')
 
   print(configmap)
```

If successful, the following response will be displayed:

```txt
data:
  database: mongodb
  database_uri: mongodb://localhost:27017
  keys: "image.public.key=771 \nrsa.public.key=42"
name: example-configmap
namespace: default      
```
</details>

## list_configmaps {params[number=1.2;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps]}

Get a list of names of all ConfigMaps in the specified namespace.

To get detailed information about an individual ConfigMap from the list, use the [get_configmap_detail](#mlspark-library-reference-configmaps-get_configmap_detail) method.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">The ID of the Managed Spark cluster.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace for which to get the list of all ConfigMaps.

If the argument is omitted, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-result]}

An object of the `K8sObjectNamesList[str]` class that contains a list of names of all ConfigMaps in the specified namespace.

### Method signature and example of use {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-signature]}

<details>
<summary>Method signature</summary>


```python
list_configmaps(cluster_id: str,
                namespace: str = 'default',
                **kwargs
               ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret vaults, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<access token value>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap_names = mlp.list_configmaps(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      namespace='default')

   print(configmap_names)
   ```

   If successful, the names of all ConfigMaps in the `default` namespace will be displayed.
</details>

## get_configmap_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail]}

Get information about a ConfigMap with the specified name.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">The ID of the Managed Spark cluster.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the ConfigMap.

The list of names of all ConfigMaps can be obtained using the [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace in which the ConfigMap is located.

If the argument is omitted, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-result]}

An object of the `K8sConfigmap` class with information about the ConfigMap with the specified name.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap data as `key: value` pairs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the ConfigMap object</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace in which the ConfigMap is located</p></td>
</tr>
</tbody>
</table>

### Method signature and example of use {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-signature]}

<details>
<summary>Method signature</summary>


```python
get_configmap_detail(cluster_id: str,
                     configmap_name: str,
                     namespace: str = 'default',
                     **kwargs
                    ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret vaults, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap_details = mlp.get_configmap_detail(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      configmap_name='example-configmap',
      namespace='default')

   print(configmap_details)
   ```

   If successful, information about the ConfigMap named `example-configmap` will be displayed.
</details>

## delete_configmap {params[number=1.4;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap]}

Delete a ConfigMap with the specified name.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">The ID of the Managed Spark cluster.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the ConfigMap.

The list of names of all ConfigMaps can be obtained using the [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The name of the namespace in which the ConfigMap is located.

If the argument is omitted, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-result]}

No return value.

### Method signature and example of use {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-signature]}

<details>
<summary>Method signature</summary>


```python
delete_configmap(cluster_id: str,
                 configmap_name: str,
                 namespace: str = 'default',
                 **kwargs)
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret vaults, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.delete_configmap(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      configmap_name='example-configmap',
      namespace='default')
   ```

   The ConfigMap with the specified name will be deleted from the Managed Spark cluster. This can be verified using the [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) method.
</details>