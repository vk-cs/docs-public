## Viewing information about a service instance {params[anchor=marketplace-pr-instance-manage-view]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.

</tabpanel>
</tabs>

Possible service instance statuses:

- **Deploying** — a service instance in the process of deployment.
- **Active** — the service instance has been created or updated, ready for use.
- **Creation error** — failed to create a service instance due to an error.
- **Updating** — an instance of the service in the process of updating the tariff plan or options.
- **Update error** — failed to update the service instance due to an error.
- **Deleted** — the service instance has been deleted.
- **Suspending** — the service instance is in the process of deactivation due to insufficient amount to pay for the use of the service.
- **Suspension error** — the service instance could not be deactivated due to an error.
- **Inactive** — the service instance has been deactivated. The deactivated instance of the service is unavailable for use.
- **Resuming** — service instance in the process of [activation](#marketplace-pr-instance-manage-active).

## Activating a service instance {params[anchor=marketplace-pr-instance-manage-active]}

Activation will be required:

- when [tariffication](../../tariffication) is prepaid;
- after replenishment of the project account, if the service instance was deactivated due to lack of funds.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to **Service properties** tab.
1. Click the **Activate** button.

</tabpanel>
</tabs>

## Editing the tariff plan {params[anchor=marketplace-pr-instance-manage-edit]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to **Tariff plans** tab.
1. Click the **Set up a tariff** button.
1. Specify the new values of the tariff options and click **Connect the tariff** button.

</tabpanel>
</tabs>

## Changing the tariff plan {params[anchor=marketplace-pr-instance-manage-change]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to **Tariff plans** tab.
1. Click the **Choose a tariff** button.
1. Specify the new tariff plan and click **Connect the tariff** button.

</tabpanel>
</tabs>

The update of the service instance will begin, the process may take a long time. If the update has completed with the status **Update error**, [updating access](#marketplace-pr-instance-manage-active) to a service instance.

## Updating access to a service instance {params[anchor=marketplace-pr-instance-manage-update-access]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to the **Service properties** tab.
1. Click the **Update Access** button.
1. Confirm the update of the access parameters.

   An email to update access to the service instance will be sent to the user's email.

</tabpanel>
</tabs>

## Recreating or re-updating a service instance {params[anchor=marketplace-pr-instance-manage-update-service]}

The operation is available if the service instance is in the status **Creation error** or **Update error**.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to the **Service properties** tab.
1. Click the **Retry** button.

</tabpanel>
</tabs>

## Deleting a service instance {params[anchor=marketplace-pr-instance-manage-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to **Marketplace** → **My services**.
1. Open the service instance page by clicking on its name in the list.
1. Go to the **Service properties** tab.
1. Click the **Delete** button.
1. Confirm the deletion.

   The service instance will be deleted, but will remain in the general list.

</tabpanel>
</tabs>
