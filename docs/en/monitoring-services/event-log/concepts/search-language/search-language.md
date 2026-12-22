The search language allows you to:

- Filter the list of event log entries by one or more parameters;
- Apply logical and comparison operations in filter expressions.

Filtering is available by the following parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`event_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The unique event identifier</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The event occurrence time, [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).

Example: 2006-01-02T15:04:05Z07:00</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`action`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The event type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`request_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The request ID used to communicate with Cloud Logging</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The event severity. Available values: `DEFAULT`,`DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The human-readable description of the event</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The event source identifier</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The IP address of the event source</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The identifier of the user whose actions are associated with the event</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.address`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The IP address of the user</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The project ID in OpenStack</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Additional metadata identifying the user.

Example: the `subject.metadata.email` parameter is the user's email</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The OpenStack resource ID or similar</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The resource type</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`resource.metadata`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Additional metadata that defines the resource.

For example:

- `resource.metadata.service_id` — service name (`DBaaS`)
- `resource.metadata.group_id` — subservice name (`Redis`)
- `resource.metadata.stream_id` — name of the object where the resource is located (`DB_id`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.code`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status code of operation execution.

For example, [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) or [gRPC](https://developers.google.com/maps-booking/reference/grpc-api/status_codes)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status.message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The status description of operation execution</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`labels`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The tags to search for events</p></td>
</tr>
</tbody>
</table>

To filter the list of log entries, use the `<PARAMETER_NAME>/<PARAMETER_VALUE>` pairs in the search string. To filter entries by multiple values of one parameter, list the values one after another.

<info>



If you specify only the parameter value without its name in the search line, the entries will be filtered by the existence of this value in the `message` parameter.

</info>

## Search features

1. `"`, `'`, and `＼` characters in the search string are escaped with `＼`.
1. The value does not need to be quoted if it:

   - Starts with a Latin letter and contains only Latin letters, numbers, and underscores.
   - Is an unsigned integer.
1. Time value format: [RFC3339](https://www.ietf.org/rfc/rfc3339.txt).
1. All values in nested objects are treated as strings and compared in lexicographic order.
1. Search by array parameters is supported using the `:`, `=`, `<>` operators.

## Comparison operators

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Operator</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Example</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Equal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message="search string"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Not equal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message<>"search string"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">More</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity > DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Less</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity < DEBUG`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`>=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">More or less</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp >= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Less or more</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp <= "2023-04-10T10:20:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`:`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Include</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`message: "строка"`</p></td>
</tr>
</tbody>
</table>

## Logical operators

You can combine multiple conditions in one filter expression using logical operators:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Operator</th>
<th class="tableblock halign-left valign-top">Description</th>
<th class="tableblock halign-left valign-top">Example</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AND`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Meets all conditions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`service_id=databases AND severity=ERROR`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`OR`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Meets at least one condition</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=ERROR OR status.code=500`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Does not meet this condition</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NOT message: hello`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`EXIST`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">This parameter is exist</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`subject.metadata.email EXIST`</p></td>
</tr>
</tbody>
</table>

## Calculation order

Use parentheses to specify a specific order of evaluation, for example:

```sql
parameter1: "value1" AND (parameter2 = "value2" OR parameter3 < "value3")
```
This example will find records where `parameter1` contains the substring `"value1"` and at least one of the following conditions is met:

- The value of `parameter2` is equal to `"value2"`.
- The value of `parameter3` is less than `"value3"` in the lexicographic order.

## Examples of expressions

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Expression</th>
<th class="tableblock halign-left valign-top">Search result</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`source.id=iam AND (subject.address="127.0.0.1" OR status.code=500)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All IAM service events that occurred to a user at the `127.0.0.1` IP address or that resulted in the 500 error code</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`severity=CRITICAL AND subject.metadata.email: "@example.ru"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All critical events that occurred for users with the `example.ru` mail domain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timestamp > "2023-06-02T15:04:05Z03:00" AND source.address="127.0.0.1" AND resource.metadata.stream_id="2278584446"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">All events that occurred on the `2278584446` object at the `127.0.0.1` IP address after 15:04:05 on June 2, 2023. The time is specified for the UTC+3 time zone</p></td>
</tr>
</tbody>
</table>
