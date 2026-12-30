FEvents that the [load balancing service](/en/networks/balancing) reports to Cloud Audit.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Event</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`batch-update-members`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A batch update of load balancer members has been performed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer members has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A pool has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A listener has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor profile has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor profile has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-flavor-profile`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor profile has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configure-amphora`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An Amphora (load balancer instance) has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failover-amphora`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An Amphora has been reconnected</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-l7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A health monitor has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A quota has been reset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failover-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer has been reconnected</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy rule has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy rule has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-l7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 policy rule has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`remove-flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer flavor has been removed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-load-balancer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A load balancer has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-load-balancer-cascade`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A cascaded removal of a load balancer has been performed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A listener has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A listener has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-listener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A listener has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A pool has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A pool has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-pool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A pool has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A health monitor has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A health monitor has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-health-monitor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A health monitor has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A member has been added to a pool</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A pool member has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-member`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A member has been removed from a pool</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level policy has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level policy has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-layer-7-policy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level policy has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level rule has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level rule has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-layer-7-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An L7 level rule has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A quota has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quota`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A quota has been deleted</p></td>
</tr>
</tbody>
</table>
