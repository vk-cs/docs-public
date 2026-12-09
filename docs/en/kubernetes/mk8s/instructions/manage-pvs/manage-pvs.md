In the Managed Containers service, you can manage [persistent volumes (PVs)](/en/kubernetes/mk8s/reference/pvs-and-pvcs) created for Kubernetes clusters: delete them or move them from the [service project](/en/kubernetes/mk8s/concepts/cluster-generations#service-projects) managed by the VK Cloud platform to a user project. Moving a PV lets you keep access to its data when you delete the cluster. For more details about PVs in clusters, see [Storage in a cluster](/en/kubernetes/mk8s/concepts/storage#pv-disks).

You can only move or delete a PV if it is not connected to a node group. If it is, the node group to which it is connected is displayed for the PV in the **Attached to** column in the **Kubernetes clusters** → **PV disks** section.

## Moving PVs from a service project to a user project

{note:warn}
Once you move a PV to a user project, you cannot move it back to the [service](/en/kubernetes/mk8s/concepts/cluster-generations#service-projects) one.
{/note}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to **Kubernetes clusters** → **PV disks**.
1. Move a PV from the service project to a user project using one of the following options:

   - Click ![ ](/ru/assets/more-icon.svg "inline") for the required PV and select the **Move disk to project** option.
   - Select the required PV with a checkbox and click the **Move disk** button.

1. Confirm the operation. 

Once you move the PV, it is no longer available in the **Kubernetes clusters** → **PV disks** section and becomes available in the **Cloud Servers → Disks** section. There, you can [manage](/en/computing/iaas/instructions/volumes) it the same way as any other disk.

## Deleting PVs

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to **Kubernetes clusters** → **PV disks**.
1. Delete a PV using one of the following options:

   - Click ![ ](/ru/assets/more-icon.svg "inline") for the required PV and select the **Delete disk** option.
   - Select the required PV with a checkbox and click the **Delete disk** button.

1. Confirm the operation.
