In order to submit a usage document, use the [insert method](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#method-insert), described in the API doc with the URL of the Abacus usage collector. The collector is usually accessed via `https://abacus-usage-collector.<cf-domain>`. Contact your Abacus Integrator to obtain the exact URL.

## Security

Abacus is able to work in secured and non-secured modes. Please contact your Abacus integrator to check if Abacus is secured.

A Secured Abacus would require [resource token](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#resource-tokens) for the submission of every usage document. The token can be obtained from [token issuer](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#token-issuer).

**_Note:_** Abacus provides the [oauth module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/oauth) to help with obtaining the needed token. For more information about how to use it, see the [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js) example.

## Examples

Abacus provides several examples on how to submit usage:

* [Post usage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/post.js)

   Submits usage to non-secured Abacus.

* [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js)

   Simulates a Service Provider and Report Consumer. Submits usage and verifies the submission by retrieving a usage report. Works with secured Abacus.

To run _Post_ example:

```bash
cd ~/workspace/cf-abacus
npm restart
cd node_modules/abacus-demo-client && node src/test/report.js
```

To run demo client:

```bash
cd ~/workspace/cf-abacus
npm restart
npm run demo
```

## Creating a Resource Provider

To create a resource provider the following Abacus entities should be defined:

* [measures](https://github.com/SAP/cf-abacus/wiki/Measures)
* [metrics](https://github.com/SAP/cf-abacus/wiki/Metrics)
* [plans](https://github.com/SAP/cf-abacus/wiki/Plans)

First the measures should be defined, then the metrics, and finally, decide on what type of plans to use. Once all of the above is defined, the plan can be created.  

Abacus provides example implementations of the [provisioning](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning) and [account](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/account) plugins for demo and test purposes. Abacus Integrators must replace these implementations with custom code to satisfy the requirements, processes and product standards in their organization. 

Check with your [Abacus Integrator](https://github.com/SAP/cf-abacus/wiki/Roles#abacus-integrator) on plans creation. 

If you want to experiment with the example provisioning and account plugins for local development follow the steps below: 

* add the metering, rating and pricing plan files under [plans directory](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning/src/plans)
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

Please check the [network issues](https://github.com/SAP/cf-abacus/wiki/Dealing-with-Network-Issues) section for hints on how to implement the network connectivity to Abacus.
