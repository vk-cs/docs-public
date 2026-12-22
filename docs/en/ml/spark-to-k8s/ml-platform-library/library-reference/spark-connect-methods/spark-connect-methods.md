# Working with Spark Connect {params[number=1;position=prefix;anchor=mlspark-library-reference-spark-connect]}



<info>


This article was translated with the help of artificial intelligence.

</info>

These methods allow you to work remotely with a Managed Spark cluster via the Spark Connect client.

<warn>



Before using these methods, [connect to the Managed Spark cluster via Spark Connect](../../../connect/spark-connect#mlspark-connect-spark-connect).

</warn>

## add_spark_connect_jars {params[number=1.1;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars]}

Pass paths to jar files, Maven packages, and alternative repositories to the Managed Spark cluster via Spark Connect.

Required token role: `Administrator`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">The Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`jars`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A list of paths to jar files or the value `None`. Default value: `None`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`packages`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A list of paths to Maven packages or the value `None`. Default value: `None`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`repositories`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A list of paths to alternative repositories or the value `None`. Default value: `None`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-result]}

An object of the `K8sSparkConnectSettings` class, which contains information about the Spark server settings.

### Method signature and usage example {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-signature]}

<details>
<summary>Method signature</summary>


```python
add_spark_connect_jars(cluster_id: str,
                       jars: list[str] | None = None,
                       packages: list[str] | None = None, 
                       repositories: list[str] | None = None, 
                       **kwargs
                      ) -> mlplatform_client.serializers.spark_proxy.K8sSparkConnectSettings
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the Python script example.

When working in a production environment, do not handle tokens in plain text. Use environment variables, secret storage, or other tools for working with sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` role, if not already done.
1. [Create a Spark cluster](../../../instructions/create#mlspark-instructions-create), if not already done.
1. [Upload to the bucket](/en/storage/s3/instructions/objects/upload-object) of the Managed Spark cluster the jar files that need to be connected via Spark Connect.
1. Save the bucket name. The name `spark-k8s-XXXX-bucket` is used in the script below.
1. [Connect to the Managed Spark cluster via Spark Connect](../../../connect/spark-connect#mlspark-connect-spark-connect), if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform

# Authorize in the library using an access token
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

# Get the Managed Spark cluster ID
   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id

# Define variables containing paths to jar files, Maven packages, and alternative repositories
   jars = ["s3a://spark-k8s-XXXX-bucket/spark-files/example1.jar", "s3a://spark-k8s-XXXX-bucket/spark-files/example2.jar"]
   packages = ["ai.catboost:catboost-spark_3.4_2.12:1.2.2", "com.databricks:spark-csv_2.10:1.3.0"]
   repositories = None

# Pass the dependencies to the Spark Connect client
   settings = mlp.add_spark_connect_jars(CLUSTER_ID, jars=jars, packages=packages, repositories=repositories)
   print(settings)

   ```

   If successful, information about the Spark server settings will be output. In particular, the `spark.jars` and `spark.jars.packages` parameters will be displayed, containing the paths to the jar files and Maven packages passed via Spark Connect.

   ```txt
   spark.hadoop.parquet.block.size 33554432
   spark.connect.grpc.binding.port 15002
   spark.decommission.enabled true
   spark.delta.logStore.s3.impl io.delta.storage.S3DynamoDBLogStore
   spark.delta.logStore.s3a.impl io.delta.storage.S3DynamoDBLogStore
   spark.driver.cores 1
   spark.driver.coreRequest 1
   spark.driver.extraClassPath /opt/spark/jars/*

   ...

   spark.worker.ui.retainedDrivers	10
   spark.sql.ui.retainedExecutions 100
   spark.streaming.ui.retainedBatches 100
   spark.ui.retainedDeadExecutors 10
   spark.jars.ivy /tmp/.ivy
   spark.jars s3a://spark-k8s-XXXX-bucket/spark-files/example1.jar,s3a://spark-k8s-XXXX-bucket/spark-files/example2.jar
   spark.jars.packages ai.catboost:catboost-spark_3.4_2.12:1.2.2,com.databricks:spark-csv_2.10:1.3.0
   ```
</details>