# Access management {params[number=1;position=prefix;anchor=iaas-concepts-iam]}



<info>


This article was translated with the help of artificial intelligence.

</info>

To differentiate permissions for [invited](../../../../tools-for-using-services/account/instructions/project-invitation#tools-account-project-invitation) members of a [project](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) or [service accounts](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts), Cloud Servers uses a unified identity and access management service — [IAM](../../../../access/iam#iam). Access can be managed centrally from the VK Cloud personal dashboard.

The list of actions available to a project member in the Cloud Servers service is determined by:

- [Basic role](#iaas-concepts-iam-basic-roles) — defines the user's permissions at the level of all VK Cloud services.
- [Special role](#iaas-concepts-iam-special-roles) — defines the user's permissions at the level of individual VK Cloud services.

Configuring individual [permissions](../../../../access/iam/concepts/permissions-reference#iam-permissions-reference) for Cloud Servers is not supported.

Roles can only be [assigned](../../../../access/iam/instructions/access-manage#iam-access-manage-user-role-edit) by project members with the `Project Owner`, `Superadministrator`, and `User Administrator (IAM)` roles. When choosing roles, follow the principle of least privilege: the user should have only the permissions without which their tasks cannot be performed.

## Basic roles {params[number=1.1;position=prefix;anchor=iaas-concepts-iam-basic-roles]}

The basic roles `Project Owner`, `Superadministrator`, and `Project Administrator` grant full access to all Cloud Servers operations; there is no need to configure individual roles.

### mcs_owner {params[number=1.1.1;position=prefix;anchor=iaas-concepts-iam-basic-roles-mcs_owner]}


Name in the management console: `Project owner`.

The role with the maximum set of permissions in the project. The role is automatically assigned to the user who created the project themselves, or for whom the project was automatically created upon account registration.

A project can have only one owner. This role cannot be assigned manually or invited to.



















### mcs_co_owner {params[number=1.1.2;position=prefix;anchor=iaas-concepts-iam-basic-roles-mcs_co_owner]}



Name in the management console: `Super administrator`.

A role that grants permissions to manage all project resources. This role can only be assigned to a user by the project owner.


















### mcs_admin {params[number=1.1.3;position=prefix;anchor=iaas-concepts-iam-basic-roles-mcs_admin]}




Name in the management console: `Project administrator`.

A role that grants permissions to manage all project resources except user groups and the balance.

















### mcs_admin_security {params[number=1.1.4;position=prefix;anchor=iaas-concepts-iam-basic-roles-mcs_admin_security]}





Name in the management console: `User administrator (IAM)`.

A role designed for managing project members on the access management page. The user administrator can invite members to the project and remove them from it, and edit the roles assigned to members. Services and project balance information are not available for this role.

In the Cloud Logging service, the role allows viewing logs.

In the Cloud Monitoring service, the role allows viewing dashboards.

In the Cloud Audit service, the role allows viewing IAM service events and the user's own actions.
















### mcs_viewer {params[number=1.1.5;position=prefix;anchor=iaas-concepts-iam-basic-roles-mcs_viewer]}






Name in the management console: `Observer`.  

A role that grants permissions to view most of the information about the project and resources, but does not have permissions to create or modify them.

In the Cloud Logging service, the role allows viewing logs.

In the Cloud Monitoring service, the role allows viewing dashboards.

In the Cloud Audit service, the role allows viewing all project events and exporting this data.

In the Managed Containers service, the role allows viewing information about the cluster and node groups and obtaining a secret for access to Headlamp.















## Special roles {params[number=1.2;position=prefix;anchor=iaas-concepts-iam-special-roles]}

Several [special roles](../../../../access/iam/concepts/roles-reference#iam-roles-reference-special) are available for the Cloud Servers service, which can be used together with a [basic role](../../../../access/iam/concepts/roles-reference#iam-roles-reference-basic) or on their own.

### mcs_admin_vm {params[number=1.2.1;position=prefix;anchor=iaas-concepts-iam-special-roles-mcs_admin_vm]}

















Name in the management console: `Virtual machine administrator`.

The role grants full access to manage virtual machines in Cloud Servers, including creation, modification, and deletion. Full access to manage networks in Cloud Network is also granted.

Cannot configure virtual machine backups using Cloud Backup.

In the Cloud Logging service, the role allows viewing logs and generating credentials.

In the Cloud Monitoring service, the role allows viewing, creating, and editing dashboards, as well as writing to the monitoring system.

In the Cloud Audit service, the role allows viewing all project events.




### mcs_admin_vm_junior {params[number=1.2.2;position=prefix;anchor=iaas-concepts-iam-special-roles-mcs_admin_vm_junior]}


















Name in the management console: `Junior VM administrator`.

A role with the same privileges as the `mcs_admin_vm` role, but without the ability to manage security groups in Cloud Network.

In the Cloud Logging service, the role allows viewing logs and generating credentials.

In the Cloud Monitoring service, the role allows viewing, creating, and editing dashboards, as well as writing to the monitoring system.

In the Cloud Audit service, the role allows viewing all project events.



### mcs_operator_vm {params[number=1.2.3;position=prefix;anchor=iaas-concepts-iam-special-roles-mcs_operator_vm]}



















Name in the management console: `VM operator`.

The role is used only for working with already created Cloud Servers virtual machines and Cloud Networks networks:

- starting or stopping VMs;
- working with VMs via the VNC console;
- connecting to VMs via SSH or RDP;
- viewing VM parameters and network settings.

In the Cloud Logging service, the role allows viewing logs.

In the Cloud Monitoring service, the role allows viewing dashboards and writing to the monitoring system.

The role does not grant access to the Cloud Audit service.
