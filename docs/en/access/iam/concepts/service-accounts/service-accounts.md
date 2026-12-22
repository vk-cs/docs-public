Service accounts are special accounts intended for programs. On behalf of service accounts, programs can manage VK Cloud resources and interact with each other without human intervention. Service accounts help automate such interactions.

Service accounts allow authorization in the API and CLI using a login and password. It is impossible to authorize in the VK Cloud management console using service accounts.

Access to VK Cloud resources by programs is limited by the scope of the role that is assigned to their used service account. A service account can be assigned with [any user role](../rolesandpermissions), except for the Project owner role.

Depending on their role in the project, a user in the VK Cloud management console can:

- [create](/en/access/iam/instructions/service-account-manage#create) a service account
- [view](/en/access/iam/instructions/service-account-manage#view_list) the list of the project service accounts
- [view](/en/access/iam/instructions/service-account-manage#view_card) a service account details
- [download](/en/access/iam/instructions/service-account-manage#download_rc_file) an OpenStack RC file to their device, which is required to use the API
- [configure](/en/access/iam/instructions/service-account-manage#authorize) the environment for accessing the API on behalf of a service account
- [delete](/en/access/iam/instructions/service-account-manage#delete) a service account

You can perform the same actions [via API](/en/tools-for-using-services/api/api-spec/api-service-users).

Rights to manage the service accounts depending on the role in the project:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Roles</th>
<th class="tableblock halign-left valign-top">Creating and deleting service accounts</th>
<th class="tableblock halign-left valign-top">Viewing the list and details of service accounts, downloading the OpenStack RC file</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project owner</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Superadministrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">User access administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Project administrator</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Viewer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/ru/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

The list of all service accounts in the project is available in the **Access Management** section of the management console, on the **Service Users** tab. This tab is displayed only for users with the role listed in the table above and a verified email and phone number.

Up to 300 service accounts can be created in each project.
