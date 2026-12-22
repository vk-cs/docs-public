# Working with Spark jobs {params[number=1;position=prefix;anchor=mlspark-library-reference-spark-jobs]}



<info>


This article was translated with the help of artificial intelligence.

</info>

These methods allow you to manage job execution on a Managed Spark cluster:

- create, run, and delete jobs;
- get the list of current cluster jobs, job logs, and detailed job information;
- get information about cluster events, including those related to job execution.

## get_default_manifest {params[number=1.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_default_manifest]}

Get an example of a standard SparkApplication manifest with a job description for a Managed Spark cluster and, if necessary, assign a name to this job.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_default_manifest-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

You can get the list of Managed Spark clusters and their IDs using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Unique job name for the Managed Spark cluster.

If the argument is omitted, the default value is used: `None`.</p></td>
</tr>
</tbody>
</table>

<warn>



The job name in a Managed Spark cluster must be unique. Running jobs with identical names will result in an error.

<details>
<summary>How to rename a job</summary>


Run the Python script:

```python
client_manifest.job_name = '<new job name>'
```

Here `client_manifest` is a SparkApplication manifest obtained using the `get_default_manifest` method or [get_manifest_from_yaml_file](#mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file).
</details>

</warn>

### Return value {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_default_manifest-result]}

An object of the `Manifest` class that contains an example of a standard SparkApplication manifest. The value of the `job_name` argument passed in the method call is contained in the `metadata.name` field of the manifest.

### Method signature and usage example {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_default_manifest-signature]}

<details>
<summary>Method signature</summary>


```python
get_default_manifest(cluster_id: str,
                     job_name: Optional[str] = None,
                     **kwargs
                     ) -> mlplatform_client.core.manifest.Manifest
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the example Python script.

When working in a production environment, do not operate with tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   BUCKET_NAME = clusters[0].s3_bucket_name
   JOB_NAME = "pi-spark-job"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   print(client_manifest)
   ```

   If successful, the manifest code will be output.

   If necessary, you can change the manifest parameter values to the desired ones.
</details>

### Manifest configuration examples {params[number=1.1.4;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_default_manifest-examples]}

<details>
<summary>How to specify the main application executable file to run on the Managed Spark cluster</summary>


Run the Python script:

```python
client_manifest.main_app_file=f"s3a://{BUCKET_NAME}/spark-files/new_main_file.py"
```

In this example, the name and path to the file in the bucket are specified. The bucket name is contained in the `BUCKET_NAME` variable.
</details>

<details>
<summary>How to change Spark executor parameters</summary>


Run the Python script:

```python
client_manifest.set_executor_settings(
   {"instances": 2, "cores": 2, "memory": "1024m"})
```

In this example, the following are specified:

- the number of executors required to run the job;
- the number of CPU cores and the amount of memory to be allocated for each executor.
</details>

<details>
<summary>How to change Spark driver parameters</summary>


Run the Python script:

```python
client_manifest.set_driver_settings(
   {"cores": 2, "coreLimit": 3, "memory": "1024m"})
```

In this example, the amount of driver resources required to run the job is specified:

- the minimum and maximum number of CPU cores;
- the amount of memory.
</details>

<details>
<summary>How to define an environment variable for the Spark driver</summary>


Run the Python script:

```python
client_manifest.set_driver_settings(
   {"env": [{"name": "NEW_ENV", "value": "NEW_ENV_VALUE"}]})
```

In this example, the name of the `NEW_ENV` variable and its value `NEW_ENV_VALUE` are specified.
</details>

<details>
<summary>How to change Spark configuration parameters</summary>


Run the Python script:

```python
client_manifest.set_spark_conf(
   {"spark.driver.extraJavaOptions": "-Divy.cache.dir=/tmp -Divy.home=/tmp"})
```

In this example, additional JVM (Java virtual machine) settings are passed to the Spark driver, which are needed to run Java code on the Spark cluster.
</details>

<details>
<summary>How to override the default path to JAR files and other additional files required to run the job</summary>


Run the Python script:

```python
client_manifest.set_jars([f"s3a://{BUCKET_NAME}/test.jar"])
client_manifest.set_files([f"s3a://{BUCKET_NAME}/dataset.csv"])
```

In this example, the path to the `test.jar` library and the `dataset.csv` file in the bucket is specified. The bucket name is contained in the `BUCKET_NAME` variable.
</details>

<details>
<summary>How to specify an additional file with application code</summary>


Run the Python script:

```python
client_manifest.add_pyfiles([f"s3a://{BUCKET_NAME}/python_file.py"])
```

In this example, the name and path to the file with Python code in the bucket are specified. The bucket name is contained in the `BUCKET_NAME` variable.
</details>

<details>
<summary>How to set environment variables for the Spark driver and executor</summary>


Run the Python script:

```python
client_manifest.add_driver_env([{"name": "MY_DRIVER_ENV", "value": "my_env_value"}])
client_manifest.add_executor_env([{"name": "MY_EXECUTOR_ENV", "value": "my_env_value"}])
```

In this example, the following are defined:

- the driver environment variable `MY_DRIVER_ENV` with the value `"my_env_value"`;
- the executor environment variable `MY_EXECUTOR_ENV` with the value `"my_env_value"`.
</details>

<details>
<summary>How to add variables from a secret to the Spark driver and executor environment</summary>


Run the Python script:

```python
client_manifest.add_driver_env_from([{"secretRef": {"name": "my-secret"}}])
client_manifest.add_executor_env_from([{"secretRef": {"name": "my-secret"}}])
```

In this example, variables from a previously created [secret](https://kubernetes.io/docs/concepts/configuration/secret/) named `my-secret` are added to the Spark driver and executor environment.
</details>

<details>
<summary>How to set the restart policy parameters for a Spark job</summary>


Run the Python script:

```python
client_manifest.set_restart_policy(
   restart_type=K8sSparkJobRestartPolicyType.ON_FAILURE,
   on_failure_retries=3,
   on_failure_retry_interval=20,
   on_submission_failure_retries=5,
   on_submission_failure_retry_interval=20)
```

In this example, the job restart parameters are set for the `ON_FAILURE` policy type:

- `on_failure_retries`: the number of restart attempts in case of a job execution error.
- `on_failure_retries_interval`: the interval in seconds between restart attempts in case of a job execution error.
- `on_submission_failure_retries`: the number of attempts to run the job if an error occurs at startup.
- `on_submission_failure_retries_interval`: the interval in seconds between attempts to run the job if an error occurs at startup.
</details>

For more information about Spark configuration parameters, see the [official documentation](https://spark.apache.org/docs/latest/configuration.html).

## get_manifest_from_yaml_file {params[number=1.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file]}

Get a SparkApplication manifest with a job description for a Managed Spark cluster from a YAML file.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`yaml_file_path`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the YAML file</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file-result]}

An object of the `Manifest` class.

### Method signature and usage example {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file-signature]}

<details>
<summary>Method signature</summary>


```python
get_manifest_from_yaml_file(yaml_file_path: str 
                            ) -> mlplatform_client.core.manifest.Manifest
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the example Python script.

When working in a production environment, do not operate with tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   client_manifest = mlp.get_manifest_from_yaml_file(
      yaml_file_path='/home/user/sample-job-manifest.yaml')
   
   print(client_manifest)
   ```

   If successful, the manifest code will be output.
</details>

## save_yaml {params[number=1.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-save_yaml]}

Save the manifest to a YAML file.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-save_yaml-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`file_path`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Path to the file</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-save_yaml-result]}

