VK Object Storage allows you to prevent objects from being deleted or overwritten using the object lock feature. Object lock in VK Object Storage ensures the following:

- Resistance to cyberattacks. Immutable backups allow you to restore objects in their uncompromised state.
- Data integrity and error protection. The immutability of objects ensures that critical information is protected from accidental or malicious deletion, as well as damage caused by human error or software failure.
- Compliance with regulatory requirements. To ensure auditing and legal relevance, the law might require that data be retained unchanged for a specified time.

You can only use object lock in buckets created with this feature explicitly enabled, for example, via [AWS CLI](/ru/storage/s3/instructions/buckets/create-bucket#ways_to_create_bucket "change-lang").

## Object lock types

In VK Object Storage, two types of object lock are supported: retention period and legal hold. These types can be used separately or together for the same object, offering flexible protection scenarios.

You can only enable object lock in a bucket with [versioning](/en/storage/s3/concepts/versioning) enabled. After you enable object lock, you cannot suspend bucket versioning while the lock remains enabled.

### Retention period {params[anchor=temporary_lock]}

A retention period provides a temporary lock for a fixed amount of time. Two modes of the retention period are supported: a managed `GOVERNANCE` lock and a strict `COMPLIANCE` lock.

In both modes of the retention period:

- An object cannot be deleted before its specified expiration date.
- The locking period cannot be reduced, only prolonged.

#### Governance lock {params[anchor=governance-lock]}

A managed `GOVERNANCE` lock is best suited for implementing internal data protection policies. It prevents developers or automated scripts from accidentally deleting critical files while allowing administrators to perform necessary data management operations.

If the `GOVERNANCE` lock is used, a user with the `WRITE` [permissions](/ru/storage/s3/concepts/access/s3-acl#permissions "change-lang") can bypass it as follows:

- Delete the object before its specified expiration date.
- Reduce the locking period.
- Change the mode to `COMPLIANCE`.

#### Compliance lock {params[anchor=compliance-lock]}

A strict `COMPLIANCE` lock provides the highest level of protection. With this lock, no user can overwrite or delete the object, including the project administrator, before its specified expiration date.

This mode is best suited for meeting strict regulatory or legislative requirements (for example, Federal Law No. 152-FZ), where the immutability of data must be guaranteed at the technical and procedural level.

### Legal hold {params[anchor=legal-hold-lock]}

A legal hold has no expiration date, and it remains in place until you explicitly remove it. A user with the `WRITE` [permissions](/ru/storage/s3/concepts/access/s3-acl#permissions "change-lang") can apply this type of lock or remove it from an object at any time.

A legal hold is valid regardless of the retention period set for an object and takes precedence over it.

A legal hold is used in situations with indefinite data retention, such as court proceedings, internal audits, or investigations. The data remains protected until the relevant process is completed, after which the legal hold can be removed.

## Deleting locked objects {params[anchor=deleting-locked-objects]}

Attempting to delete an object with object lock enabled produces different results depending on whether a version ID is used:

- in the `versionId` parameter of an API request with the `DeleteObject` or `DeleteMultipleObjects` methods, or the AWS CLI `delete-object` and `delete-objects` commands;
- when deleting an object in the control panel with the **Show object versions** option enabled.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Version ID usage</th>
<th class="tableblock halign-left valign-top"> What happens</th>
<th class="tableblock halign-left valign-top"> Can it be bypassed</th>
<th class="tableblock halign-left valign-top"> Result</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> No version ID</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The protected version is not deleted. Instead, a [delete marker](/en/storage/s3/concepts/versioning#delete-marker) is created and becomes the current version of the object</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Not applicable, because no version is actually deleted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The [delete marker](/en/storage/s3/concepts/versioning#delete-marker) becomes the current version of the object; the previous version is not deleted</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Locked version ID specified</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Deletion of the specified version is attempted</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Only for [managed retention period mode](#governance-lock) (`GOVERNANCE`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> The operation is rejected. The object cannot be deleted until the [retention period](#temporary_lock) expires or the [legal hold](#legal-hold-lock) is removed</p></td>
</tr>
</tbody>
</table>

A [delete marker](/en/storage/s3/concepts/versioning#delete-marker) cannot be locked. When you delete a delete marker, the previous version of the object becomes the current version.

## Comparison of object lock types

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Parameter**</p></td>
<td class="tableblock halign-left valign-top" colspan="2"><p class="tableblock">**Retention period**</p></td>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">**Legal hold**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Governance mode**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">**Compliance mode**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Protection type</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Temporary (for a fixed amount of time)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Temporary (for a fixed amount of time)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Indefinite (must be explicitly removed)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Can the lock be bypassed or removed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes, if you have the required permissions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">No</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes, if you have the required permissions</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Can the locking period be changed</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Yes, if you have the required permissions</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">It can only be prolonged</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">N/A</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Main use case</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Protection against accidental deletions, internal policies</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Regulatory and legislative requirements</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Court and audit requirements</p></td>
</tr>
</tbody>
</table>
