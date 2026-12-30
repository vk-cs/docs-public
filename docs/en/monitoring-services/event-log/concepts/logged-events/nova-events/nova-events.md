Events that the service of [computing resource management](/en/computing/iaas/instructions/vm) reports to Cloud Audit.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-vm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An action has been performed with a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-console`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM console has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-create-or-update-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM metadata has been created or updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-delete-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VM metadata has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An interface has been attached to a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-interface`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An interface has been detached from a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-clear-password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM password has been cleared</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-attach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been attached to a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-detach-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been detached from a VM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM volume has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM flavor (configuration template) has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM flavor has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM flavor has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-modify-access`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Access to a VM flavor has been changed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-create-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Extra specifications have been added to a VM flavor</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-delete-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Extra specifications have been deleted from a VM flavor</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor-update-extraspecs`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Extra specifications of a VM flavor have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A key pair has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`keypair-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A key pair has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An aggregate has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An aggregate has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aggregate-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An aggregate has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`external-event`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An external event has occurred</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume state snapshots have been created using an emulator or hypervisor</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`assisted-volume-snapshots-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume state snapshots have been deleted using an emulator or hypervisor</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM migration has been launched</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`vm-migration-abort`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A VM migration has been aborted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A quota has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-class-update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a quota class have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`quota-revert-to-default`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A quota has been reverted to default</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Server groups have been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server-groups-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Server groups have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-replace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All tags have been replaced</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tags-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All tags have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A tag has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tag-delete`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A tag has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A security group has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A security group has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A security group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A security group rule has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-security-group-rule`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A security group rule has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A [Floating IP address](/en/networks/vnet/concepts/ips-and-inet#floating-ip) has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-floating-ip`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A Floating IP address has been deleted</p></td>
</tr>
</tbody>
</table>
