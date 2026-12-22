


<info>


This article was translated with the help of artificial intelligence.

</info>

The Marketplace service and the SaaS application interact with each other via a [SaaS broker](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_vendor_index_type_services) using the VK OSB protocol. The protocol is provided by the VK Cloud platform.

Requirements for the SaaS broker:

* The broker must implement methods that describe the lifecycle of service instances. The methods are shown in the diagram.

    <details>
    <summary>Broker interaction scheme with the marketplace and the SaaS application</summary>


    <img src="../assets/SaaS_broker.png" alt="" class="pp-img--align-left pp-img-noBorder" />

    
    </details>

* The broker must have authentication configured over the secure HTTPS protocol with a certificate issued by a trusted certificate authority.

    <err>

    

    The use of self-signed certificates is prohibited.

    

    </err>

The SaaS application provider develops the SaaS broker entirely on their own or based on a template provided by the VK Cloud platform. The template already implements the interaction between the marketplace and the broker. It needs to be supplemented with a description of the broker's interaction with a specific SaaS application. The template is written in Python based on the [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps) framework.

These instructions are intended for the case of developing a SaaS broker based on the template from VK Cloud.

## Preparatory steps {params[anchor=preparatory_steps]}

1. Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). In the email, request:
   * the VK OSB protocol;
   * the template for developing a SaaS broker;
   * the names of the test and public Marketplace namespaces and access to them.

1. Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) with an icon attached in SVG format at least 62 × 62 pixels in size. The size of the icon file must not exceed 1 MB.

   The service icon is displayed in the service card:

   * In the marketplace catalog.
   * On the **Service description** tab on the service page.

   A reply email will be sent containing the icon URL, which is specified in the [service configuration JSON file](../../../reference/saas-apps-reference/saas-param).

1. [Register](/en/intro/onboarding/account) with VK Cloud. A VK Cloud account is required to test the application in the marketplace.

## 1. Describe the service configuration (tariff plans, options) {params[anchor=service_config]}

