# {heading(API keys)[id=ai-space-concepts-api-keys]}

An API key is required to send requests to {linkto(../models#ai-space-concepts-models)[text=models]} from code, scripts, IDEs, and external systems. The key is passed in each request. The API is compatible with the OpenAI API.

A request to the model made with a key is executed with the permissions of the key owner — a {linkto(../organization#ai-space-concepts-organization-users)[text=user or virtual user]}. The spending with the key counts toward the owner's {linkto(../billing#ai-space-concepts-balance-control)[text=spending limits]} as well as the project and organization limits.

VK AI Space has two types of keys: personal keys and virtual user keys. They differ in the user on whose behalf the request is executed, where the key applies, and when it stops working.

[cols="1,2,2", options="header"]
|===
|Parameter
|Personal key
|Virtual user key

|On whose behalf the request is executed
|On behalf of the user who created the key, with the user's permissions
|On behalf of the project's virtual user, with the virtual user's permissions

|Where it applies
|In all projects of the organization that the user is a member of
|In the virtual user's project

|Which limit the spending counts toward
|Toward the user's limit
|Toward the virtual user's limit. The limit restricts the total spending with all of its keys

|Who creates it
|Any user — for themselves
|The project owner and administrators, as well as organization administrators

|When it stops working
|When the user is removed from the organization, the user's keys are deleted
|When the virtual user is disabled or deleted. Employee departures do not affect the key
|===

The service stores only the key hash, not the key value itself, and shows the key value only once, when the key is created or reissued.

For each key, the service stores the date of last use.

