# Submitting a document

## Who can submit?
Resource providers

## How to submit it?
See https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#method-insert

If Abacus is secured you'll need to obtain an OAuth token with the correct scope first.

#  Document structure

## Payload
The body of the insert/POST request looks like this:

```json
{
  "start": 1396421450000,
  "end": 1396421451000,
  "organization_id": "us-south:54257f98-83f0-4eca-ae04-9ea35277a538",
  "space_id": "d98b5916-3c77-44b9-ac12-04456df23eae",
  "consumer_id": "app:d98b5916-3c77-44b9-ac12-045678edabae",
  "resource_id": "object-storage",
  "plan_id": "basic",
  "resource_instance_id": "d98b5916-3c77-44b9-ac12-04d61c7a4eae",
  "measured_usage": [
    {
      "measure": "storage",
      "quantity": 10
    },
    {
      "measure": "api_calls",
      "quantity": 10
    }
  ]
}
```

## Used fields

### Temporal
* **start**

   Start timestamp of the usage. Milliseconds

* **end**

   End timestamp of the usage. Milliseconds 

### Resource hierarchy
* **organization_id**

   Usually organization GUID of the consuming application. 

   Since organization GUID can be uniquely identified by using the [space GUID](http://apidocs.cloudfoundry.org/253/spaces/retrieve_a_particular_space.html) this field can be used to identify consumers not part of CF hierarchy instead.

* **space_id**

   Space GUID of the consuming application. Own GUID available in `VCAP_APPLICATION`

* **consumer_id**

   GUID of the application or entity (VM, DB, API) that consumes the resources. Own GUID available in `VCAP_APPLICATION`

* **resource_id**

   ID of the resource ("object-storage" or "7971aac1-8e39-46e4-91de-41cda206f782"), that is consumed

* **plan_id**

   Resource Provider can support multiple plans, like "free", "prepaid"

* **resource_instance_id**

   Resources can have instances (DB tables/schemes, CPU core, etc.). Can be used to sub-structuring the usage data

### Measures
* **measured_usage**

   Array of `measure` and `quantity` pairs

Usually all measures are mandatory since we consider the metrics to be built by all of the measures.

If you want to be able to skip a measure your plan have to be able to handle this situation. Another approach would be to split your plan in two smaller plans.