VK Cloud is a cloud platform that provides network access to computing resources (virtual machines, databases, storage and other services) on a "pay as you go" basis: the fee is charged only for the resources consumed.

You rent virtual resources hosted in VK [data centers](#architecture-az) instead of maintaining your own physical servers. This minimises management costs and provides you with access to VK Cloud technical support.

## Deployment models

VK Cloud offers the following deployment models:

- **Public Cloud** is a cloud deployment model in the form of a multi-tenant platform with shared resources (servers, storage, networks). One user's data is isolated from another one's via virtualization, but their data can be physically located on the same servers. VK Cloud manages the infrastructure, including data centre maintenance, hardware procurement, fault tolerance, and network management. 

   Advantages: scalability, pay-as-you-go pricing, access to new technologies.

- **Private Cloud** is a deployment model based on which resources are allocated to a single client (usually, it is an organization). In this case, employees within a single organization can share its infrastructure, but physical and virtual resource sharing between different organizations is prohibited. In Private Cloud, it is the client (organization) that controls and maintains the underlying infrastructure.

   Advantages: data isolation and control, enhanced security. For more details on Private Cloud, refer to [Private installations](/en/on-premises).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Feature</th>
<th class="tableblock halign-left valign-top"> Public Cloud</th>
<th class="tableblock halign-left valign-top"> Private Cloud</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Deployment</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Automatic</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Manual adjustment based on your specific requirements</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Infrastructure maintenance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> By VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> By you</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Resources</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Scalable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Pay-as-you-go</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Subscription fee</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Investments</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Minimal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Data access</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> By you and VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> By you only</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Security</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Maintained](https://cloud.vk.com/en/cloud-platform/certificates/) by VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> You configure your desired security level using certified VK Cloud products</p></td>
</tr>
</tbody>
</table>

## Cloud service delivery models

You can use VK Cloud to deploy virtualization, monitoring, container, and data storage services. The architecture is based on four groups of services:

- **Infrastructure as a Service (IaaS)**. IaaS services are based on [OpenStack](https://www.openstack.org/software) and proprietary components. They manage dynamic resource allocation, scaling, fault tolerance, and are hosted in the same cloud data centre as PaaS services. IaaS provides basic components: virtual servers, network, data storage, access to dedicated hardware.

   <details>
   <summary>List of IaaS services</summary>


  - [Cloud Servers](/en/computing/iaas) — provides virtual machines with the ability to allocate public IPs and a 1 GBit/s connection with unlimited traffic (NVIDIA GPU virtual machines are also available). It is responsible for virtualization and resource integration, and uses KVM hypervisor.
  - [VK Object Storage](/en/storage/s3) — provides S3-compatible object storage. The storage workload is shared across all storage nodes. You can deploy storage with a customizable architecture.
  - [Cloud Networks](/en/networks/vnet) — provides networking within the selected [project](/en/tools-for-using-services/account/concepts/projects) using SDN (Software Defined Network) technology. It is built on OpenStack Neutron and custom-developed software — Sprut. The service includes the following components:

    - [DNS](/en/networks/dns) — supports public and private DNS, providing name resolution for the services of the VK Cloud platform.
    - [CDN](/en/networks/cdn) — organizes content transfer from your servers to users with minimal delay.
    - [Load Balancer](/en/networks/balancing/concepts/about) — distributes the load on the infrastructure, providing fault tolerance and flexible scaling of applications.
    - [AntiDDoS](/ru/security/firewall-and-protection-ddos#antiddos "change-lang") — filters traffic coming to VK Cloud resources deployed in the project to block DDoS attacks.
    - [WAF](/ru/security/firewall-and-protection-ddos#waf "change-lang") (Web Application Firewall) — configures rules for filtering incoming and outgoing traffic to detect and block network attacks.

  
   </details>

- **Platform as a Service (PaaS)**. Includes open source solutions (Kubernetes) and solutions of technology partners. Built-in monitoring of VK Cloud services and individual entities is supported. The PaaS model is built on top of IaaS. It does not require management of the underlying infrastructure, including hardware and operating systems, and allows you to devote all your efforts to application development and management.  

  <details>
  <summary>List of PaaS services</summary>


  - [Managed Containers](/en/kubernetes/mk8s) — allows you to create and manage Kubernetes clusters where you can run services and applications. 
  - [Cloud Databases](/en/dbs/dbaas) — provides scalable DBMSs: MySQL, PostgreSQL, ClickHouse, MongoDB, Redis, Tarantool, OpenSearch, Arenadata DB powered by Greenplum.
  - [Managed Spark](/en/ml/spark-to-k8s) — supports distributed batch and stream data processing, machine learning and analytics.
  - [Cloud ML Platform](/en/ml/mlplatform) — supports services for full-cycle ML development.
  - [Cloud Alerting](/en/monitoring-services/alerting) — configures notifications about changes in key metrics of VK Cloud services.
  - [Cloud Logging](/en/monitoring-services/logging) — aggregates and analyzes logs of services in VK Cloud. 
  - [Cloud Monitoring](/en/monitoring-services/monitoring) — provides monitoring of metrics specific to PaaS services, such as analytics on K8s-container pods, and statistics of PostgreSQL DBMS transactions.
  - [Cloud Desktop](/en/computing/cloud-desktops/concepts/about) — managed virtual desktops accessible from anywhere in the world.
  - [Managed Kafka](/en/data-platform/kafka/concepts/about) — provides real-time data exchange between different modules of IT systems.
  - [Managed Flink](/en/data-platform/flink/concepts/about) — stream processing and data transfer from sources to target systems.
  - [Managed Trino](/en/data-platform/trino/concepts/about) — SQL engine for processing big data from remote sources.
  - [Marketplace](/en/applications-and-services/marketplace) — allows rapid deployment of web development and administration environments based on virtual machines. Includes such applications as OpenVPN, VK Testers, Redash, Grafana, Milvus, Nexus, Joomla, WordPress, and others.

  
  </details>

- **Software as a Service (SaaS)**. Ready-made software available by subscription over the internet. Does not require infrastructure or platform management. An example of a SaaS service in VK Cloud is [1C:Ready Workplace](/en/applications-and-services/1cgrm). The service provides resources and software to deploy the following 1C services: Accounting, Salary and Human Resources Management, Company Management.

- **Common&Security services** provide a secure user experience and support a role model when using VK Cloud resources.

  <details>
  <summary>List of Common&Security services</summary>


  - [Billing](/en/intro/billing) — keeps records of resource usage and cost control, generates financial reports, provides interaction with payment systems when paying for services.
  - [Cloud Audit](/en/monitoring-services/event-log) — generates an audit log of user actions in VK Cloud.
  - IAM — manages authentication and authorization of users and services in conjunction with Keystone.
  - Monitoring — provides monitoring of cloud services and user applications.
  - Keystone — provides API-based client authentication, service discovery, and distributed multitenant authorization.

  
  </details>

The general scheme of VK Cloud components and services is shown below.

<img src="assets/vkcloud_architecture.png" alt="VK Cloud architecture" class="pp-img--align-left pp-img-noBorder" />

## Ways to manage VK Cloud services

Cloud services are managed using an API. Users interact with the API through one or more [tools](/en/tools-for-using-services):

  - VK Cloud management console
  - OpenStack CLI
  - Terraform with a separate provider

VK Cloud provides [technical support](/en/intro/start/support/support-info) for it's services. Partner solutions (e.g. AntiDDoS, WAF) are supported together with the partner.

## Fault tolerance {params[anchor=fault_tolerance]}

Physical fault tolerance is implemented by placing VK Cloud in three Tier III reliability level data centers in the Russian Federation. Availability conditions are described at [https://cloud.vk.ru/docs/start/legal/offer/service-level-agreement](/ru/start/legal/offer/service-level-agreement "change-lang").

Network fault tolerance is provided by communication of data centers with routes with a bandwidth of 200 GB/sec. Communication of each server with backbone providers goes through two independent channels, through two routers.

Logical fault tolerance is implemented using availability zones, which are combined into [regions](/en/tools-for-using-services/account/concepts/regions).

<info>



The status of the availability zones, services and infrastructure of VK Cloud can be checked on the [service operation status page](https://status.msk.cloud.vk.com).

</info>

### Availability zones {params[anchor=architecture-az]}



Each availability zone has one or more data processing centers (data centers) where cloud infrastructure objects are physically located. In VK Cloud, the availability zone corresponds to a separate Tier III data center. VK Cloud provides availability zones:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Region</th>
<th class="tableblock halign-left valign-top"> Accessibility zone</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="4"><p class="tableblock">Moscow</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MS1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ME1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`PA2`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Kazakhstan</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`QAZ`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`KTP`</p></td>
</tr>
</tbody>
</table>

Each data center is equipped with independent power supply and cooling systems.

Availability zones within a region are connected using a redundant dedicated high-bandwidth and low-latency fiber network for high data transfer rates between zones.

## Security

VK Cloud security is ensured by constant monitoring of VK Cloud services, conducting external audits. VK Cloud participates in the security audit program [HackerOne](https://www.hackerone.com). Infrastructure [certified](https://cloud.vk.com/cloud-platform/certificates/) FSTEC of Russia for working with personal data.

The infrastructure of all VK Cloud availability zones is protected in accordance with the Federal Law No. 152-FZ on Personal Data.

For more information, see the section [Platform security](/en/intro/it-security).

## Migration to VK Cloud

VK Cloud supports migration using common [third-party software](../../../migration).