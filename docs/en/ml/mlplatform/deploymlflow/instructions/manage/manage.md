# Managing the MLflow Deploy instance {params[number=1;position=prefix;anchor=mlflowdeploy-instructions-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The MLflow Deploy instance can be managed via the VK Cloud management console. You can also delete an instance using the [Cloud ML Platform](../../../mlplatform-lib/lib-reference) library or the [MLflow Deployment Client](../../how-to-guides/manage-mlflow-client).

## Changing the virtual machine type {params[number=1.1;position=prefix;anchor=mlflowdeploy-instructions-manage-change-vm-type]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Change virtual machine type**.
1. In the window that opens, select the [category](/en/computing/iaas/concepts/vm/flavor) of virtual machines to filter the list of VM configurations.
1. In the **Virtual machine type** field, select a predefined VM configuration (CPU and RAM).
1. Click **Save**.

## Changing the disk size {params[number=1.2;position=prefix;anchor=mlflowdeploy-instructions-manage-change-disk-size]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Change disk size**.
1. In the window that opens, change the disk size. The minimum value is 50 GB.
1. Click **Save**.

## Stopping and starting an instance {params[number=1.3;position=prefix;anchor=mlflowdeploy-instructions-manage-pause]}

This is a group operation: if necessary, you can stop or start several instances at once by selecting them using checkboxes.

To stop an instance:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Stop the instance in one of the following ways:

    - Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Stop**.
    - Select the instance using a checkbox, then click the **Stop** button.
1. Confirm the action.

To start an instance:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Start the instance in one of the following ways:

    - Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Start**.
    - Select the instance using a checkbox, then click the **Start** button.
1. Confirm the action.

## Restarting an instance {params[number=1.4;position=prefix;anchor=mlflowdeploy-instructions-manage-reload]}

<info>


Restarting involves the correct shutdown of the instance's VM operating system (graceful shutdown).

</info>

This is a group operation: if necessary, you can restart several instances at once by selecting them using checkboxes.

To restart an instance:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Restart the instance in one of the following ways:

    - Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Restart**.
    - Select the instance using a checkbox, then click the **Restart** button.
1. Confirm the action.

## Force restarting an instance {params[number=1.5;position=prefix;anchor=mlflowdeploy-instructions-manage-force-reload]}

If the instance is not responding, use a force restart.

<warn>



A force restart of an instance is equivalent to power cycling. Unsaved data may be lost.

</warn>

To force restart an instance:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Force restart**.
1. Confirm the action.

## Copying the instance link {params[number=1.6;position=prefix;anchor=mlflowdeploy-instructions-manage-copy-link]}

You can share the instance link with other users. Using this link, users will be able to open the instance console and work with it.

To share the instance link:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Copy MLflow link**.

The link will be copied to the clipboard; it corresponds to the instance's DNS name.

## Deleting an instance {params[number=1.7;position=prefix;anchor=mlflowdeploy-instructions-manage-delete]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>Cloud ML Platform library</tab>
<tab>Deployment Client library</tab>
</tablist>
<tabpanel>



This is a group operation: if necessary, you can delete several instances at once by selecting them using checkboxes.

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. Go to the **ML Platform** → **Instances** section.
1. Delete the instance in one of the following ways:

    - Click ![ ](/en/assets/more-icon.svg "inline") for the desired instance and select **Delete**.
    - Select the instance using a checkbox, then click the **Delete** button.
1. Confirm the action.

</tabpanel>
<tabpanel>



Use the [delete_instance](../../../mlplatform-lib/lib-reference#mllib-lib-reference-delete_instance) method.

</tabpanel>
<tabpanel>



Use the [delete_endpoint](../../how-to-guides/manage-mlflow-client#mlflowdeploy-htg-manage-ml-instance-manage-delete_deploy_server) method.

</tabpanel>
</tabs>