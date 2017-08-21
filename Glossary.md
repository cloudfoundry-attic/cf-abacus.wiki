Resource Consumption Service Terminology

<details><summary>A-G</summary>

|Term|Definition|
|--|------|
|[Abacus Integrator](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Roles#abacus-integrator)|The responsible for the correct functioning of the Abacus components.|
|Account|An abstraction that represents a single customer, owning multiple organizations.|
|[Cloud Foundry Operator](Roles#cloud-foundry-operator)|The responsible for the day-to-day operation of Cloud Foundry.|
|[Function](Functions)|A function is used by a Resource provider to combine measures into metrics. |
</details>

<details><summary>H-R</summary>

|Term|Definition|
|--|------|
|[Measures](Measures)|The raw data that Resource Providers submit to Abacus.|
|[Metering Plan](Plans#metering-plan)|The Abacus Metering plan specifies how usage information sent by the Resource Providers should be processed - transformed, accumulated, and aggregated.|
|[Metrics](Metrics)|While measures represent the raw data submitted to Abacus, metrics combine and derive value from that data.|
|[Plan](Plans)|Measures and metrics are grouped into a single entity called a plan. Plans provide resource providers with a way to express the relationship between the measures and metrics.|
|Plan ID|The Abacus Plan ID, or just Plan ID, is an identifier used by Abacus to distinguish a concrete Service Plan to be billed.|
|[Pricing Plan](Plans#pricing-plan)|The Abacus Pricing Plan specifies the amount of money that needs to be charged for a given usage, based on the Country of origin of the Resource Consumer.|
|[Rating Plan](Plans#rating-plan)|The Abacus Rating plan specifies how the final aggregated usage information should be rated.|
|[Reporting micro-service](Pipeline-Concepts)|A pipeline component that provides usage reports and summaries.|
|Resource Consumer|The software of the customer that is making use of a specific instance of a service provided by a Resource Provider.|
|Resource ID|The Abacus Resource ID, or just Resource ID, is a GUID used by Abacus to distinguish the Resource Provider and concrete Service for which usage information is sent. |
|[Resource Provider](Roles#resource-provider)|The entity (team, organization) that provides a service (e.g. PostgreSQL, MongoDB) for general consumption. Usually, the service is provided as part of the Cloud Platform platform offering.|
|[Resource Token](Security#authentication-and-authorization)|A type of access token a Resource Provider is expected to present with the usage it submits for a resource.|
</details>

<details><summary>S-Z</summary>

|Term|Definition|
|--|------|
|[Slack Window](Slack-Window)|The time interval that allows submission of late usage.|
|Submitted Usage| The raw data sent to Abacus.Also called Usage Records and Usage Documents|
|[System Token](Security#authentication-and-authorization)| A type of access token used by Abacus to authenticate and authorize the pipeline steps.|
|[Time Windows](Time-Windows)|A range of time covering the boundaries of a specific time to a specific time dimension.|
|[Usage Consumer](Roles#usage-consumer)|TThe usage consumer requests usage reports from Abacus.|
|Usage Document|The artifact that is sent by Resource Providers to Abacus to report the usage produced by a given Resource Consumer.|
|[Usage Event Collector](Pipeline-Concepts)|A pipeline component that receives and stores usage events.|
</details>