1. Create a `catalog_<SERVICE_NAME>.json` file.
1. In the JSON file, describe the service configuration using the following structure:

    
    
    ```json
    {
        "services": [
        {
        <SERVICE_PARAMETERS>,
        "preview": {
            "parameters": [
                {
                "name": "<OPTION_NAME_1>" // Name of the first pricing option
                },
                {
                "name": "<OPTION_NAME_2>" // Name of the second pricing option
                },
                ...
            ]
            },
        "plans": [
            { // Description of the first pricing plan
                <PLAN_PARAMETERS>,
                "display": {
                },
                "billing": {
                },
                "schemas": {
                }
            },
            { // Description of the second pricing plan
                <PLAN_PARAMETERS>,
                "display": {
                },
                "billing": {
                },
                "schemas": {
                }
            },
            ...
            ]
        }
        ]
    }
    ```
    
    Here:
    
    * `<SERVICE_PARAMETERS>` — [service parameters](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/saas-param).
    * The `preview` and `plans` sections together define the appearance of the [pricing plan matrix](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_tariff_matrix). The matrix will display all pricing plans specified in the `plans` section and the pricing options specified in the `preview` section.
    * The `parameters` array of the `preview` section contains the names of pricing options and can be empty. These names are used only in the configuration JSON file. In the marketplace interface, pricing options will be displayed with the names specified in the [schemas section](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/schemas-section) by the `description` parameter of these options.
    * The `plans` section describes pricing plans and their options, and for each plan contains the following blocks:
    
      * `<PLAN_PARAMETERS>` — [plan parameters](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/saas-plan).
      * [The display section](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/display-section) describes the pricing plan configuration wizard.
      * [The billing section](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/billing-section) contains information about the cost and billing method of the plan and its options.
      * [The schemas section](/en/tools-for-using-services/vendor-account/reference/saas-apps-reference/schemas-section) lists the pricing options of the plan.
    
    <details>
    <summary>Example of a configuration JSON file</summary>

    
    ```json
    {
      "services": [
        {
          "id": "04527a41-XXXX-57e1aecb3ebc",
          "revision": "v. 1.0",
          "name": "VK Testers",
          "short_description": "A crowdtesting program with a community of thousands of beta testers and its own platform for working with data",
          "full_description": "We offer a convenient bug tracker for organizing the testing process:\n   - Process automation via API\n   - Flexible project configuration\n   - Integration with external task trackers\n   - Distribution of test builds\n   - Desktop and mobile versions of the bug tracker",
          "singleton": false,
          "auto_bind": true,
          "icon": "https://vk.ru/images/bugs/vktesters_logo.svg",
          "help": "http://vk.cc/vktesters_po_faq",
          "bindable": true,
          "plan_updateable": true,
          "deactivatable": false,
          "bindings_retrievable": true,
          "instances_retrievable": true,
          "preview": {
            "parameters": [
              {
                "name": "api_requests_daily_limit"
              },
              {
                "name": "products"
              },
              {
                "name": "members"
              }
            ]
          },
          "plans": [
            {
              "id": "f6593bfb-c0b8-40a3-8b82-c05e07f6ae9a",
              "revision": "v. 2.0",
              "name": "free",
              "description": "Free",
              "free": true,
              "metadata": {
                  "test_ns": ["test"],
                  "prod_ns": ["vkcs_ru"]
              },
              "refundable": true,
              "billing_cycle_flat": "1 mons",
              "display": {
                "pages": [
                  {
                    "name": "Settings",
                    "index": 0,
                    "groups": [
                      {
                        "name": "",
                        "index": 0,
                        "parameters": [
                          {
                            "name": "api_requests_daily_limit",
                            "index": 0
                          },
                          {
                            "name": "groups",
                            "index": 1
                          },
                          {
                            "name": "products",
                            "index": 2
                          },
                          {
                            "name": "members",
                            "index": 3
                          }
                        ]
                      }
                    ]
                  }
                ]
              }
              "billing": {
                "cost": 0,
                "options": {
                  "products": {
                    "base": 5,
                    "cost": 100,
                    "unit": {
                      "size": 10
                    }
                  },
                  "groups": {
                    "base": 0,
                    "cost": 200,
                    "unit": {
                      "size": 5
                    }
                  },
                  "members": {
                    "base": 5,
                    "cost": 100,
                    "unit": {
                      "size": 1
                    }
                  },
                  "checklists_per_product": {
                    "base": 2,
                    "cost": 50,
                    "unit": {
                      "size": 1
                    }
                  },
                  "api_requests_daily_limit": {
                    "base": 1000,
                    "cost": 50,
                    "unit": {
                      "size": 1000,
                      "measurement": "Requests per day"
                    }
                  }
                }
              },
              "schemas": {
                "service_instance": {
                  "create": {
                    "parameters": {
                      "$schema": "http://json-schema.org/draft-04/schema#",
                      "type": "object",
                      "properties": {
                        "products": {
                          "description": "Number of products",
                          "hint": "The maximum number of projects tested on the platform: reports and checklists are attached to products, and builds are uploaded to them.",
                          "type": "integer",
                          "minimum": 0,
                          "default": 0
                        },
                        "groups": {
                          "type": "integer",
                          "description": "Number of user groups",
                          "hint": "The ability to split the customer's employees into separate groups with different permissions in the selected products. The tool allows you to structure access and tested products by combining them into groups according to specified criteria, which increases the level of control.",
                          "minimum": 0,
                          "default": 0
                        },
                        "members": {
                          "type": "integer",
                          "description": "Number of members",
                          "hint": "The number of employees of the customer's company who can use the testing infrastructure and process reports from VK Testers testers.",
                          "minimum": 0,
                          "default": 0
                        },
                        "checklists_per_product": {
                          "type": "integer",
                          "description": "Number of checklists per product",
                          "hint": "A checklist is a list of actions to be performed when testing a product. A larger number of checklists allows for better structuring of the checks performed by VK Testers participants.",
                          "minimum": 0,
                          "default": 0
                        },
                        "api_requests_daily_limit": {
                          "type": "integer",
                          "description": "Access to the open API",
                          "hint": "The open API helps integrate the testing platform into the work of solutions already in use at your company. An increased daily request limit allows you to support more integrations simultaneously.",
                          "minimum": 0,
                          "default": 0
                        },
                        "report_notifications": {
                          "type": "boolean",
                          "description": "Notifications about new reports",
                          "hint": "Configuring instant notifications for company employees when new reports appear.",
                          "const": false
                        }
                      }
                    }
                  },
                  "update": {
                    "parameters": {
                      "$schema": "http://json-schema.org/draft-04/schema#",
                      "type": "object",
                      "properties": {
                        "products": {
                          "description": "Number of products",
                          "hint": "The maximum number of projects tested on the platform: reports and checklists are attached to products, and builds are uploaded to them.",
                          "type": "integer",
                          "minimum": 0,
                          "default": 0
                        },
                        "groups": {
                          "type": "integer",
                          "description": "Number of user groups",
                          "hint": "The ability to split the customer's employees into separate groups with different permissions in the selected products. The tool allows you to structure access and tested products by combining them into groups according to specified criteria, which increases the level of control.",
                          "minimum": 0,
                          "default": 0
                        },
                        "members": {
                          "type": "integer",
                          "description": "Number of members",
                          "hint": "The number of employees of the customer's company who can use the testing infrastructure and process reports from VK Testers testers.",
                          "minimum": 0,
                          "default": 0
                        },
                        "checklists_per_product": {
                          "type": "integer",
                          "description": "Number of checklists per product",
                          "hint": "A checklist is a list of actions to be performed when testing a product. A larger number of checklists allows for better structuring of the checks performed by VK Testers participants.",
                          "minimum": 0,
                          "default": 0
                        },
                        "api_requests_daily_limit": {
                          "type": "integer",
                          "description": "Access to the open API",
                          "hint": "The open API helps integrate the testing platform into the work of solutions already in use at your company. An increased daily request limit allows you to support more integrations simultaneously.",
                          "minimum": 0,
                          "default": 0
                        },
                        "report_notifications": {
                          "type": "boolean",
                          "description": "Notifications about new reports",
                          "hint": "Configuring instant notifications for company employees when new reports appear.",
                          "const": false
                        }
                      }
                    }
                  }
                },
                "service_binding": {
                  "create": {
                    "parameters": {
                      "type": "object",
                      "properties": {
                      }
                    }
                  }
                }
              }
            }
          ]
        }
      ]
    }
    ```
    
    
    </details>
    
    
    
    

