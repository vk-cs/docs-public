You can view the status of Kubernetes cluster [system components](/en/kubernetes/mk8s/concepts/system-components) and change their settings in the management console.

{note:warn}
You can manage system components in clusters of [version 1.33](/en/kubernetes/mk8s/concepts/versions/version-support) and higher. For existing clusters, this functionality becomes available only after you [update](/en/kubernetes/mk8s/instructions/update) the cluster version.
{/note}

## {heading(View status of system components)[id=view]}

{include(/en/_includes/_open-cluster.md)}
1. Go to the **System Components** tab.

The tab displays the list of cluster system components with their current status:

{include(/en/kubernetes/_includes/_system_comp_status.md)}

## {heading(Configure parameters)[id=configure]}

{note:warn}
Changing parameters might affect the stability of the cluster. If the cluster does not work correctly after the changes, adjust the values or [reset](#reset-one) the system component to the default settings.
{/note}

{include(/en/_includes/_open-cluster.md)}
1. Go to the **System Components** tab.
1. Click **Configure** for the required system component.
1. Change the values of the available parameters. Their detailed descriptions are available in [Cluster system components](/en/kubernetes/mk8s/concepts/system-components).
1. Click **Save**.

Before VK Cloud applies the changes, it validates the new values. Depending on the validation result, Managed Containers acts as follows:

- If the values are incorrect, VK Cloud does not apply the changes, the settings remain the same, and you receive a notification with the reason. Correct the values and save them again.
- If the values are correct, but VK Cloud cannot apply the settings, or they make the component inoperable, the component gets the `Failed` status, and Managed Containers restores its last working configuration.

The **System Components** tab displays the current status.

## {heading(Reset component to default settings)[id=reset-one]}

{include(/en/_includes/_open-cluster.md)}
1. Go to the **System Components** tab.
1. Click **Configure** for the required component.
1. Click **Reset to default**.
