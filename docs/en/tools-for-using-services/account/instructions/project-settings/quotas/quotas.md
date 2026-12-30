# Project quota management {params[number=1;position=prefix;anchor=tools-account-project-quotas]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing project quotas {params[number=1.1;position=prefix;anchor=project-view-quotas]}

<tabs>
<tablist>
<tab>Management console</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Quotas for the most frequently used [resources](../../../concepts/resources#tools-account-concepts-resources) are displayed on the main page of the [management console](https://msk.cloud.vk.com/app/en).

To see a more complete list of quotas and find out detailed information about each quota from the list:



1. Click the username in the header of the management console and select **Quotas management** from the drop-down list. The quotas page opens.

   The same page is available if you select **Project settings** and go to the **Quotas** tab.

1. Click ![Information](/en/tools-for-using-services/account/instructions/project-settings/manage/assets/i-icon.svg "inline") to the right of the required quota. This opens a window with the information on the quota: specifically, on which objects and in which services it is spent.

An extended list of quotas for the project can be obtained through the OpenStack CLI. Information about all quotas and the possibilities of increasing them in the section [Quotas and limits](../../../concepts/quotasandlimits).

</tabpanel>
<tabpanel>



To get an extended list of quotas for a project:

1. Make sure that the OpenStack client [is installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install) and that the [required packages are installed](/en/tools-for-using-services/cli/openstack-cli#openstack-install-package).
1. [Authenticate](/en/tools-for-using-services/cli/openstack-cli#openstack-authorize) to the project.
1. Run the command:

    ```console
    openstack quota show
    ```

    <details>
    <summary>Example of command output for the Moscow region</summary>


    ```console
    +----------------------------+--------------------------------------------------+
    | Field                      | Value                                            |
    +----------------------------+--------------------------------------------------+
    | backup-gigabytes           | -1                                               |
    | backups                    | 400                                              |
    | cores                      | 9                                                |
    | fixed-ips                  | -1                                               |
    | floating-ips               | 6                                                |
    | gigabytes                  | 200                                              |
    | gigabytes_ceph             | -1                                               |
    | gigabytes_ceph-hdd         | -1                                               |
    | gigabytes_ceph-ssd         | -1                                               |
    | gigabytes_dev-ceph         | -1                                               |
    | gigabytes_dp1              | -1                                               |
    | gigabytes_dp1-high-iops    | 200                                              |
    | gigabytes_dp1-local-ssd    | -1                                               |
    | gigabytes_dp1-ssd          | -1                                               |
    | gigabytes_ef-nvme          | -1                                               |
    | gigabytes_high-iops        | 200                                              |
    | gigabytes_ko1-high-iops    | 200                                              |
    | gigabytes_ko1-local-ssd    | -1                                               |
    | gigabytes_ko1-local-ssd-g2 | -1                                               |
    | gigabytes_ko1-ssd          | -1                                               |
    | gigabytes_local-ssd        | -1                                               |
    | gigabytes_manila           | -1                                               |
    | gigabytes_ms1              | -1                                               |
    | gigabytes_octavia-hdd      | -1                                               |
    | gigabytes_octavia-ssd      | -1                                               |
    | gigabytes_perf-test        | -1                                               |
    | gigabytes_ssd              | -1                                               |
    | health_monitors            | -1                                               |
    | injected-file-size         | 10240                                            |
    | injected-files             | 5                                                |
    | injected-path-size         | 255                                              |
    | instances                  | 6                                                |
    | key-pairs                  | 100                                              |
    | l7_policies                | -1                                               |
    | listeners                  | -1                                               |
    | load_balancers             | 12                                               |
    | location                   | ...                                              |
    | networks                   | 10                                               |
    | per-volume-gigabytes       | -1                                               |
    | pools                      | 30                                               |
    | ports                      | 120                                              |
    | project                    | b5b7ffd4ef0547e5b222f44555dfXXXX                 |
    | project_name               | mcsXXXXXXXXXX                                    |
    | properties                 | 128                                              |
    | ram                        | 10240                                            |
    | rbac_policies              | 10                                               |
    | routers                    | 12                                               |
    | secgroup-rules             | 200                                              |
    | secgroups                  | 12                                               |
    | server-group-members       | 100                                              |
    | server-groups              | 50                                               |
    | snapshots                  | 200                                              |
    | snapshots_ceph             | -1                                               |
    | snapshots_ceph-hdd         | -1                                               |
    | snapshots_ceph-ssd         | -1                                               |
    | snapshots_dev-ceph         | -1                                               |
    | snapshots_dp1              | -1                                               |
    | snapshots_dp1-high-iops    | -1                                               |
    | snapshots_dp1-local-ssd    | -1                                               |
    | snapshots_dp1-ssd          | -1                                               |
    | snapshots_ef-nvme          | -1                                               |
    | snapshots_high-iops        | -1                                               |
    | snapshots_ko1-high-iops    | -1                                               |
    | snapshots_ko1-local-ssd    | -1                                               |
    | snapshots_ko1-local-ssd-g2 | -1                                               |
    | snapshots_ko1-ssd          | -1                                               |
    | snapshots_local-ssd        | -1                                               |
    | snapshots_manila           | -1                                               |
    | snapshots_ms1              | -1                                               |
    | snapshots_octavia-hdd      | -1                                               |
    | snapshots_octavia-ssd      | -1                                               |
    | snapshots_perf-test        | -1                                               |
    | snapshots_ssd              | -1                                               |
    | subnet_pools               | -1                                               |
    | subnets                    | 10                                               |
    | volumes                    | 10                                               |
    | volumes_ceph               | -1                                               |
    | volumes_ceph-hdd           | -1                                               |
    | volumes_ceph-ssd           | -1                                               |
    | volumes_dev-ceph           | -1                                               |
    | volumes_dp1                | -1                                               |
    | volumes_dp1-high-iops      | 10                                               |
    | volumes_dp1-local-ssd      | -1                                               |
    | volumes_dp1-ssd            | -1                                               |
    | volumes_ef-nvme            | -1                                               |
    | volumes_high-iops          | 10                                               |
    | volumes_ko1-high-iops      | 10                                               |
    | volumes_ko1-local-ssd      | -1                                               |
    | volumes_ko1-local-ssd-g2   | -1                                               |
    | volumes_ko1-ssd            | -1                                               |
    | volumes_local-ssd          | -1                                               |
    | volumes_manila             | -1                                               |
    | volumes_ms1                | -1                                               |
    | volumes_octavia-hdd        | -1                                               |
    | volumes_octavia-ssd        | -1                                               |
    | volumes_perf-test          | -1                                               |
    | volumes_ssd                | -1                                               |
    +----------------------------+--------------------------------------------------+
    ```
    
    </details>

    The value `-1` for the quota means “unlimited”. To find out which resources the quotas from the list correspond to, read the section [Quotas and limits](../../../concepts/quotasandlimits).

1. View quotas for the required OpenStack components installed earlier. For example, to output quotas separately for the `nova` and `cinder` components, run the commands:

    ```console
    nova quota-show
    ```

    ```console
    cinder quota-show <PROJECT_ID>
    ```

    Here `<PROJECT_ID>` is the [project ID](../manage#project-pid-view).

    Quotas for other OpenStack components (`manila`, `octavia`, `trove`, and others) can be viewed with commands from the corresponding packages. The command syntax depends on the component and the client version. If a package has the `quota-show` command, you can find out its syntax by running `<COMPONENT> help quota-show`, for example, `manila help quota-show`. For more details, see the [official OpenStack documentation](https://docs.openstack.org/python-openstackclient/latest/).

</tabpanel>
</tabs>

## Increasing project quotas {params[number=1.2;position=prefix;anchor=project-increase-quota]}

Increasing quotas must be performed on behalf of a user with the project owner [role](/en/access/iam/concepts/rolesandpermissions) using a special web form in the management console:

1. [Go to](https://msk.cloud.vk.com/app/en) VK Cloud Management Console.
1. Click on the user name in the header of the management console and select **Quotas management**.
1. Click the **Add Quotas** button. The quota increase window will appear.
1. If automatic quota increase is available for a project, you will be able to select a request type. Choose one of them:

    - **Quick quota increase** — quota increase in one click, without approval from the manager. Available if all the following conditions are met:

        - The project payments exceed 5000 rubles in the Moscow [region](/en/tools-for-using-services/account/concepts/regions) or 10000 tenge in the Kazakhstan region.
        - The project is at the basic level with minimal quotas.

    - **Automatic quota increase** — quotas will be expanded automatically, without requesting technical support. The value of each quota can be increased by no more than 30% of the current value. Available if all the following conditions are met:

        - One of the billing conditions is met: the amount spent over the last 3 months exceeds 10000 rubles in the Moscow region or 65000 tenge in the Kazakhstan region, or the remaining funds on the balance exceed 8000 rubles in the Moscow region or 52000 tenge in the Kazakhstan region.
        - One of the conditions for the resources ordered in the project is met: 4 or more [virtual machines](/en/computing/iaas/concepts/about#virtual_machines) or 2 or more [load balancers](/en/networks/balancing/concepts/about).
        - Less than 50 [Floating IP addresses](/en/networks/vnet/concepts/ips-and-inet#floating-ip) have been allocated to the project.

    - **Additional resources** — the request will be sent to technical support. Use this if automatic quota increase is not sufficient.

    If there is no request type selection, the quota increase request will be sent to technical support.

1. Select the resource for which you want to increase quotas. To increase quotas for several resource types, click the **Add more** button.

    To remove a resource from the quota increase request, click the ![delete-icon](/en/assets/delete-icon.svg "inline") icon.

1. Confirm your choice using one of the available methods:

    - Click the **Send request** button. A technical support request will be created. Once the request is approved, the user with the project owner role will receive a notification via the linked email address.

    - Click the **Increase** button. Quotas will be increased automatically. This option is only available for projects with automatic quota increases enabled.


<info>



Information about increasing quotas for GeekBrains program participants you can find in [FAQ](../../../faq).

</info>
