# Monitoring {params[number=1;position=prefix;anchor=s3-monitoring]}



<info>


This article was translated with the help of artificial intelligence.

</info>

VK Object Storage supports the [Cloud Audit](../../../monitoring-services/event-log/concepts/about#event-log-about) monitoring service, designed for security event auditing. It allows you to track who accessed buckets, objects, and their settings, and when.

Typical use cases for auditing VK Object Storage:

- incident investigation — determine who deleted a bucket or object, or changed an access policy or access control list (ACL), and when;
- data access analysis — track who read and uploaded objects, and created and deleted access keys;
- tracking bucket configuration changes — lifecycle rules, CORS, notifications, static website hosting.

The full list of VK Object Storage events and the methods that register them is available on the [VK Object Storage events](../../../monitoring-services/event-log/concepts/logged-events/s3-events#event-log-s3) page.

You can [view and search](../../../monitoring-services/event-log/instructions/view-event-log#event-log-manage) VK Object Storage events via the Cloud Audit API. To display only VK Object Storage events in the log, use `source_id=s3`. Event records are stored for the last 7 days.

The full list of API parameters is available in the Cloud Audit [API specification](../../../tools-for-using-services/api/api-spec/audit-api#api-spec-audit).
