# {heading(Monitoring)[id=s3-monitoring]}

{include(/en/_includes/_translated_by_ai_en.md)}

{var(s3)} supports the {linkto(../../../monitoring-services/event-log/concepts/about#event-log-about)[text=Cloud Audit]} monitoring service, designed for security event auditing. It allows you to track who accessed buckets, objects, and their settings, and when.

Typical use cases for auditing {var(s3)}:

- incident investigation — determine who deleted a bucket or object, or changed an access policy or access control list (ACL), and when;
- data access analysis — track who read and uploaded objects, and created and deleted access keys;
- tracking bucket configuration changes — lifecycle rules, CORS, notifications, static website hosting.

The full list of {var(s3)} events and the methods that register them is available on the {linkto(../../../monitoring-services/event-log/concepts/logged-events/s3-events#event-log-s3)[text=%text]} page.

You can {linkto(../../../monitoring-services/event-log/instructions/view-event-log#event-log-manage)[text=view and search]} {var(s3)} events via the Cloud Audit API. To display only {var(s3)} events in the log, use `source_id=s3`. Event records are stored for the last 7 days.

The full list of API parameters is available in the Cloud Audit {linkto(../../../tools-for-using-services/api/api-spec/audit-api#api-spec-audit)[text=API specification]}.
