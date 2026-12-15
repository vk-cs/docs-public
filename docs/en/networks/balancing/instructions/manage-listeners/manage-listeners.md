# {heading(Managing listeners)[id=balancing-manage-listeners]}

{include(/en/_includes/_translated_by_ai_en.md)}

You can manage load balancer {linkto(../../concepts/about#balancing-load-balancer-objects)[text=listeners]}: view, add, edit, disable, and delete them.

## {heading(Viewing listener information)[id=balancing-manage-listeners-list]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. List the listeners:

   ```console
   openstack loadbalancer listener list
   ```

   To list only the listeners of one load balancer, add the `--loadbalancer <LOAD_BALANCER_ID>` argument.

1. Get information about a listener:

   ```console
   openstack loadbalancer listener show <LISTENER_ID>
   ```

   In the command output:

   - `protocol` and `protocol_port` — the protocol and port on which the listener accepts connections.
   - `default_pool_id` — the ID of the default pool.
   - `operating_status` — the {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=operating status]} of the listener.
   - `timeout_client_data` — the client inactivity timeout, in milliseconds.
   - `timeout_member_connect` — the timeout for the load balancer to establish a connection to the backend, in milliseconds.
   - `timeout_member_data` — the backend inactivity timeout, in milliseconds.
   - `timeout_tcp_inspect` — the time to wait for additional TCP packets for content inspection, in milliseconds.

{/tab}
{/tabs}

## {heading(Creating a listener)[id=balancing-manage-listeners-add]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the ID of the load balancer for which you are creating the listener:

   ```console
   openstack loadbalancer list
   ```

1. (Optional) Get the ID of the pool that will be used by default:

   ```console
   openstack loadbalancer pool list
   ```

1. Create the listener:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer listener create \
       --name <LISTENER_NAME> \
       --protocol <PROTOCOL> \
       --protocol-port <PORT_NUMBER> \
       --default-pool <POOL_ID> \
       --default-tls-container-ref <CERTIFICATE> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <TIMEOUT_1> \
       --timeout-member-connect <TIMEOUT_2> \
       --timeout-client-data <TIMEOUT_3> \
       --timeout-tcp-inspect <TIMEOUT_4> \
       <LOAD_BALANCER_ID>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer listener create `
       --name <LISTENER_NAME> `
       --protocol <PROTOCOL> `
       --protocol-port <PORT_NUMBER> `
       --default-pool <POOL_ID> `
       --default-tls-container-ref <CERTIFICATE> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <TIMEOUT_1> `
       --timeout-member-connect <TIMEOUT_2> `
       --timeout-client-data <TIMEOUT_3> `
       --timeout-tcp-inspect <TIMEOUT_4> `
       <LOAD_BALANCER_ID>
   ```

   {/tab}
   {/tabs}

   {note:info}
   For the `HTTP` and `TERMINATED_HTTPS` protocols, you can enable passing the `X-Forwarded-For` header to the backend. To do this, add the `--insert-headers X-Forwarded-For=true` argument.
   {/note}

   Here:

   - `<LISTENER_NAME>` — the listener name.
   - `<PROTOCOL>` — the balancing protocol. Possible values: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. A listener with the `PROMETHEUS` protocol is used for {linkto(../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener)[text=load balancer monitoring]}; no pool is assigned to it.
   - `<PORT_NUMBER>` — the port on which the listener accepts connections.
   - `<POOL_ID>` — the ID of the default pool. You can omit this argument and {linkto(#balancing-manage-listeners-edit)[text=assign a pool later]}.
   - `<CERTIFICATE>` — a reference to the certificate that the load balancer uses to terminate SSL connections. Specify this argument only for the `TERMINATED_HTTPS` protocol; for other protocols, remove it from the command.
   - `<CIDR>` — the subnet addresses from which connections are allowed. To specify multiple values, repeat the `--allowed-cidr` argument. If the argument is not specified, connections are allowed from any address.
   - `<TIMEOUT_1>` — the server inactivity timeout. Default: `50000`.
   - `<TIMEOUT_2>` — the timeout for the load balancer to establish a connection to the server. Default: `5000`.
   - `<TIMEOUT_3>` — the client inactivity timeout. Default: `50000`.
   - `<TIMEOUT_4>` — the time to wait for additional TCP packets for content inspection. Default: `0`.
   - `<LOAD_BALANCER_ID>` — the ID of the load balancer for which the listener is created.

   Timeout values are specified in milliseconds.

{/tab}
{/tabs}

## {heading(Editing a listener)[id=balancing-manage-listeners-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the listener ID:

   ```console
   openstack loadbalancer listener list
   ```

1. Change the listener parameters. Specify only the arguments you want to change:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer listener set \
       --name <LISTENER_NAME> \
       --default-pool <POOL_ID> \
       --default-tls-container-ref <CERTIFICATE> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <TIMEOUT_1> \
       --timeout-member-connect <TIMEOUT_2> \
       --timeout-client-data <TIMEOUT_3> \
       --timeout-tcp-inspect <TIMEOUT_4> \
       <LISTENER_ID>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer listener set `
       --name <LISTENER_NAME> `
       --default-pool <POOL_ID> `
       --default-tls-container-ref <CERTIFICATE> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <TIMEOUT_1> `
       --timeout-member-connect <TIMEOUT_2> `
       --timeout-client-data <TIMEOUT_3> `
       --timeout-tcp-inspect <TIMEOUT_4> `
       <LISTENER_ID>
   ```

   {/tab}
   {/tabs}

   Here:

   - `<LISTENER_NAME>` — the new listener name.
   - `<POOL_ID>` — the ID of the default pool.
   - `<CERTIFICATE>` — a reference to the certificate that the load balancer uses to terminate SSL connections. Specify this argument only for the `TERMINATED_HTTPS` protocol; for other protocols, remove it from the command.
   - `<CIDR>` — the subnet addresses from which connections are allowed. To specify multiple values, repeat the `--allowed-cidr` argument. The new list replaces the current list of addresses, so list all the subnets you need.
   - `<TIMEOUT_1>` — the server inactivity timeout, in milliseconds. Default: `50000`.
   - `<TIMEOUT_2>` — the timeout for the load balancer to establish a connection to the server, in milliseconds. Default: `5000`.
   - `<TIMEOUT_3>` — the client inactivity timeout, in milliseconds. Default: `50000`.
   - `<TIMEOUT_4>` — the time to wait for additional TCP packets for content inspection, in milliseconds. Default: `0`.
   - `<LISTENER_ID>` — the listener ID.

   You cannot change the listener protocol and port. To change them, delete the listener and create it again.

1. (Optional) To detach the default pool from the listener, run the command:

   ```console
   openstack loadbalancer listener unset --default-pool <LISTENER_ID>
   ```

1. (Optional) To remove the address restriction and allow connections from any address, run the command:

   ```console
   openstack loadbalancer listener unset --allowed-cidrs <LISTENER_ID>
   ```

{/tab}
{/tabs}

## {heading(Disabling and enabling a listener)[id=balancing-manage-listeners-state]}

{note:warn}
After a listener is disabled, the load balancer stops accepting connections on its port. Make sure this does not make your service unavailable.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the listener ID:

   ```console
   openstack loadbalancer listener list
   ```

1. Disable the listener:

   ```console
   openstack loadbalancer listener set --disable <LISTENER_ID>
   ```

   The listener will switch to the `OFFLINE` state.

1. To enable the listener, run the command:

   ```console
   openstack loadbalancer listener set --enable <LISTENER_ID>
   ```

{/tab}
{/tabs}

## {heading(Deleting a listener)[id=balancing-manage-listeners-delete]}

{note:warn}
After a listener is deleted, the load balancer stops accepting connections on its port. The pool that the listener used by default is not deleted.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Make sure that:

   1. OpenStack CLI is {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=installed]} together with the {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=additional package]} `python-octaviaclient`.
   1. You can {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=authorize]} in OpenStack CLI.

1. Get the listener ID:

   ```console
   openstack loadbalancer listener list
   ```

1. Delete the listener:

   ```console
   openstack loadbalancer listener delete <LISTENER_ID>
   ```

{/tab}
{/tabs}
