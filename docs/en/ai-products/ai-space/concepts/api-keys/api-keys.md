# API keys {params[number=1;position=prefix;anchor=ai-space-concepts-api-keys]}

An API key is required to send requests to [models](../models#ai-space-concepts-models) from code, scripts, IDEs, and external systems. The key is passed in each request. The API is compatible with the OpenAI API.

A request to the model made with a key is executed with the permissions of the key owner — a [user or virtual user](../organization#ai-space-concepts-organization-users). The spending with the key counts toward the owner's [spending limits](../billing#ai-space-concepts-balance-control) as well as the project and organization limits.

VK AI Space has two types of keys: personal keys and virtual user keys. They differ in the user on whose behalf the request is executed, where the key applies, and when it stops working.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Personal key</th>
<th class="tableblock halign-left valign-top">Virtual user key</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">On whose behalf the request is executed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">On behalf of the user who created the key, with the user's permissions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">On behalf of the project's virtual user, with the virtual user's permissions</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Where it applies</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">In all projects of the organization that the user is a member of</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">In the virtual user's project</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Which limit the spending counts toward</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Toward the user's limit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Toward the virtual user's limit. The limit restricts the total spending with all of its keys</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Who creates it</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Any user — for themselves</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The project owner and administrators, as well as organization administrators</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">When it stops working</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">When the user is removed from the organization, the user's keys are deleted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">When the virtual user is disabled or deleted. Employee departures do not affect the key</p></td>
</tr>
</tbody>
</table>

The service stores only the key hash, not the key value itself, and shows the key value only once, when the key is created or reissued.

For each key, the service stores the date of last use.