No return value.

### Method signature and usage example {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-save_yaml-signature]}

<details>
<summary>Method signature</summary>


```python
save_yaml(file_path: str) -> None
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the example Python script.

When working in a production environment, do not operate with tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   client_manifest = mlp.get_manifest_from_yaml_file(
      yaml_file_path='/home/user/sample-job-manifest.yaml')

   client_manifest.set_driver_settings(
      {"cores": 2, "coreLimit": 3, "memory": "1024m"})

   client_manifest.save_yaml("/home/user/sample-job-manifest.yaml")

   print(client_manifest)
   ```

   In this example, a manifest is loaded from the `/home/user/sample-job-manifest.yaml` file, then edited and saved to the same file. If successful, the code of the modified manifest will be output.
</details>

## spark_submit_job {params[number=1.4;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_submit_job]}

Submit a job to the Managed Spark cluster.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_submit_job-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

You can get the list of Managed Spark clusters and their IDs using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manifest`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Manifest`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An object of the `Manifest` class containing a SparkApplication manifest with a job description.

The object can be obtained using the [get_default_manifest](#mlspark-library-reference-spark-jobs-get_default_manifest) or [get_manifest_from_yaml_file](#mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`pycode_file_path`

(optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Local path to the file with Python code that is passed to the Managed Spark cluster for execution.

If the argument is omitted, the default value is used: `None`</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_submit_job-result]}

