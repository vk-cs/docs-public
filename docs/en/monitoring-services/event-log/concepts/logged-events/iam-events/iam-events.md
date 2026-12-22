Cloud Audit allows you to collect the IAM service events related to user authentication and authorization management in real time:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 37.5%;">
<col style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Event</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Where it is displayed</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` with the `success == yes` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user has logged into account</p></td>
<td class="tableblock halign-left valign-top" rowspan="6"><p class="tableblock">Event logs of all projects to which the user has access</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signin` with the `success == no` parameter</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user login attempt has failed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`user-signout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user has logged out</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-enable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Two-factor authorization for a user account has been enabled</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`tfa-disable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Two-factor authorization for a user account has been disabled</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password-change`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user account password has been changed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_create`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user invitation to a project has been created</p></td>
<td class="tableblock halign-left valign-top" rowspan="3"><p class="tableblock">Event log of the project to which the user is invited</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_update`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user invitation to a project has been changed</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invite_remove`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user invitation to a project has been deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`update_user_in_project`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">A user has been assigned a role in a project</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Event log of the project</p></td>
</tr>
</tbody>
</table>
