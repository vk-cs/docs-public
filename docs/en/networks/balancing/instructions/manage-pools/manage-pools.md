# {heading(Managing balancing pools and backends)[id=balancing-manage-pools]}

{include(/en/_includes/_translated_by_ai_en.md)}

You can manage {linkto(../../concepts/about#balancing-load-balancer-objects)[text=balancing pools, backends, and their health monitors]}: view, add, edit, disable, and delete them.

## {heading(Managing pools)[id=balancing-manage-balancer-pools]}

### {heading(Viewing pool information)[id=balancing-manage-pools-list]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. List the pools:

   ```console
   openstack loadbalancer pool list
   ```

1. Get information about a pool:

   ```console
   openstack loadbalancer pool show <POOL_ID>
   ```

   In the command output:

   - `operating_status` — the {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} of the pool.
   - `healthmonitor_id` — the ID of the object that checks backend availability.
   - `members` — the IDs of the pool backends.

{/tab}
{/tabs}

### {heading(Creating a pool)[id=balancing-manage-pools-add]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the ID of the load balancer for which you are creating the pool:

   ```console
   openstack loadbalancer list
   ```

1. Get the ID of the listener for which you are creating the pool:

   ```console
   openstack loadbalancer listener list
   ```

1. Create the pool:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer pool create \
       --name <POOL_NAME> \
       --loadbalancer <LOAD_BALANCER_ID> \
       --listener <LISTENER_ID> \
       --protocol <DESTINATION_PROTOCOL> \
       --session-persistence=<SESSION_PERSISTENCE> \
       --lb-algorithm <BALANCING_ALGORITHM>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer pool create `
       --name <POOL_NAME> `
       --listener <LISTENER_ID> `
       --loadbalancer <LOAD_BALANCER_ID> `
       --protocol <DESTINATION_PROTOCOL> `
       --session-persistence=<SESSION_PERSISTENCE> `
       --lb-algorithm <BALANCING_ALGORITHM>
   ```

   {/tab}
   {/tabs}

   Here:

   - `<POOL_NAME>` — the pool name.
   - `<LISTENER_ID>` — the ID of the listener for which the pool will be the default pool.
   - `<LOAD_BALANCER_ID>` — the ID of the load balancer for which the pool is created.
   - `<DESTINATION_PROTOCOL>` — the protocol the load balancer uses to connect to the backends. Possible values: `HTTP`, `HTTPS`, `TCP`, `PROXY`, `UDP`. The destination protocol must be compatible with the balancing protocol set for the listener.
   - `<SESSION_PERSISTENCE>` — enables session persistence (sticky sessions). Specified in the `key=value` format, for example: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<BALANCING_ALGORITHM>` — the {linkto(../../concepts/about#balancing-load-balancer-methods)[text=balancing method]}. Possible values: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.

{/tab}
{/tabs}

### {heading(Editing a pool)[id=balancing-manage-pools-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Change the pool parameters. Specify only the arguments you want to change:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer pool set \
       --name <POOL_NAME> \
       --session-persistence=<SESSION_PERSISTENCE> \
       --lb-algorithm <BALANCING_ALGORITHM> \
       <POOL_ID>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer pool set `
       --name <POOL_NAME> `
       --session-persistence=<SESSION_PERSISTENCE> `
       --lb-algorithm <BALANCING_ALGORITHM> `
       <POOL_ID>
   ```
   {/tab}
   {/tabs}

   Here:

   - `<POOL_NAME>` — the new pool name.
   - `<SESSION_PERSISTENCE>` — session persistence (sticky sessions) settings in the `key=value` format, for example: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<BALANCING_ALGORITHM>` — the {linkto(../../concepts/about#balancing-load-balancer-methods)[text=balancing method]}. Possible values: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.
   - `<POOL_ID>` — the pool ID.

1. (Optional) To disable session persistence, run the command:

   ```console
   openstack loadbalancer pool unset --session-persistence <POOL_ID>
   ```

{/tab}
{/tabs}

### {heading(Disabling and enabling a pool)[id=balancing-manage-pools-state]}

{note:warn}
After a pool is disabled, no traffic is sent to its backends. Make sure this does not make your service unavailable.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Disable the pool:

   ```console
   openstack loadbalancer pool set --disable <POOL_ID>
   ```

   The pool will switch to the `OFFLINE` state. The load balancer {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} will not change to `ERROR`.

1. To enable the pool, run the command:

   ```console
   openstack loadbalancer pool set --enable <POOL_ID>
   ```

{/tab}
{/tabs}

### {heading(Deleting a pool)[id=balancing-manage-pools-delete]}

{note:warn}
You cannot delete a pool while a listener uses it as the default pool. Deleting a pool also deletes its backends and its health monitor object.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Find the {linkto(../manage-listeners#balancing-manage-listeners)[text=listener]} that uses the pool. To do this, list the listeners and find the one whose `default_pool_id` field contains the pool ID:

   ```console
   openstack loadbalancer listener list
   openstack loadbalancer listener show <LISTENER_ID>
   ```

1. Delete the listener:

   ```console
   openstack loadbalancer listener delete <LISTENER_ID>
   ```

1. Delete the pool:

   ```console
   openstack loadbalancer pool delete <POOL_ID>
   ```

{/tab}
{/tabs}

## {heading(Managing backends)[id=balancing-manage-members]}

### {heading(Viewing backends)[id=balancing-manage-pools-members-list]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. List the pool members (backends):

   ```console
   openstack loadbalancer member list <POOL_ID>
   ```

   In the command output:

   - `id` — the backend ID.
   - `address` and `protocol_port` — the IP address and port of the backend.
   - `operating_status` — the {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} of the backend.
   - `weight` — the weight of the backend.

1. To get detailed information about a backend, run the command:

   ```console
   openstack loadbalancer member show <POOL_ID> <BACKEND_ID>
   ```

{/tab}
{/tabs}

### {heading(Adding a backend)[id=balancing-manage-pools-members-add]}

{note:warn}
All backends within one pool must use the same port.

The virtual machine security groups must allow traffic on the destination port and protocol, as well as health check traffic.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Find the IP address of the virtual machine that will be a pool member, and the {linkto(../../../../networks/vnet/instructions/net#vnet-net-view)[text=ID]} of the subnet it belongs to. The virtual machine must be in the load balancer subnet or be reachable from it.
1. Add the backend to the pool:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer member create \
       --name <BACKEND_NAME> \
       --address <VM_IP_ADDRESS> \
       --subnet-id <SUBNET_ID> \
       --protocol-port <DESTINATION_PORT_NUMBER> \
       --weight <WEIGHT> \
       <POOL_ID>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer member create `
       --name <BACKEND_NAME> `
       --address <VM_IP_ADDRESS> `
       --subnet-id <SUBNET_ID> `
       --protocol-port <DESTINATION_PORT_NUMBER> `
       --weight <WEIGHT> `
       <POOL_ID>
   ```

   {/tab}
   {/tabs}

1. (Optional) Add the next backend.

{/tab}
{/tabs}

### {heading(Editing a backend)[id=balancing-manage-pools-members-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the pool member (backend) ID:

   ```console
   openstack loadbalancer member list <POOL_ID>
   ```

1. Change the backend parameters. Specify only the arguments you want to change:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer member set \
       --name <BACKEND_NAME> \
       --weight <WEIGHT> \
       --monitor-port <CHECK_PORT> \
       --enable-backup \
       <POOL_ID> <BACKEND_ID>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer member set `
       --name <BACKEND_NAME> `
       --weight <WEIGHT> `
       --monitor-port <CHECK_PORT> `
       --enable-backup `
       <POOL_ID> <BACKEND_ID>
   ```
   {/tab}
   {/tabs}

   Here:

   - `<BACKEND_NAME>` — the new backend name.
   - `<WEIGHT>` — the backend weight. The higher the weight, the more traffic the backend receives.
   - `<CHECK_PORT>` — the port to which the health monitor object sends checks, if it differs from the backend port.
   - `--enable-backup` — makes the backend a backup one: it receives traffic only when all primary backends are unavailable. To return the backend to the primary ones, replace the argument with `--disable-backup`.
   - `<POOL_ID>` — the pool ID.
   - `<BACKEND_ID>` — the backend ID.

   You cannot change the IP address and port of a backend. To change them, delete the backend and add it again.

{/tab}
{/tabs}

### {heading(Taking a backend out of service (DRAINING))[id=balancing-manage-pools-members-drain]}

A backend in the `DRAINING` state does not accept new connections but completes the connections that are already established.

{note:warn}
If you switch all backends of a pool to the `DRAINING` state, the load balancer {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} will change to `ERROR`.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the pool member (backend) ID:

   ```console
   openstack loadbalancer member list <POOL_ID>
   ```

1. Set the backend weight to `0`:

   ```console
   openstack loadbalancer member set --weight 0 <POOL_ID> <BACKEND_ID>
   ```

   The backend operating status will change to `DRAINING`.

To return the backend to service, set its weight to a value greater than `0`. Example:

   ```console
   openstack loadbalancer member set --weight 10 <POOL_ID> <BACKEND_ID>
   ```

   The backend operating status will change to `ONLINE`.

{/tab}
{/tabs}

### {heading(Disabling and enabling a backend)[id=balancing-manage-pools-members-state]}

{note:warn}
If you disable all backends of a pool, the load balancer {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} will change to `ERROR`.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the pool member (backend) ID:

   ```console
   openstack loadbalancer member list <POOL_ID>
   ```

1. Disable the backend:

   ```console
   openstack loadbalancer member set --disable <POOL_ID> <BACKEND_ID>
   ```

   The backend will switch to the `OFFLINE` state.

1. To enable the backend, run the command:

   ```console
   openstack loadbalancer member set --enable <POOL_ID> <BACKEND_ID>
   ```

{/tab}
{/tabs}

### {heading(Deleting a backend)[id=balancing-manage-pools-members-delete]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the pool member (backend) ID:

   ```console
   openstack loadbalancer member list <POOL_ID>
   ```

1. (Optional) To avoid interrupting active connections, {linkto(#balancing-manage-pools-members-drain)[text=switch the backend to the DRAINING state]} and wait for them to complete.
1. Delete the backend:

   ```console
   openstack loadbalancer member delete --wait <POOL_ID> <BACKEND_ID>
   ```

{/tab}
{/tabs}

## {heading(Managing health monitors)[id=balancing-manage-healthmonitor]}

### {heading(Adding a health monitor)[id=balancing-manage-pools-healthmonitor-add]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Create the healthmonitor:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer healthmonitor create \
       --name <HEALTHMONITOR_NAME> \
       --type <CHECK_TYPE> \
       --delay <DELAY_IN_SECONDS> \
       --timeout <TIMEOUT_IN_SECONDS> \
       --max-retries <SUCCESSFUL_CHECKS_COUNT> \
       --max-retries-down <FAILED_CHECKS_COUNT> \
       <POOL_ID>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer healthmonitor create `
       --name <HEALTHMONITOR_NAME> `
       --type <CHECK_TYPE> `
       --delay <DELAY_IN_SECONDS> `
       --timeout <TIMEOUT_IN_SECONDS> `
       --max-retries <SUCCESSFUL_CHECKS_COUNT> `
       --max-retries-down <FAILED_CHECKS_COUNT> `
       <POOL_ID>
   ```

   {/tab}
   {/tabs}

   Here:

   - `<HEALTHMONITOR_NAME>` — the health monitor name.
   - `<CHECK_TYPE>` — the check type. Possible values: `TCP`, `HTTP`.
   - `<DELAY_IN_SECONDS>` — the interval between checks.
   - `<TIMEOUT_IN_SECONDS>` — the time to wait for a response to a check. Must be less than the interval.
   - `<SUCCESSFUL_CHECKS_COUNT>` — how many consecutive checks must succeed for the backend to get the `ONLINE` status.
   - `<FAILED_CHECKS_COUNT>` — how many consecutive checks can fail before the backend gets the `ERROR` status.
   - `<POOL_ID>` — the balancing pool ID.

{/tab}
{/tabs}

### {heading(Viewing the health monitor configuration)[id=balancing-manage-pools-healthmonitor-info]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the healthmonitor object ID. It is specified in the `healthmonitor_id` field:

   ```console
   openstack loadbalancer pool show <POOL_ID>
   ```

1. Get detailed information about the health monitor configuration:

   ```console
   openstack loadbalancer healthmonitor show <HEALTHMONITOR_ID>
   ```

{/tab}
{/tabs}

### {heading(Editing a health monitor)[id=balancing-manage-pools-healthmonitor-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the healthmonitor object ID. It is specified in the `healthmonitor_id` field:

   ```console
   openstack loadbalancer pool show <POOL_ID>
   ```

1. Change the health monitor parameters. Specify only the arguments you want to change:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer healthmonitor set \
       --name <HEALTHMONITOR_NAME> \
       --delay <DELAY_IN_SECONDS> \
       --timeout <TIMEOUT_IN_SECONDS> \
       --max-retries <SUCCESSFUL_CHECKS_COUNT> \
       --max-retries-down <FAILED_CHECKS_COUNT> \
       <HEALTHMONITOR_ID>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer healthmonitor set `
       --name <HEALTHMONITOR_NAME> `
       --delay <DELAY_IN_SECONDS> `
       --timeout <TIMEOUT_IN_SECONDS> `
       --max-retries <SUCCESSFUL_CHECKS_COUNT> `
       --max-retries-down <FAILED_CHECKS_COUNT> `
       <HEALTHMONITOR_ID>
   ```
   {/tab}
   {/tabs}

   Here:

   - `<HEALTHMONITOR_NAME>` — the new health monitor name.
   - `<DELAY_IN_SECONDS>` — the interval between checks.
   - `<TIMEOUT_IN_SECONDS>` — the time to wait for a response to a check. Must be less than the interval.
   - `<SUCCESSFUL_CHECKS_COUNT>` — how many consecutive checks must succeed for the backend to get the `ONLINE` status.
   - `<FAILED_CHECKS_COUNT>` — how many consecutive checks can fail before the backend gets the `ERROR` status.
   - `<HEALTHMONITOR_ID>` — the health monitor ID.

{/tab}
{/tabs}

### {heading(Disabling and enabling a health monitor)[id=balancing-manage-pools-healthmonitor-state]}

{note:warn}
While the health monitor is disabled, the state of the backends is not tracked. Traffic may be sent to unavailable backends.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the healthmonitor object ID. It is specified in the `healthmonitor_id` field:

   ```console
   openstack loadbalancer pool show <POOL_ID>
   ```

1. Disable the health monitor:

   ```console
   openstack loadbalancer healthmonitor set --disable <HEALTHMONITOR_ID>
   ```

1. To enable the health monitor, run the command:

   ```console
   openstack loadbalancer healthmonitor set --enable <HEALTHMONITOR_ID>
   ```

{/tab}
{/tabs}

### {heading(Deleting a health monitor)[id=balancing-manage-pools-healthmonitor-delete]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the pool ID:

   ```console
   openstack loadbalancer pool list
   ```

1. Get the healthmonitor object ID. It is specified in the `healthmonitor_id` field:

   ```console
   openstack loadbalancer pool show <POOL_ID>
   ```

1. Delete the healthmonitor object:

   ```console
   openstack loadbalancer healthmonitor delete --wait <HEALTHMONITOR_ID>
   ```

   After deletion, the pool backends will get the `NO_MONITOR` status.

{/tab}
{/tabs}
