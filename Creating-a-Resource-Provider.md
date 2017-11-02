# First steps

## Required entities
In order to create a resource provider the following Abacus entities should be defined:

* [measures](Measures)
* [metrics](Metrics)
* [plans](Plans)

First the measures should be defined, then the metrics, and finally, decide on what type of plans to use. Once all of the above is defined, the plan can be created.

## Example plugin implementations
Abacus provides example implementations of the [provisioning](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning) and [account](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/account) plugins for demo and test purposes. Abacus Integrators must replace these implementations with custom code to satisfy the requirements, processes and product standards in their organization.

Check with your [Abacus Integrator](https://github.com/SAP/cf-abacus/wiki/Roles#abacus-integrator) on plans creation.

## Local development

If you want to experiment with the example provisioning and account plugins for local development follow the steps below:

* add the metering, rating and pricing plan files under [plans directory](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning/src/plans). If new files created, they should be added to git, otherwise they will be automatically removed during rebuild by `git clean -df`
* change the [plan mappings](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/config/mappings/src/plans) for the three plans
* rebuild the project with:

   ```bash
   cd ~/workspace/cf-abacus
   npm run rebuild
   npm start
   ```

The example provisioning plugin will return `404` with `"x-app-name":"abacus-provisioning-plugin"` in case it cannot find a plan by `resource_type` and provisioning `plan_id`:

```
{
  "message": {
    "statusCode": 404,
    "headers": {
      ... headers ...
      "x-app-name": "abacus-provisioning-plugin",
      ... more headers ...
    }
  },
  "statusCode": 404,
  "headers": {
    ... headers ...
    "x-app-name": "abacus-provisioning-plugin",
    ... more headers ...
  }
}
```

Please check the [network issues](Dealing-with-Network-Issues) section for hints on how to implement the network connectivity to Abacus.

# Best practices

## Acknowledgement
Ensure that you have received acknowledgement after sending your usage data. If you receive 5XX response you need to resend your usage.

## Buffer billing-related data
Metering data related to billing is quite important. Therefore it's required to ensure that it is processed by Abacus. To do so you need to receive acknowledgement from Abacus that the data is received and processed. 

A best practice is to be prepared for the case when your data is either rejected, due to service overload, or did not reached Abacus due to network instabilities. You can implement:
- a mechanism that checks whether the metering data has been received by Abacus
- a storage/buffer for metering data that has not been received
- exponential retry logic for resending the data

Refer to [Dealing with Network Issues](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Dealing-with-Network-Issues) for information on some of the possible ways to handle network instabilities.

## Plans Update
Due to limitation in current Abacus implementation, it's best to update plans as rarely as possible. Most convenient time to do this is in the beginning of the month. The reason behind this is that the new plan will be effective immediately and you might have inconsistent monthly report

## Time-based metrics
If you want to provide time-based metrics, you need to consider a "renewer component", that should take care for resubmitting cross-month usage data. This is required as Abacus uses different databases for each month

# Related Links

[Submitting Usage](Submitting-Usage)   
[Security](Security)