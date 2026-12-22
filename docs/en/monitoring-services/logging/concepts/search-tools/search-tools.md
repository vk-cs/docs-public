The search language allows you to:

- search by one or more filter expressions,
- apply logical and comparison operations.

To filter logs, use the filter parameters in the search field:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 42.8571%;">
<col style="width: 28.5715%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Parameter</th>
<th class="tableblock halign-left valign-top"> Format</th>
<th class="tableblock halign-left valign-top"> Description</th>
<th class="tableblock halign-left valign-top"> Example</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message: "<VALUE>"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Search for records that have the specified values in their messages. It is a default parameter, you do not need to specify it in the request</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message: "Hello world!"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timestamp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timestamp <COMPARISON_OPERATOR> "<VALUE>"`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Search for records sent in a given time interval</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timestamp >= "2022-04-10T00:00:00Z"`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level <COMPARISON_OPERATOR> <VALUE>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Search for records with specified logging levels. Available logging levels are `DEBUG`, `INFO`, `WARN`, `ERROR`, `CRITICAL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level = INFO`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: <VALUE>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Search for records whose `json_payload` text contains specified values. Instead of `json_payload`, you can use a shortened version `payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload: warning`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.field.search`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.<FIELD>: <VALUE>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Lexicographic search of records by the `json_payload` elements. The `json_payload` prefix can be omitted if the root element of the tree does not match any of the parameters. Instead of `json_payload`, you can use a shortened version `payload`.

You can check whether an element exists in `json_payload` using the `EXISTS` operator, for example: `json_payload.result EXISTS`. This filter will output records that have a result element in their `json_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `json_payload.status: created`</p></td>
</tr>
</tbody>
</table>

<warn>


If you do not specify an expression with fields in the search, then by default the search will be based on a substring in the `message` field.

</warn>

## Requirements

1. The characters `"`, `'` and `＼` in an expression are escaped using `＼`.
1. The value does not need to be enclosed in quotes:

   - if it starts with a letter of the Latin alphabet and contains only letters of the Latin alphabet, numbers and underscores;
   - if it is an unsigned integer.

1. Available values for `timestamp`: RFC3339.

## Comparison operators

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Operator</th>
<th class="tableblock halign-left valign-top"> Decoding</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Equal</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `<>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Not equal</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `>`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Greater than</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `<`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Less than</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `<=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Less than or equal to</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `>=`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Greater than or equal to</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `:`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Contains</p></td>
</tr>
</tbody>
</table>

## Filters with multiple conditions

You can combine several conditions in one filter using logical operators:

- `AND`
- `OR`
- `NOT`

## The order of calculations

Use parentheses to specify a specific order of calculations:

```sql
PARAMETER_1: "VALUE_1" AND (PARAMETER_2 = "VALUE_2" OR PARAMETER_3 < "VALUE_3")
```
