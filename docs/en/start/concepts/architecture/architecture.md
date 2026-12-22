# VK Cloud Architecture {params[number=1;position=prefix;anchor=architecture]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Cloud is a cloud platform that provides network access to computing resources (virtual machines, databases, storage, and other services) on a "pay as you go" basis: you are charged only for the resources you consume.

You rent virtual resources hosted in VK [data centers](#architecture-az). This eliminates the need to spend money on purchasing and maintaining your own physical servers, and also gives you access to VK Cloud technical support.

## Deployment models {params[number=1.1;position=prefix;anchor=architecture-deployment-models]}

VK Cloud offers the following deployment models:

- **Public Cloud** — a cloud deployment model in the form of a multi-tenant platform with shared resources (servers, storage, networks). User data is isolated from each other through virtualization, but can physically reside on the same servers. VK Cloud manages the infrastructure, including data center maintenance, hardware procurement, fault tolerance, and network management.

   Advantages: scalability, pay-as-you-go billing, access to new technologies.

- **Private Cloud** — a deployment model in which resources are allocated separately for each client (usually organizations). Employees of one organization can share its infrastructure, but sharing physical and virtual resources between different organizations is excluded. In a private cloud, it is the client (organization) who controls and maintains the underlying infrastructure.

   Advantages: complete data isolation and control, enhanced security. For more information about Private Cloud from VK, see the [Private installations](/en/on-premises) portal.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Characteristic</th>
<th class="tableblock halign-left valign-top"> Public Cloud</th>
<th class="tableblock halign-left valign-top"> Private Cloud</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Deployment</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Automatic</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Manual configuration for your specific needs</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Infrastructure maintenance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> You</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Resources</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Scalable</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Limited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cost</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Pay as you go</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Subscription fee</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Investment</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Minimal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> High</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Data access</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> You and VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Only you</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Security</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Provided](https://cloud.vk.ru/cloud-platform/certificates/) by VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> You configure the required security level yourself based on certified VK Cloud products</p></td>
</tr>
</tbody>
</table>

## Cloud service delivery models {params[number=1.2;position=prefix;anchor=architecture-delivery-models]}

VK Cloud can host virtualization, monitoring, container, and data storage services. The architecture is based on four groups of services:

- **Infrastructure as a Service (IaaS)**. IaaS services are built on top of [OpenStack](https://www.openstack.org/software) and in-house developed components. They manage dynamic resource allocation, scaling, and fault tolerance. They are hosted in the same cloud data center as PaaS services. IaaS provides basic components: virtual servers, networking, data storage, and access to dedicated hardware.

   <details>
   <summary>List of IaaS services</summary>


  - [Cloud Servers](../../../computing/iaas#iaas) — provides virtual machines with the ability to use public IP addresses and a 1 Gbit/s communication channel with unlimited traffic (virtual machines with NVIDIA GPU are also available). It is responsible for resource virtualization and integration and uses the KVM hypervisor.
  - [VK Object Storage](../../../storage/s3#s3-main) — provides S3-compatible object storage. The storage workload is distributed across all storage nodes. You can deploy storage with a customizable architecture.
  - [Cloud Networks](../../../networks/vnet#vnet) — provides network interaction within the selected [project](../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) using SDN (Software Defined Network) technology. It runs on OpenStack Neutron and on in-house developed software — Sprut. It includes the following components:

    - [DNS](../../../networks/dns#dns) — supports public and private DNS that provides name resolution for VK Cloud platform services.
    - [CDN](../../../networks/cdn#cdn) — organizes content delivery from your servers to users with minimal latency.
    - [Load Balancer](../../../networks/balancing/concepts/about#balancing-load-balancer) — distributes the load on the infrastructure, ensuring fault tolerance and flexible application scaling.
    - [AntiDDoS](../../../security/firewall-and-protection-ddos#firewall-and-protection-ddos-antiddos) — filters incoming traffic to VK Cloud resources deployed in the project to block DDoS attacks.
    - [WAF](../../../security/firewall-and-protection-ddos#firewall-and-protection-ddos-waf) (Web Application Firewall) — configures rules for filtering inbound and outbound traffic to detect and block network attacks.

  
   </details>

- **Platform as a Service (PaaS)**. These include open source solutions (Kubernetes) and solutions from technology partners. Built-in monitoring of VK Cloud services and individual entities is supported. The PaaS model is built on top of IaaS. It does not require managing the underlying infrastructure, including hardware and operating systems, and allows you to focus entirely on developing and managing applications.

  <details>
  <summary>List of PaaS services</summary>


  - [Managed Containers](../../../kubernetes#kubernetes) — allows you to create and manage Kubernetes clusters in which you can run services and applications.
  - [Cloud Databases](../../../dbs/dbaas#dbaas-dbaas) — provides scalable DBMSs: MySQL, PostgreSQL, ClickHouse, MongoDB, Redis, Tarantool, OpenSearch, Arenadata DB based on Greenplum.
  - [Managed Spark](../../../ml/spark-to-k8s#mlspark) — offers distributed batch and stream data processing, Machine Learning, and analytics capabilities.
  - [Cloud ML Platform](../../../ml/mlplatform#mlplatform) — supports services for the full ML development cycle.
  - [Cloud Alerting](../../../monitoring-services/alerting#alerting) — configures notifications about changes in key metrics of VK Cloud services.
  - [Cloud Logging](../../../monitoring-services/logging#logging) — aggregates and analyzes logs of services in VK Cloud.
  - [Cloud Monitoring](../../../monitoring-services/monitoring#monitoring) — provides monitoring of metrics specific to PaaS services, for example, analytics on K8s container pods, PostgreSQL DBMS transaction statistics.
  - [Cloud Desktop](../../../computing/cloud-desktops#cloud-desktops) — managed virtual workstations accessible from anywhere in the world.
  - [Managed Kafka](../../../data-platform/kafka#kafka) — provides real-time data exchange between different modules of IT systems.
  - [Managed Flink](../../../data-platform/flink#flink) — stream processing and transfer of data from sources to target systems.
  - [Managed Trino](../../../data-platform/trino#trino) — an SQL engine for processing big data from remote sources.
  - [Marketplace](../../../applications-and-services/marketplace) — allows you to quickly deploy web development and administration environments based on virtual machines. It includes applications such as OpenVPN, VK Testers, Redash, Grafana, Milvus, Nexus, Joomla, WordPress, and others.

  
  </details>

- **Software as a Service (SaaS)**. Ready-to-use software available by subscription over the internet. It does not require infrastructure or platform management. An example of a SaaS service in VK Cloud is [1C:Ready Workplace](../../../applications-and-services/1cgrm#1cgrm). The service provides resources and software for deploying [1C services](../../../applications-and-services/1cgrm/concepts/about#1cgrm-description).

- **Common&Security services** ensure secure user operation and support the role-based model when using VK Cloud resources.

  <details>
  <summary>List of Common&Security services</summary>


  - [Billing](../../../intro/billing#billing) — tracks resource usage and controls expenses, generates financial reports, and ensures interaction with payment systems when paying for services.
  - [Cloud Audit](../../../monitoring-services/event-log#event-log) — creates an audit log of user actions in VK Cloud.
  - IAM — manages authentication and authorization of users and services in conjunction with Keystone.
  - Monitoring — provides monitoring of cloud services and user applications.
  - Keystone — provides client authentication via API, service discovery, and distributed multi-tenant authorization.

  
  </details>

The overall diagram of VK Cloud components and services is shown below.

<img src="assets/vkcloud_architecture.png" alt="VK Cloud architecture" class="pp-img--align-left pp-img-noBorder" />

## Ways to manage VK Cloud services {params[number=1.3;position=prefix;anchor=architecture-control-methods]}

Cloud services are managed using the API. Users interact with the API through one or more [tools](../../../tools-for-using-services#tools-for-using-services):

  - the VK Cloud management console;
  - OpenStack CLI;
  - Terraform with a dedicated provider.

VK Cloud provides [technical support](../../support/support-info#support-info) for its services. Partner solutions (for example, AntiDDoS, WAF) are supported jointly with the partner.

## Fault tolerance {params[number=1.4;position=prefix;anchor=architecture-fault-tolerance]}

Physical fault tolerance is achieved by hosting VK Cloud in three Tier III data centers in Russia. This placement guarantees data center SLA maintenance above 98% with an overall [SLA](../../support/sla#support-sla) of 99.95%.

Network fault tolerance is ensured by connecting data centers via routes with a bandwidth of 200 Gbit/s. Each server is connected to backbone providers through two independent channels, via two routers.

Logical fault tolerance is implemented using availability zones, which are grouped into [regions](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions).

<info>



You can check the status of availability zones, services, and VK Cloud infrastructure on the [Service status](https://status.msk.cloud.vk.ru) page.

</info>

### Availability zones {params[number=1.4.1;position=prefix;anchor=architecture-az]}



Each availability zone contains one or more data centers where cloud infrastructure objects are physically located. In VK Cloud, an availability zone corresponds to a separate Tier III data center. VK Cloud provides the following availability zones:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Region</th>
<th class="tableblock halign-left valign-top"> Availability zone</th>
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

Availability zones within one region are connected via a redundant dedicated high-bandwidth, low-latency fiber-optic network for high-speed data transfer between zones.

## Security {params[number=1.5;position=prefix;anchor=architecture-security]}

The security of VK Cloud is ensured by continuous monitoring of VK Cloud services and external audits. The VK Cloud information system is [certified](https://cloud.vk.ru/cloud-platform/certificates) in accordance with the requirements of Order No. 21 of the FSTEC of Russia for working with personal data.

The infrastructure of availability zones in all VK Cloud regions is [protected](../../../intro/it-security/compliance-152fz#it-security-compliance-152fz) in accordance with the Russian Federal Law "On Personal Data" No. 152-FZ.

For more information, see the [Platform security](../../../intro/it-security#it-security) section.

## Migration to VK Cloud {params[number=1.6;position=prefix;anchor=architecture-migration]}

VK Cloud supports migration using [third-party software](../../../intro/migration#migration) or [platform tools](../../../intro/migration/migrate-hstx-mr#migration-migrate-hstx-mr). Transferring virtual resources is more cost-effective due to the implementation of services based on OSS solutions (Open Source Solutions).