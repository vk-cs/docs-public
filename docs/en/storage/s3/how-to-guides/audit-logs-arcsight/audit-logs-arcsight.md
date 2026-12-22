# Uploading audit logs to ArcSight SIEM and searching for events {params[number=1;position=prefix;anchor=audit-logs-arcsight]}



<info>


This article was translated with the help of artificial intelligence.

</info>

Using the Cloud Audit service and VK Object Storage, you can configure the transfer of VK Cloud platform audit logs to the ArcSight SIEM system to comply with security policy requirements (PCI DSS, GDPR, 152-FZ). The Cloud Audit service collects security events from VK Cloud cloud services and virtual machines — both from the management layer (who created a bucket, who changed settings) and the data layer — and sends them to ArcSight in CEF (Common Event Format).

The following data is used as an example below:

- IP address of the deployed ArcSight system instance: `192.168.1.100`
- ArcSight port for receiving messages: `514`
- Connection name: `ArcSight-Production`
- Data transfer protocol: `TCP over TLS`
- Test user address: `admin@example.com`
- Test user IP address: `203.0.113.50`

## Preparation steps {params[number=1.1;position=prefix;anchor=audit-logs-arcsight-prepare]}

1. [Make sure](../../../../access/iam/instructions/access-manage#iam-access-manage-view-user) that you have access to the VK Cloud management console with one of the [basic roles](../../../../access/iam/concepts/roles-reference#iam-roles-reference-basic): `Project Owner`, `Superadministrator`, `Project Administrator`, or `Viewer`.

1. Create an account for the VK Object Storage service, if this has not been done yet:
   1. [Go to](https://msk.cloud.vk.ru/app) the VK Cloud management console.
   1. Select a project.
   1. Go to the **Object Storage** → **Accounts** section.
   1. Click the **Add Account** or **Add** button.
   1. Set the account name.
   1. Click the **Create** button.
   1. In the window that opens, copy and save the access key identifier (**Access Key ID**) and the secret key (**Secret Key**).

      <warn>

      
      After closing the window, it will be impossible to restore the secret key. If the key is lost, create a new one.
      

      </warn>

1. Make sure that the ArcSight SIEM system is deployed and available for network connection from VK Cloud.
1. Open the port of your SIEM system to receive messages from VK Cloud. For more details on the required settings, see the official ArcSight documentation.

   <warn>

   
   To use data encryption during transmission, prepare a TLS key in PEM format from your provider. It will be required when configuring a connection with the `TCP over TLS` protocol.
   

   </warn>

1. (Optional) [Create](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) a bucket in VK Object Storage if you need to store the audit log archive. To ensure log immutability, enable [object lock](../../concepts/objects-lock#s3-concepts-object-lock) in strict mode (`COMPLIANCE`).

## 1. Create a SIEM connection in the management console {params[number=1.2;position=prefix;anchor=audit-logs-arcsight-create-connection]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **Monitoring → Event Log** section.
1. Click the **Settings** button and go to the **SIEM** tab.
1. Click the **Create Connection** button.
1. Specify the connection parameters:

   - **Name**: `ArcSight-Production`.
   - **Connection endpoint**: `192.168.1.100:514` — the IP address of your ArcSight SIEM system and the port opened to receive messages from VK Cloud.
   - **Data transfer protocol**: select `TCP over TLS` to encrypt the transmitted data.
   - **TLS key**: paste the TLS key value from your provider in PEM format.
   - **Message format**: select `CEF (Common Event Format)` — the standard format for transferring security events to SIEM systems, including ArcSight. Alternatively, the `RAW (Syslog RFC5424)` format is available.

1. (Optional) Configure message filtering so that only relevant events are sent to ArcSight:

   - **Disabled** — receive information about all events.
   - **System filters** — select events by the **Status** or **Source** parameters. Available values: `Send only selected`, `Send all except`.
   - **Custom query** — create a filter using the [search query language](../../../../monitoring-services/event-log/concepts/search-language#event-log-search-language).

1. Click the **Create** button.
1. Wait for the connection check to complete and click the **Activate** button.

   <info>

   
   Only one SIEM connection can be active. If you activate a new connection, the previous one will be stopped. You will be able to [activate](#audit-logs-arcsight-create-connection) the stopped connection later.
   

   </info>

## 2. Configure event reception in ArcSight {params[number=1.3;position=prefix;anchor=audit-logs-arcsight-configure-arcsight]}

After the connection is activated in VK Cloud, events will start arriving in ArcSight in CEF format via the TCP over TLS protocol.

To receive events in ArcSight, configure SmartConnector (or a similar receiver) to listen for TCP traffic in CEF format on port `514`. The specific steps depend on the ArcSight version and are described in the Micro Focus documentation.

<warn>


Make sure that network rules (firewall, security groups) allow incoming TCP traffic on port `514` from VK Cloud IP addresses.

</warn>

## 3. Configure event filtering for transfer to ArcSight {params[number=1.4;position=prefix;anchor=audit-logs-arcsight-filter]}

To reduce the amount of transferred data and receive in ArcSight only the events relevant to compliance requirements, configure filtering using the Cloud Audit search query language.

1. Go to the **Monitoring → Event Log** section.
1. Click the **Settings** button and go to the **SIEM** tab.
1. Click ![](../../../../assets/more-icon.svg "inline") for the `ArcSight-Production` connection and select **Configure**.
1. In the **Filtering Type** section, select **Custom query** and specify a filter. For example, to transfer only events related to VK Object Storage and critical events:

   ```sql
   resource.type: "s3" OR severity >= WARNING
   ```

   Available filtering parameters:

   | Parameter | Description |
   |---|---|
   | `action` | Event type |
   | `severity` | Event severity: `DEFAULT`, `DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY` |
   | `source.id` | Event source identifier |
   | `source.address` | IP address of the event source |
   | `subject.user_id` | User identifier |
   | `subject.address` | User IP address |
   | `subject.metadata.email` | User email |
   | `resource.id` | Resource identifier |
   | `resource.type` | Resource type |
   | `resource.metadata.service_id` | Service name |
   | `resource.metadata.stream_id` | Object name |
   | `status.code` | Operation execution status code |

1. Click the **Save Changes** button.
1. Wait for the connection check to complete and click the **Activate** button.

## 4. Search for suspicious activity in the event log {params[number=1.5;position=prefix;anchor=audit-logs-arcsight-search]}

The Cloud Audit service provides a [search query language](../../../../monitoring-services/event-log/concepts/search-language#event-log-search-language) for searching for suspicious activity in the event log. Use search queries in the VK Cloud management console to investigate incidents identified in ArcSight or to perform independent analysis.

1. Go to the **Monitoring → Event Log** section.
1. Click the **Search and Filters** button.
1. In the search field, specify a query and click the **Find** button.

Examples of search queries for detecting suspicious activity:

<details>
<summary>Access from a new IP address</summary>


Find all events from the user `admin@example.com` performed from an IP address other than the expected `203.0.113.50`:

```sql
subject.metadata.email: "admin@example.com" AND subject.address <> "203.0.113.50"
```
</details>

<details>
<summary>Critical events and errors</summary>


Find all critical events and events with errors for a specific period:

```sql
severity >= ERROR AND timestamp >= "2025-01-01T00:00:00Z"
```
</details>

<details>
<summary>Events of a specific service</summary>


Find all events related to a specific service, for example IAM:

```sql
source.id=iam AND (subject.address="203.0.113.50" OR status.code=500)
```
</details>

<details>
<summary>Events on a specific resource</summary>


Find all events that occurred on the object with identifier `2278584446` from the specified IP address:

```sql
timestamp > "2025-06-02T15:04:05Z03:00" AND source.address="203.0.113.50" AND resource.metadata.stream_id="2278584446"
```
</details>

<info>


A detailed description of the filtering parameters, comparison operators, and logical operators is provided in the [search query language documentation](../../../../monitoring-services/event-log/concepts/search-language#event-log-search-language).

</info>

## 5. Export events for reporting {params[number=1.6;position=prefix;anchor=audit-logs-arcsight-export]}

To provide reports on compliance with security standards, export the filtered events from the log.

1. Go to the **Monitoring → Event Log** section.
1. [Configure](../../../../monitoring-services/event-log/instructions/view-event-log#event-log-filter) the contents of the list using a search query and filters.
1. (Optional) Sort the list by the event registration time.
1. Click the **Download** button.

   A TSV format file will be downloaded. The entries in the file will be arranged in the order determined by the applied search query, filters, and sorting.

   <warn>

   
   The maximum number of entries in the saved file is 1000.
   

   </warn>

## Verify the operation {params[number=1.7;position=prefix;anchor=audit-logs-arcsight-check]}

1. Perform any action in VK Cloud — for example, [create](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) a test bucket or [upload](../../instructions/objects/upload-object#s3-instructions-upload-object) an object to an existing bucket.

1. Go to the **Monitoring → Event Log** section and make sure the new event has appeared in the log.
1. Check that the event has arrived in ArcSight: open the ArcSight ESM console and find the corresponding entry in CEF format.
1. Make sure that the event parameters (user IP address, action type, time) are displayed correctly in ArcSight.

## Delete unused resources {params[number=1.8;position=prefix;anchor=audit-logs-arcsight-delete]}

The created resources are [billed](../../tariffication#s3-tariffication). If you no longer need them:

1. [Delete the SIEM connection](../../../../monitoring-services/event-log/instructions/siem-integration#event-log-delete-siem-connection) `ArcSight-Production` if it is no longer needed.

1. If a bucket was created in VK Object Storage for storing archived logs, [delete the bucket](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete). Before deleting, make sure that the data stored in it is no longer needed.