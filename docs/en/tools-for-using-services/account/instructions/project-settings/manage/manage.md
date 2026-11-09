# {heading(Project management)[id=tools-account-project-manage]}

{include(/en/_includes/_translated_by_ai_en.md)}

## {heading(Selecting a project)[id=tools-account-project-select]}

1. [Go to](https://msk.cloud.vk.ru/app/) the {var(cloud)} management console.
1. In the page header, click the [project](../../../concepts/projects) name.

   A list of projects where you are a member will open.

1. Select a project. If there are more than five projects in {var(cloud)}, use:

   * search by project ID or name;
   * filter by user roles.

## {heading(Getting project ID)[id=project-pid-view]}

{include(/en/_includes/_project_pid_common.md)}

To get the PID:

{tabs}

{tab(VK Cloud Management Console)}

{include(/en/_includes/_project_pid_tab_lk.md)}

{/tab}

{tab(VK Cloud Account)}

{include(/en/_includes/_project_pid_tab_account.md)}

{/tab}

{/tabs}

## {heading(Changing project name)[id=project-name-edit]}

The project name can be changed at any stage of the project life.

{tabs}

{tab(VK Cloud Management Console)}

{include(/en/_includes/_project_rename_tab_lk.md)}

{/tab}

{tab(VK Cloud Account)}

{include(/en/_includes/_project_rename_tab_account.md)}

{/tab}

{/tabs}

{include(/en/_includes/_project_rename_common.md)}

## {heading(Changing project owner)[id=project-owner-edit]}

A project can have only one owner. After appointing another user as the owner, you will switch with him [roles](/en/access/iam/concepts/rolesandpermissions).

Before changing the owner, make sure the new owner is [added to the list of project members](/en/access/iam/instructions/access-manage) and has accepted the invitation: their activation status in the list should be **Yes**.

If necessary, [untie the payment card](/en/contacts) from the project by contacting [technical support](/en/contacts).

{note:info}

A change of ownership is possible in any state of the project balance.

{/note}

To change the project owner:

{tabs}

{tab(VK Cloud Management Console)}

1. [Go to](https://msk.cloud.vk.ru/app/) the {var(cloud)} management console.

1. Contact [technical support](/en/contacts) on behalf of the current project owner and provide:

    - [project](#project-pid-view) id (PID);
    - the new owner's email address.

1. Make sure that the project ownership has changed. For that, [open](/en/access/iam/instructions/access-manage#iam-access-manage-view-user) the list of project members and verify that the **Project Owner** role is assigned to the new owner. If the new owner has the role of superadministrator, project administrator, or user administrator (IAM), they can check their and your roles in the same way.

{/tab}

{/tabs}

The new owner may need to [link a payment card](/en/intro/billing/instructions/add-card#link_card), if the project does not have a linked card, and [confirm the phone number](/en/intro/start/account-registration).

## {heading(Project conservation)[id=project-freeze]}

If you want to suspend work on a project, mothball the project to stop debiting funds. If the project goes into negative territory, it will be [frozen](../../../concepts/projects#projects-auto-freeze) with subsequent deletion of objects and data.

To preserve the project:

1. Determine which data from the project you want to save:

    1. Click on the user name in the header of the management console page, select **Balance and payments**.
    1. Expand the menu of each service to see the objects in which data is stored and their size.

1. Stop all the VMs that you want to save data from.
1. Transfer or copy all the necessary data.

    For example, [create](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-create) and [export](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-create) disk images of the virtual machines stopped in the previous step.

1. Delete all objects that are charged or occupy disk space — floating IP addresses, disks, buckets, load balancers, and others.

    The full list of such objects is also on the page **Balance and payments**.

    Since the boot disks of virtual machines cannot be deleted separately, [delete](/en/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) VMs.

    Objects that do not consume resources — for example, networks and subnets — can be left in the project.

You will be able to reactivate the project after any period of time by uploading the saved data to it and restoring the infrastructure.

## Transferring objects between projects

You can [transfer disks](/en/computing/iaas/instructions/volumes#move_disk_to_another_project) between projects. This allows you to transfer virtual machines between projects.

Disk transfer is possible only within one region. If the projects are located in different regions, [upload](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-export) locally the disk image and [download](/en/computing/iaas/instructions/images/images-manage#iaas-images-manage-import) it to the new project.

Currently, transferring PaaS service objects between projects is not supported. For example, the virtual machine on which the database was deployed can be moved to another project only as a regular virtual machine. It is not possible to transfer such a virtual machine as a database instance or create a database instance with a disk transferred from another project.

By contacting [technical support](mailto:support@mcs.mail.ru), it is possible to transfer objects:

- floating IP addresses;
- addresses of the [external networks](/en/networks/vnet/concepts/net-types#external_net).

## {heading(Viewing project service prices)[id=project-prices-view]}

{include(/en/_includes/_project_prices.md)}

## {heading(Viewing project SDN)[id=project-sdn-view]}

1. [Go to](https://cloud.vk.com/app/en) your personal VK Cloud account.
1. Open the project settings with one of the following ways:

    - Click the project name in the header of the management console page. Click ![more-icon](/en/assets/more-icon.svg "inline") for the project you need and select **Project settings**.

    - Click the user name in the header of the management console page and select **Project settings**.

1. Go to the **Virtual networks** tab.

There are the default and additional [SDN](/en/networks/vnet/concepts/architecture#sdns_used) of the project, if it is connected. To change the SDN type, contact [technical support](mailto:support@mcs.mail.ru).

## {heading(Deleting a project)[id=project-delete]}

Deleting a project is also possible with a negative balance.

To delete a project:

1. Make sure that you have transferred all the necessary data from the project.
1. Contact [technical support](mailto:support@mcs.mail.ru) on behalf of the project owner, provide in the request the [project ID](#project-pid-view) (PID) and [region](../../../concepts/regions) of the project being deleted.

1. (For legal entities) Specify for what period you need [closing documents](/en/intro/billing/concepts/report).

    You will be contacted to confirm the deletion.

{note:err}

After confirmation, the project and its data are permanently deleted.

{/note}
