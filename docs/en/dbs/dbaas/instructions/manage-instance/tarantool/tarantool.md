# Tarantool {params[number=1;position=prefix;anchor=dbaas-tarantool]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Starting, restarting and stopping a DB instance {params[number=1.1;position=prefix;anchor=dbaas-tarantool-start-restart]}

<info>


A DB instance in the **Cluster** configuration cannot be started, restarted or stopped.

</info>

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   <tabs>
   <tablist>
   <tab>Start an instance</tab>
   <tab>Restart an instance</tab>
   <tab>Stop an instance</tab>
   </tablist>
   <tabpanel>
   
   
      
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Start**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Start**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Restart**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Restart**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Perform one of the following actions:

   - Select one or more DB instances using the checkboxes, then click **Stop**.
   - Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Stop**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Getting information about a DB instance and its hosts {params[number=1.2;position=prefix;anchor=dbaas-tarantool-get-info]}

Different information is available for an active and a stopped DB instance.

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   - To view information about a DB instance, click its name.

   - To view information about an individual host of the DB instance, click the host name.

   A page with the information will open.

</tabpanel>
</tabs>

## Managing an external IP address {params[number=1.3;position=prefix;anchor=dbaas-tarantool-ip-management]}

You can assign an external IP address or unbind it at the level of an individual host that is part of a DB instance:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Perform the desired operation:

   <tabs>
   <tablist>
   <tab>Assign an external IP address to a host</tab>
   <tab>Unbind an external IP address from a host</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host and select **Assign external IP**.
   1. Select an existing IP address or the **Add new IP** option from the drop-down list.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired host and select **Unbind external IP**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Vertical scaling {params[number=1.4;position=prefix;anchor=dbaas-tarantool-vertical-scaling]}

In the **Single** configuration, you can change the virtual machine type used by a DB instance host:

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Click ![](../../../../../assets/more-icon.svg "inline") for the DB instance host and select **Vertical scaling**.
1. Select the desired category and virtual machine type.
1. Click **Save size**.

</tabpanel>
</tabs>

## Configuring disk size auto-scaling {params[number=1.5;position=prefix;anchor=dbaas-tarantool-disk-autoscaling]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. Configure auto-scaling of the disk where data is stored:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Perform one of the following actions:

      - Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Edit disk auto-scaling**.
      - Click ![](../../../../../assets/more-icon.svg "inline") for the host of the desired DB instance and select **Edit disk auto-scaling**.

   1. Enable or disable the disk auto-scaling option.
   1. If the auto-scaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   <info>

   
   In this configuration, the disk auto-scaling settings are changed for all hosts included in the DB instance.
   

   </info>

   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Edit disk auto-scaling**.
   1. Enable or disable the disk auto-scaling option.
   1. If the auto-scaling option is enabled, set the maximum disk size.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Deleting a DB instance {params[number=1.6;position=prefix;anchor=dbaas-tarantool-delete-disk]}

<tabs>
<tablist>
<tab>Management console</tab>
</tablist>
<tabpanel>



1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the desired DB instance is located.
1. Go to **Databases** → **Database instances**.
1. To delete a DB instance:

   <tabs>
   <tablist>
   <tab>Single configuration</tab>
   <tab>Cluster configuration</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Click ![](../../../../../assets/more-icon.svg "inline") for the desired DB instance and select **Delete cluster**.
   1. Click **Confirm**.

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>