# Information Security Policy {params[number=1;position=prefix;anchor=it-security-security-policy]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Purpose of the policy {params[number=1.1;position=prefix;anchor=it-security-security-policy-purpose]}

This policy specifies the requirements of the information security policies of the companies within the VK group (hereinafter — VK) as applied to managing and ensuring information security (hereinafter — InfoSec) when providing VK Cloud cloud services.

## Policy scope {params[number=1.2;position=prefix;anchor=it-security-security-policy-scope]}

Applicability: VK Cloud

Applicable from: 01.09.2023

## Managing and ensuring InfoSec when providing VK Cloud services {params[number=1.3;position=prefix;anchor=it-security-security-policy-information-security]}

### Separation of InfoSec responsibilities {params[number=1.3.1;position=prefix;anchor=it-security-security-policy-responsibility-division]}

- Responsibilities and accountability in the area of information security when using cloud services are shared between VK Cloud and consumers of cloud services (hereinafter — the client). The description of the boundaries of responsibility separation is kept up to date within the public documentation available to potential and existing VK Cloud clients.

### Communication with clients {params[number=1.3.2;position=prefix;anchor=it-security-security-policy-communication]}

- VK Cloud provides timely notification to clients about the service status, outages, and changes that may affect them. Such notifications are provided through the [Service Status](https://status.msk.cloud.vk.ru) section on the VK Cloud website, and, for faster notification, in a [dedicated Telegram channel](https://t.me/vk_cloud_alerts).

### InfoSec violation reports {params[number=1.3.3;position=prefix;anchor=it-security-security-policy-reports]}

- Effective interaction between VK Cloud and clients in case of InfoSec violations is an important factor in minimizing the possible consequences of InfoSec incidents. VK has implemented and continuously improves an InfoSec incident management process.
- VK Cloud provides its clients with mechanisms for reporting InfoSec events and incidents. VK Cloud undertakes to notify users about incidents that have affected them. When incident investigation is necessary, VK Cloud guarantees interaction with clients and provision of the necessary information.

### InfoSec during development and deployment of cloud services {params[number=1.3.4;position=prefix;anchor=it-security-security-policy-development]}

- The development and deployment of VK Cloud cloud services are performed in accordance with InfoSec requirements.
- InfoSec requirements for VK Cloud cloud services are formed based on a security analysis of the architecture of the services being developed and deployed, as well as best practices in the field of information security.
- Upon completion of development, comprehensive testing of the developed services or changes to them is carried out, including verification of InfoSec requirements implementation and code security.
- Product teams and development teams undergo training and awareness programs on secure development.

### Risks from authorized insiders, access management {params[number=1.3.5;position=prefix;anchor=it-security-security-policy-access-control]}

- VK Cloud takes into account the risk of unauthorized access to client data by authorized insiders and takes measures to minimize it. VK Cloud strictly controls access to storage systems and databases.
- An access management policy for VK Cloud employees and contractors has been implemented, InfoSec events are logged and monitored, and authentication methods are regulated. Only authorized employees of VK or VK contractors are granted access to VK Cloud resources, based on the principle of least privilege.
- User accounts and their rights are reviewed to minimize InfoSec risks associated with the accumulation of excessive privileges, unauthorized access, and misuse of VK Cloud information resources.
- Access to client data is strictly restricted and granted only to employees who need it to perform their job duties. All employees sign a confidentiality agreement, and regular training and information security awareness programs are conducted.

### Lifecycle and client access management {params[number=1.3.6;position=prefix;anchor=it-security-security-policy-lifecycle]}

- The beginning of the client lifecycle is the creation of an account on the VK Cloud platform. Subsequently, the management of client user access rights is performed by the client itself, including creating users, configuring access levels, two-factor authentication, etc.
- VK Cloud provides support to its clients at all stages of their lifecycle within the technical support service.
- Client data deletion is performed either upon account deletion on the VK Cloud platform or upon client deactivation in case of non-payment for the provided services.

### Virtualization security {params[number=1.3.7;position=prefix;anchor=it-security-security-policy-virtualization]}

- VK Cloud pays attention to ensuring virtualization security. To this end, VK Cloud provides control and management of access to the virtual infrastructure, protection against unauthorized access to the virtual infrastructure, protection against network attacks, and vulnerability management.

### Isolation of cloud service clients {params[number=1.3.8;position=prefix;anchor=it-security-security-policy-isolation]}

- VK Cloud infrastructure resources run on dedicated physical servers that are not used for the virtualization environment. Access from client networks to service networks is impossible.
- The client's VK Cloud virtual environment is isolated from other clients. Information flow management is performed at the level of client virtual machines.
- Isolation between clients is ensured: at the network level, at the hypervisor level, and at the application level. When creating a virtual machine, the client independently configures firewall rules or selects a proposed network profile.