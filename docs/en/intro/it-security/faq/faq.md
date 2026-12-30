# Frequently asked questions {params[number=1;position=prefix;anchor=it-security-faq]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Compliance {params[number=1.1;position=prefix;anchor=it-security-faq-requirements-compliance]}

<details>
<summary>What regional and international security standards does VK Cloud comply with?</summary>


Detailed information is available in the [Certificates, licenses and attestations](../certificates) section and on the [Certificates and licenses](https://cloud.vk.ru/cloud-platform/certificates/) page.

Additional documents are provided after signing a non-disclosure agreement (NDA).
</details>

<details>
<summary>Does VK Cloud comply with PCI DSS requirements?</summary>


Yes, it does. Detailed information is available in the [Certificates, licenses and attestations](../certificates) section and on the [Certificates and licenses](https://cloud.vk.ru/cloud-platform/certificates/) page.
</details>

<details>
<summary>Is there a process for independent assessment (audit) of VK Cloud security measures by internationally recognized companies?</summary>


Yes, there is. For more details, see the [Platform security](../platform-security#conducting_security_checks) section.
</details>

<details>
<summary>Does VK Cloud engage subcontractors to provide services?</summary>


VK Cloud may engage subcontractors to provide services. Clients who may be affected are informed about this.

VK Cloud ensures that contracts with subcontractors include the necessary information security measures that comply with VK Cloud's information security obligations to its clients.
</details>

## Responsibility division {params[number=1.2;position=prefix;anchor=it-security-faq-responsibility-division]}

<details>
<summary>How is responsibility divided between VK Cloud and the client?</summary>


VK Cloud is responsible for the security of the cloud infrastructure, while the client is responsible for the security of their systems and data deployed inside the cloud.

When using the special service [Cloud 152-FZ](https://cloud.vk.ru/solutions/152-fz/), responsibility for personal data storage is also divided.

For more details, see the [Cloud security](https://cloud.vk.ru/cloud-security/) page.
</details>

<details>
<summary>Is encryption of the client's application endpoints provided?</summary>


This is the client's own responsibility.

For more details on the division of responsibility, see the question above.
</details>

<details>
<summary>Is it possible to use proprietary cryptographic information protection means (CIPM) for personal data information systems (PDIS) under 152-FZ?</summary>


Yes, it is possible.
</details>

<details>
<summary>Can information stored and processed in VK Cloud be labeled?</summary>


Yes, the client chooses the possible methods for labeling their information themselves.
</details>

## Accounts {params[number=1.3;position=prefix;anchor=it-security-faq-accounts]}

<details>
<summary>Who creates accounts?</summary>


Accounts can be created:

- by the user themselves after [registration](../../../intro/onboarding/account#onboarding-account);
- via export from LDAP systems.

After registration, the client manages access rights themselves, including inviting users, configuring the access level, two-factor authentication, etc.
</details>

<details>
<summary>What secure authentication methods are used for management console (management console) users?</summary>


Authentication is performed using a login and password, which are not transmitted in plain text. Additionally, you can [enable two-factor authentication (2FA)](../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) using TOTP.
</details>

<details>
<summary>What is recommended for protecting a management console account?</summary>


Use long and complex passwords consisting of multiple character categories, and also [enable two-factor authentication (2FA)](../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) for the account.
</details>

<details>
<summary>Is Single Sign-On (SSO) technology supported for VK Cloud users?</summary>


Yes, it is supported. The client's SSO system can be connected for logging in to the VK Cloud [management console](https://msk.cloud.vk.ru/app/) using SAML or ADFS protocols.
</details>

<details>
<summary>Can a password policy that meets the client's requirements be applied?</summary>


Yes, it can. To do this, you need to connect the client's LDAP server to the platform using SAML or ADFS protocols and control the password policy on that server.
</details>

<details>
<summary>Is a Role Based Access Control (RBAC) model used?</summary>


Yes, it is. For more details, see the [Role-based access control model](../../../../ru/access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) section.
</details>

<details>
<summary>Is it possible to configure temporary access to resources (Just in Time Access, JIT) without creating a user?</summary>


Yes, it can be implemented on the client side using SAML.
</details>

<details>
<summary>What should be done in case of account compromise?</summary>


Immediately try to [change the password](../../../tools-for-using-services/vk-cloud-account/instructions/account-manage/editinfo#account-manage-editinfo-password). If that fails, contact [technical support](/en/contacts) and select the service type in your ticket: **VK Cloud** → **Report a problem** → **Management console and account** → **Account has been hacked**.
</details>

## Network security {params[number=1.4;position=prefix;anchor=it-security-faq-network-security]}

<details>
<summary>How do I configure network security groups?</summary>


Detailed information is available in the [Security groups](../../../networks/vnet/instructions/secgroups#vnet-secgroups) section.
</details>

<details>
<summary>Are Anti-DDoS protection and Web Application Firewall (WAF) used?</summary>


You can connect these services by submitting a request in the [management console](https://msk.cloud.vk.ru/app/) in the **Special services** section or on the [website](https://cloud.vk.ru/waf/). For more details about these special services, see the [WAF and AntiDDoS](/en/security/firewall-and-protection-ddos) section.
</details>

<details>
<summary>What DDoS protection and web firewall solutions are provided by VK Cloud?</summary>


- When using the **AntiDDoS** special service, the client can choose between the StormWall, ServicePipe and Variti solutions.
- When using the **WAF** special service, the client can choose between the Positive Technologies Cloud WAF, SolidWAF and WebMonitorex solutions.
</details>

<details>
<summary>How are clients separated?</summary>


Isolation between clients is provided at the following levels:

- network,
- hypervisor,
- application.

The VK Cloud client's [projects](../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) are isolated from other clients. Information flows are managed at the level of client VMs. VK Cloud infrastructure resources run on dedicated physical servers that are not used for operating in a virtualization environment. Access from client networks to service networks is impossible. When creating a VM, the user configures firewall rules themselves or selects a suggested security group.
</details>

<details>
<summary>Is it possible to gain access to someone else's data?</summary>


No. VK client projects are created for each client and isolated from other clients. Reuse of one client's projects by other clients is not allowed.
</details>

## Other {params[number=1.5;position=prefix;anchor=it-security-faq-other]}

<details>
<summary>How is information security event monitoring performed?</summary>


Information security events of VK and VK Cloud infrastructures are monitored by the VK SOC duty shift on a 24/7 basis. SIEM is used to collect and store information security events. Access to information security event logs is restricted by SIEM tools.

VK Cloud users have access to the following event monitoring services:

- [Cloud Audit](../../../tools-for-using-services/account/instructions/actionslogs#tools-account-actionslogs),
- [Cloud Logging](/en/monitoring-services/logging),
- [Cloud Monitoring](/en/monitoring-services/monitoring).
</details>

<details>
<summary>How is time synchronized?</summary>


Using NTP servers of the VK infrastructure, which, in turn, are synchronized with the [NTP Pool](https://www.ntppool.org/zone/ru).
</details>

<details>
<summary>Is it possible to configure forwarding of the VK Cloud action log to external SIEM systems?</summary>


Yes, it is. For more details, see the [API reference](../../../tools-for-using-services/api/api-spec/logging#api-spec-logging).
</details>

<details>
<summary>How long is the VK Cloud action log retained?</summary>


Approximately one year. It is recommended to configure the delivery of information from the log to the client's SIEM systems.
</details>

<details>
<summary>How are logs and other records obtained when using VK Cloud services protected?</summary>


Records are protected through access restriction and control over this information.
</details>

<details>
<summary>What should be done in case of information security incidents?</summary>


Report suspected information security incidents via [technical support](/en/contacts). After the request is received, the area of responsibility is determined:

- If the information security incident falls within the client's area of responsibility, the client resolves the incident themselves.
- If the information security incident falls within the VK Cloud area of responsibility, VK Cloud handles the incident.

VK Cloud informs clients about outages and incidents that may affect them in the [Service status](https://status.msk.cloud.vk.ru) section and in the [Telegram channel](https://t.me/vk_cloud_alerts).
</details>

<details>
<summary>Can VK Cloud services be scanned for vulnerabilities by the client's specialists or with the involvement of external organizations?</summary>


Yes, it is possible upon agreement.
</details>

<details>
<summary>Does VK Cloud provide a backup service?</summary>


Yes, for more details see the [Cloud Backup](/en/storage/backups) section.

Responsibility for organizing backup and recovery processes lies with the users themselves.
</details>

<details>
<summary>Is separate storage of VK Cloud service backups organized?</summary>


Yes, it is. A geographically distributed S3 storage is used for storing backups (SLA of 99.9999% for data preservation).
</details>

<details>
<summary>Is guaranteed data destruction provided?</summary>


Yes, it is.
</details>

<details>
<summary>How is protection against VK Cloud administrators accessing client data ensured?</summary>


VK Cloud is monitored by the Security Operations Center (SOC) and SIEM systems (Security Information and Event Management).

Administrators perform mandatory authentication and use specially configured intermediate hosts (jump hosts).

For more details, see the [Platform security](../platform-security) section.
</details>

<details>
<summary>How is data protected when transmitted over public data networks?</summary>


Secure TLS and HTTPS protocols are used. If necessary, clients can configure additional data encryption.
</details>

<details>
<summary>Can utilities capable of bypassing normal operating procedures or security procedures be used?</summary>


When using VK Cloud, it is prohibited to use service programs (utilities) capable of bypassing normal operating procedures or security procedures without agreement with VK Cloud. By using VK Cloud services, you accept the terms of the [agreements](/en/start/legal) that govern the rules for working with the platform.

In turn, VK Cloud guarantees that the use of such programs by VK Cloud personnel is strictly limited and controlled.
</details>

<details>
<summary>How can I learn about changes in VK Cloud that may affect users?</summary>


VK Cloud timely informs users about the status of services, outages and changes that may affect them in the [Service status](https://status.msk.cloud.vk.ru) section and in the [Telegram channel](https://t.me/vk_cloud_alerts).
</details>

<details>
<summary>How often are temporary files and documents deleted?</summary>


Temporary files and documents are deleted within 1 month.
</details>