## 2. Develop the SaaS broker {params[anchor=saas_broker]}

1. Develop a client for interacting with the API of your service.
1. Develop a service manager that describes the interaction between the broker and the service. To do this, implement the following methods:

   <table class="tableblock frame-all grid-all stretch">
   <colgroup>
   <col style="width: 25%;">
   <col style="width: 75%;">
   </colgroup>
   <thead>
   <tr>
   <th class="tableblock halign-left valign-top">Method</th>
   <th class="tableblock halign-left valign-top">Input data</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Creating a tenant or account</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * The OSB ID of the service instance, which is generated by the marketplace when the service is connected. The OSB ID is passed to the SaaS application so that the SaaS application generates the service instance ID. The service instance ID is used in the methods described below in the table.
   * The tariff plan ID.
   * The tariff plan options described in the service configuration JSON file in the [plans.schemas.service_instance.create section](../../../reference/saas-apps-reference/schemas-section).
   * (Optional) Context containing user information: email, [unique project identifier (PID)](/en/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Updating a tenant or account</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * The service instance ID.
   * The tariff plan ID.
   * The tariff plan options described in the service configuration JSON file in the [plans.schemas.service_instance.update section](../../../reference/saas-apps-reference/schemas-section)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Retrieving and deleting a tenant or account</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">The service instance ID</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Creating service bindings</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * The service instance ID.
   * The service binding parameters described in the service configuration JSON file in the [plans.schemas.service_binding.create section](../../../reference/saas-apps-reference/schemas-section).
   * (Optional) Context containing user information: email, [unique project identifier (PID)](/en/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view)</p></td>
   </tr>
   <tr>
   <td class="tableblock halign-left valign-top"><p class="tableblock">Retrieving and deleting service bindings</p></td>
   <td class="tableblock halign-left valign-top"><p class="tableblock">
   * The service instance ID.
   * The service binding ID</p></td>
   </tr>
   </tbody>
   </table>

1. Integrate the client into the service manager.
1. Configure authentication in the broker.

1. If the SaaS application has postpaid tariff options and metrics for them are collected using the [pull model](/en/tools-for-using-services/vendor-account/manage-apps/concepts/about#billing_pull), perform additional steps:

    1. In the service manager, implement a method for obtaining a report on the actually consumed resources of the SaaS application. In response to the request, the broker must send the report to the marketplace.

        <details>
        <summary>Example of a report on the actually consumed resources of the SaaS application</summary>


        ```json
        {
            "batch_id": 35,
            "data": [
                {
                "kind": "vms",
                "type": "cb",
                "unit": "month",
                "price": 600.0,
                "value": 1.0,
                "plan_uuid": "2f070fe3-3e31-4482-bad4-a4d0c36bab31",
                "instance_uuid": "d1dff97c-df6c-45a7-95e1-b539a8d77721"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 3.3,
                "value": 2.4474525451660156,
                "plan_uuid": "2f070fe3-3e31-4482-bad4-a4d0c36bab31",
                "instance_uuid": "d1dff97c-df6c-45a7-95e1-b539a8d77721"
            },
            {
                "kind": "vms",
                "type": "cb",
                "unit": "month",
                "price": 600.0,
                "value": 0.0,
                "plan_uuid": "354df2fa-5ec3-45e1-b99b-7d45840cf3df",
                "instance_uuid": "3910e993-63f0-4a90-95d7-5eea35785c29"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 3.3,
                "value": 0.0,
                "plan_uuid": "354df2fa-5ec3-45e1-b99b-7d45840cf3df",
                "instance_uuid": "3910e993-63f0-4a90-95d7-5eea35785c29"
            },
            {
                "kind": "storage",
                "type": "cb",
                "unit": "GB-month",
                "price": 7.0,
                "value": 0.0,
                "plan_uuid": "d719f348-3497-4341-8465-a438bfcc2d96",
                "instance_uuid": "f10e67be-dfd7-4dcd-917c-4bfd3cd64ce2"
            }
            ]
        }
        ```
  
        Here:

        * `batch_id` — the report ID generated by the broker.
        * `kind` — the tariff option name. It must match the name used in the service configuration file.
        * `type` — the service name. It must match the `SERVICE_NAME` parameter specified in the name of the service configuration file (`catalog_<SERVICE_NAME>.json`).
        * `unit` — the measurement unit of the option.
        * `price` — the cost of one unit of the option per month. It must match the `plans.billing.options.cost` value of the specific option specified in the service configuration file.
        * `value` — how many units of the option were actually consumed during the month. The value is generated by the SaaS application.
        * `plan_uuid` — the tariff plan ID.
        * `instance_uuid` — the service instance (tenant/account) ID.

        
        </details>

    1. In the service manager, implement a method for notifying the broker that the report has been processed (funds have been charged according to the report or the charge has been scheduled).

## 3. Upload the service configuration to the broker {params[anchor=saas_load_configuration_to_broker]}

1. Navigate to the broker directory.
1. Place the service configuration file `catalog_<SERVICE_NAME>.json` in the `resources` subdirectory.
1. In the `resources/plan_mapping.json` file, specify:

   * `<SERVICE_NAME>` — the service name.
   * `<PLAN_ID>` — the IDs of the tariff plans specified in the `catalog_<SERVICE_NAME>.json` file.
   * `<SAAS_PLAN_ID>` (format: `string`) — the tariff plan IDs on the service side corresponding to the `<PLAN_ID>` tariff plan IDs.

      ```json
      {
        "<SERVICE_NAME>": {
          "<PLAN_ID>": <SAAS_PLAN_ID>,
          "<PLAN_ID>": <SAAS_PLAN_ID>
        }
      }
      ```

   Example of the `plan_mapping.json` file contents:

   ```json
   {
     "VKT": {
       "0dc54b75-XXXX-89d5a47eef71": 1,
       "312b628e-XXXX-080ab4ca3acb": 2,
       "e2ae1588-XXXX-3f5081a799a9": 3,
       "b54e7247-XXXX-7a9dccc22e7b": 4
     }
   }
   ```

1. In the broker directory, rename the `.env.example` file to `.env`.
1. In the `.env` file, specify the service name in `BROKER_MODE`:

   ```json
   BROKER_MODE=<SERVICE_NAME>
   ```

## 4. (Optional) Test the broker locally

1. In the `.env` file in the broker directory, describe the environment variables:

   * `BROKER_PROVIDER_CLIENT_ID` — the broker name for accessing the SaaS application.
   * `BROKER_PROVIDER_SECRET` — the password for the broker to access the SaaS application.
   * `BROKER_PROVIDER_URL` — the URL of the SaaS application.
   * `BROKER_USERNAME` — the marketplace name for interservice interaction with the broker.
   * `BROKER_PASSWORD` — the marketplace password for interservice interaction with the broker.

1. In the `.env` file in the broker directory, specify the variable values for accessing the broker database.
1. Install the Python libraries by running the command:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   pip install -r requirements/prod.txt
   ```

   
   
   </tabpanel>
   </tabs>

1. Start the broker by running the command:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   gunicorn app.main:app --log-file - --workers ${UVICORN_WORKERS:-1} --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${BROKER_PORT:-8000} --timeout ${WORKER_TIMEOUT:-90}
   ```

   
   
   </tabpanel>
   </tabs>

   Example of the response to the broker start command:

   ```console
   INFO:     Started server process [34934]
   INFO:     Waiting for application startup.
   INFO:     Application startup complete.
   INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
   ```

1. After installing the broker, open the [http://0.0.0.0:8000/docs](http://0.0.0.0:8000/docs) page in your browser.

   The page contains the broker API description in the Swagger editor.

1. Make API requests using the following parameters:

   * The value of the VK OSB protocol version `x-broker-api-version` (for example, `"0.1"`).
   * The `BROKER_USERNAME` value from the `.env` file.
   * The `BROKER_PASSWORD` value from the `.env` file.

## 5. Deploy the broker image to the environment

To build the image, use the `Dockerfile` file in the broker template directory.

<warn>



For the Marketplace to be able to interact with the broker and the SaaS application, the broker must be available around the clock.

</warn>

## 6. Register the broker

Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). In the email, specify:

* Company information:

  * the company name,
  * the contact person,
  * the phone number.

* The email address of the user who will receive notifications about errors when creating service instances.
* The broker parameters listed in the table.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The broker name</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The URL to which requests from the marketplace will be sent</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The broker description</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`osb_version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The VK OSB protocol version</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The marketplace name for interservice interaction with the broker.

<err>



It must match the value of the `BROKER_USERNAME` environment variable in the `.env` file of the broker directory

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The marketplace password for interservice interaction with the broker.

<err>



It must match the value of the `BROKER_PASSWORD` environment variable in the `.env` file of the broker directory

</err></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/en/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

After the broker is registered, the SaaS application will become available in the test namespace of the marketplace. The service will be available in the public namespace of the marketplace only after publication.

## 7. Test the service in the marketplace {params[anchor=saas_test_marketplace]}

To check how the service will function in VK Cloud, test it in the test namespace of the marketplace:

1. Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) to receive a grant for testing the service. The funds will be credited to the bonus account of your project in VK Cloud.
1. If you do not have access to the test namespaces specified in the service configuration, send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). In the email, specify:

   * The names of the test Marketplace namespaces specified in the `metadata` parameter of the [service configuration JSON file](../../../reference/saas-apps-reference/saas-param).
   * The email address of the user who needs access to the test Marketplace namespaces.




1. [Go to](https://msk.cloud.vk.ru/app/services/marketplace) the **Marketplace** section of the VK Cloud management console.
1. Click the **All solutions** button.
1. Click your service's card and go to the **Pricing plans** tab.
1. Make sure the configuration wizard for each pricing plan is displayed correctly.
1. Connect the service.
1. Update the service instance:

   1. Change the values of the pricing options of the current pricing plan.
   1. Switch to a new pricing plan.

1. Test the main user scenarios of the service.
1. [Delete](/en/applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) the service instance.


1. If necessary, make changes to the service configuration:

   1. Navigate to the `resources` subdirectory of the broker directory.
   1. Edit the `catalog_<SERVICE_NAME>.json` and `plan_mapping.json` files.
   1. Repeat the testing one more time.

1. If you specified test cost values in the service configuration for the duration of testing and debugging, edit the `catalog_<SERVICE_NAME>.json` file specifying the real values in it.

## 8. Publish the service {params[anchor=saas_publish_service]}

Send an email to [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). In the email, specify the service ID and its revision.

The service configuration will be moderated. After that, the service will be published in the marketplace.

The published revision of the service will move from the test namespace of the marketplace to the public namespace specified in the `metadata` parameter of the [service configuration JSON file](../../../reference/saas-apps-reference/saas-param). The service will be available to all users who have access to this public namespace.

<warn>



Only the latest published revision of the service is available in public namespaces.

</warn>