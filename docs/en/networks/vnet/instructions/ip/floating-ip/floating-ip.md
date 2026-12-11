You can manage floating IP addresses: view, add and remove them from a project, as well as bind and unbind these IP addresses.

## {heading(Viewing a list of floating IP addresses)[id=vnet-floating-ip-view]}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.

   A list of floating IP addresses will be displayed (**External IP** column).

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. Run the command:

   ```console
   openstack floating ip list
   ```

{/tab}

{/tabs}

## {heading(Adding floating IP address to the project)[id=vnet-floating-ip-add]}

{note:warn}

A floating IP address is randomly assigned from a shared pool.

{/note}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click the **Add IP to project** button.
1. (Optional) Add a description.
1. Click the **Add IP** button.

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. Run the command:

   ```console
   openstack floating ip create ext-net
   ```

{/tab}

{/tabs}

## {heading(Editing floating IP address description)[id=vnet-floating-ip-edit]}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Edit description**.
1. Set the description.
1. Click the **Save** button.

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address for which you want to edit the description.

1. Run the command:

   ```console
   openstack floating ip set <floating IP ID> --description "<new description>"
   ```

{/tab}

{/tabs}

{ifdef(public)}
## {heading(Setting billing labels)[id=vnet-floating-ip-labels]}

{include(/en/_includes/_billing-labels.md)[tags=description]}

{tabs}
{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/) your {var(cloud)} management console.
1. Select the project where the required IP address is located.
1. Go to **Virtual networks** → **IP addresses**.
1. Go to the **Floating IP** tab.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Add billing labels**.
1. Assign a billing label to the floating IP address in one of the following ways:

   {include(/en/_includes/_billing-labels.md)[tags=steps]}

1. Click the **Add** button.

   The added label will be displayed in the **Billing labels** column in the floating IP address row.

{/tab}
{/tabs}
{/ifdef}

## {heading(Bindind a floating IP address)[id=vnet-floating-ip-associate]}

{note:warn}
You can bind a floating IP address only to a port that is located in a subnet connected to a router with access to the same {linkto(../../../concepts/net-types#external_net)[text=external network]} to which the floating IP address belongs.

If the router has no access to an external network, you cannot bind the floating IP address.
{/note}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the floating IP address, for which the **Internal IP** column shows `Unbinded', and select **Bind IP**.

   {note:info}

   Unbound IP addresses also contain a link to the binding in the adjacent column.

   To bind a floating IP to another internal IP, first [unbind](#vnet-floating-ip-disassociate) it from the current one.

   {/note}

1. From the drop-down list, select the OpenStack port with the internal IP address to which you are binding.
1. Click the **Confirm** button.

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to bind to the port.
1. Get the list of ports. Find in the list the port ID of the port to which you want to bind the floating IP address.
1. Run the command:

   ```console
   openstack floating ip set <floating IP address ID> --port <port ID>
   ```

{/tab}

{/tabs}

## {heading(Unbinding floating IP address)[id=vnet-floating-ip-disassociate]}

{note:warn}
Existing floating IP addresses are billed even if they are not assigned to any port. If the unbound floating IP address is no longer needed, {linkto(#vnet-floating-ip-delete)[text=delete]} it.
{/note}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the floating IP address that is bound to the internal IP and select **Unbind IP**.
1. Click the **Confirm** button.

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to unbind from the port.

1. Run the command:

   ```console
   openstack floating ip unset <floating IP address ID> --port
   ```

{/tab}

{/tabs}

## {heading(Removing floating IP address from the project)[id=vnet-floating-ip-delete]}

{tabs}

{tab(Management console)}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the necessary IP address is located.
1. Go to **Virtual networks** → **Floating IP**.
1. Click ![ ](/en/assets/more-icon.svg "inline") for the required floating IP address and select **Remove IP from the project**. To remove multiple IPs at once, select them using the checkboxes and click **Remove IP from project**.
1. Click the **Confirm** button.

{/tab}

{tab(OpenStack CLI)}

1. Make sure the OpenStack CLI is [installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and you can [authorize](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) in it.

1. [Get list of floating IP addresses](#vnet-floating-ip-view). Find in the list the ID of the floating IP address that you want to remove from the project.

1. Execute the command:

   ```console
   openstack floating ip delete <floating IP address ID>
   ```

{/tab}

{/tabs}
