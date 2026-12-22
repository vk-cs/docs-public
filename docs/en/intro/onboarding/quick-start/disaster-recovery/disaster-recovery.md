# Heistek Acure — Disaster Recovery from Marketplace: protect your services from failures and disasters {params[number=1;position=prefix;anchor=onboarding-disaster-recovery]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The application store extends the capabilities of VK Cloud by offering third-party services for solving various tasks. One such service is [Heistek Acure — Disaster Recovery](https://msk.cloud.vk.ru/app/services/marketplace/v2/apps/service/440568b5-e418-431f-9d43-e54eb20ee05a/latest/info). With it, you can set up Disaster Recovery (DR) — a set of strategies and procedures aimed at restoring the operation of applications, data, and business processes after failures, data center disasters, or human errors.

To configure DR, you connect the service, log in to the Heistek Acure management console, and install agents on the servers that need to be replicated to the backup infrastructure. Data on the primary and backup sites is synchronized regularly.

In case of a primary infrastructure failure, the service is switched to disaster recovery mode automatically or manually. All the necessary services and applications are started on the backup site according to a pre-prepared disaster recovery plan.

Start working with Heistek Acure — Disaster Recovery in any convenient way:

- Use the [guide](#onboarding-disaster-recovery-guide) to connect the service via Marketplace and verify the DR configuration for data recovery.
- Watch the [video](#onboarding-disaster-recovery-video) about data protection with Disaster Recovery.

## Configure DR using a service from Marketplace {params[number=1.1;position=prefix;anchor=onboarding-disaster-recovery-guide]}

After completing all the steps in this guide, you will:

1. [Replicate](#replication) the data of a virtual machine.
1. [Create](#plan_create) a disaster recovery plan.
1. [Start](#plan_start) the plan to prepare the backup infrastructure.
1. [Restore](#infrastructure_restore) the VM in VK Cloud.
1. [Verify](#vm_check) that the restored VM is working properly.


By using the service, you agree to the license agreements of the [Marketplace](/en/start/legal/offer/private-special-conditions/policy-marketplace) and [Hystax Acura — Disaster Recovery](https://хст.рф/terms-of-use) services.




### Preparatory steps {params[number=1.1.1;position=prefix;anchor=onboarding-disaster-recovery-prepare]}

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.




1. [Set up](/en/access/iam/instructions/manage-2fa) two-factor authentication (2FA) for the account on whose behalf the restored infrastructure will be deployed.
1. [Create a VM](/en/computing/iaas/instructions/vm/vm-create#iaas-vm-create) for which recovery will be applied. The `Ubuntu-DR` VM running Ubuntu 18.04 will be used as part of the quick start.
1. [Connect](/en/applications-and-services/marketplace/instructions/pr-instance-add) the Hystax Acura — Disaster Recovery service.

   Wait for the installation to complete — an email with a login and password will arrive. The service will be deployed at https://dr.mcs-cloud.ru (the Hystax Acura console).

### 1. Replicate data {params[number=1.1.2;position=prefix;anchor=replication]}

1. [Sign in](https://dr.mcs-cloud.ru) to the Hystax Acura console using the login and password you received.
1. Click the **Install replication agents** button.
1. At the **Agent selection** step, select **Linux** and click the **Next** button.
1. At the **Agent settings** step, specify the parameters:

   - **Machines group**: `Default`.
   - **Select target Linux distribution**: `Debian/Ubuntu (.deb package)`.
   - **Snapshot driver deployment type**: `DKMS`.

1. Click the **Next** button.
1. Install the agent on the target VM, following the instructions for the Ubuntu distribution.

   <info>

   

   You can install migration agents on a group of VMs with different OSes via Ansible.

   

   </info>

   <details>
   <summary>Ansible manifest for installing agents</summary>


   ```yaml
   - hosts: all
     vars:
       ansible_ssh_pipelining: true

     tasks:
       - name: Generate URL rpm
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=rpm&platform=x64"
           remote_path: /tmp/hlragent.rpm
         when: ansible_os_family == "RedHat"

       - name: Generate URL deb
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=deb&platform=x64"
           remote_path: /tmp/hlragent.deb
         when: ansible_os_family == "Debian"

       - name: Download agent
         get_url:
           url: "{{ download_url }}"
           dest: "{{ remote_path }}"
           mode: 0644
           validate_certs: no
           timeout: 300
         become: yes

       - name: Install Linux Replication Agent from rpm package
         yum:
           name: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "RedHat"

       - name: Install Linux Replication Agent from deb package
         apt:
           deb: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "Debian"

       - name: Remove package file
         file:
           path: "{{ remote_path }}"
           state: absent
         become: yes
   ```

   
   </details>

   After the agent is installed, the `Ubuntu-DR` VM will appear on the main page of the Hystax Acura [console](https://dr.mcs-cloud.ru) with the **Unprotected** status.

1. Expand the `Ubuntu-DR` VM menu in the **Machines Groups** list and select the **Edit Replication schedule** option. In the window that opens, specify the parameters:

   - **Use custom Replication schedule settings**: select the option.
   - **Volume availability zone**: `MS1`.
   - **Volume type**: `CEPH-HDD`.

   <info>

   

   For more information about replication and creating a backup schedule, see the [official Hystax documentation](https://hstx.ru/documentation/disaster-recovery-and-cloud-backup/dr-overview.html#edit-replication-settings-schedule).

   

   </info>

1. Click the **Save** button.
1. Expand the `Ubuntu-DR` VM menu and select the **Start Protection** option.
1. Wait for the operation to complete — the VM status will change to **Protected**.

### 2. Create a disaster recovery plan {params[number=1.1.3;position=prefix;anchor=plan_create]}

1. Click the **Create DR plan** button.
1. In the **Name** field, specify the plan name `DR-plan`.
1. Go to the **Expert** tab and click the **Generate DR plan from all machines** button.

   A JSON file with the `Ubuntu-DR` VM will be generated.

1. Adjust the plan according to the requirements for recovering the VM after failures:

    - In the `subnet_id` parameter, specify the network identifier for the `Ubuntu-DR` VM.
    - In the `flavor` parameter, specify the name of the VM template; check it using the `openstack flavor list` command.

    For a detailed description of the parameters, see the official [Hystax Acura](https://hstx.ru/documentation/live-migration/migration-overview.html#migration-plan-syntax) documentation.

    <details>
    <summary>Example of a disaster recovery plan</summary>


    This plan describes two VMs and the subnet in which the migrated VMs will be deployed.

    ```json
    {
      "subnets": {
        "subnet_0": {
          "name": "subnet_0",
          "cidr": "10.0.1.0/24",
          "subnet_id": "2aebd081-44a8-480f-xxxx-yyyyyyyyyyyy"
        }
      },
      "devices": {
        "ubuntu01": {
          "id": "ec09a435-3389-d19f-4cf4-zzzzzzzzzzz",
          "security_groups": [
            "default_all"
          ],
          "availability_zone": "MS1",
          "rank": 0,
          "flavor": "STD3-4-8",
          "ports": [
            {
              "name": "port_0",
              "ip": "10.0.1.23",
              "floating_ip": true,
              "subnet": "subnet_0"
            }
          ]
        },
        "centos01": {
          "id": "a40d5ef3-e244-dab5-9df0-aaaaaaaaaaaa",
          "security_groups": [
            "default_all"
          ],
          "availability_zone": "DP1",
          "rank": 0,
          "flavor": "STD3-4-8",
          "ports": [
            {
              "name": "port_0",
              "ip": "10.0.1.27",
              "floating_ip": true,
              "subnet": "subnet_0"
            }
          ]
        }
      }
    }
    ```

    
    </details>

1. Click the **Save** button.

### 3. Run the plan {params[number=1.1.4;position=prefix;anchor=plan_start]}

1. Go to the **Recover** section.
1. Select the `DR-plan` plan and click the **Next** button.
1. In the **Cloud Site Name** field, specify the value `VK-Cloud-infra` and click the **Run Recover** button.

   Creation of the backup infrastructure will begin.

   - If the process completes successfully, `VK-Cloud-infra` with the **Active** status will appear in the **Cloud Site** block.
   - If the process completes with errors, restart it:

     1. In the **Cloud Sites** block, click the **Delete** button for the process that completed with an error, and confirm the deletion.
     1. In the **DR plans** block, click the **Edit** button for the `DR-plan` plan.
     1. Make the necessary changes (in basic or expert mode).
     1. Click the **Save** button.
     1. Run the plan again.

### 4. Restore the infrastructure in VK Cloud {params[number=1.1.5;position=prefix;anchor=infrastructure_restore]}

1. Go to the **Failback** section.
1. At the **Select target cloud type** step, select the **OPENSTACK** option and click the **Next** button.
1. At the **Select target environment** step, select the **New OpenStack** option and specify the parameters:

   - **Cloud name**: `VK Cloud`.
   - **Keystone API endpoint**: the Keystone value from the [list of endpoints](https://msk.cloud.vk.com/app/mcs3723876490/project/endpoints); for VK Cloud — `https://infra.mail.ru:5000/v3/`.
   - **User domain**: the **User Domain Name** value from the [project settings](https://msk.cloud.vk.com/app/project/keys).
   - **Username**: the name of a user with [API access](/en/tools-for-using-services/api/rest-api/enable-api) and a role no lower than Project Administrator.
   - **Password**: the user's password.
   - **Target project domain**: the **Project Domain ID** value from the [project settings](https://msk.cloud.vk.com/app/project/keys).
   - **Target project ID**: the **Project ID** value from the [project settings](https://msk.cloud.vk.com/app/project/keys)
   - **Service Network**: the UUID of the network into which the VM will be deployed.
   - **Floating IP Network**: the `ext-net` external network.

1. Click the **Next** button.
1. At the **Select resource** step, select `VK-Cloud-infra` from the **From Cloud Site** list.
1. Click the **Next** button.
1. At the **Failback settings** step, specify the name of the infrastructure being restored.
1. Click the **Start Failback** button.

   The infrastructure in VK Cloud will be brought to a state matching `VK-Cloud-infra`.

### 5. Check the functionality of the restored VM {params[number=1.1.6;position=prefix;anchor=vm_check]}

Find the restored VM in VK Cloud (`<PROJECT_PID>_cloud_agent`), [perform](/en/computing/iaas/instructions/vm/vm-manage) arbitrary operations on it.

### Delete unused resources

Running VMs consume computing resources. If you no longer need them:

- [Delete](/en/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) the `Ubuntu-DR` VM.
- Delete the `VK-Cloud-infra` backup infrastructure via the Hystax Acura [console](https://dr.mcs-cloud.ru).
- [Delete](/en/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) the Floating IP address, if one was created during recovery.


## Video guide {params[number=1.2;position=prefix;anchor=onboarding-disaster-recovery-video]}

This video explains the specifics of Heistek Acure — Disaster Recovery and how to configure server recovery in VK Cloud.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_backup" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239704&hash=975afb49f1b7484a&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## FAQ {params[number=1.3;position=prefix;anchor=onboarding-disaster-recovery-faq]}

<details>
<summary>Why configure Disaster Recovery if there are backups?</summary>

When you use DR, services are ready to start on the backup site immediately after a failure. It is enough to power on the virtual machines.

Restoring from a backup takes more time and is not as effective for services that must run continuously.
</details>

<details>
<summary>Which platforms and hypervisors can data be migrated from?</summary>

Migration is supported from both virtual and physical platforms, including the main enterprise hypervisors. Examples: VMware vSphere, VMware ESXi, Microsoft Hyper‑V, KVM. When planning, contact [technical support](/en/contacts) to agree on the specific list.
</details>

<details>
<summary>Can VK Cloud be used as a backup site for data recovery?</summary>

VK Cloud can serve as both the primary and the backup site for your services. For maximum reliability, place the primary and backup sites in different data centers or regions.
</details>

<details>
<summary>How can I make sure that the data on the backup site is restored correctly?</summary>

After the initial setup, test data recovery on the backup site, and then regularly update the disaster recovery plan.
</details>

<details>
<summary>What is billed in the Heistek Acure — Disaster Recovery service?</summary>

Heistek Acure — Disaster Recovery licenses are provided free of charge. Only the infrastructure for running the replication agent is billed.
</details>