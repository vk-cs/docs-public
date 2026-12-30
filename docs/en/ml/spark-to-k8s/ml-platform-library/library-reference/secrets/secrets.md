# Working with secrets {params[number=1;position=prefix;anchor=mlspark-library-reference-secrets]}



<info>


This article was translated with the help of artificial intelligence.

</info>

These methods allow you to work with Kubernetes cluster secrets in the Managed Containers service, which hosts the Managed Spark cluster. [Kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/) enable secure storage and use of sensitive data that may be needed during Spark job execution.

## create_secret_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml]}

Create a secret in the specified namespace based on the provided manifest. The manifest must be in YAML format.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">ID of the Managed Spark cluster in which to create the secret. The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_yaml_path`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the YAML file with the manifest</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace in which to create the secret. This namespace must exist, otherwise the secret will not be created.

If this argument is omitted when calling the method, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-result]}

An object of the `K8sSecret` class with information about the created secret.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the secret</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Type of the secret</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace in which the secret is located</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Secret data as `key: value` pairs. For security reasons, the data is not displayed in plain text</p></td>
</tr>
</tbody>
</table>

### Method signature and usage example {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-signature]}

<details>
<summary>Method signature</summary>


```python
create_secret_from_yaml(cluster_id: str,
                        secret_yaml_path: str,
                        namespace: str = 'default',
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```
</details>

<details>
<summary>Usage example</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   secret = mlp.create_secret_from_yaml(
               cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
               secret_yaml_path='/home/user/sample-secret.yaml',
               namespace='default')
   
   print(secret)
   ```
</details>

## list_secrets {params[number=1.2;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets]}

Get the list of secret names in the specified namespace.

To get detailed information about an individual secret from the list, use the [get_secret_detail](#mlspark-library-reference-secrets-get_secret_detail) method.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-arguments]}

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

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ID of the Managed Spark cluster for which to get the list of secrets.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace from which to get the list of secrets.

If this argument is omitted when calling the method, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-result]}

An object of the `K8sObjectNamesList` class that contains the list of secret names.

### Method signature and usage example {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-signature]}

<details>
<summary>Method signature</summary>


```python
list_secrets(cluster_id: str,
             namespace: str = 'default',
             **kwargs
            ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```
</details>

<details>
<summary>Usage example</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   secrets = mlp.list_secrets(
                cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
                namespace='default')

   print(secrets)
   ```

   If successful, the list of secrets in the `default` namespace will be displayed.
</details>

## get_secret_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail]}

Get detailed information about a [Kubernetes secret](https://kubernetes.io/docs/concepts/configuration/secret/) by its name.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">ID of the Managed Spark cluster for which to get information about the secret.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the secret to get information about.

The list of secret names can be obtained using the [list_secrets](#mlspark-library-reference-secrets-list_secrets) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace in which the secret is located.

If this argument is omitted when calling the method, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-result]}

An object of the `K8sSecret` class with information about the secret.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the secret</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Type of the secret</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace in which the secret is located</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Secret data as `key: value` pairs.

For security reasons, the data is not displayed in plain text</p></td>
</tr>
</tbody>
</table>

### Method signature and usage example {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-signature]}

<details>
<summary>Method signature</summary>


```python
get_secret_detail(cluster_id: str,
                  secret_name: str,
                  namespace: str = 'default',
                  **kwargs
                 ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```
</details>

<details>
<summary>Usage example</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   secret_details = mlp.get_secret_detail(
                        cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
                        secret_name='sample-secret',
                        namespace='default')

   print(secret_details)
   ```

   If successful, information about the `sample-secret` secret will be displayed.
</details>

## delete_secret {params[number=1.4;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret]}

Delete a secret by its name.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">ID of the Managed Spark cluster for which to get information about the secret.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the secret to delete.

The list of secret names can be obtained using the [list_secrets](#mlspark-library-reference-secrets-list_secrets) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Name of the namespace in which the secret is located.

If this argument is omitted when calling the method, the default value is used: `default`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-result]}

No return value.

### Method signature and usage example {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-signature]}

<details>
<summary>Method signature</summary>


```python
delete_secret(cluster_id: str,
              secret_name: str,
              namespace: str = 'default',
              **kwargs)
```
</details>

<details>
<summary>Usage example</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.delete_secret(
        cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
        secret_name='sample-secret',
        namespace='default')
   ```

   The secret will be deleted from the Managed Spark cluster. This can be verified using the [list_secrets](#mlspark-library-reference-secrets-list_secrets) method.
</details>