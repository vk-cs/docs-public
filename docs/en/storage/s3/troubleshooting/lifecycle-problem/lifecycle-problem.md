# Lifecycle rules are not applied {params[number=1;position=prefix;anchor=s3-lifecycle-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

[Lifecycle](../../concepts/lifecycle#s3-concepts-lifecycle) rules are configured for automatic object deletion, but objects are not deleted after the specified period expires.

This issue may occur if the object key specified in the rules contains typos.

### Solution {params[anchor=s3-lifecycle-problem-resolve]}

1. Make sure that the [object key](../../concepts/about#s3-concepts-about-object-key) specified in the rule exactly (case-sensitively) matches the object key in the bucket.
1. If the object key is specified correctly, wait 24–48 hours for the rule to be applied. This delay is normal service behavior, not an error.
1. If the issue persists, contact [technical support](/en/contacts).