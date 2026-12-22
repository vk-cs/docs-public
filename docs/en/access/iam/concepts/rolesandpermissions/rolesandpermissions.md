# Role-based access control model {params[number=1;position=prefix;anchor=iam-concepts-rolesandpermissions]}

Immediately after creating a [project](../../../../tools-for-using-services/account/concepts/projects), it contains only one user — its owner. This user can [invite](../../../../tools-for-using-services/account/instructions/project-settings/invite) other members to the project by assigning them roles and permissions. Roles and permissions define the rights available to a user when working with the functionality of the management console and with cloud services.

*A role* is a specific set of permissions to perform operations with VK Cloud resources.

*A permission* allows a user to perform only one operation in a specific service or component.

You can find the full list of roles and permissions in the reference guides:

- [Roles reference](../roles-reference).
- [Permissions reference](../permissions-reference).

Each role and each permission has:

- a name in the management console, which is used to assign or remove the role via the graphical interface;
- a technical name, which is used to manage the project and services via [API](../../../../tools-for-using-services/api) and [Terraform](../../../../tools-for-using-services/terraform).

<details>
<summary>Examples</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Name in the management console</th>
<th class="tableblock halign-left valign-top"> Technical name</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Project owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_owner`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Billing administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_admin_billing`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Domain group management</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `domain_groups_modify`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> View Kafka instance property</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dp_kafka_instances_view`</p></td>
</tr>
</tbody>
</table>
</details>

The same user can be a member of multiple projects and have different roles and permissions in them. A single member can be assigned multiple roles and permissions within one project; in this case, the rights are cumulative.

In addition to users, [service accounts](../service-accounts) can also be added to a project; they are intended for interaction between programs and services. Any roles and permissions can be assigned to СУЗ, except for the `Project owner` role.

You can [view](../../instructions/access-manage) the list of project members and the roles and permissions assigned to them on the **Access management** page of the management console.

Some services have special sets of rights. Below are such sets of rights and how they relate to VK Cloud roles.

## Permissions in Cloud Logging {params[number=1.1;position=prefix;anchor=roles_logging]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Roles</th>
<th class="tableblock halign-left valign-top">Viewing logs and service configuration</th>
<th class="tableblock halign-left valign-top">Editing log settings</th>
<th class="tableblock halign-left valign-top">Creating service users and names</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Superadministrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">User access administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Billing administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Viewer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM administrator, junior VM administrator, VM operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network security administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Internal network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes administrator, auditor, operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Permissions in Cloud Monitoring {params[number=1.2;position=prefix;anchor=roles_monitoring]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Roles</th>
<th class="tableblock halign-left valign-top">Viewing dashboards</th>
<th class="tableblock halign-left valign-top">Viewing Prometheus metrics</th>
<th class="tableblock halign-left valign-top">Recording in monitoring system</th>
<th class="tableblock halign-left valign-top">Creating and editing dashboards</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Superadministrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">User access administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Billing administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Viewer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM administrator, junior VM administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network security administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Internal network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes administrator, auditor, operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Permissions in Cloud Audit {params[number=1.3;position=prefix;anchor=roles_audit]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Roles</th>
<th class="tableblock halign-left valign-top">Viewing events</th>
<th class="tableblock halign-left valign-top">Downloading data</th>
<th class="tableblock halign-left valign-top">Setting service</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All events of a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Superadministrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All events of a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All events of a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">User access administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All the IAM service events and all his/her actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Billing administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All the Billing service events and all his/her actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Viewer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All events of a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM administrator, junior VM administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All events of a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All the Cloud Network service events and all his/her actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network security administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Internal network administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes administrator, auditor, operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> All the Managed Containers service events and all his/her actions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Permissions in Managed Containers {params[number=1.4;position=prefix;anchor=roles_permissions_kubernetes]}

The following user roles are intended for working with the [Сontainers service](/en/kubernetes/mk8s):

- Kubernetes administrator
- Kubernetes operator
- Kubernetes auditor

The operations available to Kubernetes administrator are also available to Project owner, Superadministrator, and Project administrator.

For other roles these operations are unavailable.

For Kubernetes clusters of version 1.23 and later, the role of a Kubernetes administrator, operator, or auditor also defines the internal [Kubernetes role](/en/kubernetes/mk8s/concepts/access-management#kubernetes-roles-relation) (`admin`, `edit`, or `view`) assigned to the user.

<info>



Some of the actions below are available only in the certain state of a cluster. For example, installing or deleting an add-on is possible only when a cluster is running.

</info>

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock"> Operations</p></td>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock"> Roles</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes operator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kubernetes auditor</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Viewer</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Create a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Start a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Stop a cluster</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Show information about a cluster and node groups</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Get kubeconfig</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Get the secret to access the Kubernetes Dashboard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Update version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Change the virtual machine type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Change the size of the Prometheus disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Add a node group</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete a node group</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Change scaling settings</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Change Labels and Taints</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Install and delete an add-on</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Permissions in Security Gate {params[number=1.5;position=prefix;anchor=roles_security_gate]}

The [Security Gate](https://cloud.vk.com/security-gate) service in the management console is available for the following roles:

-   `Project owner`
-   `Superadministrator`
-   `Project administrator`
-   `Network security administrator`
-   `Internal network administrator`
-   `Virtual machine administrator`
-   `Junior VM administrator`
-   `Virtual machine operator`
-   `Viewer`

The Security Gate service is not available for any other roles.
