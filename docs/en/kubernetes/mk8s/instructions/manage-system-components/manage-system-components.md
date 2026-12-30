You can view the status of Kubernetes cluster [system components](/en/kubernetes/mk8s/concepts/system-components) and change their settings in the management console.

<warn>


You can manage system components in clusters of [version 1.33](/en/kubernetes/mk8s/concepts/versions/version-support) and higher. For existing clusters, this functionality becomes available only after you [update](/en/kubernetes/mk8s/instructions/update) the cluster version.

</warn>

## View status of system components {params[anchor=view]}



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.
1. Go to the **System Components** tab.

The tab displays the list of cluster system components with their current status:


- `Pending` — the settings are accepted. After they apply successfully, the component switches to the `Running` status.
- `Running` — the system component is configured correctly and runs in the cluster.
- `Failed` — Managed Containers could not apply the settings, or the settings made the component inoperable. You receive an error message with the reason. Managed Containers automatically restores the last working configuration of the system component within a few minutes.

## Configure parameters {params[anchor=configure]}

<warn>


Changing parameters might affect the stability of the cluster. If the cluster does not work correctly after the changes, adjust the values or [reset](#reset-one) the system component to the default settings.

</warn>



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.
1. Go to the **System Components** tab.
1. Click **Configure** for the required system component.
1. Change the values of the available parameters. Their detailed descriptions are available in [Cluster system components](/en/kubernetes/mk8s/concepts/system-components).
1. Click **Save**.

Before VK Cloud applies the changes, it validates the new values. Depending on the validation result, Managed Containers acts as follows:

- If the values are incorrect, VK Cloud does not apply the changes, the settings remain the same, and you receive a notification with the reason. Correct the values and save them again.
- If the values are correct, but VK Cloud cannot apply the settings, or they make the component inoperable, the component gets the `Failed` status, and Managed Containers restores its last working configuration.

The **System Components** tab displays the current status.

## Reset component to default settings {params[anchor=reset-one]}



1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select) where the required cluster is located.
1. Go to the **Kubernetes clusters → Kubernetes Clusters** section.
1. Click the name of the required cluster.
1. Go to the **System Components** tab.
1. Click **Configure** for the required component.
1. Click **Reset to default**.
