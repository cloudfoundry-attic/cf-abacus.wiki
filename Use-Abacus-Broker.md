# Service instance

## Manage

In order to manage a service you could use the following commands:

* `cf marketplace`  
This lists all the services available to your organization and space.

* `cf create-service metering standard <myservice>`, where `<myservice>` is the name of your service. <br /> The service name has to be unique for your space. With this command three sample empty plans will be created.

* `cf create-service metering standard <myservice> -c <my metering plan configuration>` <sup>[1](#footnote1)</sup> <br />

* `cf bind-service <myapp> <myservice>`, where `<myapp>` is the name of your application.  
This command binds the service instance to your application.

* `cf restart <myapp>`  
This command updates your environment and enables your app to access the service instance.

* `cf update-service <myservice> -c <my metering plan configuration>` <sup>[1](#plan-configuration)</sup>

## Plan Configuration

Metering plan configuration can be provided inline command line, or in a file on your local file system. Only one metering plan is supported. 

The following [schema](https://github.com/cloudfoundry-incubator/cf-abacus/blob/186cf2892ebfe2f64a1accd1f176a447dbf907f4/lib/config/schemas/src/metering-plan.js#L37-L41) is used:

```json
 {
   "plans": [
     {
       "plan": {
         "plan_id": "standard-object-storage",
         "measures": [
           {
             "name": "storage",
             "unit": "BYTE"
           }
         ],
         "metrics": [
           {
             "name": "storage",
             "unit": "GIGABYTE",
             "type": "discrete",
             "meter": "(m) => new BigNumber(m.storage).div(1073741824).toNumber()",
             "accumulate": "(a, qty, start, end, from, to, twCell) => end < from || end >= to ? null : Math.max(a, qty)"
           }
         ]
       }
     }
   ]
 }
```

## Delete

In order to delete the service you need to execute the following commands:

* `cf unbind-service <myapp> <myservice>`   
Removes the credentials created for your application from the _VCAP_SERVICES_ environment variable.

* `cf delete-service metering standard <myservice>`  
Unbinds the service instance from all apps and deletes it.

# Dashboard
The Abacus Service dashboard offers the following features:
* Displays metering plan associated with a Resource provider and allows you to update plan.
* Enables you to define and maintain new [Measures](Measures) and [Metrics](Metrics)
* Enables you to maintain the required functions - [meter](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#meter), [accumulate](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#accumulate), [aggregate](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#aggregate) and [summarize](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions#summarize) - for the Metric

## Access

🚨 To use the service dashboard first bind an application to your Abacus service instance. 🚨 

1. To get the dashboard URL from CLI, use the following command:
   ```bash
   cf service <service-instance-name>
   ```
1. Log on using the dashboard URL. 

## Usage
The dashboard shows the metering plan for the resource provider application that is bound to the service instance. The [metering plan](Plans#metering-plan) has a sample [Measure](Measures) and a sample [Metric](Metrics).

1. Navigate to the metering plan to maintain the Measures and Metrics of the metering plan.
1. On the Measures tab, the application developer can add/edit/delete the Measures for the metering plan.
1. On the Metrics tab, the application developer can add/edit/delete the Metrics for the metering plan.
1. Navigate to a metric to maintain the details of the metric and its relevant functions - meter, accumulate, aggregate and summarize.

| [<< Generate Usage Reports](Usage-Reports) | [Deal With Network Issues >>](Deal-With-Network-Issues)|
 :--------------| ----------------: 

### Related Links:

* [Functions](Functions)
* [Create a Plan](Create-a-Plan)