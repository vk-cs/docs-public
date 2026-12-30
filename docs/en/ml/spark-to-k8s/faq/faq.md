# Frequently asked questions {params[number=1;position=prefix;anchor=mlspark-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

<details>
<summary>What configuration is used for the master node?</summary>


The master node configuration is determined by the cluster operating mode.

- **DEV**: a virtual machine with 2 vCPU and 4 GB RAM will be used for the master node.
- **PROD**: a virtual machine with 6 vCPU and 6 GB RAM will be used for the master node.
</details>

<details>
<summary>Can I connect to the cluster using kubectl or a library?</summary>


To connect to the cluster, use access tokens in the VK Cloud management console or the Cloud ML Platform library. The token creation process is described in detail in the section [Authentication and authorization](../ml-platform-library/authz#mlspark-library-authz).

<err>



Do not use kubectl to connect to the Spark cluster and do not directly modify Kubernetes entities: secrets, namespaces, Deployments, ConfigMaps, Spark Operator settings.

This may cause the application to malfunction.

</err>
</details>

<details>
<summary>How do I access the Spark History Server?</summary>


See the [instructions](../monitoring#mlspark-monitoring-spark-history-server).
</details>

<details>
<summary>How do I access a bucket?</summary>


By default, the Spark cluster has access to the [VK Object Storage](/en/storage/s3) bucket, which is automatically created along with the cluster. To access other buckets, see the [instructions](../instructions/buckets#mlspark-instructions-buckets).
</details>

<details>
<summary>Which monitoring and logging services can be connected to a Spark cluster?</summary>


Spark clusters are connected by default to the following services:

- [Cloud Logging](/en/monitoring-services/logging) — log collection and analysis.
- [Cloud Alerting](/en/monitoring-services/alerting) — sending notifications about changes in key metrics of VK Cloud services.
- [Cloud Monitoring](/en/monitoring-services/monitoring) — resource state tracking using a wide set of metrics.

For more information, see the article [Cluster monitoring](../monitoring#mlspark-monitoring).
</details>