An object of the `K8sSparkJobInfo` class with information about the Spark job.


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
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job name</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job status. On success — `SUBMITTED`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`created at`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Date and time in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) format</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job creation time</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ui_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to Spark History Server, which displays the job progress</p></td>
</tr>
</tbody>
</table>


### Method signature and usage example {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_submit_job-signature]}

<details>
<summary>Method signature</summary>


```python
spark_submit_job(cluster_id: str,
                 manifest: mlplatform_client.core.manifest.Manifest,
                 pycode_file_path: Optional[str] = None,
                 **kwargs
                ) -> mlplatform_client.serializers.spark_proxy.K8sSparkJobInfo
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the example Python script.

When working in a production environment, do not operate with tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Create an `example.py` file with the Python code of the Spark job, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   JOB_NAME = "pi-spark-job-1"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   job_info = mlp.spark_submit_job(
      cluster_id=CLUSTER_ID,
      manifest=client_manifest,
      pycode_file_path="example.py")
   
   print(job_info)
   ```

   Information about the Spark job named `pi-spark-job-1` will be output. Example output in case of success:

   ```txt
   job_name: pi-spark-job-1, status: SUBMITTED, created_at: 2024-07-04T15:08:08.536636+00:00 ui_url: https://k8s-XXXX.ml.msk.vkcs.cloud/pi-spark-job-1/jobs/
   ```
</details>

## spark_jobs_list {params[number=1.5;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_jobs_list]}

Get the list of all jobs of the Managed Spark cluster.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.5.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_jobs_list-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

You can get the list of Managed Spark clusters and their IDs using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.5.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_jobs_list-result]}

A list of objects of the `K8sSparkJobInfo` class with information about the Managed Spark cluster jobs.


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
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job name</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job status. On success — `SUBMITTED`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`created at`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Date and time in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) format</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Job creation time</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ui_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link to Spark History Server, which displays the job progress</p></td>
</tr>
</tbody>
</table>


### Method signature and usage example {params[number=1.5.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_jobs_list-signature]}

<details>
<summary>Method signature</summary>


```python
spark_jobs_list(cluster_id: str,
                **kwargs
               ) -> mlplatform_client.serializers.spark_proxy.K8sSparkJobsInfoList
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified in the example Python script.

When working in a production environment, do not operate with tokens in plain text. Use environment variables, secret stores, or other tools for handling sensitive data. [Learn more about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if you have not done so yet.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if you have not done so yet.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id

   jobs_list = mlp.spark_jobs_list(
      cluster_id=CLUSTER_ID)

   print(jobs_list)
   ```

   A list of all Managed Spark cluster jobs will be output. Example output in case of success:

   ```txt
   job_name: pi-spark-job, status: SUBMITTED, created_at: 2024-07-04T15:08:08.536636+00:00 ui_url: https://k8s-XXXX.ml.msk.vkcs.cloud/pi-spark-job/jobs/
   job_name: pi-spark-job-1, status: SUBMITTED, created_at: 2024-07-04T15:08:08.536636+00:00 ui_url: https://k8s-XXXX.ml.msk.vkcs.cloud/pi-spark-job-1/jobs/
   ```
</details>

## spark_job_info {params[number=1.6;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_info]}

Get detailed information about the Spark job with the specified name.

