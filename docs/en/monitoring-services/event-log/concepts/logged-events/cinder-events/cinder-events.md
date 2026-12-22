Events that the service of [disk and snapshot management](/en/computing/iaas/instructions/volumes) reports to Cloud Audit.

## Cinder v2 component events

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been forcibly deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer from one user to another has been accepted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A restore from a backup has been performed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot status has been reset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Snapshot metadata has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume-type-action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An action has been performed with a volume type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group for making volume snapshots has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been created from a source</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume size has been extended</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An existing volume has been taken under the Cinder management</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keys in a QoS specification have been unset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keys in a QoS specification have been set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A QoS specification has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A QoS specification has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a user have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a user have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume metadata has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume metadata has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot of a consistency group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot of a consistency group has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An action has been performed with a volume</p></td>
</tr>
</tbody>
</table>

## Cinder v3 component events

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`accept-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer from one user to another has been accepted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-transfer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume transfer has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`force-delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been forcibly deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group snapshot has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group snapshot has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A backup has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`restore-backup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A restore from a backup has been performed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`add-private-volume-type-access-to-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Access to a private volume type has been added to a project</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group for making volume snapshots has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been created from a source</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-consistency-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A consistency group has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unset-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keys in a QoS specification have been unset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`set-keys-in-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keys in a QoS specification have been set</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A QoS specification has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-qos-specification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A QoS specification has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`extend-volume-size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume size has been extended</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-metadata-for-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume metadata has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Volume metadata has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`manage-an-existing-volume`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An existing volume has been taken under the Cinder management</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`reset-snapshot-status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot status has been reset</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group type has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-specs-for-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Group specifications for a group type have been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group type has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group type has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a user have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a user have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a project have been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-quotas-for-project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quotas for a project have been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-volume-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A volume type has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An encryption type has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-an-encryption-type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">An encryption type has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-group-from-source`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group has been created from a source</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A group has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been created</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot-metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Snapshot metadata has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot of a consistency group has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`create-consistency-group-snapshot`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A snapshot of a consistency group has been created</p></td>
</tr>
</tbody>
</table>
