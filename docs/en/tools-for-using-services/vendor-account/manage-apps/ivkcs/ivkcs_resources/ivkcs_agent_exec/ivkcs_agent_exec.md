# The ivkcs_agent_exec resource {params[number=1;position=prefix;anchor=ivkcs_agent_exec]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The arguments of the `ivkcs_agent_exec` resource are given in [table 1](#tab_arguments).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 1 — Arguments of the ivkcs_agent_exec resource</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`uuid`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Service deployment identifier</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Common name for the scripts described in the `step` argument</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`hosts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
List of hostnames where the script will be executed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, list elements — string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`step`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Describes the scripts that will be run by the agents on the hosts. Defines the order of script execution</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">list, the structure of a single element is given in the table below</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The arguments of a single `step` element are given in [table 2](#tab_arguments1).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_arguments1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 2 — Arguments of a single step element</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 15.3846%;">
<col style="width: 38.4615%;">
<col style="width: 15.3846%;">
<col style="width: 15.3846%;">
<col style="width: 15.3847%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Required</th>
<th class="tableblock halign-left valign-top">Resource recreation upon value change</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`index`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script index that determines the execution order</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script language. Possible values:

* `bash`
* `python`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`options`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script execution parameters</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
set, list arguments — in [table 3](#tab_script_options)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`content`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script body</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

The `options` arguments for describing script options are given in [table 3](#tab_script_options).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_script_options" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Table 3 — Script options</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Name</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Format</th>
<th class="tableblock halign-left valign-top">Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`environment_variables`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
List of environment variables additional to the system environment variables</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, list elements — string in the format `<ENVIRONMENT_VARIABLE_NAME>=<VALUE>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`exit_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Expected script exit codes.

If an exit code indicating successful script execution is received, the script is assigned the `success` status.

If an exit code indicating script termination with an error is received, the script will be run again. If, as a result of all retry attempts, the script terminates with an error, the script status is `failed`

The retry parameters are set in the options:

* `attempts`
* `attempt_pause`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, list elements — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0, -1`.

Code `0` — the script completed successfully.

Code `-1` — with an error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`halt_codes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script exit codes for which the script will not be run again</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
list, list elements — integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`125`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_signal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Signal sent to the script if its execution timeout is exceeded — `SIGTERM`.

The timeout is set in the `timeout` option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`15`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`stop_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Timeout counted from the moment the `SIGTERM` signal is received. When the timeout expires, the process is forcibly terminated — `SIGKILL`.

Example values:

* `1m`.
* `15s`.
* `1h`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`cwd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Directory for script execution</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`/tmp`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
User on whose behalf the script will be run.

<warn>



If the specified user is not found, the script will be run as the default user.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`root`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`group`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
User group on whose behalf the script will be run.

<warn>



If the specified user group is not found, the script will be run as the default group.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`root`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Script execution timeout. If the script does not complete within the timeout, the `SIGTERM` signal is sent to it (set in the `stop_signal` option).

The value is set in the same format as the `stop_timeout` option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`60s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`attempts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Number of attempts to rerun the script if exit codes indicating script termination with an error are received (set in the `exit_codes` option).

<warn>



Codes from the `halt_codes` list do not cause the script to be rerun.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`3`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`attempt_pause`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Duration of the pause between script reruns.

The value is set in the same format as the `stop_timeout` option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_before`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Duration of the pause before the script is started.

The value is set in the same format as the `stop_timeout` option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`pause_after`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Duration of the pause after the script completes.

The value is set in the same format as the `stop_timeout` option</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`0`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`store_result`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Whether to save the script execution result to the host disk</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
true</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`structured_result_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Path to the file with the formatted script result</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
—</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`once`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Determines whether the script will be executed only once or at every redeployment of the service.

If set to `true`, the script will be executed only during the initial service deployment</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
boolean</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`false`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

For each script described in `step`, the `ivkcs_agent_exec` resource returns the `hash` attribute (string format), which contains the script hash to be passed to the configuration management service. Using the received values, the configuration management service compares the current and target (described in the Terraform manifest) state of the hosts.