Required token role: `Administrator` or `User`. [Learn more about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.6.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_info-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark job name.

Spark job names can be obtained using the [spark_jobs_list](#mlspark-library-reference-spark-jobs-spark_jobs_list) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.6.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_info-result]}

An object of the `K8sSparkJobInfoDetail` class with detailed information about the Spark job.

### Method signature and usage example {params[number=1.6.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_info-signature]}

<details>
<summary>Method signature</summary>


```python
spark_job_info(cluster_id: str,
               job_name: str,
               **kwargs
              ) -> mlplatform_client.serializers.spark_proxy.K8sSparkJobInfoDetail
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain form. Use environment variables, secret storage, or other tools for handling sensitive data. [More about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Create an `example.py` file with the Python code of the Spark job, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   JOB_NAME = "pi-spark-job-2"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   mlp.spark_submit_job(
      cluster_id=CLUSTER_ID,
      manifest=client_manifest,
      pycode_file_path="example.py")
   
   job_detail = mlp.spark_job_info(
      cluster_id=CLUSTER_ID,
      job_name=JOB_NAME)
   
   print(job_detail)
   ```
   Detailed information about the Spark job named `pi-spark-job-2` will be displayed. Example output in case of success:

   ```txt
   job_name: pi-spark-job-2
   status: SUBMITTED
   created_at: 2024-07-04T15:08:08.536636+00:00
   ui_url: https://k8s-3d1b1904fc1576.ml.msk.vkcs.cloud/pi-spark-job-2/jobs/
   pod_status: Succeeded
   pod_status_reason: None
   pod_state: V1ContainerStateTerminated
   pod_state_reason: Completed
   pod_state_reason_message: None
   ```
</details>

## spark_job_logs {params[number=1.7;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_logs]}

Get logs of the Spark job with the specified name.

Required token role: `Administrator` or `User`. [More about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.7.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_logs-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark job name.

Spark job names can be obtained using the [spark_jobs_list](#mlspark-library-reference-spark-jobs-spark_jobs_list) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.7.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_logs-result]}

An object of the `K8sSparkJobLogs` class with the logs of the Spark job.

### Method signature and usage example {params[number=1.7.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_job_logs-signature]}

<details>
<summary>Method signature</summary>


```python
spark_job_logs(cluster_id: str,
               job_name: str: str,
               **kwargs
              ) -> mlplatform_client.serializers.spark_proxy.K8sSparkJobLogs
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain form. Use environment variables, secret storage, or other tools for handling sensitive data. [More about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Create an `example.py` file with the Python code of the Spark job, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   JOB_NAME = "pi-spark-job-3"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   mlp.spark_submit_job(
      cluster_id=CLUSTER_ID,
      manifest=client_manifest,
      pycode_file_path="example.py")
   
   job_logs = mlp.spark_job_logs(
      cluster_id=CLUSTER_ID,
      job_name=JOB_NAME)
   
   print(job_logs)
   ```
   The logs of the Spark job named `pi-spark-job-3` will be displayed.
</details>

## describe_spark_job {params[number=1.8;position=prefix;anchor=mlspark-library-reference-spark-jobs-describe_spark_job]}

Get information about a SparkApplication application running on a Managed Spark cluster to execute the job with the specified name.

Required token role: `Administrator` or `User`. [More about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.8.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-describe_spark_job-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark job name.

Spark job names can be obtained using the [spark_jobs_list](#mlspark-library-reference-spark-jobs-spark_jobs_list) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.8.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-describe_spark_job-result]}

An object of the `K8sSparkApplication` class with detailed information about the SparkApplication application running on a Managed Spark cluster to execute the job.

### Method signature and usage example {params[number=1.8.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-describe_spark_job-signature]}

<details>
<summary>Method signature</summary>


```python
describe_spark_job(cluster_id: str,
                   job_name: str,
                   **kwargs
                  ) -> mlplatform_client.serializers.spark_proxy.K8sSparkApplication
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain form. Use environment variables, secret storage, or other tools for handling sensitive data. [More about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Create an `example.py` file with the Python code of the Spark job, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   JOB_NAME = "pi-spark-job-4"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   mlp.spark_submit_job(
      cluster_id=CLUSTER_ID,
      manifest=client_manifest,
      pycode_file_path="example.py")
   
   app_description = mlp.describe_spark_job(
      cluster_id=CLUSTER_ID,
      job_name=JOB_NAME)
   
   print(app_description)
   ```

   Detailed information about the application running on the Managed Spark cluster to execute the Spark job `pi-spark-job-4` will be displayed. Example of a partial output:

   ```txt
   apiVersion: sparkoperator.k8s.io/v1beta2
   events: []
   kind: SparkApplication
   metadata:
   creationTimestamp: '2024-07-05T05:14:20Z'
   generation: 1
   managedFields:
   - apiVersion: sparkoperator.k8s.io/v1beta2
      fieldsType: FieldsV1
      fieldsV1:
         f:spec:
         .: {}
         f:driver:
            .: {}
            f:configMaps: {}
            f:coreLimit: {}
            f:cores: {}
            f:env: {}
            f:envFrom: {}
            f:labels:

# end of fragment 
   ```
</details>

## spark_delete_job {params[number=1.9;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_delete_job]}

Delete the Spark job with the specified name.

Required token role: `Administrator` or `User`. [More about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.9.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_delete_job-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`job_name`

(required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark job name.

Spark job names can be obtained using the [spark_jobs_list](#mlspark-library-reference-spark-jobs-spark_jobs_list) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.9.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_delete_job-result]}

No return value.

### Method signature and usage example {params[number=1.9.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_delete_job-signature]}

<details>
<summary>Method signature</summary>


```python
spark_delete_job(cluster_id: str,
                 job_name: str,
                 **kwargs
                ) -> None
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain form. Use environment variables, secret storage, or other tools for handling sensitive data. [More about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator`  or `User` role, if not already done.
1. Create an `example.py` file with the Python code of the Spark job, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id
   JOB_NAME = "pi-spark-job-5"

   client_manifest = mlp.get_default_manifest(
      cluster_id=CLUSTER_ID, 
      job_name=JOB_NAME)

   mlp.spark_submit_job(
      cluster_id=CLUSTER_ID,
      manifest=client_manifest,
      pycode_file_path="example.py")
   
   mlp.spark_delete_job(
      cluster_id=CLUSTER_ID,
      job_name=JOB_NAME)
   ```

   The Spark job named `pi-spark-job-5` will be deleted. This can be verified using the [spark_jobs_list](#mlspark-library-reference-spark-jobs-spark_jobs_list) method.
</details>

## spark_events {params[number=1.10;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_events]}

Get the list of events of a Managed Spark cluster.

Required token role: `Administrator` or `User`. [More about token roles](../../authz#mlspark-library-authz).

### Method arguments {params[number=1.10.1;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_events-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark cluster ID.

The list of Managed Spark clusters and their IDs can be obtained using the [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) method</p></td>
</tr>
</tbody>
</table>

### Return value {params[number=1.10.2;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_events-result]}

An object of the `K8sSparkEventsList` class with the list of events of the Managed Spark cluster.

### Method signature and usage example {params[number=1.10.3;position=prefix;anchor=mlspark-library-reference-spark-jobs-spark_events-signature]}

<details>
<summary>Method signature</summary>


```python
spark_events(cluster_id: str,
             **kwargs
            ) -> mlplatform_client.serializers.spark_proxy.K8sSparkEventsList
```
</details>

<details>
<summary>Example of using the method</summary>


<err>



For simplicity, the access token value is specified directly in the Python script example.

When working in a production environment, do not handle tokens in plain form. Use environment variables, secret storage, or other tools for handling sensitive data. [More about tokens](../../authz#mlspark-library-authz).

</err>

1. [Install the library](../../install#mlspark-library-install), if not already done.
1. [Create an access token](../../authz#mlspark-library-authz) with the `Administrator` or `User` role, if not already done.
1. Run the Python script:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<access token value>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id

   events = mlp.spark_events(
      cluster_id=CLUSTER_ID)
   
   print(events)
   ```

   Information about the events of the Managed Spark cluster will be displayed, which can be used to search for errors and assess the current state of the cluster. Example of a partial output:

   ```txt
   2024/07/05 07:09:26 Job=pi-spark-job-5-driver NORMAL Pod Successfully assigned default/pi-spark-job-5-driver to oa-spark-k8s-3-working-group-1
   2024/07/05 07:09:26 Job=pi-spark-job-5-driver WARNING Pod MountVolume.SetUp failed for volume "spark-conf-volume-driver" : configmap "spark-drv-4a7a979081b9ee79-conf-map" not found
   2024/07/05 07:09:28 Job=pi-spark-job-5-driver NORMAL Pod Pulling image "k8s-XXXX.ml.msk.vkcs.cloud/spark-py:3.4.1"
   2024/07/05 07:09:29 Job=pi-spark-job-5-driver NORMAL Pod Successfully pulled image "k8s-XXXX.ml.msk.vkcs.cloud/spark-py:3.4.1" in 591.586938ms (591.59893ms including waiting)
   2024/07/05 07:09:29 Job=pi-spark-job-5-driver NORMAL Pod Created container spark-kubernetes-driver

# end of fragment
   ```
</details>