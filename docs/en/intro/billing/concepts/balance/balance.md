For each new [project](/en/tools-for-using-services/account/concepts/projects), several accounts are created automatically:

- The payment account is an account to which the real money is credited:

  - You can replenish it using one of the available [payment methods](../payment-methods).
  - Funds on it can be [refunded](../../instructions/refund).
  - Funds on it never expire.

- The bonus account is a dedicated account for storing bonuses:

  - You cannot replenish this account, funds can be credited to it by the platform only.
  - Funds on it cannot be refunded.
  - Funds on it can sometimes expire.
  - There can be several bonus accounts. Bonuses are divided into several types, and a corresponding bonus account is created for each type. See [Bonuses](#billing-balance-bonuses) for details.

Payment account status and balance of all bonus accounts are [available](../../instructions/payment) in the header of the [management console](https://msk.cloud.vk.com/app/). The sum of funds on the payment account reflects **Personal balance**, the sum of bonuses on all bonus accounts reflects **Bonus balance**.

<info>



Balance is not displayed in your management console if you have not completed the [registration procedure](/en/intro/start/account-registration).

</info>

## Expenses and negative payment account balance {params[anchor=billing-balance-expenditure]}

The balance starts to be spent after the first chargeable objects are created, such as virtual machines and floating IP addresses.

The bonus account corresponding to the type of created object is debited first. When this bonus account runs out of funds, the money is deducted from the payment account balance, even if there are funds in other bonus accounts. If the payment account balance runs out of funds, the project is automatically [frozen](/en/tools-for-using-services/account/concepts/projects#projects-auto-freeze). The project objects are placed in a queue for deletion, and a corresponding notification is sent to the project owner's email.

<info>



For legal entities that work on a post-payment, a negative payment account balance does not lead to the freezing of the project.

</info>

To resume the services and avoid deleting objects, [top up](../../instructions/payment#making_a_payment) the payment account balance. If the payment account balance becomes positive, the project will be automatically unfrozen within 15 minutes. After defrosting, all objects that have been stopped must be started manually.

## Bonuses {params[anchor=billing-balance-bonuses]}

*Bonuses*, or *bonus points*, are virtual funds credited by the VK Cloud platform to the bonus balance of the project. When paying for services, one bonus point for the Moscow [region](/en/tools-for-using-services/account/concepts/regions) equals one ruble, for the Kazakhstan region — one tenge.

There are different types of bonuses. The type of bonuses corresponds to the services and objects of VK Cloud, which can be paid by these bonuses. For example, bonuses for virtual machines can only be spent to pay for virtual servers.

Bonuses are credited:

- When a new user account is [registered](/en/intro/start/account-registration) on the platform. These sign-up bonuses are credited only once, after services are activated in the [project](/en/tools-for-using-services/account/concepts/projects) that is created for the account. The amount of bonuses depends on the region of the project:

  - Moscow — 5000 bonuses (2000 bonuses to pay for virtual servers and their backups, 3000 bonuses for all other services except CDN, third-party services and licenses, as well as software products from the [Marketplace](https://msk.cloud.vk.com/app/services/marketplace)).
  - Kazakhstan — 24000 bonuses on all services except CDN, third-party services and licenses, as well as software products from the Marketplace.

  <err>

  

  Unspent sign-up bonuses expire in 60 calendar days after the user registration.

  

  </err>

- During some advertising campaigns.
- When paying refunds for the technical failures that occurred through the fault of VK Cloud. See more about refunds in the agreements on the use of the relevant services.

<warn>



In some cases, previously accrued bonuses may be canceled or denied. See more in the [paragraph 8.3 of the VK Cloud Platform Terms of Use](/en/intro/start/legal)

</warn>

## Resource consumption report {params[anchor=consumption-report]}

In VK Cloud, you can [download](/en/intro/billing/instructions/detail#download-report) a resource consumption report in two formats:

- A general report that shows the total amount of expenses for the specified period.

- A granular report. It shows the amount of expenses for each parameter of cloud resources that are consumed by VK Cloud services (for example, RAM, CPU, HDDs, load balancers). For these parameters, the **Resource ID** column displays the resource IDs to which the specified expenses relate. It also shows [billing labels](#billing-details-labels).

  The data in the report is grouped by day.

### Billing labels {params[anchor=billing-details-labels]}

A billing label helps you analyze expenses by resources and split them into logical groups: labels in the report show which part of the expenses belongs to a project, department, customer, or environment.

A label consists of a key — a category by which you group expenses, and a value — a specific indicator within this category. For example, in the `env: dev` label, the `env` key denotes an environment, and the `dev` value denotes a development environment. Using this label, you can view separately the expenses for the resources of this environment in the report.

Resources for which you can set labels:

- [virtual machines](/en/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-labels),
- [disks](/en/computing/iaas/instructions/volumes/volumes-manage#iaas-volumes-manage-labels),
- [Floating IP addresses](/en/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-labels),
- [Kubernetes clusters](/en/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-labels).

For each key, a separate column with its name is created in the report, and the label values are specified in the rows of the corresponding resources.

The label value is displayed in the rows with the resource itself. Labels of VMs and Kubernetes clusters can also be inherited by related resources, for example, VM disks, and then the value is displayed in their rows too. So, for a VM with the `env: dev` label, the report will have the `env` column with the `dev` value in the rows of this VM and its disks.

### Parameters available in the report {params[anchor=billing-details-params]}

<details>
<summary>Parameters available in the report starting Oct 1, 2025</summary>


VM parameters that are created in the services::

- Cloud Servers
- Managed Containers (Kubernetes clusters of the previous generation)
- Cloud Desktop (servers and desktops)
- Arenadata DB as a Service
- ML Platform (services of JupyterHub, MLflow, and MLflow Deploy)
- Cloud Databases
- [Marketplace](https://msk.cloud.vk.com/app/mcs1798875946/services/marketplace) (all services)
</details>

<details>
<summary>Parameters available in the report starting Oct 31, 2025</summary>


Parameters of the following services:

- CDN
- Cloud Monitoring
- DNS

Other parameters:

- Licenses for the software of Microsoft, Astra Linux SE 1.7 «Voronezh», Astra Linux SE 1.7 «Orel», ALT Server 10, RED OS
- Standard load balancers (the service ones are not included)
- Public IP addresses
- File storages
  
</details>

<details>
<summary>Parameters available in the report starting Mar 25, 2026</summary>


Parameters of the following services:

- Managed Containers (Kubernetes clusters of the new generation)
- Managed Spark on ML Platform
- [VK Data Platform](/ru/data-platform) (all services)
  
</details>

You can see the full list of parameters in the [price list](https://cloud.vk.com/pricelist/).
