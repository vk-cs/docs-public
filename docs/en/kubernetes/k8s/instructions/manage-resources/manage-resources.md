You can manage resources of a Kubernetes cluster via the UI of the VK Cloud management console. This functionality provides an alternative to performing the same actions via `kubectl` and Kubernetes Dashboard. Examples of commands for creating, changing, and deleting a resource via `kubectl` are available in your management console.

## View a resource {params[anchor=view-resources]}



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.

1. Go to the **Cluster resources** tab. It lists all Kubernetes resources used in the cluster created via the VK Cloud management console or via `kubectl`.


1. Configure the list of resources using the search, grouping, and filtering settings:

   - Search by the resource name.
   - From the drop-down list, select the required resource category. By default, the `Work load` category is selected. Only the resources from the selected category are displayed.
   - From the drop-down list, select the required namespace. By default, all namespaces are displayed.

1. Expand the required section on the page. This opens a list of resources that correspond to the selected settings.

## Create a resource {params[anchor=create-resources]}



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.

1. Go to the **Cluster resources** tab and click the **Create resource** button.
1. Add the resource manifest in the YAML format. For the examples of manifests, refer to the [official Kubernetes documentation](https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/).
1. Confirm the operation.

The resource you add is recognized automatically and becomes available in the list of resources in the respective category. For example, if you add a manifest for PV, it is available in the category **Storage** in the **Persistent Volumes** section.

## Download a resource manifest {params[anchor=download-yaml]}



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.

1. Go to the **Cluster resources** tab.


1. Configure the list of resources using the search, grouping, and filtering settings:

   - Search by the resource name.
   - From the drop-down list, select the required resource category. By default, the `Work load` category is selected. Only the resources from the selected category are displayed.
   - From the drop-down list, select the required namespace. By default, all namespaces are displayed.

1. Expand the required section on the page. This opens a list of resources that correspond to the selected settings.

1. Click ![ ](/en/assets/more-icon.svg "inline") for the required resource and select the **Download yaml** option. This downloads a YAML file with the resource manifest.

## Change details of a resource {params[anchor=edit-resources]}

<warn>


Changing resource details might lead to problems in the cluster.

</warn>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.

1. Go to the **Cluster resources** tab.


1. Configure the list of resources using the search, grouping, and filtering settings:

   - Search by the resource name.
   - From the drop-down list, select the required resource category. By default, the `Work load` category is selected. Only the resources from the selected category are displayed.
   - From the drop-down list, select the required namespace. By default, all namespaces are displayed.

1. Expand the required section on the page. This opens a list of resources that correspond to the selected settings.

1. Click ![ ](/en/assets/more-icon.svg "inline") for the required resource and select the **Edit** option.
1. In the window that opens, change the manifest as you need and save the changes.

## Delete a resource {params[anchor=delete-resources]}

<warn>


Deleting a resource might lead to problems in the cluster.

</warn>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.

1. Go to the **Cluster resources** tab.


1. Configure the list of resources using the search, grouping, and filtering settings:

   - Search by the resource name.
   - From the drop-down list, select the required resource category. By default, the `Work load` category is selected. Only the resources from the selected category are displayed.
   - From the drop-down list, select the required namespace. By default, all namespaces are displayed.

1. Expand the required section on the page. This opens a list of resources that correspond to the selected settings.

1. Click ![ ](/en/assets/more-icon.svg "inline") for the required resource and select the **Delete** option.
1. Confirm the operation.