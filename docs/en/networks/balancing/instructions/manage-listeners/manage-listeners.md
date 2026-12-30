# Managing listeners {params[number=1;position=prefix;anchor=balancing-manage-listeners]}



<info>


This article was translated with the help of artificial intelligence.

</info>

You can manage load balancer [listeners](../../concepts/about#balancing-load-balancer-objects): view, add, edit, disable, and delete them.

## Viewing listener information {params[number=1.1;position=prefix;anchor=balancing-manage-listeners-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) together with the [additional package](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. You can [authorize](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in OpenStack CLI.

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
   - `operating_status` — the [operating status](../../concepts/lb-statuses#balancing-lb-statuses-operating) of the listener.
   - `timeout_client_data` — the client inactivity timeout, in milliseconds.
   - `timeout_member_connect` — the timeout for the load balancer to establish a connection to the backend, in milliseconds.
   - `timeout_member_data` — the backend inactivity timeout, in milliseconds.
   - `timeout_tcp_inspect` — the time to wait for additional TCP packets for content inspection, in milliseconds.

</tabpanel>
</tabs>

## Creating a listener {params[number=1.2;position=prefix;anchor=balancing-manage-listeners-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) together with the [additional package](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. You can [authorize](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in OpenStack CLI.

1. Get the ID of the load balancer for which you are creating the listener:

   ```console
   openstack loadbalancer list
   ```

1. (Optional) Get the ID of the pool that will be used by default:

   ```console
   openstack loadbalancer pool list
   ```

1. Create the listener:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   </tabs>

   <info>

   
   For the `HTTP` and `TERMINATED_HTTPS` protocols, you can enable passing the `X-Forwarded-For` header to the backend. To do this, add the `--insert-headers X-Forwarded-For=true` argument.
   

   </info>

   Here:

   - `<LISTENER_NAME>` — the listener name.
   - `<PROTOCOL>` — the balancing protocol. Possible values: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. A listener with the `PROMETHEUS` protocol is used for [load balancer monitoring](../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener); no pool is assigned to it.
   - `<PORT_NUMBER>` — the port on which the listener accepts connections.
   - `<POOL_ID>` — the ID of the default pool. You can omit this argument and [assign a pool later](#balancing-manage-listeners-edit).
   - `<CERTIFICATE>` — a reference to the certificate that the load balancer uses to terminate SSL connections. Specify this argument only for the `TERMINATED_HTTPS` protocol; for other protocols, remove it from the command.
   - `<CIDR>` — the subnet addresses from which connections are allowed. To specify multiple values, repeat the `--allowed-cidr` argument. If the argument is not specified, connections are allowed from any address.
   - `<TIMEOUT_1>` — the server inactivity timeout. Default: `50000`.
   - `<TIMEOUT_2>` — the timeout for the load balancer to establish a connection to the server. Default: `5000`.
   - `<TIMEOUT_3>` — the client inactivity timeout. Default: `50000`.
   - `<TIMEOUT_4>` — the time to wait for additional TCP packets for content inspection. Default: `0`.
   - `<LOAD_BALANCER_ID>` — the ID of the load balancer for which the listener is created.

   Timeout values are specified in milliseconds.

</tabpanel>
</tabs>

## Editing a listener {params[number=1.3;position=prefix;anchor=balancing-manage-listeners-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) together with the [additional package](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. You can [authorize](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in OpenStack CLI.

1. Get the listener ID:

   ```console
   openstack loadbalancer listener list
   ```

1. Change the listener parameters. Specify only the arguments you want to change:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   </tabs>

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

</tabpanel>
</tabs>

## Disabling and enabling a listener {params[number=1.4;position=prefix;anchor=balancing-manage-listeners-state]}

<warn>


After a listener is disabled, the load balancer stops accepting connections on its port. Make sure this does not make your service unavailable.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) together with the [additional package](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. You can [authorize](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in OpenStack CLI.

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

</tabpanel>
</tabs>

## Deleting a listener {params[number=1.5;position=prefix;anchor=balancing-manage-listeners-delete]}

<warn>


After a listener is deleted, the load balancer stops accepting connections on its port. The pool that the listener used by default is not deleted.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Make sure that:

   1. OpenStack CLI is [installed](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) together with the [additional package](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. You can [authorize](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) in OpenStack CLI.

1. Get the listener ID:

   ```console
   openstack loadbalancer listener list
   ```

1. Delete the listener:

   ```console
   openstack loadbalancer listener delete <LISTENER_ID>
   ```

</tabpanel>
</tabs>
