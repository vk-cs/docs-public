If the cluster uses not the latest [supported](/en/kubernetes/mk8s/concepts/versions/version-support) version of Kubernetes, it can be upgraded. At this, a part of its components is also [upgraded](/en/kubernetes/mk8s/concepts/update).

<warn>



- If a [component](/en/kubernetes/mk8s/concepts/update), that is to be updated with the cluster, is deleted, then it is restored during the next cluster update.

- When the cluster is updating, the current CoreDNS [Corefile](https://coredns.io/2017/07/23/corefile-explained/) is overwritten with the new one with default settings.

  If the Corefile has been modified (including at your request to [technical support](/en/contacts)), back it up before updating the cluster.

</warn>

You cannot downgrade to a lower version of Kubernetes when upgrading.

Add-ons do not get updated with cluster updates. If necessary, you can [update](/en/kubernetes/mk8s/instructions/addons/manage-addons#updating_addon_version) them separately after the cluster update.

## Before updating {params[anchor=mk8s-update-prepare]}

1. Examine [the update process](/en/kubernetes/mk8s/concepts/update).
1. Back up the cluster you plan to update, for example, using Velero.
1. Deploy the new cluster from the backup which is identical to the one you plan to update. Update it and verify that all cluster data and applications remain available, and applications behave as expected.
1. In the cluster you are planning to update, ensure there are [enough spare nodes available](/en/kubernetes/mk8s/concepts/update#unavailable-nodes) for Managed Containers to redirect the workload to. Otherwise, applications that run on the nodes that are being updated may not have enough resources.
1. [Set threshold](/en/kubernetes/mk8s/instructions/manage-node-group#configure_node_update) of the number of unavailable worker nodes in the node groups.

## 1. Perform update {params[anchor=mk8s-update-update]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) that contains the required cluster.
1. Go to **Kubernetes Clusters → Kubernetes Clusters**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required cluster and select **Update version**.
1. In the window that appears, select the required version.
1. Review the version changelog.
1. Click the **Change version** button.

</tabpanel>
</tabs>

## 2. (Optional) Reconfigure the IP addresses of the nodes for file shares

Once the cluster is updated, the IP addresses of its nodes change, which can lead to issues when accessing [file shares](/en/computing/iaas/instructions/fs-manage), if used.

To solve this issue:

1. Learn the new IP addresses of the nodes. They are available in the VK Cloud [management console](https://msk.cloud.vk.com/app/en/) in the **Cloud Servers** → **Virtual machines** section in the **Kubernetes instances** block.
1. [Add](/en/computing/iaas/instructions/fs-manage#adding_an_access_rule) these IP addresses to the file share access rules. 